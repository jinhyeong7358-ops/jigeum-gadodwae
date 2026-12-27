# Frontend · Nginx + React

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- 사용자 화면(React 빌드 결과)을 Nginx 로 보여 주는 서버 2대입니다.
- /api/ 요청은 Backend 2대로, /city-api/ 요청은 같은 서버의 city-api(FastAPI, 127.0.0.1:8001)로 넘깁니다.
- Nginx 지표는 nginx-prometheus-exporter(9113)로 Monitoring 에 보냅니다.

```bash
[frontend1 10.10.56.102] [frontend2 10.10.56.103]
  Nginx :80   /         → React 빌드(dist)
              /api/     → backend1 · backend2 :8000
              /city-api/→ city-api 127.0.0.1:8001
  nginx-exporter :9113
```

| 서버 | IP | 비고 |
|---|---|---|
| frontend1 | 10.10.56.102 | enp0s8 (내부망) |
| frontend2 | 10.10.56.103 | enp0s8 (내부망) |

## 1. 시스템 설정

### 1) 현재 상태 확인

```bash
# 시스템 패키지 업데이트 및 필수 도구 설치
[root@frontend1 ~]# sudo dnf update -y
[root@frontend1 ~]# sudo dnf install -y curl wget git tar policycoreutils-python-utils iptables-services
# nmcli로 고정 IP 설정: 리눅스 GUI를 활용해 지정하였고, IP 10.10.56.102와 10.10.56.103으로 접속하였기에 생략한다.
# ip 확인
[root@frontend1 ~]# ip a
```

### 2) hostname 설정

```bash
# hostname 확인: 서버 설치 과정에서 hostname을 각각 frontend1.cloud.com, frontend2.cloud.com로 설정하였기에 생략한다.
```

### 3) /etc/hosts 등록

```bash
# HaProxy에서 필수적으로 진행, Frontend1/2는 선택 사항
[root@frontend1 ~]# vi /etc/hosts
# etc/hosts 파일 편집
> 10.10.56.102   frontend1.cloud.com   frontend1
> 10.10.56.103   frontend2.cloud.com   frontend2
```

### 4) 시간 동기화

```bash
# 현재 시간대 확인, gui 설치 과정에서 서울/아시아로 설정
[root@frontend1 ~]# timedatectl
# chrony 패키지 설치 & 부팅 시 실행 & 재부팅
[root@frontend1 ~]# sudo dnf install -y chrony
[root@frontend1 ~]# sudo systemctl enable --now chronyd
[root@frontend1 ~]# sudo systemctl restart chronyd
# 동기화 상태 검증
[root@frontend1 ~]# chronyc tracking
[root@frontend1 ~]# chronyc sources -v
```

### 5) 방화벽 포트 열기

```bash
# HaProxy에서만 허용하는 Nginx 포트 80번 열기
[root@frontend1 ~]# sudo iptables -A INPUT -p tcp -s 10.10.56.101 --dport 80 -j ACCEPT
# Node Exporter 등 Monitoring 서버에서만 허용하는 메트릭 (9100번)열기
[root@frontend1 ~]# sudo iptables -A INPUT -p tcp -s 10.10.56.114 --dport 9100 -j ACCEPT
```

### 6) 서버 간 통신 확인

```bash
# 외부 서버에 ping 테스트로 인터넷 연결 확인
[root@frontend1 ~]# ping 8.8.8.8
# 연결될 내부 서버에 ping 테스트로 내부망 연결 확인
# HaProxy: 10.10.0.220
[root@frontend1 ~]# ping 10.10.0.220
# 다른 frontend 서버 연결 확인
[root@frontend1 ~]# ping 10.10.56.103
<- frontend 1에서
[root@frontend1 ~]# ping 10.10.56.102
<- frontend 2에서
# backend 서버 연결 확인
[root@frontend1 ~]# ping 10.10.56.104
[root@frontend1 ~]# ping 10.10.56.105
```

## 2. 구축 전 확인 전제조건

| 필요한 것 | 확인 방법 (Frontend 서버에서) |
|---|---|
| 팀 API가 Backend-1·2의 8000번에서 동작 | curl -s http://10.10.56.104:8000/api/places/live?limit=1 |
| DB 4종이 NAT 서버(10.10.0.221)를 통해 열려 있음 | nc -zv 10.10.0.221 3306 (MariaDB), 6379 (Redis), 9200 (Elasticsearch), 27017 (MongoDB) |
| 수집 파이프라인이 데이터를 채우는 중 (Redis latest:*, MariaDB city_structured) | DB에 데이터가 있는지 |
| Elasticsearch 읽기 전용 계정(city_app)이 만들어져 있음 | 없으면 ES 관리자 계정으로 만들어야 함 |
| 서버가 인터넷에 나갈 수 있음 (패키지 설치, 지도 타일, 사진) | curl -sI https://tile.openstreetmap.org |
| 접속 정보: DB 계정과 비밀번호, ES·Redis·MongoDB 계정 | 미리 준비 |

## 3. 파이썬 설치(Front1 & Front2)

```bash
[root@frontendN ~]# sudo dnf install -y nginx nodejs npm python3 python3-pip nmap-ncat
[root@frontendN ~]# node -v
<- v20.19 이상 또는 v22 이상이어야 Vite가 동작합니다 (낮으면 아래 참고)
[root@frontendN ~]# python3 -V
```

## 4. 파이썬 앱(city-api) 설치 (Front1 & Front2)

### 1) main.py 및 requirements.txt 설정

```bash
[root@frontendN ~]# sudo mkdir -p /opt/city-api && cd /opt/city-api
# main.py, requirements.txt 를 이 폴더에 둔다 (scp 또는 vi)
[root@frontendN city-api]# sudo python3 -m venv venv
[root@frontendN city-api]# sudo venv/bin/pip install -r requirements.txt
[root@frontendN city-api]# sudo venv/bin/python -m py_compile main.py && echo OK
# requirements.txt 에 다음 내용을 삽입
> fastapi
[root@frontendN city-api]# uvicorn
> pandas
> sqlalchemy
> pymysql
> argon2-cffi
> pyjwt
> redis
> pymongo
```

### 2) 접속 정보 파일 생성 및 확인

```bash
[root@frontendN city-api]# sudo install -m 600 /dev/null /etc/city-api.env
[root@frontendN city-api]# sudo tee /etc/city-api.env >/dev/null <<'EOF'
> DB_HOST=10.10.0.221
> DB_PORT=3306
> DB_USER=admin
> REDIS_HOST=10.10.0.221
> REDIS_PORT=6379
> REDIS_USER=admin
> ES_URL=http://10.10.0.221:9200
> ES_USER=city_app
> MONGO_HOST=10.10.0.221
> MONGO_PORT=27017
> MONGO_USER=admin
> MONGO_AUTH=admin
> MONGO_DB=seoul
> EOF
[root@frontendN city-api]# sudo bash -c 'echo "SESSION_SECRET=$(openssl rand -hex 32)" >> /etc/city-api.env'
[root@frontendN city-api]# for k in DB_PASS REDIS_PASS ES_PASS MONGO_PASS; do read -s -p "$k: " V; echo; echo "$k=$V" | sudo tee -a /etc/city-api.env >/dev/null; done; unset V
# 서비스로 등록하고 확인
[root@frontendN city-api]# sudo tee /etc/systemd/system/city-api.service >/dev/null <<'EOF'
> [Unit]
> Description=city api
> After=network.target
> [Service]
> WorkingDirectory=/opt/city-api
> EnvironmentFile=/etc/city-api.env
> ExecStart=/opt/city-api/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8001
> Restart=always
> [Install]
> WantedBy=multi-user.target
> EOF
[root@frontendN city-api]# sudo systemctl daemon-reload && sudo systemctl enable --now city-api
[root@frontendN city-api]# sleep 3
[root@frontendN city-api]# sudo journalctl -u city-api -n 15 --no-pager
[root@frontendN city-api]# curl -s "http://127.0.0.1:8001/api/explore?mode=keyword&sub=%ED%98%BC%EC%9E%A1%EB%8F%84&filter=CONGESTION_HIGH&limit=2" | head -c 300
```

### 3) 화면 빌드를 위해 React19 설치

```bash
[root@frontendN city-api]# cd ~
[root@frontendN ~]# npm create vite@latest jigeum-gado-dwae -- --template react
[root@frontendN ~]# cd jigeum-gado-dwae
[root@frontendN jigeum-gado-dwae]# npm install
[root@frontendN jigeum-gado-dwae]# npm install react@19 react-dom@19 leaflet
```

## 5. react 설치(Front1 & Front2)

### 1) 시스템 패키지 업데이트 및 기본 도구 설치

```bash
[root@frontendN jigeum-gado-dwae]# sudo dnf update -y
[root@frontendN jigeum-gado-dwae]# sudo dnf install -y curl ca-certificates
```

### 2) Node.js LTS 설치 및 버전 확인

```bash
# nvm 설치
[root@frontendN jigeum-gado-dwae]# curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
[root@frontendN jigeum-gado-dwae]# source ~/.bashrc
# 최신 LTS Node.js 설치 및 적용
[root@frontendN jigeum-gado-dwae]# nvm install --lts
[root@frontendN jigeum-gado-dwae]# nvm use --lts
# 설치 확인
[root@frontendN jigeum-gado-dwae]# node -v
[root@frontendN jigeum-gado-dwae]# npm -v
```

### 3) Vite로 React 19 프로젝트 생성

```bash
# 원하는 작업 디렉터리로 이동한 후 Vite 탬플릿으로 새 프로젝트를 만듬
[root@frontendN jigeum-gado-dwae]# npm create vite@latest my-react19-app -- --template react
[root@frontendN jigeum-gado-dwae]# cd my-react19-app
```

### 4) 의존성 설치 및 React 19 버전 확인

```bash
[root@frontendN my-react19-app]# npm install
# 필요 시 React 19 명시적 설치
[root@frontendN my-react19-app]# npm install react@^19.0.0 react-dom@^19.0.0
```

### 5) 개발 서버 실행 및 외부 접속 확인

```bash
[root@frontendN my-react19-app]# npm run dev
# 로컬 PC에서 접속시 http://localhost:5173으로 접속
# 외부 PC에서 IPtables를 사용해 접속시 다음 과정 진행
# 기본 바인딩 해제
[root@frontendN my-react19-app]# npm run dev -- --host 0.0.0.0
# 루프백 및 기존 연결 허용
[root@frontendN my-react19-app]# sudo iptables -C INPUT -i lo -j ACCEPT 2>/dev/null || sudo iptables -A INPUT -i lo -j ACCEPT
[root@frontendN my-react19-app]# sudo iptables -C INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT 2>/dev/null || sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
<- 이미 설정되어 있다면 중복 추가되지 않도록 확인
# Vite 개발 서버 포트(5173/tcp) 허용
[root@frontendN my-react19-app]# sudo iptables -C INPUT -p tcp --dport 5173 -j ACCEPT 2>/dev/null || sudo iptables -A INPUT -p tcp --dport 5173 -j ACCEPT
# iptables-services 사용 시 영구 저장 (미설치 환경이면 iptables-save로 파일 저장)
[root@frontendN my-react19-app]# sudo service iptables save 2>/dev/null || sudo iptables-save | sudo tee /etc/sysconfig/iptables > /dev/null
```

## 6. nginx & Frontend 웹페이지 제작

### 1) Rocky Linux용 Nginx Mainline 저장소 설정 파일(/etc/yum.repos.d/nginx.repo) 생성

```bash
[root@frontend1 ~]# cat << 'EOF' > /etc/yum.repos.d/nginx.repo
> [nginx-mainline]
> name=nginx mainline repo
> # RHEL/Rocky 메이저 버전($releasever)과 아키텍처($basearch)에 맞는 저장소 경로
> baseurl=http://nginx.org/packages/mainline/rhel/$releasever/$basearch/
> gpgcheck=1          # 패키지 서명(GPG) 검증 활성화
> enabled=1           # 이 저장소를 기본 활성화 상태로 사용
> gpgkey=https://nginx.org/keys/nginx_signing.key
> module_hotfixes=true # DNF 모듈 스트림의 패키지 차단 우회 허용
> EOF
```

### 2) 저장소 등록  &설치

```bash
# 설치 가능 버전 확인
[root@frontend1 ~]# dnf list --showduplicates nginx
# Nginx 설치
[root@frontend1 ~]# dnf install -y nginx
# 부팅 시 자동 실행 등록 및 서비스 시작
[root@frontend1 ~]# systemctl enable --now nginx
# 설치 버전 확인
[root@frontend1 ~]# nginx -v
```

### 3) 저장소 설치

```bash
# Node.js 22.x LTS 저장소 등록
[root@frontend1 ~]# curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -
# Node.js 설치
[root@frontend1 ~]# sudo dnf install -y nodejs
```

### 4) 프로젝트 디렉터리 생성

```bash
[root@frontend1 ~]# mkdir -p ~/projects && cd ~/projects
[root@frontend1 projects]# npm create vite@latest jigeum-gado-dwae -- --template react
# 이 시점에서 create-vite v9.3.4가 뜨면 ESLint - Yes 고르기(엔터)
# VITE v8.3.8~이 나오면 vite 서버에 접속한 상태이므로 ctrl+c로 종료
```

> 📷 원본 워크북 캡처: Vite 개발 서버 실행 결과 : VITE v8.3.8 ready, Local http://localhost:5173/ (외부에서 보려면 --host 옵션 필요)

```bash
# 웹페이지 구동에 필요한 .py 파일 설정(토큰 기능 등)
[root@frontend1 projects]# cd /opt/city-api
[root@frontend1 city-api]# sudo vi main.py
```

**▸ main.py에 다음 내용을 입력**

- 이 단계의 코드 전체(766줄)는 부록 A-1 (main.py) 에 있습니다.

### 5) Vite 기반 React 프로젝트 초기화

```bash
# 프로젝트용 Python 가상환경 venv 활성화
[root@frontend1 city-api]# source venv/bin/activate
# main.py 파일을 실행하지 않고 파이썬 문법 오류만 검색
[root@frontend1 city-api]# python3 -m py_compile main.py && echo OK
# 최종 기준으로 추가된 특정 문자열(토큰)의 개수를 새서 새 파일인지 확인
[root@frontend1 city-api]# grep -c "city_tokens" main.py
# city-api 백그라운드 서비스를 재시작해 main.py 코드 적용
[root@frontend1 city-api]# sudo systemctl restart city-api
# 서비스가 완전히 올라오고 초기화 로그가 쌓일 때까지 3초 대기
[root@frontend1 city-api]# sleep 3
# city-api 서비스 최근 로그 15줄을 페이지 넘김 없이 출력 / 대소문자 구분 없이 city_tokens가 포함된 줄만 걸러냄 => 아무것도 출력되지 않으면 동작
[root@frontend1 city-api]# sudo journalctl -u city-api -n 15 --no-pager | grep -i "city_tokens"
# 로컬 API 동작 테스트, |head -c 400 명령으로 앞에서부터 400글자만 출력
# 서버 내부 api 중 '커머스 카테고리 목록'을 조회하는 api
[root@frontend1 city-api]# curl -s "http://127.0.0.1:8001/api/commerce_categories" | head -c 400
# 키워드 탐색 api 중 연령(utf-8로 인코딩), filter_age = 60(60대 필터), limit=2(2개 제한)으로 요청
[root@frontend1 city-api]# curl -s "http://127.0.0.1:8001/api/explore?mode=keyword&sub=%EC%97%B0%EB%A0%B9&filter=AGE_60&limit=2" | head -c 400
# 프로젝트 디렉터리로 이동
[root@frontend1 city-api]# cd ~/projects/jigeum-gado-dwae
# 3. React 19 및 HTTP 통신용 axios 설치
[root@frontend1 jigeum-gado-dwae]# npm install react@19 react-dom@19 axios
# 설치 후 npm 버전 확인
[root@frontend1 jigeum-gado-dwae]# npm list react react-dom axios
```

### 6) App.jsx 파일 설정

```bash
# src/App.jsx에 코드 넣기
# [root@frontend1 jigeum-gado-dwae]#
[root@frontend1 jigeum-gado-dwae]# vi src/App.jsx
```

- 이 단계의 코드 전체(3394줄)는 부록 A-2 (App.jsx) 에 있습니다.

### 7) 빌드 테스트

```bash
# cp 명령어로 App.jsx 파일을 복사해 백업 파일 생성
[root@frontend1 jigeum-gado-dwae]# cp src/App.jsx src/App.jsx.bak
# "usePoll"이 총 몇 번 등장하는지 확인하여, 파일이 최종 버전 파일인지 확인
[root@frontend1 jigeum-gado-dwae]# grep -c "usePoll" src/App.jsx
# 빌드 테스트
[root@frontend1 jigeum-gado-dwae]# npm run build
<- 문법/번들 오류 확인
# disf 폴더가 생기면 성공
[root@frontend1 jigeum-gado-dwae]# ls dist dist/assets
# 발생한 오류: 구축 중 한쪽에만 axios가 설치되지 않아서 발생한 오류
# 해당 오류 발생시 다음 명령어로 axios 설치
# npm install axios
```

**▸ nginx 설정 파일**

```bash
# 설정 파일(/etc/nginx/conf.d/default.conf 전체)
[root@frontend1 jigeum-gado-dwae]# sudo tee /etc/nginx/conf.d/default.conf >/dev/null <<'EOF'
> upstream backend_servers {
>     server 10.10.56.104:8000 max_fails=3 fail_timeout=30s;
>     server 10.10.56.105:8000 max_fails=3 fail_timeout=30s;
> }
>
> server {
>     listen 80;
>     server_name _;
>     root /var/www/html;
>     index index.html;
>
>     gzip on;
>     gzip_types text/plain text/css application/json application/javascript text/xml;
>
>     # 우리 파이썬 앱 (/city-api/xxx → 앱의 /api/xxx)
>     location /city-api/ {
>         proxy_pass http://127.0.0.1:8001/api/;
>         proxy_set_header Host $host;
>         proxy_read_timeout 60s;
>     }
>
>     # 화면 파일 (새로고침 404 방지)
>     location / {
>         try_files $uri $uri/ /index.html;
>     }
>
>     # 팀 API (Backend-1·2)
>     location /api/ {
>         proxy_pass http://backend_servers;
>         proxy_http_version 1.1;
>         proxy_set_header Host $host;
>         proxy_set_header X-Real-IP $remote_addr;
>         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
>         proxy_set_header X-Forwarded-Proto $scheme;
>         proxy_connect_timeout 5s;
>         proxy_read_timeout 30s;
>     }
>
>     # HAProxy 상태 확인용
>     location /health {
>         access_log off;
>         return 200 "OK\n";
>         add_header Content-Type text/plain;
>     }
> }
> EOF
# nginx 파일 문법 확인
[root@frontend1 jigeum-gado-dwae]# sudo nginx -t
# 설정 반영을 위해 nginx 재시작
[root@frontend1 jigeum-gado-dwae]# sudo systemctl restart nginx
# nginx 작동 여부 확인
[root@frontend1 jigeum-gado-dwae]# sudo systemctl status nginx
# 정적 파일 빌드 및 Nginx 웹 루트 배포
# 1. 프로덕션용 정적 파일(dist/) 빌드
[root@frontend1 jigeum-gado-dwae]# npm run build
# 2. Nginx 기본 정적 경로로 빌드 결과물 복사 및 권한 설정
[root@frontend1 jigeum-gado-dwae]# sudo mkdir -p /var/www/html
# /var/www/html에 dist 이외의 다른 파일이 없을 때에만 진행(삭제 명령), Frontend 1에서 실행
[root@frontend1 jigeum-gado-dwae]# sudo rm -rf /var/www/html/*
[root@frontend1 jigeum-gado-dwae]# sudo cp -r dist/* /var/www/html/
# 처음 1회 한정으로 실행, /var/www/html 디렉터리, 그 안의 모든 파일 및 하위 디렉터리의 소유자/소유 그룹을 nginx 사용자로 변경
[root@frontend1 jigeum-gado-dwae]# sudo chown -R nginx:nginx /var/www/html
[root@frontend1 jigeum-gado-dwae]# sudo restorecon -R /var/www/html
[root@frontend1 jigeum-gado-dwae]# sudo systemctl reload nginx
# Frontend 1에서 이하 내용 확인
[root@frontend1 jigeum-gado-dwae]# curl -s -o /dev/null -w "화면: %{http_code}\n" http://127.0.0.1/
[root@frontend1 jigeum-gado-dwae]# curl -s -o /dev/null -w "상태: %{http_code}\n" http://127.0.0.1/health
[root@frontend1 jigeum-gado-dwae]# curl -s "http://127.0.0.1/api/places/live?limit=1" | head -c 200
<- 팀 API
[root@frontend1 jigeum-gado-dwae]# curl -s "http://127.0.0.1/city-api/commerce_categories?limit=2" | head -c 200
<- 우리 앱
# Frontend 간 파일 동기화를 위해 Frontend 2에 접속한 후 디렉터리를 삭제해 초기화(Frontend 1에서 진행)
[root@frontend1 jigeum-gado-dwae]# ssh root@10.10.56.103 "rm -rf /tmp/dist"
# Frontend 1의 내용을 Frontend 2로 전송
[root@frontend1 jigeum-gado-dwae]# scp -r dist root@10.10.56.103:/tmp/dist
# Frontend-2 에서
[root@frontend1 jigeum-gado-dwae]# sudo rm -rf /var/www/html/*
[root@frontend1 jigeum-gado-dwae]# sudo cp -r /tmp/dist/* /var/www/html/
# 두 서버에서 모두 진행: 파일 이름이 같아야 프록시 서버가 오류 없이 읽어올 수 있음
[root@frontend1 jigeum-gado-dwae]# ls /var/www/html/assets
```

### 8) 리버스 프록시 모니터링 연동 설정

- 6 - 8- 1. React SPA 라우팅 지원: 새로고침 시 404 Not Found가 발생하지 않도록 try_files 설정
- 6 - 8 - 2. Backend-1, 2 리버스 프록시 및 로드밸런싱: /api/ 경로로 들어오는 요청을 10.10.56.104:8000과 10.10.56.105:8000으로 분산 전달
- 6 - 8 - 3.Prometheus 메트릭 수집 지원: Monitoring (10.10.56.114) 서버에서 수집할 수 있도록 /nginx_status 엔드포인트 활성화
**▸ /etc/nginx/conf.d/default.conf 편집**

```bash
# vi /etc/nginx/conf.d/default.conf
# 기존 내용은 백업하거나 전부 지우고 이하 내용으로 편집
# Rocky Linux에서는 기본 SELinux 정책에서 nginx가 외부 백엔드 서버(:8000)로 프록시 연결을 맺는 것을 차단하기 때문에 설정 파일 후 반드시 httpd_can_network_connect 부울 값을 활성화해야 함
# /etc/nginx/conf.d/default.conf
# 1. Backend(FastAPI) 서버 2대 업스트림 정의 (기본 라운드 로빈 로드밸런싱)
> upstream backend_servers {
>     server 10.10.56.104:8000 max_fails=3 fail_timeout=30s;
>     server 10.10.56.105:8000 max_fails=3 fail_timeout=30s;
> }
> server {
>     listen 80;
>     server_name _;
# React 빌드 결과물 경로
>     root /var/www/html;
>     index index.html;
# Gzip 압축 활성화 (정적 JS/CSS 전송 최적화)
[root@frontend1 jigeum-gado-dwae]# gzip on;
>     gzip_types text/plain text/css application/json application/javascript text/xml;
# 2. React SPA 정적 파일 서빙 (새로고침 404 방지)
>     location / {
>         try_files $uri $uri/ /index.html;
>     }
# 3. Backend FastAPI 리버스 프록시 설정
>     location /api/ {
>         proxy_pass http://backend_servers;
>         proxy_http_version 1.1;
# 실제 클라이언트 IP 및 프로토콜 헤더 전달 (HAProxy -> Nginx -> FastAPI)
>         proxy_set_header Host $host;
>         proxy_set_header X-Real-IP $remote_addr;
>         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
>         proxy_set_header X-Forwarded-Proto $scheme;
>         proxy_connect_timeout 5s;
>         proxy_read_timeout 30s;
>     }
# 4. HAProxy 헬스 체크용 엔드포인트
>     location /health {
>         access_log off;
>         return 200 "OK\n";
>         add_header Content-Type text/plain;
>     }
# 5. Monitoring 서버(Prometheus nginx-exporter)용 메트릭 수집 경로
>     location /nginx_status {
>         stub_status on;
>         access_log off;
# 보안을 위해 로컬 및 Monitoring 서버(10.10.56.114)만 접근 허용
>         allow 127.0.0.1;
>         allow 10.10.56.114;
>         deny all;
>     }
> }
```

**▸ 모니터링 연동(Nginx Exporter) 및 방화벽(UFW) 설정**

```bash
# Nginx Prometheus Exporter 바이너리 설치 (9113 포트 노출)
[root@frontend1 jigeum-gado-dwae]# wget https://github.com/nginxinc/nginx-prometheus-exporter/releases/download/v1.3.0/nginx-prometheus-exporter_1.3.0_linux_amd64.tar.gz
[root@frontend1 jigeum-gado-dwae]# tar -xzf nginx-prometheus-exporter_1.3.0_linux_amd64.tar.gz
[root@frontend1 jigeum-gado-dwae]# sudo mv nginx-prometheus-exporter /usr/local/bin/
# SELinux 실행 권한 부여
[root@frontend1 jigeum-gado-dwae]# sudo restorecon -v /usr/local/bin/nginx-prometheus-exporter
# Systemd 서비스 등록 (/etc/systemd/system/nginx-exporter.service)
[root@frontend1 jigeum-gado-dwae]# sudo tee /etc/systemd/system/nginx-exporter.service <<EOF
> [Unit]
> Description=Nginx Prometheus Exporter
> After=network.target nginx.service
>
> [Service]
> Type=simple
> # Nginx에 설정한 /nginx_status 엔드포인트를 스크래핑
> ExecStart=/usr/local/bin/nginx-prometheus-exporter -nginx.scrape-uri=http://127.0.0.1/nginx_status
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> EOF
# Exporter 서비스 활성화 및 시작
[root@frontend1 jigeum-gado-dwae]# sudo systemctl daemon-reload
[root@frontend1 jigeum-gado-dwae]# sudo systemctl enable --now nginx-exporter
# firewalld 비활성화 후 iptables 활성화 및 방화벽 규칙 적용
[root@frontend1 jigeum-gado-dwae]# sudo systemctl disable --now firewalld
[root@frontend1 jigeum-gado-dwae]# sudo systemctl enable --now iptables
# 기존 규칙 초기화 후 최소 권한 정책 적용
[root@frontend1 jigeum-gado-dwae]# sudo iptables -F
[root@frontend1 jigeum-gado-dwae]# sudo iptables -P INPUT DROP
[root@frontend1 jigeum-gado-dwae]# sudo iptables -P FORWARD DROP
[root@frontend1 jigeum-gado-dwae]# sudo iptables -P OUTPUT ACCEPT
# 루프백 및 기존 연결 세션 허용
[root@frontend1 jigeum-gado-dwae]# sudo iptables -A INPUT -i lo -j ACCEPT
[root@frontend1 jigeum-gado-dwae]# sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
# 필요한 포트만 선택적 허용
[root@frontend1 jigeum-gado-dwae]# sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
<- SSH 관리용
[root@frontend1 jigeum-gado-dwae]# sudo iptables -A INPUT -p tcp -s 10.10.56.101 --dport 80 -j ACCEPT
<- HAProxy LB -> Nginx(80) 허용
[root@frontend1 jigeum-gado-dwae]# sudo iptables -A INPUT -p tcp -s 10.10.56.114 --dport 9113 -j ACCEPT
<- Monitoring -> Exporter(9113) 허용
# 재부팅 후에도 유지되도록 iptables 규칙 영구 저장
[root@frontend1 jigeum-gado-dwae]# sudo service iptables save
```

**▸ 양측 Frontend에서 default.conf 파일의 생성 여부 확인 후 내용 입력**

```bash
# 1. SELinux 컨텍스트 및 네트워크 프록시 허용 적용
[root@frontendN ~]# sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/html(/.*)?"
[root@frontendN ~]# sudo restorecon -Rv /var/www/html
[root@frontendN ~]# sudo setsebool -P httpd_can_network_connect 1
# 2. Nginx 문법 검사 및 재시작
# (주의: /etc/nginx/conf.d/default.conf 파일이 이미 존재할 때만 아래 명령어 실행)
[root@frontendN ~]# sudo nginx -t && sudo systemctl restart nginx
```

### 9) 구축 완료 검증 체크

```bash
# 웹 페이지 200OK 확인
# frontend1에서 진행, 응답 헤더 확인
[root@frontend1 ~]# curl -I http://10.10.56.102
# frontend2에서 진행, 응답 헤더 확인
[root@frontend2 ~]# curl -I http://10.10.56.103
# HAProxy 헬스 체크 확인
# HAProxy 서버에서 front1,2 헬스 체크 호출
[root@frontend2 ~]# curl -i http://10.10.56.102/health
[root@frontend2 ~]# curl -i http://10.10.56.103/health
# SELinux 상태 확인
# frontend 1, 2에 각각 접속해서 확인
# 부울 값 확인
[root@frontend2 ~]# getsebool httpd_can_network_connect
# 현재 SELinux 강제 모드(Enforcing) 여부도 함께 확인하려면:
[root@frontend2 ~]# getenforce
# 4. Monitoring 메트릭 확인
# monitoring 서버(10.10.56.114)에서 실행
[root@monitoring ~]# curl -s http://10.10.56.102:9113/metrics | grep nginx_up
[root@monitoring ~]# curl -s http://10.10.56.103:9113/metrics | grep nginx_up
```

## 7. https 인증서 추가하기

- 참고: 이 방법은 인증서 파일(.CA)을 만들어서 PC에 등록하는 구조로, https 경고는 인증서가 등록된 PC에서만 사라집니다. 모든 사용자가 보는 사이트에서 https 경고를 없애기 위해서는 도메인 이름과 DNS 설정 권한이 필요하며, Let’s Encrypt를 사용합니다.

### 1) 작업 폴더, CA 만들기

```bash
[root@frontend1 ~]# mkdir -p ~/demo-ca && cd ~/demo-ca
# CA 개인 키 (이 파일이 유출되면 안 됨. 시연 PC에 복사하지 말 것)
[root@frontend1 demo-ca]# openssl genrsa -out myCA.key 4096
# CA 인증서 (이 파일을 시연 PC에 등록한다). 유효기간 825일
[root@frontend1 demo-ca]# openssl req -x509 -new -nodes -key myCA.key -sha256 -days 825 \
-subj "/CN=Demo Local CA" -out myCA.crt
```

### 2) 서버 키, 서명 요청서 만들기

```bash
[root@frontend1 demo-ca]# openssl genrsa -out demo.key 2048
[root@frontend1 demo-ca]# openssl req -new -key demo.key -subj "/CN=10.10.0.220" -out demo.csr
```

### 3) 서버 인증서에 들어갈 추가 정보 파일 만들기

```bash
[root@frontend1 demo-ca]# cat > demo.ext <<'EOF'
> # 접속 주소(IP). 최신 브라우저는 이 항목으로 주소를 확인한다
> subjectAltName=IP:10.10.0.220
> # 이 인증서로 다른 인증서를 발급하지 못하게 막는다
> basicConstraints=CA:FALSE
> keyUsage=digitalSignature,keyEncipherment
> # 웹 서버용 인증서라는 표시
> extendedKeyUsage=serverAuth
> EOF
```

### 4) CA로 서버 인증서에 서명하기

```bash
# 유효기간은 365일. 브라우저는 398일을 넘는 인증서를 거부하므로 이 이상 늘리지 마세요
[root@frontend1 demo-ca]# openssl x509 -req -in demo.csr -CA myCA.crt -CAkey myCA.key -CAcreateserial \
-out demo.crt -days 365 -sha256 -extfile demo.ext
```

### 5) nginx에 적용하기

```bash
[root@frontend1 demo-ca]# sudo cp demo.crt /etc/pki/tls/certs/demo.crt
[root@frontend1 demo-ca]# sudo cp demo.key /etc/pki/tls/private/demo.key
[root@frontend1 demo-ca]# sudo chmod 600 /etc/pki/tls/private/demo.key
[root@frontend1 demo-ca]# sudo restorecon -v /etc/pki/tls/certs/demo.crt /etc/pki/tls/private/demo.key
[root@frontend1 demo-ca]# sudo nginx -t && sudo systemctl reload nginx
```

### 6) 시연PC에 CA 등록하기

- myCA.crt만 시연 PC로 복사

```bash
# ls ~/demo-ca로 myCA.crt 조회
# vi 편집기로 파일 열고 내용 복사 후 컴퓨터에 같은 이름으로 저장
```

- 인증서 우클릭→ 로컬 컴퓨터 → 모든 인증서를 다음 저장소에 저장 → 신뢰할 수 있는 루트 인증 기관 선택

### 7) HAProxy에 CA 인증서 적용하기

**▸ HAProxy가 내보내는 인증서 확인**

```bash
# 프로젝트를 구성하는 아무 서버에서 확인
[root@아무 서버 ~]# openssl s_client -connect 10.10.0.220:443 </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
# (기대: issuer가 Demo Local CA면 이미 적용 중, 10.10.0.220이나 CityProject면 자체 서명 인증서가 나가는 중)
```

**▸ CA, 서버 인증서가 아직 있는지 확인**

```bash
[root@frontend1 ~]# ls -l ~/demo-ca/
[root@frontend1 ~]# openssl x509 -in ~/demo-ca/demo.crt -noout -issuer -dates -ext subjectAltName
[root@frontend1 ~]# openssl x509 -in ~/demo-ca/myCA.crt -noout -ext basicConstraints
# (기대: 파일 존재, demo.crt가 있으며 Demo Local CA가 발급 + Address:10.10.0.220이 있고 유효기간이 남아 있음 / myCA.crt의 basicConstraint에 CA:TRUE가 있음)
```

**▸ HAProxy용 파일 합치기(frontend2의 ~/demo-ca에서)**

```bash
[root@frontend2 ~]# cd ~/demo-ca
[root@frontend2 demo-ca]# cat demo.crt demo.key > haproxy.pem
<- 인증서 뒤에 개인 키
[root@frontend2 demo-ca]# chmod 600 haproxy.pem
[root@frontend2 demo-ca]# scp haproxy.pem root@10.10.0.220:/tmp/haproxy.pem
```

**▸ HAProxy 서버에 적용**

```bash
# HAProxy 서버(10.10.0.220)에서 진행
[root@haproxy ~]# sudo cp /etc/haproxy/certs/haproxy.pem /etc/haproxy/certs/haproxy.pem.bak
<- 되돌리기용 백업 파일
[root@haproxy ~]# sudo cp /tmp/haproxy.pem /etc/haproxy/certs/haproxy.pem
[root@haproxy ~]# sudo chmod 600 /etc/haproxy/certs/haproxy.pem
[root@haproxy ~]# sudo restorecon -v /etc/haproxy/certs/haproxy.pem
[root@haproxy ~]# sudo haproxy -c -f /etc/haproxy/haproxy.cfg        # "Configuration file is valid" 이어야 함
[root@haproxy ~]# sudo systemctl reload haproxy
[root@haproxy ~]# rm -f /tmp/haproxy.pem
```

**▸ 서버에서 검증**

```bash
# frontend2의 ~/demo-ca에서 진행
[root@frontend2 ~]# openssl s_client -connect 10.10.0.220:443 -CAfile myCA.crt </dev/null 2>/dev/null | grep -E "Verify return code|issuer"
# (기대: Verify return code: 0 (ok))
```

**▸ 발표용 PC에 등록(myCA.crt)**

```bash
# 관리자 권한 PowerShell에서 실행
> certutil -addstore -f Root C:\Users\myCA.crt
```

