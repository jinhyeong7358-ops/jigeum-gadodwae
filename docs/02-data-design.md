# Data Design

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 1. Kafka 토픽 명세 (13개)

| 토픽 | 역할 | 파티션 | 보관 | 키 | 쓰는 쪽 → 받는 쪽 |
|---|---|---|---|---|---|
| citydata.raw | 서울 API 원본 | 3 | 72h | AREA_CD | Backend → refiner |
| city.structured | 정형 99칸 | 3 | 72h | area_cd | refiner → MariaDB |
| city.semi | 반정형(중첩) | 3 | 72h | AREA_CD_시각 | refiner → MongoDB live · history |
| city.search | 검색용 | 3 | 72h | area_cd | refiner → ES city.search |
| city.latest | 장소별 최신값 | 3 | compact | area_cd | refiner → redis-writer → Redis |
| citydata.dlq | 정제 실패 | 1 | 7일 | 원본 키 | refiner → 수동 확인 |
| city.events | 행사 | 1 | compact | 행사 ID | 크롤러 · refiner → MongoDB events |
| city.places | 121곳 분류 · 좌표 | 1 | compact | area_cd | Backend(CSV) → refiner · MongoDB places |
| article.raw | 기사 원본 | 1 | 24h | kon_id | 크롤러 → refiner |
| city.articles | 기사 정제 | 1 | compact | kon_id | refiner → MongoDB |
| attraction.raw | 명소 원본 | 1 | 24h | kon_id | 크롤러 → refiner |
| city.attractions | 명소 정제 | 1 | compact | kon_id | refiner → MongoDB |
| click.raw | 클릭 이벤트 | 3 | 7일 | session_id | Backend → ES click.events |

## 2. 정제 분류 기준 (citydata.raw → 목적지)

| 응답 블록 | 보내는 곳 |
|---|---|
| LIVE_PPLTN_STTS (인구 · 혼잡 단계 · 연령 · 성별) | city.structured · city.latest · city.search |
| FCST_PPLTN (12시간 예측) | city.semi, 요약은 city.latest |
| WEATHER_STTS · FCST24HOURS | 현재 → city.structured, 24시간 예보 → city.semi |
| LIVE_SUB_PPLTN · LIVE_BUS_PPLTN (승하차) | city.structured |
| LIVE_CMRCL_STTS (상권, 82곳) | 요약 · 연령 · 성별 → city.structured, 업종 목록 → city.semi |
| EVENT_STTS | city.events (행사 1건씩) |
| SBIKE_STTS · PRK_STTS | city.semi + 합계는 city.structured |
| SUB_STTS · BUS_STN_STTS · LIVE_YNA_NEWS | city.semi (뉴스 본문 제외) |
| ROAD_TRAFFIC_STTS | 평균 속도 · 지수만 city.structured |
| 제외 | 사고 · 통제, 충전소, 재난문자, 도로 링크별 목록 |

## 3. 저장소별 모델

| 저장소 | 용도 | 모양 |
|---|---|---|
| MariaDB seoul.city_structured | 정형 이력 · 분석(SQL) | 장소 1곳 · 시각 1건 = 1행, 99칸, 기본키 (area_cd, ts), upsert |
| MongoDB seoul | 중첩 문서 · 이력 · 지도 검색 | live(최신) · history(시계열) · events · articles · attractions · places(2dsphere) |
| Elasticsearch | 이름 · 위치 검색, 클릭 집계 | city.search(장소당 1건, geo_point) · click.events(ts date) |
| Redis | 최신값 조회 | 키 latest:{area_cd}, JSON, TTL 30분, 121개 |

## 4. Kafka Connect 커넥터 (9개 · 태스크 19개)

| 커넥터 | 읽는 토픽 | 쓰는 곳 | 방식 |
|---|---|---|---|
| mongo-live | city.semi | MongoDB seoul.live | area_cd 기준 덮어쓰기 |
| mongo-history | city.semi | MongoDB seoul.history | 추가만, ts → BSON date |
| mongo-events | city.events | MongoDB seoul.events | event_id 기준 덮어쓰기 |
| mongo-articles | city.articles | MongoDB 기사 | kon_id 기준 덮어쓰기 |
| mongo-attractions | city.attractions | MongoDB 명소 | kon_id 기준 덮어쓰기 |
| mongo-places | city.places | MongoDB seoul.places | area_cd 기준 덮어쓰기 |
| mariadb-structured | city.structured | MariaDB seoul.city_structured | JDBC upsert (area_cd, ts) |
| es-search | city.search | ES city.search | 문서 ID = area_cd |
| es-click | click.raw | ES click.events | 문서 ID = event_id |

