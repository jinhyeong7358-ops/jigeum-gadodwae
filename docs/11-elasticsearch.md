# Elasticsearch

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- 장소 이름 · 위치 검색(city.search)과 클릭 이벤트 집계(click.events)를 맡습니다.
- Elasticsearch 9.5.6 단일 노드, 한국어 분석기 nori, 쓰기 · 읽기 전용 계정 2개.

```bash
[elasticsearch 10.10.56.111:9200]  (클러스터 jigeum-cluster)
  인덱스 city.search (장소당 1건, geo_point)
  별칭 click.events → click.events-000001
```

| 서버 | IP | 비고 |
|---|---|---|
| elasticsearch | 10.10.56.111 | NAT 9200 |

## 1. 시스템 설정 (현재 상태 · hosts · 시간 · 방화벽 · 통신)

### 1) 현재 상태 · hostname 확인

```bash
# [elasticsearch(PC2 111)에서 진행]
# 작업 전 서버 상태부터 확인 (어느 서버인지, 자원이 충분한지)
[root@elasticsearch ~]# hostname
<- (기대: elasticsearch.cloud.com)
> uptime -p       # (기대: up 1 week ...)
[root@elasticsearch ~]# free -h
<- (기대: Mem total 3.6Gi / available 991Mi)
[root@elasticsearch ~]# df -h /
<- (기대: 60G 중 51G 남음 (17%))
<- getenforce      # (기대: Enforcing → SELinux 켠 채로 운영)
```

### 2) /etc/hosts 확인

```bash
# [elasticsearch(PC2 111)에서 진행]
# 서버 이름 → IP 주소록 / 팀 규칙 : 서버끼리는 이름이 아니라 IP 로 접속 (PC1·PC2 IP 가 겹쳐서 이름으로 묶으면 헷갈림)
[root@elasticsearch ~]# grep -v "^#" /etc/hosts | grep -v "^$"
# (기대: 127.0.0.1 localhost ... / ::1 localhost ... 기본 2줄만)
```

### 3) 시간 동기화 확인

```bash
# [elasticsearch(PC2 111)에서 진행]
# 설치·설정은 Monitoring 1장과 같은 명령 (chrony) → 여기서는 결과만 확인
[root@elasticsearch ~]# timedatectl | grep -E "Time zone|synchronized"
# (기대: Time zone: Asia/Seoul (KST, +0900) / System clock synchronized: yes)
```

### 4) 방화벽 확인

```bash
# [elasticsearch(PC2 111)에서 진행]
# 필요한 포트만 내부망(10.10.56.0/24)에서 허용
[root@elasticsearch ~]# firewall-cmd --get-active-zones
[root@elasticsearch ~]# firewall-cmd --list-rich-rules
# (기대: public (default) interfaces: enp0s8)
# (기대: 9200 · 9100 두 줄 → ES 와 node_exporter 포트만 허용)
```

### 5) 서버 간 통신 확인

```bash
# [monitoring(114)에서 진행]
# 관제 서버에서 natserver(10.10.0.221) 창구를 거쳐 이 서버까지 닿는지 (숫자 = HTTP 응답 코드, 000 이면 막힘)
[root@monitoring ~]# for p in 9111 9200; do echo -n "221:$p → "; curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.0.221:$p/; done
# (기대: 9111 → 200 = node_exporter 응답 / 9200 → 401 = ES 가 응답하고 로그인 요구 → 연결 정상)
```

## 2. Elasticsearch 설치 (PC2 111)

### 1) 설치 전 확인

```bash
# [elasticsearch(PC2 111)에서 진행]
# 접속 : MobaXterm → 10.10.0.221(natserver) → ssh root@10.10.56.111
[root@elasticsearch ~]# hostname
<- (기대: elasticsearch.cloud.com)
<- free -h         # (기대: 3.6Gi (ES 는 Java 라 메모리의 절반 정도를 자기 전용(힙)으로 자동 예약))
[root@elasticsearch ~]# df -h /
<- (기대: 60G 중 52G 남음)
[root@elasticsearch ~]# getenforce
<- (기대: Enforcing)
# 고른 방법 : 설치 = Elastic 공식 저장소 / 보안 = 비밀번호 유지 + HTTP 의 HTTPS 만 끄기 (팀원 연동 쉽게)
```

### 2) 저장소 등록 및 설치

```bash
# [elasticsearch(PC2 111)에서 진행]
# 정품 인증 키 등록
[root@elasticsearch ~]# rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
# 저장소 (enabled=0 : 평소엔 꺼 둠 → dnf update 때 몰래 버전업 방지, 설치할 때만 --enablerepo 로 열기)
[root@elasticsearch ~]# cat > /etc/yum.repos.d/elasticsearch.repo <<'EOF'
> [elasticsearch]
> name=Elasticsearch repository for 9.x packages
> baseurl=https://artifacts.elastic.co/packages/9.x/yum
> gpgcheck=1
> gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
> enabled=0
> autorefresh=1
> type=rpm-md
> EOF
# 설치 가능한 9.5 버전 확인 → elasticsearch.x86_64 9.5.6-1 (x86_64 = CPU 종류, 리눅스용 RPM)
[root@elasticsearch ~]# dnf --showduplicates --enablerepo=elasticsearch list elasticsearch | grep '9\.5\.'
# 버전 고정 설치 (801M)
[root@elasticsearch ~]# dnf -y install --enablerepo=elasticsearch elasticsearch-9.5.6
# 설치 끝에 Security autoconfiguration information
# → 보안 자동 설정 + elastic 관리자 비밀번호가 딱 한 번 표시됨 (직접 정하는 단계 없음) → 바로 저장
# → NOT starting on installation : 설치만 하고 아직 안 켬 (설정 먼저 고치고 켜기)
```

### 3) 설정 (HTTPS 끄기 · 이름)

```bash
# [elasticsearch(PC2 111)에서 진행]
# 자동 설정 확인 → xpack.security.http.ssl 아래 enabled: true (HTTPS 켜짐)
[root@elasticsearch ~]# grep -n -A3 '^xpack.security' /etc/elasticsearch/elasticsearch.yml
# 원본 백업
[root@elasticsearch ~]# cp /etc/elasticsearch/elasticsearch.yml /etc/elasticsearch/elasticsearch.yml.bak
# HTTP 의 HTTPS 만 끄기 (xpack.security.http.ssl: 다음 줄의 true → false)
[root@elasticsearch ~]# sed -i '/^xpack.security.http.ssl:/{n;s/enabled: true/enabled: false/}' /etc/elasticsearch/elasticsearch.yml
# 클러스터·노드 이름 (클러스터 이름은 접속에 안 쓰임, 화면 표시용 / 데이터 쌓이기 전에 정하기)
[root@elasticsearch ~]# sed -i 's/^#cluster.name:.*/cluster.name: jigeum-cluster/' /etc/elasticsearch/elasticsearch.yml
[root@elasticsearch ~]# sed -i 's/^#node.name:.*/node.name: elasticsearch/' /etc/elasticsearch/elasticsearch.yml
# 확인
[root@elasticsearch ~]# grep -n -E '^(cluster.name|node.name|xpack.security.enabled|http.host)' /etc/elasticsearch/elasticsearch.yml
[root@elasticsearch ~]# grep -n -A2 '^xpack.security.http.ssl' /etc/elasticsearch/elasticsearch.yml
# cluster.name jigeum-cluster / node.name elasticsearch / xpack.security.enabled true(비밀번호 유지)
# http.ssl enabled false(HTTPS 만 꺼짐) / transport.ssl true(노드끼리 암호화 유지) / http.host 0.0.0.0
```

### 4) 실행 + 트러블슈팅 (대장 이름 불일치)

```bash
# [elasticsearch(PC2 111)에서 진행]
[root@elasticsearch ~]# systemctl daemon-reload
<- systemctl enable --now elasticsearch      # 첫 실행은 1~2분 (Java 엔진 + 보안 초기화, 준비 완료 신호를 기다려서 멈춘 것처럼 보임)
# 증상 : 비밀번호를 정확히 넣어도 실패
[root@elasticsearch ~]# curl -u 'elastic:비밀번호' http://localhost:9200
# 401 unable to authenticate → 503 Cluster state has not been recovered yet,
# failed to promote the auto-configured elastic password hash
# 원인 : 2-3 에서 node.name 을 elasticsearch 로 바꿨는데 자동 설정의 대장 이름은 호스트 이름
[root@elasticsearch ~]# grep -n -A1 'cluster.initial_master_nodes' /etc/elasticsearch/elasticsearch.yml
# 109:cluster.initial_master_nodes: ["elasticsearch.cloud.com"]
# → 대장(마스터) 후보를 못 찾아 클러스터가 안 만들어짐 → 자동 비밀번호 등록도 실패
# 조치 : 대장 이름을 노드 이름과 맞추기 (^ = # 주석 줄 74번은 안 건드림)
[root@elasticsearch ~]# sed -i 's/^cluster.initial_master_nodes:.*/cluster.initial_master_nodes: ["elasticsearch"]/' /etc/elasticsearch/elasticsearch.yml
[root@elasticsearch ~]# grep -n '^cluster.initial_master_nodes' /etc/elasticsearch/elasticsearch.yml
[root@elasticsearch ~]# systemctl restart elasticsearch
# 확인
[root@elasticsearch ~]# curl -u 'elastic:비밀번호' http://localhost:9200
<- 특수문자 비밀번호는 작은따옴표로 감싸기 → * 가 파일 이름으로 해석되는 것 방지, 확인용으로만
# name elasticsearch / cluster_name jigeum-cluster / number 9.5.6 / You Know, for Search
```

### 5) 비밀번호 변경 + 방화벽

```bash
# [elasticsearch(PC2 111)에서 진행]
# 자동 생성 비밀번호(특수문자 많고 노출됨) → 팀 관리용으로 변경 (-i : 직접 입력, 안 붙이면 또 무작위)
# elastic = 기본 관리자 이름이라 이름은 바꿀 수 없음
[root@elasticsearch ~]# /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -i
[root@elasticsearch ~]# curl -u elastic http://localhost:9200
<- (기대: 새 비밀번호로 You Know, for Search)
# 점검 : SELinux 차단 0 / 방화벽 열린 포트 없음 / ES 켠 뒤 메모리 2.9Gi 사용(힙 예약, 정상) · Swap 거의 0
[root@elasticsearch ~]# ausearch -m avc -ts recent 2>/dev/null | grep -c denied
[root@elasticsearch ~]# firewall-cmd --list-ports
[root@elasticsearch ~]# free -h
# 9200 은 PC2 내부망(10.10.56.0/24)에서만 → 비밀번호 + 방화벽 두 겹 (natserver 경유 PC1 접속도 출발지가 내부망)
[root@elasticsearch ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.0/24" port port="9200" protocol="tcp" accept'
[root@elasticsearch ~]# firewall-cmd --reload
[root@elasticsearch ~]# firewall-cmd --list-rich-rules
# [Kibana 112 에서] 다른 서버에서도 접속되는지 → You Know, for Search
[root@elasticsearch ~]# curl -u elastic http://10.10.56.111:9200
```

## 3. node_exporter 설치 (ES 111 · Kibana 112)

### 1) 설치 + 방화벽 (두 서버 동일)

```bash
# [elasticsearch(111) · kibana(112) 각각에서 진행]
# Monitoring 3-1 과 같은 명령 + PC2 는 9100 을 내부망에서만 허용
# (Prometheus 는 PC1 에 있으므로 PC2 수집은 natserver 포트 포워딩 후 등록 → 팀 협의)
[root@elasticsearch · kibana ~]# hostname
[root@elasticsearch · kibana ~]# ausearch -m avc -ts recent 2>/dev/null | grep -c denied
<- (기대: 0)
[root@elasticsearch · kibana ~]# cd /tmp
[root@elasticsearch · kibana tmp]# VER=1.9.1
[root@elasticsearch · kibana tmp]# curl -LO https://github.com/prometheus/node_exporter/releases/download/v${VER}/node_exporter-${VER}.linux-amd64.tar.gz
[root@elasticsearch · kibana tmp]# tar xzf node_exporter-${VER}.linux-amd64.tar.gz
[root@elasticsearch · kibana tmp]# cp node_exporter-${VER}.linux-amd64/node_exporter /usr/local/bin/
[root@elasticsearch · kibana tmp]# id node_exporter || useradd -rs /bin/false node_exporter
<- (기대: no such user → 계정 생성 (정상))
[root@elasticsearch · kibana tmp]# cat > /etc/systemd/system/node_exporter.service <<'EOF'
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
[root@elasticsearch · kibana tmp]# systemctl daemon-reload
[root@elasticsearch · kibana tmp]# systemctl enable --now node_exporter
[root@elasticsearch · kibana tmp]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.0/24" port port="9100" protocol="tcp" accept'
[root@elasticsearch · kibana tmp]# firewall-cmd --reload
[root@elasticsearch · kibana tmp]# curl -s localhost:9100/metrics | head -2
<- (기대: # HELP go_gc_duration_seconds ... → 성공 (Kibana · ES 둘 다))
```

## 4. 한국어 분석기 nori 설치 (ES · PC2 111)

### 1) 설치 + 재시작

```bash
# [elasticsearch(PC2 111)에서 진행]
# nori = 한국어 형태소 분석기 → "날씨가" 를 "날씨 + 가" 로 나눠야 검색·단어 빈도 분석 가능 (9번 기사)
# 접속 : 114 → natserver → ssh root@10.10.56.111
[root@elasticsearch ~]# curl -sI https://artifacts.elastic.co | head -1
<- (기대: HTTP/2 302 → 인터넷 됨 → 온라인 설치)
[root@elasticsearch ~]# /usr/share/elasticsearch/bin/elasticsearch-plugin install --batch analysis-nori
<- ES 와 같은 9.5.6 자동
[root@elasticsearch ~]# /usr/share/elasticsearch/bin/elasticsearch-plugin list
<- (기대: analysis-nori)
<- systemctl restart elasticsearch                            # 플러그인은 시작할 때만 읽음
```

### 2) 확인 + 트러블슈팅 (https 오류)

```bash
# [elasticsearch(PC2 111)에서 진행]
# 증상 : curl -k -u elastic "https://localhost:9200/..." → (35) TLS ... wrong version number
# 원인 : 2-3 에서 HTTP 암호화를 껐음 → 9200 은 http 로 말함
[root@elasticsearch ~]# grep -A3 -E "^xpack.security.(http|transport).ssl" /etc/elasticsearch/elasticsearch.yml
[root@elasticsearch ~]# curl -u elastic "http://localhost:9200/_cat/plugins?v"
<- (기대: analysis-nori 9.5.6)
# 자르기만 (tokenizer)
[root@elasticsearch ~]# curl -u elastic -X POST "http://localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' \
-d '{"tokenizer":"nori_tokenizer","text":"오늘 서울 날씨가 좋아서 축제에 사람이 많다"}'
# 오늘 / 서울 / 날씨 / 가 / 좋 / 아서 / 축제 / 에 / 사람 / 이 / 많 / 다
# 자르고 불필요한 품사 버리기 (analyzer) → 실제로 쓸 방식
[root@elasticsearch ~]# curl -s -u elastic -X POST "http://localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' \
-d '{"analyzer":"nori","text":"오늘 서울 날씨가 좋아서 축제에 사람이 많다"}' | grep '"token"'
# 서울 / 날씨 / 좋 / 축제 / 사람 / 많 → 조사(가·에·이) · 어미(아서·다) · 부사(오늘) 제거
# 품사 확인 (왜 빠졌나)
[root@elasticsearch ~]# curl -s -u elastic -X POST "http://localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' \
-d '{"tokenizer":"nori_tokenizer","text":"오늘 서울 날씨가 좋아서","explain":true}' | grep -E '"token"|"leftPOS"'
# 오늘 MAG(부사) / 서울 NNP(고유명사) / 날씨 NNG(일반명사) / 가 JKS(조사) / 좋 VA(형용사) / 아서 EC(어미)
# 9번 기사 분석 : NNG + NNP 만 남기기 (NNB 의존명사 것·수 는 버림)
```

## 5. 전용 계정 2개 (ES 쓰기 · 읽기) + 권한 시험

### 1) 인덱스 이름 확인 (Kafka 토픽)

```bash
# [monitoring(114)에서 진행]
# 권한은 "어떤 인덱스에" 를 정해야 함 → Kafka 에 실제 있는 토픽 확인 (114 에서, PC1 kafka1 = 10.10.56.111)
[root@monitoring ~]# curl -s http://10.10.56.111:8083/connectors; echo
<- (기대: [] → Kafka Connect 는 떠 있지만 커넥터 0개)
[root@monitoring ~]# ssh root@10.10.56.111 '/opt/kafka/bin/kafka-topics.sh --bootstrap-server 10.10.56.111:9092 --list'
# citydata.raw · citydata.dlq · city.structured · city.semi · city.search · city.latest · city.events · connect-*
[root@monitoring ~]# ssh root@10.10.56.111 '/opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic "city.*"'
# 토픽:파티션:메시지수 → citydata.raw 3 · city.latest 4 · city.search 0 (ES 로 갈 데이터 아직 없음)
# 인덱스 이름 : city.search* + city.events* (Kafka 토픽 이름과 동일)
```

### 2) 역할(role) + 사용자(user) 생성

```bash
# [elasticsearch(PC2 111)에서 진행]
# 역할 = 열쇠의 권한표 / 사용자 = 실제 열쇠 (ES 111 에서)
[root@elasticsearch ~]# curl -u elastic -X PUT "http://localhost:9200/_security/role/kafka_connect_writer" -H 'Content-Type: application/json' -d '{
  "cluster": ["monitor"],
  "indices": [{ "names": ["city.search*", "city.events*"],
                "privileges": ["create_index", "write", "view_index_metadata"] }]
}'
[root@elasticsearch ~]# curl -u elastic -X PUT "http://localhost:9200/_security/role/backend_reader" -H 'Content-Type: application/json' -d '{"indices":[{"names":["city.search*","city.events*"],"privileges":["read","view_index_metadata"]}]}'; echo
[root@elasticsearch ~]# curl -u elastic "http://localhost:9200/_security/role/backend_reader?pretty"
<- 결과가 안 보이면 조회로 확인
# 비밀번호는 화면·기록에 안 남게 변수로 (팀 공통 비밀번호, 노션에 적지 않음)
[root@elasticsearch ~]# read -s -p "writer 비밀번호: " WPW; echo
[root@elasticsearch ~]# read -s -p "reader 비밀번호: " RPW; echo
[root@elasticsearch ~]# curl -u elastic -X POST "http://localhost:9200/_security/user/kafka_connect_writer" -H 'Content-Type: application/json' -d "{\"password\":\"$WPW\",\"roles\":[\"kafka_connect_writer\"],\"full_name\":\"Kafka Connect ES sink\"}"; echo
[root@elasticsearch ~]# curl -u elastic -X POST "http://localhost:9200/_security/user/backend_reader" -H 'Content-Type: application/json' -d "{\"password\":\"$RPW\",\"roles\":[\"backend_reader\"],\"full_name\":\"Backend search\"}"; echo
# {"created":true} 2번
```

### 3) 권한 시험 (되는 것 2 · 막혀야 하는 것 2)

```bash
# [elasticsearch(PC2 111)에서 진행]
[root@elasticsearch ~]# curl -s -u kafka_connect_writer:$WPW -X POST "http://localhost:9200/city.search-test/_doc" -H 'Content-Type: application/json' -d '{"place":"경복궁"}'; echo
# "result":"created" ✅
[root@elasticsearch ~]# curl -s -u kafka_connect_writer:$WPW -X POST "http://localhost:9200/other-test/_doc" -H 'Content-Type: application/json' -d '{"x":1}'; echo
# "status":403 ✅ (다른 인덱스는 만들 수조차 없음)
[root@elasticsearch ~]# sleep 1; curl -s -u backend_reader:$RPW "http://localhost:9200/city.search-test/_count"; echo
# {"count":1} ✅
[root@elasticsearch ~]# curl -s -u backend_reader:$RPW -X POST "http://localhost:9200/city.search-test/_doc" -H 'Content-Type: application/json' -d '{"x":1}'; echo
# "status":403 ✅ (reader 는 쓰기 불가)
[root@elasticsearch ~]# curl -u elastic -X DELETE "http://localhost:9200/city.search-test"; echo
> unset WPW RPW
# 403 메시지 읽는 법 : action [indices:data/write/index] is unauthorized ... granted by [create_doc,create,index,write,all]
# → 무엇이 막혔고 어떤 권한을 주면 풀리는지 ES 가 알려 줌
```

## 6. 복사본 0개 템플릿 (ES 단일 노드 green 유지)

### 1) 왜 필요한가 (기본값 확인)

```bash
# [elasticsearch(PC2 111)에서 진행]
# 5-3 결과의 "_shards":{"total":2,"successful":1} → 원본 1 + 복사본 1 을 만들려 했는데 원본만 저장
# ES 규칙 : 복사본은 원본과 다른 서버에만 둠 → 서버 1대라 둘 곳 없음 → 상태 yellow
<- 데이터는 정상
# 아무 설정 없이 만들면 복사본 1개가 자동으로 붙는지 확인
[root@elasticsearch ~]# curl -s -u elastic -X PUT "http://localhost:9200/replica-check"; echo
[root@elasticsearch ~]# curl -s -u elastic "http://localhost:9200/replica-check/_settings?pretty" | grep -E "shards|replicas"
# number_of_shards "1" / number_of_replicas "1" ← 명령 안 해도 자동
[root@elasticsearch ~]# curl -s -u elastic -X DELETE "http://localhost:9200/replica-check"; echo
# 상태 : green = 필요한 조각 전부 배치 / yellow = 복사본만 자리 없음 / red = 원본 일부 없음
```

### 2) 템플릿 등록 + 확인 (114 에서 natserver 창구 경유)

```bash
# [monitoring(114) → natserver 경유에서 진행]
# 114 → 10.10.0.221:9200 (natserver 포트 포워딩) → ES : 팀원 Kafka Connect 가 쓸 길과 같은 길로 확인
[root@monitoring ~]# read -s -p "elastic 비밀번호: " EPW; echo
[root@monitoring ~]# ES="http://10.10.0.221:9200"
[root@monitoring ~]# curl -s -u elastic:$EPW "$ES/_cluster/health?pretty" | grep -E '"status"|unassigned_shards"'   # green / 0
# city.* · article*(9번 기사용) 인덱스는 복사본 0개로 만들어지게 (* 전체는 ES 내장 템플릿과 겹칠 수 있어 피함)
[root@monitoring ~]# curl -s -u elastic:$EPW -X PUT "$ES/_index_template/team-single-node" -H 'Content-Type: application/json' \
-d '{"index_patterns":["city.*","article*"],"priority":10,"template":{"settings":{"number_of_replicas":0}}}'; echo
# {"acknowledged":true}
[root@monitoring ~]# curl -s -u elastic:$EPW -X PUT "$ES/city.test"; echo
[root@monitoring ~]# curl -s -u elastic:$EPW "$ES/city.test/_settings?pretty" | grep replicas     # (기대: "0")
[root@monitoring ~]# curl -s -u elastic:$EPW "$ES/_cluster/health?pretty" | grep '"status"'
<- (기대: green)
[root@monitoring ~]# curl -s -u elastic:$EPW -X DELETE "$ES/city.test"; echo
> unset EPW
# ES 는 검색용 사본 → 원본은 MongoDB·MariaDB, 날아가면 Kafka Connect 로 재적재 (스냅샷 백업은 개선점)
```

## 7. city.search 좌표 템플릿 (geo_point · date · keyword)

### 1) 템플릿 만들기 + 미리 보기

```bash
# [monitoring(114) → natserver 경유에서 진행]
# 지도(Kibana Maps)에 찍으려면 location 이 숫자 2개가 아니라 "좌표(geo_point)" 형식으로 저장돼야 함
# 데이터가 들어오기 전에 만들어야 적용됨
[root@monitoring ~]# curl -u elastic -s "http://10.10.0.221:9200/_cat/indices/city*?v"
<- 확인 : city 인덱스 0개
# 6번 템플릿(복사본 0개 · nori) 내용은 그대로 + city.search 에만 3칸 추가
# priority 20 : 6번(priority 10)보다 우선 적용
[root@monitoring ~]# curl -u elastic -s -X PUT "http://10.10.0.221:9200/_index_template/city-search?pretty" \
-H 'Content-Type: application/json' -d '{
  "index_patterns": ["city.search*"],
  "priority": 20,
  "template": {
    "settings": { "number_of_replicas": 0 },
    "mappings": {
      "dynamic_templates": [
        { "strings_as_nori": {
            "match_mapping_type": "string",
            "mapping": { "type": "text", "analyzer": "nori",
                         "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } } } } }
      ],
      "properties": {
        "location": { "type": "geo_point" },
        "ts":       { "type": "date", "format": "strict_date_optional_time||yyyy-MM-dd HH:mm:ss||epoch_millis" },
        "area_cd":  { "type": "keyword" }
      }
    }
  }
}'
# "acknowledged" : true
# ts 는 형식을 몰라서 ISO · "2026-11-24 16:00:00" · 숫자(ms) 3가지 모두 받게 함
# 실제 인덱스를 안 만들고 "만들면 이렇게 됨" 미리 보기
[root@monitoring ~]# curl -u elastic -s -X POST "http://10.10.0.221:9200/_index_template/_simulate_index/city.search?pretty"
# replicas 0 / location geo_point / ts date / area_cd keyword / strings_as_nori 있음
# overlapping : team-single-node → 정상 (priority 높은 city-search 가 적용된다는 안내)
```

### 2) 데이터 들어온 뒤 확인

```bash
# [monitoring(114) → natserver 경유에서 진행]
# 템플릿에 적어 둔 칸은 데이터에 없어도 매핑에 보임 → 실제로 값이 있는지 세기
[root@monitoring ~]# for f in location ts area_cd; do
[root@monitoring ~]# echo -n "$f: "
[root@monitoring ~]# curl -u elastic -s "http://10.10.0.221:9200/city.search/_count" -H 'Content-Type: application/json' \
-d "{\"query\":{\"exists\":{\"field\":\"$f\"}}}" | grep -o '"count":[0-9]*'
[root@monitoring ~]# done
# 셋 다 121 → 데이터 칸 이름이 템플릿과 정확히 맞음
<- 0 이 나오면 칸 이름이 다른 것
```

## 8. Kafka Connect → ES 적재 확인 (es-search · es-click)

### 1) 토픽 증가량 + 커넥터 상태

```bash
# [monitoring(114)에서 진행]
# ES 는 Kafka Connect ES Sink(방식 A)로 적재 → 코드 없이 "토픽 → 인덱스" 설정만 (Connect 는 kafka 서버에서 동작)
# 계정은 5번(전용 계정)에서 만든 kafka_connect_writer 사용
# ① 원본(citydata.raw)이 늘어날 때 ES 로 갈 토픽(city.search)도 같이 늘어나는지
[root@monitoring ~]# ssh root@10.10.56.111 '/opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server 10.10.56.111:9092 --topic "citydata.raw|city.search"'
# city.search:0~2 / citydata.raw:0~2 → 파티션별 메시지 수, 둘 다 꾸준히 늘면 정제 → 적재 흐름 정상
# ② 커넥터 상태 (커넥터 1줄 + 태스크 여러 줄)
[root@monitoring ~]# curl -s "http://10.10.56.111:8083/connectors?expand=status" | python3 -m json.tool | grep -E '"name"|"state"'
# es-search · es-click (ES 로 가는 것) + mongo-* · mariadb-structured 모두 RUNNING
# FAILED 가 하나라도 있으면 그 태스크만 재시작 (Elasticsearch 10번 참고)
```

## 9. 클릭 이벤트 click.events 수집 확인 + 집계

### 1) 건수 + 시간대·종류·장소·세션 집계

```bash
# [monitoring(114) → natserver 경유에서 진행]
# 사용자가 화면에서 누른 기록(POST /api/events) → Kafka → es-click → ES click.events
[root@monitoring ~]# curl -u elastic -s "http://10.10.0.221:9200/click.events/_count?pretty" | grep count
# size=0 : 문서 본문은 안 받고 집계 결과만
[root@monitoring ~]# curl -u elastic -s "http://10.10.0.221:9200/click.events/_search?size=0&pretty" -H 'Content-Type: application/json' -d '{
 "aggs": {
  "시간대별": { "date_histogram": { "field": "ts", "fixed_interval": "1h", "time_zone": "+09:00" } },
  "이벤트종류": { "terms": { "field": "event_type" } },
  "장소top10": { "terms": { "field": "area_cd", "size": 10 } },
  "세션수": { "cardinality": { "field": "session_id" } }
 }}'
# 결과 확인 : 시간대별 합 = _count 와 같아야 함 (다르면 ts 가 비어 있는 문서가 있다는 뜻)
# 11/26 18:06 이후 프론트에서 클릭 전송이 멈춤 → Grafana 패널은 Monitoring 19번 "명소 조회 수" 로 대체
```

## 10. 장애 RTO/RPO 실측 (Elasticsearch)

### 1) 시나리오 · 결과

```bash
# [monitoring(114) · elasticsearch(PC2 111)에서 진행]
# RTO = 복구까지 걸린 시간 / RPO = 잃어버린 데이터 양
# 구성 : ES 1대 · 복제본 0개 · Restart=no (자동 재시작 없음)
# 전후 비교 기준 : 문서 수(city.search 121 · click.events) + Kafka LAG(아직 안 들어간 메시지 수)
[root@monitoring ~]# curl -u elastic -s "http://10.10.0.221:9200/_cluster/health?pretty" | grep status
<- (기대: green 될 때까지 시각 기록)
# [시나리오 1] 정상 종료 : systemctl stop elasticsearch → 30초 → systemctl start
# green 28초 / 손실 0 (LAG 0)
# Connect es-search task-2 FAILED 19:35:20 → 수동 재시작 19:42:08
[root@monitoring ~]# curl -s -X POST http://10.10.56.111:8083/connectors/es-search/tasks/2/restart
# [시나리오 2] 비정상 종료 : ES 자바 프로세스 kill -9 → systemd failed → 수동 start
# green 26초 (19:46:50) / 손실 0 (LAG 0)
# task 3개 모두 FAILED 19:45:13~25 → 수동 재시작 19:53:31
[root@monitoring ~]# curl -s -X POST "http://10.10.56.111:8083/connectors/es-search/restart?includeTasks=true&onlyFailed=true"
# Connect 실패 원인 : ES 기동 중 인증 준비 전 접속 → security_exception → 6회 재시도를 몇 초 만에 소진
# 결론 : ES 자체는 30초면 복구, 데이터 손실 0 → 하지만 데이터 흐름은 Connect 수동 재시작까지 약 7분 = 실제 RTO
# 개선 : ① Connect 재시도 늘리기(max.retries · retry.backoff.ms) ② ES Restart=on-failure ③ ES 다운 알림 → Monitoring 22번 ServiceDown 으로 해결
```

