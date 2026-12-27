# Redis

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- 장소별 최신값(latest:{area_cd}, 30분 만료)을 두는 캐시 서버입니다.
- Kafka 의 redis-writer 가 쓰고, Frontend city-api 가 먼저 여기서 읽습니다.

```bash
[redisdb 10.10.56.106:6379]
  키 latest:POI001 ~ (121개, TTL 1800초)
```

| 서버 | IP | 비고 |
|---|---|---|
| redisdb | 10.10.56.106 | NAT 6379 |

## 1. 시스템 설정

### 1) 현재 상태 확인

```bash
# 시스템 패키지 업데이트 및 필수 도구 설치
[root@redisdb ~]# sudo dnf update -y
[root@redisdb ~]# sudo dnf install -y curl wget git tar policycoreutils-python-utils iptables-services
# nmcli로 고정 IP 설정: 리눅스 GUI를 활용해 지정하였고, IP 10.10.56.106으로 접속하였기에 생략한다.
# ip 확인
[root@redisdb ~]# ip a
```

### 2) hostname 설정

```bash
# hostname 확인: 서버 설치 과정에서 hostname을 각각 redisdb.cloud.com로 설정하였기에 생략한다.
```

### 3) /etc/hosts 등록

```bash
# natServer에서 필수적으로 진행
[root@redisdb ~]# vi /etc/hosts
# etc/hosts 파일 편집
> 10.10.56.106 redisdb.cloud.com redis
```

### 4) 시간 동기화

```bash
# 현재 시간대 확인, gui 설치 과정에서 서울/아시아로 설정
[root@redisdb ~]# timedatectl
# chrony 패키지 설치 & 부팅 시 실행 & 재부팅
[root@redisdb ~]# sudo dnf install -y chrony
[root@redisdb ~]# sudo systemctl enable --now chronyd
[root@redisdb ~]# sudo systemctl restart chronyd
# 동기화 상태 검증
[root@redisdb ~]# chronyc tracking
[root@redisdb ~]# chronyc sources -v
```

### 5) 방화벽 포트 열기

```bash
# Kafka와 연결하는 방화벽 포트 열기
# 출발지를 제한해 연다
# Backend
[root@redisdb ~]# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.104" port port="6379" protocol="tcp" accept'
[root@redisdb ~]# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.105" port port="6379" protocol="tcp" accept'
# Kafka Connect가 도는 노드
[root@redisdb ~]# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.111" port port="6379" protocol="tcp" accept'
[root@redisdb ~]# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.112" port port="6379" protocol="tcp" accept'
[root@redisdb ~]# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.113" port port="6379" protocol="tcp" accept'
# Node Exporter 등 Monitoring 서버에서만 허용하는 메트릭 (9100번)열기
[root@redisdb ~]# sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.114" port port="9121" protocol="tcp" accept'
[root@redisdb ~]# sudo firewall-cmd --reload
[root@redisdb ~]# sudo firewall-cmd --list-rich-rules
```

### 6) 서버 간 통신 확인

```bash
# 외부 서버에 ping 테스트로 인터넷 연결 확인
[root@redisdb ~]# ping 8.8.8.8
# 연결될 내부 서버에 ping 테스트로 내부망 연결 확인
# natServer: 10.10.0.221
[root@redisdb ~]# ping 10.10.0.221
# 다른 내부 서버와 연결 확인: mongoDB,mariaDB,elasticsearch,kibana
[root@redisdb ~]# ping 10.10.56.101
[root@redisdb ~]# ping 10.10.56.102
[root@redisdb ~]# ping 10.10.56.103
[root@redisdb ~]# ping 10.10.56.104
[root@redisdb ~]# ping 10.10.56.105
[root@redisdb ~]# ping 10.10.56.111
[root@redisdb ~]# ping 10.10.56.112
```

## 2. 설치 과정

### 1) 인메모리 DB용 커널 파라미터 & THP 설정

```bash
# overcommit_memory 설정 (백그라운드 저장(RDB/AOF) fork 시 메모리 할당 실패 방지)
[root@redisdb ~]# sudo tee /etc/sysctl.d/99-redis.conf <<EOF
> vm.overcommit_memory = 1
> net.core.somaxconn = 1024
> EOF
[root@redisdb ~]# sudo sysctl --system
# Transparent Huge Pages(THP) 비활성화 (지연 시간 스파이크 방지)
[root@redisdb ~]# sudo tee /etc/systemd/system/disable-thp.service <<EOF
> [Unit]
> Description=Disable Transparent Huge Pages (THP)
> After=sysinit.target local-fs.target
>
> [Service]
> Type=oneshot
> ExecStart=/bin/sh -c 'echo never > /sys/kernel/mm/transparent_hugepage/enabled && echo never > /sys/kernel/mm/transparent_hugepage/defrag'
>
> [Install]
> WantedBy=multi-user.target
> EOF
# 데몬 다시 읽기
[root@redisdb ~]# sudo systemctl daemon-reload
# thp 서비스 부팅 시 자동 실행 설정 + 지금 실행
[root@redisdb ~]# sudo systemctl enable --now disable-thp
# 커널 sysfs 가상 파일에서 현재 thp 활성화 모드 출력
[root@redisdb ~]# cat /sys/kernel/mm/transparent_hugepage/enabled
# 기대: 출력 결과에 [never]가 표시되면 정상
```

### 2) Redis 8.10 설치

**▸ 저장소 버전에 따라 방법 A  또는 B로 설치(방법 B 사용)**

```bash
# 현재 저장소의 Redis 패키지 버전 확인
[root@redisdb ~]# dnf info redis
# [방법 A] 저장소에 8.10이 있는 경우
# sudo dnf install -y redis
# 로키 리눅스에서 설치하는 경우 systemd-devel이 CRB 저장소에 있어서 기본 상태로 못 찾는 경우가 많아 다음 과정을 진행
# CRB 저장소 활성화 후 개별 설치
[root@redisdb ~]# sudo dnf install -y epel-release
[root@redisdb ~]# sudo dnf config-manager --set-enabled crb
<- Rocky 9 (Rocky 8이면 powertools)
[root@redisdb ~]# sudo dnf install -y gcc make jemalloc-devel openssl-devel systemd-devel
# [방법 B] 저장소 버전이 낮아 Redis 8.10을 소스 빌드로 설치하는 경우
[root@redisdb ~]# sudo dnf install -y gcc make jemalloc-devel openssl-devel systemd-devel
[root@redisdb ~]# cd /usr/local/src
[root@redisdb src]# sudo wget https://download.redis.io/releases/redis-8.10.0.tar.gz
[root@redisdb src]# sudo tar -xzf redis-8.10.0.tar.gz
[root@redisdb src]# cd redis-8.10.0
> sudo make -j$(nproc) USE_SYSTEMD=yes
> sudo make install
# 설치된 버전 확인
[root@redisdb redis-8.10.0]# redis-server --version
[root@redisdb redis-8.10.0]# redis-cli --version
```

**▸ Redis 설정 파일 작성, Systemd 등록 및 SELinux 설정**

```bash
# redis 전용 시스템 계정 및 디렉터리 생성(소스 설치 시 필수)
[root@redisdb redis-8.10.0]# sudo useradd --system --home /var/lib/redis --shell /sbin/nologin redis 2>/dev/null || true
[root@redisdb redis-8.10.0]# sudo mkdir -p /etc/redis /var/lib/redis /var/log/redis
[root@redisdb redis-8.10.0]# sudo chown -R redis:redis /var/lib/redis /var/log/redis
# 설정 파일 작성
[root@redisdb redis-8.10.0]# vi /etc/redis/redis.conf
# /etc/redis/redis.conf
# /etc/redis/redis.conf
# 루프백(127.0.0.1) 및 Redis 서버 고정 IP(10.10.56.106)에서 접속 수신
> bind 127.0.0.1 10.10.56.106
# 설계도 명세 포트 (6379)
> port 6379
# systemd로 관리하므로 foreground 모드 유지
> daemonize no
> supervised systemd
# 데이터 및 로그 저장 경로
> dir /var/lib/redis
> logfile /var/log/redis/redis-server.log
# 보호 모드 활성화 (외부 무인증 노출 방지; 내부망 연동 시 비밀번호 또는 방화벽과 함께 사용)
> protected-mode yes
# [선택] 내부망 인증 비밀번호 사용 시 주석 해제 후 강력한 값으로 변경
# requirepass 변경할_강력한_비밀번호
# 5분 주기 최신값 캐시 특성에 맞춘 메모리 정책 예시 (필요에 따라 조정)
# maxmemory 2gb
# maxmemory-policy allkeys-lru
# 스냅샷(RDB) 및 AOF 영속성 기본 설정
> save 900 1
> save 300 10
> save 60 10000
> appendonly yes
> appendfsync everysec
```

**▸ Systemd 서비스 등록 및 SELinux 포트/파일 생성**

**▸ Systemd 서비스 파일 생성**

```bash
[root@redisdb redis-8.10.0]# sudo tee /etc/systemd/system/redis.service <<EOF
> [Unit]
> Description=Redis In-Memory Data Store (8.10)
> After=network.target
>
> [Service]
> User=redis
> Group=redis
> ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
> ExecStop=/usr/local/bin/redis-cli -h 127.0.0.1 -p 6379 shutdown
> Restart=always
> LimitNOFILE=65535
>
> [Install]
> WantedBy=multi-user.target
> EOF
```

**▸ SELinux 컨텍스트 적용 및 6379 포트 타입 등록**

```bash
[root@redisdb redis-8.10.0]# sudo semanage fcontext -a -t redis_conf_t "/etc/redis(/.*)?" 2>/dev/null || true
[root@redisdb redis-8.10.0]# sudo semanage fcontext -a -t redis_var_lib_t "/var/lib/redis(/.*)?" 2>/dev/null || true
[root@redisdb redis-8.10.0]# sudo semanage fcontext -a -t redis_log_t "/var/log/redis(/.*)?" 2>/dev/null || true
[root@redisdb redis-8.10.0]# sudo restorecon -Rv /etc/redis /var/lib/redis /var/log/redis /usr/local/bin/redis-server /usr/local/bin/redis-cli 2>/dev/null || true
# SELinux에서 6379 포트를 redis_port_t로 허용 (이미 등록되어 있으면 skip)
[root@redisdb redis-8.10.0]# sudo semanage port -a -t redis_port_t -p tcp 6379 2>/dev/null || sudo semanage port -m -t redis_port_t -p tcp 6379
```

**▸ 서비스 시작 및 자동 실행 등록**

```bash
[root@redisdb redis-8.10.0]# sudo systemctl daemon-reload
[root@redisdb redis-8.10.0]# sudo systemctl enable --now redis
[root@redisdb redis-8.10.0]# sudo systemctl status redis --no-pager
```

**▸ 방화벽 및 Monitoring metric 연동**

**▸ redis_exporter 설치 (Prometheus가 9121 포트로 Redis 메트릭 수집)**

```bash
[root@redisdb redis-8.10.0]# wget https://github.com/oliver006/redis_exporter/releases/download/v1.66.0/redis_exporter-v1.66.0.linux-amd64.tar.gz
[root@redisdb redis-8.10.0]# tar -xzf redis_exporter-v1.66.0.linux-amd64.tar.gz
[root@redisdb redis-8.10.0]# sudo mv redis_exporter-v1.66.0.linux-amd64/redis_exporter /usr/local/bin/
[root@redisdb redis-8.10.0]# rm -rf redis_exporter-v1.66.0.linux-amd64*
[root@redisdb redis-8.10.0]# sudo tee /etc/systemd/system/redis-exporter.service <<EOF
> [Unit]
> Description=Redis Prometheus Exporter
> After=network.target redis.service
>
> [Service]
> Type=simple
> User=redis
> Group=redis
> ExecStart=/usr/local/bin/redis_exporter -redis.addr=redis://127.0.0.1:6379
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> EOF
[root@redisdb redis-8.10.0]# sudo systemctl daemon-reload
[root@redisdb redis-8.10.0]# sudo systemctl enable --now redis-exporter
```

**▸ firewalld 비활성화 및 iptables 규칙 적용**

```bash
[root@redisdb redis-8.10.0]# sudo systemctl disable --now firewalld
[root@redisdb redis-8.10.0]# sudo systemctl enable --now iptables
[root@redisdb redis-8.10.0]# sudo iptables -F
[root@redisdb redis-8.10.0]# sudo iptables -P INPUT DROP
[root@redisdb redis-8.10.0]# sudo iptables -P FORWARD DROP
[root@redisdb redis-8.10.0]# sudo iptables -P OUTPUT ACCEPT
# 루프백 및 기존 연결 허용
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -i lo -j ACCEPT
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
# SSH(22) 허용
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
# Redis(6379) 허용: Backend-1(104), Backend-2(105), Kafka/Connect 노드(111~113 또는 10.10.56.0/24 내부망)
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp -s 10.10.56.104 --dport 6379 -j ACCEPT
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp -s 10.10.56.105 --dport 6379 -j ACCEPT
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp -s 10.10.56.111 --dport 6379 -j ACCEPT
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp -s 10.10.56.112 --dport 6379 -j ACCEPT
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp -s 10.10.56.113 --dport 6379 -j ACCEPT
# Monitoring(10.10.56.114)에서 Exporter(9121) 수집 허용
[root@redisdb redis-8.10.0]# sudo iptables -A INPUT -p tcp -s 10.10.56.114 --dport 9121 -j ACCEPT
# iptables 규칙 영구 저장
[root@redisdb redis-8.10.0]# sudo service iptables save
```

**▸ 동작 검증 체크리스트**

**▸ Redis 로컬 ping/쓰기/읽기 테스트**

```bash
# 10.10.56.106에서 진행
[root@redisdb redis-8.10.0]# redis-cli -h 10.10.56.106 -p 6379 ping
[root@redisdb redis-8.10.0]# redis-cli -h 10.10.56.106 -p 6379 SET test:spot "경복궁:보통"
[root@redisdb redis-8.10.0]# redis-cli -h 10.10.56.106 -p 6379 GET test:spot
[root@redisdb redis-8.10.0]# redis-cli -h 10.10.56.106 -p 6379 DEL test:spot
# 기대: PONG, OK, "경복궁:보통", (integer) 1
```

**▸ 허용된 클라이언트에서의 원격접속 확인**

```bash
# 2. #backend 1 또는 2에서 진행
[root@backendN ~]# redis-cli -h 10.10.56.106 -p 6379 ping
# 기대: PONG
```

**▸ 오류 해결**

```bash
# 발생한 오류: 다량의 DENIED 메시지가 출력됨
# backend에 redis-cli가 설치되어 있지 않다면 다음 명령어로 curl을 사용해 프로토콜 연결만 확인
[root@backendN ~]# printf "PING\r\n" | nc -w 3 10.10.56.106 6379
# 기대: +PONG
```

**▸ Monitoring 메트릭 수집 확인**

```bash
[root@redisdb ~]# curl -s http://10.10.56.106:9121/metrics | grep redis_up
# 기대: redis_up 1
```

**▸ 오류 해결(DENIED 메시지 해결)**

> 📷 원본 워크북 캡처: 오류 화면 : 원격 접속 때 「(error) DENIED Redis is running in protected mode ...」 가 반복 출력. protected-mode 가 켜져 있고 default 사용자 비밀번호가 없어 외부 접속을 거부한 것

```bash
# redis-server가 뜨고 Ready to accept connections tcp까지 출력되지만, redis.service 유닛 타입이 기본(simple)이라 systemd 슈퍼바이저 연동이 어긋나거나, 다른 프로세스 혹은 설정과 충돌하고 있을 가능성 존재
# 해결법: redis.service 유닛 타입을 notify 로 수정한 후 재시작: systemd 유닛 파일에 Type = notify 지정
[root@redisdb ~]# sudo sed -i '/^\[Service\]/a Type=notify' /etc/systemd/system/redis.service
[root@redisdb ~]# sudo systemctl daemon-reload
[root@redisdb ~]# sudo systemctl restart redis
# 오류 해결2: 실행 중인 redis-server 프로세스와 설정 파일 확인
# 어떤 설정 파일로 Redis가 실행 중인지,bind 및 protected-mode가 어떻게 되어 있는지 확인
[root@redisdb ~]# ps -ef | grep redis
[root@redisdb ~]# grep -E "^(bind|port|protected-mode|requirepass|supervised)" /etc/redis/redis.conf
<- redis-server 경로가 /usr/local/bin/redis-server /etc/redis/redis.conf로 일치하고, bind에 127.0.0.1과 10.10.56.106이 포함되어 있는지 확인
# 오류 해결 3. 127.0.0.1 / 10.10.56.106 로컬 접속 테스트
[root@redisdb ~]# redis-cli -h 127.0.0.1 -p 6379 ping
<- 성공
[root@redisdb ~]# redis-cli -h 10.10.56.106 -p 6379 ping
<- 실패
# 오류 해결 4. iptables 규칙 확인 및 백엔드·모니터링 연결 재점검
# INPUT 체인에 6379와 9121 허용 규칙이 DROP 정책 앞에 정상 등록되어 있는지 확인
# 10.10.56.104, 10.10.56.105의 6379 포트와 10.10.56.114의 9121 포트가 ACCEPT 규칙으로 목록에 보여야 함
[root@redisdb ~]# sudo iptables -L INPUT -n --line-numbers
```

> 📷 원본 워크북 캡처: /etc/redis/redis.conf 주요 설정 : bind 127.0.0.1 10.10.56.106, port 6379, daemonize no, supervised systemd, dir /var/lib/redis, protected-mode yes, requirepass · maxmemory 는 주석, save 900 1 / 300 10 / 60 10000, appendonly yes, appendfsync everysec (protected-mode 는 아래 오류 해결 5에서 no 로 변경)

```bash
# 오류 해결 5. 비루프백 주소(외부/다른 인터페이스 주소)인 10.10.56.106 접속 문제 해결
# protected-mode가 켜져(yes) 있으면서 비밀번호( requirepass)가 설정되지 않아 Redis에서 접속 거부
# 설정 파일에서 protected-mode no로 바꾸고 재시작하는 방법으로 해결
# 5-1. redis.conf에서 protected-mode를 no로 변경
# /etc/redis/redis.conf의 protected-mode 설정을 no로 변경(이미 protected-mode 줄이 있으면 값을 바꾸고, 없으면 추가)
# 5-2.Redis를 재시작하여 설정 반영
[root@redisdb ~]# sudo systemctl restart redis
# 5-3.10.10.56.106 주소로 ping 재확인
[root@redisdb ~]# redis-cli -h 10.10.56.106 -p 6379 ping
# redis 계정 생성: admin / <비밀번호>
# redis 접속(10.10.56.106)
[root@redisdb ~]# redis-cli
# ACL 기능을 사용하여 redis 계정 생성
# 127.0.0.1:6379>
ACL SETUSER admin on ><비밀번호> ~* +@all
# 계정 생성 확인
ACL list
# [root@redisdb] 새 계정으로 접속 테스트
[root@redisdb ~]# redis-cli -h 127.0.0.1 -p 6379 --user admin --pass <비밀번호>
# 접속 후 명령어 입력
AUTH admin <비밀번호>
PING
<- PING 입력시 PONG이 반환되면 계정인증/접속이 정상동작하는 것
# default 사용자 잠그기
# 새 계정(admin)으로 접속 / 명령이 실행되는지 확인하고 진행
ACL SETUSER default off
CONFIG REWRITE              #OK 반환 확인
# [root@redisdb]
<- redis-cli PING    #기대: 접속 성공 확인
# 외부 접속(다른 서버 / 로컬 PC)시 체크
# Redis 바인딩 주소 확인: /etc/redis.redis.conf에서 bind 127.0.0.1로 되어있으면 내부 루프백만 허용
# 외부 접속이 필요하면 bind 0.0.0.0(또는 특정IP) 및 protected-mode yes 설정을 확인한 후 Redis 서비스 재시작
```

**▸ 오류 해결(CONFIG REWRITE 에서 OK가 반환되지 않는다면?)**

```bash
# redis의 쓰기 권한이 없어서 발생하는 문제
# /etc/redis/redis.conf 소유자 및 권한 확인
[root@redisdb ~]# ls -l /etc/redis/redis.conf
# redis-server 프로세스가 어떤 사용자로 돌고 있는지 확인 / 첫번째 열에 redis(root) 계정이 보일 것
[root@redisdb ~]# ps aux | grep redis-server
# 파일 소유자가 redis가 아니라면 소유자 변경
[root@redisdb ~]# sudo chown redis:redis /etc/redis/redis.conf
# 소유자를 맞춘 상태에서 쓰기 권한 부여
[root@redisdb ~]# sudo chmod u+w /etc/redis/redis.conf
```

**▸ 소유자가 변경되지 않는다면? => 상위 디렉터리 권한 확인**

```bash
# 설정 파일 실제 위치, 상위 디렉터리 권한 확인
[root@redisdb ~]# ls -ld /etc/redis /etc/redis/redis.conf
# 상위 디렉터리까지 소유자 맞추기
# ls -ld /etc/redis /etc/redis/redis.conf 다시 실행시 소유자가 둘 모두 redis로 바뀜
[root@redisdb ~]# sudo chown -R redis:redis /etc/redis
# 소유자가 redis이어도 쓰기 권한이 부족하다면 소유자/그룹에 읽기 및 쓰기 권한 부여
[root@redisdb ~]# sudo chmod 660 /etc/redis/redis.conf
[root@redisdb ~]# sudo chmod 770 /etc/redis
```

## 3. 설치 후 추가 내용

### 1) 비밀번호 서버에 추가하기

```bash
# ~/.bashrc에 "환경변수로 비밀번호 전달하는 명령어 넣기
[root@redisdb ~]# echo "export REDISCLI_AUTH='<비밀번호>'" >> ~/.bashrc
# 권한 변경
[root@redisdb ~]# chmod 600 ~/.bashrc
# 설정 파일을 즉시 다시 읽어 내용 적용
[root@redisdb ~]# source ~/.bashrc
```

