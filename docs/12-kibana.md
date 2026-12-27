# Kibana

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- Elasticsearch 데이터를 지도 · 대시보드로 보여 주는 서버입니다.
- 대시보드 「서울 명소 실시간 혼잡도」.

```bash
[kibana 10.10.56.112:5601] → Elasticsearch 10.10.56.111:9200 (서비스 토큰)
```

| 서버 | IP | 비고 |
|---|---|---|
| kibana | 10.10.56.112 | NAT 5601 |

## 1. 시스템 설정 (현재 상태 · hosts · 시간 · 방화벽 · 통신)

### 1) 현재 상태 · hostname 확인

```bash
# [kibana(PC2 112)에서 진행]
# 작업 전 서버 상태부터 확인 (어느 서버인지, 자원이 충분한지)
[root@kibana ~]# hostname
<- (기대: kibana.cloud.com)
> uptime -p       # (기대: up 1 week ...)
[root@kibana ~]# free -h
<- (기대: Mem total 1.7Gi / available 295Mi → 여유 적음, 관제로 지켜봄)
[root@kibana ~]# df -h /
<- (기대: 60G 중 51G 남음 (17%))
<- getenforce      # (기대: Enforcing → SELinux 켠 채로 운영)
```

### 2) /etc/hosts 확인

```bash
# [kibana(PC2 112)에서 진행]
# 서버 이름 → IP 주소록 / 팀 규칙 : 서버끼리는 이름이 아니라 IP 로 접속 (PC1·PC2 IP 가 겹쳐서 이름으로 묶으면 헷갈림)
[root@kibana ~]# grep -v "^#" /etc/hosts | grep -v "^$"
# (기대: 127.0.0.1 localhost ... / ::1 localhost ... 기본 2줄만)
```

### 3) 시간 동기화 확인

```bash
# [kibana(PC2 112)에서 진행]
# 설치·설정은 Monitoring 1장과 같은 명령 (chrony) → 여기서는 결과만 확인
[root@kibana ~]# timedatectl | grep -E "Time zone|synchronized"
# (기대: Time zone: Asia/Seoul (KST, +0900) / System clock synchronized: yes)
```

### 4) 방화벽 확인

```bash
# [kibana(PC2 112)에서 진행]
# 필요한 포트만 내부망(10.10.56.0/24)에서 허용
[root@kibana ~]# firewall-cmd --get-active-zones
[root@kibana ~]# firewall-cmd --list-rich-rules
# (기대: public (default) interfaces: enp0s8 enp0s3)
# (기대: 5601 · 9100 두 줄 → Kibana 와 node_exporter 포트만 허용)
```

### 5) 서버 간 통신 확인

```bash
# [monitoring(114)에서 진행]
# 관제 서버에서 natserver(10.10.0.221) 창구를 거쳐 이 서버까지 닿는지 (숫자 = HTTP 응답 코드, 000 이면 막힘)
[root@monitoring ~]# for p in 9112 5601; do echo -n "221:$p → "; curl -s -m 3 -o /dev/null -w "%{http_code}\n" http://10.10.0.221:$p/; done
# (기대: 9112 → 200 = node_exporter 응답 / 5601 → 302 = Kibana 로그인 화면으로 이동 → 연결 정상)
```

## 2. Kibana 설치 (PC2 112)

### 1) 설치

```bash
# [kibana(PC2 112)에서 진행]
# Kibana : ES 데이터를 보는 관리 화면 / 포트 5601 / ES 와 버전이 같아야 연결됨
# 접속 : natserver → ssh root@10.10.56.112 / 시간 동기화 확인 후 진행
[root@kibana ~]# rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
[root@kibana ~]# cat > /etc/yum.repos.d/elasticsearch.repo <<'EOF'
> [elasticsearch]
> name=Elasticsearch repository for 9.x packages
> baseurl=https://artifacts.elastic.co/packages/9.x/yum
> gpgcheck=1
> gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
> enabled=0
> autorefresh=1
> type=rpm-md
> EOF
[root@kibana ~]# dnf -y install --enablerepo=elasticsearch kibana-9.5.6
[root@kibana ~]# rpm -q kibana
<- (기대: kibana-9.5.6-1.x86_64)
# 연결 방식 선택 : 서비스 토큰 + 키스토어 (현업 권장)
# kibana_system 계정+비밀번호 → 간단하지만 비밀번호가 설정 파일에 남음
# 서비스 토큰 → Kibana 전용 출입카드, 문제 생기면 토큰만 폐기, 사람 로그인에는 못 씀
# elastic 관리자 계정 → Kibana 9 가 거부 (최소 권한)
# 등록 토큰(enrollment token) → ES 가 HTTPS 일 때 방식이라 이번엔 안 씀
```

### 2) 서비스 토큰 발급 (ES 111 에서)

```bash
# [elasticsearch(PC2 111)에서 진행]
# ES 에 미리 있는 Kibana 전용 서비스 계정 elastic/kibana 에 kibana-token 이라는 출입카드 발급
# -X POST : 새로 만들어 달라는 요청 / ?pretty : 보기 좋게 출력
[root@elasticsearch ~]# curl -u elastic -X POST "http://localhost:9200/_security/service/elastic/kibana/credential/token/kibana-token?pretty"
# 결과 : "created" : true / "value" : "AAEAA..." ← 이 긴 문자열이 토큰
# 토큰은 비밀번호와 같음 → 노션·채팅에 붙여 넣지 않기
# 잃어버리면 이름만 바꿔(kibana-token2) 다시 발급
```

### 3) 키스토어(금고)에 토큰 저장

```bash
# [kibana(PC2 112)에서 진행]
# 설정 파일에 토큰을 적지 않고 암호화된 금고에 보관 → 설정 파일에 비밀 값이 남지 않음
[root@kibana ~]# /usr/share/kibana/bin/kibana-keystore list || /usr/share/kibana/bin/kibana-keystore create
# 토큰 붙여 넣기 (MobaXterm : ES 창에서 드래그 = 복사 → 여기서 마우스 오른쪽 클릭 = 붙여넣기, 화면엔 안 보임)
[root@kibana ~]# /usr/share/kibana/bin/kibana-keystore add elasticsearch.serviceAccountToken
# 이름만 보이고 값은 안 보임
[root@kibana ~]# /usr/share/kibana/bin/kibana-keystore list
<- (기대: elasticsearch.serviceAccountToken)
# Kibana 가 금고를 읽을 수 있게
[root@kibana ~]# chown root:kibana /etc/kibana/kibana.keystore
[root@kibana ~]# chmod 660 /etc/kibana/kibana.keystore
[root@kibana ~]# ls -l /etc/kibana/kibana.keystore
<- (기대: -rw-rw---- root kibana)
```

### 4) 설정 · 방화벽 · 실행

```bash
# [kibana(PC2 112)에서 진행]
[root@kibana ~]# cp /etc/kibana/kibana.yml /etc/kibana/kibana.yml.bak
# 공개 정보만 설정 파일에 (토큰은 금고에 있음)
# server.host 0.0.0.0 : 브라우저(밖)에서도 접속 허용 (기본은 자기 자신만)
# elasticsearch.hosts : ES 주소, HTTPS 를 껐으므로 http://
[root@kibana ~]# cat >> /etc/kibana/kibana.yml <<'EOF'
>
> # ===== 5팀 설정 =====
> server.port: 5601
> server.host: "0.0.0.0"
> server.name: "kibana"
> elasticsearch.hosts: ["http://10.10.56.111:9200"]
> EOF
[root@kibana ~]# tail -6 /etc/kibana/kibana.yml
# 5601 도 내부망에서만
[root@kibana ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.0/24" port port="5601" protocol="tcp" accept'
[root@kibana ~]# firewall-cmd --reload
[root@kibana ~]# systemctl daemon-reload
[root@kibana ~]# systemctl enable --now kibana
[root@kibana ~]# sleep 60
[root@kibana ~]# systemctl status kibana --no-pager | head -5
<- (기대: active (running))
[root@kibana ~]# curl -s -o /dev/null -w "%{http_code}\n" http://localhost:5601/api/status
<- (기대: 200 = Kibana 기동 + ES 연결(토큰) 성공)
```

### 5) 브라우저 접속 (SSH 터널) + 트러블슈팅

```bash
# [내 PC Windows cmd에서 진행]
# 10.10.56.112 는 PC2 안의 가상 동네 주소 → 다른 PC 에서는 natserver 를 거치는 터널 필요
# 반드시 "브라우저를 열 그 PC 의 Windows cmd" (C:\Users\...>) 에서 실행 (서버 안 [root@...] 에서 하면 안 됨)
C:\> ssh -L 5601:10.10.56.112:5601 root@10.10.0.221
# 처음이면 yes (natserver 신분증 기억) → natserver 비밀번호 → [root@natserver ~]# 나오면 창 유지
# 같은 PC 브라우저 : http://127.0.0.1:5601 → elastic / 팀 비밀번호 (토큰은 Kibana 프로그램 전용, 사람은 계정으로 로그인)
# [트러블슈팅]
# ① 처음에 Kibana 서버 안에서 ssh -L 실행 → 입구가 서버 안에 생김 (게다가 5601 은 Kibana 가 이미 사용) → 취소 후 Windows cmd 에서
# ② localhost:5601 안 열림 → localhost 가 IPv6 로 먼저 찾아가는 경우 → 127.0.0.1 로 접속
# ③ 구간 점검 : natserver 에서 curl -s -o /dev/null -w "%{http_code}\n" http://10.10.56.112:5601/api/status → 200 이면 서버 쪽 정상
# ④ PC1 에서 10.10.56.112 를 치면 PC1 의 kafka2 로 감 (IP 겹침) → PC1 에서도 같은 터널로
# 팀 전체 고정 경로가 필요하면 natserver 에 5601 포트 포워딩 (팀 협의)
```

## 3. 데이터 뷰 + 혼잡도 지도 (Maps)

### 1) 좌표 형식 확인 + 데이터 뷰

```bash
# [브라우저(Kibana)에서 진행]
# [Kibana Dev Tools] location 이 지도용 형식인지 (숫자 lat · lon 이면 지도에 안 찍힘)
GET city.search/_mapping/field/location
# "type" : "geo_point" → 지도 가능 (Elasticsearch 7번 템플릿 덕분)
# [화면] Stack Management → Data Views → Create data view
# Name : city.search / Index pattern : city.search
# Timestamp field : --- I don't want to use the time filter ---
# 시간 필터를 안 쓰는 이유 : 명소마다 최신값 1건만 덮어쓰는 구조 → 기간 밖 명소가 지도에서 사라지지 않게
# 확인 : 칸 목록에서 location 옆 지구본 아이콘(geo_point)
```

### 2) 혼잡도 지도

```bash
# [브라우저(Kibana)에서 진행]
# [화면] Maps → Add layer → Documents → 데이터 뷰 city.search → location
# 색 : congest_lvl 값별 → 여유 #61FF6E / 보통 #FCD883 / 약간 붐빔 #F5A623 / 붐빔 #C62828
# 점 크기 10 / 투명도 100% / 한국어 지명 / 1분 자동 새로고침
# 저장 이름 : 서울 명소 혼잡도 지도 → 4번 대시보드에 패널로 넣음
# 확인 : 점 121개, 색이 4단계로 나뉨
```

## 4. Kibana 대시보드 "서울 명소 실시간 혼잡도"

### 1) 구성 + 저장

```bash
# [브라우저(Kibana)에서 진행]
# Grafana = 시스템이 건강한가 (관제) / Kibana = 데이터가 무엇을 말하나 (분석)
# 데이터 : city.search (명소 121곳, 명소마다 최신값 1건, 5분마다 갱신)
# 칸 : area_nm · area_cd · category · congest_lvl(여유/보통/약간 붐빔/붐빔) · congest_lvl_no(1~4) · ppltn_mid · location(geo_point) · ts
# 패널 5개
# ① Maps 혼잡도 지도 : 색 여유 #61FF6E / 보통 #FCD883 / 약간 붐빔 #F5A623 / 붐빔 #C62828
# ② 혼잡 단계별 명소 수 (도넛, 지도와 같은 색) → 합계 121 이면 정상
# ③ 인구(ppltn_mid) Top 10
# ④ 유형별 혼잡 비율
# ⑤ 한산한 명소 (유형별 Top 5) → 추천 근거
# 저장 : 시간 Last 1 hour + Refresh every 1 Minutes → Save 에서 Store time with dashboard 켜기
# 주의 : ts 는 서울시 측정 시각이라 15~30분 늦음 → Last 15 minutes 로 하면 비어 보임
# 확인 : 다시 열었을 때 Last 1 hour · 1m · 패널 5개 · 도넛 합계 121
```

## 5. 장애 테스트 (Kibana 중지 → 탐지 → 복구)

### 1) 중지 → 확인 → 복귀

```bash
# [monitoring(114)에서 진행]
# 목적 : Kibana 서비스만 멈췄을 때 관제(Monitoring 21번 타임라인 · 22번 ServiceDown)가 잡아내는지
# 중지
[root@monitoring ~]# ssh pc2-kibana 'systemctl stop kibana'
# 확인 : Grafana 서비스 상태 타임라인 kibana 줄
<- 기대: 빨강
# 1분 뒤 Slack #알림
<- 기대: [FIRING] ServiceDown "서비스 꺼짐: kibana / kibana.service"
# 브라우저 http://127.0.0.1:5601
<- 기대: 접속 안 됨
# 복귀
[root@monitoring ~]# ssh pc2-kibana 'systemctl start kibana && systemctl is-active kibana'
<- (기대: active)
[root@monitoring ~]# sleep 60
[root@monitoring ~]# curl -s -o /dev/null -w "%{http_code}\n" http://10.10.0.221:5601/api/status
<- (기대: 200)
# 확인 : 타임라인 (기대: 초록 복귀) / Slack
<- 기대: [RESOLVED] ServiceDown, 최대 5분
# 결론 : 서비스만 꺼지면 빨강 + ServiceDown, 서버 전체가 꺼지면 빈칸 + InstanceDown (Monitoring 23번)
```

