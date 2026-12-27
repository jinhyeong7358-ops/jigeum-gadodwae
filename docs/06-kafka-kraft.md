# Kafka · KRaft 3대

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- Kafka 4.4.0 브로커 3대(KRaft, broker + controller 겸임)로 데이터 길목을 만듭니다.
- 같은 서버에 정제 컨슈머(refiner), Redis 컨슈머(redis-writer), Kafka Connect 워커(8083)를 함께 올립니다.
- Connect 커넥터 9개가 MongoDB · MariaDB · Elasticsearch 로 적재합니다.

```bash
[kafka1 .111] [kafka2 .112] [kafka3 .113]
  Kafka 9092(broker) · 9093(controller)   node.id 1 · 2 · 3
  refiner · redis-writer (계정 consumer, /opt/consumer)
  Kafka Connect 8083 (계정 connect, /opt/connect)
```

| 서버 | IP | 비고 |
|---|---|---|
| kafka1 | 10.10.56.111 | kafka1.cloud.com |
| kafka2 | 10.10.56.112 | kafka2.cloud.com |
| kafka3 | 10.10.56.113 | kafka3.cloud.com |

## 1. 시스템 설정

### 1) 현재 상태 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 지금 어느 서버, 어느 계정, 어느 위치인지 확인
[root@kafkaN ~]# hostname; whoami; pwd
# OS 이름과 버전 확인
[root@kafkaN ~]# grep -E '^(NAME|VERSION_ID)=' /etc/os-release
# 네트워크 카드별 IP 확인 (내부망 10.10.56.11x가 있는지)
[root@kafkaN ~]# ip -4 -br addr
# 네트워크 카드별 MAC 확인 (복제한 VM끼리 겹치는지)
[root@kafkaN ~]# ip -br link
# 메모리 확인 (VM당 4G 예정)
[root@kafkaN ~]# free -h | head -2
# 디스크 여유 공간 확인 (Kafka 데이터가 쌓일 / 기준)
[root@kafkaN ~]# df -h / | tail -1
# 부팅 모드 확인 (graphical.target이면 GUI가 켜져 있음)
[root@kafkaN ~]# systemctl get-default
# SELinux·방화벽 상태 확인
[root@kafkaN ~]# getenforce; systemctl is-active firewalld
# Java가 이미 설치돼 있는지 확인 (2장 참고용)
[root@kafkaN ~]# java -version 2>&1 | head -1
```

### 2) hostname 설정

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# hostname 설정
[root@kafkaN ~]# hostnamectl set-hostname kafka1.cloud.com
[root@kafkaN ~]# hostnamectl set-hostname kafka2.cloud.com
[root@kafkaN ~]# hostnamectl set-hostname kafka3.cloud.com
```

### 3) /etc/hosts 등록

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 현재 hosts 내용 확인 (예전에 등록한 kafka 줄이 있는지)
[root@kafkaN ~]# cat /etc/hosts
# 원본 백업
[root@kafkaN ~]# mkdir -p /root/backup/kafka
[root@kafkaN ~]# cp -p /etc/hosts /root/backup/kafka/hosts.orig
# 세 서버의 이름과 IP 등록
[root@kafkaN ~]# cat >> /etc/hosts << 'EOF'
> 10.10.56.111 kafka1.cloud.com kafka1
> 10.10.56.112 kafka2.cloud.com kafka2
> 10.10.56.113 kafka3.cloud.com kafka3
> EOF
# 등록 확인
[root@kafkaN ~]# grep kafka /etc/hosts
<- kafka 줄이 정확히 3줄이어야 함
# IPv4로 이름이 풀리는지 확인 (자기 이름 포함)
[root@kafkaN ~]# for h in kafka1 kafka2 kafka3; do getent ahostsv4 $h.cloud.com | head -1; done
```

### 4) 시간 동기화

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# chrony 설치 여부 확인
[root@kafkaN ~]# rpm -q chrony
# chronyd 켜기 + 부팅 시 자동 시작
[root@kafkaN ~]# systemctl enable --now chronyd
# 서비스 상태 확인
[root@kafkaN ~]# systemctl is-active chronyd
# 시간대·동기화 상태 확인
[root@kafkaN ~]# timedatectl | grep -E 'Time zone|System clock synchronized|NTP service'
# 기준 시간 서버 확인 (^* 표시가 붙은 줄이 현재 기준)
[root@kafkaN ~]# chronyc sources | head -8
```

### 5) 방화벽 포트 열기

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 현재 열린 포트·서비스 확인
[root@kafkaN ~]# firewall-cmd --list-all | grep -E 'interfaces|services|ports'
<- enp0s8이 interfaces에 있는지도 확인
# 9092(broker), 9093(controller) 영구 허용 + 반영
[root@kafkaN ~]# firewall-cmd --permanent --add-port=9092/tcp --add-port=9093/tcp
[root@kafkaN ~]# firewall-cmd --reload
# 확인
[root@kafkaN ~]# firewall-cmd --list-ports
```

### 6) 서버 간 통신 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 세 서버에 이름으로 ping 각 2번 (자기 자신 포함)
[root@kafkaN ~]# for h in kafka1 kafka2 kafka3; do
[root@kafkaN ~]# ping -4 -c 2 -W 2 $h.cloud.com > /dev/null && echo "$h OK" || echo "$h FAIL"
[root@kafkaN ~]# done
# Kafka 다운로드 사이트 접속 확인 (3장에서 사용, HTTP 응답 코드만 출력)
[root@kafkaN ~]# curl -s -o /dev/null -w "dlcdn.apache.org HTTP %{http_code}\n" https://dlcdn.apache.org/kafka/
[root@kafkaN ~]# curl -s -o /dev/null -w "downloads.apache.org HTTP %{http_code}\n" https://downloads.apache.org/kafka/
```

## 2. Java 설치

### 1) Java 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Rocky 저장소에 있는 OpenJDK headless 패키지 목록 (설치는 아직 안 함)
[root@kafkaN ~]# dnf list available 'java-*-openjdk-headless' 2>/dev/null | grep -E 'openjdk-headless'
# 이미 설치된 Java가 있는지 확인
[root@kafkaN ~]# rpm -qa | grep -iE 'openjdk|jdk' || echo "no java installed"
<- 없어야 함
```

### 2) 설치(Java-21.0.13)

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Java 21 headless 설치
[root@kafkaN ~]# dnf install -y java-21-openjdk-headless
# 설치된 Java 패키지 확인
[root@kafkaN ~]# rpm -qa | grep -E '^java-21-openjdk' | sort
```

### 3) 버전 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Java 실행 확인 (버전 출력)
[root@kafkaN ~]# java -version 2>&1
# java 명령의 실제 위치 (심볼릭 링크를 끝까지 따라감)
[root@kafkaN ~]# readlink -f "$(command -v java)"
# JAVA_HOME으로 쓸 경로 (java 실행 파일의 두 단계 위 폴더)
[root@kafkaN ~]# dirname "$(dirname "$(readlink -f "$(command -v java)")")"
# 여러 Java가 있는지 확인
[root@kafkaN ~]# alternatives --display java | head -3
<- 21 하나만 있어야 함
```

## 3. Kafka 설치

### 1) kafka 전용 계정 및 폴더 생성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# kafka 계정이 이미 있는지 확인
[root@kafkaN ~]# id kafka 2>/dev/null || echo "no kafka user"
<- 없으면 "no kafka user" 출력 → 정상
# Kafka 실행 전용 시스템 계정 생성 (로그인 불가, 홈 폴더 없음)
[root@kafkaN ~]# useradd --system --no-create-home --shell /sbin/nologin kafka
# 데이터 폴더와 로그 폴더 생성
[root@kafkaN ~]# mkdir -p /var/lib/kafka/data /var/log/kafka
# 두 폴더의 소유자를 kafka 계정으로 변경
[root@kafkaN ~]# chown -R kafka:kafka /var/lib/kafka /var/log/kafka
# 소유자만 읽기·쓰기·실행, 그룹은 읽기만, 나머지는 접근 불가 (750)
[root@kafkaN ~]# chmod 750 /var/lib/kafka /var/lib/kafka/data /var/log/kafka
# 결과 확인: 계정 정보, 로그인 셸, 폴더 소유자·권한
[root@kafkaN ~]# id kafka; getent passwd kafka; ls -ld /var/lib/kafka /var/lib/kafka/data /var/log/kafka
```

### 2) 다운로드 및 체크섬 검증

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 다운로드 전용 새 폴더 생성 후 이동 (작업 파일을 /opt와 섞지 않기 위함)
[root@kafkaN ~]# mkdir -p /tmp/kafka-dl && cd /tmp/kafka-dl
# Kafka 설치 파일(tgz) 다운로드 (CDN, 약 100MB 이상)
[root@kafkaN kafka-dl]# curl -fLO https://dlcdn.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz
# 체크섬 파일은 Apache 본 사이트에서 따로 다운로드 (파일과 출처를 분리해야 검증 의미가 있음)
[root@kafkaN kafka-dl]# curl -fLO https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz.sha512
# 공개된 SHA-512 값 추출 (공백·줄바꿈 제거, "파일명:" 앞부분 제거, 소문자 변환)
> published=$(tr -d ' \n' < kafka_2.13-4.4.0.tgz.sha512 | sed 's/.*://' | tr 'A-Z' 'a-z')
# 내려받은 파일의 실제 SHA-512 계산
> actual=$(sha512sum kafka_2.13-4.4.0.tgz | awk '{print $1}')
# 두 값 비교
[root@kafkaN kafka-dl]# [ "$published" = "$actual" ] && echo "체크섬 OK" || echo "체크섬 불일치"
<- 일치하면 OK 출력
# 파일 크기와 체크섬 앞 16자리 확인
[root@kafkaN kafka-dl]# ls -lh kafka_2.13-4.4.0.tgz; echo "${actual:0:16}"
```

### 3) 압축해제 및 경로 정리

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 다운로드 폴더로 이동
[root@kafkaN ~]# cd /tmp/kafka-dl
# /opt 아래에 압축 해제 (kafka_2.13-4.4.0 폴더가 생김)
[root@kafkaN kafka-dl]# tar -xzf kafka_2.13-4.4.0.tgz -C /opt
# 고정 경로 /opt/kafka 를 버전 폴더에 연결 (심볼릭 링크)
[root@kafkaN kafka-dl]# ln -sfn /opt/kafka_2.13-4.4.0 /opt/kafka
# 설치 폴더 전체의 소유자를 kafka 계정으로 변경
[root@kafkaN kafka-dl]# chown -R kafka:kafka /opt/kafka_2.13-4.4.0
# 링크와 폴더의 소유자·권한 확인
[root@kafkaN kafka-dl]# ls -ld /opt/kafka /opt/kafka_2.13-4.4.0
# 설치된 폴더 구성 확인
[root@kafkaN kafka-dl]# ls /opt/kafka
# 설치된 Kafka 버전 확인
[root@kafkaN kafka-dl]# /opt/kafka/bin/kafka-topics.sh --version
<- Java 21로 실행되는지도 함께 확인
```

## 4. KRaft 설정

### 1) 설정 백업 및 기본값 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 백업 폴더 확인 (없으면 생성)
[root@kafkaN ~]# mkdir -p /root/backup/kafka
# 설정 폴더 전체를 원본 그대로 백업 (-a: 권한·시각 보존)
[root@kafkaN ~]# cp -a /opt/kafka/config /root/backup/kafka/config.orig
# 백업이 만들어졌는지 확인
[root@kafkaN ~]# ls /root/backup/kafka/config.orig
# 설정 폴더에 어떤 파일들이 있는지 확인
[root@kafkaN ~]# ls /opt/kafka/config
# server.properties에서 주석·빈 줄을 뺀 실제 적용 설정만 출력
[root@kafkaN ~]# grep -vE '^\s*(#|$)' /opt/kafka/config/server.properties
```

### 2) server.properties 작성

```bash
# [kafka1에서만 진행]
# server.properties를 전체 새로 작성 (원본은 /root/backup/kafka/config.orig 에 있음)
# - process.roles: 한 서버가 broker와 controller를 겸함
# - node.id: 서버 고유 번호 (kafka1=1)
# - controller.quorum.voters: 컨트롤러 3대를 "번호@IP:9093"으로 직접 지정 (정적 쿼럼)
# - listeners: 9092(클라이언트·복제용), 9093(컨트롤러 투표용)으로 대기
# - advertised.listeners: 다른 서버·Backend에 알려 줄 접속 주소 (자기 IP)
# - log.dirs: 데이터 저장 위치를 재부팅해도 남는 /var/lib/kafka/data로 변경
# - 복제 3, 최소 동기화 2: 한 대가 죽어도 데이터 유지 (3대 구성)
# - log.retention.hours=72: 메시지 3일 보관 (디스크 절약)
[root@kafka1 ~]# cat > /opt/kafka/config/server.properties <<'EOF'
> process.roles=broker,controller
> node.id=1
> controller.quorum.voters=1@10.10.56.111:9093,2@10.10.56.112:9093,3@10.10.56.113:9093
> listeners=PLAINTEXT://:9092,CONTROLLER://:9093
> inter.broker.listener.name=PLAINTEXT
> advertised.listeners=PLAINTEXT://10.10.56.111:9092,CONTROLLER://10.10.56.111:9093
> controller.listener.names=CONTROLLER
> listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,SSL:SSL,SASL_PLAINTEXT:SASL_PLAINTEXT,SASL_SSL:SASL_SSL
> num.network.threads=3
> num.io.threads=8
> socket.send.buffer.bytes=102400
> socket.receive.buffer.bytes=102400
> socket.request.max.bytes=104857600
> log.dirs=/var/lib/kafka/data
> num.partitions=3
> default.replication.factor=3
> min.insync.replicas=2
> num.recovery.threads.per.data.dir=2
> offsets.topic.replication.factor=3
> share.coordinator.state.topic.replication.factor=3
> share.coordinator.state.topic.min.isr=2
> transaction.state.log.replication.factor=3
> transaction.state.log.min.isr=2
> log.retention.hours=72
> log.segment.bytes=1073741824
> log.retention.check.interval.ms=300000
> EOF
# 파일 소유자가 kafka인지 확인
[root@kafka1 ~]# ls -l /opt/kafka/config/server.properties
<- kafka 계정이 읽을 수 있어야 함
# 서버별로 달라야 하는 값 확인 (node.id, advertised.listeners)
[root@kafka1 ~]# grep -E '^(node.id|advertised.listeners|log.dirs)' /opt/kafka/config/server.properties
# [kafka2에서만 진행]
# kafka1과 같은 구조이고, node.id와 advertised.listeners의 IP만 kafka2 값으로 다름
[root@kafka2 ~]# cat > /opt/kafka/config/server.properties <<'EOF'
> process.roles=broker,controller
> node.id=2
> controller.quorum.voters=1@10.10.56.111:9093,2@10.10.56.112:9093,3@10.10.56.113:9093
> listeners=PLAINTEXT://:9092,CONTROLLER://:9093
> inter.broker.listener.name=PLAINTEXT
> advertised.listeners=PLAINTEXT://10.10.56.112:9092,CONTROLLER://10.10.56.112:9093
> controller.listener.names=CONTROLLER
> listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,SSL:SSL,SASL_PLAINTEXT:SASL_PLAINTEXT,SASL_SSL:SASL_SSL
> num.network.threads=3
> num.io.threads=8
> socket.send.buffer.bytes=102400
> socket.receive.buffer.bytes=102400
> socket.request.max.bytes=104857600
> log.dirs=/var/lib/kafka/data
> num.partitions=3
> default.replication.factor=3
> min.insync.replicas=2
> num.recovery.threads.per.data.dir=2
> offsets.topic.replication.factor=3
> share.coordinator.state.topic.replication.factor=3
> share.coordinator.state.topic.min.isr=2
> transaction.state.log.replication.factor=3
> transaction.state.log.min.isr=2
> log.retention.hours=72
> log.segment.bytes=1073741824
> log.retention.check.interval.ms=300000
> EOF
# 파일 소유자 확인
[root@kafka2 ~]# ls -l /opt/kafka/config/server.properties
# 서버별로 달라야 하는 값 확인 (node.id, advertised.listeners)
[root@kafka2 ~]# grep -E '^(node.id|advertised.listeners|log.dirs)' /opt/kafka/config/server.properties
# [kafka3에서만 진행]
# kafka1과 같은 구조이고, node.id와 advertised.listeners의 IP만 kafka3 값으로 다름
[root@kafka3 ~]# cat > /opt/kafka/config/server.properties <<'EOF'
> process.roles=broker,controller
> node.id=3
> controller.quorum.voters=1@10.10.56.111:9093,2@10.10.56.112:9093,3@10.10.56.113:9093
> listeners=PLAINTEXT://:9092,CONTROLLER://:9093
> inter.broker.listener.name=PLAINTEXT
> advertised.listeners=PLAINTEXT://10.10.56.113:9092,CONTROLLER://10.10.56.113:9093
> controller.listener.names=CONTROLLER
> listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,SSL:SSL,SASL_PLAINTEXT:SASL_PLAINTEXT,SASL_SSL:SASL_SSL
> num.network.threads=3
> num.io.threads=8
> socket.send.buffer.bytes=102400
> socket.receive.buffer.bytes=102400
> socket.request.max.bytes=104857600
> log.dirs=/var/lib/kafka/data
> num.partitions=3
> default.replication.factor=3
> min.insync.replicas=2
> num.recovery.threads.per.data.dir=2
> offsets.topic.replication.factor=3
> share.coordinator.state.topic.replication.factor=3
> share.coordinator.state.topic.min.isr=2
> transaction.state.log.replication.factor=3
> transaction.state.log.min.isr=2
> log.retention.hours=72
> log.segment.bytes=1073741824
> log.retention.check.interval.ms=300000
> EOF
# 파일 소유자 확인
[root@kafka3 ~]# ls -l /opt/kafka/config/server.properties
# 서버별로 달라야 하는 값 확인 (node.id, advertised.listeners)
[root@kafka3 ~]# grep -E '^(node.id|advertised.listeners|log.dirs)' /opt/kafka/config/server.properties
```

### 3) clusterID 생성 및 저장소 포맷

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 세 서버가 똑같이 써야 하는 클러스터 ID (한 글자라도 다르면 클러스터가 안 묶임)
[root@kafkaN ~]# CLUSTER_ID=EMAWXVf5Srm8vyrMk9PFQw
# 포맷 전 데이터 폴더가 비어 있는지 확인
[root@kafkaN ~]# ls -A /var/lib/kafka/data
<- 아무것도 출력되지 않아야 정상
# kafka 계정으로 저장소 포맷 (root로 하면 파일 소유자가 root가 되어 5장에서 시작이 안 됨)
[root@kafkaN ~]# runuser -u kafka -- /opt/kafka/bin/kafka-storage.sh format -t $CLUSTER_ID -c /opt/kafka/config/server.properties
# 생성된 파일과 소유자 확인
[root@kafkaN ~]# ls -l /var/lib/kafka/data
# 메타데이터에서 클러스터 ID와 node.id 확인
[root@kafkaN ~]# cat /var/lib/kafka/data/meta.properties
```

### 4) 메모리(heap)와 실행 환경 설정

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 설정 전 메모리 현황 확인
[root@kafkaN ~]# free -h
<- total이 3.6Gi 안팎인지 확인
# Kafka 실행 환경 파일 작성
# - KAFKA_HEAP_OPTS: 힙 시작·최대 크기를 1G로 고정 (-Xms=-Xmx 이면 실행 중 크기 변동이 없음)
# - LOG_DIR: Kafka 로그를 /var/log/kafka 에 저장
# - JAVA_HOME: 2장에서 설치한 Java 21 위치
[root@kafkaN ~]# cat > /etc/sysconfig/kafka <<'EOF'
> KAFKA_HEAP_OPTS="-Xms1G -Xmx1G"
> LOG_DIR=/var/log/kafka
> JAVA_HOME=/usr/lib/jvm/java-21-openjdk
> EOF
# 환경 파일 내용 확인
[root@kafkaN ~]# cat /etc/sysconfig/kafka
# JAVA_HOME 경로가 실제로 존재하고 Java 21이 실행되는지 확인
[root@kafkaN ~]# ls -d /usr/lib/jvm/java-21-openjdk
[root@kafkaN ~]# /usr/lib/jvm/java-21-openjdk/bin/java -version
```

## 5. 서비스 등록 및 시작

### 1) systemd 서비스 파일 작성 및 등록

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# systemd 서비스 파일 작성
# - After/Wants: 네트워크가 올라온 뒤에 시작
# - User/Group: kafka 계정으로 실행 (root 아님)
# - EnvironmentFile: 4-4에서 만든 힙·로그·JAVA_HOME 설정을 읽음
# - ExecStart: Kafka 브로커 시작 명령 (server.properties 사용)
# - SuccessExitStatus=143: 정지(SIGTERM) 때의 종료 코드 143을 정상으로 처리
# - TimeoutStopSec=120: 종료 시 데이터를 안전하게 정리할 시간을 최대 120초 줌
# - Restart=on-failure, RestartSec=5: 비정상 종료 시 5초 뒤 재시작
# - LimitNOFILE: 열 수 있는 파일 수를 늘림 (Kafka는 파일을 많이 엶)
[root@kafkaN ~]# cat > /etc/systemd/system/kafka.service <<'EOF'
> [Unit]
> Description=Apache Kafka (KRaft broker and controller)
> After=network-online.target
> Wants=network-online.target
>
> [Service]
> Type=simple
> User=kafka
> Group=kafka
> EnvironmentFile=/etc/sysconfig/kafka
> ExecStart=/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
> SuccessExitStatus=143
> TimeoutStopSec=120
> Restart=on-failure
> RestartSec=5
> LimitNOFILE=100000
>
> [Install]
> WantedBy=multi-user.target
> EOF
# systemd가 새 서비스 파일을 읽도록 갱신
[root@kafkaN ~]# systemctl daemon-reload
# 부팅 시 자동 시작 등록 (지금 시작하지는 않음)
[root@kafkaN ~]# systemctl enable kafka
# 자동 시작 등록 여부 확인
[root@kafkaN ~]# systemctl is-enabled kafka
# 서비스 파일에 문법 오류가 없는지 검사
> systemd-analyze verify /etc/systemd/system/kafka.service
<- 아무 출력이 없으면 정상
# SELinux 상태 확인 (5-2에서 시작이 막히면 원인 후보)
[root@kafkaN ~]# getenforce
```

### 2) 서비스 시작 및 포트 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 세 서버 터미널에 거의 동시에(1분 안에) 붙여 넣어 주세요.
# Kafka 서비스 시작
[root@kafkaN ~]# systemctl start kafka
# 기동에 걸리는 시간 대기 (15초)
[root@kafkaN ~]# sleep 15
# 서비스 상태 확인
[root@kafkaN ~]# systemctl status kafka --no-pager | head -n 12
<- Active 줄과 Main PID 확인
# 9092, 9093 포트가 열렸는지 확인
[root@kafkaN ~]# ss -ltnp | grep -E ':(9092|9093)'
# 서비스 로그 마지막 15줄 확인
[root@kafkaN ~]# journalctl -u kafka -n 15 --no-pager
```

### 3) 서버 간 포트 통신 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 방화벽에 열려 있는 포트 확인
[root@kafkaN ~]# firewall-cmd --list-ports
<- 9092/tcp, 9093/tcp가 있어야 함
# 세 서버의 9092(브로커), 9093(컨트롤러)에 각각 접속 시도
[root@kafkaN ~]# for h in 10.10.56.111 10.10.56.112 10.10.56.113; do
[root@kafkaN ~]# for p in 9092 9093; do
[root@kafkaN ~]# timeout 3 bash -c "</dev/tcp/$h/$p" 2>/dev/null && echo "$h:$p OK" || echo "$h:$p FAIL"
[root@kafkaN ~]# done
[root@kafkaN ~]# done
<- 자기 자신 포함, 3초 안에 안 되면 FAIL
```

## 6. 클러스터 확인

### 1) 컨트롤러 quorum 상태 확인

```bash
# [kafka1에서만 진행]
# 컨트롤러 quorum 전체 상태 (클러스터 ID, 리더, 투표 멤버)
[root@kafka1 ~]# /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server 10.10.56.111:9092 describe --status
# 노드별 복제 상태 (리더/팔로워 역할, 뒤처진 정도)
[root@kafka1 ~]# /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server 10.10.56.111:9092 describe --replication
```

### 2) 브로커 목록 확인

```bash
# [kafka1에서만 진행]
# 클러스터 ID 확인 (4-3에서 정한 값과 같아야 함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-cluster.sh cluster-id --bootstrap-server 10.10.56.111:9092
# 등록된 브로커 목록 확인 (브로커마다 한 줄씩 출력되도록 "(id:" 줄만 추림)
[root@kafka1 ~]# /opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server 10.10.56.111:9092 | grep "(id:"
```

### 3) 테스트 토픽 생성 및 메세지 send&receive

```bash
# [kafka1에서만 진행]
# 테스트 토픽 생성 (파티션 3개, 복제본 3개)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic test-cluster --partitions 3 --replication-factor 3
# 토픽 구성 확인 (파티션별 Leader, Replicas, Isr)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic test-cluster
# kafka1(.111)로 테스트 메시지 3개 전송
[root@kafka1 ~]# printf 'hello-1\nhello-2\nhello-3\n' | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic test-cluster
# kafka3(.113)을 통해 처음부터 읽기 (10초 동안 새 메시지가 없으면 종료)
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.113:9092 --topic test-cluster --from-beginning --timeout-ms 10000
```

## 7. 장애 테스트

### 1) kafka3 서비스 중지(kafka3)

```bash
# [kafka3에서만 진행]
# 중지 전 상태 확인
[root@kafka3 ~]# systemctl is-active kafka
<- active여야 함
# Kafka 서비스 중지
[root@kafka3 ~]# systemctl stop kafka
<- 정상 종료, 몇 초 걸릴 수 있음
# 중지 후 상태 확인
[root@kafka3 ~]# systemctl is-active kafka
<- inactive여야 함
# 9092, 9093 포트가 닫혔는지 확인 (닫혔으면 "포트 닫힘" 출력)
[root@kafka3 ~]# ss -ltn | grep -E ':(9092|9093)' || echo "포트 닫힘"
```

### 2) 리더 이동 및 메세지 유지 확인, 쓰기 확인(kafka1)

```bash
# [kafka1에서만 진행]
# 토픽 구성 확인 (P1 Leader가 3이 아니어야 하고, Isr에서 3이 빠져야 함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic test-cluster
# 컨트롤러 복제 상태 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server 10.10.56.111:9092 describe --replication
<- kafka3의 Lag이 커지거나 마지막 접속 시각이 멈춰 있어야 함
# kafka3이 꺼진 상태에서 새 메시지 3개 전송
[root@kafka1 ~]# printf 'hello-4\nhello-5\nhello-6\n' | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic test-cluster
# kafka2(.112)를 통해 처음부터 읽기
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.112:9092 --topic test-cluster --from-beginning --timeout-ms 10000
<- hello-1~6이 모두 나와야 함, 10초 뒤 종료
```

### 3) kafka3 복귀 및 ISR 복구 확인(kafka3, kafka1)

```bash
# [kafka3에서만 진행]
# Kafka 서비스 다시 시작
[root@kafka3 ~]# systemctl start kafka
# 기동과 따라잡기를 위한 대기 (20초)
[root@kafka3 ~]# sleep 20
# 서비스 상태 확인
[root@kafka3 ~]# systemctl is-active kafka
<- active여야 함
# 9092, 9093 포트가 다시 열렸는지 확인
[root@kafka3 ~]# ss -ltn | grep -E ':(9092|9093)'
# [kafka1에서만 진행]
# 토픽 구성 확인 (세 파티션 모두 Isr에 1,2,3이 다시 들어와야 함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic test-cluster
# 컨트롤러 복제 상태 확인 (노드 3의 Lag이 0으로 돌아와야 함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server 10.10.56.111:9092 describe --replication
# 복귀한 kafka3(.113)을 통해 처음부터 읽기
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.113:9092 --topic test-cluster --from-beginning --timeout-ms 10000
<- hello-1~6 모두 나와야 함, 10초 뒤 종료
```

## 8. Topic 생성

### 1) 테스트 토픽 삭제 및 토픽 생성

```bash
# [kafka1에서만 진행]
# 접속 주소를 변수로 지정 (이 터미널에서만 유효)
[root@kafka1 ~]# BS=10.10.56.111:9092
# 6장 테스트 토픽 삭제
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --delete --topic test-cluster
<- 성공 시 출력 없음
# 서울 API 원본: 파티션 3, 복제 3, 72시간 보관
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic citydata.raw --partitions 3 --replication-factor 3 --config retention.ms=259200000 --config min.insync.replicas=2
# 정형 데이터 (MariaDB용)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic city.structured --partitions 3 --replication-factor 3 --config retention.ms=259200000 --config min.insync.replicas=2
# 반정형 데이터 (MongoDB용)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic city.semi --partitions 3 --replication-factor 3 --config retention.ms=259200000 --config min.insync.replicas=2
# 검색용 데이터 (Elasticsearch용)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic city.search --partitions 3 --replication-factor 3 --config retention.ms=259200000 --config min.insync.replicas=2
# 장소별 최신값 (Redis용): 같은 키는 최신값만 유지
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic city.latest --partitions 3 --replication-factor 3 --config cleanup.policy=compact --config segment.ms=3600000 --config min.cleanable.dirty.ratio=0.1 --config min.insync.replicas=2
# 정제 실패 보관: 파티션 1, 7일 보관
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic citydata.dlq --partitions 1 --replication-factor 3 --config retention.ms=604800000 --config min.insync.replicas=2
# 크롤링 행사: 파티션 1, 행사별 최신값만 유지
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --create --if-not-exists --topic city.events --partitions 1 --replication-factor 3 --config cleanup.policy=compact --config segment.ms=3600000 --config min.cleanable.dirty.ratio=0.1 --config min.insync.replicas=2
# 만들어진 토픽 목록 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --list
```

### 2) 토픽 설정 확인

```bash
# [kafka1에서만 진행]
# 접속 주소를 변수로 지정 (이미 지정했다면 생략 가능)
[root@kafka1 ~]# BS=10.10.56.111:9092
# 프로젝트 토픽 7개의 상세 정보 출력 (내부 토픽 제외, 설정이 있는 줄만 보기 위해 Configs 포함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --describe --topic citydata.raw
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --describe --topic city.latest
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --describe --topic city.events
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --describe --topic citydata.dlq
```

### 3) 파티션 리더 분산 확인

```bash
# [kafka1에서만 진행]
# 접속 주소를 변수로 지정 (이미 지정했다면 생략 가능)
[root@kafka1 ~]# BS=10.10.56.111:9092
# 전체 토픽의 파티션 정보에서 리더 번호만 뽑아 서버별 개수를 셈 (내부 토픽 제외)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server $BS --describe | grep -v __consumer_offsets | grep "Partition:" | grep -o "Leader: [0-9]" | sort | uniq -c
```

### 4) 새 토픽 동작 테스트

```bash
# [kafka1에서만 진행]
# 접속 주소를 변수로 지정 (이미 지정했다면 생략 가능)
[root@kafka1 ~]# BS=10.10.56.111:9092
# citydata.raw에 "키:값" 형태로 샘플 3건 전송 (parse.key로 ':' 앞을 키로 사용)
[root@kafka1 ~]# printf 'POI001:{"area":"광화문","lvl":"보통"}\nPOI002:{"area":"강남역","lvl":"붐빔"}\nPOI003:{"area":"성수","lvl":"여유"}\n' | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server $BS --topic citydata.raw --property parse.key=true --property key.separator=:
# [kafka2에서만 진행]
# 접속 주소를 kafka2 자신으로 지정
[root@kafka2 ~]# BS=10.10.56.112:9092
# citydata.raw를 처음부터 읽어 키, 파티션과 함께 출력
[root@kafka2 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server $BS --topic citydata.raw --from-beginning --timeout-ms 10000 --property print.key=true --property print.partition=true
<- 10초 후 종료, 타임아웃 에러는 정상
```

### 5) compact 토픽 동작 테스트

```bash
# [kafka1에서만 진행]
# 접속 주소를 변수로 지정 (이미 지정했다면 생략 가능)
[root@kafka1 ~]# BS=10.10.56.111:9092
# city.latest에 같은 키(POI001)로 3번, 다른 키(POI002)로 1번 전송
[root@kafka1 ~]# printf 'POI001:{"lvl":"여유"}\nPOI001:{"lvl":"보통"}\nPOI001:{"lvl":"붐빔"}\nPOI002:{"lvl":"여유"}\n' | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server $BS --topic city.latest --reader-property parse.key=true --reader-property key.separator=:
# [kafka3에서만 진행]
# 접속 주소를 kafka3 자신으로 지정
[root@kafka3 ~]# BS=10.10.56.113:9092
# city.latest를 처음부터 읽어 키, 파티션과 함께 출력 (10초 후 종료)
[root@kafka3 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server $BS --topic city.latest --from-beginning --timeout-ms 10000 --formatter-property print.key=true --formatter-property print.partition=true
```

### 6) 토픽 추가 생성

```bash
# [kafka1에서만 진행]
# city.places 토픽 생성 (compact, 파티션 1, 복제 3, 최소 동기화 2)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic city.places --partitions 1 --replication-factor 3 --config cleanup.policy=compact --config min.insync.replicas=2 --config segment.ms=3600000 --config min.cleanable.dirty.ratio=0.1
# 생성된 설정 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic city.places
# [kafka1에서만 진행]
# article.raw 토픽 생성 (파티션 1, 복제 3, 최소 동기화 2, 보관 24시간)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic article.raw --partitions 1 --replication-factor 3 --config min.insync.replicas=2 --config retention.ms=86400000
# city.articles 토픽 생성 (compact, 파티션 1, 복제 3, 최소 동기화 2)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic city.articles --partitions 1 --replication-factor 3 --config cleanup.policy=compact --config min.insync.replicas=2 --config segment.ms=3600000 --config min.cleanable.dirty.ratio=0.1
# 두 토픽 설정 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic article.raw
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic city.articles
# [kafka1에서만 진행]
# attraction.raw 토픽 생성 (파티션 1, 복제 3, 최소 동기화 2, 보관 24시간)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic attraction.raw --partitions 1 --replication-factor 3 --config min.insync.replicas=2 --config retention.ms=86400000
# city.attractions 토픽 생성 (compact, 파티션 1, 복제 3, 최소 동기화 2)
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic city.attractions --partitions 1 --replication-factor 3 --config cleanup.policy=compact --config min.insync.replicas=2 --config segment.ms=3600000 --config min.cleanable.dirty.ratio=0.1
# 두 토픽 설정 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic attraction.raw
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic city.attractions
```

## 9. Kafka Consumer 준비

### 1) Python · pip · venv 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Python 설치 여부와 버전 확인
[root@kafkaN ~]# python3 --version
# python3 실행 파일 위치 확인
[root@kafkaN ~]# which python3
# pip 설치 여부와 버전 확인 (없으면 "command not found")
[root@kafkaN ~]# pip3 --version
# 가상환경(venv) 모듈 사용 가능 여부 확인
[root@kafkaN ~]# python3 -m venv --help | head -3
<- 도움말이 나오면 정상
# dnf로 설치 가능한 Python 패키지 확인
[root@kafkaN ~]# dnf list --available 'python3*-pip' 'python3*-devel' 2>&1 | head -10
```

### 2) 패키지 저장소 접근 확인(PyPI · dnf)

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# PyPI 목록 서버 접속 확인
[root@kafkaN ~]# curl -s -o /dev/null -w "pypi.org: %{http_code}\n" https://pypi.org/simple/pip/
<- HTTP 상태 코드만 출력, 200이면 정상
# 패키지 파일 서버 접속 확인
[root@kafkaN ~]# curl -s -o /dev/null -w "files.pythonhosted.org: %{http_code}\n" https://files.pythonhosted.org/
<- 200, 301, 404 등 숫자가 나오면 접속은 된 것
# dnf 저장소 상태 확인
[root@kafkaN ~]# dnf repolist
<- appstream, baseos가 보이면 정상
```

### 3) 컨슈머 전용 계정 · 폴더 · 가상환경 생성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# pip 설치 (dnf, 이미 설치되어 있으면 건너뜀)
[root@kafkaN ~]# dnf install -y python3-pip
# 컨슈머 전용 시스템 계정 생성 (로그인 불가, 홈은 /opt/consumer 지정만 하고 폴더는 아래에서 만듦)
[root@kafkaN ~]# useradd -r -M -d /opt/consumer -s /sbin/nologin consumer
# 컨슈머 프로그램·가상환경 폴더와 로그 폴더 생성
[root@kafkaN ~]# mkdir -p /opt/consumer /var/log/consumer
# 두 폴더의 소유자를 consumer로 변경
[root@kafkaN ~]# chown -R consumer:consumer /opt/consumer /var/log/consumer
# 소유자만 접근 가능(750)하게 권한 설정
[root@kafkaN ~]# chmod 750 /opt/consumer /var/log/consumer
# consumer 계정으로 가상환경 생성 (/opt/consumer/venv)
[root@kafkaN ~]# runuser -u consumer -- python3 -m venv /opt/consumer/venv
# 가상환경 안의 pip 버전 확인
[root@kafkaN ~]# /opt/consumer/venv/bin/pip --version
<- pip 버전과 venv 경로가 나오면 정상
# 계정·폴더 확인
[root@kafkaN ~]# id consumer
[root@kafkaN ~]# ls -ld /opt/consumer /var/log/consumer /opt/consumer/venv
```

### 4) Kafka library 설치 및 동작 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# consumer 계정으로 가상환경에 confluent-kafka 설치
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/pip install confluent-kafka
# 설치된 버전 확인
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -c "import confluent_kafka; print('confluent-kafka', confluent_kafka.version(), '/ librdkafka', confluent_kafka.libversion())"
# 세 브로커에 접속해 브로커 수와 프로젝트 토픽 목록 출력 (내부 토픽 제외)
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -c "from confluent_kafka.admin import AdminClient; md=AdminClient({'bootstrap.servers':'10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092'}).list_topics(timeout=10); print(len(md.brokers),'brokers'); print(sorted(t for t in md.topics if not t.startswith('__')))"
```

### 5) 메모리 확인(broker · consumer 동시 가동)

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 전체 메모리 사용 현황 (available 값이 중요)
[root@kafkaN ~]# free -h
# 메모리를 많이 쓰는 프로세스 상위 5개 (RSS 순)
[root@kafkaN ~]# ps -eo pid,user,rss,comm --sort=-rss | head -6
# 컨슈머 프로세스가 쓸 수 있는 가상환경 크기 확인
[root@kafkaN ~]# du -sh /opt/consumer/venv
```

## 10. 정제 Consumer

### 1) Consumer 코드 설정 및 파일 작성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 정제 컨슈머 설정 파일 작성
[root@kafkaN ~]# cat > /etc/sysconfig/consumer <<'EOF'
> # 정제 컨슈머 설정 (10장)
> KAFKA_BOOTSTRAP=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092
> REFINER_GROUP=refiner
> TOPIC_RAW=citydata.raw
> TOPIC_ARTICLE_RAW=article.raw
> TOPIC_ATTRACTION_RAW=attraction.raw
> TOPIC_PLACES=city.places
> TOPIC_STRUCTURED=city.structured
> TOPIC_SEMI=city.semi
> TOPIC_SEARCH=city.search
> TOPIC_LATEST=city.latest
> TOPIC_EVENTS=city.events
> TOPIC_ARTICLES=city.articles
> TOPIC_ATTRACTIONS=city.attractions
> TOPIC_DLQ=citydata.dlq
> LOG_DIR=/var/log/consumer
> LOG_LEVEL=INFO
> EOF
# 소유자는 root, 그룹은 consumer, 권한은 640으로 설정
[root@kafkaN ~]# chown root:consumer /etc/sysconfig/consumer && chmod 640 /etc/sysconfig/consumer
# 파일 검증
[root@kafkaN ~]# md5sum /etc/sysconfig/consumer; wc -c -l /etc/sysconfig/consumer
<- 기대: 3ca9c808924138a74ea00349320359a4, 503바이트, 17줄
# consumer 계정이 읽을 수 있는지 확인 (첫 3줄 출력)
[root@kafkaN ~]# runuser -u consumer -- head -n 3 /etc/sysconfig/consumer
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 변환 함수 파일 작성
[root@kafkaN ~]# cat > /opt/consumer/transform.py <<'EOF'
> (파일 내용 445줄 → 부록 A-3 (transform.py))
> EOF
# 소유자를 consumer 계정으로, 권한은 640으로 설정
[root@kafkaN ~]# chown consumer:consumer /opt/consumer/transform.py && chmod 640 /opt/consumer/transform.py
# 파일 검증
[root@kafkaN ~]# md5sum /opt/consumer/transform.py; wc -c -l /opt/consumer/transform.py
<- 기대: b6d2a812034107260f5a154523fb6652, 20933바이트, 445줄
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 실행 본체 파일 작성
[root@kafkaN ~]# cat > /opt/consumer/refiner.py <<'EOF'
> (파일 내용 280줄 → 부록 A-4 (refiner.py))
> EOF
# 소유자를 consumer 계정으로, 권한은 640으로 설정
[root@kafkaN ~]# chown consumer:consumer /opt/consumer/refiner.py && chmod 640 /opt/consumer/refiner.py
# 파일 검증
[root@kafkaN ~]# md5sum /opt/consumer/refiner.py; wc -c -l /opt/consumer/refiner.py
<- 기대: 1dc531304f39af20e01dba56c296d59e, 10964바이트, 280줄
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 두 파일의 문법 검사와 불러오기 확인 (consumer 계정, 작업 폴더 /opt/consumer)
[root@kafkaN ~]# cd /opt/consumer && runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
> import ast
> for f in ('transform.py', 'refiner.py'):
>     ast.parse(open(f, encoding='utf-8').read(), f)
> print('문법 정상')
> import transform as T
> print('변환 컬럼 수:', len(T.COLUMNS))
> import refiner
> print('설정 토픽 수:', len(refiner.load_topics()))
> import confluent_kafka
> print('confluent-kafka:', confluent_kafka.version()[0])
> "
```

### 2) 샘플 메세지로 수동 테스트

```bash
# [kafka1에서만 진행]
# 시험용 샘플 파일 작성 (광화문·덕수궁 POI009, 실제 API 응답을 줄인 것)
[root@kafka1 ~]# cat > /opt/consumer/sample_citydata.json <<'EOF'
> {"AREA_NM":"광화문·덕수궁","AREA_CD":"POI009","LIVE_PPLTN_STTS":[{"AREA_NM":"광화문·덕수궁","AREA_CD":"POI009","AREA_CONGEST_LVL":"보통","AREA_CONGEST_MSG":"사람이 몰려있을 수 있지만 크게 붐비지는 않아요. 도보 이동에 큰 제약이 없어요.","AREA_PPLTN_MIN":"44000","AREA_PPLTN_MAX":"46000","MALE_PPLTN_RATE":"52.3","FEMALE_PPLTN_RATE":"47.7","PPLTN_RATE_0":"0.2","PPLTN_RATE_10":"1.9","PPLTN_RATE_20":"17.0","PPLTN_RATE_30":"24.5","PPLTN_RATE_40":"26.5","PPLTN_RATE_50":"20.2","PPLTN_RATE_60":"6.8","PPLTN_RATE_70":"3.0","RESNT_PPLTN_RATE":"45.3","NON_RESNT_PPLTN_RATE":"54.7","REPLACE_YN":"N","PPLTN_TIME":"2026-11-23 17:20","FCST_YN":"Y","FCST_PPLTN":[{"FCST_TIME":"2026-11-23 18:00","FCST_CONGEST_LVL":"약간 붐빔","FCST_PPLTN_MIN":"38000","FCST_PPLTN_MAX":"40000"},{"FCST_TIME":"2026-11-23 19:00","FCST_CONGEST_LVL":"보통","FCST_PPLTN_MIN":"26000","FCST_PPLTN_MAX":"28000"},{"FCST_TIME":"2026-11-23 20:00","FCST_CONGEST_LVL":"여유","FCST_PPLTN_MIN":"18000","FCST_PPLTN_MAX":"20000"}]}],"ROAD_TRAFFIC_STTS":{"AVG_ROAD_DATA":{"ROAD_MSG":"해당 장소로 이동·진입시 시간이 오래 걸릴 수 있어요.","ROAD_TRAFFIC_IDX":"정체","ROAD_TRAFFIC_SPD":13,"ROAD_TRAFFIC_TIME":"2026-11-23 17:50"},"ROAD_TRAFFIC_STTS":[{"LINK_ID":"1000000301","ROAD_NM":"종로","START_ND_CD":"1000081900","START_ND_NM":"종로1가 82-2","START_ND_XY":"126.9798999832241719_37.5701535606807582","END_ND_CD":"1000008607","END_ND_NM":"종로구청입구교차로","END_ND_XY":"126.9793805233784241_37.5701494116837509","DIST":"46.0","SPD":11,"IDX":"정체","XYLIST":"126.9793805233784241_37.5701494116837509|126.9798999832241719_37.5701535606807582"}]},"PRK_STTS":[{"PRK_NM":"백영북창빌딩","PRK_CD":"3202173","PRK_TYPE":"BS","CPCTY":"24","CUR_PRK_CNT":"","CUR_PRK_TIME":"","CUR_PRK_YN":"N","PAY_YN":"Y","RATES":"2000","TIME_RATES":"30","ADD_RATES":"1000","ADD_TIME_RATES":"10","ADDRESS":"중구 북창동 18-9","ROAD_ADDR":"","LNG":"126.977556","LAT":"37.562981"},{"PRK_NM":"우성빌딩 주차장","PRK_CD":"3202180","PRK_TYPE":"BS","CPCTY":"28","CUR_PRK_CNT":"","CUR_PRK_TIME":"","CUR_PRK_YN":"N","PAY_YN":"Y","RATES":"3000","TIME_RATES":"30","ADD_RATES":"1000","ADD_TIME_RATES":"10","ADDRESS":"중구 북창동 35-0","ROAD_ADDR":"","LNG":"126.97801914","LAT":"37.56351645"}],"SUB_STTS":[{"SUB_STN_NM":"경복궁","SUB_STN_LINE":"3","SUB_STN_RADDR":"서울특별시 종로구 사직로 지하130(적선동)","SUB_STN_JIBUN":null,"SUB_STN_X":"126.97353","SUB_STN_Y":"37.575762","SUB_DETAIL":[{"SUB_NT_STN":"1003000326","SUB_BF_STN":"1003000328","SUB_ROUTE_NM":"구파발행 - 독립문방면","SUB_LINE":"3호선","SUB_ORD":"01001구파발0","SUB_DIR":"상행","SUB_TERMINAL":"구파발","SUB_ARVTIME":"120","SUB_ARMG1":"전역 도착","SUB_ARMG2":"안국","SUB_ARVINFO":"전역도착"}],"SUB_FACIINFO":[]},{"SUB_STN_NM":"시청","SUB_STN_LINE":"1","SUB_STN_RADDR":"서울특별시 중구 세종대로 지하101(정동)","SUB_STN_JIBUN":null,"SUB_STN_X":"126.977088","SUB_STN_Y":"37.565715","SUB_DETAIL":[{"SUB_NT_STN":"1001000131","SUB_BF_STN":"1001000133","SUB_ROUTE_NM":"동묘앞행 - 종각방면","SUB_LINE":"1호선","SUB_ORD":"01001동묘앞0","SUB_DIR":"상행","SUB_TERMINAL":"동묘앞","SUB_ARVTIME":"150","SUB_ARMG1":"전역 출발","SUB_ARMG2":"서울","SUB_ARVINFO":"전역출발"}],"SUB_FACIINFO":[]}],"LIVE_SUB_PPLTN":{"SUB_ACML_GTON_PPLTN_MIN":"55200","SUB_ACML_GTON_PPLTN_MAX":"55300","SUB_ACML_GTOFF_PPLTN_MIN":"118500","SUB_ACML_GTOFF_PPLTN_MAX":"118600","SUB_30WTHN_GTON_PPLTN_MIN":"9000","SUB_30WTHN_GTON_PPLTN_MAX":"9100","SUB_30WTHN_GTOFF_PPLTN_MIN":"1900","SUB_30WTHN_GTOFF_PPLTN_MAX":"2000","SUB_10WTHN_GTON_PPLTN_MIN":"2500","SUB_10WTHN_GTON_PPLTN_MAX":"2600","SUB_10WTHN_GTOFF_PPLTN_MIN":"550","SUB_10WTHN_GTOFF_PPLTN_MAX":"600","SUB_5WTHN_GTON_PPLTN_MIN":"1200","SUB_5WTHN_GTON_PPLTN_MAX":"1300","SUB_5WTHN_GTOFF_PPLTN_MIN":"200","SUB_5WTHN_GTOFF_PPLTN_MAX":"250","SUB_STN_CNT":"4","SUB_STN_TIME":"20261123"},"BUS_STN_STTS":[{"BUS_RESULT_MSG":"정상 호출되었습니다.","BUS_STN_ID":"100000384","BUS_ARS_ID":"1009","BUS_STN_NM":"광화문역","BUS_STN_X":"126.9763534416","BUS_STN_Y":"37.5701416811"},{"BUS_RESULT_MSG":"정상 호출되었습니다.","BUS_STN_ID":"100000385","BUS_ARS_ID":"1010","BUS_STN_NM":"광화문역","BUS_STN_X":"126.9778802991","BUS_STN_Y":"37.5702396638"}],"LIVE_BUS_PPLTN":{"BUS_ACML_GTON_PPLTN_MIN":"17400","BUS_ACML_GTON_PPLTN_MAX":"17500","BUS_ACML_GTOFF_PPLTN_MIN":"22700","BUS_ACML_GTOFF_PPLTN_MAX":"22800","BUS_30WTHN_GTON_PPLTN_MIN":"1100","BUS_30WTHN_GTON_PPLTN_MAX":"1200","BUS_30WTHN_GTOFF_PPLTN_MIN":"900","BUS_30WTHN_GTOFF_PPLTN_MAX":"950","BUS_10WTHN_GTON_PPLTN_MIN":"450","BUS_10WTHN_GTON_PPLTN_MAX":"500","BUS_10WTHN_GTOFF_PPLTN_MIN":"350","BUS_10WTHN_GTOFF_PPLTN_MAX":"400","BUS_5WTHN_GTON_PPLTN_MIN":"150","BUS_5WTHN_GTON_PPLTN_MAX":"200","BUS_5WTHN_GTOFF_PPLTN_MIN":"150","BUS_5WTHN_GTOFF_PPLTN_MAX":"200","BUS_STN_CNT":"41","BUS_STN_TIME":"20261123"},"ACDNT_CNTRL_STTS":[],"SBIKE_STTS":[{"SBIKE_SPOT_NM":"468.웨스틴 조선호텔","SBIKE_SPOT_ID":"ST-1774","SBIKE_SHARED":"175","SBIKE_PARKING_CNT":"14","SBIKE_RACK_CNT":"8","SBIKE_X":126.9787674,"SBIKE_Y":37.56441879},{"SBIKE_SPOT_NM":"303. 광화문역 1번출구 앞","SBIKE_SPOT_ID":"ST-119","SBIKE_SHARED":"163","SBIKE_PARKING_CNT":"13","SBIKE_RACK_CNT":"8","SBIKE_X":126.97466278,"SBIKE_Y":37.57176971}],"WEATHER_STTS":[{"WEATHER_TIME":"2026-11-23 17:50","TEMP":"9.9","MAX_TEMP":"3.0","MIN_TEMP":"-1.0","HUMIDITY":"90","WIND_DIRCT":"SE","WIND_SPD":"1.5","PRECIPITATION":"~1mm","PRECPT_TYPE":"비","PCP_MSG":"약한 비가 내리고 있어요.외출 시 우산을 챙기세요.","SUNRISE":"07:18","SUNSET":"17:18","UV_INDEX_LVL":"낮음","UV_INDEX":"0","UV_MSG":"햇볕에 민감한 분들은 자외선 차단제를 발라주세요.","PM25_INDEX":"좋음","PM25":"15","PM10_INDEX":"좋음","PM10":"21","AIR_IDX":"보통","AIR_IDX_MVL":"61.0","AIR_IDX_MAIN":"","AIR_MSG":"호흡기가 예민하신 분들은 몸상태 유의하며 활동해주세요.","FCST24HOURS":[{"FCST_DT":"202611231800","TEMP":"9","PRECIPITATION":"-","PRECPT_TYPE":"없음","RAIN_CHANCE":"60","SKY_STTS":"흐림"},{"FCST_DT":"202611231900","TEMP":"8","PRECIPITATION":"빗방울","PRECPT_TYPE":"빗방울","RAIN_CHANCE":"60","SKY_STTS":"흐림"}],"NEWS_LIST":[]}],"CHARGER_STTS":[],"EVENT_STTS":[{"EVENT_NM":"[서울갤러리] 내친구서울관 기획전시 《서울탐험대》","EVENT_PERIOD":"2026-11-20~2027-02-28","EVENT_PLACE":"서울시청 지하1층 내친구서울관 1/2관 사이 로비","EVENT_X":126.977918351844,"EVENT_Y":37.566370776634,"PAY_YN":null,"THUMBNAIL":"x","URL":"https://culture.seoul.go.kr/culture/culture/cultureEvent/view.do?cultcode=160249&menuNo=200009","EVENT_ETC_DETAIL":null},{"EVENT_NM":"[광화문광장] 2026 빛모락 스토리투어","EVENT_PERIOD":"2026-11-20~2026-12-05","EVENT_PLACE":"광화문 라운지","EVENT_X":126.976787992565,"EVENT_Y":37.5716228232824,"PAY_YN":null,"THUMBNAIL":"x","URL":"https://culture.seoul.go.kr/culture/culture/cultureEvent/view.do?cultcode=160256&menuNo=200011","EVENT_ETC_DETAIL":null}],"LIVE_CMRCL_STTS":{"AREA_CMRCL_LVL":"보통","AREA_SH_PAYMENT_CNT":"125","AREA_SH_PAYMENT_AMT_MIN":3400000,"AREA_SH_PAYMENT_AMT_MAX":3500000,"CMRCL_RSB":[{"RSB_LRG_CTGR":"음식·음료","RSB_MID_CTGR":"한식","RSB_PAYMENT_LVL":"한산한","RSB_SH_PAYMENT_CNT":17,"RSB_SH_PAYMENT_AMT_MIN":400000,"RSB_SH_PAYMENT_AMT_MAX":450000,"RSB_MCT_CNT":380,"RSB_MCT_TIME":"202610"},{"RSB_LRG_CTGR":"음식·음료","RSB_MID_CTGR":"일식/중식/양식","RSB_PAYMENT_LVL":"한산한","RSB_SH_PAYMENT_CNT":6,"RSB_SH_PAYMENT_AMT_MIN":250000,"RSB_SH_PAYMENT_AMT_MAX":300000,"RSB_MCT_CNT":181,"RSB_MCT_TIME":"202610"},{"RSB_LRG_CTGR":"음식·음료","RSB_MID_CTGR":"제과/커피/패스트푸드","RSB_PAYMENT_LVL":"보통","RSB_SH_PAYMENT_CNT":18,"RSB_SH_PAYMENT_AMT_MIN":250000,"RSB_SH_PAYMENT_AMT_MAX":300000,"RSB_MCT_CNT":120,"RSB_MCT_TIME":"202610"}],"CMRCL_MALE_RATE":70.3,"CMRCL_FEMALE_RATE":29.7,"CMRCL_10_RATE":0.5,"CMRCL_20_RATE":7.9,"CMRCL_30_RATE":14.6,"CMRCL_40_RATE":46.6,"CMRCL_50_RATE":21.8,"CMRCL_60_RATE":8.5,"CMRCL_PERSONAL_RATE":87.5,"CMRCL_CORPORATION_RATE":12.5,"CMRCL_TIME":"20261123 1730"},"LIVE_DST_MESSAGE":[],"LIVE_YNA_NEWS":[{"YNA_STEP_NM":"서울시","YNA_TTL":"서울 소방 안전강사 경진대회…AI 활용한 화재교육 '대상'","YNA_CN":"(본문 생략)","YNA_YMD":"2026-11-23 06:00:09","YNA_WRTR_NM":"연합뉴스"}]}
> EOF
# 소유자를 consumer 계정으로, 권한은 640으로 설정
[root@kafka1 ~]# chown consumer:consumer /opt/consumer/sample_citydata.json && chmod 640 /opt/consumer/sample_citydata.json
# 파일 검증
[root@kafka1 ~]# md5sum /opt/consumer/sample_citydata.json; wc -c -l /opt/consumer/sample_citydata.json
<- 기대: 8116d73b4e40ac57edaf89bf74670643, 8464바이트, 1줄
# city.places에 광화문·덕수궁(POI009) 1건 투입 (키|값 형식)
[root@kafka1 ~]# printf '%s\n' 'POI009|{"area_cd":"POI009","area_nm":"광화문·덕수궁","category":"고궁·문화유산","lng":126.977187,"lat":37.570931}' | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic city.places --property parse.key=true --property key.separator='|'
# 투입 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic city.places --from-beginning --max-messages 1 --property print.key=true --timeout-ms 15000
<- 키와 값 1건이 보여야 함
# [kafka1에서만 진행]
# 샘플을 키 POI009로 citydata.raw에 투입 (키|값 형식, 샘플 안의 | 는 값의 일부라 무관)
> (printf 'POI009|'; cat /opt/consumer/sample_citydata.json) | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --property parse.key=true --property key.separator='|'
# 파티션별 메시지 끝 위치 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw
<- 세 파티션 합계가 1이어야 함
# 메시지 맨 앞부분만 확인 (너무 길어서 150자까지만 출력)
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --from-beginning --max-messages 1 --property print.key=true --timeout-ms 15000 2>/dev/null | cut -c1-150
# [kafka1에서만 진행]
# 4건 전체를 파티션·오프셋·키와 함께 확인 (한 줄 100자까지만 출력)
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --from-beginning --max-messages 4 --property print.partition=true --property print.offset=true --property print.key=true --timeout-ms 15000 2>/dev/null | cut -c1-100
# [kafka1에서만 진행]
# 정제기를 20초만 실행
[root@kafka1 ~]# cd /opt/consumer && timeout -s TERM 20 runuser -u consumer -- /opt/consumer/venv/bin/python -B /opt/consumer/refiner.py
<- 20초 뒤 종료 신호를 보내 정상 종료시킴
# [kafka1에서만 진행]
# 출력 토픽별 메시지 수 확인 (파티션별 끝 위치 합계가 건수)
[root@kafka1 consumer]# for t in city.structured city.semi city.search city.latest city.events citydata.dlq; do /opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic $t; done
# city.structured : 와이드 1행의 값(payload) 앞부분 확인
[root@kafka1 consumer]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic city.structured --from-beginning --max-messages 1 --property print.key=true --timeout-ms 10000 2>/dev/null | grep -o '^POI009.*"payload".*' | sed 's/.*"payload"//' | cut -c1-400
# city.search / city.latest : 키와 값 앞부분 확인
[root@kafka1 consumer]# for t in city.search city.latest; do echo "== $t"; /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic $t --from-beginning --max-messages 1 --property print.key=true --timeout-ms 10000 2>/dev/null | cut -c1-300; done
# citydata.dlq : 실패 사유와 원본 위치 확인
[root@kafka1 consumer]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.dlq --from-beginning --max-messages 3 --timeout-ms 10000 2>/dev/null | cut -c1-200
# refiner 그룹이 4건을 모두 읽고 위치를 저장했는지 확인
[root@kafka1 consumer]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null
<- LAG 0이어야 함
# [kafka1에서만 진행]
# city.latest 전체를 파티션·오프셋·키와 함께 확인 (한 줄 130자까지만 출력)
[root@kafka1 consumer]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic city.latest --from-beginning --max-messages 5 --property print.partition=true --property print.offset=true --property print.key=true --timeout-ms 10000 2>/dev/null | cut -c1-130
# city.events 2건 확인 (한 줄 200자까지만 출력)
[root@kafka1 consumer]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic city.events --from-beginning --max-messages 2 --property print.key=true --timeout-ms 10000 2>/dev/null | cut -c1-200
```

### 3) systemd 서비스 등록

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# systemd 서비스 파일 작성
[root@kafkaN ~]# cat > /etc/systemd/system/refiner.service <<'EOF'
> [Unit]
> Description=정제 컨슈머 (refiner): citydata.raw / article.raw / attraction.raw -> city.*
> After=network-online.target
> Wants=network-online.target
>
> [Service]
> Type=simple
> User=consumer
> Group=consumer
> WorkingDirectory=/opt/consumer
> EnvironmentFile=/etc/sysconfig/consumer
> Environment=PYTHONUNBUFFERED=1
> ExecStart=/opt/consumer/venv/bin/python -B /opt/consumer/refiner.py
> KillSignal=SIGTERM
> TimeoutStopSec=60
> Restart=always
> RestartSec=5
>
> [Install]
> WantedBy=multi-user.target
> EOF
# 파일 권한을 root 소유 644로 설정
[root@kafkaN ~]# chown root:root /etc/systemd/system/refiner.service && chmod 644 /etc/systemd/system/refiner.service
# 파일 검증
[root@kafkaN ~]# md5sum /etc/systemd/system/refiner.service; wc -c -l /etc/systemd/system/refiner.service
<- 기대: 8324937facd248371ba33d9eaa2ba74c, 482바이트, 20줄
# systemd가 새 서비스 파일을 읽도록 갱신
[root@kafkaN ~]# systemctl daemon-reload
# 서비스 파일 문법 검사
> systemd-analyze verify /etc/systemd/system/refiner.service
<- 아무것도 안 나오면 정상
# 등록 상태 확인 (아직 시작 전이므로 inactive (dead), disabled)
[root@kafkaN ~]# systemctl status refiner --no-pager
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 정제기 서비스를 지금 시작하고, 부팅 시 자동 시작도 설정
[root@kafkaN ~]# systemctl enable --now refiner
# 시작 직후 정리될 시간을 5초 줌
[root@kafkaN ~]# sleep 5
# 서비스 상태 확인 (active (running)이어야 함)
[root@kafkaN ~]# systemctl status refiner --no-pager
# 서비스 로그 최근 8줄 확인
[root@kafkaN ~]# journalctl -u refiner -n 8 --no-pager
# [kafka1에서만 진행]
# refiner 그룹에 참여한 컨슈머 목록 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner --members 2>/dev/null
<- 3대 모두 보여야 함
```

### 4) 장애 테스트

```bash
# [kafka1에서만 진행]
# 멈추기 전 분담 상태 확인 (토픽, 파티션, 현재 위치, 끝 위치, LAG, 담당 서버)
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null | awk 'NF{print $2,$3,$4,$5,$6,$9}' | column -t
# kafka1의 정제기를 정상 종료
[root@kafka1 ~]# systemctl stop refiner
# 다른 서버로 파티션이 넘어갈 시간을 15초 줌
[root@kafka1 ~]# sleep 15
# 멈춘 뒤 분담 상태 확인 (kafka1 이름이 사라지고 kafka2·3이 맡아야 함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null | awk 'NF{print $2,$3,$4,$5,$6,$9}' | column -t
# 참여 컨슈머 목록 확인 (kafka2, kafka3 두 줄만 남아야 함)
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner --members 2>/dev/null
# [kafka1에서만 진행]
# 시각만 17:25로 바꾼 샘플을 키 POI002로 citydata.raw에 투입 (0번 파티션으로 들어감)
> (printf 'POI002|'; sed 's/2026-11-23 17:20/2026-11-23 17:25/' /opt/consumer/sample_citydata.json) | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --property parse.key=true --property key.separator='|'
# 처리될 시간을 10초 줌
[root@kafka1 ~]# sleep 10
# city.structured 에 새 행이 늘었는지 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic city.structured
<- 합계가 2가 되어야 함
# city.structured 에 들어 있는 두 행의 ts 값 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic city.structured --from-beginning --max-messages 2 --timeout-ms 10000 2>/dev/null | grep -o '"ts":[0-9]*'
# citydata.raw 0번 파티션이 kafka2에서 끝까지 처리됐는지 확인 (LAG 0)
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null | awk 'NF{print $2,$3,$4,$5,$6,$9}' | column -t | grep -E 'TOPIC|citydata.raw'
# [kafka1에서만 진행]
# kafka1의 정제기를 다시 시작
[root@kafka1 ~]# systemctl start refiner
# 그룹에 다시 합류하고 파티션이 재분배될 시간을 15초 줌
[root@kafka1 ~]# sleep 15
# 서비스 상태 확인
[root@kafka1 ~]# systemctl is-active refiner
<- active 가 나와야 함
# 참여 컨슈머 목록 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner --members 2>/dev/null
<- 3대 모두 보여야 함
# [kafka2에서만 진행]
# 강제 종료 전 정제기 프로세스 번호 확인
[root@kafka2 ~]# systemctl show refiner -p MainPID
# 정제기 프로세스를 강제 종료 (정리 없이 즉시 죽임)
[root@kafka2 ~]# kill -9 $(systemctl show refiner -p MainPID --value)
# 자동 재시작(5초 대기)이 끝날 시간을 10초 줌
[root@kafka2 ~]# sleep 10
# 새 프로세스 번호와 재시작 횟수 확인 (번호가 바뀌고 NRestarts=1)
[root@kafka2 ~]# systemctl show refiner -p MainPID -p NRestarts -p ActiveState
# 서비스 로그에서 강제 종료와 재시작 흔적 확인
[root@kafka2 ~]# journalctl -u refiner -n 8 --no-pager
```

### 5) 정제기 수정 및 재처리

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 수정 전 원본 백업 (이미 있으면 덮어쓰지 않음)
[root@kafkaN ~]# mkdir -p /root/backup/consumer && cp -pn /opt/consumer/transform.py /root/backup/consumer/transform.py.orig
# 수정 스크립트 작성
[root@kafkaN ~]# cat > /tmp/patch_unwrap.py <<'EOF'
> import sys
> path = sys.argv[1]
> s = open(path, encoding="utf-8").read()
> old = '''def unwrap(raw):
>     """citydata.raw 메시지에서 CITYDATA 딕셔너리를 꺼낸다 (전체 응답/CITYDATA 단독 둘 다 허용)."""
>     if isinstance(raw, dict) and "CITYDATA" in raw:
>         raw = raw["CITYDATA"]
>     d = first(raw)
>     if not d.get("AREA_CD"):
>         raise ValueError("AREA_CD 없음")
>     return d
> '''
> new = '''def unwrap(raw):
>     """citydata.raw 메시지에서 CITYDATA 딕셔너리를 꺼낸다.
>     허용 형태: {"collected_at","area_cd","data":{..,"CITYDATA":{..}}} / {"CITYDATA":{..}} / CITYDATA 단독."""
>     if isinstance(raw, dict) and isinstance(raw.get("data"), dict):
>         raw = raw["data"]
>     if isinstance(raw, dict) and "CITYDATA" in raw:
>         raw = raw["CITYDATA"]
>     d = first(raw)
>     if not d.get("AREA_CD"):
>         res = raw.get("RESULT") if isinstance(raw, dict) else None
>         code = res.get("RESULT.CODE") if isinstance(res, dict) else None
>         raise ValueError("AREA_CD 없음" + (" (RESULT.CODE=%s)" % code if code else ""))
>     return d
> '''
> if s.count(old) != 1:
>     print("교체할 부분을 찾지 못함: 파일이 예상과 다릅니다")
>     sys.exit(1)
> open(path, "w", encoding="utf-8").write(s.replace(old, new))
> print("transform.py 수정 완료")
> EOF
# 수정 실행 (원본 파일의 소유자·권한은 그대로 유지됨)
[root@kafkaN ~]# python3 /tmp/patch_unwrap.py /opt/consumer/transform.py
# 임시 스크립트 삭제
[root@kafkaN ~]# rm -f /tmp/patch_unwrap.py
# 파일 검증
[root@kafkaN ~]# md5sum /opt/consumer/transform.py; wc -c -l /opt/consumer/transform.py
<- 기대: a67e501973ce46dbf07577c82281fcb3, 21280바이트, 450줄
# 소유자·권한 확인
[root@kafkaN ~]# ls -l /opt/consumer/transform.py
<- 기대: -rw-r----- consumer consumer
# consumer 계정으로 새 모양을 읽는지 확인 (기대: POI009 / AREA_CD 없음 (RESULT.CODE=ERROR-500))
[root@kafkaN ~]# cd /opt/consumer && runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
> import transform as T
> print(T.unwrap({'collected_at': 'x', 'area_cd': 'POI009', 'data': {'CITYDATA': {'AREA_CD': 'POI009'}}})['AREA_CD'])
> try:
>     T.unwrap({'data': {'RESULT': {'RESULT.CODE': 'ERROR-500'}}})
> except ValueError as e:
>     print(e)
> "
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 정제기 정지 (종료 정리에 최대 60초 걸릴 수 있음)
[root@kafkaN consumer]# systemctl stop refiner
# 상태 확인
[root@kafkaN consumer]# systemctl is-active refiner
<- 기대: inactive
# 남은 정제기 프로세스 확인
> pgrep -af refiner.py
<- 기대: 아무것도 안 나옴
# [kafka1에서만 진행]
# kafka 도구 위치와 접속 주소 찾기
[root@kafka1 ~]# KB=$(dirname "$(ls /opt/*/bin/kafka-consumer-groups.sh | head -1)"); BS=$(grep '^KAFKA_BOOTSTRAP=' /etc/sysconfig/consumer | cut -d= -f2-); echo "$KB | $BS"
# 되돌리기 전 상태 확인
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group refiner --state
<- 기대: 그룹 상태 Empty, 멤버 없음
# citydata.raw 읽기 위치를 맨 앞으로 되돌리기 (실제 적용)
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --group refiner --topic citydata.raw --reset-offsets --to-earliest --execute
# 되돌린 뒤 확인
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group refiner
<- 기대: CURRENT-OFFSET이 파티션마다 맨 앞 값, LAG이 약 14만 건
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 정제기 시작 (새 transform.py 적용)
[root@kafkaN ~]# systemctl start refiner
# 상태 확인
[root@kafkaN ~]# systemctl is-active refiner
<- 기대: active
# 시작 로그 확인
[root@kafkaN ~]# journalctl -u refiner -n 8 --no-pager
<- 기대: 오류 없이 파티션 배정 로그
# [kafka1에서만 진행]
# kafka 도구 위치와 접속 주소 (이미 정해져 있으면 같은 값)
[root@kafka1 ~]# KB=$(dirname "$(ls /opt/*/bin/kafka-consumer-groups.sh | head -1)"); BS=$(grep '^KAFKA_BOOTSTRAP=' /etc/sysconfig/consumer | cut -d= -f2-)
# 20초 간격으로 3번: 남은 양 / DLQ 끝 번호 / city.structured 끝 번호
[root@kafka1 ~]# for i in 1 2 3; do
[root@kafka1 ~]# echo "== $(date +%T)"
[root@kafka1 ~]# echo -n "LAG(citydata.raw): "; $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group refiner 2>/dev/null | awk '$2=="citydata.raw"{s+=$6} END{print s}'
[root@kafka1 ~]# echo -n "DLQ 끝 번호 합: "; $KB/kafka-get-offsets.sh --bootstrap-server "$BS" --topic citydata.dlq 2>/dev/null | awk -F: '{s+=$3} END{print s}'
[root@kafka1 ~]# echo -n "city.structured 끝 번호 합: "; $KB/kafka-get-offsets.sh --bootstrap-server "$BS" --topic city.structured 2>/dev/null | awk -F: '{s+=$3} END{print s}'
[root@kafka1 ~]# sleep 20
[root@kafka1 ~]# done
# [kafka1에서만 진행]
# 남은 양이 0이 될 때까지 15초마다 확인 (최대 약 10분)
[root@kafka1 ~]# for i in $(seq 1 40); do L=$($KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group refiner 2>/dev/null | awk '$2=="citydata.raw"{s+=$6} END{print s+0}'); echo "$(date +%T) LAG=$L"; [ "$L" -eq 0 ] && break; sleep 15; done
# 최종 끝 번호
[root@kafka1 ~]# for t in citydata.dlq city.structured city.semi city.search city.latest city.events; do echo -n "$t: "; $KB/kafka-get-offsets.sh --bootstrap-server "$BS" --topic $t 2>/dev/null | awk -F: '{s+=$3} END{print s}'; done
<- 기대: DLQ는 139924 근처에서 그대로, 나머지는 증가
```

## 11. Redis Consumer

### 1) python 설치

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# consumer 계정의 가상환경에 redis 라이브러리 설치
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/pip install redis
# 설치된 버전 확인
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "import redis; print('redis', redis.__version__)"
# 기존 정제기 라이브러리가 그대로인지 확인
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/pip list 2>/dev/null | grep -iE '^(redis|confluent-kafka) '
```

### 2) 설정 파일 작성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Redis 컨슈머 설정 파일 작성 (Redis 주소·계정·비밀번호는 비워 둠)
[root@kafkaN ~]# cat > /etc/sysconfig/consumer-redis <<'EOF'
> # Redis 컨슈머 설정 (11장)
> KAFKA_BOOTSTRAP=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092
> REDIS_GROUP=redis-writer
> TOPIC_LATEST=city.latest
> REDIS_HOST=
> REDIS_PORT=6379
> REDIS_DB=0
> REDIS_USERNAME=
> REDIS_PASSWORD=
> REDIS_KEY_PREFIX=latest:
> REDIS_TTL_SEC=1800
> MAX_AGE_SEC=1800
> LOG_DIR=/var/log/consumer
> LOG_LEVEL=INFO
> EOF
# 소유자를 root, 그룹을 consumer로 하고 권한은 640으로 설정 (consumer 계정만 읽을 수 있음)
[root@kafkaN ~]# chown root:consumer /etc/sysconfig/consumer-redis && chmod 640 /etc/sysconfig/consumer-redis
# 파일 검증
[root@kafkaN ~]# md5sum /etc/sysconfig/consumer-redis; wc -c -l /etc/sysconfig/consumer-redis
<- 기대: 8f040e20f7d4e46b6752f2efc77d8699, 332바이트, 14줄
# 권한 확인
[root@kafkaN ~]# ls -l /etc/sysconfig/consumer-redis
<- 기대: -rw-r----- root consumer
```

### 3) Kafka 서버에 Redis 접속 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Redis(NAT 경유 10.10.0.221:6379)에 PING을 보내 응답 확인 (6초 안에 응답 없으면 종료)
[root@kafkaN ~]# timeout 6 bash -c 'exec 3<>/dev/tcp/10.10.0.221/6379 && printf "PING\r\n" >&3 && read -t 3 -r line <&3; echo "응답: $line"'
# 위 명령의 종료 코드 확인
[root@kafkaN ~]# echo "종료 코드: $?"
<- 0이면 접속 성공
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Redis 비밀번호 입력 (입력해도 화면에 보이지 않음)
[root@kafkaN ~]# read -r -s -p "Redis(admin) 비밀번호: " RP; echo
# 주소·포트·계정(admin)·비밀번호를 설정 파일에 반영
[root@kafkaN ~]# RP="$RP" python3 - <<'PY'
> import os
> path = "/etc/sysconfig/consumer-redis"
> new = {"REDIS_HOST": "10.10.0.221", "REDIS_PORT": "6379",
>        "REDIS_USERNAME": "admin", "REDIS_PASSWORD": os.environ["RP"]}
> lines = open(path, encoding="utf-8").read().split("\n")
> out = []
> for line in lines:
>     k = line.split("=", 1)[0]
>     out.append("%s=%s" % (k, new[k]) if k in new and "=" in line else line)
> open(path, "w", encoding="utf-8").write("\n".join(out))
> print("설정 파일 반영 완료")
> PY
# 입력값을 셸에서 지움
> unset RP
# 설정 파일의 접속 항목 확인 (비밀번호는 길이만 표시)
[root@kafkaN ~]# grep -E '^REDIS_(HOST|PORT|DB|USERNAME)=' /etc/sysconfig/consumer-redis; awk -F= '/^REDIS_PASSWORD=/{print "비밀번호 길이:", length(substr($0, index($0, "=")+1))}' /etc/sysconfig/consumer-redis
# 권한이 그대로인지 확인
[root@kafkaN ~]# ls -l /etc/sysconfig/consumer-redis
<- 기대: -rw-r----- root consumer
# consumer 계정으로 로그인해서 쓰기·읽기·삭제 확인 (시험 키는 60초 만료, 바로 삭제)
[root@kafkaN ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -B - <<'PY'
> import redis
> cfg = {}
> for line in open("/etc/sysconfig/consumer-redis", encoding="utf-8"):
>     line = line.rstrip("\n")
>     if line and not line.startswith("#") and "=" in line:
>         k, v = line.split("=", 1)
>         cfg[k] = v
> r = redis.Redis(host=cfg["REDIS_HOST"], port=int(cfg["REDIS_PORT"]), db=int(cfg["REDIS_DB"]),
>                 username=cfg["REDIS_USERNAME"] or None, password=cfg["REDIS_PASSWORD"] or None,
>                 socket_timeout=5, decode_responses=True)
> print("PING:", r.ping())
> key = cfg["REDIS_KEY_PREFIX"] + "__test__"
> r.set(key, "ok", ex=60)
> print("쓰기 후 읽기:", r.get(key), "/ 남은 만료(초):", r.ttl(key))
> r.delete(key)
> print("삭제 후 읽기:", r.get(key))
> try:
>     print("redis_version:", r.info("server").get("redis_version"))
> except Exception as e:
>     print("redis_version 조회 권한 없음:", type(e).__name__)
> try:
>     n = sum(1 for _ in r.scan_iter(cfg["REDIS_KEY_PREFIX"] + "*", count=200))
>     print("기존 latest:* 키 수:", n)
> except Exception as e:
>     print("키 목록 조회 권한 없음:", type(e).__name__)
> PY
```

### 4) Redis 컨슈머 코드 작성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# Redis 컨슈머 코드 작성
[root@kafkaN ~]# cat > /opt/consumer/redis_writer.py <<'EOF'
> (파일 내용 197줄 → 부록 A-5 (redis_writer.py))
> EOF
# 소유자를 consumer 계정으로, 권한은 640으로 설정
[root@kafkaN ~]# chown consumer:consumer /opt/consumer/redis_writer.py && chmod 640 /opt/consumer/redis_writer.py
# 파일 검증
[root@kafkaN ~]# md5sum /opt/consumer/redis_writer.py; wc -c -l /opt/consumer/redis_writer.py
<- 기대: 40df2f0063a9cdb79e6344d85b12f578, 8272바이트, 197줄
```

### 5) 샘플 테스트

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 문법 검사와 설정 읽기 확인 (consumer 계정, 작업 폴더 /opt/consumer)
[root@kafkaN ~]# cd /opt/consumer && runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
> import ast
> ast.parse(open('redis_writer.py', encoding='utf-8').read())
> print('문법 정상')
> import redis_writer as W
> print('설정 읽기 정상:', W.env('REDIS_HOST'), W.env('TOPIC_LATEST'), W.env('REDIS_GROUP'))
> "
# 시험용 city.latest 메시지 한 건을 임시 파일로 작성
[root@kafkaN consumer]# printf '%s\n' '{"area_cd":"POI009","area_nm":"광화문·덕수궁","ts":"2026-11-23T17:20:00+09:00","congest_lvl":"보통"}' > /tmp/latest_sample.json
# Kafka·Redis 없이 판단 로직만 시험 (방금 메시지, 2시간 전 메시지, 삭제 표시, 형식 오류)
[root@kafkaN consumer]# runuser -u consumer -- /opt/consumer/venv/bin/python -B /opt/consumer/redis_writer.py --dry-run /tmp/latest_sample.json
# 시험용 임시 파일 삭제 및 작업 폴더 복귀
[root@kafkaN consumer]# rm -f /tmp/latest_sample.json
# [kafka1에서만 진행]
# 현재 시각을 ts로 넣은 시험 메시지를 키 POI998로 city.latest에 투입
[root@kafka1 ~]# printf 'POI998|{"area_cd":"POI998","area_nm":"시험용","ts":"%s","congest_lvl":"보통"}\n' "$(date +%Y-%m-%dT%H:%M:%S%:z)" | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic city.latest --property parse.key=true --property key.separator='|'
# Redis 컨슈머를 20초만 실행
[root@kafka1 ~]# cd /opt/consumer && timeout -s TERM 20 runuser -u consumer -- /opt/consumer/venv/bin/python -B /opt/consumer/redis_writer.py
<- 20초 뒤 종료 신호를 보내 정상 종료시킴
# Redis에 실제로 들어갔는지 확인
[root@kafka1 consumer]# runuser -u consumer -- /opt/consumer/venv/bin/python -B - <<'PY'
> import redis
> cfg = {}
> for line in open("/etc/sysconfig/consumer-redis", encoding="utf-8"):
>     line = line.rstrip("\n")
>     if line and not line.startswith("#") and "=" in line:
>         k, v = line.split("=", 1)
>         cfg[k] = v
> r = redis.Redis(host=cfg["REDIS_HOST"], port=int(cfg["REDIS_PORT"]), db=int(cfg["REDIS_DB"]),
>                 username=cfg["REDIS_USERNAME"] or None, password=cfg["REDIS_PASSWORD"] or None,
>                 socket_timeout=5, decode_responses=True)
> p = cfg["REDIS_KEY_PREFIX"]
> for cd in ("POI998", "POI009", "POI001", "POI002"):
>     v = r.get(p + cd)
>     if v:
>         print(cd, "있음 / 남은 만료(초):", r.ttl(p + cd), "/", v[:90])
>     else:
>         print(cd, "없음")
> PY
<- POI998만 있고, 나머지는 없어야 함
# [kafka1에서만 진행]
# 시험 키 POI998에 삭제 표시(값 없는 메시지)를 보냄
[root@kafka1 consumer]# printf 'POI998|NULL\n' | /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092 --topic city.latest --property parse.key=true --property key.separator='|' --property null.marker=NULL
# Redis 컨슈머를 15초만 실행 (삭제 표시를 읽고 Redis 키를 지워야 함)
[root@kafka1 consumer]# cd /opt/consumer && timeout -s TERM 15 runuser -u consumer -- /opt/consumer/venv/bin/python -B /opt/consumer/redis_writer.py
# Redis에서 POI998이 지워졌는지 확인
[root@kafka1 consumer]# runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
<- 없어야 함
> import redis
> cfg = {}
> for line in open('/etc/sysconfig/consumer-redis', encoding='utf-8'):
>     line = line.rstrip('\n')
>     if line and not line.startswith('#') and '=' in line:
>         k, v = line.split('=', 1)
>         cfg[k] = v
> r = redis.Redis(host=cfg['REDIS_HOST'], port=int(cfg['REDIS_PORT']), db=int(cfg['REDIS_DB']), username=cfg['REDIS_USERNAME'] or None, password=cfg['REDIS_PASSWORD'] or None, socket_timeout=5)
> print('POI998:', '있음' if r.exists(cfg['REDIS_KEY_PREFIX'] + 'POI998') else '없음')
> "
>
> # (읽기 전용) 토픽별 메시지 끝 위치 확인: 실제 데이터가 들어오고 있는지 봄
> for t in citydata.raw city.latest city.structured city.places citydata.dlq; do /opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic $t; done
# (읽기 전용) 정제기 그룹의 처리 상태 확인 (citydata.raw 줄만)
[root@kafka1 consumer]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null | awk 'NF{print $2,$3,$4,$5,$6,$9}' | column -t | grep -E 'TOPIC|citydata.raw'
```

### 6) systemd 등록

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 서비스 파일 작성
[root@kafkaN ~]# cat > /etc/systemd/system/redis-writer.service <<'EOF'
> [Unit]
> Description=Redis 적재 컨슈머 (redis-writer): city.latest -> Redis latest:{area_cd}
> After=network-online.target
> Wants=network-online.target
>
> [Service]
> Type=simple
> User=consumer
> Group=consumer
> WorkingDirectory=/opt/consumer
> Environment=PYTHONUNBUFFERED=1
> ExecStart=/opt/consumer/venv/bin/python -B /opt/consumer/redis_writer.py
> KillSignal=SIGTERM
> TimeoutStopSec=30
> Restart=always
> RestartSec=5
>
> [Install]
> WantedBy=multi-user.target
> EOF
# 파일 검증
[root@kafkaN ~]# md5sum /etc/systemd/system/redis-writer.service; wc -c -l /etc/systemd/system/redis-writer.service
<- 기대: c7bdfc59eb54521af5f134356d9d08a9, 442바이트, 19줄
# 서비스 등록 인식
[root@kafkaN ~]# systemctl daemon-reload
<- 기대: 출력 없음
# 서비스 파일 문법 검사
> systemd-analyze verify /etc/systemd/system/redis-writer.service
<- 기대: 출력 없음
# 등록 상태 확인
[root@kafkaN ~]# systemctl is-active redis-writer; systemctl is-enabled redis-writer
<- 기대: inactive, disabled
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 부팅 시 자동 시작 등록 + 지금 시작
[root@kafkaN ~]# systemctl enable --now redis-writer
# 상태 확인
[root@kafkaN ~]# systemctl is-active redis-writer; systemctl is-enabled redis-writer
<- 기대: active, enabled
# 시작 로그 확인
[root@kafkaN ~]# journalctl -u redis-writer -n 8 --no-pager
<- 기대: 오류 없이 시작·파티션 배정 로그
# [kafka1에서만 진행]
# 읽기 남은 양 확인
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group redis-writer 2>/dev/null | awk '$2=="city.latest"{s+=$6; print $2, "파티션", $3, "LAG", $6} END{print "LAG 합:", s+0}'
<- 기대: LAG이 줄어 0에 가까워짐
# Redis 키 현황 확인
[root@kafka1 ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
<- 기대: 키 개수 약 121, 만료시간 1800초 이하
> import redis, json
> cfg = {}
> for l in open('/etc/sysconfig/consumer-redis'):
>     l = l.strip()
>     if l and not l.startswith('#') and '=' in l:
>         k, v = l.split('=', 1); cfg[k] = v
> r = redis.Redis(host=cfg['REDIS_HOST'], port=int(cfg['REDIS_PORT']), db=int(cfg['REDIS_DB']), username=cfg['REDIS_USERNAME'], password=cfg['REDIS_PASSWORD'], decode_responses=True)
> keys = sorted(r.scan_iter('latest:*'))
> print('latest:* 키 개수:', len(keys))
> for k in keys[:3] + keys[-2:]:
>     v = json.loads(r.get(k))
>     print(k, 'TTL', r.ttl(k), 'ts', v.get('ts'))
> "
>
> # [kafka1에서만 진행]
>
> # 읽기 남은 양이 0이 될 때까지 10초마다 확인 (최대 약 5분)
> for i in $(seq 1 30); do L=$($KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group redis-writer 2>/dev/null | awk '$2=="city.latest"{s+=$6} END{print s+0}'); echo "$(date +%T) LAG=$L"; [ "$L" -eq 0 ] && break; sleep 10; done
# Redis 최종 확인 (기대: 키 121, ts의 가장 오래된 값도 11-23 22시대)
[root@kafka1 ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
> import redis, json
> cfg = {}
> for l in open('/etc/sysconfig/consumer-redis'):
>     l = l.strip()
>     if l and not l.startswith('#') and '=' in l:
>         k, v = l.split('=', 1); cfg[k] = v
> r = redis.Redis(host=cfg['REDIS_HOST'], port=int(cfg['REDIS_PORT']), db=int(cfg['REDIS_DB']), username=cfg['REDIS_USERNAME'], password=cfg['REDIS_PASSWORD'], decode_responses=True)
> rows = []
> for k in r.scan_iter('latest:*'):
>     v = json.loads(r.get(k)); rows.append((v.get('ts'), k, r.ttl(k)))
> rows.sort()
> print('키 개수:', len(rows))
> print('가장 오래된 ts:', rows[0])
> print('가장 최신   ts:', rows[-1])
> print('TTL 범위:', min(x[2] for x in rows), '~', max(x[2] for x in rows))
> "
```

### 7) 장애 테스트

```bash
# [kafka1에서만 진행]
# redis-writer 정지 (이 서버의 컨슈머만 멈춤)
[root@kafka1 ~]# systemctl stop redis-writer
# 멤버 정리 대기
[root@kafka1 ~]# sleep 10
# 그룹 멤버 확인
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group redis-writer --members 2>/dev/null
<- 기대: 멤버 2개, kafka2와 kafka3
# 시험 메시지 전송 (키 POI997, 현재 시각이라 30분 기준 통과)
[root@kafka1 ~]# printf 'POI997:{"area_cd":"POI997","ts":"2026-11-23T23:20:00+09:00","test":"failover"}\n' | $KB/kafka-console-producer.sh --bootstrap-server "$BS" --topic city.latest --property parse.key=true --property key.separator=:
# 처리 대기
[root@kafka1 ~]# sleep 5
# Redis에 들어갔는지 확인
[root@kafka1 ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
<- 기대: 값과 TTL이 보임
> import redis
> cfg = {}
> for l in open('/etc/sysconfig/consumer-redis'):
>     l = l.strip()
>     if l and not l.startswith('#') and '=' in l:
>         k, v = l.split('=', 1); cfg[k] = v
> r = redis.Redis(host=cfg['REDIS_HOST'], port=int(cfg['REDIS_PORT']), db=int(cfg['REDIS_DB']), username=cfg['REDIS_USERNAME'], password=cfg['REDIS_PASSWORD'], decode_responses=True)
> print('값:', r.get('latest:POI997'), '| TTL:', r.ttl('latest:POI997'))
> "
# [kafka1에서만 진행]
# redis-writer 다시 시작
[root@kafka1 ~]# systemctl start redis-writer
# 상태 확인
[root@kafka1 ~]# systemctl is-active redis-writer
<- 기대: active
# 파티션 재분배 대기
[root@kafka1 ~]# sleep 15
# 그룹 멤버 확인
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group redis-writer --members 2>/dev/null | awk '{print $1, $3, $5}'
<- 기대: 멤버 3개, 각각 파티션 1개
# [kafka2에서만 진행]
# 종료 전 프로세스 번호(PID) 확인
[root@kafka2 ~]# systemctl show redis-writer -p MainPID
# 강제 종료
[root@kafka2 ~]# kill -9 $(systemctl show redis-writer -p MainPID --value)
# 자동 재시작 대기 (RestartSec=5)
[root@kafka2 ~]# sleep 10
# 재시작 확인
[root@kafka2 ~]# systemctl is-active redis-writer; systemctl show redis-writer -p MainPID
<- 기대: active, PID가 위와 다른 번호
# 종료·재시작 로그 확인
[root@kafka2 ~]# journalctl -u redis-writer -n 6 --no-pager
<- 기대: 시그널 KILL 후 Scheduled restart, Started
# [kafka1에서만 진행]
# POI997 삭제 표시 전송 (값이 비어 있는 메시지)
[root@kafka1 ~]# printf 'POI997:NULL\n' | $KB/kafka-console-producer.sh --bootstrap-server "$BS" --topic city.latest --reader-property parse.key=true --reader-property key.separator=: --reader-property null.marker=NULL
# 처리 대기
[root@kafka1 ~]# sleep 8
# Redis에서 지워졌는지 확인
[root@kafka1 ~]# runuser -u consumer -- /opt/consumer/venv/bin/python -B -c "
<- 기대: 값 None, TTL -2
> import redis
> cfg = {}
> for l in open('/etc/sysconfig/consumer-redis'):
>     l = l.strip()
>     if l and not l.startswith('#') and '=' in l:
>         k, v = l.split('=', 1); cfg[k] = v
> r = redis.Redis(host=cfg['REDIS_HOST'], port=int(cfg['REDIS_PORT']), db=int(cfg['REDIS_DB']), username=cfg['REDIS_USERNAME'], password=cfg['REDIS_PASSWORD'], decode_responses=True)
> print('값:', r.get('latest:POI997'), '| TTL:', r.ttl('latest:POI997'))
> "
>
> # 그룹 최종 상태 (기대: 멤버 3개, LAG 합 0)
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group redis-writer 2>/dev/null | awk '$2=="city.latest"{s+=$6} END{print "LAG 합:", s+0}'
> $KB/kafka-consumer-groups.sh --bootstrap-server "$BS" --describe --group redis-writer --members 2>/dev/null | awk 'NR>2{n++} END{print "멤버 수:", n}'
```

## 12. Kafka Connect 설치 · 플러그인

### 1) 접속 경로 확인 · Java-Connect 실행 파일 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 커넥터를 받을 사이트 4곳 접속 확인 (HTTP 상태 코드)
[root@kafkaN ~]# for u in https://repo1.maven.org/maven2/ https://packages.confluent.io/maven/ https://client.hub.confluent.io/ https://github.com/; do printf '%s ' "$u"; curl -s -o /dev/null -m 10 -w '%{http_code}\n' "$u"; done
# Java 버전 확인
[root@kafkaN ~]# java -version 2>&1 | head -1
# Kafka에 포함된 Connect 실행 파일 확인
[root@kafkaN ~]# ls /opt/kafka/bin/connect-distributed.sh
# Connect 실행에 필요한 라이브러리 확인
[root@kafkaN ~]# ls /opt/kafka/libs | grep -E 'connect-(runtime|api)'
```

### 2) Connect 버전 · Kafka 호환성 확인

```bash
# [kafka1에서만 진행]
# JDBC 싱크 커넥터(Confluent) 버전·갱신일 조회
[root@kafka1 ~]# curl -s https://packages.confluent.io/maven/io/confluent/kafka-connect-jdbc/maven-metadata.xml | grep -E '<(latest|release|lastUpdated)>'
# Elasticsearch 싱크 커넥터(Confluent) 버전·갱신일 조회
[root@kafka1 ~]# curl -s https://packages.confluent.io/maven/io/confluent/kafka-connect-elasticsearch/maven-metadata.xml | grep -E '<(latest|release|lastUpdated)>'
# MongoDB 커넥터(공식) 버전·갱신일 조회
[root@kafka1 ~]# curl -s https://repo1.maven.org/maven2/org/mongodb/kafka/mongo-kafka-connect/maven-metadata.xml | grep -E '<(latest|release|lastUpdated)>'
# MariaDB JDBC 드라이버 버전·갱신일 조회
[root@kafka1 ~]# curl -s https://repo1.maven.org/maven2/org/mariadb/jdbc/mariadb-java-client/maven-metadata.xml | grep -E '<(latest|release|lastUpdated)>'
```

### 3) Connect 계정 · 폴더 생성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# connect 전용 시스템 계정 생성 (로그인 불가, 홈 폴더만 지정)
[root@kafkaN ~]# useradd -r -M -d /opt/connect -s /sbin/nologin connect
# 플러그인·설정·로그 폴더 생성
[root@kafkaN ~]# mkdir -p /opt/connect/plugins /opt/connect/config /var/log/connect
# 소유자를 connect 계정으로 변경
[root@kafkaN ~]# chown -R connect:connect /opt/connect /var/log/connect
# 다른 계정이 접근하지 못하게 권한 750으로 제한
[root@kafkaN ~]# chmod 750 /opt/connect /var/log/connect
# 계정 확인
[root@kafkaN ~]# id connect
# 폴더 소유자·권한 확인
[root@kafkaN ~]# ls -ld /opt/connect /opt/connect/plugins /opt/connect/config /var/log/connect
# connect 계정이 Kafka 라이브러리를 읽을 수 있는지 확인
[root@kafkaN ~]# runuser -u connect -- ls /opt/kafka/libs/connect-runtime-4.4.0.jar
# connect 계정이 Java를 실행할 수 있는지 확인
[root@kafkaN ~]# runuser -u connect -- java -version 2>&1 | head -1
```

### 4) Connect 플러그인 · Mariadb 드라이버 설치

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 다운로드 임시 폴더 생성
[root@kafkaN ~]# mkdir -p /tmp/connect-dl
# unzip이 없으면 설치
> command -v unzip || dnf install -y unzip
# JDBC 싱크 커넥터 10.9.10 다운로드
[root@kafkaN ~]# curl -fL -o /tmp/connect-dl/jdbc.zip https://hub-downloads.confluent.io/api/plugins/confluentinc/kafka-connect-jdbc/versions/10.9.10/confluentinc-kafka-connect-jdbc-10.9.10.zip
# Elasticsearch 싱크 커넥터 15.0.0 다운로드
[root@kafkaN ~]# curl -fL -o /tmp/connect-dl/es.zip https://hub-downloads.confluent.io/api/plugins/confluentinc/kafka-connect-elasticsearch/versions/15.0.0/confluentinc-kafka-connect-elasticsearch-15.0.0.zip
# MongoDB 커넥터 3.1.3 다운로드
[root@kafkaN ~]# curl -fL -o /tmp/connect-dl/mongo-kafka-connect-3.1.3-all.jar https://repo1.maven.org/maven2/org/mongodb/kafka/mongo-kafka-connect/3.1.3/mongo-kafka-connect-3.1.3-all.jar
# 받은 파일 크기 확인
[root@kafkaN ~]# ls -l /tmp/connect-dl
# JDBC 커넥터 안에 들어 있는 DB 드라이버 확인
[root@kafkaN ~]# unzip -l /tmp/connect-dl/jdbc.zip | grep -iE 'mariadb|mysql|postgres|sqlite'
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# JDBC 커넥터를 플러그인 폴더에 압축 해제
[root@kafkaN ~]# unzip -q /tmp/connect-dl/jdbc.zip -d /opt/connect/plugins
# Elasticsearch 커넥터를 플러그인 폴더에 압축 해제
[root@kafkaN ~]# unzip -q /tmp/connect-dl/es.zip -d /opt/connect/plugins
# MongoDB 커넥터용 폴더 생성
[root@kafkaN ~]# mkdir -p /opt/connect/plugins/mongo-kafka-connect-3.1.3
# MongoDB 커넥터 jar 복사
[root@kafkaN ~]# cp /tmp/connect-dl/mongo-kafka-connect-3.1.3-all.jar /opt/connect/plugins/mongo-kafka-connect-3.1.3/
# MariaDB 드라이버 3.5.11을 JDBC 커넥터의 lib 폴더에 다운로드
[root@kafkaN ~]# curl -fL -o /opt/connect/plugins/confluentinc-kafka-connect-jdbc-10.9.10/lib/mariadb-java-client-3.5.11.jar https://repo1.maven.org/maven2/org/mariadb/jdbc/mariadb-java-client/3.5.11/mariadb-java-client-3.5.11.jar
# 플러그인 폴더 전체의 소유자를 connect 계정으로 변경
[root@kafkaN ~]# chown -R connect:connect /opt/connect/plugins
# 플러그인 폴더 3개 확인
[root@kafkaN ~]# ls /opt/connect/plugins
# MariaDB 드라이버 파일 확인
[root@kafkaN ~]# ls -l /opt/connect/plugins/confluentinc-kafka-connect-jdbc-10.9.10/lib/mariadb-java-client-3.5.11.jar
# MongoDB 커넥터 폴더 확인
[root@kafkaN ~]# ls -l /opt/connect/plugins/mongo-kafka-connect-3.1.3/
```

### 5) Connect 설정 파일 작성

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 공통 설정 파일 작성
[root@kafkaN ~]# cat > /opt/connect/config/connect-distributed.properties <<'EOF'
> # Kafka Connect 분산 모드 워커 설정 (공통)
> bootstrap.servers=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092
> group.id=connect-cluster
> plugin.path=/opt/connect/plugins
> key.converter=org.apache.kafka.connect.json.JsonConverter
> value.converter=org.apache.kafka.connect.json.JsonConverter
> key.converter.schemas.enable=false
> value.converter.schemas.enable=false
> config.storage.topic=connect-configs
> config.storage.replication.factor=3
> offset.storage.topic=connect-offsets
> offset.storage.replication.factor=3
> offset.storage.partitions=3
> status.storage.topic=connect-status
> status.storage.replication.factor=3
> status.storage.partitions=3
> offset.flush.interval.ms=10000
> listeners=http://0.0.0.0:8083
> rest.advertised.port=8083
> EOF
# 소유자를 connect 계정으로, 권한은 640으로 설정
[root@kafkaN ~]# chown connect:connect /opt/connect/config/connect-distributed.properties && chmod 640 /opt/connect/config/connect-distributed.properties
# 공통 부분 파일 검증
[root@kafkaN ~]# md5sum /opt/connect/config/connect-distributed.properties; wc -c -l /opt/connect/config/connect-distributed.properties
<- 기대: 367c41137fd7a17302f62057ca184a11, 740바이트, 19줄
# [kafka1에서만 진행]
# 이 서버의 REST 주소(자기 IP)를 설정 파일에 추가
[root@kafka1 ~]# echo 'rest.advertised.host.name=10.10.56.111' >> /opt/connect/config/connect-distributed.properties
# 추가된 마지막 줄 확인
[root@kafka1 ~]# tail -n 2 /opt/connect/config/connect-distributed.properties
# [kafka2에서만 진행]
# 이 서버의 REST 주소(자기 IP)를 설정 파일에 추가
[root@kafka2 ~]# echo 'rest.advertised.host.name=10.10.56.112' >> /opt/connect/config/connect-distributed.properties
# 추가된 마지막 줄 확인
[root@kafka2 ~]# tail -n 2 /opt/connect/config/connect-distributed.properties
# [kafka3에서만 진행]
# 이 서버의 REST 주소(자기 IP)를 설정 파일에 추가
[root@kafka3 ~]# echo 'rest.advertised.host.name=10.10.56.113' >> /opt/connect/config/connect-distributed.properties
# 추가된 마지막 줄 확인
[root@kafka3 ~]# tail -n 2 /opt/connect/config/connect-distributed.properties
```

### 6) 수동 기동 · 플러그인 인식 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 방화벽 상태 확인
[root@kafkaN ~]# firewall-cmd --state
# Connect REST 포트 8083 영구 허용
[root@kafkaN ~]# firewall-cmd --permanent --add-port=8083/tcp
# 방화벽 설정 다시 읽기
[root@kafkaN ~]# firewall-cmd --reload
# 열린 포트 확인
[root@kafkaN ~]# firewall-cmd --list-ports
# [kafka1에서만 진행]
# connect 계정으로 Connect를 백그라운드 기동 (힙 최대 512MB, 로그는 /var/log/connect/manual.out)
[root@kafka1 ~]# runuser -u connect -- bash -c 'KAFKA_HEAP_OPTS="-Xms256m -Xmx512m" LOG_DIR=/var/log/connect nohup /opt/kafka/bin/connect-distributed.sh /opt/connect/config/connect-distributed.properties > /var/log/connect/manual.out 2>&1 &'
# 기동까지 30초 대기
[root@kafka1 ~]# sleep 30
# Connect 프로세스 확인
> pgrep -af ConnectDistributed | cut -c1-100
# REST 응답 확인 (버전 정보)
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/
# 인식된 커넥터 플러그인 클래스 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connector-plugins | grep -oE '"class":"[^"]*"'
# Connect가 만든 내부 토픽 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --list | grep connect-
# 로그의 ERROR 줄 개수 확인
[root@kafka1 ~]# grep -c ERROR /var/log/connect/manual.out
```

### 7) systemd 등록 · 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 실행 환경 파일 작성 (힙, 로그 위치, Java 경로)
[root@kafkaN ~]# cat > /etc/sysconfig/connect <<'EOF'
> KAFKA_HEAP_OPTS="-Xms256m -Xmx512m"
> LOG_DIR=/var/log/connect
> JAVA_HOME=/usr/lib/jvm/java-21-openjdk
> EOF
# 서비스 파일 작성
[root@kafkaN ~]# cat > /etc/systemd/system/connect.service <<'EOF'
> [Unit]
> Description=Kafka Connect (distributed)
> After=network-online.target kafka.service
> Wants=network-online.target
>
> [Service]
> Type=simple
> User=connect
> Group=connect
> EnvironmentFile=/etc/sysconfig/connect
> ExecStart=/opt/kafka/bin/connect-distributed.sh /opt/connect/config/connect-distributed.properties
> SuccessExitStatus=143
> TimeoutStopSec=120
> Restart=on-failure
> RestartSec=5
> LimitNOFILE=100000
>
> [Install]
> WantedBy=multi-user.target
> EOF
# 파일 검증
[root@kafkaN ~]# md5sum /etc/sysconfig/connect /etc/systemd/system/connect.service; wc -c /etc/sysconfig/connect /etc/systemd/system/connect.service
<- 기대: 413a32ddf605870f43f0e20aef052b34 100바이트 / 3743dfd2c0083a179dce8e4c5d43110b 435바이트
# systemd가 새 서비스를 읽도록 갱신
[root@kafkaN ~]# systemctl daemon-reload
# [kafka1에서만 진행]
# 수동으로 띄운 Connect 종료
> pkill -u connect -f ConnectDistributed
<- 정상 종료 신호
# 종료까지 10초 대기
[root@kafka1 ~]# sleep 10
# 종료 확인
> pgrep -af ConnectDistributed | cut -c1-100
<- 아무것도 출력되지 않으면 정상
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 부팅 시 자동 시작 등록과 동시에 즉시 시작
[root@kafkaN ~]# systemctl enable --now connect
# 기동까지 30초 대기
[root@kafkaN ~]# sleep 30
# 서비스 상태 확인
[root@kafkaN ~]# systemctl is-active connect
# 부팅 시 자동 시작 여부 확인
[root@kafkaN ~]# systemctl is-enabled connect
# 서비스 로그의 ERROR 줄 개수 확인
[root@kafkaN ~]# journalctl -u connect --no-pager | grep -c ERROR
# [kafka1에서만 진행]
# 세 대의 Connect REST 응답 확인 (서버 간 8083 통신 포함)
[root@kafka1 ~]# for ip in 10.10.56.111 10.10.56.112 10.10.56.113; do printf '%s ' $ip; curl -s http://$ip:8083/ | grep -oE '"version":"[^"]*"'; done
# Connect 그룹 상태와 멤버 수 확인
[root@kafka1 ~]# /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-cluster --state
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 가장 최근 그룹 가입 기록에서 세대 번호와 리더 확인
[root@kafkaN ~]# journalctl -u connect --no-pager | grep 'Joined group' | tail -n 1 | grep -oE "generation [0-9]+|leader='[^']*'"
```

### 8) 메모리 재확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 메모리·스왑 사용량 확인
[root@kafkaN ~]# free -h
# 브로커와 Connect 프로세스의 실제 메모리 사용량(RSS, KB)과 실행 계정 확인
[root@kafkaN ~]# ps -o pid,rss,user -p $(pgrep -d, -f 'kafka.Kafka|ConnectDistributed')
# 두 서비스 상태 확인
[root@kafkaN ~]# systemctl is-active kafka connect
```

### 9) Connect 장애 테스트

```bash
# [kafka3에서만 진행]
# 리더인 Connect를 일부러 중지
[root@kafka3 ~]# systemctl stop connect
# 중지 확인
[root@kafka3 ~]# systemctl is-active connect
# [kafka1 / kafka2 각각에서 진행]
# 재조정을 기다리는 15초 대기
[root@kafkaN ~]# sleep 15
# 가장 최근 그룹 가입 기록에서 세대 번호와 리더 확인
[root@kafkaN ~]# journalctl -u connect --no-pager | grep 'Joined group' | tail -n 1 | grep -oE "generation [0-9]+|leader='[^']*'"

# 세 대의 REST 응답 확인 (응답이 없으면 down 표시)
for ip in 10.10.56.111 10.10.56.112 10.10.56.113; do printf '%s ' $ip; curl -s -m 3 http://$ip:8083/ | grep -oE '"version":"[^"]*"' || echo down; done

# [kafka3에서만 진행]

# 중지했던 Connect 재시작
systemctl start connect

# 합류까지 30초 대기
sleep 30

# 서비스 상태 확인
systemctl is-active connect

# [kafka1 / kafka2 / kafka3 각각에서 진행]

# 가장 최근 그룹 가입 기록에서 세대 번호와 리더 확인
journalctl -u connect --no-pager | grep 'Joined group' | tail -n 1 | grep -oE "generation [0-9]+|leader='[^']*'"
# [kafka1에서만 진행]
# 세 대의 REST 응답 확인
[root@kafka1 ~]# for ip in 10.10.56.111 10.10.56.112 10.10.56.113; do printf '%s ' $ip; curl -s -m 3 http://$ip:8083/ | grep -oE '"version":"[^"]*"' || echo down; done
```

### 10) 정리 · 백업

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 백업 폴더가 없으면 생성
[root@kafkaN ~]# mkdir -p /root/backup/connect
# 워커 설정, 환경 파일, 서비스 파일을 백업 폴더에 복사
[root@kafkaN ~]# cp -p /opt/connect/config/connect-distributed.properties /etc/sysconfig/connect /etc/systemd/system/connect.service /root/backup/connect/
# 백업 확인
[root@kafkaN ~]# ls -l /root/backup/connect
# 내려받은 설치 파일 삭제
[root@kafkaN ~]# rm -rf /tmp/connect-dl
# 삭제 확인
[root@kafkaN ~]# ls /tmp/connect-dl
<- No such file이 나오면 정상
# [kafka1에서만 진행]
# 수동 기동 때 남은 로그 파일 확인 (이 서버에만 있음)
[root@kafka1 ~]# ls -l /var/log/connect
# 수동 기동 로그 삭제
[root@kafka1 ~]# rm -f /var/log/connect/manual.out
# 삭제 확인
[root@kafka1 ~]# ls -l /var/log/connect
<- 파일이 없거나 비어 있으면 정상
```

## 13. PC1 → PC2 연결 확인

### 1) 현재 상태 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# PC2 공인 주소로 가는 길 확인 (일부 NAT는 ping을 막으니 실패해도 바로 문제는 아님)
[root@kafkaN ~]# ping -c 2 -W 2 10.10.0.221
# 이 서버의 주소와 기본 경로 확인
[root@kafkaN ~]# ip -4 -br addr; ip route | grep default
# 이름 풀이 현황 확인
[root@kafkaN ~]# grep -n 'cloud.com' /etc/hosts
<- 기대: kafka 서버 줄만 있고 mongodb 줄은 없음
# Redis 포트로 연결 확인
[root@kafkaN ~]# timeout 3 bash -c '</dev/tcp/10.10.0.221/6379' && echo open || echo closed
<- 기대: open
```

### 2) /etc/hosts에 호스트명 등록

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 수정 전 원본 백업 (이미 있으면 덮어쓰지 않음)
[root@kafkaN ~]# mkdir -p /root/backup/network && cp -pn /etc/hosts /root/backup/network/hosts.orig
# MongoDB 호스트명 3줄 추가 (이미 있으면 건너뜀)
[root@kafkaN ~]# grep -q 'mongodb1.cloud.com' /etc/hosts || cat >> /etc/hosts <<'EOF'
> 10.10.0.221 mongodb1.cloud.com mongodb1
> 10.10.0.221 mongodb2.cloud.com mongodb2
> 10.10.0.221 mongodb3.cloud.com mongodb3
> EOF
# 추가 결과 확인
[root@kafkaN ~]# grep -n 'cloud.com' /etc/hosts
<- 기대: kafka 3줄 + mongodb 3줄
# 이름 풀이 확인
[root@kafkaN ~]# getent hosts mongodb1.cloud.com mongodb2.cloud.com mongodb3.cloud.com
<- 기대: 세 이름 모두 10.10.0.221
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# MongoDB 3개 포트와 Redis 포트를 호스트명으로 접속 확인
[root@kafkaN ~]# for hp in mongodb1.cloud.com:27017 mongodb2.cloud.com:27018 mongodb3.cloud.com:27019 10.10.0.221:6379; do h=${hp%:*}; p=${hp#*:}; if timeout 3 bash -c "</dev/tcp/$h/$p" 2>/dev/null; then echo "$hp open"; else echo "$hp closed"; fi; done
<- 기대: 전부 open
```

### 3) 포트 접속 확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# MongoDB 3개 포트와 Redis 포트를 호스트명으로 접속 확인
[root@kafkaN ~]# for hp in mongodb1.cloud.com:27017 mongodb2.cloud.com:27018 mongodb3.cloud.com:27019 10.10.0.221:6379; do h=${hp%:*}; p=${hp#*:}; if timeout 3 bash -c "</dev/tcp/$h/$p" 2>/dev/null; then echo "$hp open"; else echo "$hp closed"; fi; done
<- 기대: 전부 open
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# MariaDB Master·Slave, Elasticsearch, Kibana 포트 접속 확인
[root@kafkaN ~]# for hp in 10.10.0.221:3306 10.10.0.221:3307 10.10.0.221:9200 10.10.0.221:5601; do h=${hp%:*}; p=${hp#*:}; if timeout 3 bash -c "</dev/tcp/$h/$p" 2>/dev/null; then echo "$hp open"; else echo "$hp closed"; fi; done
<- 기대: 전부 open
# MariaDB 인사말 확인
[root@kafkaN ~]# timeout 3 bash -c 'exec 3<>/dev/tcp/10.10.0.221/3306; dd bs=100 count=1 <&3 2>/dev/null' | tr -c '[:print:]' ' '; echo
<- 기대: 버전 문자열에 MariaDB 포함
# Elasticsearch 응답 코드 확인: http
[root@kafkaN ~]# curl -s -m 5 -o /dev/null -w 'http  %{http_code}\n' http://10.10.0.221:9200
<- 기대: 200=계정 불필요 / 401=계정 필요 / 000=http 아님
# Elasticsearch 응답 코드 확인: https
[root@kafkaN ~]# curl -sk -m 5 -o /dev/null -w 'https %{http_code}\n' https://10.10.0.221:9200
<- 기대: 위가 000일 때만 숫자가 나옴
```

### 4) 로그인 확인

```bash
# [kafka1에서만 진행]
# 임시 점검용 가상환경 생성과 라이브러리 설치 (몇 십 초 걸릴 수 있음)
[root@kafka1 ~]# python3 -m venv /root/dbcheck-venv && /root/dbcheck-venv/bin/pip install -q pymongo pymysql
# 설치 확인
[root@kafka1 ~]# /root/dbcheck-venv/bin/python -c "import pymongo, pymysql; print('pymongo', pymongo.version, '| pymysql', pymysql.__version__)"
<- 기대: 두 라이브러리 버전이 한 줄로 출력
# [kafka1에서만 진행]
# MongoDB 레플리카셋 로그인·쓰기 확인
[root@kafka1 ~]# /root/dbcheck-venv/bin/python -c "
<- 실행하면 '비밀번호:' 입력창이 뜨고 멈춰 있어야 정상
> import getpass
> from urllib.parse import quote_plus
> from pymongo import MongoClient
> pw = getpass.getpass('비밀번호: ')
> uri = 'mongodb://kafka_connect_mongodb:%s@mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin&serverSelectionTimeoutMS=8000' % quote_plus(pw)
> c = MongoClient(uri)
> h = c.admin.command('hello')
> print('Primary:', h.get('primary'), '| 멤버:', sorted(h.get('hosts', [])))
> db = c['seoul']
> print('컬렉션:', sorted(db.list_collection_names()))
> db.connect_test.insert_one({'a': 1}); print('쓰기 OK')
> db.connect_test.drop(); print('정리 OK')
> "
# [kafka1에서만 진행]
# MariaDB 로그인·권한 조회 (실행하면 '비밀번호:' 입력창이 뜨고 멈춰 있어야 정상)
[root@kafka1 ~]# /root/dbcheck-venv/bin/python -c "
> import getpass, pymysql
> pw = getpass.getpass('비밀번호: ')
> c = pymysql.connect(host='10.10.0.221', port=3306, user='kafka_connect_mariadb1', password=pw, connect_timeout=8)
> cur = c.cursor()
> cur.execute('SELECT VERSION(), USER(), CURRENT_USER()'); print(cur.fetchone())
> cur.execute('SHOW GRANTS'); [print(r[0]) for r in cur.fetchall()]
> cur.execute('SHOW DATABASES'); print('보이는 DB:', [r[0] for r in cur.fetchall()])
> c.close()
> "
# [kafka1에서만 진행]
# Elasticsearch 로그인·권한 확인 (실행하면 '계정 이름:'과 '비밀번호:' 입력창이 차례로 뜸)
[root@kafka1 ~]# /root/dbcheck-venv/bin/python -c "
> import getpass, json, base64, urllib.request, urllib.error
> u = input('계정 이름: ')
> pw = getpass.getpass('비밀번호: ')
> tok = base64.b64encode((u + ':' + pw).encode()).decode()
> def call(method, path, body=None):
>     req = urllib.request.Request('http://10.10.0.221:9200' + path, method=method, data=(json.dumps(body).encode() if body else None), headers={'Authorization': 'Basic ' + tok, 'Content-Type': 'application/json'})
>     try:
>         with urllib.request.urlopen(req, timeout=8) as r: return json.load(r)
>     except urllib.error.HTTPError as e: return {'HTTP오류': e.code, '내용': e.read().decode()[:200]}
> r = call('GET', '/'); print('버전:', r.get('version', {}).get('number'), '| 클러스터:', r.get('cluster_name'), r if 'HTTP오류' in r else '')
> a = call('GET', '/_security/_authenticate'); print('로그인:', a.get('username'), '| 역할:', a.get('roles'), a if 'HTTP오류' in a else '')
> p = call('POST', '/_security/user/_has_privileges', {'cluster': ['monitor'], 'index': [{'names': ['city.search'], 'privileges': ['create_index', 'write', 'view_index_metadata', 'auto_configure']}]}); print('권한:', p)
> "
# [kafka1에서만 진행]
# 임시 점검용 가상환경 삭제
[root@kafka1 ~]# rm -rf /root/dbcheck-venv
# 삭제 확인
[root@kafka1 ~]# ls /root/dbcheck-venv
<- 기대: No such file or directory
# 백업 폴더는 남겨 둠
[root@kafka1 ~]# ls /root/backup/network/
<- 기대: hosts.orig 하나
```

## 14. Connect sink 등록

### 1) MongoDB Sink

**▸ 비밀번호 파일 만들기**

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# MongoDB 비밀번호 입력 (kafka_connect_mongodb 계정, 입력창에 입력)
[root@kafkaN ~]# read -rs -p 'MongoDB 비밀번호: ' MP; echo
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 입력한 글자 수 확인 후 비밀번호 파일 작성 (파일이 이미 있거나 입력이 비었으면 중단)
[root@kafkaN ~]# echo "입력한 글자 수: ${#MP}"
[root@kafkaN ~]# if [ -n "$MP" ] && [ ! -e /opt/connect/config/secrets.properties ]; then (umask 077; printf 'mongodb.password=%s\n' "$MP" > /opt/connect/config/secrets.properties); chown connect:connect /opt/connect/config/secrets.properties; chmod 600 /opt/connect/config/secrets.properties; echo "작성 완료"; else echo "중단: 비밀번호가 비었거나 파일이 이미 있음"; fi
# 입력 변수 지우기
> unset MP
# 내용 확인 (비밀번호는 가려서 출력, 기대: mongodb.password=(숨김))
[root@kafkaN ~]# sed -E 's/=.*/=(숨김)/' /opt/connect/config/secrets.properties
# 소유자·권한 확인
[root@kafkaN ~]# ls -l /opt/connect/config/secrets.properties
<- 기대: -rw------- connect connect
# 크기와 줄 수 확인
[root@kafkaN ~]# wc -l -c /opt/connect/config/secrets.properties
<- 기대: 줄 수 1, 바이트 = 비밀번호 글자 수 + 18
```

**▸ 워커 설정에 파일 읽는 설정 추가**

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 수정 전 원본 백업 (이미 있으면 덮어쓰지 않음)
[root@kafkaN ~]# cp -pn /opt/connect/config/connect-distributed.properties /root/backup/connect/connect-distributed.properties.before-secrets
# 비밀번호 파일 읽는 설정 3줄 추가 (이미 있으면 건너뜀, 파일 소유자·권한은 그대로 유지됨)
[root@kafkaN ~]# grep -q '^config.providers=' /opt/connect/config/connect-distributed.properties || cat >> /opt/connect/config/connect-distributed.properties <<'EOF'
> config.providers=file
> config.providers.file.class=org.apache.kafka.common.config.provider.FileConfigProvider
> config.providers.file.param.allowed.paths=/opt/connect/config
> EOF
# 추가한 줄 확인
[root@kafkaN ~]# tail -n 4 /opt/connect/config/connect-distributed.properties
<- 기대: 맨 아래 3줄이 위 내용
# 크기와 줄 수 확인
[root@kafkaN ~]# wc -l -c /opt/connect/config/connect-distributed.properties
<- 기대: 23줄, 952바이트
# 소유자·권한 확인
[root@kafkaN ~]# ls -l /opt/connect/config/connect-distributed.properties
<- 기대: -rw-r----- connect connect
```

**▸ 워커 재시작**

```bash
# [kafka1에서만 진행]
# Connect 워커 재시작
[root@kafka1 ~]# systemctl restart connect
<- 정상 종료까지 수 초~수십 초 걸릴 수 있음
# 기동 대기
[root@kafka1 ~]# sleep 25
# 상태 확인
[root@kafka1 ~]# systemctl is-active connect
<- 기대: active
# 세 워커의 REST 응답 확인
[root@kafka1 ~]# for ip in 10.10.56.111 10.10.56.112 10.10.56.113; do echo -n "$ip "; curl -s -m 5 http://$ip:8083/ | cut -c1-60; echo; done
<- 기대: 세 줄 모두 version 4.4.0
# 시작 로그에서 설정 적용과 오류 확인
[root@kafka1 ~]# journalctl -u connect --since '3 minutes ago' --no-pager | grep -E 'config.providers = |Joined group|ERROR' | tail -n 8
<- 기대: config.providers = [file], 그룹 합류, 오류 없음
# [kafka1에서만 진행]
# 워커 본체 설정에서 file이 적용됐는지 개수 확인
[root@kafka1 ~]# journalctl -u connect --since '10 minutes ago' --no-pager | grep -c 'config.providers = \[file\]'
<- 기대: 1 이상
# 해당 줄과 바로 앞뒤 확인
[root@kafka1 ~]# journalctl -u connect --since '10 minutes ago' --no-pager | grep -E 'config.providers = \[file\]|config.providers.file' | cut -c1-160 | tail -n 4
<- 기대: config.providers = [file] 1~2줄
# 시작 이후 ERROR·WARN 확인
[root@kafka1 ~]# journalctl -u connect --since '2 minutes ago' --no-pager | grep -E ' ERROR | WARN ' | cut -c1-200 | tail -n 5
<- 기대: 출력 없음, 종료 직후 한두 줄은 무시
# [kafka2에서만 진행]
# Connect 워커 재시작
[root@kafka2 ~]# systemctl restart connect
# 기동 대기
[root@kafka2 ~]# sleep 25
# 상태 확인
[root@kafka2 ~]# systemctl is-active connect
<- 기대: active
# 세 워커의 REST 응답 확인
[root@kafka2 ~]# for ip in 10.10.56.111 10.10.56.112 10.10.56.113; do echo -n "$ip "; curl -s -m 5 http://$ip:8083/ | cut -c1-40; echo; done
<- 기대: 세 줄 모두 version 4.4.0
# 워커 본체에 file 제공자가 적용됐는지 확인
[root@kafka2 ~]# journalctl -u connect --since '3 minutes ago' --no-pager | grep -c 'config.providers = \[file\]'
<- 기대: 1
# 그룹 합류와 새 리더 확인
[root@kafka2 ~]# journalctl -u connect --since '3 minutes ago' --no-pager | grep 'Joined group' | grep -oE "generation [0-9]+|leader='[^']*'" | tail -n 2

# 시작 이후 ERROR 확인 (기대: 출력 없음)
journalctl -u connect --since '2 minutes ago' --no-pager | grep ' ERROR ' | cut -c1-200 | tail -n 3

# [kafka3에서만 진행]

# Connect 워커 재시작
systemctl restart connect

# 기동 대기
sleep 25

# 상태 확인 (기대: active)
systemctl is-active connect

# 세 워커의 REST 응답 확인 (기대: 세 줄 모두 version 4.4.0)
for ip in 10.10.56.111 10.10.56.112 10.10.56.113; do echo -n "$ip "; curl -s -m 5 http://$ip:8083/ | cut -c1-40; echo; done

# 워커 본체에 file 제공자가 적용됐는지 확인 (기대: 1)
journalctl -u connect --since '3 minutes ago' --no-pager | grep -c 'config.providers = \[file\]'

# 그룹 합류와 리더 확인 (기대: Joined group … leader='…' 한 줄)
journalctl -u connect --since '3 minutes ago' --no-pager | grep 'Joined group' | grep -oE "generation [0-9]+|leader='[^']*'" | tail -n 2
<- 기대: Joined group … leader='…' 한 줄
# 시작 이후 ERROR 확인
[root@kafka2 ~]# journalctl -u connect --since '2 minutes ago' --no-pager | grep ' ERROR ' | cut -c1-200 | tail -n 3
<- 기대: 출력 없음
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 비밀번호를 입력받아 인코딩한 접속 주소를 secrets 파일에 저장 (입력은 화면에 안 보임)
[root@kafkaN ~]# python3 -c 'import getpass,urllib.parse as u;p=getpass.getpass("MongoDB 비밀번호: ");print("mongodb.uri=mongodb://kafka_connect_mongodb:%s@mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin"%u.quote(p,safe=""))' > /opt/connect/config/secrets.properties
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 소유자·권한·크기 확인
[root@kafkaN ~]# stat -c '%U:%G %a %s bytes' /opt/connect/config/secrets.properties
# 줄 수 확인
[root@kafkaN ~]# wc -l < /opt/connect/config/secrets.properties
# '@' 개수 확인 (구분자)
[root@kafkaN ~]# grep -o '@' /opt/connect/config/secrets.properties | wc -l
# 인코딩된 '@'(%40) 개수 확인 (비밀번호 속 @)
[root@kafkaN ~]# grep -o '%40' /opt/connect/config/secrets.properties | wc -l
# 비밀번호 부분을 가려서 내용 확인
[root@kafkaN ~]# sed -E 's#(://[^:]+:)[^@]*@#\1****@#' /opt/connect/config/secrets.properties
```

**▸ 매핑 및 설정 방향 결정**

```bash
<- [ 아래 설정 여부 확인 ]
# 커낵터 구성
# mongo-live
# mongo-history
# mongo-events
# mongo-articles
# mongo-articles
# mongo-attractions
# places
# 공통설정
# 최신화 여부 확인
```

**▸ Connect 등록 및 상태 확인**

```bash
# [kafka1에서만 진행]
# 커넥터 설정 보관 폴더 만들기
[root@kafka1 ~]# mkdir -p /opt/connect/config/connectors
# mongo-live 설정 파일 작성 (비밀번호는 자리표시자뿐)
[root@kafka1 ~]# cat > /opt/connect/config/connectors/mongo-live.json <<'EOF'
> {
>   "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
>   "tasks.max": "3",
>   "topics": "city.semi",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.uri": "${file:/opt/connect/config/secrets.properties:mongodb.uri}",
>   "database": "seoul",
>   "collection": "live",
>   "document.id.strategy": "com.mongodb.kafka.connect.sink.processor.id.strategy.PartialValueStrategy",
>   "document.id.strategy.partial.value.projection.type": "AllowList",
>   "document.id.strategy.partial.value.projection.list": "area_cd",
>   "writemodel.strategy": "com.mongodb.kafka.connect.sink.writemodel.strategy.ReplaceOneBusinessKeyStrategy"
> }
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /opt/connect/config/connectors/mongo-live.json; wc -c -l /opt/connect/config/connectors/mongo-live.json
<- 기대: 528e30e1212b2d0801fdca1440125da3 / 778 bytes / 15줄
# JSON 문법 확인
[root@kafka1 ~]# python3 -m json.tool /opt/connect/config/connectors/mongo-live.json > /dev/null && echo ok
<- 기대: ok
# [kafka1에서만 진행]
# REST로 mongo-live 등록
[root@kafka1 ~]# curl -s -X PUT -H 'Content-Type: application/json' --data @/opt/connect/config/connectors/mongo-live.json http://10.10.56.111:8083/connectors/mongo-live/config | python3 -m json.tool
<- 기대: 설정이 그대로 출력되고 connection.uri는 ${file:...} 그대로
# 20초 대기
[root@kafka1 ~]# sleep 20
# 커넥터·태스크 상태 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/mongo-live/status | python3 -m json.tool
<- 기대: 커넥터 RUNNING, 태스크 3개 RUNNING, 워커가 서로 다름
# 읽은 위치·밀린 양 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mongo-live
<- 기대: 파티션 0~2 모두 LAG가 줄거나 0
# [kafka1에서만 진행]
# mongo-history 설정 파일 작성
[root@kafka1 ~]# cat > /opt/connect/config/connectors/mongo-history.json <<'EOF'
> {
>   "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
>   "tasks.max": "3",
>   "topics": "city.semi",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.uri": "${file:/opt/connect/config/secrets.properties:mongodb.uri}",
>   "database": "seoul",
>   "collection": "history",
>   "document.id.strategy": "com.mongodb.kafka.connect.sink.processor.id.strategy.BsonOidStrategy",
>   "writemodel.strategy": "com.mongodb.kafka.connect.sink.writemodel.strategy.InsertOneDefaultStrategy",
>   "transforms": "tsToDate",
>   "transforms.tsToDate.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
>   "transforms.tsToDate.field": "ts",
>   "transforms.tsToDate.target.type": "Timestamp",
>   "transforms.tsToDate.format": "yyyy-MM-dd'T'HH:mm:ssXXX"
> }
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /opt/connect/config/connectors/mongo-history.json; wc -c -l /opt/connect/config/connectors/mongo-history.json
<- 기대: d47aca31cdcc6c1f739aa3d0cf42da7b / 904 bytes / 18줄
# JSON 문법 확인
[root@kafka1 ~]# python3 -m json.tool /opt/connect/config/connectors/mongo-history.json > /dev/null && echo ok
<- 기대: ok
# [kafka1에서만 진행]
# REST로 mongo-history 등록
[root@kafka1 ~]# curl -s -X PUT -H 'Content-Type: application/json' --data @/opt/connect/config/connectors/mongo-history.json http://10.10.56.111:8083/connectors/mongo-history/config | python3 -m json.tool
<- 기대: 설정이 그대로 출력되고 connection.uri는 ${file:...} 그대로
# 30초 대기
[root@kafka1 ~]# sleep 30
# 커넥터·태스크 상태 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/mongo-history/status | python3 -m json.tool
<- 기대: 커넥터와 태스크 3개 RUNNING
# 읽은 위치·밀린 양 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mongo-history
<- 기대: 세 파티션의 CURRENT-OFFSET이 0에서 올라감
# mongo-live 진행 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mongo-live
<- 기대: LAG가 줄어 0에 가까워짐
# [kafka1에서만 진행]
# mongo-events 설정 파일 작성
[root@kafka1 ~]# cat > /opt/connect/config/connectors/mongo-events.json <<'EOF'
> {
>   "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
>   "tasks.max": "1",
>   "topics": "city.events",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.uri": "${file:/opt/connect/config/secrets.properties:mongodb.uri}",
>   "database": "seoul",
>   "collection": "events",
>   "document.id.strategy": "com.mongodb.kafka.connect.sink.processor.id.strategy.PartialValueStrategy",
>   "document.id.strategy.partial.value.projection.type": "AllowList",
>   "document.id.strategy.partial.value.projection.list": "event_id",
>   "writemodel.strategy": "com.mongodb.kafka.connect.sink.writemodel.strategy.ReplaceOneBusinessKeyStrategy"
> }
> EOF
# mongo-articles 설정 파일 작성
[root@kafka1 ~]# cat > /opt/connect/config/connectors/mongo-articles.json <<'EOF'
> {
>   "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
>   "tasks.max": "1",
>   "topics": "city.articles",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.uri": "${file:/opt/connect/config/secrets.properties:mongodb.uri}",
>   "database": "seoul",
>   "collection": "articles",
>   "document.id.strategy": "com.mongodb.kafka.connect.sink.processor.id.strategy.PartialValueStrategy",
>   "document.id.strategy.partial.value.projection.type": "AllowList",
>   "document.id.strategy.partial.value.projection.list": "kon_id",
>   "writemodel.strategy": "com.mongodb.kafka.connect.sink.writemodel.strategy.ReplaceOneBusinessKeyStrategy"
> }
> EOF
# mongo-attractions 설정 파일 작성
[root@kafka1 ~]# cat > /opt/connect/config/connectors/mongo-attractions.json <<'EOF'
> {
>   "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
>   "tasks.max": "1",
>   "topics": "city.attractions",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.uri": "${file:/opt/connect/config/secrets.properties:mongodb.uri}",
>   "database": "seoul",
>   "collection": "attractions",
>   "document.id.strategy": "com.mongodb.kafka.connect.sink.processor.id.strategy.PartialValueStrategy",
>   "document.id.strategy.partial.value.projection.type": "AllowList",
>   "document.id.strategy.partial.value.projection.list": "kon_id",
>   "writemodel.strategy": "com.mongodb.kafka.connect.sink.writemodel.strategy.ReplaceOneBusinessKeyStrategy"
> }
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# cd /opt/connect/config/connectors && md5sum mongo-events.json mongo-articles.json mongo-attractions.json && wc -c -l mongo-events.json mongo-articles.json mongo-attractions.json
<- 기대: events fb2e54df4bd3692cd1275dd2ee2ae4bd / 783 bytes / 15줄, articles 47ad16f30e9ccb62b536ee3fe1eeba1f / 785 bytes / 15줄, attractions 2422aeab9be5475805253284f92dbfc5 / 791 bytes / 15줄
# JSON 문법 확인
[root@kafka1 connectors]# for f in mongo-events mongo-articles mongo-attractions; do python3 -m json.tool /opt/connect/config/connectors/$f.json > /dev/null && echo ok; done
<- 기대: ok 세 번
# [kafka1에서만 진행]
# 세 커넥터를 차례로 등록
[root@kafka1 connectors]# for n in mongo-events mongo-articles mongo-attractions; do curl -s -X PUT -H 'Content-Type: application/json' --data @/opt/connect/config/connectors/$n.json http://10.10.56.111:8083/connectors/$n/config | python3 -c 'import sys,json; print(json.load(sys.stdin)["name"])'; done
<- 기대: 각각 {"name": ...} 응답이 이름만 확인되면 됨
# 20초 대기
[root@kafka1 connectors]# sleep 20
# 전체 커넥터 상태 한눈에 보기
[root@kafka1 connectors]# curl -s 'http://10.10.56.111:8083/connectors?expand=status' | python3 -c 'import sys,json; d=json.load(sys.stdin); [print(k, v["status"]["connector"]["state"], [t["state"] for t in v["status"]["tasks"]]) for k,v in d.items()]'
<- 기대: 5개 커넥터 모두 RUNNING, 태스크도 RUNNING
# mongo-events 읽은 위치 확인
[root@kafka1 connectors]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mongo-events
<- 기대: 파티션 0의 CURRENT-OFFSET이 LOG-END-OFFSET과 같거나 LAG 0
# mongo-history 진행 확인
[root@kafka1 connectors]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mongo-history
<- 기대: LAG가 줄어 0에 가까워짐
```

**▸ DB에서 결과 확인**

```bash
# [kafka1에서만 진행]
# 임시 점검 환경 만들기
[root@kafka1 connectors]# python3 -m venv /root/dbcheck-venv
# pymongo 설치
[root@kafka1 connectors]# /root/dbcheck-venv/bin/pip install -q pymongo
# 설치 확인
[root@kafka1 connectors]# /root/dbcheck-venv/bin/python -c 'import pymongo; print(pymongo.version)'
<- 기대: 4.x 버전 번호
# [kafka1에서만 진행]
# 점검 스크립트 작성
[root@kafka1 connectors]# cat > /root/check_mongo.py <<'EOF'
> import getpass
> import urllib.parse as u
> from datetime import datetime, timezone
> from pymongo import MongoClient
>
> pw = getpass.getpass("MongoDB 비밀번호: ")
> uri = ("mongodb://kafka_connect_mongodb:%s@mongodb1.cloud.com:27017,mongodb2.cloud.com:27018,"
>        "mongodb3.cloud.com:27019/?replicaSet=rs0&authSource=admin") % u.quote(pw, safe="")
> c = MongoClient(uri, tz_aware=True, serverSelectionTimeoutMS=8000)
> db = c["seoul"]
>
> print("컬렉션:", sorted(n for n in db.list_collection_names() if not n.startswith("system.")))
> for n in ["live", "history", "events", "articles", "attractions", "places"]:
>     print("%-11s 문서 수: %d" % (n, db[n].count_documents({})))
>
> # live
> live = {d["area_cd"]: d for d in db.live.find({}, {"area_cd": 1, "ts": 1})}
> types = {}
> for d in live.values():
>     k = type(d.get("ts")).__name__
>     types[k] = types.get(k, 0) + 1
> print("live 장소 수:", len(live), "/ ts 자료형:", types)
> d = db.live.find_one({"area_cd": "POI009"})
> print("live POI009 _id:", d and d["_id"], "/ ts:", d and d.get("ts"), "/ 필드:", d and sorted(d.keys()))
>
> # history
> print("history ts 자료형:", list(db.history.aggregate([{"$group": {"_id": {"$type": "$ts"}, "n": {"$sum": 1}}}])))
> r = list(db.history.aggregate([{"$group": {"_id": None, "min": {"$min": "$ts"}, "max": {"$max": "$ts"}}}]))
> print("history ts 범위:", r and (r[0]["min"], r[0]["max"]))
> mx = {x["_id"]: x["m"] for x in db.history.aggregate([{"$group": {"_id": "$area_cd", "m": {"$max": "$ts"}}}])}
> print("history 장소 수:", len(mx))
> dup = list(db.history.aggregate([{"$group": {"_id": {"a": "$area_cd", "t": "$ts"}, "n": {"$sum": 1}}},
>                                  {"$match": {"n": {"$gt": 1}}}, {"$count": "dup"}], allowDiskUse=True))
> print("history (area_cd, ts) 중복 쌍:", dup[0]["dup"] if dup else 0)
> h = db.history.find_one({"area_cd": "POI009"}, sort=[("ts", -1)])
> print("history POI009 최신 ts:", h and h["ts"], "/ 필드 수:", h and len(h))
>
>
> def to_dt(v):
>     if isinstance(v, str):
>         return datetime.fromisoformat(v)
>     return v or datetime.min.replace(tzinfo=timezone.utc)
>
>
> older = [cd for cd, x in live.items() if cd in mx and to_dt(x.get("ts")) < mx[cd]]
> print("live가 history 최신보다 옛 시각인 장소:", len(older), older[:5])
> print("history에만 있는 장소:", len(set(mx) - set(live)), "/ live에만 있는 장소:", len(set(live) - set(mx)))
>
> # events
> e = db.events.find_one()
> print("events 샘플 필드:", e and sorted(e.keys()))
> c.close()
> EOF
# md5·크기·줄 수 확인
[root@kafka1 connectors]# md5sum /root/check_mongo.py; wc -c -l /root/check_mongo.py
<- 기대: d9031f4136c763b5f1f8a18a925954fd / 2480 bytes / 52줄
# [kafka1에서만 진행]
# 점검 실행 (MongoDB 비밀번호 입력, 화면에 안 보임)
[root@kafka1 connectors]# /root/dbcheck-venv/bin/python /root/check_mongo.py
# [kafka1에서만 진행]
# 기존 설정 백업
[root@kafka1 connectors]# cp -p /opt/connect/config/connectors/mongo-live.json /opt/connect/config/connectors/mongo-live.json.v1
# 변환이 추가된 mongo-live 설정으로 교체
[root@kafka1 connectors]# cat > /opt/connect/config/connectors/mongo-live.json <<'EOF'
> {
>   "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
>   "tasks.max": "3",
>   "topics": "city.semi",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.uri": "${file:/opt/connect/config/secrets.properties:mongodb.uri}",
>   "database": "seoul",
>   "collection": "live",
>   "document.id.strategy": "com.mongodb.kafka.connect.sink.processor.id.strategy.PartialValueStrategy",
>   "document.id.strategy.partial.value.projection.type": "AllowList",
>   "document.id.strategy.partial.value.projection.list": "area_cd",
>   "writemodel.strategy": "com.mongodb.kafka.connect.sink.writemodel.strategy.ReplaceOneBusinessKeyStrategy",
>   "transforms": "tsToDate",
>   "transforms.tsToDate.type": "org.apache.kafka.connect.transforms.TimestampConverter$Value",
>   "transforms.tsToDate.field": "ts",
>   "transforms.tsToDate.target.type": "Timestamp",
>   "transforms.tsToDate.format": "yyyy-MM-dd'T'HH:mm:ssXXX"
> }
> EOF
# md5·크기·줄 수 확인
[root@kafka1 connectors]# md5sum /opt/connect/config/connectors/mongo-live.json; wc -c -l /opt/connect/config/connectors/mongo-live.json
<- 기대: 880096ce88d874f444ebd64bbd370c61 / 1047 bytes / 20줄
# JSON 문법 확인
[root@kafka1 connectors]# python3 -m json.tool /opt/connect/config/connectors/mongo-live.json > /dev/null && echo ok
<- 기대: ok
# [kafka1에서만 진행]
# 같은 이름으로 재등록
[root@kafka1 connectors]# curl -s -X PUT -H 'Content-Type: application/json' --data @/opt/connect/config/connectors/mongo-live.json http://10.10.56.111:8083/connectors/mongo-live/config | python3 -m json.tool
<- 기대: 설정 출력에 transforms 5줄이 보임
# 20초 대기
[root@kafka1 connectors]# sleep 20
# 전체 커넥터 상태 확인
[root@kafka1 connectors]# curl -s 'http://10.10.56.111:8083/connectors?expand=status' | python3 -c 'import sys,json; d=json.load(sys.stdin); [print(k, v["status"]["connector"]["state"], [t["state"] for t in v["status"]["tasks"]]) for k,v in sorted(d.items())]'
<- 기대: 5개 모두 RUNNING, 태스크도 RUNNING
```

### 2) MariaDB Sink

**▸ 비밀번호 secrets 파일 추가**

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 비밀번호를 입력받아 secrets 파일 끝에 한 줄 추가 (입력은 화면에 안 보임)
[root@kafkaN ~]# python3 -c 'import getpass;p=getpass.getpass("MariaDB 비밀번호: ");print("mariadb.password="+p.replace("\\","\\\\"))' >> /opt/connect/config/secrets.properties
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 소유자·권한·크기 확인
[root@kafkaN ~]# stat -c '%U:%G %a %s bytes' /opt/connect/config/secrets.properties
<- 기대: connect:connect 600
# 줄 수 확인
[root@kafkaN ~]# wc -l < /opt/connect/config/secrets.properties
<- 기대: 2
# 항목 이름만 확인
[root@kafkaN ~]# cut -d= -f1 /opt/connect/config/secrets.properties
<- 기대: mongodb.uri 와 mariadb.password 두 줄
```

**▸ 워커 설정 및 재시작**

```bash
> 해당없음
```

**▸ Connect 설정파일 등록 및 확인**

```bash
# [kafka1에서만 진행]
# mariadb-structured 설정 파일 작성 (비밀번호는 자리표시자뿐)
[root@kafka1 ~]# cat > /opt/connect/config/connectors/mariadb-structured.json <<'EOF'
> {
>   "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
>   "tasks.max": "3",
>   "topics": "city.structured",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "true",
>   "connection.url": "jdbc:mariadb://10.10.0.221:3306/seoul",
>   "connection.user": "kafka_connect_mariadb1",
>   "connection.password": "${file:/opt/connect/config/secrets.properties:mariadb.password}",
>   "dialect.name": "MySqlDatabaseDialect",
>   "db.timezone": "Asia/Seoul",
>   "table.name.format": "city_structured",
>   "insert.mode": "upsert",
>   "pk.mode": "record_value",
>   "pk.fields": "area_cd,ts",
>   "auto.create": "true",
>   "auto.evolve": "true"
> }
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /opt/connect/config/connectors/mariadb-structured.json; wc -c -l /opt/connect/config/connectors/mariadb-structured.json
<- 기대: a44e5b367ca6ace484e9c3fdddcd2d37 / 757 bytes / 19줄
# JSON 문법 확인
[root@kafka1 ~]# python3 -m json.tool /opt/connect/config/connectors/mariadb-structured.json > /dev/null && echo ok
<- 기대: ok
# [kafka1에서만 진행]
# REST로 등록
[root@kafka1 ~]# curl -s -X PUT -H 'Content-Type: application/json' --data @/opt/connect/config/connectors/mariadb-structured.json http://10.10.56.111:8083/connectors/mariadb-structured/config | python3 -m json.tool
<- 기대: 설정이 출력되고 connection.password는 ${file:...} 그대로
# 30초 대기
[root@kafka1 ~]# sleep 30
# 커넥터·태스크 상태 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/mariadb-structured/status | python3 -m json.tool
<- 기대: 커넥터와 태스크 3개 RUNNING, 워커가 서로 다름
# 읽은 위치·밀린 양 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mariadb-structured
<- 기대: CURRENT-OFFSET이 0에서 올라가고 LAG가 줄어듦
# [kafka1에서만 진행]
# 10초 대기
[root@kafka1 ~]# sleep 10
# 커넥터·태스크 상태와 오류 첫 700자 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/mariadb-structured/status | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["connector"]["state"]); [print(t["id"], t["state"], t.get("trace","")[:700]) for t in d["tasks"]]'
<- 기대: RUNNING 4줄, 오류 내용 없음
# 읽은 위치·밀린 양 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-mariadb-structured
<- 기대: CURRENT-OFFSET이 0에서 올라가고 LAG가 줄어듦
```

**▸ MariaDB 결과 확인**

```bash
# [kafka1에서만 진행]
# MariaDB 점검 스크립트 작성
[root@kafka1 ~]# cat > /root/check_mariadb.py <<'EOF'
> import getpass
>
> import pymysql
>
> pw = getpass.getpass("MariaDB 비밀번호: ")
> conn = pymysql.connect(host="10.10.0.221", port=3306, user="kafka_connect_mariadb1", password=pw,
>                        database="seoul", charset="utf8mb4")
> with conn.cursor() as cur:
>     def one(sql, *args):
>         cur.execute(sql, args)
>         return cur.fetchone()
>
>     print("칸 수:", one("SELECT COUNT(*) FROM information_schema.COLUMNS WHERE TABLE_SCHEMA='seoul' AND TABLE_NAME='city_structured'")[0])
>     n, areas, mn, mx = one("SELECT COUNT(*), COUNT(DISTINCT area_cd), MIN(ts), MAX(ts) FROM city_structured")
>     print("행 수:", n, "/ 장소 수:", areas)
>     print("ts 범위:", mn, "~", mx)
>     print("hour 칸과 HOUR(ts)가 다른 행:", one("SELECT COUNT(*) FROM city_structured WHERE `hour` <> HOUR(ts)")[0])
>     print("NULL 개수 (congest_lvl, temp, cmrcl_lvl):", one("SELECT SUM(congest_lvl IS NULL), SUM(temp IS NULL), SUM(cmrcl_lvl IS NULL) FROM city_structured"))
>     print("POI009 최신 행:", one("SELECT area_cd, area_nm, category, ts, congest_lvl, ppltn_min, ppltn_max, temp, cmrcl_lvl FROM city_structured WHERE area_cd='POI009' ORDER BY ts DESC LIMIT 1"))
> conn.close()
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /root/check_mariadb.py; wc -c -l /root/check_mariadb.py
<- 기대: 5309f34d96b1c1218d8f6bc94beb8b2c / 1185 bytes / 20줄
# [kafka1에서만 진행]
# MariaDB 결과 점검 (비밀번호 입력, 화면에 안 보임)
[root@kafka1 ~]# /root/dbcheck-venv/bin/python /root/check_mariadb.py
```

### 3) Elasticsearch Sink

**▸ 비밀번호 secrets 파일추가**

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 비밀번호를 입력받아 secrets 파일 끝에 한 줄 추가 (입력은 화면에 안 보임)
[root@kafkaN ~]# python3 -c 'import getpass;p=getpass.getpass("Elasticsearch 비밀번호: ");print("elasticsearch.password="+p.replace("\\","\\\\"))' >> /opt/connect/config/secrets.properties
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 소유자·권한·크기 확인
[root@kafkaN ~]# stat -c '%U:%G %a %s bytes' /opt/connect/config/secrets.properties
<- 기대: connect:connect 600
# 줄 수 확인
[root@kafkaN ~]# wc -l < /opt/connect/config/secrets.properties
<- 기대: 3
# 항목 이름만 확인
[root@kafkaN ~]# cut -d= -f1 /opt/connect/config/secrets.properties
<- 기대: mongodb.uri, mariadb.password, elasticsearch.password 세 줄
```

**▸ 워커 설정 및 재시작**

```bash
> 해당없음
```

**▸ Connect 등록 및 확인**

```bash
# [kafka1에서만 진행]
# ES 인덱스 생성 스크립트 작성
[root@kafka1 ~]# cat > /root/create_es_index.py <<'EOF'
> import base64
> import getpass
> import json
> import urllib.error
> import urllib.request
>
> URL = "http://10.10.0.221:9200"
> USER = "kafka_connect_elasticsearch"
> INDEX = "city.search"
>
> pw = getpass.getpass("Elasticsearch 비밀번호: ")
> AUTH = "Basic " + base64.b64encode(("%s:%s" % (USER, pw)).encode()).decode()
>
>
> def call(method, path, body=None):
>     data = json.dumps(body).encode() if body is not None else None
>     req = urllib.request.Request(URL + path, method=method, data=data,
>                                  headers={"Authorization": AUTH, "Content-Type": "application/json"})
>     try:
>         with urllib.request.urlopen(req, timeout=20) as r:
>             return r.status, json.loads(r.read() or b"{}")
>     except urllib.error.HTTPError as e:
>         raw = e.read()
>         try:
>             return e.code, json.loads(raw or b"{}")
>         except ValueError:
>             return e.code, {"raw": raw[:200].decode("utf-8", "replace")}
>
>
> BODY = {
>     "settings": {
>         "number_of_shards": 1,
>         "number_of_replicas": 0,
>         "analysis": {
>             "filter": {"name_edge": {"type": "edge_ngram", "min_gram": 1, "max_gram": 10}},
>             "analyzer": {"name_index": {"type": "custom", "tokenizer": "standard",
>                                         "filter": ["lowercase", "name_edge"]}},
>         },
>     },
>     "mappings": {"properties": {
>         "area_cd": {"type": "keyword"},
>         "area_nm": {"type": "text", "analyzer": "name_index", "search_analyzer": "standard",
>                     "fields": {"keyword": {"type": "keyword"}}},
>         "category": {"type": "keyword"},
>         "congest_lvl": {"type": "keyword"},
>         "congest_lvl_no": {"type": "integer"},
>         "ppltn_mid": {"type": "double"},
>         "ts": {"type": "date"},
>         "weekday": {"type": "integer"},
>         "hour": {"type": "integer"},
>         "location": {"type": "geo_point"},
>     }},
> }
>
> st, r = call("GET", "/")
> print("ES 접속:", st, "버전:", r.get("version", {}).get("number"), "클러스터:", r.get("cluster_name"))
> st, r = call("GET", "/" + INDEX)
> if st == 404:
>     st, r = call("PUT", "/" + INDEX, BODY)
>     print("인덱스 생성:", st, r if st != 200 else "acknowledged=%s" % r.get("acknowledged"))
> else:
>     print("인덱스가 이미 있음:", st)
> st, r = call("GET", "/%s/_mapping" % INDEX)
> props = (r.get(INDEX, {}).get("mappings", {}).get("properties", {})) if st == 200 else {}
> print("매핑 확인:", st, {k: v.get("type") for k, v in props.items()})
> st, r = call("POST", "/%s/_search" % INDEX, {"size": 0})
> print("읽기(read) 권한 시험:", st, "문서 수:", (r.get("hits", {}).get("total", {}) or {}).get("value") if st == 200 else r)
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /root/create_es_index.py; wc -c -l /root/create_es_index.py
<- 기대: 564d4c55d9e1797416dbf45c7b0a677d / 2668 bytes / 67줄
# [kafka1에서만 진행]
# ES 인덱스 생성과 권한 확인 (비밀번호 입력, 화면에 안 보임)
[root@kafka1 ~]# /root/dbcheck-venv/bin/python /root/create_es_index.py
# [kafka1에서만 진행]
# es-search 설정 파일 작성 (비밀번호는 자리표시자뿐)
[root@kafka1 ~]# cat > /opt/connect/config/connectors/es-search.json <<'EOF'
> {
>   "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
>   "tasks.max": "3",
>   "topics": "city.search",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.url": "http://10.10.0.221:9200",
>   "connection.username": "kafka_connect_elasticsearch",
>   "connection.password": "${file:/opt/connect/config/secrets.properties:elasticsearch.password}",
>   "key.ignore": "false",
>   "schema.ignore": "true"
> }
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /opt/connect/config/connectors/es-search.json; wc -c -l /opt/connect/config/connectors/es-search.json
<- 기대: 55bfa0fc22a709262e177720939fb48c / 575 bytes / 13줄
# JSON 문법 확인
[root@kafka1 ~]# python3 -m json.tool /opt/connect/config/connectors/es-search.json > /dev/null && echo ok
<- 기대: ok
# [kafka1에서만 진행]
# REST로 등록
[root@kafka1 ~]# curl -s -X PUT -H 'Content-Type: application/json' --data @/opt/connect/config/connectors/es-search.json http://10.10.56.111:8083/connectors/es-search/config | python3 -m json.tool
<- 기대: 설정이 출력되고 connection.password는 ${file:...} 그대로
# 40초 대기
[root@kafka1 ~]# sleep 40
# 커넥터·태스크 상태와 오류 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/es-search/status | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["connector"]["state"]); [print(t["id"], t["state"], [l[:300] for l in t.get("trace","").splitlines() if not l.lstrip().startswith("at ")][:4]) for t in d["tasks"]]'
<- 기대: RUNNING 4줄, 오류 내용 없음
# 읽은 위치·밀린 양 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-es-search
<- 기대: CURRENT-OFFSET이 0에서 올라가고 LAG가 줄어듦
# [kafka1에서만 진행]
# 7용 헤더로 조회 (비밀번호 입력, 화면에 안 보임). 가설이 맞으면 400과 '버전 7 불가' 메시지
[root@kafka1 ~]# curl -s -u kafka_connect_elasticsearch -H 'Accept: application/vnd.elasticsearch+json; compatible-with=7' -w '\nHTTP %{http_code}\n' http://10.10.0.221:9200/city.search | cut -c1-400
# [kafka1에서만 진행]
# 8용 헤더로 조회 (비밀번호 입력, 화면에 안 보임). 정상이면 200과 인덱스 정보
[root@kafka1 ~]# curl -s -u kafka_connect_elasticsearch -H 'Accept: application/vnd.elasticsearch+json; compatible-with=8' -w '\nHTTP %{http_code}\n' http://10.10.0.221:9200/city.search | cut -c1-400
```

**▸ Elasticsearch 결과 확인**

```bash
# [kafka1에서만 진행]
# ES 점검 스크립트 작성
[root@kafka1 ~]# cat > /root/check_es.py <<'EOF'
> import base64
> import getpass
> import json
> import urllib.error
> import urllib.request
>
> URL = "http://10.10.0.221:9200"
> USER = "kafka_connect_elasticsearch"
> INDEX = "city.search"
>
> pw = getpass.getpass("Elasticsearch 비밀번호: ")
> AUTH = "Basic " + base64.b64encode(("%s:%s" % (USER, pw)).encode()).decode()
>
>
> def call(method, path, body=None):
>     data = json.dumps(body).encode() if body is not None else None
>     req = urllib.request.Request(URL + path, method=method, data=data,
>                                  headers={"Authorization": AUTH, "Content-Type": "application/json"})
>     try:
>         with urllib.request.urlopen(req, timeout=20) as r:
>             return r.status, json.loads(r.read() or b"{}")
>     except urllib.error.HTTPError as e:
>         raw = e.read()
>         try:
>             return e.code, json.loads(raw or b"{}")
>         except ValueError:
>             return e.code, {"raw": raw[:200].decode("utf-8", "replace")}
>
>
> st, r = call("GET", "/%s/_count" % INDEX)
> print("문서 수:", st, r.get("count"))
> st, r = call("POST", "/%s/_search" % INDEX, {"size": 0, "aggs": {
>     "areas": {"cardinality": {"field": "area_cd"}},
>     "ts_min": {"min": {"field": "ts"}}, "ts_max": {"max": {"field": "ts"}}}})
> a = r.get("aggregations", {})
> print("장소 수:", a.get("areas", {}).get("value"), "/ ts 범위:",
>       a.get("ts_min", {}).get("value_as_string"), "~", a.get("ts_max", {}).get("value_as_string"))
> st, r = call("GET", "/%s/_doc/POI009" % INDEX)
> print("POI009 (_id로 조회):", st, r.get("found"), r.get("_source"))
> st, r = call("POST", "/%s/_search" % INDEX, {"size": 8, "_source": ["area_cd", "area_nm"],
>                                               "query": {"match": {"area_nm": "강남"}}})
> print("'강남' 이름 검색:", st, [h["_source"]["area_nm"] for h in r.get("hits", {}).get("hits", [])])
> st, r = call("POST", "/%s/_search" % INDEX, {"size": 10, "_source": ["area_nm"], "query": {"bool": {"filter": {
>     "geo_distance": {"distance": "1km", "location": {"lat": 37.570931, "lon": 126.977186}}}}}})
> print("광화문 1km 안:", st, [h["_source"]["area_nm"] for h in r.get("hits", {}).get("hits", [])])
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /root/check_es.py; wc -c -l /root/check_es.py
<- 기대: 09cdbc43ccff6129395572362d98d49c / 2136 bytes / 45줄
# [kafka1에서만 진행]
# ES 결과 점검 (비밀번호 입력, 화면에 안 보임)
[root@kafka1 ~]# /root/dbcheck-venv/bin/python /root/check_es.py
```

### 4) Task 재배치 장애 테스트

**▸ 배치 기록 및 정지 및 재배치 관찰**

```bash
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# 커넥터·태스크별 상태와 담당 워커, 워커별 태스크 수 출력
[root@kafka1 ~]# curl -s 'http://10.10.56.111:8083/connectors?expand=status' | python3 -c "
> import sys, json, collections
> d = json.load(sys.stdin)
> c = collections.Counter()
> for n, v in sorted(d.items()):
>     s = v['status']
>     print(n, 'connector', s['connector']['state'], s['connector']['worker_id'])
>     for t in s['tasks']:
>         print(n, 'task', t['id'], t['state'], t['worker_id'])
>         c[t['worker_id']] += 1
> print('워커별 태스크 수:', dict(c))
> "
# [kafka3에서만 진행]
# 정지 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# Connect 정상 정지 (최대 120초 걸릴 수 있음)
[root@kafka1 ~]# systemctl stop connect
# 정지 확인
[root@kafka1 ~]# systemctl is-active connect
<- inactive 이어야 함
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# 커넥터·태스크별 상태와 담당 워커, 워커별 태스크 수 출력
[root@kafka1 ~]# curl -s 'http://10.10.56.111:8083/connectors?expand=status' | python3 -c "
> import sys, json, collections
> d = json.load(sys.stdin)
> c = collections.Counter()
> for n, v in sorted(d.items()):
>     s = v['status']
>     print(n, 'connector', s['connector']['state'], s['connector']['worker_id'])
>     for t in s['tasks']:
>         print(n, 'task', t['id'], t['state'], t['worker_id'])
>         c[t['worker_id']] += 1
> print('워커별 태스크 수:', dict(c))
> "
```

**▸ 복귀 확인**

```bash
# [kafka3에서만 진행]
# 시작 시각 기록
[root@kafka3 ~]# date '+%H:%M:%S'
# Connect 시작
[root@kafka3 ~]# systemctl start connect
# 상태 확인
[root@kafka3 ~]# systemctl is-active connect
<- active 이어야 함
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# 커넥터·태스크별 상태와 담당 워커, 워커별 태스크 수 출력
[root@kafka1 ~]# curl -s 'http://10.10.56.111:8083/connectors?expand=status' | python3 -c "
> import sys, json, collections
> d = json.load(sys.stdin)
> c = collections.Counter()
> for n, v in sorted(d.items()):
>     s = v['status']
>     print(n, 'connector', s['connector']['state'], s['connector']['worker_id'])
>     for t in s['tasks']:
>         print(n, 'task', t['id'], t['state'], t['worker_id'])
>         c[t['worker_id']] += 1
> print('워커별 태스크 수:', dict(c))
> "
```

**▸ 자동 재시작 확인**

```bash
# [kafka3에서만 진행]
# 종료 시각 기록
[root@kafka3 ~]# date '+%H:%M:%S'
# 현재 Connect 프로세스 번호 확인
[root@kafka3 ~]# systemctl show -p MainPID --value connect
# 강제 종료 (프로세스 번호를 자동으로 사용)
[root@kafka3 ~]# kill -9 "$(systemctl show -p MainPID --value connect)"
# systemd 재시작을 기다림
[root@kafka3 ~]# sleep 10
# 상태 확인
[root@kafka3 ~]# systemctl is-active connect
<- active 이어야 함
# 새 프로세스 번호와 재시작 횟수 (MainPID가 위 번호와 달라야 함)
[root@kafka3 ~]# systemctl show -p MainPID -p NRestarts connect
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# 커넥터·태스크별 상태와 담당 워커, 워커별 태스크 수 출력
[root@kafka1 ~]# curl -s 'http://10.10.56.111:8083/connectors?expand=status' | python3 -c "
> import sys, json, collections
> d = json.load(sys.stdin)
> c = collections.Counter()
> for n, v in sorted(d.items()):
>     s = v['status']
>     print(n, 'connector', s['connector']['state'], s['connector']['worker_id'])
>     for t in s['tasks']:
>         print(n, 'task', t['id'], t['state'], t['worker_id'])
>         c[t['worker_id']] += 1
> print('워커별 태스크 수:', dict(c))
> "
```

## 15. Click Stream(Kafka → Elasticsearch)

### 1) 토픽 생성 및 확인

```bash
# [kafka1에서만 진행]
# 비교 기준: 기존 citydata.raw 토픽 설정 확인 (읽기만 함)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic citydata.raw
# click.raw 생성 (파티션 3, 복제 3, 보관 7일 = 604800000ms)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --create --topic click.raw --partitions 3 --replication-factor 3 --config retention.ms=604800000
# 생성 결과 확인
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --describe --topic click.raw
```

### 2) 시험 메세지 송수신 확인

```bash
# [kafka1에서만 진행]
# 시험 이벤트 3건 전송 (키|값 형식, 키 s-test1 두 건 + s-test2 한 건)
[root@kafka1 ~]# printf '%s\n' 's-test1|{"event_id":"test-0001","session_id":"s-test1","event_type":"click_area","ts":"2026-11-25T00:25:00+09:00","area_cd":"POI009","page":"map","device":"desktop"}' 's-test1|{"event_id":"test-0002","session_id":"s-test1","event_type":"view_area","ts":"2026-11-25T00:25:05+09:00","area_cd":"POI009","page":"detail","device":"desktop"}' 's-test2|{"event_id":"test-0003","session_id":"s-test2","event_type":"search","ts":"2026-11-25T00:25:10+09:00","keyword":"강남","page":"map","device":"mobile"}' | /opt/kafka_2.13-4.4.0/bin/kafka-console-producer.sh --bootstrap-server 10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092 --topic click.raw --property parse.key=true --property key.separator='|' --producer-property acks=all --producer-property compression.type=lz4
# 처음부터 읽어서 파티션·키·값 확인 (경고 줄은 grep으로 걸러냄)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic click.raw --from-beginning --max-messages 3 --timeout-ms 10000 --property print.partition=true --property print.key=true 2>&1 | grep 'test-'
```

### 3) Elasticsearch index 및 권한 확인

```bash
# [kafka1에서만 진행]
# 비밀 파일에서 비밀번호를 읽어 변수에 저장 (화면에 출력하지 않음)
[root@kafka1 ~]# ESPW=$(grep '^elasticsearch.password=' /opt/connect/config/secrets.properties | cut -d= -f2-)
# 커넥터 계정이 click.events에 필요한 권한을 갖는지 확인
[root@kafka1 ~]# curl -s -u "kafka_connect_elasticsearch:$ESPW" -H "Content-Type: application/json" -X POST "http://10.10.0.221:9200/_security/user/_has_privileges?pretty" -d '{"index":[{"names":["click.events"],"privileges":["create_index","write","view_index_metadata","auto_configure"]}]}'
# 비밀번호 변수 삭제
> unset ESPW
# [kafka1에서만 진행]
# 비밀 파일에서 비밀번호를 읽어 변수에 저장 (화면에 출력하지 않음)
[root@kafka1 ~]# ESPW=$(grep '^elasticsearch.password=' /opt/connect/config/secrets.properties | cut -d= -f2-)
# 인덱스 click.events의 필드 매핑 확인
[root@kafka1 ~]# curl -s -u "kafka_connect_elasticsearch:$ESPW" "http://10.10.0.221:9200/click.events/_mapping?pretty"
# 인덱스 설정(샤드·복제) 확인
[root@kafka1 ~]# curl -s -u "kafka_connect_elasticsearch:$ESPW" "http://10.10.0.221:9200/click.events/_settings?pretty&filter_path=*.settings.index.number_of_shards,*.settings.index.number_of_replicas"
# 비밀번호 변수 삭제
> unset ESPW
```

### 4) Connect 설정 등록 및 확인

```bash
# [kafka1에서만 진행]
# 기존 es-search 커넥터 설정 파일 내용 확인 (비밀번호 값은 없고 참조만 있음)
[root@kafka1 ~]# cat /opt/connect/config/connectors/es-search.json
# [kafka1에서만 진행]
# es-click 커넥터 설정 파일 작성 (es-search와 같은 형태 + 문서 ID·인덱스 이름 변환)
[root@kafka1 ~]# cat > /opt/connect/config/connectors/es-click.json <<'EOF'
> {
>   "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
>   "tasks.max": "3",
>   "topics": "click.raw",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.url": "http://10.10.0.221:9200",
>   "connection.username": "kafka_connect_elasticsearch",
>   "connection.password": "${file:/opt/connect/config/secrets.properties:elasticsearch.password}",
>   "key.ignore": "false",
>   "schema.ignore": "true",
>   "transforms": "idKey,idField,route",
>   "transforms.idKey.type": "org.apache.kafka.connect.transforms.ValueToKey",
>   "transforms.idKey.fields": "event_id",
>   "transforms.idField.type": "org.apache.kafka.connect.transforms.ExtractField$Key",
>   "transforms.idField.field": "event_id",
>   "transforms.route.type": "org.apache.kafka.connect.transforms.RegexRouter",
>   "transforms.route.regex": "click\\.raw",
>   "transforms.route.replacement": "click.events"
> }
> EOF
# JSON 문법 확인 (오류가 없으면 내용이 그대로 출력됨)
[root@kafka1 ~]# python3 -m json.tool /opt/connect/config/connectors/es-click.json > /dev/null && echo "JSON OK"
# 파일 소유자·권한을 es-search.json과 비교
[root@kafka1 ~]# ls -l /opt/connect/config/connectors/es-search.json /opt/connect/config/connectors/es-click.json
# 커넥터 등록 (REST)
[root@kafka1 ~]# curl -s -X PUT -H "Content-Type: application/json" --data @/opt/connect/config/connectors/es-click.json http://10.10.56.111:8083/connectors/es-click/config | python3 -m json.tool | head -5
# 태스크가 뜰 때까지 대기
[root@kafka1 ~]# sleep 15
# 커넥터와 태스크 상태 확인
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/es-click/status | python3 -m json.tool
# 소비 그룹 위치 확인 (LAG 0이면 토픽의 메시지를 다 처리한 것)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-es-click
# [kafka1에서만 진행]
# 이 커넥터(16.0.1)에 토픽→인덱스 이름 매핑 설정이 있는지 확인 (이름이 출력되면 있음)
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connector-plugins/io.confluent.connect.elasticsearch.ElasticsearchSinkConnector/config | python3 -c 'import sys,json; print([c["name"] for c in json.load(sys.stdin) if "external" in c["name"]])'
# es-click 설정 파일 다시 작성 (route 변환 제거, 이름 매핑 설정 추가)
[root@kafka1 ~]# cat > /opt/connect/config/connectors/es-click.json <<'EOF'
> {
>   "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
>   "tasks.max": "3",
>   "topics": "click.raw",
>   "topic.to.external.resource.mapping": "click.raw:click.events",
>   "key.converter": "org.apache.kafka.connect.storage.StringConverter",
>   "value.converter": "org.apache.kafka.connect.json.JsonConverter",
>   "value.converter.schemas.enable": "false",
>   "connection.url": "http://10.10.0.221:9200",
>   "connection.username": "kafka_connect_elasticsearch",
>   "connection.password": "${file:/opt/connect/config/secrets.properties:elasticsearch.password}",
>   "key.ignore": "false",
>   "schema.ignore": "true",
>   "transforms": "idKey,idField",
>   "transforms.idKey.type": "org.apache.kafka.connect.transforms.ValueToKey",
>   "transforms.idKey.fields": "event_id",
>   "transforms.idField.type": "org.apache.kafka.connect.transforms.ExtractField$Key",
>   "transforms.idField.field": "event_id"
> }
> EOF
# JSON 문법 확인
[root@kafka1 ~]# python3 -m json.tool /opt/connect/config/connectors/es-click.json > /dev/null && echo "JSON OK"
# 설정 갱신 (같은 이름으로 덮어쓰기)
[root@kafka1 ~]# curl -s -X PUT -H "Content-Type: application/json" --data @/opt/connect/config/connectors/es-click.json http://10.10.56.111:8083/connectors/es-click/config | python3 -m json.tool | head -3
# 커넥터와 태스크 전체 재시작
[root@kafka1 ~]# curl -s -X POST "http://10.10.56.111:8083/connectors/es-click/restart?includeTasks=true"
# 태스크가 뜰 때까지 대기
[root@kafka1 ~]# sleep 20
# 상태 요약 (커넥터 상태, 태스크 상태, 실패 시 원인 줄)
[root@kafka1 ~]# curl -s http://10.10.56.111:8083/connectors/es-click/status | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["connector"]["state"], [t["state"] for t in d["tasks"]]); [print(t["id"], [l for l in t["trace"].split("\n") if "Caused by" in l][:2]) for t in d["tasks"] if t["state"]=="FAILED"]'
# 소비 그룹 위치 확인 (LAG 0이면 처리 완료)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group connect-es-click
```

## 16. 종단 테스트

### 1) Backend producer 연동 확인

```bash
# [kafka1에서만 진행]
# 첫번째 확인
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# citydata.raw 파티션별 끝 위치 (토픽:파티션:끝위치)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw
# 파티션별 가장 최근 메시지의 시각과 키 (값은 길어서 출력하지 않음)
[root@kafka1 ~]# for p in 0 1 2; do end=$(/opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --partitions $p | cut -d: -f3); /opt/kafka_2.13-4.4.0/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --partition $p --offset $((end-1)) --max-messages 1 --timeout-ms 10000 --property print.timestamp=true --property print.key=true 2>/dev/null | grep CreateTime | awk -F'\t' -v p=$p '{split($1,a,":"); print "파티션", p, "최근 메시지:", strftime("%H:%M:%S", a[2]/1000), "키", $2}'; done
# [kafka1에서만 진행]
# 두번째 확인
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# citydata.raw 파티션별 끝 위치 (20:25:04 때: 0번 58690, 1번 61487, 2번 51772)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw
# 파티션별 최근 150건의 키를 모아 서로 다른 키 수와 POI121 초과 코드 출력
[root@kafka1 ~]# for p in 0 1 2; do end=$(/opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --partitions $p | cut -d: -f3); /opt/kafka_2.13-4.4.0/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --partition $p --offset $((end-150)) --max-messages 150 --timeout-ms 15000 --property print.key=true 2>/dev/null | grep -P '^POI\d+\t' | cut -f1; done | sort -u | awk '{n++; if ($1>"POI121") x=x" "$1} END{print "서로 다른 키:", n, "/ POI121 초과:", x}'
# 정제기 로그에서 경고 줄 확인
[root@kafka1 ~]# journalctl -u refiner --since "20:00" --no-pager | grep -i 'warn' | tail -n 5
```

### 2) consumer 확인

```bash
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# citydata.raw 최근 150건씩에서 POI001~POI121 중 안 들어온 코드 출력
[root@kafka1 ~]# for p in 0 1 2; do end=$(/opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --partitions $p | cut -d: -f3); /opt/kafka_2.13-4.4.0/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.raw --partition $p --offset $((end-150)) --max-messages 150 --timeout-ms 15000 --property print.key=true 2>/dev/null | grep -P '^POI\d+\t' | cut -f1; done | sort -u | awk '{s[$1]=1} END{for(i=1;i<=121;i++){k=sprintf("POI%03d",i); if(!(k in s)) m=m" "k} print "기준표 코드 중 안 들어온 것:", m}'
# city.search 파티션별 최근 150건에서 신규 코드(POI122~POI131) 메시지 4개 샘플
[root@kafka1 ~]# for p in 0 1 2; do end=$(/opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic city.search --partitions $p | cut -d: -f3); /opt/kafka_2.13-4.4.0/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic city.search --partition $p --offset $((end-150)) --max-messages 150 --timeout-ms 15000 --property print.key=true 2>/dev/null | grep -P '^POI1(2[2-9]|3\d)\t'; done | sort -u -k1,1 | head -n 4
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# 정제기 그룹의 읽기 지연 (모든 LAG이 0이거나 작아야 함)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null | awk '{print $2,$3,$6}' | grep -E 'TOPIC|citydata.raw'
# 토픽별 끝 위치 합계
[root@kafka1 ~]# for t in citydata.raw city.structured city.semi city.search citydata.dlq; do echo -n "$t: "; /opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic $t | awk -F: '{s+=$3} END{print s}'; done
<- 주기마다 raw·structured·semi·search는 같은 만큼 늘고 dlq는 그대로여야 함
# [kafka1에서만 진행]
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# DLQ의 시작 위치 (남아 있는 가장 오래된 메시지 번호)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.dlq --time -2
# DLQ의 끝 위치 (20:33:51 때: 139926)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.dlq
# DLQ가 kafka1 디스크에서 차지하는 크기
[root@kafka1 ~]# du -sh /var/lib/kafka/data/citydata.dlq-0
# DLQ 마지막 3건의 시각, 오류, 키
> end=$(/opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.dlq --partitions 0 | cut -d: -f3); /opt/kafka_2.13-4.4.0/bin/kafka-console-consumer.sh --bootstrap-server 10.10.56.111:9092 --topic citydata.dlq --partition 0 --offset $((end-3)) --max-messages 3 --timeout-ms 10000 --property print.timestamp=true 2>/dev/null | grep CreateTime | awk -F'\t' '{split($1,a,":"); t=strftime("%m-%d %H:%M:%S", a[2]/1000); e=""; k=""; if (match($2, /"error": *"[^"]*"/)) e=substr($2, RSTART, RLENGTH); if (match($2, /"key": *"[^"]*"/)) k=substr($2, RSTART, RLENGTH); print t, e, k}'
# [kafka1에서만 진행]
# 두번째 확인
# 현재 시각 기록
[root@kafka1 ~]# date '+%H:%M:%S'
# 정제기 그룹의 읽기 지연 (모든 LAG이 0이거나 작아야 함)
[root@kafka1 ~]# /opt/kafka_2.13-4.4.0/bin/kafka-consumer-groups.sh --bootstrap-server 10.10.56.111:9092 --describe --group refiner 2>/dev/null | awk '{print $2,$3,$6}' | grep -E 'TOPIC|citydata.raw'
# 토픽별 끝 위치 합계 (20:33:51 때: raw 172070, structured·semi·search 172788, dlq 139926)
[root@kafka1 ~]# for t in citydata.raw city.structured city.semi city.search citydata.dlq; do echo -n "$t: "; /opt/kafka_2.13-4.4.0/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic $t | awk -F: '{s+=$3} END{print s}'; done
```

### 3) 각 DB별 도착 확인

```bash
# [kafka1에서만 진행]
# 임시 파이썬 환경 생성
[root@kafka1 ~]# python3 -m venv /root/dbcheck-venv
# MariaDB·MongoDB 접속 라이브러리 설치
[root@kafka1 ~]# /root/dbcheck-venv/bin/pip install -q pymongo pymysql
# 점검 스크립트 작성
[root@kafka1 ~]# cat > /root/check_arrival.py <<'EOF'
> import base64
> import datetime
> import json
> import urllib.request
>
> import pymongo
> import pymysql
>
> secrets = {}
> for line in open("/opt/connect/config/secrets.properties", encoding="utf-8"):
>     line = line.rstrip("\n")
>     if "=" in line:
>         k, v = line.split("=", 1)
>         secrets[k] = v
>
> print("지금(서버 시각):", datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
>
> db = pymysql.connect(host="10.10.0.221", port=3306, user="kafka_connect_mariadb1",
>                      password=secrets["mariadb.password"], database="seoul", connect_timeout=10)
> cur = db.cursor()
> cur.execute("SELECT COUNT(*), COUNT(DISTINCT area_cd), MIN(ts), MAX(ts) FROM city_structured")
> print("MariaDB city_structured (행, 장소, 최소 ts, 최대 ts):", cur.fetchone())
> cur.execute("SELECT ts, COUNT(*) FROM city_structured GROUP BY ts ORDER BY ts DESC LIMIT 3")
> print("MariaDB 최근 ts별 행 수:", cur.fetchall())
> db.close()
>
> kst = datetime.timedelta(hours=9)
> m = pymongo.MongoClient(secrets["mongodb.uri"], serverSelectionTimeoutMS=10000).seoul
>
>
> def newest(col):
>     d = col.find_one(sort=[("ts", -1)], projection={"ts": 1, "_id": 0})
>     return d["ts"] + kst if d else None
>
>
> print("MongoDB live (문서, 장소, 최대 ts 한국시각):", m.live.count_documents({}),
>       len(m.live.distinct("area_cd")), newest(m.live))
> print("MongoDB history (문서, 최대 ts 한국시각):", m.history.count_documents({}), newest(m.history))
>
> auth = "Basic " + base64.b64encode(("kafka_connect_elasticsearch:%s" % secrets["elasticsearch.password"]).encode()).decode()
> body = json.dumps({"size": 0, "track_total_hits": True, "aggs": {
>     "areas": {"cardinality": {"field": "area_cd"}}, "ts_max": {"max": {"field": "ts"}}}}).encode()
> req = urllib.request.Request("http://10.10.0.221:9200/city.search/_search", data=body, method="POST",
>                              headers={"Authorization": auth, "Content-Type": "application/json"})
> r = json.loads(urllib.request.urlopen(req, timeout=20).read())
> print("ES city.search (문서, 장소, 최대 ts):", r["hits"]["total"]["value"],
>       r["aggregations"]["areas"]["value"], r["aggregations"]["ts_max"].get("value_as_string"))
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /root/check_arrival.py; wc -c -l /root/check_arrival.py
<- 기대: bbeb12ffa15d3883a2879d08b84f0aa8 / 2165 bytes / 47줄
# 도착 점검 실행 (root 로 실행해야 secrets 파일을 읽음)
[root@kafka1 ~]# /root/dbcheck-venv/bin/python /root/check_arrival.py
# [kafka1에서만 진행]
# Redis 점검 스크립트 작성
[root@kafka1 ~]# cat > /root/check_redis.py <<'EOF'
> import json
>
> import redis
>
> cfg = {}
> for line in open("/etc/sysconfig/consumer-redis", encoding="utf-8"):
>     line = line.rstrip("\n")
>     if "=" in line and not line.lstrip().startswith("#"):
>         k, v = line.split("=", 1)
>         cfg[k.strip()] = v.strip()
>
> r = redis.Redis(host=cfg["REDIS_HOST"], port=int(cfg["REDIS_PORT"]), db=int(cfg.get("REDIS_DB", "0")),
>                 username=cfg["REDIS_USERNAME"], password=cfg["REDIS_PASSWORD"],
>                 decode_responses=True, socket_timeout=10)
> prefix = cfg.get("REDIS_KEY_PREFIX", "latest:")
> keys = sorted(r.scan_iter(match=prefix + "*", count=500))
> print("%s* 키 수: %d" % (prefix, len(keys)))
> tss, ttls = [], []
> for k in keys:
>     ttls.append(r.ttl(k))
>     try:
>         t = json.loads(r.get(k)).get("ts")
>         if t:
>             tss.append(t)
>     except (ValueError, TypeError, AttributeError):
>         pass
> print("ts 범위:", min(tss), "~", max(tss))
> print("TTL 범위(초):", min(ttls), "~", max(ttls))
> print("POI009:", (r.get(prefix + "POI009") or "")[:300])
> EOF
# md5·크기·줄 수 확인
[root@kafka1 ~]# md5sum /root/check_redis.py; wc -c -l /root/check_redis.py
<- 기대: 86878b83e6696831d7a12e8e5e52ab3c / 1028 bytes / 29줄
# Redis 점검 실행 (root 로 실행해야 설정 파일을 읽음, 11장에서 설치한 라이브러리 사용)
[root@kafka1 ~]# /opt/consumer/venv/bin/python /root/check_redis.py
```

### 4) 지연 시간 확인

```bash
# [kafka1에서만 진행]
# 토픽별로 파티션 끝 60개를 읽어 POI009 의 최근 2건에서 Kafka 기록 시각과 값 속 시각을 비교
[root@kafka1 ~]# B=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092; K=/opt/kafka_2.13-4.4.0/bin
[root@kafka1 ~]# for T in citydata.raw city.structured; do
[root@kafka1 ~]# echo "== $T"
[root@kafka1 ~]# for p in 0 1 2; do
>     end=$($K/kafka-get-offsets.sh --bootstrap-server $B --topic $T --partitions $p | awk -F: '{print $3}')
>     $K/kafka-console-consumer.sh --bootstrap-server $B --topic $T --partition $p --offset $((end-60)) --max-messages 60 --timeout-ms 10000 --property print.timestamp=true --property print.key=true 2>/dev/null
[root@kafka1 ~]# done | grep -aP '\tPOI009\t' | tail -2 | while IFS=$'\t' read -r t k v; do
>     ms=${t#CreateTime:}
[root@kafka1 ~]# echo "Kafka기록 $(date -d @$((ms/1000)) '+%H:%M:%S') | collected_at $(grep -oP '"collected_at":"\K[^"]+' <<<"$v") | ts $(grep -oP '"ts":"\K[^"]+' <<<"$v")"
[root@kafka1 ~]# done
[root@kafka1 ~]# done
# [kafka1에서만 진행]
# citydata.raw 의 POI009 최근 2건에서 collected_at 과 Kafka 기록 시각을 비교 (콜론 뒤 공백 허용)
[root@kafka1 ~]# B=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092; K=/opt/kafka_2.13-4.4.0/bin
[root@kafka1 ~]# for p in 0 1 2; do
>   end=$($K/kafka-get-offsets.sh --bootstrap-server $B --topic citydata.raw --partitions $p | awk -F: '{print $3}')
>   $K/kafka-console-consumer.sh --bootstrap-server $B --topic citydata.raw --partition $p --offset $((end-60)) --max-messages 60 --timeout-ms 10000 --property print.timestamp=true --property print.key=true 2>/dev/null
[root@kafka1 ~]# done | grep -aP '\tPOI009\t' | tail -2 | while IFS=$'\t' read -r t k v; do
[root@kafka1 ~]# echo "Kafka기록 $(date -d @$((${t#CreateTime:}/1000)) '+%H:%M:%S') | collected_at $(grep -oP '"collected_at"\s*:\s*"\K[^"]+' <<<"$v")"
[root@kafka1 ~]# done
```

## 17. 마무리

### 1) 메모리 재확인

```bash
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 메모리·Swap 현황 (available 이 핵심)
[root@kafkaN ~]# free -h
# 메모리를 많이 쓰는 프로세스 상위 5개 (RSS MB, PID, 명령 앞부분)
[root@kafkaN ~]# ps -eo rss=,pid=,args= --sort=-rss | head -5 | awk '{printf "%6d MB  pid %s  %s %s %s\n", $1/1024, $2, substr($3,1,30), substr($4,1,20), substr($5,1,20)}'
# Swap 에 올라간 양이 큰 프로세스
[root@kafkaN ~]# grep -H VmSwap /proc/[0-9]*/status 2>/dev/null | awk '$2>0' | sort -k2 -n -r | head -3
<- Swap 사용이 있을 때 원인 확인용
# Connect 로그 파일 크기
[root@kafkaN ~]# ls -lh /var/log/connect/connect.log
# 디스크 사용률 (루트·데이터)
[root@kafkaN ~]# df -h | grep -vE 'tmpfs|devtmpfs'
```

### 2) compact 확인

```bash
# [kafka1에서만 진행]
# 토픽별로 끝 위치 합과, 처음부터 실제로 읽히는 메시지 수·키 수를 비교 (압축되면 읽히는 수가 훨씬 적음)
[root@kafka1 ~]# B=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092; K=/opt/kafka_2.13-4.4.0/bin
[root@kafka1 ~]# for T in city.latest city.places; do
[root@kafka1 ~]# echo "== $T"
# 끝 위치(지금까지 쓰인 총 건수) 합
>   $K/kafka-get-offsets.sh --bootstrap-server $B --topic $T | awk -F: '{n+=$3} END{print "끝 위치 합 " n}'
# 처음부터 읽어 실제 남은 메시지 수와 서로 다른 키 수 (최대 30초)
>   $K/kafka-console-consumer.sh --bootstrap-server $B --topic $T --from-beginning --timeout-ms 30000 --property print.key=true 2>/dev/null | grep -aP '^POI\d{3}\t' | cut -f1 | sort | uniq -c | awk '{n+=$1;k++} END{print "읽힌 메시지 " n ", 서로 다른 키 " k}'
[root@kafka1 ~]# done
```

### 3) 테스트 메시지 정리

```bash
# [kafka1에서만 진행]
[root@kafka1 ~]# B=10.10.56.111:9092,10.10.56.112:9092,10.10.56.113:9092; K=/opt/kafka_2.13-4.4.0/bin
# city.latest 에서 값이 비어 있는(삭제 표시) 키 확인
[root@kafka1 ~]# echo "== city.latest 삭제 표시 키"
> $K/kafka-console-consumer.sh --bootstrap-server $B --topic city.latest --from-beginning --timeout-ms 30000 --property print.key=true 2>/dev/null | grep -aP '^POI\d{3}\tnull$' | sort | uniq -c
# city.latest 의 키 중 city.places(121곳 기준표)에 없는 키 확인
> $K/kafka-console-consumer.sh --bootstrap-server $B --topic city.latest --from-beginning --timeout-ms 30000 --property print.key=true 2>/dev/null | grep -aP '^POI\d{3}\t' | cut -f1 | sort -u > /tmp/k_latest
> $K/kafka-console-consumer.sh --bootstrap-server $B --topic city.places --from-beginning --timeout-ms 20000 --property print.key=true 2>/dev/null | grep -aP '^POI\d{3}\t' | cut -f1 | sort -u > /tmp/k_places
[root@kafka1 ~]# echo "== city.latest 에만 있는 키"; comm -23 /tmp/k_latest /tmp/k_places
[root@kafka1 ~]# rm -f /tmp/k_latest /tmp/k_places
# citydata.raw 각 파티션 맨 앞 5건이 정상 형식(collected_at 포함)인지 확인
[root@kafka1 ~]# echo "== citydata.raw 맨 앞 메시지 (정상=collected_at 있음)"
[root@kafka1 ~]# for p in 0 1 2; do
>   $K/kafka-console-consumer.sh --bootstrap-server $B --topic citydata.raw --partition $p --offset earliest --max-messages 5 --timeout-ms 10000 --property print.key=true 2>/dev/null | grep -aP '^POI\d{3}\t' | awk -F'\t' -v p=$p '{print "파티션" p, $1, ($2 ~ /collected_at/) ? "정상" : "시험형식"}'
[root@kafka1 ~]# done
# [kafka1 / kafka2 / kafka3 각각에서 진행]
# 임시 다운로드 폴더가 남았는지 확인
[root@kafkaN ~]# ls -ld /tmp/kafka-dl; du -sh /tmp/kafka-dl 2>/dev/null
<- 없으면 오류 메시지가 정상
```

