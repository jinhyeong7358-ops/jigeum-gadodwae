# MariaDB · Master/Slave

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- 정형 데이터(city_structured)를 저장하는 MariaDB 2대입니다.
- Master(.104)가 쓰기를 받고, Slave(.105)가 복제해 읽기 전용으로 씁니다. 바깥에서는 NAT 3306(Master) · 3307(Slave).

```bash
[mariadb1 (Master) 10.10.56.104] → 복제 → [mariadb2 (Slave) 10.10.56.105]
  /etc/my.cnf.d/replication-master.cnf      /etc/my.cnf.d/replication-slave.cnf
```

| 서버 | IP | 비고 |
|---|---|---|
| mariadb1 (Master) | 10.10.56.104 | NAT 3306 |
| mariadb2 (Slave) | 10.10.56.105 | NAT 3307 |

## 1. 시스템 설정

### 1) 현재 상태 확인

```bash
# 시스템 패키지 업데이트 및 필수 도구 설치
[root@mariadb1 ~]# sudo dnf update -y
[root@mariadb1 ~]# sudo dnf install -y curl wget git tar policycoreutils-python-utils iptables-services
# nmcli로 고정 IP 설정: 리눅스 GUI를 활용해 지정하였고, IP 10.10.56.104(~.105)으로 접속하였기에 생략한다.
# ip 확인
[root@mariadb1 ~]# ip a
```

### 2) hostname 설정

```bash
# hostname 확인: 서버 설치 과정에서 hostname을 각각 mariadb1(2).cloud.com로 설정하였기에 생략한다.
```

### 3) /etc/hosts 등록

```bash
# natServer에서 필수적으로 진행
[root@mariadb1 ~]# vi /etc/hosts
# etc/hosts 파일 편집
> 10.10.56.104 mariadb1.cloud.com mariadb1
> 10.10.56.105 mariadb2.cloud.com mariadb2
```

### 4) 시간 동기화

```bash
# 현재 시간대 확인, gui 설치 과정에서 서울/아시아로 설정
[root@mariadb1 ~]# timedatectl
# chrony 패키지 설치 & 부팅 시 실행 & 재부팅
[root@mariadb1 ~]# sudo dnf install -y chrony
[root@mariadb1 ~]# sudo systemctl enable --now chronyd
[root@mariadb1 ~]# sudo systemctl restart chronyd
# 동기화 상태 검증
[root@mariadb1 ~]# chronyc tracking
[root@mariadb1 ~]# chronyc sources -v
```

### 5) 방화벽 포트 열기

```bash
# 기존 방화벽 규칙 확인: firewalld가 꺼져 있는지와 iptables INPUT 체인의 기본 정책(DROP인지 ACCEPT인지), 그리고 이미 들어가 있는 규칙인지 확인
[root@mariadb1 ~]# sudo systemctl is-active firewalld iptables
[root@mariadb1 ~]# sudo iptables -L INPUT -n --line-numbers
# MariaDB 설치 전 3306 포트 방화벽 허용 규칙 미리 추가 및 저장
# Master(10.10.56.104)에서 Slave(10.10.56.105) 및 NAT(10.10.0.221)의 3306 허용
[root@mariadb1 ~]# sudo iptables -I INPUT 1 -p tcp -s 10.10.56.105 --dport 3306 -j ACCEPT
[root@mariadb1 ~]# sudo iptables -I INPUT 1 -p tcp -s 10.10.0.221 --dport 3306 -j ACCEPT
[root@mariadb1 ~]# sudo service iptables save
# Slave(10.10.56.105)에서도 NAT(10.10.0.221)의 3306 허용 (필요 시)
[root@mariadb1 ~]# sudo iptables -I INPUT 1 -p tcp -s 10.10.0.221 --dport 3306 -j ACCEPT
[root@mariadb1 ~]# sudo service iptables save
# sudo iptables -L INPUT -n --line-numbers 실행 시 dpt:3306 ACCEPT 규칙이 목록에 보여야 함
# SELinux 포트 매핑 사전 확인: MariaDB 1,2에서 모두 확인
[root@mariadb1 ~]# sudo semanage port -l | grep 3306
# mysqld_port_t 항목에 3306이 포함되어 있는지 확인
```

### 6) 서버 간 통신 확인

```bash
# 외부 서버에 ping 테스트로 인터넷 연결 확인
[root@mariadb1 ~]# ping 8.8.8.8
# 연결될 내부 서버에 ping 테스트로 내부망 연결 확인
# natServer: 10.10.0.221
[root@mariadb1 ~]# ping 10.10.0.221
# 다른 내부 서버와 연결 확인: mongoDB,다른 mariaDB,elasticsearch,kibana
[root@mariadb1 ~]# ping 10.10.56.101
[root@mariadb1 ~]# ping 10.10.56.102
[root@mariadb1 ~]# ping 10.10.56.103
[root@mariadb1 ~]# ping 10.10.56.104
<- mariadb2에서
[root@mariadb1 ~]# ping 10.10.56.105
<- mariadb1에서
[root@mariadb1 ~]# ping 10.10.56.111
[root@mariadb1 ~]# ping 10.10.56.112
```

## 2. master, slave 공통 설정

### 1) mariadb 설치

```bash
# MariaDB 서버 설치 (Rocky Linux dnf 기준)
[root@mariadbN ~]# sudo dnf install -y mariadb-server
# MariaDB 서비스 시작 및 부팅 시 자동 시작 활성화
[root@mariadbN ~]# sudo systemctl enable --now mariadb
# 서비스 상태 및 버전 확인
[root@mariadbN ~]# sudo systemctl status mariadb --no-pager
[root@mariadbN ~]# mariadb --version
```

### 2) 상대 노드(상대 IP)의 MariaDB(3306) 포트 허용 규칙 추가

```bash
# mariadb1(master)
[root@mariadb1 ~]# sudo iptables -A INPUT -p tcp -s 10.10.56.105 --dport 3306 -j ACCEPT
# mariadb2(slave)
[root@mariadb2 ~]# sudo iptables -A INPUT -p tcp -s 10.10.56.104 --dport 3306 -j ACCEPT
```

### 3) 변경된 iptables 규칙 저장 & 현재 규칙 확인

```bash
# 2. 변경된 iptables 규칙 저장 및 현재 규칙 확인
[root@mariadbN ~]# sudo iptables-save | sudo tee /etc/sysconfig/iptables >/dev/null
[root@mariadbN ~]# sudo iptables -L INPUT -n --line-numbers
```

### 4) 양쪽 VM 간 ping 및 3306 포트 도달성 확인 (DB-Master에서 DB-Slave로 테스트 예시)

```bash
[root@mariadb1 ~]# ping -c 3 10.10.56.105
```

## 3. master 설정

### 1) DB-Master 설정 및 복제 계정 생성

```bash
# /etc/my.cnf.d/replication-master.cnf
# [파일 위치: /etc/my.cnf.d/replication-master.cnf]
# [적용 VM: DB-Master (10.10.56.104)]
> [mysqld]
# 클러스터/복제 환경에서 노드를 고유하게 식별하는 ID (Master와 Slave는 반드시 달라야 함)
> server-id = 1
# 10.10.56.104 인터페이스(또는 모든 인터페이스 0.0.0.0)에서 접속 수신
> bind-address = 10.10.56.104
# 바이너리 로그 활성화 (Master의 변경 이력을 기록해 Slave로 전송)
> log_bin = /var/log/mariadb/mariadb-bin
# 바이너리 로그 포맷 (ROW 방식은 데이터 정합성 및 비결정적 함수 복제에 유리)
> binlog_format = ROW
# 복제 대상 데이터베이스 지정 (필요에 따라 실제 서비스 DB명으로 수정)
# 해당 내용은 비활성화하고 테스트를 진행했으며, 복제할 DB가 추가되면 지정 예정
# binlog_do_db = seoul
# 시스템 DB 복제를 피하려면 아래처럼 제외 지정 가능
> binlog_ignore_db = mysql
> binlog_ignore_db = performance_schema
> binlog_ignore_db = information_schema
> binlog_ignore_db = sys
# 문자셋 통일 (한글/이모지 깨짐 방지)
> character-set-server = utf8mb4
> collation-server = utf8mb4_unicode_ci
```

### 2) 설정 후 서비스 재시작

```bash
[root@mariadb1 ~]# sudo systemctl restart mariadb
[root@mariadb1 ~]# sudo systemctl status mariadb --no-pager
```

### 3) mariadb 접속 후 복제용 계정 및 관리용 계정(adminc) 생성 및 바이너리 로그 위치 확인

```bash
# 1. Slave가 바이너리 로그를 읽어갈 전용 복제 계정 생성 (비밀번호는 실제 환경에 맞게 변경)
CREATE USER 'admin'@'10.10.56.105' IDENTIFIED BY '********';
GRANT REPLICATION SLAVE ON *.* TO 'admin'@'10.10.56.105';
# 2. 운영/점검용 비루트 계정(adminc) 생성 (로컬 및 서버망 접근 기준)
CREATE USER 'adminc'@'localhost' IDENTIFIED BY '********';
CREATE USER 'adminc'@'10.10.56.%' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON *.* TO 'adminc'@'localhost' WITH GRANT OPTION;
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX ON seoul.* TO 'adminc'@'10.10.56.%';
# 3. 권한 변경 사항 즉시 반영
FLUSH PRIVILEGES;
# 4. 복제 대상 DB 생성 (초기 스키마/데이터 동기화용)
CREATE DATABASE IF NOT EXISTS seoul
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
# 5. 현재 Master의 바이너리 로그 파일명(File)과 위치(Position) 확인 -> Slave 설정 시 필수 기록
SHOW MASTER STATUS\G
# 기대: mariadb-bin.000001, 532 확인
# Slave의 4-1 로 이어짐
```

### 4) 복제 동작 테스트 및 검증

```bash
USE seoul;
# 복제 확인용 테스트 테이블 생성
CREATE TABLE IF NOT EXISTS repl_test (
  id INT AUTO_INCREMENT PRIMARY KEY,
  note VARCHAR(100) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
# 테스트 데이터 삽입
INSERT INTO repl_test (note) VALUES ('master-to-slave-test-1');
SELECT * FROM repl_test;
```

### 5) 읽기 전용 계정 생성

```bash
# mariadb 접속 후 실행
# 모든 권한이 있는 admin 계정, 읽기 전용 admin_readonly 계정 생성
# 카프카 읽기 전용 계정 생성
CREATE USER 'admin'@'%' IDENTIFIED BY '********';
CREATE USER 'admin_readonly'@'%' IDENTIFIED BY '********';
CREATE USER 'kafka_connect_mariadb1'@'%' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%' WITH GRANT OPTION;
GRANT SELECT ON *.* TO 'admin_readonly'@'%';
GRANT SELECT, INSERT, UPDATE, CREATE, INDEX, ALTER ON seoul.*
> TO 'kafka_connect_mariadb1'@'%';
FLUSH PRIVILEGES;
```

### 6) 수집하는 데이터 저장용 seoul DB 생성

```bash
# mariadb 접속 후 실행
SHOW CREATE DATABASE seoul;
SHOW CREATE TABLE seoul.city_structured\G
```

## 4. Slave 설정

### 1) DB-Slave 설정 및 복제 시작

```bash
# [파일 위치: /etc/my.cnf.d/replication-slave.cnf]
# [적용 VM: DB-Slave (10.10.56.105)]
> [mysqld]
# Master(server-id=1)와 중복되지 않는 고유 ID
> server-id = 2
# Slave 수신 IP 바인딩
> bind-address = 10.10.56.105
# 릴레이 로그 설정 (Master에서 받은 binlog를 임시 저장 후 적용)
> relay-log = /var/log/mariadb/mariadb-relay-bin
# Slave가 받은 변경 이력을 자신의 binlog에도 남길지 여부 (체이닝/백업 시 유용)
> log_bin = /var/log/mariadb/mariadb-bin
> binlog_format = ROW
# 복제 대상 DB 지정(필요에 따라 실제 서비스 DB명으로 수정)
# 해당 내용은 비활성화하고 테스트를 진행했으며, 복제할 DB가 추가되면 지정 예정
# replicate-do-db = seoul
# 시스템 DB 복제를 피하려면 아래처럼 제외 지정 가능
> binlog_ignore_db = mysql
> binlog_ignore_db = performance_schema
> binlog_ignore_db = information_schema
> binlog_ignore_db = sys
# 일반 애플리케이션/조회 계정의 실수 쓰기 방지 (REPLICATION SLAVE 권한 계정은 예외)
> read_only = 1
# 문자셋 통일
> character-set-server = utf8mb4
> collation-server = utf8mb4_unicode_ci
```

### 2) 설정 후 DB-Slave에서 MariaDB 재시작

```bash
[root@mariadb2 ~]# sudo systemctl restart mariadb
[root@mariadb2 ~]# sudo systemctl status mariadb --no-pager
```

### 3) Master 연결 및 복제 스레드 시작

```bash
# [실행 VM: DB-Slave (10.10.56.105) - mariadb 클라이언트 접속 후 실행]
# 기존 복제 설정이 있다면 초기화 후 진행
STOP SLAVE;
RESET SLAVE ALL;
# Master(10.10.56.104)와 복제 연결 정보 구성
CHANGE MASTER TO
  MASTER_HOST = '10.10.56.104',
  MASTER_PORT = 3306,
  MASTER_USER = 'admin',
  MASTER_PASSWORD = '<비밀번호>',
  MASTER_LOG_FILE = 'mariadb-bin.000001',   #Master의 File 값으로 교체
  MASTER_LOG_POS = 532;                     #Master의 Position 값으로 교체
# 복제 시작
START SLAVE;
# 복제 상태 확인
SHOW SLAVE STATUS\G
<- Slave_IO_Running, Slave_SQL_Running 둘 다 Yes여야 정상
# Master의 3 - 4로 이어짐
```

### 4) 데이터 동기화 및 read_only 동작 확인

```bash
USE seoul;
# Master에서 넣은 데이터가 복제되었는지 조회
SELECT * FROM repl_test;
# 복제 지연(Seconds_Behind_Master) 및 스레드 상태 재확인
SHOW SLAVE STATUS\G
```

