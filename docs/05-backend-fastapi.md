# Backend · FastAPI

> 1팀 공동 워크북을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 `******`로 가려져 있다. 캡처 그림은 넣지 않았다.

## 이 파트로 만드는 것

- 수집기(collector.py)가 5분마다 서울시 API 121곳을 불러 Kafka citydata.raw 로 보내고(프로듀서), FastAPI(8000)로 API 를 제공합니다.
- backend1 이 수집을 맡고, backend1 이 응답하지 않으면 backend2 가 수집을 이어받습니다.

```bash
[backend1 10.10.56.104] [backend2 10.10.56.105]
  FastAPI :8000 (fastapi.service)
  수집기 5분 주기 → Kafka citydata.raw
  backend2 : backend1 감시 → 장애 때만 수집 실행
```

| 서버 | IP | 비고 |
|---|---|---|
| backend1 | 10.10.56.104 | enp0s8 |
| backend2 | 10.10.56.105 | enp0s8 |

## 1. 백엔드 구축 (backend1,2 공통 진행)

### 1) 호스트명 설정

```bash
# Backend-1 (10.10.56.104)에서 실행
[root@backend1 ~]# hostnamectl set-hostname backend1
# Backend-2 (10.10.56.105)에서 실행
[root@backend2 ~]# hostnamectl set-hostname backend2
```

### 2) 시스템 업데이트 및 python3 / pip 설치

```bash
[root@backendN ~]# dnf update -y
[root@backendN ~]# dnf install -y python3 python3-pip
```

### 3) 작업 폴더 및 가상 환경 생성

```bash
[root@backendN ~]# mkdir ~/backend_project
# 방금 설치한 python3로 가상환경(venv) 생성
[root@backendN ~]# python3 -m venv venv
# 가상환경 켜기 (터미널 맨 앞에 (venv)가 뜨면 성공)
[root@backendN ~]# source venv/bin/activate
```

### 4) 데이터 수집 위한 패키지 설치

```bash
[root@backendN ~]# pip install --upgrade pip
# 비동기 방식으로 HTTP 요청(API 호출)을 보내는 도구
[root@backendN ~]# pip install aiohttp
```

### 5) 파이썬 수집 스크립트

```bash
> import asyncio
> import aiohttp
> import json
> import os
> from datetime import datetime
>
> API_KEY = "<서울시 API 키>"
> BASE_URL = "http://openapi.seoul.go.kr:8088/{key}/json/citydata/1/5/{area_cd}"
>
> # POI001 ~ POI130 전체 코드 자동 생성 (유효한 120개 장소만 자동 필터링됨)
> TARGET_AREAS = [f"POI{i:03d}" for i in range(1, 131)]
>
> # 수집된 JSON 파일들을 모아둘 폴더 (폴더가 지저분해지지 않도록 분리 저장)
> SAVE_DIR = "/root/backend_project/collected_data"
>
> async def fetch_raw_citydata(session: aiohttp.ClientSession, sem: asyncio.Semaphore, area_cd: str):
>     url = BASE_URL.format(key=API_KEY, area_cd=area_cd)
>     async with sem:
>         try:
>             async with session.get(url, timeout=10) as response:
>                 if response.status == 200:
>                     raw_json = await response.json()
>                     # 유효한 도시데이터 응답이 있는 장소만 반환
>                     if "CITYDATA" in raw_json:
>                         return {
>                             "collected_at": datetime.now().strftime("%Y-%m-%d %H:%M:00"),
>                             "area_cd": area_cd,
>                             "data": raw_json
>                         }
>         except Exception as e:
>             print(f"[수집 실패] {area_cd}: {e}")
>     return None
>
> async def main():
>     # 저장 폴더가 없으면 자동 생성
>     os.makedirs(SAVE_DIR, exist_ok=True)
>
>     sem = asyncio.Semaphore(10)  # 동시 요청 10개 제한
>     async with aiohttp.ClientSession() as session:
>         tasks = [fetch_raw_citydata(session, sem, code) for code in TARGET_AREAS]
>         results = [item for item in await asyncio.gather(*tasks) if item is not None]
>
>         now = datetime.now()
>         print(f"[{now.strftime('%Y-%m-%d %H:%M:%S')}] 유효 장소 총 {len(results)}개 원본 수신 완료")
>
>         if results:
>             # 실행 시각을 파일명에 포함하여 덮어쓰지 않고 계속 누적 저장
>             timestamp = now.strftime("%Y%m%d_%H%M")
>             file_path = os.path.join(SAVE_DIR, f"raw_citydata_{timestamp}.json")
>
>             with open(file_path, "w", encoding="utf-8") as f:
>                 json.dump(results, f, ensure_ascii=False, indent=2)
>             print(f"-> '{file_path}' 누적 저장 완료")
>
>         return results
>
> if __name__ == "__main__":
>     asyncio.run(main())
# 5분 주기 자동화 수집 설정
[root@backendN ~]# crontab -e
> */5 * * * * /root/backend_project/venv/bin/python /root/backend_project/collector.py >> /root/backend_project/collect.log 2>&1
[root@backendN ~]# tail -f ~/backend_project/collect.log
```

### 6) FastAPI 및 Uvicorn 설치

```bash
[root@backendN ~]# source venv/bin/activate
[root@backendN ~]# pip install fastapi uvicorn
```

### 7) 기본 웹 서버 파일(main.py) 생성

```bash
> import logging
> from fastapi import FastAPI, HTTPException, Request
> from fastapi.exceptions import RequestValidationError
> from fastapi.middleware.cors import CORSMiddleware
> from fastapi.responses import JSONResponse
>
> from clickstream.router import router as clickstream_router
> from routers import analytics, attractions, auth, places, users
>
> logger = logging.getLogger("backend")
>
> app = FastAPI(
>     title="지금 가도 돼? - 서울시 실시간 혼잡도 & 관광 큐레이션 API",
>     version="3.0.0",
>     openapi_url="/api/openapi.json",
>     docs_url="/api/docs",
> )
>
> app.add_middleware(
>     CORSMiddleware,
>     allow_origins=["*"],
>     allow_credentials=True,
>     allow_methods=["*"],
>     allow_headers=["*"],
> )
>
>
> @app.exception_handler(HTTPException)
> async def http_exception_handler(request: Request, exc: HTTPException):
>     return JSONResponse(
>         status_code=exc.status_code,
>         content={"error": str(exc.detail), "code": exc.status_code},
>     )
>
>
> @app.exception_handler(RequestValidationError)
> async def validation_exception_handler(request: Request, exc: RequestValidationError):
>     return JSONResponse(
>         status_code=400,
>         content={"error": "요청 파라미터 또는 본문 형식이 올바르지 않습니다.", "code": 400},
>     )
>
>
> @app.exception_handler(Exception)
> async def unhandled_exception_handler(request: Request, exc: Exception):
>     logger.error(f"Unhandled error on {request.url.path}: {exc}")
>     return JSONResponse(
>         status_code=500,
>         content={"error": "서버 내부 처리 중 오류가 발생했습니다.", "code": 500},
>     )
>
>
> @app.get("/", tags=["0. 시스템"])
> def health_check():
>     """서버 상태 확인"""
>     return {"status": "ok", "service": "seoul-hotspot-api"}
>
>
> app.include_router(clickstream_router)
> app.include_router(places.router)
> app.include_router(attractions.router)
> app.include_router(analytics.router)
> app.include_router(auth.router)
> app.include_router(users.router)
>
```

### 8) 방화벽 8000번 포트 개방

```bash
[root@backendN ~]# firewall-cmd --permanent --add-port=8000/tcp
[root@backendN ~]# firewall-cmd --reload
```

### 9) 백그라운드 서비스(fastapi.service) 등록

```bash
[root@backendN ~]# tee /etc/systemd/system/fastapi.service > /dev/null << 'EOF'
> [Unit]
> Description=FastAPI Backend Service
> After=network.target
>
> [Service]
> User=root
> WorkingDirectory=/root/backend_project
> ExecStart=/root/backend_project/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> EOF
```

### 10) 서비스 등록 및 서버 시작

```bash
[root@backendN ~]# systemctl daemon-reload
[root@backendN ~]# systemctl enable --now fastapi
[root@backendN ~]# curl http://localhost:8000
<- curl 오류 시 1-10 진행
```

### 11) SELinux 실행 권한(bin_t) 허용 후 재시작

```bash
# venv/bin 폴더 안의 실행 파일들에 systemd 실행 권한 부여
[root@backendN ~]# chcon -R -t bin_t /root/backend_project/venv/bin
[root@backendN ~]# systemctl daemon-reload
[root@backendN ~]# systemctl restart fastapi
[root@backendN ~]# curl http://localhost:8000
```

### 12) 서울시 실시간 도시데이터 전에 모아두었던 것 topic에 적재

```bash
[root@backend1 ~]# source /root/backend_project/venv/bin/activate
[root@backend1 ~]# cat << 'EOF' > /root/backend_project/replay_collected.py
> import glob
> import json
> import os
> from kafka import KafkaProducer
>
> DATA_DIR = "/root/backend_project/collected_data"
> TOPIC = "citydata.raw"
> BROKERS = [
>     "10.10.56.111:9092",
>     "10.10.56.112:9092",
>     "10.10.56.113:9092",
> ]
>
> def main():
>     files = sorted(glob.glob(os.path.join(DATA_DIR, "raw_citydata_*.json")))
>     if not files:
>         print("전송할 기존 JSON 파일이 없습니다.")
>         return
>
>     producer = KafkaProducer(
>         bootstrap_servers=BROKERS,
>         compression_type="lz4",
>         acks="all",
>         key_serializer=lambda k: k.encode("utf-8"),
>         value_serializer=lambda v: json.dumps(v, ensure_ascii=False).encode("utf-8"),
>     )
>
>     total_files = 0
>     total_sent = 0
>
>     for file_path in files:
>         with open(file_path, mode="r", encoding="utf-8") as f:
>             records = json.load(f)
>
>         if not isinstance(records, list):
>             continue
>
>         file_sent = 0
>         for item in records:
>             area_cd = (item.get("area_cd") or "").strip()
>             if area_cd:
>                 # 파일 안의 객체 전체(item)를 가공 없이 그대로 전송
>                 producer.send(TOPIC, key=area_cd, value=item)
>                 file_sent += 1
>                 total_sent += 1
>
>         producer.flush()
>         total_files += 1
>         print(f"[{total_files}/{len(files)}] {os.path.basename(file_path)} -> {file_sent}건 전송 완료")
>
>     producer.close()
>     print(f"\n전체 전송 완료: 파일 {total_files}개 | 총 {total_sent}건")
>
> if __name__ == "__main__":
>     main()
> EOF
[root@backend1 ~]# python /root/backend_project/replay_collected.py
# kafka 토픽에 적재
> import json
> from pathlib import Path
> from kafka import KafkaProducer
>
>
> # Kafka 클러스터의 브로커 주소
> KAFKA_BROKERS = [
>     "10.10.56.111:9092",
>     "10.10.56.112:9092",
>     "10.10.56.113:9092",
> ]
>
> # JSON 파일 경로
> DATA_DIR = Path(__file__).resolve().parent
>
> producer = KafkaProducer(
>     bootstrap_servers=KAFKA_BROKERS,
>     key_serializer=lambda key: str(key).encode("utf-8"),
>     value_serializer=lambda value: json.dumps(
>         value,
>         ensure_ascii=False
>     ).encode("utf-8"),
> )
>
>
> def load_json(filepath):
>     """JSON 파일 읽기"""
>     with open(filepath, "r", encoding="utf-8") as file:
>         return json.load(file)
>
>
> def send_json_to_kafka(filename, topic, key_field):
>     """JSON 레코드를 원본 그대로 Kafka 토픽으로 전송"""
>     filepath = DATA_DIR / filename
>     data = load_json(filepath)
>
>     # JSON이 {ID: {...}} 형태인 경우
>     if isinstance(data, dict):
>         records = data.values()
>
>     # JSON이 [{...}, {...}] 형태인 경우
>     elif isinstance(data, list):
>         records = data
>
>     else:
>         raise ValueError(f"지원하지 않는 JSON 형식: {filename}")
>
>     sent_count = 0
>
>     for record in records:
>         message_key = record.get(key_field)
>
>         if message_key is None or message_key == "":
>             print(
>                 f"[제외] {filename}: "
>                 f"{key_field} 값이 없는 레코드"
>             )
>             continue
>
>         producer.send(
>             topic,
>             key=str(message_key),
>             value=record
>         )
>
>         sent_count += 1
>
>     # Kafka 브로커의 응답을 기다림
>     producer.flush()
>
>     print(f"[전송 완료] {topic}: {sent_count}건")
>
>
> try:
>     send_json_to_kafka(
>         "article_raw.json",
>         "article.raw",
>         "kon_id"
>     )
>
>     send_json_to_kafka(
>         "attraction_raw.json",
>         "attraction.raw",
>         "kon_id"
>     )
>
>     send_json_to_kafka(
>         "city_events.json",
>         "city.events",
>         "event_id"
>     )
>
> finally:
>     producer.close()
```

### 13) collector.py를 Kafka topic에 적재하는 코드로 전환

```bash
[root@backend1 ~]# cat << 'EOF' > /root/backend_project/collector.py
> import asyncio
> import aiohttp
> import csv
> import json
> from datetime import datetime
> from kafka import KafkaProducer
>
> API_KEY = "<서울시 API 키>"
> BASE_URL = "http://openapi.seoul.go.kr:8088/{key}/json/citydata/1/5/{area_cd}"
> PLACES_CSV = "/root/backend_project2/places_geo.csv"
>
> BROKERS = [
>     "10.10.56.111:9092",
>     "10.10.56.112:9092",
>     "10.10.56.113:9092",
> ]
> TOPIC = "citydata.raw"
>
> def load_area_codes() -> list[str]:
>     codes = []
>     with open(PLACES_CSV, mode="r", encoding="utf-8") as f:
>         for row in csv.DictReader(f):
>             code = (row.get("area_cd") or "").strip()
>             if code:
>                 codes.append(code)
>     return codes
>
> def is_valid_citydata(raw_json: dict) -> tuple[bool, str]:
>     city = raw_json.get("CITYDATA")
>     if not isinstance(city, dict):
>         return False, ""
>     area_cd = (city.get("AREA_CD") or "").strip()
>     ppltn_list = city.get("LIVE_PPLTN_STTS") or []
>     ppltn = ppltn_list[0] if isinstance(ppltn_list, list) and ppltn_list else {}
>     ppltn_time = (ppltn.get("PPLTN_TIME") or "").strip() if isinstance(ppltn, dict) else ""
>
>     if not area_cd or not ppltn_time:
>         return False, ""
>     return True, area_cd
>
> async def fetch_one(session: aiohttp.ClientSession, sem: asyncio.Semaphore, area_cd: str, collected_at: str):
>     url = BASE_URL.format(key=API_KEY, area_cd=area_cd)
>     async with sem:
>         try:
>             async with session.get(url, timeout=10) as res:
>                 if res.status == 200:
>                     raw_json = await res.json()
>                     ok, valid_cd = is_valid_citydata(raw_json)
>                     if ok:
>                         # 과거 파일(raw_citydata_*.json) 내부 객체와 100% 동일한 구조
>                         payload = {
>                             "collected_at": collected_at,
>                             "area_cd": valid_cd,
>                             "data": raw_json,
>                         }
>                         return valid_cd, payload
>         except Exception as e:
>             print(f"[호출 실패] {area_cd}: {e}")
>     return None
>
> async def main():
>     now = datetime.now()
>     now_str = now.strftime("%Y-%m-%d %H:%M:%S")
>     collected_at = now.strftime("%Y-%m-%d %H:%M:00")
>     area_codes = load_area_codes()
>
>     sem = asyncio.Semaphore(10)
>     async with aiohttp.ClientSession() as session:
>         results = await asyncio.gather(*(fetch_one(session, sem, cd, collected_at) for cd in area_codes))
>         valid_items = [item for item in results if item is not None]
>
>     if not valid_items:
>         print(f"[{now_str}] 유효한 수집 데이터가 없어 발행을 건너뜁니다.")
>         return
>
>     producer = KafkaProducer(
>         bootstrap_servers=BROKERS,
>         compression_type="lz4",
>         acks="all",
>         key_serializer=lambda k: k.encode("utf-8"),
>         value_serializer=lambda v: json.dumps(v, ensure_ascii=False).encode("utf-8"),
>     )
>
>     for area_cd, payload in valid_items:
>         producer.send(TOPIC, key=area_cd, value=payload)
>
>     producer.flush()
>     producer.close()
>     print(f"[{now_str}] {TOPIC} 발행 완료: {len(valid_items)}/{len(area_codes)}건")
>
> if __name__ == "__main__":
>     asyncio.run(main())
> EOF
```

## 2. backend1 데이터 topic에 적재

### 1) 한국관광공사 API, VisitSeoul 크롤링 데이터 적재

```bash
# 코드 참조
> collector.py
> collector_visitseoul1.py
> collector_visitseoul2.py
> run_tour_sync_v3.py
```

## 3. 백엔드2 config.py 생성 (backend2)

### 1) config.py (데이터베이스의 IP 주소, 포트 번호, 접속 아이디, 비밀번호, 데이터베이스 이름 같은 연결 정보를 한곳에 모아둔 설정 파일) 작성

```bash
> NAT_HOST = "10.10.0.221"
>
> MARIADB_SLAVE = {
>     "host": NAT_HOST,
>     "port": 3307,
>     "user": "admin",
>     "password": "<비밀번호>",
>     "db": "seoul",
>     "charset": "utf8mb4",
> }
>
> MONGO_URI = f"mongodb://admin:<비밀번호>@{NAT_HOST}:27017/?authSource=admin&directConnection=true"
> MONGO_DB = "seoul"
>
> REDIS_CONF = {
>     "host": NAT_HOST,
>     "port": 6379,
>     "username": "admin",
>     "password": "<비밀번호>",
>     "decode_responses": True,
> }
>
> ES_URL = f"http://{NAT_HOST}:9200"
> ES_AUTH = ("backend_reader", "<비밀번호>")
# 4대 DB 읽기 전용 일괄 연결 테스트
[root@backend2 ~]# /root/backend_project/venv/bin/python -c '
import pymysql, redis
from pymongo import MongoClient
from elasticsearch import Elasticsearch
import config

conn = pymysql.connect(**config.MARIADB_SLAVE, connect_timeout=3)
print("1. MariaDB Slave 성공")
conn.close()

mc = MongoClient(config.MONGO_URI, serverSelectionTimeoutMS=3000)
print("2. MongoDB 성공:", mc.admin.command("ping"))
mc.close()

r = redis.Redis(**config.REDIS_CONF, socket_connect_timeout=3)
print("3. Redis 성공:", r.ping())

es = Elasticsearch(config.ES_URL, basic_auth=config.ES_AUTH, sniff_on_start=False, request_timeout=3)
print("4. Elasticsearch 성공:", es.info()["version"]["number"])
'
> 결과
> 1. MariaDB Slave 성공
> 2. MongoDB 성공: {'ok': 1.0, '$clusterTime': {'clusterTime': Timestamp(1795513693, 1), 'signature': {'hash': b'\xab\x10\xe6\xf2;\xb2\xe62D?_\xb8y:[hz>\x0c\x11', 'keyId': 7709860406814048264}}, 'operationTime': Timestamp(1795513693, 1)}
> 3. Redis 성공: True
> 4. Elasticsearch 성공: 9.5.6
```

## 4. 백엔드 장애조치

### 1) [Backend-1에서 실행] 데이터 수집 파일 및 폴더 전체를 Backend-2로 복사

```bash
# 1. 실시간 도시데이터 수집기 복사
[root@backend1 ~]# scp /root/backend_project/collector.py root@10.10.56.105:/root/backend_project/
# 2. VisitSeoul 및 관광공사 API 폴더 통째로 복사 (.env, CSV, 캐시 JSON 모두 포함)
[root@backend1 ~]# scp -r /root/backend_project2 root@10.10.56.105:/root/
```

### 2) Backend-1 생존 여부 감시 및 장애 시 자동 실행 래퍼 생성

```bash
[root@backend2 ~]# cat << 'EOF' > /root/backend_project/failover_run.sh
> #!/bin/bash
> if curl -sf --max-time 3 http://10.10.56.104:8000/ > /dev/null; then
>     exit 0
> else
>     echo "[$(date '+%Y-%m-%d %H:%M:%S')] Backend-1 장애 감지 -> Backend-2 자동 전환 실행: $*" >> /var/log/failover.log
>     eval "$@"
> fi
> EOF
[root@backend2 ~]# chmod +x /root/backend_project/failover_run.sh
# Backend-2가 데이터 수집 작업을 자동으로 대신 이어받도록 Crontab에 등록
[root@backend2 ~]# cat << 'EOF' | crontab -
> */5 * * * * /root/backend_project/failover_run.sh "/root/backend_project/venv/bin/python /root/backend_project/collector.py >> /root/backend_project/collect.log 2>&1"
> 0 0 */4 * * /root/backend_project/failover_run.sh "cd /root/backend_project2 && /root/backend_project/venv/bin/python /root/backend_project2/collector_visitseoul1.py >> /root/backend_project2/collector_visitseoul1.log 2>&1"
> 30 0 */4 * * /root/backend_project/failover_run.sh "cd /root/backend_project2 && /root/backend_project/venv/bin/python /root/backend_project2/collector_visitseoul2.py >> /root/backend_project2/collector_visitseoul2.log 2>&1"
> 30 3 * * 0 /root/backend_project/failover_run.sh "/root/backend_project/venv/bin/python /root/backend_project2/run_tour_sync_v3.py >> /root/backend_project2/tour_weekly.log 2>&1"
> EOF
```

> 📷 원본 워크북 캡처: Backend-1 main.py 의 상태 확인 API : GET / → {"status": "ok", "service": "seoul-hotspot-api"} (장애 감시의 기준점)

- Backend-1 프로세스와 서버가 정상 가동 중인지 외부에서 확인할 수 있도록 HTTP 200 OK를 응답해 주는 기준점 역할
> 📷 원본 워크북 캡처: failover_run.sh 내용 : Backend-1(10.10.56.104:8000)이 3초 안에 응답하면 그대로 종료, 응답이 없으면 /var/log/failover.log 에 「Backend-1 장애 감지 -> Backend-2 자동 전환 실행」을 남기고 넘겨받은 수집 명령을 실행

- 역할: 장애 감지기 및 수집 실행 제어기
- Backend-2가 수집을 시작하기 직전, curl -sf --max-time 3 http://10.10.56.104:8000/으로 Backend-1의 생존 신호(@app.get("/"))를 확인합니다.
- 응답 성공 시: Backend-1이 정상적으로 데이터를 수집해 Kafka에 넣고 있다는 뜻이므로, 데이터 중복 적재를 막기 위해 Backend-2는 수집기를 실행하지 않고 즉시 종료합니다.
- 3초 내 무응답(장애) 시: Backend-1의 수집이 끊겼다고 판단하고, Backend-2에 복사해 둔 파이썬 수집기(collector.py, visitseoul1/2, run_tour_sync_v3.py)를 즉시 실행하여 Kafka 토픽 적재를 이어받습니다
> 📷 원본 워크북 캡처: 장애 전환 시험 로그 : 2026-11-26 21:20:01 failover.log 에 Backend-2 자동 전환 기록, 같은 시각 collect.log 에 「citydata.raw 발행 완료 : 121/121건」

- crontab (Backend-2 스케줄러)
- 역할: 주기적 감시 및 자동 전환 트리거
- Backend-1과 동일한 시간표(5분, 4일, 주 1회)마다 failover_run.sh를 호출해 Backend-1의 장애 여부를 점검합니다.
- 별도의 수동 개입 없이도 정해진 수집 주기마다 자동으로 상태를 판별하여, 장애 발생 시에는 Backend-2가 수집을 대신 수행하고 Backend-1이 복구되면 다시 Backend-2는 대기 상태로 복귀합니다.
