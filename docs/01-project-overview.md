# Project Overview

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 1. 프로젝트 개요

- 「지금 가도 돼?」는 서울시 실시간 도시데이터(121곳, 5분 간격)와 비짓서울 명소 · 기사 · 행사를 모아, 명소별 혼잡도와 한산한 시간, 근처 대체 명소를 안내하는 서비스입니다.
- 환경 : VirtualBox 가상 머신 18대(PC1 9대 · PC2 9대), Rocky Linux 10.2
- 네트워크 : 각 PC 안은 10.10.56.x(enp0s8, 호스트 전용), 바깥은 PC1 10.10.0.220 · PC2 10.10.0.221(enp0s3, 브리지)
- 흐름 : 사용자 → HAProxy(HTTPS 443) → Frontend 2대(Nginx) → Backend 2대(FastAPI 8000) → Kafka 3대 → 정제 · Connect → MariaDB · MongoDB · Elasticsearch · Redis
- 감시 : 각 서버 node_exporter · Alloy → Monitoring(Prometheus · Loki) → Grafana, 이상이 생기면 Alertmanager → Slack

## 2. 서버 구성

| PC | 서버 | 역할 | 내부 IP | 여는 포트 |
|---|---|---|---|---|
| PC1 | haproxy | PC1 NAT + HTTPS 종료, Frontend 분산 | .101 (외부 10.10.0.220) | 80 · 443 |
| PC1 | frontend1 · 2 | Nginx + React, city-api | .102 · .103 | 80 |
| PC1 | backend1 · 2 | FastAPI, 수집기(프로듀서) | .104 · .105 | 8000 |
| PC1 | kafka1~3 | Kafka KRaft, 정제 · Redis 컨슈머, Connect | .111 · .112 · .113 | 9092 · 9093 · 8083 |
| PC1 | monitoring | Prometheus · Grafana · Loki · Alertmanager | .114 | 9090 · 3000 · 3100 · 9093 |
| PC2 | natserver | PC2 창구, DB 포트포워딩 | .200 (외부 10.10.0.221) | 아래 저장소 포트 |
| PC2 | mongodb1~3 | MongoDB 레플리카셋 rs0 | .101 · .102 · .103 | 27017 · 27018 · 27019 |
| PC2 | mariadb1 · 2 (Master · Slave) | 정형 데이터(city_structured) | .104 · .105 | 3306 (NAT 3306 · 3307) |
| PC2 | redisdb | 장소별 최신값 캐시 | .106 | 6379 |
| PC2 | elasticsearch | 검색 · 클릭 이벤트 | .111 | 9200 |
| PC2 | kibana | 혼잡도 지도 · 대시보드 | .112 | 5601 |

## 3. 데이터 흐름

| 단계 | 무엇 | 어디서 → 어디로 |
|---|---|---|
| ① 수집 | 서울시 API 121곳(5분) · 크롤러 기사 · 명소 · 행사(하루 1회) · places_geo.csv · 클릭 이벤트 | Backend (프로듀서) |
| ② 원본 토픽 | citydata.raw · article.raw · attraction.raw · city.places · city.events · click.raw | Backend → Kafka |
| ③ 정제 | refiner 가 원본을 목적별 토픽으로 나눔, 실패는 citydata.dlq | Kafka 안 (kafka1~3) |
| ④ 정제 토픽 | city.structured · city.semi · city.search · city.latest · city.articles · city.attractions · city.events | Kafka |
| ⑤ 적재 | Connect 커넥터 9개 · redis-writer | Kafka → NAT 10.10.0.221 → PC2 |
| ⑥ 저장소 | MariaDB city_structured · MongoDB seoul · Elasticsearch city.search · click.events · Redis latest:* | PC2 |
| ⑦ 조회 | Frontend city-api · Backend API | PC1 → PC2 (Redis 먼저, 없으면 MariaDB) |

## 4. 기술 스택

| 계층 | 기술 |
|---|---|
| Web · LB | HAProxy · Nginx · React (Vite) · OpenSSL |
| APP | Python · FastAPI · Uvicorn |
| Streaming | Apache Kafka 4.4.0 (KRaft) · Kafka Connect · confluent-kafka · Java 21 |
| DataBase | MariaDB (Master/Slave) · MongoDB rs0 · Redis · Elasticsearch 9.5.6 |
| Monitoring | Prometheus · Grafana · Loki · Alloy · Alertmanager · node_exporter · Kibana 9.5.6 |
| Infrastructure | Rocky Linux 10.2 · VirtualBox (VM 18대) · Slack (알림) |

