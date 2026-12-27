# 지금 가도 돼? — 서울 실시간 혼잡도 기반 방문 추천

- 기간: 2026-11-17 ~ 11-30
- 팀: 4명
- 환경: VirtualBox VM 18대 (PC 2대에 9대씩), Rocky Linux 10.2

## 무엇을 만들었나

서울시 실시간 도시데이터(121곳, 5분 간격, 하루 약 34,800건)를 모아 혼잡도·날씨·교통을 한 화면에 보여 주고, 한산한 시간과 대체 장소를 추천하는 서비스입니다.

## 전체 구성 (팀 작업)

```
사용자 → HAProxy(HTTPS) → Frontend 2대(Nginx + React) → Backend 2대(FastAPI, 수집기)
      → Kafka 3대(KRaft 4.4.0, 토픽 13개) → 정제 · Kafka Connect(커넥터 9개)
      → MariaDB(Master/Slave) · MongoDB(rs0) · Elasticsearch 9.5.6 · Redis
각 서버 node_exporter · Alloy → Monitoring(Prometheus · Loki) → Grafana → Alertmanager → Slack
```

| 계층 | 기술 | 담당 |
|---|---|---|
| Proxy · NAT · Backend | HAProxy, FastAPI | 팀원 |
| Frontend · MariaDB · Redis | Nginx, React | 팀원 |
| Kafka · MongoDB | Kafka KRaft, Kafka Connect | 팀원 |
| **Monitoring** | **Prometheus, Grafana, Loki, Alloy, Alertmanager, node_exporter** | **김진형** |
| 분석 4종 | 혼잡도 / **날씨·기사(김진형)** / 상권 / 연령 | 각자 1개 |

## 내 담당 1: 관제

| 갈래 | 구성 | 보는 것 |
|---|---|---|
| Metrics | node_exporter → Prometheus → Grafana | 서버 CPU, 메모리, 살아 있는 서버 수 |
| Logs | Alloy → Loki → Grafana | 서비스 로그 |
| Alert | Prometheus 규칙 → Alertmanager → Slack | 서비스 다운, 커넥터 태스크 FAILED, 컨슈머 LAG 증가 |

처음에는 Grafana 내장 알림으로 하려다 Alertmanager로 바꿨습니다. 같은 알림 묶기, 반복 간격, 점검 중 무음, 해결 알림이 필요했기 때문입니다.

## 내 담당 2: 날씨·기사 분석

[`analysis/weather_article_analysis.ipynb`](analysis/weather_article_analysis.ipynb)

| 질문 | 결론 | 근거 |
|---|---|---|
| 비가 오면 실내 명소로 몰릴까? | 약한 비(4시간, 약 5mm)는 혼잡에 눈에 띄는 변화를 만들지 않았다 | 비 온 시간대 지수가 비 안 온 평일들의 흔들림 범위 안. 기상청 ASOS로 비 시간 교차 확인 |
| 기사에 자주 나온 명소가 더 붐빌까? | 그렇지 않다. 주말 혼잡은 기사 수가 아니라 동네 성격이 좌우 | 기사 수와 주말÷평일 비율의 상관 0.07 (p = 0.42) |

처음 t-검정에서는 "차이가 있다"고 나왔지만, 다른 평일과 비교해 보니 평일끼리 원래 있는 흔들림이었습니다. 처음 결과를 그대로 믿지 않고 검증해서 결론이 바뀐 사례입니다.

## 팀 워크북 전체와 앱 소스 (팀 작업)

팀 4명이 같이 쓴 워크북을 파트별 문서로 옮겼습니다. 제 담당은 13번 Monitoring이고, 나머지는 팀원 작업입니다. 내부 IP는 `10.10.x.x`로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있습니다. 캡처 그림은 넣지 않았습니다.

| # | 문서 | # | 문서 |
|---|---|---|---|
| 01 | [Project Overview](docs/01-project-overview.md) | 08 | [MongoDB · rs0](docs/08-mongodb-rs0.md) |
| 02 | [Data Design](docs/02-data-design.md) | 09 | [MariaDB · Master/Slave](docs/09-mariadb-master-slave.md) |
| 03 | [Proxy · HAProxy](docs/03-proxy-haproxy.md) | 10 | [Redis](docs/10-redis.md) |
| 04 | [Frontend · Nginx + React](docs/04-frontend.md) | 11 | [Elasticsearch](docs/11-elasticsearch.md) |
| 05 | [Backend · FastAPI](docs/05-backend-fastapi.md) | 12 | [Kibana](docs/12-kibana.md) |
| 06 | [Kafka · KRaft 3대](docs/06-kafka-kraft.md) | 13 | [**Monitoring (김진형)**](docs/13-monitoring.md) |
| 07 | [NAT Server](docs/07-nat-server.md) | 14 | [부록 · 소스 코드](docs/14-appendix-source.md) |

앱 소스는 [`app/`](app/)에 있습니다: `App.jsx`(화면), `main.py`(데이터 API), `requirements.txt`. 접속 정보는 전부 환경변수로 읽습니다.

## 팀 결과: 장애 시험 실측 (팀 작업)

| 대상 | 시나리오 | RTO | RPO |
|---|---|---|---|
| Kafka 컨슈머 | 1대 중지 / kill -9 | 15초 / 5초 | 0건 |
| MongoDB | Primary 중지 | 즉시 (복귀 13초) | 0건 |
| Elasticsearch | 정상 종료 / kill -9 | 68초 / 2분 20초 | 0건 (Kafka 재적재) |
| MariaDB | Master 중지 / kill -9 | 21초 / 5.7초 | 0건 |
| Redis | kill -9 | 1.1초 | 0건 |
| Backend 수집 | 수집 중단 | — | 복구 불가 (서울 API는 과거 데이터를 주지 않음) |

## 배운 것

데이터는 숫자 자체보다 그 숫자를 어떻게 확인하느냐가 중요합니다.
