# 아키텍처

> 인스턴스별 컨테이너 구성 및 네트워크 구조

## 전체 구조

```
                        인터넷
                          │
              ┌───────────▼───────────┐
              │     Instance 1        │
              │      (앱 서버)         │
              │                       │
              │  Nginx (호스트 직접 설치)│
              │    :80 / :443         │
              │       │               │
              │       ▼               │
              │  ┌─────────────┐      │
              │  │  be-blue    │      │ ← 활성 슬롯
              │  │   :8080     │      │
              │  └─────────────┘      │
              │  ┌─────────────┐      │
              │  │  be-green   │      │ ← 대기 슬롯
              │  │   :8081     │      │
              │  └─────────────┘      │
              │  ┌─────────────┐      │
              │  │ python-data │      │
              │  │ (스케줄러)   │      │
              │  └─────────────┘      │
              │  ┌─────────────┐      │
              │  │    redis    │      │
              │  │   :6379     │      │
              │  └─────────────┘      │
              └───────────────────────┘

              ┌───────────────────────┐
              │     Instance 2        │
              │     (모니터링)         │
              │                       │
              │  ┌─────────────┐      │
              │  │ prometheus  │      │
              │  │   :9090     │      │
              │  └─────────────┘      │
              │  ┌─────────────┐      │
              │  │   grafana   │      │
              │  │   :3000     │      │
              │  └─────────────┘      │
              └───────────────────────┘

              ┌───────────────────────┐
              │     DB Instance       │
              │  PostgreSQL (별도 관리) │
              └───────────────────────┘
```

## Instance 1 — 앱 서버

| 항목 | 내용 |
|------|------|
| 스펙 | 2GB RAM, 2 vCPU, 60GB SSD, 3TB Transfer |
| Nginx | 호스트 직접 설치 (apt), SSL 인증서 Certbot 관리 |
| 컨테이너 관리 | `~/compose/docker-compose.yml` (서버 직접 작성) |

### 컨테이너 목록

| 컨테이너 | 이미지 | 포트 | 비고 |
|----------|--------|------|------|
| be-blue | `ghcr.io/cominggg/coming-be:latest` | 8080 | JVM 힙 `-Xmx300m -Xms200m -XX:MaxMetaspaceSize=128m` |
| be-green | `ghcr.io/cominggg/coming-be:latest` | 8081 | JVM 힙 동일, 블루-그린 대기 슬롯 |
| python-data | `ghcr.io/cominggg/coming-data:latest` | - | APScheduler 상시 실행 |
| redis | `redis:7-alpine` | 6379 | |

> **RAM 예산**: 전환 순간 두 JVM 동시 기동 기준 약 1.5GB 사용 (여유 ~500MB).
> `-XX:MaxMetaspaceSize=128m`으로 메타스페이스 상한을 명시해 OOM 위험 감소.

### Nginx 리버스 프록시

```
/api/** → coming_backend (upstream.conf가 가리키는 슬롯)
```

`/etc/nginx/conf.d/upstream.conf`로 활성 슬롯 포트를 관리하며, 배포 시 교체 후 `nginx -s reload`로 무중단 전환.

### 활성 슬롯 추적

`~/compose/active_slot` 파일에 현재 활성 슬롯(`blue` 또는 `green`)을 기록.

## Instance 2 — 모니터링

| 항목 | 내용 |
|------|------|
| 스펙 | 512MB RAM, 2 vCPU, 20GB SSD, 1TB Transfer |
| 컨테이너 관리 | `~/compose/docker-compose.yml` (서버 직접 작성) |

### 컨테이너 목록

| 컨테이너 | 이미지 | 포트 | 비고 |
|----------|--------|------|------|
| prometheus | `prom/prometheus` | 9090 | 보존 기간 7일 |
| grafana | `grafana/grafana` | 3000 | |

## DB Instance

| 항목 | 내용 |
|------|------|
| 엔진 | PostgreSQL |
| 관리 | 별도 인스턴스 (앱 서버와 분리) |

## 이미지 스토리지 — Cloudflare R2

| 항목 | 내용 |
|------|------|
| 버킷 | `coming-images` (운영), `coming-images-dev` (로컬·개발). 위치 힌트 `apac`(보장 아님 — 생성 후 버킷 설정의 Bucket details에서 위치 확인, 같은 이름으로 다시 만들면 처음 위치 유지) |
| 공개 도메인 | `img.comingg.com` → 버킷 자체 도메인 연결 (DNS는 Cloudflare). `r2.dev` 공개 URL은 끔 |
| 쓰기 | 클라이언트가 BE가 발급한 presigned PUT URL로 직접 업로드 (앱 서버를 거치지 않음). Data는 자체 API 토큰으로 수집 포스터 저장 |
| 호출 타임아웃 | BE의 R2 호출은 1회당 최대 15초(시도별 10초). 초과·연결 실패는 `UPLOAD_STORAGE_UNAVAILABLE`(503)로 변환 |
| API 토큰 | BE용·Data용을 분리 (둘 다 해당 버킷 Object Read & Write) |
| CORS | PUT 허용 출처: `https://www.comingg.com`, 로컬 개발 출처. 허용 헤더 `Content-Type` |
| 캐시 | `img.comingg.com` 캐시 규칙 Edge TTL 7일 (객체 키가 UUID라 내용 불변). 삭제한 객체는 TTL 동안 캐시에 남을 수 있음 — 퍼지 안 함, 권리자 즉시 차단 요청만 대시보드 수동 퍼지 |
| 접근 차단 | `img.comingg.com`의 `/incoming/*`는 Cloudflare WAF 사용자 정의 규칙으로 차단(403). 스테이징 객체는 검증 전 원본이라 공개하지 않는다 |
| AI 크롤러 | `comingg.com` 영역의 AI Crawler and Agent access policies: Training `Disallow` + Bot Preference Sync(학습 전용 크롤러는 앞단 차단·robots.txt 거부, Googlebot 등 검색 겸용 크롤러는 허용), Search·Agent `Allow`. Training을 `Block`으로 두면 Googlebot까지 막혀 검색 노출이 사라지므로 쓰지 않는다 |

규칙·제한값·수명 주기는 [image-policy.md](../policy/image-policy.md).
