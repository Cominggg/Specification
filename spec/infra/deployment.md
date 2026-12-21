# 배포 파이프라인

> 레포별 CI/CD 흐름 및 배포 방식

## 개요

- 각 앱 레포(coming-be, coming-data)는 **이미지 빌드 및 배포**를 담당하는 CI/CD를 독립적으로 보유
- 서버의 `docker-compose.yml`은 **최초 1회 SSH 직접 작성** 후 유지
- 이미지 레지스트리: **GitHub Container Registry (ghcr.io)**

## CI/CD 흐름

```
coming-be (PR → main)                coming-data (PR → main)
  └── CI                               └── CI
      ├── 단위/통합 테스트                   ├── pytest
      │   (PostgreSQL·Redis 서비스 컨테이너) └── ruff check
      └── Docker 이미지 빌드 검증

coming-be (main 머지)                coming-data (main 머지)
  └── CD                               └── CD
      ├── 이미지 빌드                        ├── 이미지 빌드
      ├── ghcr.io/cominggg/coming-be:latest  ├── ghcr.io/cominggg/coming-data:latest
      │   push                              │   push
      └── SSH → Instance 1                  └── SSH → Instance 1
              ├── SCP: scripts/deploy.sh            └── docker compose pull data
              ├── .env 갱신 (GitHub Secrets)             docker compose up -d data
              └── bash ~/scripts/deploy.sh
                      ├── 비활성 슬롯 이미지 pull
                      ├── 비활성 슬롯 기동
                      ├── /actuator/health 대기 (최대 30s)
                      ├── upstream.conf 교체 + nginx -s reload
                      └── 구 슬롯 중지
```

## 레포별 역할 분담

| 레포 | 보유 파일 | 없는 파일 |
|------|----------|----------|
| coming-be | `Dockerfile`, `.dockerignore`, `.github/workflows/ci.yml`, `.github/workflows/cd.yml`, `scripts/deploy.sh` | `docker-compose.yml` |
| coming-data | `Dockerfile`, CI/CD 워크플로우 | `docker-compose.yml` |

## 서버 파일 구조

### Instance 1

```
~/compose/
├── docker-compose.yml   # 서버 직접 작성 (레포에 없음)
├── .env                 # CD 실행 시 GitHub Secrets로 자동 갱신
└── active_slot          # 현재 활성 슬롯 (blue 또는 green)

~/scripts/
└── deploy.sh            # CD가 SCP로 동기화 후 실행

/etc/nginx/conf.d/
└── upstream.conf        # 활성 슬롯 포트 지정, 배포마다 교체
```

`docker-compose.yml` 구성:

```yaml
services:
  be-blue:
    image: ghcr.io/cominggg/coming-be:latest
    ports: ["8080:8080"]
    env_file: .env
    environment:
      JAVA_OPTS: "-Xmx300m -Xms200m -XX:MaxMetaspaceSize=128m"
    depends_on: [redis]

  be-green:
    image: ghcr.io/cominggg/coming-be:latest
    ports: ["8081:8080"]
    env_file: .env
    environment:
      JAVA_OPTS: "-Xmx300m -Xms200m -XX:MaxMetaspaceSize=128m"
    depends_on: [redis]

  data:
    image: ghcr.io/cominggg/coming-data:latest
    env_file: .env

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
```

### Instance 2

```
~/compose/
├── docker-compose.yml   # 수동 관리 (모니터링은 배포 자동화 없음)
└── prometheus.yml
```

## 배포 특성

| 서비스 | 배포 방식 | 다운타임 |
|--------|----------|----------|
| spring-be | 블루-그린 (비활성 슬롯 기동 → health check → Nginx 전환 → 구 슬롯 중지) | 없음 |
| python-data | CD 자동 배포 | 수 초 (스케줄러 재시작) |
| 모니터링 | 수동 SSH | 해당 없음 |

## GitHub Secrets 목록 (Instance 1 CD)

| Secret | 용도 |
|--------|------|
| `SERVER_HOST` | 서버 IP |
| `SERVER_USER` | SSH 사용자명 |
| `SERVER_HOME` | 서버 홈 디렉토리 경로 (SCP target 경로 지정) |
| `SSH_PRIVATE_KEY` | SSH 개인키 |
| `DB_URL` | DB 접속 URL (`jdbc:postgresql://host:port/db`) |
| `DB_USERNAME` / `DB_PASSWORD` | DB 인증 정보 |
| `JWT_SECRET` | JWT 서명 키 |
| `REDIS_PASSWORD` | Redis 인증 비밀번호 |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth |
| `KAKAO_CLIENT_ID` / `KAKAO_CLIENT_SECRET` | Kakao OAuth |
| `KAKAO_APP_ID` / `KAKAO_ADMIN_KEY` | Kakao 앱 로그인 토큰 검증 / 탈퇴 시 연결 끊기(Admin 키) |
| `WITHDRAWN_ID_HMAC_KEY` | 탈퇴 회원 소셜 식별자 HMAC-SHA256 키 (32바이트 이상 필수, 기본값 없음 — 없거나 짧으면 기동 실패. `openssl rand -base64 32`로 생성, 보관 기간 최대 1년 안에는 교체 금지. `be.env`로 주입, `app.withdrawn-identity.hmac-key`) |
| `CORS_ALLOWED_ORIGINS` | 허용 오리진 |
| `OAUTH2_REDIRECT_BASE_URI` | OAuth2 콜백 기본 URI |
| `DATA_PIPELINE_SECRET` | 내부 서비스 인증 |
| `SETLISTFM_API_KEY` | setlist.fm API 키 — BE 셋리스트 실시간 조회용 (`be.env`로 주입, `setlist-fm.api-key`) |
| `R2_ACCOUNT_ID` | Cloudflare 계정 ID — R2 S3 호환 엔드포인트 `https://{id}.r2.cloudflarestorage.com` 구성 (`be.env`) |
| `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` | BE 전용 R2 API 토큰 (버킷 `coming-images` Object Read & Write). Data는 별도 토큰 사용 (`be.env`) |
| `R2_BUCKET` | 버킷 이름 `coming-images` (`be.env`) |
| `IMAGE_PUBLIC_BASE_URL` | 공개 이미지 도메인 `https://img.comingg.com` — `complete` 응답 URL과 도메인 API의 URL 검증 기준 (`be.env`) |

### 수집 봇 키 해시 (Backend secret)

`BOT_API_KEY_HASH` — 수집 봇 키의 SHA-256 소문자 16진수 64자(`be.env`). 비어 있으면 봇 인증만 꺼지고 서버는 정상 기동한다. 키 원문은 등록하지 않는다. 바꾸려면 새 해시를 등록하고 Backend를 다시 배포한다 ([auth-policy.md](../policy/auth-policy.md) "수집 봇 인증").

### 이미지 업로드 공개 시각 (Backend 설정, secret 아님)

`IMAGE_USER_UPLOAD_OPEN_AT` — 회원 사진 업로드(`PROFILE`·`POST`) 공개 시각(KST, `yyyy-MM-ddTHH:mm:ss`). 기본값 `2027-01-09T00:00:00`을 `application.yaml`에 둔다. 바꾸려면 값 변경 후 Backend 재배포 ([image-policy.md](../policy/image-policy.md) "공개 순서").

### Data 레포 Secrets (`Cominggg/Data`, `data.env`)

이미지 스토리지 Run 2에서 포스터 R2 이전용으로 추가한다. 이름은 BE와 같지만 값은 Data 전용 토큰이다. `cd.yml`의 `env:`(`V_*`)·`envs:`·`printf` 세 곳에 함께 넣는다.

| Secret | 용도 |
|--------|------|
| `R2_ACCOUNT_ID` | Cloudflare 계정 ID |
| `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` | Data 전용 R2 API 토큰 (버킷 `coming-images` Object Read & Write) |
| `R2_BUCKET` | `coming-images` |
| `IMAGE_PUBLIC_BASE_URL` | `https://img.comingg.com` — 이전 대상 판별과 새 `poster_url` 생성 |
