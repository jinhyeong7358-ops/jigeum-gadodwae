# MongoDB · rs0

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- MongoDB 3대로 레플리카셋 rs0 을 만들어 반정형 데이터(live · history · places 등)를 저장합니다.
- Primary 가 멈추면 남은 2대가 새 Primary 를 뽑습니다.

```bash
[mongodb1 .101:27017] [mongodb2 .102:27018] [mongodb3 .103:27019]
  replSet rs0, keyfile 인증
  DB seoul : places · live · history(시계열) · events · articles · attractions
  계정 : admin · kafka_connect · backend · reader
```

| 서버 | IP | 비고 |
|---|---|---|
| mongodb1 | 10.10.56.101 | mongodb1.cloud.com |
| mongodb2 | 10.10.56.102 | mongodb2.cloud.com |
| mongodb3 | 10.10.56.103 | mongodb3.cloud.com |

## 1. 시스템설정

### 1) 현재 상태확인

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# 지금 어느 서버, 어느 계정, 어느 위치인지 확인
[root@mongodbN ~]# hostname; whoami; pwd
# OS 이름과 버전 확인 (2-1 저장소 주소를 정하는 데 필요)
[root@mongodbN ~]# grep -E '^(NAME|VERSION_ID)=' /etc/os-release
# 네트워크 카드별 IP 확인 (내부망 10.10.56.10x가 있는지)
[root@mongodbN ~]# ip -4 -br addr
# 네트워크 카드별 MAC 확인 (복제한 VM끼리 MAC이 겹치는지)
[root@mongodbN ~]# ip -br link
# SELinux 상태 확인
[root@mongodbN ~]# getenforce
# 방화벽 상태 확인
[root@mongodbN ~]# systemctl is-active firewalld
# 메모리 확인 (VM당 3G 예정)
[root@mongodbN ~]# free -h | head -2
```

### 2) hostname 확인

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# 이름 · 내부 IP · MAC · 부팅 모드를 한 번에 확인
[root@mongodbN ~]# hostname; ip -4 -br addr show enp0s8; ip -br link show enp0s8; systemctl get-default
```

### 3) /etc/hosts 등록

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# 현재 hosts 내용 확인 (예전에 등록한 mongodb 줄이 있는지)
[root@mongodbN ~]# cat /etc/hosts
# 원본 백업
[root@mongodbN ~]# mkdir -p /root/backup/mongodb
[root@mongodbN ~]# cp -p /etc/hosts /root/backup/mongodb/hosts.orig
# 세 서버의 이름과 IP 등록
[root@mongodbN ~]# cat >> /etc/hosts << 'EOF'
> 10.10.56.101 mongodb1.cloud.com mongodb1
> 10.10.56.102 mongodb2.cloud.com mongodb2
> 10.10.56.103 mongodb3.cloud.com mongodb3
> EOF
# 등록 확인
[root@mongodbN ~]# grep mongodb /etc/hosts
<- mongodb 줄이 정확히 3줄이어야 함
# 이름이 IP로 풀리는지 확인
[root@mongodbN ~]# getent hosts mongodb1.cloud.com mongodb2.cloud.com mongodb3.cloud.com
```

### 4) 시간 동기화

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# chronyd 설치 여부 확인
[root@mongodbN ~]# rpm -q chrony
# chronyd 켜기 + 부팅 시 자동 시작
[root@mongodbN ~]# systemctl enable --now chronyd
# 서비스 상태 확인
[root@mongodbN ~]# systemctl is-active chronyd
# 시간 동기화 상태 확인
[root@mongodbN ~]# timedatectl | grep -E 'Time zone|System clock synchronized|NTP service'
# 동기화 중인 시간 서버 확인 (^* 표시가 붙은 줄이 현재 기준 서버)
[root@mongodbN ~]# chronyc sources | head -8
```

### 5) 방화벽 포트 열기

```bash
# [mongodb1에서 진행]
# 현재 열린 포트·서비스 확인
[root@mongodb1 ~]# firewall-cmd --list-all | grep -E 'interfaces|services|ports'
# 27017 영구 허용 + 반영
[root@mongodb1 ~]# firewall-cmd --permanent --add-port=27017/tcp
[root@mongodb1 ~]# firewall-cmd --reload
# 확인
[root@mongodb1 ~]# firewall-cmd --list-ports
# [mongodb2에서 진행]
# 현재 열린 포트·서비스 확인
[root@mongodb2 ~]# firewall-cmd --list-all | grep -E 'interfaces|services|ports'
# 27018 영구 허용 + 반영
[root@mongodb2 ~]# firewall-cmd --permanent --add-port=27018/tcp
[root@mongodb2 ~]# firewall-cmd --reload
# 확인
[root@mongodb2 ~]# firewall-cmd --list-ports
# [mongodb3에서 진행]
# 현재 열린 포트·서비스 확인
[root@mongodb3 ~]# firewall-cmd --list-all | grep -E 'interfaces|services|ports'
# 27019 영구 허용 + 반영
[root@mongodb3 ~]# firewall-cmd --permanent --add-port=27019/tcp
[root@mongodb3 ~]# firewall-cmd --reload
# 확인
[root@mongodb3 ~]# firewall-cmd --list-ports
```

### 6) SELinux 포트 등록

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# semanage 명령이 있는지 확인 (없으면 설치)
> command -v semanage || dnf install -y policycoreutils-python-utils
# MongoDB에 허용된 포트 확인
[root@mongodbN ~]# semanage port -l | grep -w mongod_port_t
```

### 7) 서버 간 통신 확인

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# 세 서버에 이름으로 ping 각 2번씩 (자기 자신 포함)
[root@mongodbN ~]# for h in mongodb1 mongodb2 mongodb3; do
[root@mongodbN ~]# ping -4 -c 2 -W 2 $h.cloud.com > /dev/null && echo "$h OK" || echo "$h FAIL"
[root@mongodbN ~]# done
# 인터넷 연결 확인 (2장 설치에 필요)
[root@mongodbN ~]# ping -4 -c 2 -W 2 repo.mongodb.org > /dev/null && echo "internet OK" || echo "internet FAIL"
```

## 2. MongoDB 설치

### 1) 저장소 등록

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# 예전에 만든 MongoDB 저장소 파일이 있는지 확인 (있으면 결과를 먼저 보여 주세요)
[root@mongodbN ~]# ls /etc/yum.repos.d/ | grep -i mongo
# MongoDB 8.3 저장소 등록 (RHEL 10용)
[root@mongodbN ~]# cat > /etc/yum.repos.d/mongodb-org-8.3.repo << 'EOF'
> [mongodb-org-8.3]
> name=MongoDB Repository
> baseurl=https://repo.mongodb.org/yum/redhat/10/mongodb-org/8.3/x86_64/
> gpgcheck=1
> enabled=1
> gpgkey=https://pgp.mongodb.com/server-8.0.asc
> EOF
# 파일 내용 확인
[root@mongodbN ~]# cat /etc/yum.repos.d/mongodb-org-8.3.repo
# 저장소에 접속해 패키지 목록을 받아오는지 확인 (설치는 아직 안 함)
[root@mongodbN ~]# dnf --disablerepo='*' --enablerepo=mongodb-org-8.3 makecache
[root@mongodbN ~]# dnf --disablerepo='*' --enablerepo=mongodb-org-8.3 list available mongodb-org-server | tail -2
```

### 2) 패키지 설치

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# MongoDB 설치 (처음 설치할 때 GPG 키 가져오기를 묻는 경우가 있으며 -y로 자동 승인)
[root@mongodbN ~]# dnf install -y mongodb-org
# 설치된 MongoDB 패키지 목록 확인
[root@mongodbN ~]# rpm -qa | grep -E '^mongodb' | sort
# 자동 업데이트 막기 (이 저장소의 mongodb 패키지를 update 대상에서 제외)
[root@mongodbN ~]# echo 'exclude=mongodb-org*,mongodb-mongosh*' >> /etc/yum.repos.d/mongodb-org-8.3.repo
# 제외 설정 확인
[root@mongodbN ~]# tail -1 /etc/yum.repos.d/mongodb-org-8.3.repo
<- 마지막 줄에 exclude가 있어야 함
```

### 3) 버전 확인

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# mongod(서버) 버전 확인
[root@mongodbN ~]# mongod --version | head -1
# mongosh(셸) 버전 확인
[root@mongodbN ~]# mongosh --version
# 서비스 상태 확인 (실행 여부 / 부팅 시 자동 시작 여부)
[root@mongodbN ~]# systemctl is-active mongod; systemctl is-enabled mongod
# 기본 설정 파일과 데이터·로그 폴더 확인 (4장에서 수정할 대상)
[root@mongodbN ~]# ls -l /etc/mongod.conf
[root@mongodbN ~]# ls -ld /var/lib/mongo /var/log/mongodb
# SELinux 라벨 확인 (mongod 실행 파일이 mongod_exec_t인지)
[root@mongodbN ~]# ls -Z /usr/bin/mongod
```

## 3. keyfile 준비

### 1) keyfile 생성

```bash
# [mongodb1에서 진행]
# keyfile을 둘 폴더가 있는지 확인 (처음엔 없음)
[root@mongodb1 ~]# ls -ld /etc/mongodb 2>/dev/null || echo "no dir"
# 폴더 생성
[root@mongodb1 ~]# mkdir -p /etc/mongodb
# 756바이트 랜덤 값을 base64로 만들어 keyfile로 저장
[root@mongodb1 ~]# openssl rand -base64 756 > /etc/mongodb/keyfile
# 소유자를 mongod로, 권한을 읽기 전용(400)으로 설정 (권한이 넓으면 mongod가 시작을 거부함)
[root@mongodb1 ~]# chown mongod:mongod /etc/mongodb/keyfile
[root@mongodb1 ~]# chmod 400 /etc/mongodb/keyfile
# 확인: 소유자·권한·크기
[root@mongodb1 ~]# ls -l /etc/mongodb/keyfile
# 확인: 줄 수와 문자 수
[root@mongodb1 ~]# wc -lc /etc/mongodb/keyfile
# 3-3에서 비교할 md5 값
[root@mongodb1 ~]# md5sum /etc/mongodb/keyfile
```

### 2) 각 서버별 복사 및 md5 확인

```bash
# [mongodb1에서 진행]
# keyfile 내용 출력 (16줄 전체를 복사)
[root@mongodb1 ~]# cat /etc/mongodb/keyfile
# [mongodb2 / mongodb3 각각에서 진행]
# 폴더 생성
[root@mongodbN ~]# mkdir -p /etc/mongodb
# 아래 줄을 입력한 뒤, 복사한 16줄을 붙여 넣고, 마지막 줄에 EOF 입력 후 Enter
[root@mongodbN ~]# cat > /etc/mongodb/keyfile << 'EOF'
> I9aeM3g2W0tD2BcZq97I5j8ftr6fBxpQhzM3l/0Gxr9XUCIGiOC9KLJsLgjvqlhS
> Ti9L+cZcxAA5PmCyZIRa6cJD3gg+k4jFvWbJc97V6/mEPn3GznYJIfMytODxV3nh
> 28ncRRtiKi0w0pxtCYex5rIy1Fd+5i2BFvWzIzB9EiGeMVKRRBSKPzrg4eqIunq2
> fKyxtFhC5UB/uMF1kq30J1dtpgJNr25NOKcl/7jwPwnAiM+1uDuOYUmVTAzz/3pO
> iWW+4AFoLaR4WhvwiDAqcs1Bor8WZ5aOwlpN4rU0eO7gBZLHdefajzKIT5xpQreg
> 0A0IrjPxeqAlBmc8jAkX6tF8DphqM0tBwNF8LE/cyH1wNw6z5jUHQlT42NF1JKP3
> aYgFszc0M/vnSYxuMyMPWft1qO78czDVVETMGLoFa5+dkKit2MaET25sB1ZbbEq+
> iAbxFbdEYysdg8jvw7gAxAj28DFw45RDIy3tE08DXn74YQAfr9Z7X5TBlCaFpbxe
> /J2le8rXB4HydZShc3B4fqjEkrBR9EPm2JJn2jCsHeP/h0nfONKsR4sQyU5hF19q
> 9kSuV9/v/qrtAUWXUlwiy6AANzsjNJ8Kr1irVSloZTlmtrpNaSe9wv3Dt0rPSvO2
> nIP1N608sXZT+K0lNJFWQPQ1xuLTngzM5EFguaA1yv9CqmmfwgkZY+QXIb/G7Ffy
> fhZ+ZYw6jAguatanMfvecDbC/8a3j1BrYjrhY/Y9sWu7DEnhUqickr1BQwvb3j2Q
> 6H5KOX4lkhT5k/l9YS/jvXqjYcfPQhbWHHGdJQXBLG55IM5UI2XER7E5ynMiECiN
> eMLMNCFU33c10f3yPBGw4NtOY4PG80Iri1vhYx25ei8Dynas87+swcM8NH/HsoL3
> 2VfdTANWACjvAKBItxQ10mNBAfkf6AaP+7QMTO/LgD4qVpru3htTl5wTa1mlodrK
> PUx+A7TRERLnwqwyIZe902hQuK2ep1cH4d4/7grAH6gyoonH
> EOF
# 소유자·권한 설정
[root@mongodbN ~]# chown mongod:mongod /etc/mongodb/keyfile
[root@mongodbN ~]# chmod 400 /etc/mongodb/keyfile
# 확인: 소유자·권한·크기·md5
[root@mongodbN ~]# ls -l /etc/mongodb/keyfile
[root@mongodbN ~]# wc -lc /etc/mongodb/keyfile
[root@mongodbN ~]# md5sum /etc/mongodb/keyfile
```

## 4. mongod.conf 설정

### 1) 원본 백업

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# mongod가 꺼져 있는지 확인
[root@mongodbN ~]# systemctl is-active mongod
<- inactive여야 함
# 원본 설정 파일 백업
[root@mongodbN ~]# cp -p /etc/mongod.conf /root/backup/mongodb/mongod.conf.orig
# 백업 확인 (크기 658, 날짜 2020년 그대로면 -p가 적용된 것)
[root@mongodbN ~]# ls -l /root/backup/mongodb/
# 원본 내용 확인 (주석 줄과 빈 줄은 빼고 출력)
[root@mongodbN ~]# grep -vE '^\s*#|^\s*$' /etc/mongod.conf
```

### 2) 설정 수정

```bash
# [mongodb1에서 진행]
# 설정 파일 전체 교체
[root@mongodb1 ~]# cat > /etc/mongod.conf << 'EOF'
> # mongod.conf - mongodb1.cloud.com (rs0)
> systemLog:
>   destination: file
>   logAppend: true
>   path: /var/log/mongodb/mongod.log
> storage:
>   dbPath: /var/lib/mongo
>   wiredTiger:
>     engineConfig:
>       cacheSizeGB: 1
> processManagement:
>   timeZoneInfo: /usr/share/zoneinfo
> net:
>   port: 27017
>   bindIp: 127.0.0.1,10.10.56.101
> replication:
>   replSetName: rs0
> security:
>   keyFile: /etc/mongodb/keyfile
>   authorization: enabled
> EOF
# 확인: md5 (기대값 805c3f0cfcaabee099482461e56f4f80), 크기 421
[root@mongodb1 ~]# md5sum /etc/mongod.conf; wc -c < /etc/mongod.conf
# 확인: 소유자·권한 (원본과 같은 root root, 644)
[root@mongodb1 ~]# ls -l /etc/mongod.conf
# [mongodb2에서 진행]
# 설정 파일 전체 교체
[root@mongodb2 ~]# cat > /etc/mongod.conf << 'EOF'
> # mongod.conf - mongodb2.cloud.com (rs0)
> systemLog:
>   destination: file
>   logAppend: true
>   path: /var/log/mongodb/mongod.log
> storage:
>   dbPath: /var/lib/mongo
>   wiredTiger:
>     engineConfig:
>       cacheSizeGB: 1
> processManagement:
>   timeZoneInfo: /usr/share/zoneinfo
> net:
>   port: 27018
>   bindIp: 127.0.0.1,10.10.56.102
> replication:
>   replSetName: rs0
> security:
>   keyFile: /etc/mongodb/keyfile
>   authorization: enabled
> EOF
# 확인: md5 (기대값 f987faf6341653c90c1964188bf1111f), 크기 421
[root@mongodb2 ~]# md5sum /etc/mongod.conf; wc -c < /etc/mongod.conf
# 확인: 소유자·권한
[root@mongodb2 ~]# ls -l /etc/mongod.conf
# [mongodb3에서 진행]
# 설정 파일 전체 교체
[root@mongodb3 ~]# cat > /etc/mongod.conf << 'EOF'
> # mongod.conf - mongodb3.cloud.com (rs0)
> systemLog:
>   destination: file
>   logAppend: true
>   path: /var/log/mongodb/mongod.log
> storage:
>   dbPath: /var/lib/mongo
>   wiredTiger:
>     engineConfig:
>       cacheSizeGB: 1
> processManagement:
>   timeZoneInfo: /usr/share/zoneinfo
> net:
>   port: 27019
>   bindIp: 127.0.0.1,10.10.56.103
> replication:
>   replSetName: rs0
> security:
>   keyFile: /etc/mongodb/keyfile
>   authorization: enabled
> EOF
# 확인: md5 (기대값 c5966f31752d40ca38813f73d50a2a53), 크기 421
[root@mongodb3 ~]# md5sum /etc/mongod.conf; wc -c < /etc/mongod.conf
# 확인: 소유자·권한
[root@mongodb3 ~]# ls -l /etc/mongod.conf
```

### 3) 시작 및 포트 확인

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# mongod 시작
[root@mongodbN ~]# systemctl start mongod
# 실행 상태 확인
[root@mongodbN ~]# systemctl is-active mongod
# 포트 대기 확인
[root@mongodbN ~]# ss -tlnp | grep mongod
<- 자기 포트가 127.0.0.1과 10.10.56.10x 두 곳에 떠 있어야 함
# 실행 중인 SELinux 도메인 확인 (A안 결정대로 unconfined_service_t)
[root@mongodbN ~]# ps -eZ | grep mongod
# 로그에서 오류(E)·치명(F) 개수 확인
[root@mongodbN ~]# grep -cE '"s":"(E|F)"' /var/log/mongodb/mongod.log
<- 0이어야 함
# 레플리카셋 설정 대기 메시지 확인
[root@mongodbN ~]# grep -c 'Did not find local replica set configuration document' /var/log/mongodb/mongod.log
<- 1 이상이면 정상
```

### 4) 서버 간 포트 확인

```bash
# [mongodb1 / mongodb2 / mongodb3 각각에서 진행]
# 세 멤버의 포트로 TCP 연결 확인 (별도 설치 없이 bash 기능 사용)
[root@mongodbN ~]# for hp in mongodb1.cloud.com:27017 mongodb2.cloud.com:27018 mongodb3.cloud.com:27019; do
>   h=${hp%:*}; p=${hp#*:}
[root@mongodbN ~]# timeout 3 bash -c "</dev/tcp/$h/$p" 2>/dev/null && echo "$hp TCP OK" || echo "$hp TCP FAIL"
[root@mongodbN ~]# done
# 세 멤버에 MongoDB ping (로그인 없이 가능한 명령)
[root@mongodbN ~]# for hp in mongodb1.cloud.com:27017 mongodb2.cloud.com:27018 mongodb3.cloud.com:27019; do
[root@mongodbN ~]# echo -n "$hp ping: "
[root@mongodbN ~]# mongosh --quiet "mongodb://$hp/?directConnection=true" --eval 'db.runCommand({ping:1}).ok' 2>&1 | tail -1
[root@mongodbN ~]# done
```

## 5. 레플리카셋 묶기

### 1) rs.initiate() 생성

```bash
# [mongodb1에서 진행]
# 아직 레플리카셋이 없는지 확인 (setName이 없고 isWritablePrimary가 false)
[root@mongodb1 ~]# mongosh --quiet --host 127.0.0.1 --port 27017 --eval 'const h=db.hello(); printjson({setName:h.setName, isWritablePrimary:h.isWritablePrimary})'
# 레플리카셋 생성: 세 멤버를 호스트명:포트로 등록, mongodb1은 priority 2로 Primary 우선
[root@mongodb1 ~]# mongosh --quiet --host 127.0.0.1 --port 27017 --eval '
printjson(rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongodb1.cloud.com:27017", priority: 2 },
    { _id: 1, host: "mongodb2.cloud.com:27018", priority: 1 },
    { _id: 2, host: "mongodb3.cloud.com:27019", priority: 1 }
  ]
}))'
# 선출이 끝날 때까지 15초 대기
[root@mongodb1 ~]# sleep 15
# 결과 확인 (로그인 없이 볼 수 있는 hello 명령)
[root@mongodb1 ~]# mongosh --quiet --host 127.0.0.1 --port 27017 --eval 'const h=db.hello(); printjson({setName:h.setName, isWritablePrimary:h.isWritablePrimary, primary:h.primary, hosts:h.hosts})'
```

### 2) 상태확인

```bash
# [mongodb1에서 진행]
# 세 멤버에 각각 접속해 역할 확인 (me=자기 주소, primary=쓰기 가능, secondary=복제 중)
[root@mongodb1 ~]# for hp in mongodb1.cloud.com:27017 mongodb2.cloud.com:27018 mongodb3.cloud.com:27019; do
[root@mongodb1 ~]# mongosh --quiet "mongodb://$hp/?directConnection=true" --eval \
'const h=db.hello(); print(h.me + "  setName=" + h.setName + "  primary=" + h.isWritablePrimary + "  secondary=" + h.secondary)'
[root@mongodb1 ~]# done
# 반복 경고가 멈췄는지 확인: 지금 개수 → 30초 후 개수
[root@mongodb1 ~]# grep -c 'NamespaceNotFound' /var/log/mongodb/mongod.log; sleep 30; grep -c 'NamespaceNotFound' /var/log/mongodb/mongod.log
<- 늘지 않으면 정상
```

### 3) 관리자 계정 생성

```bash
# [mongodb1에서 진행]
# 관리자 계정 생성
[root@mongodb1 ~]# mongosh --quiet --host 127.0.0.1 --port 27017 --eval '
db.getSiblingDB("admin").createUser({
  user: "admin",
  pwd: passwordPrompt(),
  roles: [ { role: "root", db: "admin" } ]
})'
<- Enter password: 가 나오면 비밀번호 입력, 화면에 안 보임
# localhost 예외가 닫혔는지 확인: 로그인 없이 DB 목록 요청 → 거부되어야 함
[root@mongodb1 ~]# mongosh --quiet --host 127.0.0.1 --port 27017 --eval 'db.adminCommand({listDatabases:1}).ok' 2>&1 | tail -1
# 관리자로 레플리카셋 전체에 로그인해 상태 확인 (Enter password: 에 방금 비밀번호 입력)
[root@mongodb1 ~]# mongosh --quiet "mongodb://mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin" \
-u admin -p --eval '
rs.status().members.forEach(m => print(m.name + "  " + m.stateStr + "  health=" + m.health + "  priority=" + rs.conf().members[m._id].priority));
print("admin user on secondary: " + db.getSiblingDB("admin").getUsers().users.map(u => u.user))'
```

## 6. 읽기 및 쓰기 역할 확인

### 1) Primary 쓰기 확인

```bash
# 으로 접속 → 쓰기는 자동으로 Primary로 감 (Enter password: 에 admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin" \
-u admin -p --eval '
const t = db.getSiblingDB("seoul").rs_test;
// 지금 연결된 Primary 확인
print("primary: " + db.hello().primary);
// 테스트 문서 1건 쓰기 (과반수 멤버에 기록될 때까지 대기)
printjson(t.insertOne({ msg: "write on primary", at: new Date() }, { writeConcern: { w: "majority" } }));
// 바로 읽기
printjson(t.find({}, { _id: 0 }).toArray());'
```

### 2) Secondary 읽기 성공 및 쓰기 거부

```bash
# [mongodb1에서 진행]
# Secondary 두 대에 각각 직접 접속 (서버마다 Enter password: 에 admin 비밀번호)
[root@mongodb1 ~]# for hp in mongodb2.cloud.com:27018 mongodb3.cloud.com:27019; do
[root@mongodb1 ~]# echo "===== $hp ====="
[root@mongodb1 ~]# mongosh --quiet "mongodb://$hp/?directConnection=true&authSource=admin" -u admin -p --eval '
  const h = db.hello();
  print("me=" + h.me + "  secondary=" + h.secondary);
  // Secondary에서 읽기 허용
  db.getMongo().setReadPref("secondary");
  print("read: " + JSON.stringify(db.getSiblingDB("seoul").rs_test.find({}, { _id: 0, msg: 1 }).toArray()));
  // 쓰기 시도 → 거부되어야 함
  try {
    db.getSiblingDB("seoul").rs_test.insertOne({ msg: "write on secondary" });
    print("write: SUCCEEDED (비정상)");
  } catch (e) {
    print("write: REJECTED -> " + e.codeName);
  }'
[root@mongodb1 ~]# done
# [mongodb1에서 진행]
# mongodb3에 직접 접속 (비밀번호를 천천히 다시 입력)
[root@mongodb1 ~]# mongosh --quiet "mongodb://mongodb3.cloud.com:27019/?directConnection=true&authSource=admin" -u admin -p --eval '
const h = db.hello();
print("me=" + h.me + "  secondary=" + h.secondary);
db.getMongo().setReadPref("secondary");
print("read: " + JSON.stringify(db.getSiblingDB("seoul").rs_test.find({}, { _id: 0, msg: 1 }).toArray()));
try {
  db.getSiblingDB("seoul").rs_test.insertOne({ msg: "write on secondary" });
  print("write: SUCCEEDED (비정상)");
} catch (e) {
  print("write: REJECTED -> " + e.codeName);
}'
```

### 3) readPreference 확인

```bash
# [mongodb1에서 진행]
# 접속 주소 (세 멤버 + rs0)
[root@mongodb1 ~]# RS="mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019"
# ① 기본값(primary): 읽기를 처리한 서버 확인 (Enter password: 에 admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin" -u admin -p --eval '
print("default         -> " + db.getSiblingDB("seoul").rs_test.find().explain().serverInfo.host)'
# ② secondaryPreferred: 5번 읽어서 처리한 서버 확인 (Enter password: 에 admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin&readPreference=secondaryPreferred" -u admin -p --eval '
for (let i = 1; i <= 5; i++) {
  print("secondaryPref #" + i + " -> " + db.getSiblingDB("seoul").rs_test.find().explain().serverInfo.host);
}'
# ③ 테스트 컬렉션 삭제 (Enter password: 에 admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin" -u admin -p --eval '
print("drop rs_test: " + db.getSiblingDB("seoul").rs_test.drop());
print("seoul collections: " + JSON.stringify(db.getSiblingDB("seoul").getCollectionNames()))'
```

## 7. Failover 테스트

### 1) Primary 중지

```bash
# [mongodb1에서 진행]
# 중지 전: 내가 Primary인지 확인 (로그인 없이 hello)
[root@mongodb1 ~]# mongosh --quiet --host 127.0.0.1 --port 27017 --eval 'print("before: primary=" + db.hello().isWritablePrimary)'
# 중지 시각 기록 후 mongod 중지
[root@mongodb1 ~]# date '+stop at %H:%M:%S'; systemctl stop mongod
# 중지 확인
[root@mongodb1 ~]# systemctl is-active mongod
[root@mongodb1 ~]# ss -tln | grep -c ':27017'
```

### 2) 새로운 Primary 선출 확인

```bash
# [mongodb2에서 진행]
# 위치 확인 (서버가 바뀜)
[root@mongodb2 ~]# hostname; whoami; pwd
# 남은 두 멤버의 역할 확인 (로그인 없이 hello)
[root@mongodb2 ~]# for hp in mongodb2.cloud.com:27018 mongodb3.cloud.com:27019; do
[root@mongodb2 ~]# mongosh --quiet "mongodb://$hp/?directConnection=true" --eval \
'const h=db.hello(); print(h.me + "  primary=" + h.isWritablePrimary + "  secondary=" + h.secondary + "  현재 Primary=" + h.primary)'
[root@mongodb2 ~]# done
# 레플리카셋 주소로 접속 → 새 Primary에 쓰기 + 상태·선출 시각 확인 (Enter password: 에 admin 비밀번호)
[root@mongodb2 ~]# mongosh --quiet "mongodb://mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin" \
-u admin -p --eval '
// 각 멤버 상태 (mongodb1은 연결 안 됨으로 나와야 함)
rs.status().members.forEach(m => print(m.name + "  " + m.stateStr + "  health=" + m.health + (m.electionDate ? "  선출 시각=" + m.electionDate.toString() : "")));
// 새 Primary에 쓰기 (살아 있는 2대 = 과반수에 기록)
const t = db.getSiblingDB("seoul").failover_test;
const r = t.insertOne({ msg: "write after failover", at: new Date() }, { writeConcern: { w: "majority" } });
print("write -> " + db.hello().primary + "  acknowledged=" + r.acknowledged);'
```

### 3) 복귀 확인

```bash
# [mongodb1에서 진행]
# 위치 확인 (서버가 바뀜)
[root@mongodb1 ~]# hostname; whoami; pwd
# mongod 시작
[root@mongodb1 ~]# date '+start at %H:%M:%S'; systemctl start mongod; systemctl is-active mongod
# 3초마다 mongodb1의 역할 출력 (최대 60초, PRIMARY가 되면 멈춤)
[root@mongodb1 ~]# for i in $(seq 1 20); do
[root@mongodb1 ~]# sleep 3
[root@mongodb1 ~]# S=$(mongosh --quiet --host 127.0.0.1 --port 27017 --eval 'const h=db.hello(); print(h.isWritablePrimary ? "PRIMARY" : (h.secondary ? "SECONDARY" : "STARTUP/OTHER"))' 2>/dev/null)
[root@mongodb1 ~]# echo "$(date +%H:%M:%S)  mongodb1=$S"
[root@mongodb1 ~]# [ "$S" = "PRIMARY" ] && break
[root@mongodb1 ~]# done
# 최종 상태 + 꺼져 있던 동안의 데이터가 mongodb1에 복제됐는지 확인 + 테스트 컬렉션 삭제 (Enter password: 에 admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin" \
-u admin -p --eval '
rs.status().members.forEach(m => print(m.name + "  " + m.stateStr + "  health=" + m.health));
const t = db.getSiblingDB("seoul").failover_test;
print("failover_test on primary: " + JSON.stringify(t.find({}, { _id: 0, msg: 1 }).toArray()));
print("drop failover_test: " + t.drop());'
```

## 8. 계정 및 컬렉션 생성

### 1) 앱 계정 생성

```bash
# [mongodb1에서 진행]
# admin으로 레플리카셋에 로그인 (1번째 Enter password: admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin" \
-u admin -p --eval '
const a = db.getSiblingDB("admin");
// 이미 있는 계정 확인 (admin만 있어야 함)
print("before: " + a.getUsers().users.map(u => u.user).join(", "));

// 2번째 Enter password: kafka_connect 비밀번호
print("[kafka_connect]");
a.createUser({ user: "kafka_connect", pwd: passwordPrompt(), roles: [ { role: "readWrite", db: "seoul" } ] });

// 3번째 Enter password: backend 비밀번호
print("[backend]");
a.createUser({ user: "backend", pwd: passwordPrompt(), roles: [ { role: "readWrite", db: "seoul" } ] });

// 4번째 Enter password: reader 비밀번호
print("[reader]");
a.createUser({ user: "reader", pwd: passwordPrompt(), roles: [ { role: "read", db: "seoul" } ] });

// 결과 확인: 계정별 권한
a.getUsers().users.forEach(u => print(u.user + "  ->  " + u.roles.map(r => r.role + "@" + r.db).join(", ")));'
```

### 2) DB·컬렉션·인덱스 생성

```bash
# [mongodb1에서 진행]
# admin으로 레플리카셋에 로그인 (Enter password: admin 비밀번호)
[root@mongodb1 ~]# mongosh --quiet "mongodb://mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin" \
-u admin -p --eval '
const s = db.getSiblingDB("seoul");
// 기존 컬렉션 확인 (비어 있어야 함)
print("before: " + JSON.stringify(s.getCollectionNames()));

// places: 121장소 기본 정보
s.createCollection("places");
s.places.createIndex({ area_cd: 1 }, { unique: true, name: "uq_area_cd" });
s.places.createIndex({ location: "2dsphere" }, { name: "geo_location" });
s.places.createIndex({ category: 1 }, { name: "ix_category" });

// live: 장소별 최신 상태 1건
s.createCollection("live");
s.live.createIndex({ area_cd: 1 }, { unique: true, name: "uq_area_cd" });

// history: 5분 스냅샷 시계열, 90일 보관
s.createCollection("history", {
  timeseries: { timeField: "ts", metaField: "area_cd", granularity: "minutes" },
  expireAfterSeconds: 60 * 60 * 24 * 90
});

// 확인: 컬렉션 종류
s.getCollectionInfos().forEach(c => print(c.name + "  type=" + c.type + (c.options.timeseries ? "  timeField=" + c.options.timeseries.timeField + "  metaField=" + c.options.timeseries.metaField + "  expireAfterSeconds=" + c.options.expireAfterSeconds : "")));

// 확인: 컬렉션별 인덱스
["places", "live", "history"].forEach(n => print(n + " indexes: " + s[n].getIndexes().map(i => i.name + (i.unique ? "(unique)" : "")).join(", ")));'
```

### 3) 계정 권한 확인

```bash
# [mongodb1에서 진행]
# 레플리카셋 주소
[root@mongodb1 ~]# RS="mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019"
# ① kafka_connect (Enter password: kafka_connect 비밀번호)
[root@mongodb1 ~]# echo "===== kafka_connect ====="
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin" -u kafka_connect -p --eval '
const s = db.getSiblingDB("seoul");
// live: 같은 장소를 2번 upsert → 1건만 남아야 함
s.live.updateOne({ area_cd: "TEST" }, { $set: { congest: "여유", updated_at: new Date() } }, { upsert: true });
s.live.updateOne({ area_cd: "TEST" }, { $set: { congest: "붐빔", updated_at: new Date() } }, { upsert: true });
print("live upsert: count=" + s.live.countDocuments({ area_cd: "TEST" }) + "  congest=" + s.live.findOne({ area_cd: "TEST" }).congest);
// history: 시계열 쓰기
s.history.insertOne({ area_cd: "TEST", ts: new Date(), congest: "붐빔" });
print("history insert: count=" + s.history.countDocuments({ area_cd: "TEST" }));
// 계정 만들기 → 거부되어야 함
try { db.getSiblingDB("admin").createUser({ user: "x", pwd: "x", roles: [] }); print("createUser: SUCCEEDED (비정상)"); }
catch (e) { print("createUser: REJECTED -> " + e.codeName); }'
# ② backend (Enter password: backend 비밀번호)
[root@mongodb1 ~]# echo "===== backend ====="
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin&readPreference=secondaryPreferred" -u backend -p --eval '
const s = db.getSiblingDB("seoul");
// places 쓰기 (쓰기는 항상 Primary로 감)
s.places.insertOne({ area_cd: "TEST", area_nm: "테스트", category: "공원", location: { type: "Point", coordinates: [126.977, 37.579] } }, { writeConcern: { w: "majority" } });
// 같은 area_cd 다시 넣기 → 고유 인덱스로 거부되어야 함
try { s.places.insertOne({ area_cd: "TEST" }); print("duplicate insert: SUCCEEDED (비정상)"); }
catch (e) { print("duplicate insert: REJECTED -> " + e.codeName); }
// Secondary에서 읽기 + 반경 1km 좌표 검색 (2dsphere 인덱스 사용)
const near = s.places.find({ location: { $near: { $geometry: { type: "Point", coordinates: [126.977, 37.579] }, $maxDistance: 1000 } } });
print("geo $near: " + JSON.stringify(near.toArray().map(d => d.area_nm)) + "  read from=" + s.places.find().explain().serverInfo.host);
// admin DB 읽기 → 거부되어야 함
try { db.getSiblingDB("admin").system.users.findOne(); print("admin read: SUCCEEDED (비정상)"); }
catch (e) { print("admin read: REJECTED -> " + e.codeName); }'
# ③ reader (Enter password: reader 비밀번호)
[root@mongodb1 ~]# echo "===== reader ====="
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin" -u reader -p --eval '
const s = db.getSiblingDB("seoul");
// 읽기 → 되어야 함
print("read live: " + s.live.countDocuments({ area_cd: "TEST" }) + "건");
// 쓰기 → 거부되어야 함
try { s.live.insertOne({ area_cd: "X" }); print("write: SUCCEEDED (비정상)"); }
catch (e) { print("write: REJECTED -> " + e.codeName); }'
# ④ 테스트 문서 정리 (Enter password: admin 비밀번호)
[root@mongodb1 ~]# echo "===== cleanup ====="
[root@mongodb1 ~]# mongosh --quiet "mongodb://$RS/?replicaSet=rs0&authSource=admin" -u admin -p --eval '
const s = db.getSiblingDB("seoul");
["places", "live", "history"].forEach(n => print(n + " deleted: " + s[n].deleteMany({ area_cd: "TEST" }).deletedCount));
["places", "live", "history"].forEach(n => print(n + " count: " + s[n].countDocuments({})));'
```

