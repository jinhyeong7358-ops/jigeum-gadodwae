# Monitoring

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- 18대 서버의 상태(node_exporter)와 서비스 로그(Alloy → Loki)를 모아 Grafana 로 봅니다.
- 규칙에 걸리면 Alertmanager 가 Slack #알림 채널로 보냅니다.

```bash
[monitoring 10.10.56.114]
  Prometheus :9090   Grafana :3000   Loki :3100   Alertmanager :9093
  수집 대상 : PC1 서버 + PC2 서버(NAT 포트포워딩 경유) node_exporter :9100
```

| 서버 | IP | 비고 |
|---|---|---|
| monitoring | 10.10.56.114 | enp0s8 |

## 1. 시스템 설정 (현재 상태 · hosts · 시간 · 방화벽 · 통신)

### 1) 현재 상태 · hostname 확인

```bash
# [monitoring(114)에서 진행]
# 작업 전 서버 상태부터 확인 (어느 서버인지, 자원이 충분한지)
[root@monitoring ~]# hostname
<- (기대: monitoring.cloud.com)
<- free -h         # (기대: total 1.7Gi → 관제 도구가 늘수록 여유를 지켜봄, 6-2 · 13-1 참고)
[root@monitoring ~]# df -h /
<- getenforce      # (기대: Enforcing → SELinux 켠 채로 운영, 5장 참고)
```

### 2) /etc/hosts 확인

```bash
# [monitoring(114)에서 진행]
# 서버 이름 → IP 주소록 / 팀 규칙 : 서버끼리는 이름이 아니라 IP 로 접속 (PC2 는 ~/.ssh/config 별명으로 구분, 16-3 참고)
[root@monitoring ~]# grep -v "^#" /etc/hosts | grep -v "^$"
```

### 3) 시간 동기화 : 설치 및 자동 시작

```bash
# [monitoring(114)에서 진행]
# 대상 : monitoring(114), elasticsearch(111), kibana(112) — 다른 서버는 각 담당자가 같은 명령으로
# 이유 : 서버마다 시계가 다르면 Grafana 그래프·Kibana 로그 시간이 어긋나 장애 원인을 못 찾음
# 시간대를 한국으로
[root@monitoring ~]# timedatectl set-timezone Asia/Seoul
# chrony 설치
<- 이미 있으면 already installed → 정상
# chrony = 패키지 이름 / chronyd = 실제로 도는 서비스(끝의 d = daemon) / chronyc = 확인 명령(끝의 c = client)
[root@monitoring ~]# dnf -y install chrony
# 지금 바로 켜고(--now) 재부팅해도 자동 시작(enable)
[root@monitoring ~]# systemctl enable --now chronyd
```

### 4) 시간 동기화 확인

```bash
# [monitoring(114)에서 진행]
# 15초 기다렸다가 기준 시계 확인
[root@monitoring ~]# sleep 15; chronyc sources
# 성공 기준 : 맨 앞 ^* 가 붙은 줄이 있음 (지금 따라 맞추는 기준 시계) + Reach 377 (최근 8번 모두 응답)
# ^ 인터넷 시간 서버 / * 현재 기준 / + 좋은 후보 / - 정상이지만 제외 / ? x 연결 안 됨
# 결과 : 114 → ^* 193.123.243.2 / 111 → ^* 211.222.238.30 (natserver 경유로도 인터넷 시간 서버 접속됨)
# 요약 확인
[root@monitoring ~]# timedatectl | grep -E "Time zone|synchronized|NTP service"
# Time zone: Asia/Seoul / System clock synchronized: yes / NTP service: active
```

### 5) 방화벽 확인

```bash
# [monitoring(114)에서 진행]
# 다른 서버가 114 로 보내는 것만 내부망에서 허용 (3100 = Alloy → Loki 로그 전송, 6-1 참고)
[root@monitoring ~]# firewall-cmd --get-active-zones
[root@monitoring ~]# firewall-cmd --list-rich-rules
<- (기대: 10.10.56.0/24 → 3100 허용 줄 포함)
```

### 6) 서버 간 통신 확인 (natserver 창구 경유)

```bash
# [monitoring(114)에서 진행]
# PC2 서버는 natserver(10.10.0.221) 창구 번호로 접속 (16장 참고)
[root@monitoring ~]# for p in 9111 9112 9200 5601; do echo -n "221:$p → "; curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.0.221:$p/; done
# (기대: 9111 → 200 / 9112 → 200 = ES·Kibana node_exporter 응답)
# (기대: 9200 → 401 = ES 응답 + 로그인 요구 / 5601 → 302 = Kibana 로그인 화면으로 이동 → 모두 연결 정상, 000 이면 막힘)
```

## 2. Prometheus 설치 (114)

### 1) 설치 파일 다운로드 및 복사

```bash
# [monitoring(114)에서 진행]
# Prometheus : 서버 상태 숫자를 15초마다 모아서 시간순으로 저장 (시계열 DB) / 포트 9090
[root@monitoring ~]# cd /tmp
[root@monitoring tmp]# VER=3.16.0
# GitHub에서 설치 파일(압축본) 받기 → 108M
[root@monitoring tmp]# curl -LO https://github.com/prometheus/prometheus/releases/download/v${VER}/prometheus-${VER}.linux-amd64.tar.gz
[root@monitoring tmp]# tar xzf prometheus-${VER}.linux-amd64.tar.gz
# 전용 계정 (-r 시스템 계정, -s /bin/false 로그인 불가) → root 없이 실행 (최소 권한)
[root@monitoring tmp]# useradd -rs /bin/false prometheus
# 설정 폴더 / 데이터 저장 폴더
[root@monitoring tmp]# mkdir -p /etc/prometheus /var/lib/prometheus
# 실행 파일 복사 (promtool = 설정 파일 문법 검사 도구)
[root@monitoring tmp]# cp prometheus-${VER}.linux-amd64/prometheus /usr/local/bin/
[root@monitoring tmp]# cp prometheus-${VER}.linux-amd64/promtool /usr/local/bin/
# 확인 : prometheus, version 3.16.0
> prometheus --version
```

### 2) 설정 파일 작성

```bash
# [monitoring(114)에서 진행]
# scrape_interval 15s : 15초마다 수집 (안 쓰면 기본 1분)
# 처음엔 Prometheus 자기 자신만 수집 대상으로 (자기 상태도 기록해야 문제를 알 수 있음)
[root@monitoring tmp]# cat > /etc/prometheus/prometheus.yml <<'EOF'
> global:
>   scrape_interval: 15s
>
> scrape_configs:
>   - job_name: "prometheus"
>     static_configs:
>       - targets: ["localhost:9090"]
> EOF
# 문법 검사 → SUCCESS: ... is valid prometheus config file syntax
[root@monitoring tmp]# promtool check config /etc/prometheus/prometheus.yml
# 설정·데이터 폴더 주인을 prometheus 계정으로
[root@monitoring tmp]# chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
```

### 3) 서비스 등록 및 실행

```bash
# [monitoring(114)에서 진행]
# systemd 서비스 파일 → 재부팅해도 자동 실행
# WantedBy=multi-user.target : 서버가 평소 상태(런레벨 3)가 되면 같이 켜기
# Restart=always : 죽으면 자동으로 다시 켜기
[root@monitoring tmp]# cat > /etc/systemd/system/prometheus.service <<'EOF'
> [Unit]
> Description=Prometheus
> After=network-online.target
>
> [Service]
> User=prometheus
> ExecStart=/usr/local/bin/prometheus \
>   --config.file=/etc/prometheus/prometheus.yml \
>   --storage.tsdb.path=/var/lib/prometheus
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> EOF
[root@monitoring tmp]# systemctl daemon-reload
[root@monitoring tmp]# systemctl enable --now prometheus
[root@monitoring tmp]# systemctl status prometheus --no-pager
<- (기대: active (running))
[root@monitoring tmp]# curl -s localhost:9090/-/ready
<- (기대: Prometheus Server is Ready.)
```

### 4) 트러블슈팅 : 9090 포트 충돌 (Cockpit)

```bash
# [monitoring(114)에서 진행]
# 증상 : systemctl status → failed / curl localhost:9090 결과가 Cockpit 로그인 HTML
# 원인 확인 → bind: address already in use (9090 자리가 이미 차 있음)
[root@monitoring tmp]# journalctl -u prometheus -n 20 --no-pager | grep -i address
# 원인 : Rocky 설치 때 소프트웨어 선택(서버)으로 기본 설치된 Cockpit(웹 관리 화면)이
# cockpit.socket 으로 9090 을 잡고 대기 중 (접속할 때 나오던 Web console: https://...:9090/ 문구)
# 베이스 VM을 복제해서 모든 VM에 있음 → 9090이 필요한 114에서만 끔
# 조치 : 문 잡고 있는 소켓을 끄고 재부팅해도 안 켜지게
[root@monitoring tmp]# systemctl disable --now cockpit.socket
[root@monitoring tmp]# ss -tlnp | grep 9090
<- (기대: 아무것도 안 나오면 9090 비어 있음 (t TCP / l 대기 중 / n 숫자 / p 프로그램))
[root@monitoring tmp]# systemctl restart prometheus
[root@monitoring tmp]# curl -s localhost:9090/-/ready
<- (기대: Prometheus Server is Ready.)
```

## 3. node_exporter 설치 + 수집 등록 (114)

### 1) 설치 및 서비스 등록

```bash
# [monitoring(114)에서 진행]
# node_exporter : 서버마다 붙이는 건강 측정기 (CPU·메모리·디스크·네트워크·시간 동기화) / 포트 9100
# 서버 안에서만 그 서버를 잴 수 있어서 관제할 서버마다 설치해야 함
[root@monitoring tmp]# cd /tmp
[root@monitoring tmp]# VER=1.9.1
[root@monitoring tmp]# curl -LO https://github.com/prometheus/node_exporter/releases/download/v${VER}/node_exporter-${VER}.linux-amd64.tar.gz
[root@monitoring tmp]# tar xzf node_exporter-${VER}.linux-amd64.tar.gz
[root@monitoring tmp]# cp node_exporter-${VER}.linux-amd64/node_exporter /usr/local/bin/
# 계정이 없으면(id 실패 → no such user) || 뒤의 useradd 실행 → 정상 동작
[root@monitoring tmp]# id node_exporter || useradd -rs /bin/false node_exporter
[root@monitoring tmp]# cat > /etc/systemd/system/node_exporter.service <<'EOF'
> [Unit]
> Description=Node Exporter
> After=network-online.target
>
> [Service]
> User=node_exporter
> ExecStart=/usr/local/bin/node_exporter
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> EOF
[root@monitoring tmp]# systemctl daemon-reload
[root@monitoring tmp]# systemctl enable --now node_exporter
# 확인 : # HELP ... 로 시작하는 지표가 나오면 성공
[root@monitoring tmp]# curl -s localhost:9100/metrics | head -2
```

### 2) Prometheus 수집 대상 추가 및 확인

```bash
# [monitoring(114)에서 진행]
# 순회 명단에 node_exporter 추가 (>> 덧붙이기 / > 는 덮어쓰기라 쓰면 안 됨)
# labels : 그래프에서 어느 서버인지 구분하는 이름표
# YAML 은 들여쓰기 칸 수가 틀리면 에러 → 붙여 넣은 뒤 promtool 로 꼭 검사
[root@monitoring tmp]# cat >> /etc/prometheus/prometheus.yml <<'EOF'
>
>   - job_name: "node"
>     static_configs:
>       - targets: ["localhost:9100"]
>         labels:
>           server: "monitoring"
> EOF
[root@monitoring tmp]# promtool check config /etc/prometheus/prometheus.yml
<- (기대: SUCCESS)
[root@monitoring tmp]# systemctl restart prometheus
# up 값 확인 : 1 = 수집 성공(살아 있음) / 0 = 연결 실패
[root@monitoring tmp]# curl -s 'localhost:9090/api/v1/query?query=up' | grep -o '"job":"[^"]*"\|"value":\[[^]]*\]'
# 결과 : "job":"prometheus" "1" / "job":"node" "1" → 둘 다 수집 중
```

## 4. Grafana 설치 (114)

### 1) 저장소 등록 및 설치

```bash
# [monitoring(114)에서 진행]
# Grafana : Prometheus 기록장을 읽어 그래프로 보여주는 화면 / 포트 3000
# Grafana 공식 저장소 등록 (Loki·Alloy 도 나중에 같은 저장소에서 설치)
[root@monitoring tmp]# cat > /etc/yum.repos.d/grafana.repo <<'EOF'
> [grafana]
> name=grafana
> baseurl=https://rpm.grafana.com
> repo_gpgcheck=1
> enabled=1
> gpgcheck=1
> gpgkey=https://rpm.grafana.com/gpg.key
> sslverify=1
> sslcacert=/etc/pki/tls/certs/ca-bundle.crt
> EOF
[root@monitoring tmp]# dnf -y install grafana
# 설치 중 POSTTRANS: Config file not found 경고가 나옴 → 4-2 에서 해결
# 버전 : grafana-13.3.1-1.x86_64 (구성도 13.3 = 같은 계열, .1 은 버그 수정본)
[root@monitoring tmp]# rpm -q grafana
```

### 2) 트러블슈팅 : grafana.ini 누락 (설치 후처리 실패)

```bash
# [monitoring(114)에서 진행]
# 증상 : systemctl status grafana-server → failed
# 원인 확인
[root@monitoring tmp]# ls -l /etc/grafana/
<- (기대: total 0 (비어 있음))
[root@monitoring tmp]# rpm -ql grafana | grep -E '\.ini$'
<- (기대: sample.ini · defaults.ini 는 있음)
[root@monitoring tmp]# cat /etc/sysconfig/grafana-server | grep CONF_FILE
<- (기대: CONF_FILE=/etc/grafana/grafana.ini 를 찾는데 없음)
# → RPM 설치 마지막 단계(POSTTRANS)가 실패해서 설정 파일·폴더·권한이 안 만들어짐
# 조치 1 : 계정·폴더·설정 파일·권한 직접 만들기
[root@monitoring tmp]# id grafana || useradd -r -s /sbin/nologin -d /usr/share/grafana grafana
[root@monitoring tmp]# mkdir -p /etc/grafana/provisioning/{datasources,dashboards,plugins,alerting}
[root@monitoring tmp]# mkdir -p /var/lib/grafana /var/log/grafana
[root@monitoring tmp]# cp /usr/share/grafana/conf/sample.ini /etc/grafana/grafana.ini
<- 전부 ; 주석이라 기본값으로 동작
[root@monitoring tmp]# chown -R root:grafana /etc/grafana
[root@monitoring tmp]# chmod 750 /etc/grafana
[root@monitoring tmp]# chmod 640 /etc/grafana/grafana.ini
[root@monitoring tmp]# chown -R grafana:grafana /var/lib/grafana /var/log/grafana
# 조치 2 : 플러그인 통신 폴더 (/run 은 재부팅하면 지워지므로 tmpfiles 에 등록)
[root@monitoring tmp]# mkdir -p /run/grafana
[root@monitoring tmp]# chown grafana:grafana /run/grafana
[root@monitoring tmp]# chmod 755 /run/grafana
[root@monitoring tmp]# echo "d /run/grafana 0755 grafana grafana -" > /etc/tmpfiles.d/grafana.conf
[root@monitoring tmp]# systemctl daemon-reload
[root@monitoring tmp]# systemctl enable --now grafana-server
[root@monitoring tmp]# systemctl status grafana-server --no-pager
<- (기대: active (running))
[root@monitoring tmp]# ss -tlnp | grep 3000
<- (기대: grafana 가 3000 대기)
```

### 3) 웹 접속 및 비밀번호

```bash
# [monitoring(114)에서 진행]
# PC1 본체 브라우저 : http://10.10.56.114:3000  (https 아님)
# 다른 PC : 그 PC 의 Windows cmd 에서 터널 → 브라우저 http://localhost:3000
# ssh -L 3000:10.10.56.114:3000 root@10.10.0.220
# 처음 로그인 admin / admin → 팀 공용 비밀번호로 변경 (비밀번호는 노션에 적지 않음)
# 비밀번호를 모를 때 초기화
> grafana cli --homepath /usr/share/grafana --config /etc/grafana/grafana.ini \
>   admin reset-admin-password 새비밀번호
[root@monitoring tmp]# systemctl restart grafana-server
```

### 4) Prometheus 연결 + 대시보드 1860

```bash
# [monitoring(114)에서 진행]
# [브라우저] 데이터 소스 = Grafana 가 읽을 기록장 등록
# Connections → Data sources → Add data source → Prometheus
# Prometheus server URL : http://localhost:9090 → Save & test
# 성공 : Successfully queried the Prometheus API.
# ※ 처음엔 목록에 Prometheus 가 없었음 (Missing signature) → 5번 SELinux 처리 후 해결
# [브라우저] 대시보드 = 그래프 배치를 남이 만든 것으로 가져오기
# Dashboards → New → Import → 1860 (Node Exporter Full) → Load → Prometheus 선택 → Import
# Instance localhost:9100 / CPU Busy 3.7% / RAM Used 53.7% (2GiB) / Root FS 23.4%
# 메모리 판단 기준 : 70% 미만 여유 / 70~85% 지켜보기 / 85% 이상 계속 → 증설
# → RAM 53.7% 를 기준값으로 기억 (Loki 추가 후 비교)
```

## 5. Grafana SELinux 최소 권한 처리 (현업 방식)

### 1) 증상 및 원인 확인

```bash
# [monitoring(114)에서 진행]
# 증상 1 : 데이터 소스 화면에 Unsigned plugins ... Missing signature (prometheus, loki, elasticsearch 등 꺼짐)
# 임시 조치 : grafana.ini 에 서명 없는 플러그인 허용 (; 주석 줄을 켬)
[root@monitoring tmp]# sed -i 's/^;allow_loading_unsigned_plugins =.*/allow_loading_unsigned_plugins = prometheus,loki,elasticsearch,mysql/' /etc/grafana/grafana.ini
[root@monitoring tmp]# grep '^allow_loading_unsigned_plugins' /etc/grafana/grafana.ini
[root@monitoring tmp]# systemctl restart grafana-server
# 증상 2 : 플러그인 실행 실패 listen unix /run/grafana/...: bind: permission denied
[root@monitoring tmp]# journalctl -u grafana-server --since "1 min ago" --no-pager | grep -c "permission denied"
<- (기대: 42)
# 원인 확인 : SELinux(경비)가 막았는지
<- getenforce                                                            # (기대: Enforcing (Rocky 기본))
[root@monitoring tmp]# ausearch -m avc -ts recent 2>/dev/null | grep -i grafana | tail -3
# avc: denied { read } ... netstat ... scontext=...grafana_t ... permissive=0
# denied = 막았음 / grafana_t = Grafana 전용 규칙표 / permissive=0 = 기록만이 아니라 실제로 막는 모드
# 이유 : Rocky 의 grafana_t 규칙표는 예전 Grafana 기준 → 최신 13.3 은 플러그인을 별도 프로그램으로 띄우고
# /run/grafana 소켓 생성, /proc/net 읽기를 해서 규칙표 밖 행동으로 차단됨
# 참고 : 직접 설치한 Prometheus·node_exporter 는 unconfined_service_t(규칙표 없음)라 안 막혔음
```

### 2) 1단계 : 잠깐 예외 (기록 모드)

```bash
# [monitoring(114)에서 진행]
# 강의실 방식 = 아래 한 줄로 끝 (Grafana 는 계속 어디든 통과)
# 현업 방식   = 아래 한 줄은 진단용 → 기록을 모아 필요한 권한만 정책으로 만들고 → 예외 해제
# semanage · audit2allow 는 policycoreutils-python-utils 패키지에 있음 (없으면 설치)
[root@monitoring tmp]# which semanage || dnf -y install policycoreutils-python-utils
# grafana_t 만 permissive (기록만, 차단 안 함) → 직접 해제하기 전까지 유지됨 (재부팅해도)
[root@monitoring tmp]# semanage permissive -a grafana_t
[root@monitoring tmp]# semanage permissive -l | grep grafana
[root@monitoring tmp]# systemctl restart grafana-server
# 이 상태에서 브라우저로 Prometheus 연결 + 대시보드 1860 불러오기까지 실제로 사용 → 장부(AVC 로그)에 기록이 쌓임
```

### 3) 2단계 : 출입증 초안 만들기 + 검토

```bash
# [monitoring(114)에서 진행]
# 기록에서 Grafana 가 막혔던 것만 꺼내 정책 초안 생성 (.te 사람이 읽는 파일 / .pp 설치용)
[root@monitoring tmp]# cd /root
[root@monitoring root]# ausearch -m avc -c grafana --raw | audit2allow -M grafana_local
[root@monitoring root]# cat grafana_local.te
# 1) allow grafana_t proc_net_t:file { open read };              → /proc/net(네트워크 정보) 읽기
# 2) allow grafana_t var_run_t:sock_file { create write };       → /run 아래 소켓 파일 만들기
# 3) allow grafana_t websm_port_t:tcp_socket name_connect;       → 9090 접속
# #!!!! This avc can be allowed using the boolean 'grafana_can_tcp_connect_prometheus_port'
# 검토 (그대로 넣지 않음 → 필요 없는 문까지 열릴 수 있음)
# 해결 우선순위 : ① 공식 스위치(boolean) → ② 라벨 복구(restorecon) → ③ 직접 만든 정책 모듈
# 1번 : 읽기만, 필요 → 정책에 남김
# 2번 : 라벨 복구 시도 (5-4)
# 3번 : 공식 스위치 있음 → boolean 으로 해결하고 정책에서 뺌
# (Rocky 에서 9090 은 원래 Cockpit 포트라 websm_port_t 이름표가 붙어 있음)
```

### 4) 검토 반영 : boolean + 라벨 확인

```bash
# [monitoring(114)에서 진행]
# 3번 : 공식 스위치 켜기 (-P : 재부팅해도 유지)
[root@monitoring root]# setsebool -P grafana_can_tcp_connect_prometheus_port on
[root@monitoring root]# getsebool grafana_can_tcp_connect_prometheus_port
<- (기대: --> on)
# 2번 : /run/grafana 라벨(문패) 확인 + 복구 시도
[root@monitoring root]# semanage fcontext -l | grep -i grafana | grep -i run
# /run/grafana(/.*)?  regular file  grafana_var_run_t  → 공식 규칙은 "파일"에만 적용
[root@monitoring root]# ls -Zd /run/grafana
<- (기대: var_run_t)
[root@monitoring root]# restorecon -Rv /run/grafana
[root@monitoring root]# ls -Zd /run/grafana
<- (기대: 그대로 var_run_t → 폴더는 공식 규칙 대상이 아님)
# → 라벨로는 해결 불가 → 2번은 정책에 남김
```

### 5) 3단계 : 검토한 최소 정책 설치

```bash
# [monitoring(114)에서 진행]
# 원본 3줄 중 3번(boolean 으로 해결)을 뺀 2줄만
[root@monitoring root]# cd /root
[root@monitoring root]# cat > grafana_local.te <<'EOF'
> module grafana_local 1.0;
>
> require {
>         type proc_net_t;
>         type var_run_t;
>         type grafana_t;
>         class sock_file { create write };
>         class file { open read };
> }
>
> allow grafana_t proc_net_t:file { open read };
> allow grafana_t var_run_t:sock_file { create write };
> EOF
# .te → .mod → .pp 변환 후 설치
> checkmodule -M -m -o grafana_local.mod grafana_local.te
> semodule_package -o grafana_local.pp -m grafana_local.mod
[root@monitoring root]# semodule -i grafana_local.pp
[root@monitoring root]# semodule -l | grep grafana_local
<- (기대: grafana_local)
```

### 6) 4·5단계 : 예외 해제 + 검증

```bash
# [monitoring(114)에서 진행]
# 예외 해제 → Grafana 도 출입증에 적힌 곳만 다니게
[root@monitoring root]# semanage permissive -d grafana_t
[root@monitoring root]# semanage permissive -l | grep grafana
<- (기대: 아무것도 안 나옴)
<- getenforce                                # (기대: Enforcing 유지)
[root@monitoring root]# systemctl restart grafana-server
# 검증 (조치 후 지속 검증)
[root@monitoring root]# sleep 30
[root@monitoring root]# journalctl -u grafana-server --since "1 min ago" --no-pager | grep -c "permission denied"
<- (기대: 0)
[root@monitoring root]# ausearch -m avc -c grafana -ts recent 2>/dev/null | grep -c denied
<- (기대: 0)
# 브라우저 : Node Exporter Full 그래프가 끊김 없이 이어짐 (Uptime 15.5h → 19.9h) / Save & test 성공
# 되돌리기 : semodule -r grafana_local / 강의실 방식 복귀 : semanage permissive -a grafana_t
# 나중에 Loki·ES 데이터 소스, Slack 알림을 붙이다 다시 막히면 같은 순서로 정책에 한 줄 추가
```

## 6. Loki + Alloy 설치 (114)

### 1) 설치 + Loki 실행

```bash
# [monitoring(114)에서 진행]
# Loki = 로그 창고 (Prometheus 의 로그 버전) / 포트 3100
# Alloy = 각 서버 로그를 Loki 로 나르는 배달원 (Grafana Agent 후속)
# 역할 분담 : node_exporter → Prometheus (지표) / Alloy → Loki (로그) → 둘 다 써도 겹치지 않음
# 4-1 에서 등록한 Grafana 공식 저장소에서 한 번에
[root@monitoring root]# dnf -y install loki alloy
[root@monitoring root]# rpm -q loki alloy
<- (기대: loki-3.7.10-1 / alloy-1.22.0-1)
# Loki 는 기본 설정으로 바로 켜기 (로그 받을 준비)
[root@monitoring root]# systemctl enable --now loki
[root@monitoring root]# sleep 15
[root@monitoring root]# curl -s localhost:3100/ready; echo
# 처음 : Pattern Ingester not ready: waiting for 15s after being ready → 15초 뒤 ready
# 3100 = 다른 서버 Alloy 가 로그를 보낼 문 → 내부망에서만
[root@monitoring root]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.0/24" port port="3100" protocol="tcp" accept'
[root@monitoring root]# firewall-cmd --reload
# Alloy 는 설치만 (어디로 보낼지 설정한 뒤에 켤 예정)
<- systemctl is-active alloy      # (기대: inactive (의도대로))
```

### 2) 확인 (SELinux 1건 분석 · 메모리)

```bash
# [monitoring(114)에서 진행]
# SELinux 차단 1건 → 누가 무엇을
[root@monitoring root]# ausearch -m avc -ts recent 2>/dev/null | grep denied | tail -2
# comm="useradd" denied { create } name=".zprofile" tcontext=...var_lib_t
# 분석 : 패키지가 서비스 계정(loki, alloy)을 만들며 홈 폴더에 로그인 설정 파일을 복사하려다 차단
# 판단 : 서비스 계정은 로그인하지 않으므로 기능 영향 없음 → 조치 없음 (차단 로그도 분석해서 영향 판단 = 관제 업무)
<- id loki; id alloy          # (기대: 둘 다 uid 나옴 → 계정 정상)
# 메모리 (114 = VM 2G → 실제 1.7Gi)
[root@monitoring root]# free -h
# used 966Mi / available 738Mi / Swap 173Mi 사용 시작 (전에는 거의 0)
# → 방이 좁아지기 시작한 신호. Alertmanager 추가 후 Grafana 에서 RAM·Swap 추이 보고 2G → 4G 증설 판단
# (증설 전후 그래프 = 관제로 찾아 해결한 사례)
```

## 7. Alloy → Loki 연결 + Grafana 로그 화면 (114)

### 1) Alloy 설정 + 실행 (114 자기 로그부터)

```bash
# [monitoring(114)에서 진행]
# 흐름 : journal(서버 안 일기장) → Alloy(배달원) → Loki(중앙 도서관, 3100) → Grafana(열람실 화면)
# 먼저 114 안에서만 주고받아 성공 확인 (PC1·PC2 NAT 미구성이어도 가능)
# alloy 계정은 패키지 설치 때 adm · systemd-journal 그룹에 자동 포함 → root 없이 journal 읽기 가능 (최소 권한)
[root@monitoring root]# free -h
<- (기대: 켜기 전 기준 : available 682Mi / Swap 143Mi)
[root@monitoring root]# cp /etc/alloy/config.alloy /etc/alloy/config.alloy.bak
[root@monitoring root]# cat > /etc/alloy/config.alloy <<'EOF'
> // [보낼 곳] 같은 서버의 Loki
> loki.write "local" {
>   endpoint {
>     url = "http://localhost:3100/loki/api/v1/push"
>   }
> }
>
> // [이름표 규칙] 어느 서비스(unit)에서 나온 로그인지 붙이기
> loki.relabel "journal" {
>   forward_to = []
>   rule {
>     source_labels = ["__journal__systemd_unit"]
>     target_label  = "unit"
>   }
> }
>
> // [가져올 곳] journal(모든 서비스 로그)
> loki.source.journal "journal" {
>   forward_to    = [loki.write.local.receiver]
>   relabel_rules = loki.relabel.journal.rules
>   labels        = { job = "journal", host = "monitoring" }
> }
> EOF
[root@monitoring root]# alloy fmt /etc/alloy/config.alloy
<- (기대: 에러 없이 정렬된 설정이 출력되면 문법 통과)
[root@monitoring root]# systemctl enable --now alloy
[root@monitoring root]# systemctl is-active alloy
<- (기대: active)
# 30초 뒤 Loki 에 이름표가 도착했는지
[root@monitoring root]# sleep 30
[root@monitoring root]# curl -s localhost:3100/loki/api/v1/labels; echo
# ["__stream_shard__","host","job","service_name","unit"]  (service_name · __stream_shard__ 는 Loki 가 자동으로 붙임)
[root@monitoring root]# curl -s localhost:3100/loki/api/v1/label/unit/values; echo
# ["alloy.service","grafana-server.service","init.scope","loki.service","rsyslog.service"]
# prometheus.service 가 없는 건 정상 → 평소 로그를 거의 안 쓰고 2시간마다 정리 기록만 남김
[root@monitoring root]# ausearch -m avc -ts recent 2>/dev/null | grep -c denied
<- (기대: 0)
```

### 2) Grafana 에 Loki 연결 + 트러블슈팅 (SELinux)

```bash
# [monitoring(114)에서 진행]
# [PC1 브라우저] http://10.10.56.114:3000
# Connections → Data sources → Add data source → Loki → URL http://localhost:3100 → Save & test
# URL 의 localhost = 114 자신 (Grafana 가 같은 서버의 Loki 에 접속), 내 PC 가 아님
# 증상 : Save & test 실패
[root@monitoring root]# ausearch -m avc -ts recent 2>/dev/null | grep denied | tail -3
# denied { name_connect } comm="gpx_grafana-lok" dest=3100 scontext=...grafana_t tcontext=...unreserved_port_t
# name_connect = 다른 포트로 접속 시도 / gpx_grafana-lok = Grafana 의 Loki 플러그인
# unreserved_port_t = "주인 없는 일반 포트" → grafana_t 출입증 명단에 없어서 차단
# 조치 : 5번 grafana_local 과 같은 방식 (SELinux 는 끄지 않고 필요한 허가만 추가)
[root@monitoring root]# semodule -l | grep -i grafana
<- (기대: grafana / grafana_local (어제 만든 허가 모듈 확인))
[root@monitoring root]# ausearch -m avc -c gpx_grafana-lok | audit2allow -M grafana_loki
[root@monitoring root]# semodule -i grafana_loki.pp
# 확인 : -ts recent(최근 10분)에는 허가 전 기록 2건이 남아 있어서 2 → 허가 이후 시각부터만 세기
[root@monitoring root]# ausearch -m avc -ts 14:04:30 2>/dev/null | grep -c denied
<- (기대: 0)
[root@monitoring root]# cat grafana_loki.te
# allow grafana_t unreserved_port_t:tcp_socket name_connect;     ← 이번에 새로 열린 문
# #!!!! This avc is allowed in the current policy                ← 어제 grafana_local 로 이미 허가된 중복 기록, 영향 없음
# 참고 : 주인 없는 포트 전체 허가라 3100 만 여는 것보다 조금 넓음 → 더 좁히려면 3100 에 전용 이름표(semanage port)
# [브라우저] Explore → 데이터 소스 loki → Code 모드 {host="monitoring"} → Run query → 로그 줄이 나오면 성공
```

### 3) 트러블슈팅 : Loki 자기 디버그 로그 폭증

```bash
# [monitoring(114)에서 진행]
# 증상 : Grafana Explore Logs volume → 막대 하나에 약 5K 줄, 40분 동안 debug 22만 8천 줄
# 내용 : caller=mock.go ... key=collectors/ring 같은 Loki 자기 자신의 DEBUG 로그
# 원인 : Loki 기본 설정 log_level 이 debug(가장 수다스러운 단계)
# → Loki 혼잣말 → journal → Alloy → 다시 Loki 로 저장되는 순환 → 디스크·메모리 낭비 + 진짜 error 가 묻힘
[root@monitoring root]# grep -n log_level /etc/loki/config.yml
[root@monitoring root]# sed -i 's/log_level: debug/log_level: info/' /etc/loki/config.yml
[root@monitoring root]# systemctl restart loki
[root@monitoring root]# sleep 15; curl -s localhost:3100/ready; echo
<- (기대: ready)
# 검증 (Grafana Explore, 시간 범위 = 화면에 보여 줄 범위, 기다리는 시간 아님)
# 재시작 기록 : 14:11:20 "this scheduler is in the ReplicationSet, will now accept requests"
# 14:11:22 "this instance has been chosen to run the compactor, starting compactor"
# Last 5 minutes : 세로축 최대 5K → 30 / debug 0줄 / 5분간 230줄 (info 216, warning 12, unknown 2)
# → 로그량 약 1/100 이하로 감소
# 남은 warn (payload is empty, zero manifests) = 보낼 데이터가 아직 없다는 뜻, 다른 서버 로그가 오면 줄어듦
# 그래프의 뾰족한 막대 = 내가 Run query 누른 조회 기록 (metrics.go:285 query=...) → 정상
```

### 4) 로그 읽는 법 · 검색 팁

```bash
# [monitoring(114)에서 진행]
# systemctl status 아래쪽 Nov 21 13:49:49 ... 줄들 = journal 에서 꺼낸 최근 일기 10줄
# Nov 21 13:49:49   monitoring.cloud.com   grafana[125520]:   logger=... msg="..."
# 언제              어느 서버(host)         누가(unit)            무슨 내용
# 로그는 줄 맨 앞 시각 + 줄 끝 msg="..." 두 곳에 핵심이 있음
# 서비스 시작·중지 기록은 서비스가 아니라 systemd(init.scope)가 대신 씀
> {host="monitoring", unit="init.scope"} |= "node_exporter"
# |= "단어" : 이 단어가 들어간 줄만
# 레벨별로 골라 보기
> {host="monitoring"} | detected_level="error"
# 덤 : systemctl status grafana-server → Memory 510.8M (peak 958M)
# 114 전체(1.7G)의 절반 이상 → CloudWatch·InfluxDB·Jaeger 등 안 쓰는 데이터 소스 플러그인까지 다 떠 있음
# 메모리 부족 시 증설 전에 안 쓰는 플러그인 끄기를 먼저 검토
```

## 8. Alertmanager 설치 (114)

### 1) 왜 Alertmanager 인가

```bash
# [monitoring(114)에서 진행]
# Prometheus = CCTV / Grafana = 모니터 화면 / Alertmanager = 비상벨(조건이 걸리면 Slack 으로 연락)
# 처음엔 Grafana 내장 알림(설치 없음, 메모리 부담 0)으로 하려다 → 강사님 요구로 Alertmanager 로 결정
# Alertmanager 방식              Grafana 내장 알림
# 조건 검사           Prometheus                     Grafana
# 설정 방법           YAML 파일                      화면 클릭
# 볼 수 있는 데이터   Prometheus 지표                Prometheus + Loki 로그
# 추가 설치           필요                           없음
# Grafana 가 죽으면   알림 계속 됨                   알림도 멈춤
# Alertmanager 기능 : 같은 알림 묶기(group) · 반복 간격(repeat) · 점검 중 무음(silence) · 해결 알림(resolved)
```

### 2) 설치 (Prometheus 와 같은 압축 파일 방식)

```bash
# [monitoring(114)에서 진행]
# 설치 전 확인
[root@monitoring root]# free -h
<- (기대: available 682Mi → 기준 300Mi 이상이라 진행)
[root@monitoring root]# systemctl cat prometheus | grep ExecStart
<- (기대: /usr/local/bin/prometheus → 압축 파일 설치였음)
[root@monitoring root]# rpm -q prometheus || echo "rpm 아님"
<- (기대: rpm 아님 → Alertmanager 도 같은 방식으로 맞춤)
[root@monitoring root]# ss -tlnp | grep -E '9093|9094'
<- (기대: 비어 있음 (9093 = Alertmanager, 9094 = 클러스터용))
# 최신 버전 번호를 GitHub 에서 자동으로 → 0.35.0
[root@monitoring root]# VER=$(curl -s https://api.github.com/repos/prometheus/alertmanager/releases/latest | grep -m1 tag_name | cut -d'"' -f4 | tr -d v)
[root@monitoring root]# echo $VER
[root@monitoring root]# cd /tmp
[root@monitoring tmp]# curl -LO https://github.com/prometheus/alertmanager/releases/download/v${VER}/alertmanager-${VER}.linux-amd64.tar.gz
[root@monitoring tmp]# tar xzf alertmanager-${VER}.linux-amd64.tar.gz
[root@monitoring tmp]# cp alertmanager-${VER}.linux-amd64/{alertmanager,amtool} /usr/local/bin/
<- amtool = 설정 검사·테스트 도구
[root@monitoring tmp]# restorecon -v /usr/local/bin/alertmanager /usr/local/bin/amtool
<- SELinux 이름표 정리
[root@monitoring tmp]# useradd --no-create-home --shell /sbin/nologin alertmanager
<- 전용 계정 (최소 권한)
[root@monitoring tmp]# mkdir -p /etc/alertmanager /var/lib/alertmanager
# 처음엔 받는 곳 없이 켜기만 (Slack 은 9번에서) → 한 번에 다 하면 어디서 막혔는지 찾기 어려움
[root@monitoring tmp]# cat > /etc/alertmanager/alertmanager.yml <<'EOF'
> route:
>   receiver: "null"
> receivers:
>   - name: "null"
> EOF
[root@monitoring tmp]# chown -R alertmanager:alertmanager /etc/alertmanager /var/lib/alertmanager
[root@monitoring tmp]# amtool check-config /etc/alertmanager/alertmanager.yml
<- (기대: SUCCESS)
# --cluster.listen-address="" : 1대라서 클러스터 기능(9094) 끔 → 메모리 절약
[root@monitoring tmp]# cat > /etc/systemd/system/alertmanager.service <<'EOF'
> [Unit]
> Description=Prometheus Alertmanager
> After=network-online.target
>
> [Service]
> User=alertmanager
> Group=alertmanager
> ExecStart=/usr/local/bin/alertmanager \
>   --config.file=/etc/alertmanager/alertmanager.yml \
>   --storage.path=/var/lib/alertmanager \
>   --cluster.listen-address=""
> Restart=on-failure
>
> [Install]
> WantedBy=multi-user.target
> EOF
[root@monitoring tmp]# systemctl daemon-reload
[root@monitoring tmp]# systemctl enable --now alertmanager
[root@monitoring tmp]# systemctl is-active alertmanager
<- (기대: active)
[root@monitoring tmp]# curl -s localhost:9093/-/ready; echo
<- (기대: OK)
[root@monitoring tmp]# ss -tlnp | grep 9093
<- (기대: alertmanager 가 9093 (9094 없음 = 클러스터 꺼짐 적용))
[root@monitoring tmp]# ausearch -m avc -ts recent 2>/dev/null | grep -c denied
<- (기대: 0)
[root@monitoring tmp]# free -h
<- (기대: available 682 → 598Mi / Swap 143 → 169Mi (Alloy + Alertmanager 추가 후에도 여유))
```

## 9. Slack 알림 연결 (#알림 채널 · Monitoring Alert 앱)

### 1) Slack 앱 만들기 (Webhook 발급)

```bash
# [monitoring(114)에서 진행]
# Webhook URL = 특정 채널 우편함 주소 → 채널 하나에 묶여 있음, 새 채널이면 새 주소 필요
# 팀 전체 채널(Demo App, 팀장 생성)은 테스트 알림이 쌓이면 방해 → 관제 전용 #알림 채널 + 내 앱으로 분리
# api.slack.com/apps 에는 내가 만든 앱만 보임 (Demo App 은 팀장 것이라 안 보임) → 직접 생성
# 1) Create New App → From scratch 의 Pick features
# (AI agent·Starter app = 챗봇용 기능이 잔뜩 붙음 / Paste a manifest = 설정 파일 방식)
# 2) App name : Monitoring Alert (밑줄 _ 불가 → 띄어쓰기·글자·숫자·대시·괄호만)
# Workspace : DOUZONE_8th_python (loris21 아님)
# 3) Scopes : incoming-webhook 하나만 = "정해진 채널에 메시지 보내기"만 허가 (최소 권한)
# 4) Events : 아무것도 추가 안 함 (보내기만 하면 되고 듣는 기능 불필요)
# 5) Create and Install → 웹후크를 위한 채널 : #알림 → 허용
# 6) Incoming Webhooks → Webhook URL Copy (Channel #알림 / Added By 본인)
# 주의 : 앱 설정 화면 Sample curl 칸에 URL 전체가 보임 → 이 화면 캡처는 가리고 사용
```

### 2) Alertmanager 에 Slack 연결 + 테스트

```bash
# [monitoring(114)에서 진행]
# Webhook URL = 채널 열쇠 → 설정 파일(공개 게시판)이 아니라 잠긴 서랍(별도 파일 600)에 보관
# 설정 파일에는 서랍 위치(api_url_file)만 적음 → 설정 파일은 노션·발표에 그대로 보여 줘도 안전
# (Kibana 토큰을 키스토어에 넣은 것과 같은 원리 : 비밀 값과 설정 분리)
[root@monitoring tmp]# echo 'https://hooks.slack.com/services/****' > /etc/alertmanager/slack_webhook
<- 실제 주소는 노션에 적지 않음
[root@monitoring tmp]# chown alertmanager:alertmanager /etc/alertmanager/slack_webhook
[root@monitoring tmp]# chmod 600 /etc/alertmanager/slack_webhook
<- 주인(alertmanager)만 읽기·쓰기, 나머지 못 봄
[root@monitoring tmp]# cat > /etc/alertmanager/alertmanager.yml <<'EOF'
> route:
>   receiver: slack
>   group_by: ['alertname', 'instance']   # 같은 문제는 묶어서 한 번에
>   group_wait: 30s                       # 처음 알림 전 30초 모아서
>   group_interval: 5m                    # 같은 묶음의 다음 알림(해결 포함)은 최대 5분 간격
>   repeat_interval: 3h                   # 안 풀리면 3시간마다 다시
>
> receivers:
>   - name: slack
>     slack_configs:
>       - api_url_file: /etc/alertmanager/slack_webhook
>         send_resolved: true             # 해결되면 [RESOLVED] 알림도
>         title: '[{{ .Status | toUpper }}] {{ .CommonLabels.alertname }}'
>         text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ "\n" }}{{ end }}'
> EOF
[root@monitoring tmp]# amtool check-config /etc/alertmanager/alertmanager.yml
<- (기대: SUCCESS)
[root@monitoring tmp]# systemctl restart alertmanager
# 가짜 알림을 손으로 울려서 Slack 경로만 먼저 확인 (Prometheus 건드리기 전)
[root@monitoring tmp]# amtool alert add TestAlert2 severity=info instance=monitoring --annotation='summary="알림 채널 연결 테스트"' --alertmanager.url=http://localhost:9093
# 결과 : #알림 에 Monitoring Alert 앱 이름으로 [FIRING] TestAlert2 도착
# (처음 테스트는 전체 채널로 [FIRING] TestAlert → 5분 뒤 [RESOLVED] TestAlert 까지 확인)
# [트러블슈팅]
# ① summary 에 Webhook 주소를 넣고 \ 뒤에 다음 옵션을 같은 줄에 이어 씀
# → amtool: error: required flag --alertmanager.url not provided (실행 안 돼서 주소 노출 없음)
# → 주소는 서랍 파일에만, amtool 은 한 줄로 / \ 는 "다음 줄에 이어짐" 표시라 같은 줄에 쓰면 안 됨
# ② WARN ... moving to a new parser ... unexpected 채널
# → 띄어쓰기 있는 값은 '키="값"' 처럼 따옴표 겹쳐 쓰기 (경고만 뜨고 예전 방식으로 처리는 됨)
```

## 10. Prometheus 알림 규칙 + Alertmanager 연결 (114)

### 1) 규칙 작성 + 연결 + 검증

```bash
# [monitoring(114)에서 진행]
# 손으로 누르던 비상벨을 CCTV(Prometheus)가 알아서 누르게 → 순찰 규칙 2개
[root@monitoring tmp]# cp /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak
[root@monitoring tmp]# mkdir -p /etc/prometheus/rules
[root@monitoring tmp]# cat > /etc/prometheus/rules/alerts.yml <<'EOF'
> groups:
>   - name: server
>     rules:
>       - alert: InstanceDown            # 1분 넘게 응답 없음 (서버 또는 exporter 다운)
>         expr: up == 0
>         for: 1m                        # 잠깐 깜빡임으로 오보 나지 않게 1분 지켜봄
>         labels:
>           severity: critical
>         annotations:
>           summary: "{{ $labels.instance }} ({{ $labels.job }}) 1분 이상 응답 없음"
>
>       - alert: HighMemoryUsage         # 메모리 90% 초과 5분 지속
>         expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 90
>         for: 5m
>         labels:
>           severity: warning
>         annotations:
>           summary: "{{ $labels.instance }} 메모리 사용률 {{ $value | humanize }}%"
> EOF
# prometheus.yml 에 추가한 부분 (전체는 12-3 최종본)
# evaluation_interval: 15s                → 규칙 검사 주기
# alerting.alertmanagers → localhost:9093 → 이상 감지 시 보낼 곳
# rule_files → /etc/prometheus/rules/*.yml
# job "alertmanager" → localhost:9093     → 비상벨 자체도 감시
[root@monitoring tmp]# promtool check config /etc/prometheus/prometheus.yml
# SUCCESS: 1 rule files found / ... is valid / SUCCESS: 2 rules found → 통과해야만 재시작
[root@monitoring tmp]# systemctl restart prometheus
[root@monitoring tmp]# sleep 10
[root@monitoring tmp]# curl -s localhost:9090/api/v1/rules | grep -o '"name":"[A-Za-z]*"'
<- (기대: server / InstanceDown / HighMemoryUsage)
[root@monitoring tmp]# curl -s localhost:9090/api/v1/alertmanagers | grep -o '"url":"[^"]*"'         # http://localhost:9093/api/v2/alerts
[root@monitoring tmp]# curl -s localhost:9090/api/v1/targets | grep -o '"job":"[a-z]*"\|"health":"[a-z]*"'
<- (기대: 3개 모두 up)
# "job" 이 두 번씩 나오는 건 원래 이름표 + 최종 이름표를 둘 다 보여 줘서
<- 정상
# 브라우저 http://10.10.56.114:9090/alerts → 두 규칙 초록색 INACTIVE (= 지금 이상 없음)
# summary 칸의 {{ $labels.instance }} 는 규칙 원문 → Slack 에는 실제 값으로 바뀌어서 감
```

## 11. 장애 테스트 (알림·로그 연결 검증)

### 1) 절차 + 타임라인

```bash
# [monitoring(114)에서 진행]
# 강사님 요구 : 장애 사례를 하나 만들어 장애 유발 → 로그 확인 → 원인 분석 → 조치
# ① 장애 유발
[root@monitoring tmp]# date; systemctl stop node_exporter
# ② 감지 : /alerts → InstanceDown 노란색 PENDING (Active Since 59s, Value 0 = up 0)
# "1분 동안 계속 꺼져 있는지 지켜보는 중" (for: 1m)
# ③ 확정 : 빨간색 FIRING (Active Since 2m 4s) → Alertmanager 로 넘어감
# ④ 알림 : #알림 [FIRING] InstanceDown / localhost:9100 (node) 1분 이상 응답 없음
# ⑤ 원인 분석 (Grafana Explore → Loki, Last 15 minutes)
# {host="monitoring", unit="node_exporter.service"} → No logs found
# → 시작·중지 기록은 systemd(init.scope)가 대신 씀
> {host="monitoring", unit="init.scope"} |= "node_exporter"
# 15:02:43.491 Stopping node_exporter.service - Node Exporter...   → 누군가 멈추라고 명령
# 15:02:43.492 node_exporter.service: Deactivated successfully.    → 에러 없이 정상 종료
# 15:02:43.492 Stopped node_exporter.service - Node Exporter.
# 15:02:43.493 Consumed 6min 48s CPU time, 28.4M memory peak       → 그동안 쓴 자원 결산
# 결론 : 충돌(crash)이 아니라 "관리자 수동 중지"
# ⑥ 조치
[root@monitoring tmp]# date; systemctl start node_exporter
# ⑦ 정상 확인 : /alerts INACTIVE (2) / #알림 [RESOLVED] InstanceDown (복구 후 최대 5분 = group_interval)
# 단계        시각          근거
# 장애 발생   15:02:43      Loki 로그
# 감지        약 15:03      Prometheus Pending
# 확정        약 15:04      Prometheus Firing
# 알림        약 15:04~05   Slack #알림
# 원인 분석   15:08         Loki
# 조치·복구   그 직후       systemctl start → RESOLVED
# FIRING 과 RESOLVED 의 시각 차이 = 장애 지속 시간
# 재발 방지 아이디어 : 작업 전 팀 공유 / 중요 서비스 중지 권한 제한
```

## 12. PC1 서버 6대 관제 등록 (node_exporter 배포)

### 1) 연결 확인 + SSH 키 등록

```bash
# [monitoring(114)에서 진행]
# NAT 미구성 상태(PC1 ↔ PC2 사설 IP 통신 안 됨) → PC1 안의 서버부터
[root@monitoring tmp]# for ip in 101 102 103 104 105 111 112 113; do
[root@monitoring tmp]# ping -c1 -W1 10.10.56.$ip >/dev/null && echo "$ip OK" || echo "$ip FAIL"
[root@monitoring tmp]# done
# 101·104·105·111·112·113 OK / 102·103(Frontend) FAIL → 6대로 진행
# (나중에 ssh root@10.10.56.102 는 접속됨 → ping 만 막혔거나 그때 꺼져 있었음, 다음 작업 때 추가)
# 열쇠 한 쌍 만들고 자물쇠(공개키)만 각 서버에 → 이후 비밀번호 없이 접속 (서버마다 비밀번호 1번)
[root@monitoring tmp]# ls ~/.ssh/id_ed25519.pub 2>/dev/null || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
[root@monitoring tmp]# for ip in 101 104 105 111 112 113; do
[root@monitoring tmp]# ssh-copy-id -o StrictHostKeyChecking=accept-new root@10.10.56.$ip
<- (기대: Number of key(s) added: 1)
[root@monitoring tmp]# done
[root@monitoring tmp]# for ip in 101 104 105 111 112 113; do
[root@monitoring tmp]# echo -n "$ip → "; ssh -o BatchMode=yes root@10.10.56.$ip hostname
[root@monitoring tmp]# done
# haproxy / backend1 / backend2 / kafka1 / kafka2 / kafka3 .cloud.com
# 참고 : 114 열쇠로 팀원 서버에 root 접속 가능 → 팀에 공유
# 네트워크 구조 확인
[root@monitoring tmp]# ip -4 -br addr
# 114     : enp0s3 10.0.2.15 (VirtualBox NAT, 나가기만 가능) / enp0s8 10.10.56.114
# haproxy : enp0s3 10.10.0.220 (강의실망 직접 연결 = PC1 정문) / enp0s8 10.10.56.101
# PC2 정문 = natserver 10.10.0.221 → NAT 구성 = 두 정문을 이어 PC1 ↔ PC2 통신
# 발견 : ssh 102 때 "This host key is known by ... 10.10.56.101"
# → VM 복제로 frontend1 과 haproxy 의 서버 신분증(SSH 호스트 키)이 같음
# → 실습 동작엔 문제없지만 실무에선 가짜 서버 구별 불가 → 개선점 (호스트 키 재생성)
```

### 2) node_exporter 6대 일괄 배포

```bash
# [monitoring(114)에서 진행]
# 114 의 파일·서비스 설정을 그대로 복사 → 다운로드 없이 빠르고 버전(1.9.1) 통일
[root@monitoring tmp]# for ip in 101 104 105 111 112 113; do
[root@monitoring tmp]# echo "=== $ip ==="
[root@monitoring tmp]# scp -q /usr/local/bin/node_exporter /etc/systemd/system/node_exporter.service root@10.10.56.$ip:/tmp/
[root@monitoring tmp]# ssh root@10.10.56.$ip '
    ss -tln | grep -q ":9100 " && echo "  ⚠ 9100 이미 사용 중 (확인 필요)"
    install -m 755 /tmp/node_exporter /usr/local/bin/node_exporter
    install -m 644 /tmp/node_exporter.service /etc/systemd/system/node_exporter.service
    restorecon /usr/local/bin/node_exporter /etc/systemd/system/node_exporter.service
    id node_exporter >/dev/null 2>&1 || useradd -r -s /sbin/nologin node_exporter
    systemctl daemon-reload
    systemctl enable --now node_exporter 2>/dev/null
    if systemctl is-active -q firewalld; then
      firewall-cmd -q --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"10.10.56.0/24\" port port=\"9100\" protocol=\"tcp\" accept"
      firewall-cmd -q --reload
    fi
    echo "  $(hostname): $(systemctl is-active node_exporter)"
  '
[root@monitoring tmp]# done
# 6대 모두 active, 9100 충돌 경고 없음
# 114 에서 실제로 지표를 받아 오는지 (지표 개수)
[root@monitoring tmp]# for ip in 101 104 105 111 112 113; do
[root@monitoring tmp]# echo -n "$ip → "; curl -s -m2 10.10.56.$ip:9100/metrics | grep -c '^node_'
[root@monitoring tmp]# done
# 101 592 / 104·105 630 / 111~113 591~592 (Backend 는 디스크·네트워크 구성 차이로 조금 많음)
```

### 3) Prometheus 등록 (최종 prometheus.yml) + 확인

```bash
# [monitoring(114)에서 진행]
[root@monitoring tmp]# cp /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak2
[root@monitoring tmp]# cat > /etc/prometheus/prometheus.yml <<'EOF'
> global:
>   scrape_interval: 15s
>   evaluation_interval: 15s
>
> alerting:
>   alertmanagers:
>     - static_configs:
>         - targets: ["localhost:9093"]
>
> rule_files:
>   - "/etc/prometheus/rules/*.yml"
>
> scrape_configs:
>   - job_name: "prometheus"
>     static_configs:
>       - targets: ["localhost:9090"]
>
>   - job_name: "node"
>     static_configs:
>       - targets: ["localhost:9100"]
>         labels: { server: "monitoring" }
>       - targets: ["10.10.56.101:9100"]
>         labels: { server: "haproxy" }
>       - targets: ["10.10.56.104:9100"]
>         labels: { server: "backend1" }
>       - targets: ["10.10.56.105:9100"]
>         labels: { server: "backend2" }
>       - targets: ["10.10.56.111:9100"]
>         labels: { server: "kafka1" }
>       - targets: ["10.10.56.112:9100"]
>         labels: { server: "kafka2" }
>       - targets: ["10.10.56.113:9100"]
>         labels: { server: "kafka3" }
>       # Frontend 102·103 : 다음 작업 때 추가
>       # PC2 서버 : NAT 구성 후 추가
>
>   - job_name: "alertmanager"
>     static_configs:
>       - targets: ["localhost:9093"]
> EOF
# && : 문법 검사가 성공해야만 재시작
[root@monitoring tmp]# promtool check config /etc/prometheus/prometheus.yml && systemctl restart prometheus
[root@monitoring tmp]# systemctl is-active prometheus
[root@monitoring tmp]# sleep 20
# 트러블슈팅 : curl 'localhost:9090/api/v1/query?query=up{job="node"}' → 결과 비어 있음
# 원인 : curl 이 주소의 { } 를 "여러 주소 묶음" 기호로 해석 → 요청 자체가 안 감
# 조치 : -G + --data-urlencode 로 특수문자를 주소용 글자로 바꿔서 보냄
[root@monitoring tmp]# curl -sG localhost:9090/api/v1/query --data-urlencode 'query=up{job="node"}' \
| grep -o '"server":"[a-z0-9]*"\|"value":\[[^]]*\]'
# monitoring · haproxy · backend1 · backend2 · kafka1 · kafka2 · kafka3 → 7대 모두 "1" (up)
# InstanceDown · HighMemoryUsage 규칙이 7대 전부에 자동 적용됨
# [브라우저] Grafana → Node Exporter Full → Nodename 목록에 7대 표시
# 그래프가 오른쪽 끝에만 있으면 시간을 Last 15 minutes 로 (수집 시작 15:27)
```

### 4) 관제로 찾은 것 (메모리 · 수집 주기)

```bash
# [monitoring(114)에서 진행]
# 팀원 서버 메모리 (다음 Alloy 설치 판단용, 기준 : 500MB↑ OK / 300~500 주의 / 300↓ 증설 후)
[root@monitoring tmp]# for ip in 101 104 105 111 112 113; do
[root@monitoring tmp]# echo -n "$ip → "; ssh root@10.10.56.$ip "free -m | awk '/Mem/{print \"available \" \$7 \"MB / total \" \$2 \"MB\"}'"
[root@monitoring tmp]# done
# haproxy 101   294MB / 954MB   ⚠
# backend1·2    약 1,090MB / 1.7G
# kafka1·2·3    약 1,240~1,360MB / 3.6G
# 결정 : 팀 VM 메모리는 증설 없이 고정 → haproxy 는 Alloy 없이 node_exporter(지표)만 관제
# haproxy 메모리는 HighMemoryUsage(90% 5분) 알림으로 지켜봄
# (나중 선택지 : haproxy 에 원래 있는 rsyslog 로 114 에 로그 전달 → 메모리 부담 거의 없음)
# Grafana 비교 (Last 15 minutes)
# [관제] haproxy(101) — 메모리 1G 중 68.7% 사용, 여유 약 300MB
# [관제] kafka1(111)  — 메모리 4G 중 65.5% 사용, 여유 약 1.3GB
# → 사용률(%)은 비슷해도 전체 크기가 4배 차이라 실제 여유가 다름 → %와 실제 남은 양을 같이 봐야 함
# backend1 Network 그래프 : Rx enp0s3(인터넷 쪽 수신) 약 1.2Mb/s 봉우리가 15:29 · 15:34 정확히 5분 간격
# → Backend 가 5분마다 서울시 API 에서 도시데이터를 받아 오는 순간
<- Backend 담당 확인 : 5분 주기 맞음
# → 관제 화면만으로 수집이 정상인지 확인 가능 / 봉우리가 사라지면 수집 멈춤 신호
# 다음 아이디어 : Backend 가 10분 넘게 거의 수신이 없으면 #알림 경고 (수집 장애 자동 감지 규칙)
# kafka1 : 내부망(enp0s8)으로 꾸준히 주고받는 흐름 → Kafka 3대 복제 통신
```

## 13. 관제 서버 메모리 정리 (PCP 끄기, 114)

### 1) 메모리 측정 (누가 얼마나 쓰나)

```bash
# [monitoring(114)에서 진행]
# 계기 : 전체 서버 관제(18대)를 하려면 Alloy 를 더 깔아야 함 → 114 가 버틸 수 있는지 먼저 측정
# RSS = 프로그램이 실제로 차지한 메모리 (KB) → /1024 로 MB
[root@monitoring tmp]# ps -eo rss,comm | grep -E 'node_exporter|alloy' | awk '{printf "%s %.0f MB\n", $2, $1/1024}'
# alloy 105 MB / node_exporter 17 MB → Alloy 가 약 6배 무거움
[root@monitoring tmp]# free -h
# total 1.7Gi / available 545Mi / Swap used 168Mi (이미 디스크를 메모리 대신 빌려 쓰는 중)
# 메모리 많이 쓰는 순위 (--sort=-rss : 큰 것부터)
[root@monitoring tmp]# ps -eo rss,comm --sort=-rss | head -8 | awk 'NR==1{print "MB  NAME"; next}{printf "%.0f %s\n", $1/1024, $2}'
# grafana 300 / loki 146 / prometheus 111 / alloy 105 / python3 43 / pmlogger 32 / alertmanager 32
# 판단 : 지표(node_exporter)는 18대 전부, 로그(Alloy)는 필요한 서버만
```

### 2) python3 정체 확인 → PCP 정리

```bash
# [monitoring(114)에서 진행]
# python3 가 무엇인지 먼저 확인 (모르고 끄면 안 됨)
[root@monitoring tmp]# ps -eo pid,rss,args | grep [p]ython3
# firewalld(방화벽) · tuned(성능 설정) → 그대로 둠
# /var/lib/pcp/pmdas/... 3개 → PCP 부품
# PCP = Performance Co-Pilot : Rocky 기본 성능 감시 도구 (Cockpit 짝꿍) → Prometheus 와 역할 중복
# 켜져 있는 PCP 서비스 목록
[root@monitoring tmp]# systemctl list-units --type=service 'pm*' --no-pager
# pmcd(본체) / pmlogger(기록) / pmie(판단) / pmie_farm · pmlogger_farm(예비)
# 끄기 + 부팅 자동 시작 해제 (삭제 아님, 되돌리기 : systemctl enable --now pmcd pmlogger pmie)
[root@monitoring tmp]# systemctl disable --now pmie_farm pmlogger_farm pmie pmlogger pmcd
# Removed '...multi-user.target.wants/pmcd.service' 등 3줄 = 부팅 자동 시작 링크만 지운 것
# 다시 켜 주는 타이머도 끄기
[root@monitoring tmp]# systemctl list-timers --all --no-pager | grep -E 'pm(ie|logger)'
[root@monitoring tmp]# systemctl disable --now pmlogger_check.timer pmlogger_daily.timer pmlogger_farm_check.timer pmie_check.timer pmie_daily.timer pmie_farm_check.timer
# 메시지가 없는 이유 : 타이머는 자동 시작 링크가 원래 없고 PCP 서비스가 켜질 때 따라 켜지는 방식
```

### 3) 결과 확인

```bash
# [monitoring(114)에서 진행]
[root@monitoring tmp]# systemctl list-units --type=service 'pm*' --no-pager
<- (기대: 0 loaded units listed)
[root@monitoring tmp]# ps -eo pid,rss,args | grep [p]ython3
<- (기대: firewalld · tuned 2줄만)
<- systemctl is-active firewalld                            # (기대: active (방화벽 정상))
[root@monitoring tmp]# systemctl list-timers --all --no-pager | grep -E 'pm(ie|logger)'
<- (기대: 아무것도 안 나옴 = 정리됨 (리눅스는 조용하면 성공))
[root@monitoring tmp]# systemctl is-active pmlogger_check.timer pmie_check.timer
<- (기대: inactive 2줄)
[root@monitoring tmp]# free -h
# available 545Mi → 634Mi (+89Mi) / Swap used 168Mi → 135Mi
```

## 14. Frontend 102·103 관제 등록 + haproxy zone 수정

### 1) SSH 키 + 기존 방식 확인 + 설치

```bash
# [monitoring(114)에서 진행]
[root@monitoring tmp]# ssh-copy-id root@10.10.56.102; ssh-copy-id root@10.10.56.103
# 103 의 호스트 키가 101·102 와 같음 → VM 복제로 신분증까지 복사됨 (개선점)
# 이미 깔린 backend1 과 똑같이 맞추려고 방식 확인
[root@monitoring tmp]# ssh root@10.10.56.104 'which node_exporter; systemctl cat node_exporter | grep -E "ExecStart|User"; firewall-cmd --list-ports; firewall-cmd --list-rich-rules'
[root@monitoring tmp]# ssh root@10.10.56.104 'systemctl show -p FragmentPath node_exporter'
<- (기대: /etc/systemd/system/node_exporter.service)
[root@monitoring tmp]# /usr/local/bin/node_exporter --version | head -1
<- (기대: 1.9.1)
<- scp root@10.10.56.104:/etc/systemd/system/node_exporter.service /tmp/   # 104 → 114 (114 가 키를 다 가진 중간 전달자)
<- 말로 들은 상태를 명령으로 확인
<- H=10.10.56.102      # 103 때는 이 줄만 바꿈
[root@monitoring tmp]# ssh root@$H 'systemctl is-active firewalld'
<- (기대: inactive (102·103 둘 다 방화벽 꺼짐 → 팀 공유))
[root@monitoring tmp]# scp /usr/local/bin/node_exporter root@$H:/usr/local/bin/
[root@monitoring tmp]# scp /tmp/node_exporter.service root@$H:/etc/systemd/system/
[root@monitoring tmp]# ssh root@$H 'useradd -r -s /sbin/nologin node_exporter 2>/dev/null; restorecon -v /usr/local/bin/node_exporter; systemctl daemon-reload; systemctl enable --now node_exporter; systemctl is-active node_exporter'
[root@monitoring tmp]# curl -s http://$H:9100/metrics | grep "^node_uname_info"     # (기대: nodename="frontend1.cloud.com")
```

### 2) Prometheus 등록 + 확인 방법 정리

```bash
# [monitoring(114)에서 진행]
[root@monitoring tmp]# cp -p /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak-1122
# 34번 줄 메모(# Frontend 102·103 ...)를 2대 등록으로 바꾸기 (c\ = 줄 바꾸기)
[root@monitoring tmp]# sed -i '34c\      - targets: ["10.10.56.102:9100"]\n        labels: { server: "frontend1" }\n      - targets: ["10.10.56.103:9100"]\n        labels: { server: "frontend2" }' /etc/prometheus/prometheus.yml
[root@monitoring tmp]# sed -n '18,40p' /etc/prometheus/prometheus.yml
<- (기대: 들여쓰기 눈으로 확인)
[root@monitoring tmp]# promtool check config /etc/prometheus/prometheus.yml
<- (기대: SUCCESS 일 때만 적용)
[root@monitoring tmp]# systemctl kill -s HUP prometheus
<- 끄지 않고 설정만 다시 읽기 (수집 안 끊김)
# job 별 up 개수 ("health up 9" 는 서버 9대가 아니라 순찰 대상 9개 = node 7 + prometheus + alertmanager)
# grep + paste 로 세면 "job" 이 대상마다 2번 있어 짝이 어긋남 → JSON 을 python 으로 읽어서 세기
[root@monitoring tmp]# curl -s localhost:9090/api/v1/targets | python3 -c '
import sys, json, collections
d = json.load(sys.stdin)
c = collections.Counter((t["labels"]["job"], t["health"]) for t in d["data"]["activeTargets"])
for (job, health), n in sorted(c.items()):
    print(job.ljust(15), health.ljust(6), n)
'
# 결과 : node up 8 / down 1 → down 인 대상과 이유
[root@monitoring tmp]# curl -s localhost:9090/api/v1/targets | python3 -c '
import sys, json
for t in json.load(sys.stdin)["data"]["activeTargets"]:
    if t["health"] != "up":
        print(t["labels"].get("server"), t["labels"]["instance"], "|", t["lastError"])
'
# haproxy 10.10.56.101:9100 | ... connect: no route to host
```

### 3) 트러블슈팅 : haproxy zone 불일치

```bash
# [monitoring(114)에서 진행]
[root@monitoring tmp]# ping -c 2 10.10.56.101
<- (기대: 응답 옴 (서버는 살아 있음))
[root@monitoring tmp]# ssh root@10.10.56.101 'systemctl is-active node_exporter firewalld; firewall-cmd --list-rich-rules; firewall-cmd --permanent --list-rich-rules'
# active / active / 9100 규칙 있음 (임시·영구 둘 다) → 겉보기엔 정상
[root@monitoring tmp]# curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.56.101:9100/metrics
<- (기대: 000 (실패))
# ※ 처음에 curl ... | head -1; echo "exit=$?" 로 확인 → exit=0 은 head 의 결과라 성공처럼 보임
[root@monitoring tmp]# ssh root@10.10.56.101 'firewall-cmd --get-active-zones; firewall-cmd --get-default-zone'
<- 확인 방법 오류
# external : enp0s3 / internal : enp0s8 / public (default, 랜카드 없음)
# 원인 : 9100 규칙은 public zone 에 있는데 114 요청은 enp0s8 = internal zone 규칙을 따름 → 거절 = no route to host
> arping -c 3 -I enp0s8 10.10.56.101                         # (기대: MAC 1종류 → IP 충돌은 아님)
[root@monitoring tmp]# ssh root@10.10.56.101 'firewall-cmd --permanent --zone=internal --add-rich-rule="rule family=ipv4 source address=10.10.56.0/24 port port=9100 protocol=tcp accept"; firewall-cmd --reload; firewall-cmd --zone=internal --list-rich-rules'
[root@monitoring tmp]# curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.56.101:9100/metrics
<- (기대: 200)
# 결과 : node up 9 (PC1 전체)
```

## 15. Alloy 5대 → Loki (backend1·2, kafka1·2·3)

### 1) 사전 확인

```bash
# [monitoring(114)에서 진행]
[root@monitoring ~]# rpm -q alloy; ls /etc/yum.repos.d/ | grep -i grafana
<- (기대: alloy-1.22.0-1 / grafana.repo → dnf 로 설치했음)
[root@monitoring ~]# cat /etc/alloy/config.alloy                                 # (기대: journal → localhost:3100 / host="monitoring")
[root@monitoring ~]# firewall-cmd --get-active-zones
<- (기대: public 하나에 랜카드 2개 (zone 함정 없음))
[root@monitoring ~]# firewall-cmd --list-rich-rules | grep 3100
<- (기대: 이미 있음 (ALREADY_ENABLED))
[root@monitoring ~]# for h in 104 105 111 112 113; do echo -n "$h: "; ssh root@10.10.56.$h "free -m | awk 'NR==2{print \"available \"\$7\" MB\"}'"; done
# 5대 모두 available 약 1GB → Alloy(약 100MB) 충분
```

### 2) 1대 먼저 검증 → 나머지 4대 반복

```bash
# [monitoring(114)에서 진행]
# 1대로 끝까지 확인한 뒤 반복 (처음부터 5대 동시에 하면 틀렸을 때 5번 고쳐야 함)
[root@monitoring ~]# for pair in 104:backend1 105:backend2 111:kafka1 112:kafka2 113:kafka3; do
[root@monitoring ~]# H=10.10.56.${pair%%:*}; N=${pair##*:}
<- ${pair%%:*} = 앞(104) / ${pair##*:} = 뒤(backend1)
[root@monitoring ~]# echo "===== $N ($H) ====="
[root@monitoring ~]# scp -q /etc/yum.repos.d/grafana.repo root@$H:/etc/yum.repos.d/
[root@monitoring ~]# ssh root@$H 'dnf install -y alloy-1.22.0 >/dev/null 2>&1 && rpm -q alloy'
<- 114 와 같은 버전 고정
# 114 설정을 본떠서 보낼 곳(114)과 host 이름표만 바꾸기
[root@monitoring ~]# sed -e 's#http://localhost:3100#http://10.10.56.114:3100#' \
-e "s#host = \"monitoring\"#host = \"$N\"#" \
-e 's#같은 서버의 Loki#관제 서버(114)의 Loki#' \
/etc/alloy/config.alloy > /tmp/config-$N.alloy
[root@monitoring ~]# grep -o 'host = "[^"]*"' /tmp/config-$N.alloy
[root@monitoring ~]# scp -q /tmp/config-$N.alloy root@$H:/etc/alloy/config.alloy
[root@monitoring ~]# ssh root@$H 'systemctl enable --now alloy 2>/dev/null; sleep 5; systemctl is-active alloy'
[root@monitoring ~]# done
# 5대 모두 alloy-1.22.0-1 / host 이름 / active
```

### 3) 확인 (이름표 + 실제로 계속 들어오는지)

```bash
# [monitoring(114)에서 진행]
[root@monitoring ~]# curl -s "localhost:3100/loki/api/v1/label/host/values"; echo
# ["backend1","backend2","kafka1","kafka2","kafka3","monitoring"]
# 이름표는 한 번만 와도 생김 → 최근 5분 줄 수로 계속 들어오는지
# (셸 작은따옴표 안에서 \" 는 파이썬 f-string 오류 → 변수로 꺼내서 출력)
[root@monitoring ~]# curl -sG localhost:3100/loki/api/v1/query --data-urlencode 'query=sum by (host) (count_over_time({job="journal"}[5m]))' | python3 -c '
import sys, json
for r in json.load(sys.stdin)["data"]["result"]:
    host = r["metric"]["host"]; n = r["value"][1]
    print(host.ljust(12), n)
'
# backend1 25 / backend2 23 / kafka1 5 / kafka2 3 / kafka3 5 / monitoring 102
# Kafka 가 너무 적음 → 의심 : Kafka 로그가 journal 이 아니라 파일에 쌓이나?
[root@monitoring ~]# curl -sG localhost:3100/loki/api/v1/query --data-urlencode 'query=sum by (host, unit) (count_over_time({host=~"kafka1|backend1"}[30m]))' | python3 -c '
import sys, json
for r in json.load(sys.stdin)["data"]["result"]:
    m = r["metric"]; print(m.get("host","").ljust(10), m.get("unit","(없음)").ljust(30), r["value"][1])
'
# backend1 fastapi.service 108 / kafka1 kafka.service 20 · connect.service 1
[root@monitoring ~]# ssh root@10.10.56.111 'ls -la /opt/kafka/logs/; systemctl list-units --type=service | grep -i kafka'
# logs 폴더 없음 → Kafka 는 journal 에만 기록 → 데이터가 거의 안 흘러서 조용했던 것
<- 정상
# session-*.scope = 우리가 SSH 로 들어간 기록 → 장애 분석 땐 unit="fastapi.service" 처럼 골라서 보기
```

## 16. PC2 9대 관제 등록 (NAT 포트 포워딩)

### 1) 구조 이해 (왜 포트 포워딩인가)

```bash
# [monitoring(114)에서 진행]
# PC1 과 PC2 는 안쪽 IP 가 겹침 : 10.10.56.111 = PC1 kafka1 / PC2 elasticsearch
# → 114 에서 56.111 을 부르면 kafka1 로 감 → PC2 는 natserver 바깥 주소(10.10.0.221) + 포트 로 부름
# natserver : 바깥 enp0s3 10.10.0.221 (external zone) / 안쪽 enp0s8 10.10.56.200 (internal zone)
# masquerade : PC1 손님이 natserver 를 지나면 보낸 사람 주소가 200 으로 바뀜 → PC2 방화벽은 200 을 허용해야 함
[root@monitoring ~]# ssh root@10.10.0.221 'firewall-cmd --get-active-zones; firewall-cmd --list-all --zone=external'
# 팀원 기존 규칙 : 9200→56.111:9200(ES) · 5601→56.112:5601(Kibana) · 3306→104 · 3307→105:3306 · 27017~27019 · 6379
# node_exporter 는 서버마다 전부 9100 → 바깥 창구 번호로 구분
# 규칙 : 바깥 창구 = 9000 + IP 끝자리 (9101~9106, 9111, 9112) / natserver 자신 = 9100
```

### 2) natserver · ES · Kibana (3대)

```bash
# [monitoring(114)에서 진행]
[root@monitoring ~]# ssh-copy-id root@10.10.0.221
[root@monitoring ~]# ssh root@10.10.0.221 'for h in 111 112; do echo -n "56.$h:9100 → "; curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.56.$h:9100/metrics; done'
# 200 / 200 (ES·Kibana node_exporter 는 Elasticsearch 3번에서 설치해 둠)
[root@monitoring ~]# N=10.10.0.221
[root@monitoring ~]# scp /usr/local/bin/node_exporter root@$N:/usr/local/bin/
[root@monitoring ~]# scp /tmp/node_exporter.service root@$N:/etc/systemd/system/
[root@monitoring ~]# ssh root@$N 'useradd -r -s /sbin/nologin node_exporter 2>/dev/null; restorecon /usr/local/bin/node_exporter; systemctl daemon-reload; systemctl enable --now node_exporter; systemctl is-active node_exporter'
# 팀원 서버 → 방화벽 백업 후 추가만 (바깥 랜카드 = external zone 지정)
[root@monitoring ~]# ssh root@$N 'cp -a /etc/firewalld/zones/external.xml /root/external.xml.bak-1122 && echo backup-ok
firewall-cmd --permanent --zone=external --add-rich-rule="rule family=ipv4 source address=10.10.0.0/24 port port=9100 protocol=tcp accept"
firewall-cmd --permanent --zone=external --add-forward-port=port=9111:proto=tcp:toport=9100:toaddr=10.10.56.111
firewall-cmd --permanent --zone=external --add-forward-port=port=9112:proto=tcp:toport=9100:toaddr=10.10.56.112
firewall-cmd --reload
firewall-cmd --zone=external --list-forward-ports | grep 9100'
[root@monitoring ~]# for p in 9100 9111 9112; do echo -n "221:$p → "; curl -s -m 3 http://$N:$p/metrics | grep -o 'nodename="[^"]*"'; done
# natserver / elasticsearch / kibana → 같은 주소, 포트만 다르면 다른 서버
```

### 3) 트러블슈팅 : SSH 호스트 키 경고 → PC2 전용 별명

```bash
# [monitoring(114)에서 진행]
# ssh-copy-id -o ProxyJump=root@10.10.0.221 root@10.10.56.101 → WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
# 원인 : known_hosts(주소록)에 PC1 의 56.101~105 신분증이 있는데, 같은 주소의 PC2 서버로 가서 신분증이 다름 (공격 아님)
# known_hosts 의 101~105 줄을 지우면 PC1 기록이 사라짐 → PC2 는 별명 + 전용 주소록으로 분리
[root@monitoring ~]# cat >> ~/.ssh/config <<'EOF'
>
> # ===== PC2 (natserver 경유, PC1과 IP가 겹쳐서 주소록 분리) =====
> Host pc2-mongo1
>     HostName 10.10.56.101
> Host pc2-mongo2
>     HostName 10.10.56.102
> Host pc2-mongo3
>     HostName 10.10.56.103
> Host pc2-maria1
>     HostName 10.10.56.104
> Host pc2-maria2
>     HostName 10.10.56.105
> Host pc2-redis
>     HostName 10.10.56.106
> Host pc2-*
>     User root
>     ProxyJump root@10.10.0.221
>     UserKnownHostsFile ~/.ssh/known_hosts_pc2
> EOF
[root@monitoring ~]# chmod 600 ~/.ssh/config
<- for n in mongo1 mongo2 mongo3 maria1 maria2 redis; do ssh-copy-id pc2-$n; done   # yes + 팀 공통 비밀번호
# PC2 101~105 도 신분증이 모두 같음 (VM 복제) → 개선점
[root@monitoring ~]# for n in mongo1 mongo2 mongo3 maria1 maria2 redis; do
[root@monitoring ~]# echo -n "pc2-$n → "
[root@monitoring ~]# ssh pc2-$n 'echo -n "$(hostname) | fw=$(systemctl is-active firewalld) | zone="; firewall-cmd --get-zone-of-interface=enp0s8 2>/dev/null || echo "-"'
[root@monitoring ~]# done
# mongodb1~3 · mariadb1~2 : active / public  |  redisdb : inactive / -
```

### 4) DB 6대 설치 + 창구 추가 (reload 없이)

```bash
# [monitoring(114)에서 진행]
# firewall-cmd --reload 는 영구 저장 안 된 임시 규칙을 지움 → 팀원이 테스트 중인 규칙이 사라질 수 있음
# → "지금 적용" 과 "영구 저장" 을 따로 한 번씩 넣어서 reload 안 함
[root@monitoring ~]# for n in mongo1 mongo2 mongo3 maria1 maria2 redis; do
[root@monitoring ~]# scp -q /usr/local/bin/node_exporter pc2-$n:/usr/local/bin/
[root@monitoring ~]# scp -q /tmp/node_exporter.service pc2-$n:/etc/systemd/system/
[root@monitoring ~]# ssh pc2-$n 'useradd -r -s /sbin/nologin node_exporter 2>/dev/null; restorecon /usr/local/bin/node_exporter; systemctl daemon-reload; systemctl enable --now node_exporter 2>/dev/null
  if systemctl is-active -q firewalld; then
    R="rule family=ipv4 source address=10.10.56.0/24 port port=9100 protocol=tcp accept"
    firewall-cmd --zone=public --add-rich-rule="$R" >/dev/null
    firewall-cmd --permanent --zone=public --add-rich-rule="$R" >/dev/null
    FW=rule-added
  else FW=fw-off; fi
  echo "$(hostname) | node_exporter=$(systemctl is-active node_exporter) | $FW"'
[root@monitoring ~]# done
# 6대 active / redis 만 fw-off
[root@monitoring ~]# ssh root@10.10.0.221 'for i in 1 2 3 4 5 6; do
  F="port=910$i:proto=tcp:toport=9100:toaddr=10.10.56.10$i"
  firewall-cmd --zone=external --add-forward-port=$F >/dev/null
  firewall-cmd --permanent --zone=external --add-forward-port=$F >/dev/null
done
echo "[지금 적용]"; firewall-cmd --zone=external --list-forward-ports | grep -c "toport=9100"
echo "[영구 저장]"; firewall-cmd --permanent --zone=external --list-forward-ports | grep -c "toport=9100"'
# 8 / 8 (9111·9112 + 9101~9106) → 양쪽에 빠짐없이 들어감
[root@monitoring ~]# for p in 9101 9102 9103 9104 9105 9106; do echo -n "221:$p → "; curl -s -m 3 http://10.10.0.221:$p/metrics | grep -o 'nodename="[^"]*"'; done
# mongodb1~3 · mariadb1~2 OK / 9106(redis) 응답 없음
```

### 5) 트러블슈팅 : redis 는 iptables 로 직접 막고 있음

```bash
# [monitoring(114)에서 진행]
[root@monitoring ~]# ssh pc2-redis 'ss -ltnp | grep 9100'
<- (기대: *:9100 LISTEN (node_exporter 정상))
[root@monitoring ~]# ssh root@10.10.0.221 'curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.56.106:9100/metrics'
<- (기대: 000)
[root@monitoring ~]# ssh pc2-redis 'nft list ruleset'
# policy drop (명단에 없으면 거절) / 22 · 200→6379 허용 / PC1 IP(104·105·111~113)→6379 · 114→9121 (packets 0)
# → PC1 손님은 natserver 를 지나며 200 으로 바뀌므로 PC1 IP 규칙은 한 번도 안 쓰임 (팀 공유)
# Warning: table ip filter is managed by iptables-nft → iptables 명령으로 다루기
[root@monitoring ~]# ssh pc2-redis 'systemctl is-enabled iptables; ls -l /etc/sysconfig/iptables'
<- enabled / 파일 있음
# 저장 명령은 지금 규칙 전체를 덮어씀 → 백업 + 지금 규칙과 저장본이 같은지 먼저 비교
[root@monitoring ~]# ssh pc2-redis 'cp -p /etc/sysconfig/iptables /root/iptables.bak-1122 && echo backup-ok
diff <(iptables-save | grep -v "^#" | sed "s/\[[0-9]*:[0-9]*\]//") <(grep -v "^#" /etc/sysconfig/iptables | sed "s/\[[0-9]*:[0-9]*\]//") && echo SAME'
# backup-ok / SAME → 팀원이 저장 안 한 변경 없음
[root@monitoring ~]# ssh pc2-redis 'iptables -A INPUT -s 10.10.56.200 -p tcp --dport 9100 -j ACCEPT
iptables-save > /etc/sysconfig/iptables
grep 9100 /etc/sysconfig/iptables'
# -A INPUT -s 10.10.56.200/32 -p tcp -m tcp --dport 9100 -j ACCEPT
[root@monitoring ~]# curl -s -m 3 http://10.10.0.221:9106/metrics | grep -o 'nodename="[^"]*"'     # redisdb.cloud.com
```

### 6) Prometheus 등록 → 18 / 18

```bash
# [monitoring(114)에서 진행]
[root@monitoring ~]# cp -p /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak-1122-2
# 메모 줄(# PC2 서버: NAT 구성 후 추가)을 찾아서 3대로 바꾸기 (줄 번호가 밀려서 문구로 찾음)
[root@monitoring ~]# sed -i '/# PC2 서버: NAT 구성 후 추가/c\      - targets: ["10.10.0.221:9100"]\n        labels: { server: "natserver" }\n      - targets: ["10.10.0.221:9111"]\n        labels: { server: "elasticsearch" }\n      - targets: ["10.10.0.221:9112"]\n        labels: { server: "kibana" }' /etc/prometheus/prometheus.yml
[root@monitoring ~]# cp -p /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.bak-1122-3
# kibana 줄 뒤에 DB 6대 덧붙이기 (a\ = 뒤에 추가)
[root@monitoring ~]# sed -i '/server: "kibana"/a\      - targets: ["10.10.0.221:9101"]\n        labels: { server: "mongodb1" }\n      - targets: ["10.10.0.221:9102"]\n        labels: { server: "mongodb2" }\n      - targets: ["10.10.0.221:9103"]\n        labels: { server: "mongodb3" }\n      - targets: ["10.10.0.221:9104"]\n        labels: { server: "mariadb1" }\n      - targets: ["10.10.0.221:9105"]\n        labels: { server: "mariadb2" }\n      - targets: ["10.10.0.221:9106"]\n        labels: { server: "redis" }' /etc/prometheus/prometheus.yml
[root@monitoring ~]# sed -n '/job_name: "node"/,/job_name: "alertmanager"/p' /etc/prometheus/prometheus.yml
[root@monitoring ~]# promtool check config /etc/prometheus/prometheus.yml && systemctl kill -s HUP prometheus
[root@monitoring ~]# sleep 20
# 14-2 의 python 집계 → alertmanager up 1 / node up 18 / prometheus up 1
# 알림 규칙(InstanceDown · HighMemoryUsage)은 job 단위라 새 서버에도 자동 적용
```

## 17. 로그 분석 사례 ② 정제 실패 14만 건 (DLQ)

### 1) 발견 → 원인 → 근거

```bash
# [monitoring(114)에서 진행]
# [발견] Grafana Explore(Loki) 에서 24시간 에러를 서버(host)별로 집계
# → 99.9% 가 kafka1~3, 11/23 21:15~21:35 에 "AREA_CD 없음" 약 14만 건
# (집계 쿼리 원문은 Grafana Explore 기록에서 확인 후 보완)
# [원인 확인] 원본 토픽 맨 앞 메시지 1건 꺼내 보기 (kafka1)
[root@monitoring ~]# ssh root@10.10.56.111 "/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic citydata.raw --from-beginning --max-messages 1 2>/dev/null | head -c 600"
# 처음(테스트) : {"area":"강남역","lvl":"붐빔"}             → AREA_CD 없음 → 정제 실패 → DLQ
# 최근(실제)   : {"area_cd":"POI130","data":{"CITYDATA":{"AREA_CD":"POI130",...}}} → 정상
# → 정제 컨슈머가 처음 켜지며 토픽을 처음부터 읽었고, 앞쪽 약 14만 건이 개발 초기 테스트 메시지
# [근거] DLQ(citydata.dlq) 139,926 건 = 로그 에러 수와 일치
[root@monitoring ~]# ssh root@10.10.56.111 '/opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.dlq'
# [결과] DLQ 덕분에 데이터 손실·파이프라인 중단 없음, 테스트 메시지를 다 처리한 21:35 이후 정상
# [개선] 테스트 데이터는 별도 토픽 / 운영 컨슈머 시작 위치 관리 / 에러·DLQ 급증 시 Slack 알림
```

## 18. 장애 시연 녹화 (backend1 fastapi 중지 → 복구)

### 1) 시연 스크립트 + 순서

```bash
# [monitoring(114)에서 진행]
# 강사님 요구 : 장애 유발 → 탐지 → 알림 → 로그로 원인 → 조치 → 복구 를 영상으로
# backend1 만 멈춤 (backend2 는 그대로라 서비스 전체는 안 멈춤) → 시작 전 단톡 공지
# Grafana 주석(annotation) = 그래프 위 빨간 점선 메모 → API 토큰은 파일에 보관 (노션에 값 안 적음)
[root@monitoring ~]# cat > /root/demo.sh <<'EOF'
> #!/bin/bash
> TOKEN=$(cat /root/.grafana_token)
> note(){ curl -s -X POST http://localhost:3000/api/annotations -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d "{\"text\":\"$1\",\"tags\":[\"incident\"]}"; echo; }
> case "$1" in
>   start) note "장애 시연 시작: backend1 fastapi 중지"
>          ssh root@10.10.56.104 "systemctl stop fastapi"
>          echo "장애 시작: $(date +%H:%M:%S)";;
>   fix)   ssh root@10.10.56.104 "systemctl start fastapi && systemctl is-active fastapi"
>          note "복구: backend1 fastapi 재시작"
>          echo "복구: $(date +%H:%M:%S)";;
>   *)     echo "사용법: bash /root/demo.sh start | fix";;
> esac
> EOF
[root@monitoring ~]# chmod +x /root/demo.sh
[root@monitoring ~]# bash /root/demo.sh start      # {"id":4,"message":"Annotation added"} / 장애 시작: 19:05:08
# 탐지 : 대시보드 backend1 빨간 구간 + 빨간 점선 (10초 안팎)
# 알림 : Slack [FIRING] ApiDown backend1 (약 1분 뒤)
# 원인 : Explore {job="journal", host="backend1"} |= "Stopped" → Stopped FastAPI Backend Service
[root@monitoring ~]# bash /root/demo.sh fix
<- active → 초록 복귀 → Slack [RESOLVED] (최대 5분)
# 영상 : 장애시연_영상_backend1중지복구.mp4
# [트러블슈팅] 프롬프트([root@monitoring ~]#)까지 같이 붙여 넣으면 command not found 가 줄줄이 나옴
# → 명령 줄만 복사, 결과 줄은 붙여 넣지 않기
```

## 19. 서비스 관제 : 명소 조회 수 패널 (Loki)

### 1) 왜 · 무엇

```bash
# [브라우저(Grafana)에서 진행]
# 클릭 기록(click.events)이 11/26 18:06 이후 안 들어와서, 백엔드 접속 로그로 대신 셈
# 기준 : backend 로그 중 GET /api/places/POI... (명소 상세 조회) 줄 개수
# 표시 : 막대(시간별) + 기간 합계
# 확인 : Explore 에서 같은 조건으로 줄을 직접 몇 개 열어 보고, 브라우저에서 명소 1곳을 눌러 숫자가 1 늘어나는지
# (패널 쿼리 원문은 Grafana 패널 Edit 에서 복사해 보완)
```

## 20. node_exporter systemd 수집 켜기 (18대)

### 1) 추가 설정 파일(drop-in) 만들기 + 1대 시험

```bash
# [monitoring(114)에서 진행]
# node_exporter 는 기본으로 CPU·메모리만 → systemd 수집을 켜면 "서비스가 켜져 있나" 도 보고
# 새 포트·새 프로그램 없이 이미 수집 중인 9100 그대로
# 원본 서비스 파일은 안 고치고 옆에 작은 파일만 덧붙임 → 문제 생기면 그 파일만 지우면 원래대로
[root@monitoring ~]# cat > /tmp/node_exporter-systemd.conf <<'EOF'
> [Service]
> ExecStart=
> ExecStart=/usr/local/bin/node_exporter --collector.systemd --collector.systemd.unit-include=(haproxy|nginx|fastapi|kafka|connect|redis-writer|prometheus|grafana-server|loki|alertmanager|alloy|mariadb|mongod|redis|elasticsearch|kibana)[.]service
> EOF
# ExecStart= 빈 줄 = 원래 실행 줄 지우기 / [.]service = 점을 글자 그대로 찾기
# 서버에 없는 서비스 이름은 그냥 무시됨 → 18대 공통 파일 1개
<- H=10.10.56.105      # backend2 로 먼저 시험
[root@monitoring ~]# ssh root@$H 'mkdir -p /etc/systemd/system/node_exporter.service.d'
[root@monitoring ~]# scp /tmp/node_exporter-systemd.conf root@$H:/etc/systemd/system/node_exporter.service.d/systemd.conf
[root@monitoring ~]# ssh root@$H 'systemctl daemon-reload && systemctl restart node_exporter && systemctl is-active node_exporter'
[root@monitoring ~]# curl -s http://$H:9100/metrics | grep 'node_systemd_unit_state' | grep 'state="active"'
# node_systemd_unit_state{name="fastapi.service",state="active"} 1 → 켜져 있음 (끄면 0)
```

### 2) 나머지 17대 + 확인

```bash
# [monitoring(114)에서 진행]
# 단톡 공지 : node_exporter 만 재시작 (1초, DB·서비스는 안 건드림)
[root@monitoring ~]# mkdir -p /etc/systemd/system/node_exporter.service.d
[root@monitoring ~]# cp /tmp/node_exporter-systemd.conf /etc/systemd/system/node_exporter.service.d/systemd.conf
[root@monitoring ~]# systemctl daemon-reload && systemctl restart node_exporter && systemctl is-active node_exporter
[root@monitoring ~]# for h in 10.10.56.101 10.10.56.102 10.10.56.103 10.10.56.104 \
10.10.56.111 10.10.56.112 10.10.56.113 \
10.10.0.221 pc2-maria1 pc2-maria2 pc2-mongo1 pc2-mongo2 pc2-mongo3 pc2-redis pc2-es pc2-kibana; do
[root@monitoring ~]# echo -n "$h → "
[root@monitoring ~]# ssh root@$h 'mkdir -p /etc/systemd/system/node_exporter.service.d' \
&& scp -q /tmp/node_exporter-systemd.conf root@$h:/etc/systemd/system/node_exporter.service.d/systemd.conf \
&& ssh root@$h 'systemctl daemon-reload && systemctl restart node_exporter && echo "$(hostname) $(systemctl is-active node_exporter)"'
[root@monitoring ~]# done
# pc2-es · pc2-kibana 는 비밀번호를 물음 → ssh-copy-id pc2-es; ssh-copy-id pc2-kibana 로 키 등록
# 서버별 보고하는 서비스 (16종 / 32개)
# monitoring : prometheus · grafana-server · loki · alertmanager · alloy / haproxy : haproxy / frontend1·2 : nginx
# backend1·2 : fastapi · alloy / kafka1~3 : kafka · connect · redis-writer · alloy
# mariadb1·2 : mariadb / mongodb1~3 : mongod / redis : redis / elasticsearch · kibana / natserver : 없음(서버 생존만)
```

## 21. 서버 관제 : 서비스 상태 타임라인 패널

### 1) 패널 설정

```bash
# [브라우저(Grafana)에서 진행]
# Grafana 서버 관제 대시보드 → "이 대시보드 읽는 법" 줄 안에 추가
# 쿼리 : node_systemd_unit_state{state="active"}     (1 = 켜짐 / 0 = 꺼짐)
# 시각화 : State timeline
# 기준선(Thresholds) : 1 → 초록 1 이상 = 켜짐 / 빨강 1 미만 = 꺼짐
# 범례 이름 : {{server}} / {{name}}  → 예) backend1 / fastapi.service
# 읽는 법 : 서비스 다운 = 빨강 / 서버 다운 = 빈칸 (node_exporter 가 응답을 안 해서 숫자 자체가 없음)
# 확인 : 줄 수 = 32 (20번 서비스 개수와 같아야 함)
```

## 22. ServiceDown 알림 규칙

### 1) 규칙 작성 + 적용

```bash
# [monitoring(114)에서 진행]
# 기존 규칙(api.yml)과 같은 형식 → Slack 에 "서비스 꺼짐: mariadb1 / mariadb.service" 처럼 옴
[root@monitoring ~]# cat > /etc/prometheus/rules/service.yml <<'EOF'
> groups:
>   - name: service
>     rules:
>       - alert: ServiceDown
>         expr: node_systemd_unit_state{state="active"} == 0
>         for: 1m
>         labels: { severity: critical }
>         annotations:
>           summary: "서비스 꺼짐: {{ $labels.server }} / {{ $labels.name }}"
> EOF
# for: 1m = 재시작처럼 몇 초 꺼지는 건 무시 / <<'EOF' 따옴표 = {{ }} 를 글자 그대로
[root@monitoring ~]# chown --reference=/etc/prometheus/rules/api.yml /etc/prometheus/rules/service.yml
<- 기존 규칙과 같은 소유자
[root@monitoring ~]# promtool check rules /etc/prometheus/rules/service.yml
<- (기대: SUCCESS: 1 rules found (실패하면 HUP 하지 않기))
[root@monitoring ~]# kill -HUP $(pidof prometheus)
<- 끄지 않고 규칙만 다시 읽기
[root@monitoring ~]# sleep 3
[root@monitoring ~]# curl -s localhost:9090/api/v1/rules | grep -o '"name":"ServiceDown"'
# 지금은 꺼진 서비스가 없어서 Slack 알림이 안 오는 게 정상
```

## 23. 서버 다운 vs 서비스 다운 구분 테스트

### 1) 테스트 3가지 + 결과

```bash
# [monitoring(114)에서 진행]
# ① 실제 사례 : backend1 fastapi 21:36~21:48 빨강 (테스트 아님, 실제 서비스 다운)
# ② 서비스 다운 : Kibana 서비스만 중지
[root@monitoring ~]# ssh pc2-kibana 'systemctl stop kibana'
# → 타임라인 kibana 줄 빨강 → 1분 뒤 Slack [FIRING] ServiceDown "서비스 꺼짐: kibana / kibana.service"
[root@monitoring ~]# ssh pc2-kibana 'systemctl start kibana && systemctl is-active kibana'
# → 초록 복귀 → Slack [RESOLVED]
# ③ 서버 다운 흉내 : Kibana 서버의 node_exporter 중지 (서버가 응답 안 하는 상태와 같음)
[root@monitoring ~]# ssh pc2-kibana 'systemctl stop node_exporter'
# → 타임라인 kibana 줄 빈칸 + 살아 있는 서버 18 → 17 + Slack [FIRING] InstanceDown
[root@monitoring ~]# ssh pc2-kibana 'systemctl start node_exporter'
# 결론 : 서버 다운 = 빈칸 + 서버 수 감소 + InstanceDown / 서비스 다운 = 빨강 + ServiceDown → 원인 범위를 바로 좁힘
# 다음 날 확인 : ssh pc2-kibana 'systemctl is-active node_exporter kibana' → active 2줄, 서버 18
# 한계 : "살아 있는 서버 수" 는 '등록 전' 과 '다운' 을 구분 못 함 → 개선한다면 '꺼진 서버 수' 로
```

