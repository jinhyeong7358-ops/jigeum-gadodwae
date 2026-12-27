# NAT Server

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- PC2 안의 저장소 서버(MongoDB 3 · MariaDB 2 · Redis · Elasticsearch · Kibana)를 PC1 에서 쓸 수 있게 해 주는 창구입니다.
- PC1 은 10.10.0.221 의 포트로 접속하고, NAT 서버가 PC2 내부 서버로 넘겨 줍니다(DNAT).

```bash
[natserver 10.10.0.221 / 10.10.56.200]
  27017 · 27018 · 27019 → MongoDB .101 · .102 · .103
  3306 → MariaDB Master .104    3307 → MariaDB Slave .105:3306
  6379 → Redis .106   9200 → Elasticsearch .111   5601 → Kibana .112
```

| 서버 | IP | 비고 |
|---|---|---|
| natserver | 10.10.0.221 / 10.10.56.200 | enp0s3 (external) · enp0s8 (internal) |

## 1. NAT 서버 10.10.0.221

### 호스트명 설정

```bash
# NAT서버 (10.10.0.221)에서 실행
[root@natserver ~]# hostnamectl set-hostname natserver
```

### 1) 커널 IP 포워딩 영구 활성화 및 즉시 반영

```bash
# 리눅스 커널이 서로 다른 두 랜카드 간에 패킷을 전달할 수 있도록 설정 파일(/etc/sysctl.conf)에 영구 기록
[root@natserver ~]# echo "net.ipv4.ip_forward = 1" | tee -a /etc/sysctl.conf
# 방금 저장한 커널 설정을 서버 재부팅 없이 즉시 반영
[root@natserver ~]# sysctl -p
<- 출력 결과로 net.ipv4.ip_forward = 1 확인
```

### 2) 방화벽(firewalld) 실행 및 인터페이스별 구역(Zone) 분리

```bash
# 방화벽 서비스를 지금 즉시 실행(--now)하고 부팅 시 자동 실행(enable) 등록
[root@natserver ~]# systemctl enable --now firewalld
# 외부망 브리지 랜카드(enp0s3, 10.10.0.221)를 바깥쪽 문인 'external' 구역으로 지정
[root@natserver ~]# nmcli connection modify enp0s3 connection.zone external
# 내부 서버망 호스트 전용 랜카드(enp0s8, 10.10.56.200)를 안쪽 문인 'internal' 구역으로 지정
[root@natserver ~]# nmcli connection modify enp0s8 connection.zone internal
# 확인
[root@natserver ~]# nmcli connection show enp0s3 | grep zone
> (설정완료 시 출력)
> connection.zone:                        external
[root@natserver ~]# nmcli connection show enp0s8 | grep zone
> connection.zone:                        internal
```

### 3) 양방향 SNAT(Masquerade) 활성화 (외부 출구 + 내부 회신 경로 보장)

```bash
# [외부 구역 SNAT] 내부 DB VM들이 외부 인터넷으로 나갈 때 출발지 IP를 NAT 서버 외부 IP(10.10.0.221)로 변환
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-masquerade
# [내부 구역 SNAT] PC1에서 들어온 DB 요청의 출발지 IP를 NAT 서버 내부 IP(10.10.56.200)로 변환해 각 DB가 응답 패킷을 잃어버리지 않고 회신하도록 보장
[root@natserver ~]# firewall-cmd --permanent --zone=internal --add-masquerade
> Warning: ALREADY_ENABLED: masquerade
> success
```

### 4) DB별 포트포워딩(DNAT) 규칙 등록

```bash
# MongoDB Replica Set (Primary 27017, Secondary 27018 / 27019)
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=27017:proto=tcp:toaddr=10.10.56.101:toport=27017
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=27018:proto=tcp:toaddr=10.10.56.102:toport=27018
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=27019:proto=tcp:toaddr=10.10.56.103:toport=27019
# MariaDB Master (3306) & Slave (3307 -> 내부 3306)
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=3306:proto=tcp:toaddr=10.10.56.104:toport=3306
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=3307:proto=tcp:toaddr=10.10.56.105:toport=3306
# Redis (6379)
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=6379:proto=tcp:toaddr=10.10.56.106:toport=6379
# Elasticsearch (9200) & Kibana (5601)
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=9200:proto=tcp:toaddr=10.10.56.111:toport=9200
[root@natserver ~]# firewall-cmd --permanent --zone=external --add-forward-port=port=5601:proto=tcp:toaddr=10.10.56.112:toport=5601
```

### 5) internal -> external 방향 트래픽 통과 정책(Policy) 생성

```bash
# 'int-to-ext'라는 이름의 새로운 방화벽 구역 간 통과 정책을 영구 생성
[root@natserver ~]# firewall-cmd --permanent --new-policy=int-to-ext
# 트래픽이 들어오는 출발 구역(Ingress Zone)을 내부 서버망(internal, enp0s8)으로 지정
[root@natserver ~]# firewall-cmd --permanent --policy=int-to-ext --add-ingress-zone=internal
# 트래픽이 빠져나가는 도착 구역(Egress Zone)을 외부 브리지망(external, enp0s3)으로 지정
[root@natserver ~]# firewall-cmd --permanent --policy=int-to-ext --add-egress-zone=external
# 위 조건(internal -> external)으로 건너가는 패킷을 차단하지 않고 모두 통과(ACCEPT)하도록 설정
[root@natserver ~]# firewall-cmd --permanent --policy=int-to-ext --set-target=ACCEPT
```

### 6) 방화벽 반영 및 전체 규칙 확인

```bash
[root@natserver ~]# firewall-cmd --reload
[root@natserver ~]# firewall-cmd --zone=external --list-all
[root@natserver ~]# firewall-cmd --zone=internal --list-all
```

> 📷 원본 워크북 캡처: natserver 의 external 구역 : interfaces enp0s3, services ssh, forward · masquerade yes, forward-ports 8줄 (27017~27019 → .101~.103, 3306 → .104, 3307 → .105:3306, 6379 → .106, 9200 → .111, 5601 → .112)

> 📷 원본 워크북 캡처: natserver 의 internal 구역 : interfaces enp0s8, forward no, masquerade yes

### 7) 포트 연결 확인

```bash
# NAT 서버에서 실행
[root@natserver ~]# nc -zv -w 3 10.10.56.101 27017
<- MongoDB Primary
[root@natserver ~]# nc -zv -w 3 10.10.56.102 27018
<- MongoDB Secondary 1
[root@natserver ~]# nc -zv -w 3 10.10.56.103 27019
<- MongoDB Secondary 2
[root@natserver ~]# nc -zv -w 3 10.10.56.104 3306
<- MariaDB Master
[root@natserver ~]# nc -zv -w 3 10.10.56.105 3306
<- MariaDB Slave
[root@natserver ~]# nc -zv -w 3 10.10.56.106 6379
<- Redis
[root@natserver ~]# nc -zv -w 3 10.10.56.111 9200
<- Elasticsearch
[root@natserver ~]# nc -zv -w 3 10.10.56.112 5601
<- Kibana
# backend1 서버에서 실행
[root@natserver ~]# nc -zv -w 3 10.10.0.221 27017
<- MongoDB Primary
[root@natserver ~]# nc -zv -w 3 10.10.0.221 27018
<- MongoDB Secondary 1
[root@natserver ~]# nc -zv -w 3 10.10.0.221 27019
<- MongoDB Secondary 2
[root@natserver ~]# nc -zv -w 3 10.10.0.221 3306
<- MariaDB Master
[root@natserver ~]# nc -zv -w 3 10.10.0.221 3307
<- MariaDB Slave (외부 3307 -> 내부 3306)
[root@natserver ~]# nc -zv -w 3 10.10.0.221 6379
<- Redis
[root@natserver ~]# nc -zv -w 3 10.10.0.221 9200
<- Elasticsearch
[root@natserver ~]# nc -zv -w 3 10.10.0.221 5601
<- Kibana
```

