# 이미지 정책

이미지 저장·업로드·사용·파기 기준. 결정 근거는 [Specification#5](https://github.com/Cominggg/Specification/issues/5).

> 적용 시점: 저장소·업로드·메타데이터·업로드 정리는 Backend#158(이미지 스토리지 Run 1). 프로필·게시글·공지·공연 연결과 파기, 공연 포스터 이전은 Run 2. 화면 공개 시점은 아래 "공개 순서".

## 저장소

| 항목 | 값 |
|------|-----|
| 스토리지 | Cloudflare R2 버킷 `coming-images` (로컬·개발은 `coming-images-dev`) |
| 공개 도메인 | `https://img.comingg.com` (R2 자체 도메인, Cloudflare 캐시 경유) |
| 업로드 | presigned PUT URL로 클라이언트가 직접 업로드 ([uploads.md](../api/uploads.md)). Data 파이프라인은 자체 키로 직접 저장 |
| 캐시 | `img.comingg.com` Cloudflare 캐시 규칙 Edge TTL 7일. 객체 키에 UUID가 들어가 내용이 바뀌지 않으므로 바꿀 때는 새 키로 올리고 옛 키를 지운다 |

### 객체 키

| 대상 | 키 | 올리는 쪽 |
|------|-----|---------|
| 프로필 사진 | `profiles/{yyyy}/{MM}/{UUID}.{ext}` | 회원 (`purpose=PROFILE`) |
| 게시글 사진 | `posts/{yyyy}/{MM}/{UUID}.{ext}` | 회원 (`purpose=POST`) |
| 공지 사진 | `notices/{yyyy}/{MM}/{UUID}.{ext}` | 관리자 (`purpose=NOTICE`) |
| 공연 포스터 (관리자·수집 봇 업로드) | `concerts/posters/{yyyy}/{MM}/{UUID}.{ext}` | 관리자, 수집 봇 (`purpose=CONCERT_POSTER`) |
| 공연 포스터 (수집·백필) | `concerts/posters/data/{concert_id}/{UUID}.{ext}` | Data 파이프라인 ([pipeline.md](../data/pipeline.md) "포스터 R2 이전") |
| 스테이징 (업로드 중) | `incoming/{UUID}` — presigned PUT 대상. 공개 도메인에서 차단(WAF). complete 때 검증 후 최종 키로 옮기고 삭제. 정리 배치가 24시간 지난 스테이징 객체도 지운다 | 회원·관리자 |

업로드 기록(`image_upload`)이 없는 객체(Data 수집분)는 업로드 정리 배치가 건드리지 않는다. 관리자가 이런 포스터를 바꾸거나 지우면 BE가 객체를 직접 지운다.

## 제한값

| 항목 | 값 |
|------|-----|
| 형식 | `image/jpeg`, `image/png`, `image/webp` |
| 형식 제외 | GIF·HEIC 등은 받지 않는다. 앱·iOS Safari 선택기는 HEIC를 JPEG로 바꿔 넘긴다 |
| 회원 업로드 (`PROFILE`·`POST`) | 클라이언트는 원본 20MB 초과 파일을 거부하고, 긴 변 2048px·품질 0.85로 다시 인코딩해 **2MB 이하**로 올린다(넘으면 품질을 낮춰 한 번 더 시도). 서버 상한 2MB |
| 프로필 사진 | 클라이언트가 512×512px 정사각형으로 자르고 줄여 webp로 올린다. 브라우저가 webp로 인코딩하지 못하면(일부 Safari) JPEG로 올린다 |
| 게시글 사진 | 게시글 1개당 최대 10장. 업로드 1건은 게시글 1개에만 연결할 수 있다 (다른 글·다른 회원의 업로드 URL 거부) |
| 관리자·수집 봇 업로드 (`NOTICE`는 관리자만, `CONCERT_POSTER`) | 원본 그대로, 서버 상한 10MB |
| 발급 한도 | 회원별 최근 24시간 100건. 회원별 총 저장 용량 상한은 두지 않는다 (R2 사용량 알림으로 감시) |
| 업로드 불가 회원 | 정지 회원(`USER_SUSPENDED`), 가입 미완료 회원(`FORBIDDEN`) |
| presigned URL 유효 시간 | 10분 |

## 메타데이터

- 사진의 위치 정보(GPS) 등 메타데이터는 저장하지 않는다.
- 클라이언트: 올리기 전에 제거한다 (웹은 canvas 재인코딩, 앱은 재인코딩 또는 EXIF 제거).
- 서버: 완료 확인 때 다시 인코딩하지 않고 메타데이터 블록만 잘라내 최종 키에 쓴다 ([uploads.md](../api/uploads.md) `complete` 비고). JPEG 방향값은 최소 APP1로 다시 넣어 관리자 원본 업로드의 회전이 유지되게 한다.
- Data가 수집한 공연 포스터는 원본 그대로 저장한다 (회원 개인정보가 아님). 형식은 `image/jpeg`·`image/png`·`image/webp`·`image/gif`(KOPIS 포스터에 GIF가 있음), 10MB 이하.

## 수명 주기

```
PENDING ──(PUT + complete)──▶ COMPLETED ──(도메인 연결)──▶ ATTACHED ──(도메인에서 빠짐)──▶ DELETING ──▶ 객체·기록 삭제
   └─────────── 시작 후 24시간 동안 ATTACHED가 되지 않으면 ──────────────────────────────▶ DELETING ──▶ 객체·기록 삭제
```

| 상태 | 뜻 |
|------|-----|
| `PENDING` | URL만 발급됨 |
| `COMPLETED` | 파일 확인 완료, 아직 어디에도 연결되지 않음 |
| `ATTACHED` | 프로필·게시글·공지·공연에 연결됨. 연결 대상은 `target_type`(`USER_PROFILE`·`POST`·`NOTICE`·`CONCERT_POSTER`)·`target_id`에 기록 |
| `DELETING` | 삭제 대상. R2 객체 삭제에 성공하면 기록도 지운다. 실패하면 이 상태로 남아 정리 배치가 다시 시도한다 |

- 정리 배치는 매시 정각에 돈다. ① `PENDING`·`COMPLETED`이면서 생성 후 24시간이 지난 기록을 `DELETING`으로 바꾸고 ② `DELETING` 기록의 객체를 지운 뒤 기록을 삭제한다. 1회에 최대 500건, 남으면 다음 회차에 처리한다.
- 도메인에서 빠진 사진은 커밋 직후(AFTER_COMMIT) 바로 `DELETING` 처리·삭제한다. 실패분은 정리 배치가 다시 시도한다.
- 객체 삭제는 중복 실행돼도 안전해야 한다 (이미 없는 객체 삭제는 성공으로 본다). 블루-그린 전환 중 두 슬롯이 동시에 배치를 돌릴 수 있다.

## 파기

| 대상 | 시점 |
|------|------|
| 프로필 사진 | 회원 탈퇴 시 즉시 (관리자 대리 탈퇴 포함). 프로필 사진을 바꾸거나 지우면(관리자 삭제 포함) 이전 사진 즉시 |
| 게시글 사진 | 게시글 삭제 시(관리자 삭제 포함), 또는 수정으로 본문에서 빠질 때 커밋 직후. 보관 기간 없음. 회원 탈퇴 후에는 게시글과 함께 남는다 |
| 공지 사진 | 공지 삭제 시, 또는 수정으로 본문에서 빠질 때 |
| 공연 포스터 | 관리자가 포스터를 바꾸거나 지우면 이전 객체를 커밋 직후 삭제. 공연 행은 지우지 않으므로 그 밖에는 유지 |
| 연결되지 않은 업로드 | 업로드 시작 후 24시간 |

- R2 객체를 지워도 Cloudflare 캐시는 Edge TTL(최대 7일) 동안 남을 수 있다. 지운 사진의 URL은 모든 API 응답에서 즉시 빠지고 UUID라 추측할 수 없으므로 캐시 퍼지는 하지 않는다 (2026-12-08 결정). 권리자가 즉시 차단을 요구하면 관리자가 Cloudflare 대시보드에서 해당 URL을 수동 퍼지한다

## 연결 규칙

| 대상 | 받는 업로드 | 연결 API |
|------|-----------|---------|
| 프로필 사진 | 본인의 `PROFILE`, `COMPLETED` | `PUT /api/auth/me/profile-image` ([auth.md](../api/auth.md)) |
| 게시글 사진 | 작성자 본인의 `POST`, `COMPLETED` 또는 이 글에 `ATTACHED` | `POST·PATCH /api/posts` 본문 `image` 노드 ([post-content.md](../client/post-content.md) "사진") |
| 공지 사진 | 저장하는 관리자 본인의 `NOTICE`(`COMPLETED`), 또는 이 공지에 `ATTACHED` | `POST·PATCH /api/admin/notices` |
| 공연 포스터 | 요청한 관리자 또는 수집 봇 본인의 `CONCERT_POSTER`, `COMPLETED` | `POST·PUT /api/admin/concerts` `posterUrl` ([admin.md](../api/admin.md) "포스터 URL 규칙") |

- 도메인 API는 URL을 `IMAGE_PUBLIC_BASE_URL` + 객체 키로 풀어 `image_upload.object_key`로 업로드를 찾는다. 공개 이미지 도메인이 아니거나 기록이 없으면 거부한다(공연 포스터의 "현재 저장된 값과 같은 URL"만 예외).
- 업로드 1건은 대상 1곳에만 연결된다. 같은 업로드를 동시에 두 곳에 연결하는 요청은 하나만 성공한다 (`status`·`target`을 조건으로 갱신).

## 공개 순서

방침·약관 v1.3 시행일(2027-01-09) 전에는 회원의 프로필 사진·게시글 사진을 받지 않는다. 막는 곳은 업로드 발급 하나다.

- BE 설정 `IMAGE_USER_UPLOAD_OPEN_AT`(KST, 기본값 `2027-01-09T00:00:00`, `Asia/Seoul` 기준 비교) 전에는 `POST /api/uploads`의 `PROFILE`·`POST`를 403 `UPLOAD_NOT_OPEN`으로 거부한다. 관리자용 `NOTICE`·`CONCERT_POSTER`는 바로 쓸 수 있다
- 공개 전에 만들어진 `PROFILE`·`POST` 업로드(배포 전 발급분 등)도 막기 위해, 새로 연결할 때도 공개 시각을 검사한다. 공개 전이면 게시글·공지는 `CONTENT_IMAGE_INVALID`, 프로필은 `PROFILE_IMAGE_INVALID`. 이미 연결된 사진은 통과
- `GET /api/auth/me`의 `imageUploadEnabled`가 `true`일 때만 웹·앱이 프로필 사진 등록과 게시글 사진 넣기 버튼을 보여 준다. 공개 시각이 지나면 배포 없이 열린다
- 공개 뒤 문제가 생기면 공개 시각을 먼 미래로 바꾸고 BE를 재배포해 새 업로드만 막는다(이미 올린 사진은 계속 보임)

| 단계 | 시점 | 내용 |
|------|------|------|
| ① | Run 2 G3 승인 후 | Backend 배포 → Data 배포·포스터 이전 → Frontend 배포(상세 이미지 제거, 관리자 포스터·공지 사진 업로드, `image` 노드 표시·편집, 버튼은 `imageUploadEnabled`로 숨김) |
| ② | 앱 구현 완료 후 (가능하면 Play 프로덕션 첫 출시 버전) | App 출시(`image` 노드 표시·편집, 프로필 사진, 게시글 사진. iOS는 사진 선택기가 없어 표시·편집만, 사진 넣기·프로필 사진 등록은 iOS 출시 때). 비공개 테스터용으로 `APP_MIN_VERSION_CODE_ANDROID`를 새 versionCode로 올리고 Backend 재배포 |
| ③ | 2027-01-09 0시 (자동) | 웹·앱 프로필 사진·게시글 사진 공개 |

- 구버전 앱(1.0.0~1.0.3) 에디터는 `image` 노드를 빈 문단으로 바꿔 저장한다. 2026-12 현재 이 버전은 Play 비공개 테스트에만 있어 영향은 테스터로 한정된다. ③ 전에 ②가 끝났는지 확인한다.
- 구버전 앱은 공지 본문의 사진을 조용히 빼고 보여 준다. ② 전에는 공지에 사진을 넣지 않는다.

## 공연 포스터 사용 기준

- 공연 정보 화면(목록·상세·캘린더·공유 미리보기 `og:image`)에서만 쓴다.
- Coming 자체 홍보물(광고, 앱스토어 스크린샷, 배너, 푸시 이미지)에는 쓰지 않는다. 포스터 속 출연자 초상은 부정경쟁방지법 제2조 제1호 (타)목 대상이 될 수 있다.
- 포스터 위에 배지를 얹거나, 블러 배경으로 쓰거나, 모양을 바꿔 자르지 않는다.
- 권리자가 삭제를 요청하면 즉시 노출을 멈춘다 (관리자가 포스터 삭제).
- 수집 봇이 올리는 포스터의 출처와 기록 규칙은 [collector-bot.md](../data/collector-bot.md) "포스터"를 따른다.
- 공연 상세 이미지(KOPIS `styurls`)는 수집·저장·노출하지 않는다.

## 쓰지 않는 이미지

- Spotify 이미지(아티스트 사진, 앨범 커버)는 복사하지 않고 Spotify URL을 그대로 쓴다 (Spotify Developer Terms IV 3.1·3.2).

## 운영

- R2 사용량 알림 (Cloudflare Alerts, 이메일)
  - Usage Based Billing: R2 저장 용량 8GB(무료 한도 10GB의 80%)
  - Billing budget alert: 청구 금액 $1. 무료 한도 안에서는 청구액이 $0이므로 이 알림은 무료 한도(저장 용량·Class A·Class B)를 넘었다는 뜻이다
- 개발 버킷 `coming-images-dev`는 운영과 같은 규칙을 쓴다. 공개 주소는 r2.dev 개발 URL이라 WAF가 적용되지 않아 `incoming/` 객체도 공개로 읽힌다. 시험 데이터만 올린다
- 로컬 자격 증명(dev 버킷 전용 토큰)은 gitignore된 로컬 설정(`.env` 또는 `application-local.yaml`)에만 둔다. 운영 값은 GitHub Secrets([deployment.md](../infra/deployment.md))
