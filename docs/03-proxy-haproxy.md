# Proxy · HAProxy

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- PC1 의 바깥 창구입니다. 외부 사용자는 10.10.0.220 의 80 · 443 으로만 들어옵니다.
- HTTPS 를 여기서 풀고(SSL 종료), Frontend 2대(.102 · .103)에 번갈아(round robin) 보냅니다.
- PC1 내부 VM 이 인터넷으로 나갈 때의 NAT 도 맡습니다.

```bash
[haproxy 10.10.0.220 / 10.10.56.101]
  enp0s3 (external)  10.10.0.220  ← 사용자
  enp0s8 (internal)  10.10.56.101 ← PC1 서버망
  :80  → 443 으로 이동(301)
  :443 → frontend1 10.10.56.102:80 · frontend2 10.10.56.103:80
```

| 서버 | IP | 비고 |
|---|---|---|
| haproxy | 10.10.0.220 / 10.10.56.101 | enp0s3 (브리지) · enp0s8 (호스트 전용) |

## 1. HAProxy서버 NAT 구축

### 1) 호스트명 설정

```bash
# HAProxy (10.10.0.220)에서 실행
[root@haproxy ~]# hostnamectl set-hostname haproxy
```

### 2) 커널 IP 포워딩 영구 활성화 및 즉시 반영

```bash
# 리눅스 커널이 서로 다른 두 랜카드 간에 패킷을 전달할 수 있도록 설정 파일(/etc/sysctl.conf)에 영구 기록
[root@haproxy ~]# echo "net.ipv4.ip_forward = 1" | tee -a /etc/sysctl.conf
# 방금 저장한 커널 설정을 서버 재부팅 없이 즉시 반영
[root@haproxy ~]# sysctl -p
<- 출력 결과로 net.ipv4.ip_forward = 1 확인
```

### 3) 방화벽(firewalld) 실행 및 인터페이스별 구역(Zone) 분리

```bash
# 리눅스 방화벽(firewalld) 서비스를 지금 즉시 실행(--now)하고 재부팅 시 자동 실행(enable) 등록
[root@haproxy ~]# systemctl enable --now firewalld
# 외부망 브리지 어댑터(enp0s3)를 'external' 존으로 지정
[root@haproxy ~]# nmcli connection modify enp0s3 connection.zone external
# 내부 서버망 호스트 전용 어댑터(enp0s8)를 'internal' 존으로 지정
[root@haproxy ~]# nmcli connection modify enp0s8 connection.zone internal
```

### 4) 양방향 SNAT(Masquerade) 활성화 (외부 출구 + 내부 회신 경로 보장)

```bash
# [외부 구역 SNAT] PC1 내부 VM들이 HAProxy를 거쳐 외부로 나갈 때 출발지 IP를 10.10.0.220으로 변환
[root@haproxy ~]# firewall-cmd --permanent --zone=external --add-masquerade
# [내부 구역 SNAT] 내부 서버(Frontend 등)가 응답 패킷을 잃어버리지 않고 HAProxy로 되돌려 보내도록 보장
[root@haproxy ~]# firewall-cmd --permanent --zone=internal --add-masquerade
```

### 5) 외부 사용자 웹 접속용 포트 개방 (HTTP 80 / HTTPS 443)

```bash
# 외부 사용자(브라우저)가 일반 HTTP(80번 포트)로 접속할 수 있도록 external 구역 방화벽 개방
[root@haproxy ~]# firewall-cmd --permanent --zone=external --add-service=http
# 외부 사용자(브라우저)가 보안 HTTPS(443번 포트)로 접속할 수 있도록 external 구역 방화벽 개방
[root@haproxy ~]# firewall-cmd --permanent --zone=external --add-service=https
```

### 6) internal -> external 방향 트래픽 통과 정책(Policy) 생성

```bash
# 'int-to-ext'라는 이름의 새로운 방화벽 구역 간 통과 정책을 영구 생성
[root@haproxy ~]# firewall-cmd --permanent --new-policy=int-to-ext
# 트래픽이 들어오는 출발 구역(Ingress Zone)을 내부 서버망(internal, enp0s8)으로 지정
[root@haproxy ~]# firewall-cmd --permanent --policy=int-to-ext --add-ingress-zone=internal
# 트래픽이 빠져나가는 도착 구역(Egress Zone)을 외부 브리지망(external, enp0s3)으로 지정
[root@haproxy ~]# firewall-cmd --permanent --policy=int-to-ext --add-egress-zone=external
# 위 조건(internal -> external)으로 건너가는 패킷을 차단하지 않고 모두 통과(ACCEPT)하도록 설정
[root@haproxy ~]# firewall-cmd --permanent --policy=int-to-ext --set-target=ACCEPT
```

### 7) 방화벽 설정 반영 및 최종 상태 확인

```bash
# 위에서 --permanent 옵션으로 저장해 둔 모든 방화벽 규칙을 실제 작동 중인 방화벽에 즉시 반영
[root@haproxy ~]# firewall-cmd --reload
# external 구역에 interfaces(enp0s3), masquerade(yes), services(http, https)가 적용되었는지 최종 확인
[root@haproxy ~]# firewall-cmd --zone=external --list-all
```

> 📷 원본 워크북 캡처: haproxy 의 firewall-cmd --zone=external --list-all 결과 : interfaces enp0s3, services http https ssh, forward yes, masquerade yes

## 2. HAProxy 구축

### 1) HAProxy 및 SSL 인증서 발급 도구(OpenSSL) 설치

```bash
# 로드밸런서 데몬(haproxy)과 HTTPS 인증서를 만들 도구(openssl)를 패키지 관리자로 자동 설치
[root@haproxy ~]# dnf install -y haproxy openssl
```

### 2) HTTPS(443) 통신을 위한 자체 서명 SSL 인증서 생성

```bash
# HAProxy가 읽어들일 SSL 인증서 전용 폴더 생성
[root@haproxy ~]# mkdir -p /etc/haproxy/certs
# 유효기간 365일짜리 RSA 2048비트 개인키(.key)와 인증서(.crt)를 대화형 입력 없이(-subj) 즉시 발급
[root@haproxy ~]# openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/haproxy/certs/haproxy.key \
-out /etc/haproxy/certs/haproxy.crt \
-subj "/C=KR/ST=Seoul/L=Seoul/O=CityProject/CN=10.10.0.220"
# HAProxy는 인증서와 개인키가 합쳐진 단일 .pem 파일을 요구하므로 두 파일을 하나로 병합
[root@haproxy ~]# cat /etc/haproxy/certs/haproxy.crt /etc/haproxy/certs/haproxy.key > /etc/haproxy/certs/haproxy.pem
# 보안상 소유자(root)만 읽고 쓸 수 있도록 개인키가 포함된 PEM 파일 권한을 600으로 제한
[root@haproxy ~]# chmod 600 /etc/haproxy/certs/haproxy.pem
```

### 3) HAProxy 로드밸런싱 설정 파일(/etc/haproxy/haproxy.cfg) 작성

```bash
# 설정 오류 시 원상복구할 수 있도록 기존 기본 설정 파일을 .bak으로 백업
[root@haproxy ~]# cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak
# cat << 'EOF' > /etc/haproxy/haproxy.cfg : EOF 전까지의 설정을 haproxy.cfg에 새로 저장
[root@haproxy ~]# cat << 'EOF' > /etc/haproxy/haproxy.cfg
> global
>     log         127.0.0.1 local2          # 로컬 syslog(local2)로 로그 전송
>     chroot      /var/lib/haproxy          # 보안을 위해 실행 경로를 격리 디렉터리로 제한
>     pidfile     /var/run/haproxy.pid      # 프로세스 ID 저장 경로
>     maxconn     4000                      # 동시 최대 연결 수 제한
>     user        haproxy                   # 실행 계정 지정
>     group       haproxy                   # 실행 그룹 지정
>     daemon                                # 백그라운드 데몬 모드로 실행
>     stats socket /var/lib/haproxy/stats   # 상태 모니터링용 소켓 파일 경로
>
> defaults
>     mode                    http          # HTTP(L7) 계층 모드로 동작
>     log                     global        # global 섹션의 로그 설정 상속
>     option                  httplog       # 상세한 HTTP 요청 로그 기록
>     option                  dontlognull   # 데이터가 없는 빈 헬스체크 연결은 로그에서 제외
>     option                  http-server-close # 뒷단 서버와의 유휴 연결을 즉시 닫아 자원 절약
>     option                  forwardfor except 127.0.0.0/8 # 실제 접속자 원본 IP를 X-Forwarded-For 헤더에 전달
>     option                  redispatch    # 한쪽 Frontend 장애 시 다른 정상 Frontend로 요청 자동 재분배
>     retries                 3             # 뒷단 서버 연결 실패 시 재시도 횟수
>     timeout http-request    10s           # 클라이언트 HTTP 요청 헤더 대기 제한 시간
>     timeout queue           1m            # 대기열 최대 대기 시간
>     timeout connect         10s           # HAProxy가 내부 Frontend 서버로 연결 시도하는 제한 시간
>     timeout client          1m            # 클라이언트 측 비활성 연결 유지 제한 시간
>     timeout server          1m            # 내부 Frontend 서버 응답 대기 제한 시간
>     timeout check           10s           # 서버 상태 점검(Health Check) 응답 제한 시간
>
> # [진입점 1] 일반 HTTP(80)로 들어온 사용자를 보안 HTTPS(443) 주소로 자동 이동
> frontend http_front
>     bind *:80                             # 모든 IP의 80번 포트 수신 대기
>     redirect scheme https code 301 if !{ ssl_fc } # HTTPS가 아니면 301 영구 리다이렉트로 HTTPS 전환
>
> # [진입점 2] 외부 HTTPS(443) 요청을 받아 SSL 복호화 후 내부 Frontend 그룹으로 전달
> frontend https_front
>     bind *:443 ssl crt /etc/haproxy/certs/haproxy.pem # 443번 포트 수신 및 발급한 PEM 인증서로 SSL 종료 처리
>     http-request set-header X-Forwarded-Proto https   # 뒷단 서버에 원래 요청이 HTTPS였음을 알리는 헤더 추가
>     default_backend frontend_servers                  # 아래 정의된 frontend_servers 그룹으로 트래픽 전달
>
> # [목적지] 내부 Frontend-1, Frontend-2로 요청을 50:50 라운드로빈 분산
> backend frontend_servers
>     balance roundrobin                    # 요청을 순서대로 번갈아 가며 50:50 균등 분산
>     option httpchk GET /                  # 주기적으로 '/' 경로에 HTTP 요청을 보내 서버 생존 여부 감시
>     server frontend1 10.10.56.102:80 check # Frontend-1(80포트) 등록 및 헬스체크 활성화
>     server frontend2 10.10.56.103:80 check # Frontend-2(80포트) 등록 및 헬스체크 활성화
> EOF
```

### 4) 설정 문법 검증, SELinux 허용 및 HAProxy 서비스 실행

```bash
# 작성한 haproxy.cfg 파일에 문법 오타가 없는지 사전 검사
[root@haproxy ~]# haproxy -c -V -f /etc/haproxy/haproxy.cfg
<- 'Configuration file is valid' 출력 확인
# SELinux가 HAProxy의 뒷단 서버(80번 포트) 연결을 차단하지 않도록 영구 허용
[root@haproxy ~]# setsebool -P haproxy_connect_any 1
# HAProxy 서비스를 지금 즉시 실행(--now)하고 재부팅 시 자동 시작(enable) 등록
[root@haproxy ~]# systemctl enable --now haproxy
# 서비스가 정상 가동(active (running)) 중인지 확인
[root@haproxy ~]# systemctl status haproxy --no-pager
[root@haproxy ~]# curl -Ik https://10.10.0.220
<- curl -Ik [https://10.10.0.220]을 실행했을 때
> HTTP/1.1 200 OK(또는 프론트엔드 Nginx 가동 전이면 503 Service Unavailable)가 출력되면 완료입니다.
```

### 5) 최종 동작 확인 테스트

```bash
# HTTPS(443)로 요청을 보내 HTTP 응답 헤더만 조회
[root@haproxy ~]# curl -Ik https://10.10.0.220
<- -I: 헤더만 확인, -k: 자체 서명 인증서 경고 무시
# curl -Ik [https://10.10.0.220]을 실행했을 때 HTTP/1.1 200 OK 또는 프론트엔드 Nginx 가동 전이면 503 Service Unavailable 가 출력되면 완료입니다.
```

### 6) 자동 장애 조치

```bash
# frontend1 에서 실행
[root@frontend1 ~]# systemctl stop nginx
# 1. frontend1은 DOWN, frontend2는 UP으로 변경되었는지 확인 (proxy에서 실행)
[root@haproxy ~]# echo "show stat" | socat stdio /var/lib/haproxy/stats | grep "^frontend_servers," | grep -v ",BACKEND," | cut -d',' -f1,2,8,18
# proxy에서 실행
[root@haproxy ~]# for i in {1..10}; do curl -sko /dev/null -w "%{http_code}\n" https://10.10.0.220; done | sort | uniq -c
> 10 200이 출력되면 성공
```

