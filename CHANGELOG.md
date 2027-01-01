## 2027-01-02 (2)

> 디자인 공통화 R3 웹 공연 화면 확인 결정 반영 (Specification#7, Frontend#221).

- `spec/client/design.md` — 웹 카드의 상태 문구는 포스터 아래쪽 그늘 위 글자, 여러 날 공연은 카드에도 끝나는 날 표시
- `spec/features.md`·`spec/policy/ux-policy.md` — 공연 목록 페이지 크기 웹 30건(앱 20건 유지)
- `spec/features.md` — 웹 캘린더 목록에서 여러 날 공연은 날마다 표시, 일정 없는 날 안내
- `spec/features.md` — 웹 캘린더 날짜 칸의 점은 최대 4개
- `spec/policy/ux-policy.md` — 웹 5xx는 화면 안 오류와 재시도, 동작 실패만 토스트

## 2027-01-02 (1)

> 최근 셋리스트 API 구현 확정 반영 (Specification#7, Backend#176 배포).

- `spec/api/concerts.md` — `GET /api/concerts/setlists/recent`에서 전에 조회가 실패한 후보를 다시 시도하는 순서와 조건 추가

## 2027-01-01 (2)

> 디자인 공통화 R3 웹 리디자인 계약 (Specification#7, G1 승인). 구현 전 계약을 먼저 반영한다.

- `spec/api/artists.md` — `GET /api/artists/{id}/concerts`에 `hasSetlist`, `links[].id`·`label`이 원문 값임을 정정
- `spec/client/design.md` — 상세 무대 티켓 오픈 시각 병기, 공연 상세의 지난 공연 표시, "담은 공연"·"지난 공연" 용어, 다음 내한 최대 5건, 공연 태그는 공연명만, 주황 점 색
- `spec/features.md` — 공연 목록 탭, 캘린더 점·월 전체 목록, 웹 MY 화면 분리, 가입 3단계, 임시 저장, 웹 홈 인기 공연 제외, 멘션 입력 방식(`@`·`/`)과 댓글 신고 문구 정정
- `spec/policy/ux-policy.md` — 웹 홈 섹션 구성 교체(히어로 캐러셀·인기 공연 삭제), "지난 공연" 용어
- `spec/client/post-content.md` — 웹 글쓰기 임시 저장
- `spec/api/concerts.md`·`my.md`·`releases.md`·`posts.md` — 다중 `status` 형식, 용어, EP 필터 불가, 삭제 댓글 닉네임 표시 설명

## 2027-01-01 (1)

> 최근 셋리스트 API 보완 (Specification#7). R2 배포 뒤 운영에서 홈 기본값 3건 요청에 1건만 반환됨을 확인. 구현 전 계약을 먼저 반영한다.

- `spec/api/concerts.md` — `GET /api/concerts/setlists/recent` 후보를 `size + 2`건에서 최대 20건으로 늘리고, `size`건이 찰 때까지 이어서 조회

## 2026-12-31 (3)

> 디자인 공통화 R2 Backend·Data 계약. 결정 기록 Specification#7. 구현 전 계약을 먼저 반영한다.

- `spec/api/concerts.md` — `GET /api/concerts/setlists/recent` 신규(최근 종료 공연 셋리스트 미리보기), `GET /api/concerts/popular`는 예정·진행 중만
- `spec/api/concerts.md` — `setlists/recent`의 동시 호출 2건·전체 대기 4초·실패 후 30초 재호출 차단 (구현 확정 반영)
- `spec/api/artists.md` — `GET /api/artists/{id}/concerts`에 `posterUrl`과 탭별 고정 정렬
- `spec/api/posts.md` — `PostSummary`에 `commentCount`. 사용 API 목록에서 트렌딩 태그를 빼고 인기글 게시판을 넣어 정정
- `spec/api/auth.md` — `GET /api/auth/me`에 `provider`·`createdAt`
- `spec/api/my.md` — `GET /api/me/concerts/history`에 `hasSetlist`
- `spec/api/_index.md` — 지원하지 않는 메서드는 405 `METHOD_NOT_ALLOWED`(기존 500)
- `spec/data/collectors/kopis.md` — 공연장명 중복 표기 정리 규칙
- `spec/features.md` — CON-03 종료·취소 제외, CON-05 셋리스트 미리보기

## 2026-12-31 (2)

> 디자인 공통화 R1 화면 확인 결정 반영 (Specification#7, App#44·Frontend#219). 사용자가 웹·에뮬레이터 화면을 보고 정한 16건.

- `spec/client/design.md` — 팔로우 버튼은 할 행동을 주요 버튼으로, 켜진 상태는 아이콘이 없으면 버튼 채움, "흰 바탕" 값은 레포별, 주황 값을 바탕 기준(밝은 바탕 `#C2410C`, 어두운 바탕·무대 `#FB923C`)으로 정정, 티켓팅 D-n은 3일 이내만 주황, "오늘"은 KST, 목록 첫 줄·공연 상세 무대 규칙(티켓 오픈 전이면 티켓 오픈 표시), 지난 공연을 옅게 하는 범위(섞인 목록만), 취소 공연은 옅게 하지 않고 티켓팅 D-n 숨김, 포스터 위 상태 라벨, "내한 예정" 칩·글자·필터 탭과 앱 섹션 날짜 예외, 음반 메타 요일 없음, 문의 상태 라벨 색
- `spec/client/design.md` — 티켓 오픈 전 공연은 목록에 "티켓 오픈 …" 하나만 표시, "티켓팅 D-n" 중복 표시 안 함
- 홈 인기 공연에서 취소·종료 공연 제외는 R2 Backend로 넘김 (Specification#7 댓글)

## 2026-12-31 (1)

> 디자인 공통화 R1 공통 디자인 기반 계약. 결정 기록 Specification#7. 구현 전 계약을 먼저 반영한다.

- `spec/client/design.md` — 신규. 웹·앱 공통 디자인 규칙: 잉크 행동색(라이트 검정·다크 흰색, 포스터 위 흰색·반투명 보조), 분홍 강조 폐지와 글자·아이콘 구분 방식, 주황은 티켓 오픈 전용, 공연 상태 문구, 내한 예정·음반 유형·중립 라벨, 웹 NEW 7일. 어드민 제외
- `spec/policy/ux-policy.md` — "공연 상태 배지 색상" 표를 상태 문구 규칙으로 교체
- `spec/features.md` — CON-02·CON-06 상태 배지 → 문구, ART-06 'Coming' 배지 → "내한 예정" 문구, REL-01~03 타입 배지 → 메타 문구, 웹 NEW 표시
- `CLAUDE.md` — `spec/client/` 설명에 공통 디자인 규칙 추가

## 2026-12-21

> 수집 봇 공연·아티스트 직접 등록 계약. 결정 기록 Specification#6. 구현 전 계약을 먼저 반영한다.

- `spec/policy/auth-policy.md` — "수집 봇 인증" 추가: `X-Bot-Key`, `BOT_API_KEY_HASH`, 봇 계정, 긴급 차단, 허용 API 13개(포스터 업로드 2개 포함)
- `spec/data/collector-bot.md` — 신규. 등록 조건과 순서, 정보·포스터 출처, 등록·수정 후 보고 규칙, 수정할 때 주의할 점
- `spec/data/scheduler.md` — KOPIS 공연과 기존 공연의 연결 규칙을 공연명·기간 완전 일치로 좁히고 제외·취소 공연 제외, 중복 의심 알림 추가
- `spec/data/erd.md` — V52: `concert.created_by`, 수집 봇 계정
- `spec/api/_index.md`·`spec/api/admin.md`·`spec/api/pipeline.md` — 봇 호출 가능 API 표시, 회원 목록 `provider`에 `service`
- `spec/api/uploads.md`·`spec/policy/image-policy.md` — 수집 봇은 `CONCERT_POSTER` 업로드만 허용, 봇 포스터 연결 규칙
- `spec/infra/deployment.md` — Backend secret `BOT_API_KEY_HASH`
- `spec/policy/constraints.md` — "KOPIS 단독 사용" 문구 수정
- 코드와 다르던 설명 정정: 공연 상태 갱신·신규 공연 탐지 시각과 방식(`scheduler.md`·`pipeline.md`·`features.md`·`kopis.md`), KOPIS 단건 수집 결과(`api/pipeline.md`·`matchers.md`), ADM-03 구현 상태(`features-admin.md`)

## 2026-12-24

> 수집 봇 직접 등록 Run 리뷰 반영 (Specification#6, Backend#169·Data#102 리뷰).

- `spec/policy/auth-policy.md` — `Authorization`과 함께 보내면 봇 인증 안 함, 형식이 틀린 해시는 봇 인증만 끔, 봇 계정 찾는 법, 대리 탈퇴 403, 요청 한도
- `spec/api/admin.md` — 봇 계정 대리 탈퇴 `FORBIDDEN`(403), 포스터 교체 시 이전 객체 삭제는 되돌릴 수 없음
- `spec/data/collector-bot.md` — 중복 확인을 공연명·기간으로(거절 공연은 아티스트 없음), 409·429 처리, 새 아티스트 판별, 아티스트 `links`·`imageUrl` 금지, 대기·제외·취소 공연 수정 금지, 기존 공연 아티스트 연결 추가, 포스터 교체 금지, 공연명·기간 변경 시 중복 확인, 릴리즈 수집 조건
- `spec/data/collector-bot.md` — G2 결정: 봇이 올린 포스터만 사용자 지시가 있을 때 봇이 내림, 수집 전에 이름·별칭(한·영·일)으로 기존 아티스트를 찾고 다른 MBID 중복 방지
- `spec/api/pipeline.md` — 수집 봇이 이미 있는 MBID를 수집하면 `success: false`, `reason: already_exists`, 기존 `artistId` (관리자 동작은 그대로)

## 2026-12-17

> 명세 디렉터리 구조 정리. 내용 변경 없음.

- `spec/infra.md` → `spec/infra/_index.md` — 인프라 개요를 `spec/api/_index.md`처럼 폴더 안으로 옮기고 상세 문서 링크를 같은 폴더 기준으로 수정. 최신 명세 날짜 2026-12-08로 갱신
- `spec/admin/features.md` → `spec/features-admin.md` — 파일 하나뿐인 `admin/` 폴더를 없애고 `features.md` 옆으로 이동
- `README.md`·`CLAUDE.md` — 옮긴 경로 반영, README `latest_spec` 배지 갱신, 로고를 G2 심볼 타일로 교체

## 2026-12-07 (2)

> 이미지 스토리지 도입 Run 2(이미지 적용) 계약. 결정 기록 Specification#5. 구현 전 계약을 먼저 반영한다. 회원 사진 업로드는 방침·약관 v1.3 시행일(2027-01-09) 0시에 서버 설정으로 자동 공개한다(G1 결정).

- `spec/client/post-content.md` — `image` 노드 추가(최상위, atom, attrs `src`·`width`·`height`). 게시글·공지당 10장, 같은 `src` 중복 금지, 업로드 소유·`purpose`·연결 상태 검증, 오류 코드 `CONTENT_IMAGE_INVALID`(400) 신설. 글자 수 0자, 메뉴 라벨 "사진", 사진 넣기·표시 규칙
- `spec/api/posts.md` — 작성·수정에 `CONTENT_IMAGE_INVALID`, 검사 순서에 사진 단계, 수정·삭제 시 사진 파기, `authorProfileImageUrl`을 게시글 상세·목록·인기·댓글 응답에 추가. 상세 비고의 `entityMentionChip`(본문 스키마에 없는 노드) 언급 삭제
- `spec/api/auth.md` — `GET /api/auth/me`에 `profileImageUrl`, `PUT·DELETE /api/auth/me/profile-image` 신설(`PROFILE_IMAGE_INVALID` 400), 탈퇴 시 프로필 사진 파기
- `spec/api/admin.md` — 공연 `posterUrl`은 `CONCERT_POSTER` 업로드 URL만(현재 값 유지·`""`는 등록이면 포스터 없음·수정이면 삭제, `CONCERT_POSTER_INVALID` 400), `imageUrls` deprecated(무시·응답 `[]`). 공지 사진 연결·파기. `DELETE /api/admin/users/{id}/profile-image` 신설, 회원 목록에 `profileImageUrl`
- `spec/api/concerts.md` — 공연 상세 `imageUrls` deprecated(항상 `[]`), `posterUrl` R2 이전 설명
- `spec/api/_index.md`·`spec/api/uploads.md` — 새 엔드포인트 3개, 연결 규칙 링크
- `spec/data/erd.md` — V50: `user.profile_image_url` 재추가, `image_upload.target_type`·`target_id`·인덱스. `concert_image` 사용 중단 표시
- `spec/policy/image-policy.md` — Data 포스터 키 `concerts/posters/data/{concert_id}/{UUID}.{ext}`, Data 포스터 GIF 허용, 연결 규칙, 공개 순서(①지금 배포 ②앱 출시 ③2027-01-09 자동 공개), 관리자 프로필 사진 삭제
- `spec/data/pipeline.md`·`spec/data/scheduler.md`·`spec/data/collectors/kopis.md` — 포스터 R2 이전(수집 직후 복사, 매일 04:50 `run_poster_migrate` 재시도, CLI `migrate-posters` 백필), `styurls` 수집 중단
- `spec/infra/deployment.md` — Data 레포 R2 Secrets 5개
- `spec/policy/image-policy.md`·`spec/api/auth.md`·`spec/client/post-content.md`·`spec/policy/ux-policy.md` — Run 2 리뷰 반영: 프로필 사진은 webp 인코딩 불가 시 JPEG, 사진 넣는 위치(커서가 있는 최상위 블록 뒤·빈 문단이면 그 자리), 사진 폭 단위(웹 px·앱 dp), 프로필 사진은 게시글 목록에 표시하지 않음, 앱 에디터의 읽을 수 없는 노드 보존 규칙, 공개 순서 ②의 iOS 범위(표시·편집만)
- `spec/policy/image-policy.md`·`spec/infra/architecture.md` — `img.comingg.com` 캐시를 Edge TTL 7일로 정하고, 삭제 후 캐시 잔존(최대 7일)을 받아들임. 캐시 퍼지 API는 쓰지 않고 권리자 즉시 차단 요청만 수동 퍼지 (Backend#161 리뷰)
- `spec/policy/image-policy.md`·`spec/client/post-content.md`·`spec/api/auth.md` — Backend#161 리뷰 반영: 연결할 때도 공개 시각 검사(공개 전 새 `PROFILE`·`POST` 업로드 거부), 쿼리·프래그먼트 붙은 `src` 거부
- `spec/data/pipeline.md` — Data#97 개발 버킷 실연동에서 발견: 포스터 내려받기에 `User-Agent` 지정(KOPIS가 python-requests 기본 UA에 400), `application/octet-stream` 응답은 파일 시그니처로 형식 판별(KOPIS `.jfif`)
- `spec/data/pipeline.md`·`spec/data/scheduler.md` — Data#97 리뷰 반영: 이전 대상에서 빈 문자열 `poster_url` 제외, 다운로드 타임아웃은 연결부터 끝까지 합계 30초, `image/jpg`를 jpeg로 취급
- `spec/api/uploads.md`·`spec/api/auth.md`·`spec/infra/deployment.md` — 회원 사진 업로드 공개 시각 `IMAGE_USER_UPLOAD_OPEN_AT`(기본 2027-01-09 00:00 KST): 전에는 `PROFILE`·`POST` 발급 403 `UPLOAD_NOT_OPEN`, `GET /api/auth/me`에 `imageUploadEnabled`
- `spec/features.md`·`spec/policy/ux-policy.md` — CON-02 포스터 출처·상세 이미지 제거, AUTH-02 프로필 사진, 이미지 처리 표에 프로필·게시글 사진

## 2026-12-07

> 이미지 스토리지 도입 Run 1(기반) 계약. 결정 기록 Specification#5, 구현 Backend#158·Frontend#193. 구현 전 계약을 먼저 반영한다. 개인정보처리방침·이용약관 v1.3은 2026-12-07 공지, 2027-01-09 시행 예정.

- `spec/api/uploads.md` — 신규. `POST /api/uploads`(presigned PUT URL 발급, `purpose` PROFILE·POST·NOTICE·CONCERT_POSTER, 10분 유효), `POST /api/uploads/{uploadId}/complete`(시그니처 확인·메타데이터 제거·공개 URL 반환, 멱등). 오류 코드 `UPLOAD_CONTENT_TYPE_NOT_ALLOWED`·`UPLOAD_SIZE_EXCEEDED`(400), `UPLOAD_NOT_FOUND`(404), `UPLOAD_OBJECT_MISSING`(400), `UPLOAD_LIMIT_EXCEEDED`(429, 회원별 24시간 100건)
- `spec/policy/image-policy.md` — 신규. R2 버킷·`img.comingg.com`, 객체 키 규칙, 제한값(jpg·png·webp, 회원 2MB·원본 20MB 클라이언트 거부, 관리자 10MB, 프로필 512×512, 게시글 10장·업로드 1건은 1개 글에만), 메타데이터 제거, 수명 주기(PENDING→COMPLETED→ATTACHED→DELETING, 미연결 24시간·매시 정리 배치 500건), 파기 시점, 공연 포스터 사용 기준, Spotify 이미지 제외
- `spec/api/_index.md` — 도메인 문서에 `uploads.md`, 전체 엔드포인트 목록에 업로드 API 2개 추가
- `spec/data/erd.md` — `image_upload` 테이블(V49 마이그레이션) 추가
- `spec/infra/architecture.md` — "이미지 스토리지 — Cloudflare R2" 절 추가(버킷·자체 도메인·CORS·BE/Data 토큰 분리·위치 힌트 `apac`)
- `spec/infra/deployment.md` — GitHub Secrets에 `R2_ACCOUNT_ID`·`R2_ACCESS_KEY_ID`·`R2_SECRET_ACCESS_KEY`·`R2_BUCKET`·`IMAGE_PUBLIC_BASE_URL` 추가
- `spec/overview.md` — 이미지 CDN "미정"을 Cloudflare R2 + `img.comingg.com`으로 확정
- `spec/policy/ux-policy.md` — 이미지 처리 정책 표를 실제 동작 기준으로 정정(없는 placeholder 파일 경로 제거, 아티스트 이미지 출처 Spotify, 프로필 이미지 CDN 문구를 Run 2 도입으로), `image-policy.md` 링크
- `spec/legal/privacy-policy.md` — v1.3 개정안(2026-12-10 공지, 2027-01-09 시행). 제1조 선택 항목 프로필 사진·게시글 첨부 사진·메타데이터 삭제·프로필 사진 공개, 제3조 탈퇴 시 프로필 사진 파기·미연결 사진 24시간 삭제, 제5조 Cloudflare, Inc. 처리 위탁과 국외 이전(사진 파일 저장·전송)
- `spec/legal/terms-of-service.md` — v1.3 개정안(같은 일정). 제2조 게시물에 첨부 사진 포함·"프로필 사진" 정의, 제6조 프로필 사진 금지 행위와 권리 침해 사진 금지(6호 신설, 이후 호 번호 한 칸씩 밀림), 제8조 제5항 프로필 사진 준용·탈퇴 시 삭제
- `CLAUDE.md` — 명세 파일 구성에 `spec/policy/image-policy.md` 추가
- `spec/api/uploads.md`·`spec/policy/image-policy.md` — Backend#158 리뷰 반영: presigned PUT에 `Content-Length` 서명(`size`는 정확한 바이트 수), PUT은 스테이징 키 `incoming/{UUID}`로 받고 complete가 검증·메타데이터 제거 후 최종 키에 기록(complete 뒤 재PUT으로 공개 객체를 덮어쓰지 못하게), 읽기는 상한까지만. JPEG 제거 대상에 APP13·COM·MPF·EOI 뒤 데이터 추가, 방향값만 담은 최소 APP1 재삽입. 구조가 깨진 이미지도 `UPLOAD_CONTENT_TYPE_NOT_ALLOWED`
- `spec/infra/architecture.md`·`spec/policy/image-policy.md` — Backend#158 재리뷰 반영: 공개 도메인 `img.comingg.com`의 `/incoming/*`를 Cloudflare WAF로 차단(검증 전 원본 비공개)
- `spec/legal/privacy-policy.md`·`spec/legal/terms-of-service.md` — 회원 차단 문구 누락 보정. Frontend bd4bf1e(2026-11-27)로 웹 v1.2 본문에만 들어간 문장을 명세(v1.3)에 반영: 약관 제9조 제5항(회원 차단)·제10조 제2항 차단 목록, 방침 제1조 생성 정보·처리 문장의 차단, 제3조 즉시 파기 항목의 차단 목록 (Frontend#193 작업 중 발견)
- `spec/policy/image-policy.md`·`spec/infra/architecture.md` — Run 1 R2 실연동 확인(Backend#158, dev 버킷) 후 운영 설정 확정: 사용량 알림을 Usage Based Billing(저장 용량 8GB)과 Billing budget alert($1) 두 가지로 명시, 개발 버킷 r2.dev 주소는 `incoming/`이 공개됨을 명시, 로컬 자격 증명 위치에 `.env` 추가, AI 크롤러 정책(Training `Disallow` + Bot Preference Sync, Search·Agent `Allow`) 추가
- `spec/legal/privacy-policy.md`·`spec/legal/terms-of-service.md` — v1.3 공지일을 2026-12-10에서 2026-12-07로 앞당김(부칙 날짜·문구). 시행일 2027-01-09는 유지(공지 후 30일 이상). 고지는 이메일(`POST /api/admin/policies`)로 한다

## 2026-11-30

> Backend#140(PR #155)은 미병합 상태로, BE 병합·배포는 2026-12-02(개인정보처리방침 v1.2 시행일) 이후 예정이다. Frontend#183·App#35 작업용으로 명세를 먼저 반영한다.

- `spec/api/auth.md` — Backend#140: `GET /api/auth/callback/{provider}`에 재가입 제한 리다이렉트(`error=REJOIN_RESTRICTED&rejoinAvailableAt=...`, 오프셋 없는 KST) 추가, 비고의 "코드명은 BE 구현 시 확정"을 `REJOIN_RESTRICTED`로 확정. `POST /api/auth/login/{provider}/token` 에러에 `REJOIN_RESTRICTED`(403, `rejoinAvailableAt` 포함) 추가
- `spec/policy/auth-policy.md` — Backend#140: PENDING 정책의 재가입 제한 자리표시를 `REJOIN_RESTRICTED`·`rejoinAvailableAt`으로 확정, "`REJOIN_RESTRICTED` 응답 형식" 섹션 신설. 식별자 보관에 `provider:provider_id` HMAC-SHA256·`withdrawn_identity` 테이블·관리자 대리 탈퇴 동일 적용·`WITHDRAWN_ID_HMAC_KEY` 명시, 보관 기간에 정지 기간 경과·미해제 회원은 일반 탈퇴 취급과 매일 04:00 KST 만료 해시 삭제 추가, 재가입 차단은 정지 중 탈퇴 기록만 대상임을 명시
- `spec/api/_index.md` — Backend#140: 에러 응답 예외 필드에 `REJOIN_RESTRICTED`의 `rejoinAvailableAt` 추가, 공통 403 행에 `REJOIN_RESTRICTED` 추가
- `spec/infra/deployment.md` — Backend#140: GitHub Secrets 목록에 `WITHDRAWN_ID_HMAC_KEY`(32바이트 이상 필수, 기본값 없음) 추가
- `spec/data/erd.md` — Backend#140: `withdrawn_identity` 테이블(V47 마이그레이션) 추가
- `spec/data/erd.md` — Backend#140: `setlist_track` 테이블·`setlist.attribution_url` 컬럼 삭제 반영(V48 마이그레이션, Backend#151·Data#96 후속). DDL·테이블 요약에서 제거하고 "V47 마이그레이션으로 삭제 예정" 표기 정리
- `spec/policy/auth-policy.md` — Backend#140: 정지·정지 해제·탈퇴 동시 처리 시 회원 행 락 규칙, 해시 형식(64자 16진수)·재탈퇴 시 행 누적, 정지 중 탈퇴 기록 여러 건이면 가장 늦은 만료를 안내함을 추가. "`USER_SUSPENDED`만 예외" 문구를 `REJOIN_RESTRICTED`와 맞게 정정(`spec/api/_index.md` 포함)

## 2026-11-26

- `spec/api/app.md` — App#35: 비고에 앱 동작 추가 — 시작 시 1회 조회, 조회 실패 시 업데이트를 요구하지 않고 계속 사용

## 2026-11-25

- `spec/api/app.md` — Backend#152: 앱 전용 API 문서 신규. `GET /api/app/version?platform={ANDROID|IOS}`(인증 불필요, 응답 `minVersionCode`) 추가, 누락·허용 밖 값(대소문자 구분) `INVALID_INPUT`(400), versionCode 규칙(`MAJOR*10000 + MINOR*100 + PATCH`)·환경 변수 `APP_MIN_VERSION_CODE_ANDROID`(기본 10000)·`APP_MIN_VERSION_CODE_IOS`(기본 0)로 관리
- `spec/api/_index.md` — Backend#152: 도메인별 문서에 `app.md` 링크, 전체 엔드포인트 목록에 `GET /api/app/version`(불필요) 추가
- `spec/legal/privacy-policy.md` — App#35: Android 앱 출시에 맞춰 v1.2 본문(시행일 2026-12-02·버전 유지)에 Firebase Analytics·Crashlytics 반영. 제1조 앱 자동 수집 항목·수집 방법, 제2조 4호 앱 오류 분석, 제3조 앱 자동 수집 정보 보유 기간, 제5조 Google LLC(Firebase) 처리 위탁과 개인정보의 국외 이전(미국, Analytics 2개월·Crashlytics 90일), 제8조 제목을 "쿠키 등 자동 수집 장치의 운영 및 거부"로 바꾸고 앱 "사용 통계 수집" 스위치 거부 방법(3·4항) 추가
- `spec/legal/terms-of-service.md` — App#35: v1.2 제2조 1호 "서비스" 정의에 웹 및 모바일 앱 명시
- 웹 정책 화면(Frontend#190 `src/constants/policy.js`)에 같은 문장으로 반영

## 2026-11-16

- `spec/api/concerts.md` — Backend#151: `GET /api/concerts/{id}/setlist` 데이터 출처를 DB 저장 트랙에서 요청 시점 setlist.fm API 조회 + Redis 12시간 캐시로 변경(응답 형태 유지). `sourceUrl`은 setlist.fm 응답 `url` 그대로(없으면 `null` → 클라이언트가 setlist.fm 홈으로 대체), 매칭 없음·setlist.fm 삭제(404)는 200 빈 결과(404 빈 결과도 캐시), `SETLIST_TEMPORARILY_UNAVAILABLE`(503) 추가
- `spec/data/erd.md` — Backend#151: `setlist`는 공연↔`setlist_fm_id` 매칭 용도(최신 `collected_at` 1건)로 설명 정정, `setlist_track` 테이블·`setlist.attribution_url` 컬럼 삭제 예정(Data#96 배포 후 V47) 표기
- `spec/infra/deployment.md` — Backend#151: GitHub Secrets 목록에 `SETLISTFM_API_KEY` 추가

## 2026-11-13

- `spec/api/my.md` — Backend#147: `GET /api/me/summary`(MY 요약: `followingCount`·`upcomingCount`·`nextConcert`·`historyCount`·`inProgressInquiryCount`) 섹션 추가, `GET /api/me/concerts/history` 응답에 `posterUrl`(nullable) 추가
- `spec/api/posts.md` — Backend#147: `GET /api/mentions/search`의 `type`을 선택·다중값으로 변경(생략 시 전 종류, 단일 type은 기존 동작). 여러 종류 검색의 `limit` 합산·`page=0`만 허용·접두 일치 우선 정렬·고정 페이지 값 명시, `type` 누락 400 제거
- `spec/api/_index.md` — Backend#147: 전체 엔드포인트 목록에 `GET /api/me/summary` 추가

## 2026-11-12

- `spec/api/_index.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. 요청 본문을 읽을 수 없을 때(JSON 문법 오류·타입 불일치·enum 허용 밖 값) `INVALID_INPUT`(400) 공통 규칙 추가
- `spec/api/auth.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. `PUT /api/auth/me`에 `NICKNAME_REQUIRED`(400, 공백)·`NICKNAME_DUPLICATE`(409, 다른 회원 사용 중) 추가
- `spec/api/my.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. `POST /api/inquiries`에 `INVALID_INPUT`(400) 행 추가(`ARTIST`·`CONCERT`·`SETLIST`인데 `targetId` 누락, `type` 허용 밖 값 등)
- `spec/api/calendar.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. `GET /api/calendar` 에러 섹션 추가(`month` 1~12 범위 밖 `INVALID_INPUT`)
- `spec/api/pipeline.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. `POST /api/admin/data/collect/artists/{id}/releases`의 `ARTIST_NOT_FOUND`를 `PIPELINE_NOT_FOUND`로 교체, `PIPELINE_CONFLICT`(409)·`PIPELINE_SERVER_ERROR`(500) 추가
- `spec/api/posts.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. 게시글 작성·수정 `INVALID_INPUT`에 `category` 허용 밖 값 포함, `POST /api/reports`에 `INVALID_INPUT` 행 추가(`targetType`·`targetId`·`reason` 누락, `targetType`·`reason` 허용 밖 값)
- `spec/api/admin.md` — Backend#142: 잘못된 입력의 500 응답을 400·409로 정정. 공연 상태 강제 변경·문의 상태 변경·신고 처리의 `status`, 정책 등록 `type`, 신고 처리 `suspend.reason`·회원 정지 `reason`의 `INVALID_INPUT` 설명에 허용 밖 값 포함

- `spec/api/my.md` — 문의 유형 DATA_REQUEST·FEEDBACK 명세 반영(코드 기준 동기화). `POST /api/inquiries`의 `type` 5종·`targetId` 조건부(ARTIST·CONCERT·SETLIST만 필수), `INQUIRY_ALREADY_PENDING`·`TARGET_NOT_FOUND`는 대상 있는 유형만 해당, 비고에 데이터 요청(INQ-05)·피드백(INQ-06) 추가. `GET /api/me/inquiries` 응답 `type` 5종, `GET /api/me/inquiries/exists`의 `type` 5종·DATA_REQUEST·FEEDBACK은 항상 `exists=false`
- `spec/api/admin.md` — 문의 유형 DATA_REQUEST·FEEDBACK 명세 반영(코드 기준 동기화). `GET /api/admin/inquiries`의 `type` 필터 5종, `GET /api/admin/inquiries/{id}` 응답 `targetId`는 DATA_REQUEST·FEEDBACK이면 `null` 가능
- `spec/data/erd.md` — 문의 유형 DATA_REQUEST·FEEDBACK 명세 반영(코드 기준 동기화). `inquiry.target_id` NOT NULL 제거, 변경 이력에 V23 행 추가
- `spec/features.md` — 문의 유형 DATA_REQUEST·FEEDBACK 명세 반영(코드 기준 동기화). INQ-05 데이터 요청·INQ-06 피드백 추가, 중복 재등록 제한은 INQ-01~03만 해당으로 보완
- `spec/policy/constraints.md` — 문의 유형 DATA_REQUEST·FEEDBACK 명세 반영(코드 기준 동기화). 문의 어뷰징 중복 1건 제한에서 데이터 요청·피드백 제외 명시
- `spec/policy/ux-policy.md` — 문의 유형 DATA_REQUEST·FEEDBACK 명세 반영(코드 기준 동기화). 문의 등록 비로그인 행 대상에 INQ-05~06 추가
- `spec/api/_index.md` — 전체 엔드포인트 목록의 문의 경로를 코드 기준으로 정정: `/api/inquiries/my` → `/api/me/inquiries`, `/api/inquiries/my/{id}` → `/api/me/inquiries/{id}`, 누락된 `GET /api/me/inquiries/exists`(PENDING 문의 존재 여부) 행 추가
- `spec/api/admin.md` — `GET /api/admin/inquiries` 응답 설명의 참조 경로를 `GET /api/inquiries/my` → `GET /api/me/inquiries`로 정정
- `spec/api/auth.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. 앱 인증 엔드포인트 4개(`POST /api/auth/login/nonce`, `POST /api/auth/login/{provider}/token`, `POST /api/auth/app/refresh`, `POST /api/auth/app/logout`) 섹션 추가, `GET /api/auth/login/{provider}`에 `INVALID_INPUT`(지원하지 않는 provider) 추가, `POST /api/auth/register` 필드 검증 에러를 `INVALID_INPUT`으로 정정(`TERMS_NOT_AGREED`는 `false`일 때만), `PATCH /api/auth/me/marketing`의 `agreedMarketing` 생략 시 `false` 처리 명시
- `spec/api/my.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. 다가오는 공연·관람 이력의 기본 정렬(`startDate` 오름차순·내림차순)과 PENDING·EXCLUDED 공연 제외 명시, 관람 이력 `endDate` non-null·날짜 형식 명시
- `spec/api/calendar.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. `endDate` non-null로 정정
- `spec/api/artists.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. 목록·상세·팔로잉 응답에 `koreanName` 추가, 상세 `followersCount` 타입 `long`, `name` 검색 대상에 `sortName` 추가, 공연 목록 `tab` 허용 밖 값 `INVALID_INPUT`·`endDate` non-null, 디스코그래피 `type` 값 검증 없음·`sort` 파라미터(기본 `firstReleaseDate,desc`)·응답 `type` nullable, 언팔로우는 `ARTIST_NOT_FOUND` 대신 `NOT_FOLLOWING`
- `spec/api/concerts.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. `q` 검색 대상에 아티스트 `sortName` 추가, `endDate` non-null, 인기 공연 정렬(상태 우선순위 후 `view_count`)·숨김 공연 제외, 상세 숨김 공연 `CONCERT_NOT_FOUND`, 별점 `score` 누락·범위 밖은 `INVALID_INPUT`·0.5 단위 위반만 `INVALID_RATING_SCORE`
- `spec/api/releases.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. `q` 검색 대상에 아티스트 `sortName` 추가, 응답 `type` nullable, 별점 에러를 `INVALID_INPUT`·`INVALID_RATING_SCORE`로 분리
- `spec/api/posts.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. 멘션 검색 인증 필요(USER·ADMIN)·타입별 정렬·매치 대상·숨김 공연 제외·`type` 오류 `INVALID_INPUT`, 백링크 `type`·`page`·`size` 오류와 RELEASE 조회 시 소속 트랙 태그 글 포함, 게시글 작성 검사 순서에 언급 카드 10개 초과 위치 명시, 최상위 댓글 정렬, 다른 게시글의 상위 댓글·삭제된 댓글 좋아요의 `COMMENT_NOT_FOUND`, 공지 상세에서 빠지는 공연 멘션 노드 범위(`entityMentionChip`·정수 아닌 `entityId` 포함)
- `spec/api/admin.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. `POST /api/admin/concerts`(공연 직접 등록) 섹션 추가, 아티스트 상세·수정에 `imageUrl`·`links` 추가, EXCLUDED·PENDING 목록 `koreanName` 추가·`matchedBy` 삭제, 공연 상세에 `artists`·`imageUrls`·수정에 `imageUrls` 추가, 상태 강제 변경의 `is_coming` 재계산 조건 정정·`reason` 미저장 명시, 확정 공연 범위에 CANCELLED 포함, 문의 상태 변경 `INVALID_INQUIRY_STATUS`, 공지 수정·신고 처리·정책 등록 `INVALID_INPUT` 보완, pipeline.md와 어긋나던 `/api/admin/data/**` 중복 섹션을 pipeline.md 참조로 대체
- `spec/api/pipeline.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. BE 엔드포인트별 Data 내부 호출 경로 표 추가, 검색에 `INVALID_INPUT`·`PIPELINE_TIMEOUT`, 수집에 `INVALID_INPUT`·`PIPELINE_SERVER_ERROR`·`PIPELINE_TIMEOUT` 추가, 아티스트 수집 409에 BE 락 포함
- `spec/api/_index.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. 전체 엔드포인트 목록에서 없는 경로(`/api/concerts/search`·`/api/concerts/following`·`/api/calendar/my`·`/api/releases/search`·`/api/my/history`) 삭제, 누락 경로(인증 7·공연 1·마이페이지 2·관리자 8) 추가, `/api/mentions/search` 인증 필요로 정정, 인증 열 표기·PENDING 허용 범위, 공통 상태 코드 표에 대표 code·429·500 추가, 매핑 없는 경로 404 무바디, 쓰기 API의 탈퇴 회원 `USER_NOT_FOUND` 공통 규칙, `imageUrl` 설명 정정·`avatarUrl` 매핑 삭제
- `spec/data/erd.md` — 명세 전수 점검: Backend 코드 기준 불일치 일괄 정정. `user` 컬럼·UNIQUE·부분 인덱스 갱신, V2에서 제거된 FK 표기 삭제, `artist.spotify_album_total`·`concert.ticket_open_at` 추가, `concert.kopis_id` NULL 허용, `artist_url` UNIQUE(artist_id, type), UNIQUE·인덱스 보완, `concert_artist_candidate.id` bigserial, enum 값 주석, 커뮤니티·약관·공지·신고·별점 테이블 11개 추가, 요약표에 Data 소유 표기·어드민 수동 후보 관리 명시, 변경 이력에 누락 마이그레이션(V2·V14·V16·V19·V20·V24~V46) 추가

## 2026-11-11


- `spec/api/admin.md`, `spec/api/posts.md` — 공지사항 `content`를 평문(String)에서 게시글과 같은 Tiptap JSON(Object)으로 변경(Cominggg/Backend#135). `POST·PATCH /api/admin/notices`에 `CONTENT_INVALID_FORMAT`·`CONTENT_TOO_LONG`(400) 추가, `POST`에 `INVALID_INPUT` 행 추가. `GET /api/notices/{id}`는 숨김·없는 공연 카드를 빼고, 관리자 상세는 저장된 본문을 그대로 줌
- `spec/client/post-content.md` — 공지사항도 같은 스키마를 씀을 명시하고 "공지사항" 섹션 신설(태그 저장 없음·카드 10개 제한 없음·숨김 공연 카드 작성 허용, 기존 평문 공지는 줄마다 문단으로 변환)
- `spec/api/posts.md`, `spec/client/post-content.md` — 본문 오류 코드를 게시글·공지 공통으로 `POST_CONTENT_INVALID_FORMAT` → `CONTENT_INVALID_FORMAT`, `POST_CONTENT_TOO_LONG` → `CONTENT_TOO_LONG`으로 이름 변경. 게시글 작성 검사 순서를 본문 스키마 → 길이 → 숨김 공연 → 대표 공연으로 정정
- `spec/api/posts.md` — 게시글 태그를 본문 언급 카드에서 BE가 추출하도록 변경(Cominggg/Backend#135). `POST /api/posts`·`PATCH /api/posts/{id}` 요청에서 `entityTags` 필드 삭제(보내도 무시), `PATCH`는 `content`를 보낼 때만 태그 전체 교체·`content` 수정으로 대표 공연 카드가 빠지면 대표 공연을 비움. `coverConcertId`·`POST_CONCERT_TAG_HIDDEN`·`POST_COVER_CONCERT_NOT_TAGGED` 기준을 본문 공연 카드로 정정. 작성·수정 에러에 `POST_CONTENT_INVALID_FORMAT`(400) 추가, `INVALID_INPUT`의 "`entityTags` 10개 초과" 사유 제거. 작성 검사 순서 명시. 상세·목록 응답 `entityTags`가 본문 카드 등장 순서임을 명시
- `spec/client/post-content.md` — 언급 카드 attrs 위반(필수 누락·타입 불일치·`TRACK` 외 `releaseGroupId` 값)과 고유 카드 10개 초과를 `POST_CONTENT_INVALID_FORMAT`으로 명시. `text` 외 노드의 `marks`는 BE가 지움(굵게 구간에 줄바꿈을 넣거나 줄바꿈이 포함된 구간에 굵게를 적용하면 에디터가 `hardBreak`에 마크를 붙이기 때문). 링크 `http`·`https` 접두어 대소문자 무관, 50,000자 JSON 길이는 정리 후 저장되는 JSON 기준, 본문 카드가 게시글 태그가 되고 응답 태그는 카드 등장 순서임을 명시
- `spec/features.md` — POST-01 태그를 본문 언급 카드 기준으로 정정
- `spec/features.md` — POST-01에 작성·수정 화면의 대표 공연 선택 규칙 추가(본문 공연 카드 2개 이상일 때만 노출·해제 없음, 미선택 시 첫 공연 카드 표시, 직접 고른 경우에만 `coverConcertId` 전송) (Cominggg/Frontend#181)

## 2026-11-10

- `spec/client/post-content.md` — 웹·앱 공통 게시글 본문 스키마 신설(Cominggg/Frontend#181, App#15, Backend#135 합의). 허용 노드(`heading` level 2·3, 목록·인용 1단계, `entityMentionCard`)·마크(`bold`·`strike`·자동 `link`), 언급 카드 attrs, 허용 밖 내용 처리(`POST_CONTENT_INVALID_FORMAT`, 허용 밖 attrs는 BE가 제거), 단축 입력·붙여넣기·메뉴 라벨, 표시 규칙, 본문 글자 수 계산식과 기준 케이스(BE `TiptapTextExtractor` develop 517fe7d) 정의
- `spec/api/posts.md` — `POST /api/posts`·`PATCH /api/posts/{id}`의 `content` 필드와 `POST_CONTENT_TOO_LONG` 설명에 본문 스키마 문서 링크 추가

## 2026-11-09

- `spec/api/posts.md` — 게시글 대표 공연 `coverConcertId` 추가(작성·수정 요청, 상세·`PostSummary` 응답. 수정 시 생략하면 유지·태그 교체로 빠지면 비움, 응답 태그에 없으면 `null`). 작성·수정 에러에 `POST_CONCERT_TAG_HIDDEN`(400, 숨김 공연 `EXCLUDED`·`PENDING` 태그)·`POST_COVER_CONCERT_NOT_TAGGED`(400) 추가, 수정 시 기존 저장 태그는 숨김이어도 허용. `PATCH /api/posts/{id}`의 `entityTags`를 선택(생략 시 기존 유지)으로 코드에 맞게 정정. 상세 본문에서 숨김·없는 공연 멘션 노드 제거, `entityTags`·트렌딩 태그·통합 검색 공연명 매치에서 숨김 공연 제외, 숨김 공연 백링크는 빈 페이지. 댓글 응답에 `isPostAuthor` 추가. `commentCount`를 삭제되지 않은 댓글·답글 수로 정정(소프트 삭제 시 감소) (Cominggg/Backend#144)
- `spec/features.md` — POST-01 대표 공연·숨김 공연 태그 차단, POST-04·05·09 숨김 공연 제외, POST-07 글쓴이 표시·댓글 수 기준 반영
- `spec/api/posts.md`, `spec/features.md` — `REVIEW`·`INFO` 카테고리의 엔티티 태그 1개 이상 필수 규칙 삭제(BE에 해당 검증이 없음). 작성·수정의 `entityTags`는 카테고리와 관계없이 선택이며 이 사유의 `INVALID_INPUT` 설명 제거, `PATCH /api/posts/{id}`의 "최종 `category` 기준 태그 검증" 비고 삭제 (Cominggg/Backend#144)

## 2026-10-30

- `spec/policy/auth-policy.md` — 정지 회원 쓰기 차단 범위를 "비회원과 같이 조회만 가능"으로 확대: 게시글·댓글 삭제, 추천·좋아요·별점 취소, 팔로우·언팔로우, 캘린더 추가·삭제, 문의 등록, 닉네임·마케팅 동의 변경도 `USER_SUSPENDED`(403). 탈퇴 후 다른 기기에 남은 Access Token으로 쓰기·수정·삭제 시 `USER_NOT_FOUND`(404) 행 추가 (Cominggg/Backend#139)
- `spec/api/posts.md`, `spec/api/concerts.md`, `spec/api/releases.md`, `spec/api/artists.md`, `spec/api/calendar.md`, `spec/api/my.md` — 게시글·댓글 삭제, 추천·좋아요 취소, 별점 삭제, 팔로우·언팔로우, 캘린더 추가·삭제, 문의 등록 에러에 `USER_SUSPENDED`(403) 추가
- `spec/api/auth.md` — `PUT /api/auth/me`, `PATCH /api/auth/me/marketing`, `POST /api/auth/register` 에러에 `USER_SUSPENDED`(403)·`USER_NOT_FOUND`(404, 탈퇴 회원) 추가
- `spec/features.md` — AUTH-01 정지 중 이용 범위를 조회만 가능으로 정정

## 2026-10-29

- `spec/policy/auth-policy.md` — BE 구현 반영(Cominggg/Backend#139): 정지 기간 경과 시 로그인 자동 해제, 정지 종료 시각 초 단위, 단독 정지·재정지 덮어쓰기, 정지 통지 메일 발송 시점·내용, 정지 회원 쓰기 차단 범위(삭제·취소는 허용), 정지 중 본인 탈퇴 차단(`USER_SUSPENDED`), 정지 회원 정책 변경 고지 대상 포함, `USER_SUSPENDED` 응답 형식(`suspendedUntil` 오프셋 없는 KST·영구 정지 `null`, `reason`) 섹션 신설. 탈퇴 시 `withdrawn_at` 기록·같은 소셜 계정 재로그인 시 새 PENDING 계정, Kakao Admin 키 연결 끊기·Apple revoke(커밋 후, 실패해도 탈퇴 유지), 이미 탈퇴한 회원 재요청 `USER_NOT_FOUND` 추가
- `spec/api/auth.md` — 정지 리다이렉트 `suspendedUntil`을 오프셋 없는 KST `yyyy-MM-ddTHH:mm:ss`로 정정, 앱 JSON의 영구 정지 `suspendedUntil=null` 명시, 기타 로그인 실패 `error=OAUTH2_FAILED` 추가, 정지 만료 자동 해제·탈퇴 회원 재로그인 시 새 계정 명시. `DELETE /api/auth/withdraw`에 에러(`USER_SUSPENDED` 403, `USER_NOT_FOUND` 404)와 provider_id 변경·Apple revoke·토큰 처리 비고 추가 (Cominggg/Backend#139)
- `spec/api/admin.md` — 회원 API 4종 신설(`GET /api/admin/users`, `POST·DELETE /api/admin/users/{id}/suspension`, `DELETE /api/admin/users/{id}`). `GET /api/admin/reports/{id}`에 `targetAuthorSuspended` 추가·`targetAuthorSuspendedUntil` 영구 정지 표기 확정, `PATCH /api/admin/reports/{id}/status`의 `suspend` 필드 확정과 에러(`REPORT_TARGET_NOT_FOUND`·`USER_NOT_FOUND`·`INVALID_INPUT`)·정지 후 삭제 순서 추가. 문의 목록 `userNickname` 탈퇴 회원 빈 문자열, 정책 고지 발송 대상(`ACTIVE`·`SUSPENDED`) 명시 (Cominggg/Backend#139)
- `spec/api/_index.md` — 에러 응답에 `USER_SUSPENDED` 예외 필드 명시, 전체 엔드포인트 목록에 관리자 회원 API 4종 추가
- `spec/api/posts.md` — 게시글 작성·수정·추천, 댓글 작성·좋아요, 신고 접수 에러에 `USER_SUSPENDED`(403) 추가, `GET /api/posts` `authorNickname` 탈퇴 회원 `null` 명시
- `spec/api/concerts.md`, `spec/api/releases.md` — 별점 등록·수정 에러에 `USER_SUSPENDED`(403) 추가
- `spec/admin/features.md` — ADM-05 BE 구현 완료·엔드포인트 반영, 신고 상세 정지 여부 노출. ADM-11 고지 대상 "ACTIVE 유저 전체" → "ACTIVE·SUSPENDED 회원 전체". ADM-13에 `suspend` 연동 명시
- `spec/features.md` — AUTH-01 정지 만료 자동 해제·정지 중 쓰기 제한, AUTH-03 정지 중 본인 탈퇴 불가 반영
- `spec/infra/deployment.md` — GitHub Secrets에 `KAKAO_APP_ID`·`KAKAO_ADMIN_KEY` 추가
- `spec/legal/operation-policy.md` — 공지 전 수정: 조치 종류에서 "경고"와 경고 통지(가입 이메일) 항목 삭제, 조치는 7일·30일·영구 정지로 한정(경고 도입 시 개정 절차로 추가). 신고자에게 처리 결과는 통지하지 않음(약관 제9조 제4항은 "정할 수 있습니다"라는 재량 규정이라 약관 수정 불요). 시행일 2026-11-09 유지 (Cominggg/Backend#139)
- `spec/legal/operation-policy.md` — 운영정책 신설(2026-11-02 공지, 2026-11-09 시행). 이용약관 제7조·제9조가 위임한 신고 처리 절차(접수일로부터 7일 이내 처리 원칙), 이용 제한 사유(신고 사유와 동일)와 조치(경고·7일·30일·영구, 불법 정보·음란물은 1회에도 영구 가능, 사유별 기준표 없이 관리자가 위반 정도·반복 여부로 판단), 반복 위반 판단 시 과거 조치 이력 고려, 통지(로그인 시 정지 안내·정지 메일), 이의신청(통지일로부터 7일 이내 이메일, 7일 이내 결과 통지), 정지 중 탈퇴 시 재가입 제한(2026-12-02 이후 탈퇴부터 적용), 개정 시 7일 전 공지 (Cominggg/Backend#139)
- `spec/legal/privacy-policy.md` — v1.2 개정(2026-11-02 공지, 2026-12-02 시행). 제1조 수집 항목의 "나이"를 실제 수집 항목인 "출생연도"로 정정하고 소셜 로그인 식별자·서비스 이용 과정 생성 정보(게시글·댓글, 평점, 신고 내역, 이용 제한 이력) 추가. 제2조 3호 부정 이용 방지에 재가입 남용·이용 제한 회피 방지 명시. 제3조 원칙에 탈퇴 시 즉시 파기 항목 열거(별점 포함), 소셜 로그인 식별자 보관(일반 탈퇴 30일, 정지 중 탈퇴는 30일과 정지 종료일 중 늦은 날, 영구 정지는 1년, 복원 불가 형태로 분리 보관) 예외 추가, 탈퇴 후 게시글·댓글 "탈퇴 회원" 표시 명시, 적용 대상이 아닌 "소비자 불만 또는 분쟁 처리 기록 3년(전자상거래법)" 삭제. 제5조 AWS 보유 기간을 제3조와 일치시킴. 제6조 파기 절차 추가. 제7조 이메일 탈퇴 요청 시 가입 이메일로 본인 확인. 부칙으로 개정 사유·시행일·적용례(시행일 이후 탈퇴자부터 식별자 보관) 명시
- `spec/legal/terms-of-service.md` — v1.2 개정(2026-11-02 공지, 2026-12-02 시행). 제4조 제3항에 정지 중 탈퇴자의 보관 기간 내 재가입 거부 사유 추가. 제7조에 조치 종류(경고·일시 정지·영구 정지), 세부 기준의 운영정책 위임, 사유·기간 통지(이메일·로그인 화면), 7일 이내 이의신청 절차 추가. 제8조 제2항 이용허락이 탈퇴 후 유지되는 게시물에도 유효하도록 수정. 제10조에 정지 회원의 이메일 탈퇴 요청, 탈퇴 시 삭제 항목, 게시물 "탈퇴 회원" 존치 및 탈퇴 전 삭제 안내, 새 계정 재가입 원칙 추가. 부칙 교체
- `spec/policy/auth-policy.md` — "탈퇴(INACTIVE) 후 재로그인 시 계정 재활성화" 문구를 새 계정 가입으로 정정, 정지 중 탈퇴자 재가입 거부 행 추가, `USER_SUSPENDED`에 정지 기간·사유 포함 명시, 다중 기기 정책에 정지 시 전체 세션 삭제 추가. "회원 정지 정책"·"회원 탈퇴 및 재가입 제한" 섹션 신설 (BE 반영 예정, Cominggg/Backend#139·#140)
- `spec/features.md` — AUTH-01 탈퇴 후 재가입·정지 계정 설명 갱신, AUTH-03 탈퇴 처리 범위(개인정보 즉시 파기, 별점 삭제, Kakao 연결 끊기, 게시글·댓글 "탈퇴 회원" 표시, 이메일 대리 탈퇴) 반영
- `spec/admin/features.md` — ADM-05에 회원 정지·해제(7일·30일·영구), 신고 처리와 함께 정지, 관리자 대리 탈퇴 추가, 우선순위 P2 → P1. ADM-13 비고의 "계정 정지는 범위 밖" 문구 정정
- `spec/api/auth.md` — 소셜 로그인 콜백 비고에 정지 기간·사유 포함과 재가입 제한 에러 추가, `DELETE /api/auth/withdraw` 비고에 탈퇴 처리 범위 반영 (엔드포인트·에러 코드 세부는 BE 구현 후 동기화)
- `spec/data/erd.md` — `user.profile_image_url` 컬럼 제거 반영(V20)
- `spec/legal/terms-of-service.md` — v1.2 제10조 제1항에 탈퇴 경로 3가지(설정 메뉴, 로그인 없이 볼 수 있는 웹 탈퇴 안내 페이지, 개인정보 보호책임자 이메일) 명시 (Google Play 계정 삭제 요구사항 대응, FE 요청)
- `spec/legal/privacy-policy.md` — v1.2 제7조에 웹 탈퇴 안내 페이지 안내 추가
- `spec/api/posts.md` — 댓글·답글 응답에 `isDeleted`(Boolean) 추가. `authorNickname=null`은 탈퇴 회원을 뜻하며 삭제 여부 판단에는 `isDeleted`를 사용하도록 정리(탈퇴 회원의 정상 댓글이 삭제 댓글로 보이던 문제) (BE 반영 예정, Cominggg/Backend#139)
- `spec/api/auth.md` — 소셜 로그인 콜백의 정지 리다이렉트 형식(`error=USER_SUSPENDED&suspendedUntil=...&reason=...`, 영구 정지면 `suspendedUntil` 생략, 자유 서술 사유는 URL 미포함) 및 앱 JSON 에러 필드 명시. `POST /api/auth/refresh`에 정지 회원은 `USER_SUSPENDED`(403, 정지 정보 포함) 반환 추가 (BE 반영 예정, Cominggg/Backend#139)
- `spec/api/admin.md` — `GET /api/admin/reports/{id}` 응답에 `targetAuthorId`·`targetAuthorNickname`·`targetAuthorSuspendedUntil` 추가, `PATCH /api/admin/reports/{id}/status`에 `suspend`(신고 처리와 정지를 한 트랜잭션으로) 추가 (BE 반영 예정, Cominggg/Backend#139, 필드 이름은 구현 후 동기화)
- `spec/admin/features.md` — ADM-05에 회원 검색(탈퇴하지 않은 회원만), 정지 사유 코드·상세 사유, 신고 처리 동시 정지 반영

## 2026-10-21

- `spec/api/concerts.md` — `GET /api/concerts`의 `status`를 여러 값(String[], 반복 파라미터 `status=UPCOMING&status=ONGOING`, OR 조합)으로 확장. 단일 값은 기존과 동일(하위 호환), 정의되지 않은 값은 `INVALID_INPUT`(400). `sort` 방향(`asc`·`desc`) 지정 방법과 동일 정렬 값의 `id` 오름차순 보조 정렬(페이지 간 중복·누락 없음) 명시 (Cominggg/Backend#137)

## 2026-10-20

- `spec/api/releases.md` — `GET /api/releases/{id}` 응답에 `artistKoreanName`(String?, 아티스트 `locale=ko` alias, 없으면 `null`) 필드 추가 (`artistName` 다음). 기존 구현 대비 명세 누락분 반영
- `spec/api/releases.md` — `GET /api/releases` 목록 응답(`content` 항목)에 `artistKoreanName`(String?, 아티스트 `locale=ko` alias, 없으면 `null`) 필드 추가 (`artistName` 다음, JSON 예시 포함). 기존 구현 대비 명세 누락분 반영
- `spec/api/calendar.md` — `GET /api/calendar` 응답의 `artistName`(String?)을 `artists`(Object[]: `id`·`name`·`koreanName`)로 정정. 기존 구현 대비 명세 누락분 반영
- `spec/api/my.md` — `GET /api/me/concerts/history` 응답(`content` 항목)의 `artistName`(String?)을 `artists`(Object[]: `id`·`name`·`koreanName`, 아티스트가 없으면 빈 배열)로 정정. 기존 구현 대비 명세 누락분 반영

## 2026-10-19

- `README.md`, `CLAUDE.md` — 관련 레포지토리 표에 모바일 앱 레포(Cominggg/App, Kotlin Multiplatform + Compose Multiplatform) 추가. 앱은 기존 API 명세를 그대로 사용하며 관리자 기능은 범위에서 제외(웹 유지). 앱 대응으로 BE 협의가 필요한 항목은 별도 이슈로 진행 (Cominggg/App#1)

## 2026-09-27

- `spec/policy/auth-policy.md` — "다중 기기 로그인 정책"의 BE 미반영 안내 문구("BE 반영 전까지 실제 동작은 사용자당 세션 1개") 제거. BE 구현 완료(Cominggg/Backend#131)
- `spec/policy/auth-policy.md` — 토큰 종류 claim(`typ=access`/`typ=refresh`) 구분 추가: Refresh Token은 `Authorization: Bearer`로 제출해도 인증되지 않음(로그아웃·세션 제거 후에도 서명이 유효한 Refresh Token이 만료 전까지 API 인증에 쓰이던 빈틈 차단). "재사용 감지" 항목 신설: 이미 회전된 Refresh Token 재제출 시 탈취로 간주해 해당 세션 즉시 폐기, 동시 refresh도 재사용으로 판정되므로 클라이언트 직렬화 필수. Refresh Token 회전 항목의 "동시 요청 1건만 성공" 문구를 재사용 감지 규칙으로 대체 (BE 반영 예정)
- `spec/api/auth.md` — `POST /api/auth/refresh` 비고에 재사용 감지 시 세션 폐기, Access Token 제출 시 `REFRESH_TOKEN_INVALID` 명시
- `spec/policy/auth-policy.md` — "다중 기기 로그인 정책" 섹션 신설: 동시 로그인 허용, 사용자당 최대 세션 5개(초과 시 가장 오래된 세션 제거), Refresh Token 회전 시 세션 식별자 유지·원자적 검증·교체(유예 구간 없음), 로그아웃은 현재 기기 세션만 종료, 탈퇴 시 전체 세션 삭제, 전체 기기 로그아웃 미제공. 로그아웃 행의 "서버 Refresh Token 블랙리스트 등록"을 실제 동작(Access Token 블랙리스트 + Refresh Token 삭제)으로 정정. 기존 구현이 사용자당 Refresh Token 1개만 저장해 새 기기 로그인 시 다른 기기가 로그아웃되는 문제를 FE 조사 중 발견해 정책을 확정함 (BE 반영 예정)
- `spec/api/auth.md` — `POST /api/auth/refresh`에 회전·세션 단위 검증·동시 요청 처리 비고 추가, `POST /api/auth/logout`을 현재 기기 세션만 종료하도록 정정(Cookie 없어도 200), `DELETE /api/auth/withdraw`에 전체 세션 삭제 명시

## 2026-09-21

- `spec/api/concerts.md` — 공연 별점 등록·수정(`PUT /api/concerts/{id}/rating`), 내 별점 조회(`GET /api/concerts/{id}/rating/me`), 별점 취소(`DELETE /api/concerts/{id}/rating`) 엔드포인트 신규 문서화. `CONCERT_NOT_ENDED`(400, 공연 상태가 ENDED가 아니면 등록·수정 거부) 에러 반영. `GET /api/concerts`·`GET /api/concerts/{id}` 응답에 `averageRating`·`ratingCount` 필드 추가
- `spec/api/releases.md` — 릴리즈 별점 등록·수정(`PUT /api/releases/{id}/rating`), 내 별점 조회(`GET /api/releases/{id}/rating/me`), 별점 취소(`DELETE /api/releases/{id}/rating`) 엔드포인트 신규 문서화 (상태 제약 없이 항상 등록 가능). `GET /api/releases`·`GET /api/releases/{id}` 응답에 `averageRating`·`ratingCount` 필드 추가
- `spec/api/_index.md` — 위 공연·릴리즈 별점 엔드포인트 6건을 전체 목록에 추가
- `spec/features.md` — CON-10(공연 별점 평가), REL-05(음악 별점 평가) 신규 추가 (모두 P1)

## 2026-09-19

- `spec/api/posts.md` — 인기글 카테고리(`GET /api/posts/popular-board`), 게시글·댓글 신고(`POST /api/reports`), 공지사항 공개 조회(`GET /api/notices`, `GET /api/notices/{id}`) 엔드포인트 신규 문서화
- `spec/api/admin.md` — 관리자 공지사항 CRUD(`GET/POST /api/admin/notices`, `GET/PATCH/DELETE /api/admin/notices/{id}`), 관리자 신고 처리(`GET /api/admin/reports`, `GET /api/admin/reports/{id}`, `PATCH /api/admin/reports/{id}/status`) 엔드포인트 신규 문서화. `deleteTarget=true` 시 신고 대상 게시글(물리 삭제)·댓글(소프트 삭제) 강제 삭제 동작 명시
- `spec/api/_index.md` — 위 8개 엔드포인트 행 추가 (게시판 섹션 3건, 관리자 섹션 8건 — 신고 생성 포함)
- `spec/features.md` — 게시판 섹션 상단 "신고 기능은 없다" 문구를 "게시글·댓글 신고 기능을 포함한다"로 정정. POST-10(인기글 카테고리)·POST-11(게시글·댓글 신고)·POST-12(공지사항 노출) 신규 추가 (모두 P1)
- `spec/admin/features.md` — ADM-12(공지사항 관리)·ADM-13(신고 목록 조회 및 처리) 신규 추가 (P1). 유저 계정 정지는 이번 기능 범위 밖(ADM-05로 유지, 별도 이슈)
- `spec/api/admin.md` — FE에서 신고자 식별 불가 문제 보고에 따라 `GET /api/admin/reports`·`GET /api/admin/reports/{id}` 응답에 `reporterNickname` 필드 추가

## 2026-09-18

- `spec/legal/terms-of-service.md` — 커뮤니티(게시글·댓글 작성/추천/신고), 공연·릴리스 평점 기능 도입 반영. 제2조에 "게시물"·"평점" 정의 추가, 제6조 이용자 의무에 명예훼손·불법정보 게시·허위 신고·평점 조작 금지 항목 추가, 제7조에 게시물 조치와 계정 제재 병과 근거 추가, 제8조(게시물의 관리 — UGC 저작권 귀속 및 이용허락 범위)·제9조(신고 및 처리) 신설, 제11조(저작권)·제12조(면책 조항)에 게시물·평점 관련 내용 반영. 부칙으로 개정 사유·시행일(공지일로부터 30일 후인 2026-10-18)·시행 전 임시 배포 시 적용 예외 명시
- `spec/legal/privacy-policy.md` — 위 기능 도입에 따라 수집 방법(제1조)에 커뮤니티·평점 관련 정보 처리 근거 추가, 제2조 3호에 "신고의 접수·처리" 목적 추가, 제3조 보유기간에 신고 접수·처리 기록(처리 완료일로부터 1년) 예외 항목 추가. 부칙으로 개정 사유·시행일(2026-10-18) 명시
- `spec/api/admin.md` — 정책 버전 등록 엔드포인트(`POST /api/admin/policies`) 신규 문서화. 등록 커밋 후 정책 알림 배치 자동 실행, `POLICY_VERSION_DUPLICATE`(409) 에러, 회원가입 시 시행 중인 정책 미등록 상태면 `POLICY_NOT_FOUND`로 실패하는 운영 제약 반영
- `spec/api/_index.md` — 전체 엔드포인트 목록의 관리자 섹션에 `POST /api/admin/policies` 행 추가
- `spec/admin/features.md` — ADM-11 "정책 변경 이메일 고지" 신규 추가 (P1). 정책 등록 → 배치 트리거 → 메일 발송·재시도, 회원가입 시 동의 이력 기록까지의 파이프라인 요약
- `spec/api/admin.md` — `POST /api/admin/policies`의 `requiresReconsent` 필드 제거. 기존 회원에 대한 정책 변경 고지는 하드 게이트(로그인 시 재동의 강제) 없이 `terms-of-service.md` 제3조 3항의 묵시적 동의 원칙만으로 처리하기로 확정 — 소비 로직 없는 필드였으며, 능동적 동의가 실제로 필요한 개정이 생기기 전까지는 재동의 플로우를 미구현 상태로 유지
- `spec/legal/privacy-policy.md` — 부칙에 적용례(3항) 신설. 신고·평점 기능은 아직 미구현 상태로, 해당 기능 관련 개인정보 처리 목적(제2조 3호)·보유기간(제3조)은 기능이 실제로 제공되는 시점부터 적용됨을 명시. 시행일(2026-10-18) 이전에 기능이 조기 제공될 경우 종전 방침의 일반 목적·보유기간을 따르도록 하여, `terms-of-service.md` 부칙 3항과 동일하게 법적 문서가 미구현 기능을 앞서 규율하는 공백을 보완

## 2026-09-15

- `spec/api/posts.md` — 게시판 API 전체를 실제 구현(main 병합 완료) 기준으로 갱신: `[예정]`·설계 확정 배너 제거. `GET /api/mentions/search`에 `type=TRACK`(앨범 내 개별 트랙 멘션) 추가, `page` 파라미터 도입·응답을 페이지네이션 형태로 변경(`limit` 기본값 10→20), 응답 카드에 `releaseGroupId`(TRACK 전용) 필드 추가. `GET /api/posts/{id}`·`GET /api/posts` 등 응답의 `entityTags`(`EntityTag`)에도 `releaseGroupId` 반영. `GET /api/posts/popular`·`GET /api/posts/trending-tags` 신규 엔드포인트 문서화. 답글 있는 댓글 삭제 정책을 소프트 삭제로 확정 반영(비고의 "BE 설계 시 확정 필요" 문구 제거). `title`(255자)·`entityTags`(10개)·댓글(500자) 길이 제한, 목록류 `size` 최대 100, 검색어 최소 2자, `content` JSON 50000자 제한 등 누락됐던 검증 규칙 보강. `GET /api/entities/{type}/{id}/posts`가 엔티티 존재 여부를 검증하지 않는다는(404 없음) 실제 동작 정정
- `spec/features.md` — 게시판 섹션 설계 확정 배너 제거. POST-02(엔티티 인라인 멘션)에 TRACK 타입 분리(2026-09-15) 반영, POST-04·POST-05에 트랙 포함 명시, POST-07(댓글) 삭제 정책·API 경로 확정 반영, POST-08(인기 게시글)·POST-09(트렌딩 태그) 신규 추가
- `spec/api/_index.md` — 게시판 섹션 설계 확정 배너 제거, `GET /api/posts/popular`·`GET /api/posts/trending-tags` 엔드포인트 행 추가

## 2026-09-11

- `spec/features.md` — POST-07 "게시글 댓글" 신규 추가 (P1). 게시판 섹션 상단의 "댓글·신고 기능은 없다" 문구를 "신고 기능은 없다(댓글은 POST-07 참고)"로 정정 — 게시글 상세 페이지 리디자인 논의 중 댓글 기능을 이 게시판(POST-01~06)에 포함하기로 확정
- `spec/api/posts.md` — 댓글 API 5종 신규 추가: 목록 조회(`GET /api/posts/{id}/comments`, 답글 1단계 중첩), 작성(`POST /api/posts/{id}/comments`), 삭제(`DELETE /api/comments/{commentId}`), 좋아요(`POST`/`DELETE /api/comments/{commentId}/like`). `GET /api/posts/{id}` 응답에 `commentCount` 필드 추가. 답글 있는 댓글의 삭제 처리 방식(하드/소프트)은 비고에 BE 협의 필요 항목으로 명시
- `spec/api/_index.md` — 전체 엔드포인트 목록의 게시판 섹션에 댓글 API 5종 추가

## 2026-09-10

- `spec/api/posts.md` — 신규 추가: 게시판(Post) API 9종 명세 (⚠️ 설계 확정, 구현 예정 — 이슈 #116, 브랜치 `feat/#116-post-board`). 멘션 자동완성(`GET /api/mentions/search`), 게시글 CRUD(`/api/posts`), 추천(`/api/posts/{id}/recommend`), 엔티티별 백링크(`GET /api/entities/{type}/{id}/posts`), 통합 검색(`GET /api/search`)
- `spec/api/_index.md` — 도메인별 문서 표·전체 엔드포인트 목록에 "게시판" 섹션 추가 (posts.md 링크)
- `spec/features.md` — POST-01~06 게시판 기능 명세 신규 추가 (P1~P2); ART-05(아티스트 게시판) 비고에 신규 게시판과의 관계 명시
- `spec/api/posts.md` — FE 리뷰 반영: `GET /api/posts` 목록 응답(`PostSummary`)에 `viewCount` 추가(백링크·통합검색에도 동일 적용); `GET /api/posts/{id}` 응답에 `isAuthor: Boolean` 추가(닉네임 문자열 비교 대신 본인 여부 판별용); `PATCH /api/posts/{id}`에 `category` 수정 지원 추가(선택 필드, 검증은 최종 category 기준); `POST`/`DELETE /api/posts/{id}/recommend` 응답에 `recommendCount` 포함

## 2026-09-06

- `spec/api/concerts.md` — `GET /api/concerts`에 `q`·`followedOnly`·`ticketOpenPending` 파라미터 추가, `sort` 허용 필드(`startDate`·`ticketOpenAt`) 명시 및 위반 시 400 반영; `GET /api/concerts/search`·`GET /api/concerts/following`는 위 엔드포인트로 통합되어 제거; `inCalendar`·`status` 동시 사용 시 우선순위가 있다는 기존 오기재를 AND 조합으로 정정
- `spec/api/concerts.md` — `GET /api/concerts`, `GET /api/concerts/{id}` 응답의 아티스트 필드를 `artistName`(단일 문자열, `confidence` 기준)에서 `artists`(배열, `{artistId, name, koreanName}[]`)로 정정 — `confidence` 컬럼은 이미 제거되어 다중 아티스트 배열 구조로 전환된 상태였음
- `spec/api/releases.md` — `GET /api/releases`에 `q` 파라미터 추가 및 `type`을 `Album`·`Single`만 허용하도록 변경(그 외 값은 400); `GET /api/releases/search`는 위 엔드포인트로 통합되어 제거
- `spec/api/artists.md` — `GET /api/artists`에 `sort` 파라미터 추가(`sortName`·`followerCount`, 동시 지정 시 400), 응답에 `followerCount` 필드 추가
- `spec/features.md` — ART-01 정렬 옵션 추가; CON-01 통합 필터 및 기본 정렬 방향(내림차순) 오기재 정정; CON-08·REL-04 검색 API 경로를 통합 엔드포인트로 갱신; REL-03 `type` 필터를 `Album`·`Single`로 정정, 해소된 "BE 경로 충돌" 비고 제거

## 2026-08-11

- `spec/legal/terms-of-service.md` — 브랜드 표기 "Coming" → "커밍" 전환 (제1조·제2조, 프론트엔드 실제 약관 텍스트와 동기화)
- `spec/legal/privacy-policy.md` — 브랜드 표기 "Coming" → "커밍" 전환 (도입부, 프론트엔드 실제 방침 텍스트와 동기화)
- `spec/overview.md` — 프로젝트 소개 문구를 "**커밍**(Coming)"으로 갱신 (공식 표시 브랜드명 변경 반영, 기술 레포지토리명은 변경 없음)

## 2026-07-04

- `spec/api/admin.md` — `POST /api/admin/concerts/{id}/candidates`, `DELETE /api/admin/concerts/{id}/candidates/{artistId}` 신규 추가 (PENDING 공연 후보 아티스트 관리); `POST /api/admin/concerts/{id}/artists`, `DELETE /api/admin/concerts/{id}/artists/{artistId}`에 `CONCERT_IS_PENDING(400)` 에러 추가 및 PENDING 공연 사용 불가 비고 반영
- `spec/admin/features.md` — ADM-02 비고 갱신: 후보 아티스트 보완 API를 `/candidates` 엔드포인트로 변경

## 2026-07-03

- `spec/data/pipeline.md` — 함수별 로직·예외 처리·외부 API 상세를 하위 문서로 분리한 인덱스로 재구성; 릴리즈 수집을 MusicBrainz+Cover Art Archive에서 Spotify 단독 방식으로, Wikipedia alias 수집을 로마자→한글 변환(`ja_romanize`)으로 코드 실체에 맞게 갱신; `prfcast` 기반 매칭 단계 폐기(현재는 title 구문 매칭 단일 전략) 반영
- `spec/data/scheduler.md` — 신규 추가: 잡별 cron 시각·진입점·의존관계, 체크포인트·복구 파일, CLI 커맨드, 내부 API(`api.py`) 동시 실행 가드 명세
- `spec/data/matchers.md` — 신규 추가: `has_match`·`match_concert`·`_phrase_match_title` 함수별 로직 명세
- `spec/data/error-handling.md` — 신규 추가: 재시도/백오프 정책, Spotify 429 밴 처리, 체크포인트 기반 재개, 로깅 규칙 명세
- `spec/data/collectors/musicbrainz.md` — 신규 추가: MusicBrainz 아티스트 수집 함수·API 요청/응답 상세 (Last.fm 인기도 필터는 코드에서 제거되어 명세에 미포함)
- `spec/data/collectors/release.md` — 신규 추가: Spotify 릴리즈 수집 함수·API 상세
- `spec/data/collectors/kopis.md` — 신규 추가: KOPIS 공연 수집 함수·API 상세
- `spec/data/collectors/setlist.md` — 신규 추가: setlist.fm 수집 함수·API 상세
- `spec/data/collectors/ja_romanize.md` — 신규 추가: 로마자→한글 alias 변환 규칙·함수 로직 상세
- `spec/data/collectors/artist_image.md` — 신규 추가: Spotify 이미지 수집·Client Credentials 인증 함수 상세

## 2026-07-03

- `spec/api/pipeline.md` — `POST /api/admin/data/collect/artists`, `POST /api/admin/data/collect/concerts`, `POST /api/admin/data/collect/concerts/{id}/setlist` 동기 처리로 전환: 응답 바디 없음 → 수집 결과 DTO 반환; `PIPELINE_NOT_FOUND`(404)·`PIPELINE_CONFLICT`(409) 에러 추가
- `spec/data/pipeline.md` — ⑤ 관리자 수집 함수 동기/비동기 분리: 아티스트·공연·셋리스트 수집은 동기(결과 반환), 릴리즈·커버아트는 비동기 유지

## 2026-07-01

- `spec/api/auth.md` — `PATCH /api/auth/me/marketing` 응답을 `200 OK`에서 `204 No Content`로 수정

## 2026-07-01

- `spec/api/auth.md` — `GET /api/auth/me` 응답에 `agreedMarketing: Boolean` 추가; `PATCH /api/auth/me/marketing` 엔드포인트 신규 추가
- `spec/api/admin.md` — `GET /api/admin/artists/{id}` 신규 추가 (alias 포함 단건 조회); `PUT /api/admin/artists/{id}` 요청 바디에 `aliases` 필드 추가·`debutDate` 제거
- `spec/admin.md` — ADM-01 비고 갱신: alias 편집(`GET/PUT /api/admin/artists/{id}`) 구현 완료 반영

## 2026-07-01

- `spec/api/releases.md` — `GET /api/releases`, `GET /api/releases/search` content[] 응답에 `spotifyId: String?` 추가 (`release_group.spotify_id`); `GET /api/releases/{id}` 최상위 및 `tracks[]`에 각각 `spotifyId` 추가 (`track.spotify_id`)
- `spec/api/artists.md` — `GET /api/artists/{id}/releases` content[] 릴리즈 레벨 및 `tracks[]`에 `spotifyId: String?` 추가

## 2026-06-30

- `spec/api/artists.md` — `GET /api/artists` 목록 응답에 `spotifyUrl: String?` 필드 추가 (Spotify URL 없으면 `null`)
- `spec/api/my.md` — `GET /api/me/inquiries/exists` 엔드포인트 추가: 문의 제출 전 PENDING 중복 여부 사전 확인
- `spec/api/concerts.md` — `GET /api/concerts/{id}/setlist` 응답에 `sourceUrl: String?` 필드 추가 (setlist.fm attribution URL); 비고 섹션 추가 (null 시 `https://www.setlist.fm/` 폴백)
- `spec/erd.md` — `setlist.attribution_url(text)` 컬럼 추가 (V21 마이그레이션)
- `spec/erd.md` — `concert_artist_candidate.matched_by` 컬럼 제거 (V22 마이그레이션)

## 2026-06-27

- `spec/api/auth.md` — 콜백 응답을 리다이렉트(`isNewUser` 쿼리 파라미터) 방식으로 갱신; `GET /api/auth/me` 응답 `avatarUrl` → `birthYear` 교체·`PENDING` 역할 추가; `PUT /api/auth/me` multipart → Query Parameter 방식으로 변경; `POST /api/auth/register`(회원가입 완료), `GET /api/auth/check-nickname`(닉네임 중복 검사) 엔드포인트 신규 추가
- `spec/auth-policy.md` — PENDING 역할 정책 추가: 신규 가입·탈퇴 후 재가입·SUSPENDED 차단 처리 흐름 명세
- `spec/features.md` — AUTH-01 PENDING 역할 분기·SUSPENDED 차단·재가입 플로우 반영; AUTH-02 프로필 이미지 업로드 제거; AUTH-04 회원가입 완료(온보딩) 신규 추가 (P0)

## 2026-06-25

- `spec/api/my.md` — history `artistName` 설명에서 `confidence=HIGH` 기준 제거 (V15 마이그레이션으로 `concert_artist.confidence` 컬럼 삭제됨)
- `spec/features.md` — ART-06 배지 노출 조건, CON-06 매칭 기준에서 confidence 관련 설명 제거

## 2026-06-24

- `spec/api/artists.md` — `GET /api/artists`에 `isComing`·`following` 쿼리 파라미터 추가; 세 파라미터 조합 필터 지원 비고 반영
- `spec/api/my.md` — 마이페이지 API 전체 경로 `/me/*`로 변경: `GET /api/me/concerts/upcoming`(신규), `GET /api/me/concerts/history`, `GET /api/me/inquiries`, `GET /api/me/inquiries/{id}`
- `spec/api/calendar.md` — `GET /api/calendar/my` 섹션 제거 (`/api/me/concerts/upcoming`으로 이관)
- `spec/features.md` — MY-01 필터 기준 `endDate < 오늘`로 명시, MY-03 API 경로·ONGOING 포함 설명 갱신

## 2026-06-18

- `spec/api/admin.md` — `GET /admin/concerts/pending` 응답에 `ticketOpenAt`·`bookingLinks` 필드 추가
- `spec/api/admin.md` — `PUT /admin/concerts/{id}/approve` optional request body (`ticketOpenAt`, `bookingLinks`) 명세 추가
- `spec/admin.md` — ADM-02 PENDING 목록 응답 필드 및 승인 동시 설정 동작 명시

## 2026-06-17

- `spec/api/admin.md` — `PUT /api/admin/concerts/{id}` `ticketOpenAt` null 전달 시 기존 값 초기화(null-reset) 동작 명세 추가
- `spec/admin.md` — ADM-07 수정 가능 필드에 `ticketOpenAt` 추가 및 null-reset 동작 명시

## 2026-06-17

- `spec/api/concerts.md` — `ticketOpenAt` 필드 전체 응답에 추가; `GET /api/concerts/ticketing` 엔드포인트 신규 추가 (티켓 오픈 예정 공연 조회, `following` 파라미터 지원)
- `spec/api/calendar.md` — `CalendarEntry`에 `type`(`CONCERT`|`TICKETING`) 및 `ticketOpenAt` 필드 추가; 캘린더 응답에 티켓팅 일정 통합 설명 반영
- `spec/api/admin.md` — `GET /api/admin/concerts/{id}` 응답 및 `PUT /api/admin/concerts/{id}` 요청 바디에 `ticketOpenAt` 필드 추가
- `spec/features.md` — CON-09 티켓 오픈 예정 공연 조회 신규 추가; CAL-01 티켓팅 일정 통합 반영; ADM-07 `ticketOpenAt` 수정 지원 반영

## 2026-06-16

- `spec/api/releases.md` — `GET /api/releases/search` `q` 선택 파라미터로 변경; `type`(`Album`·`Single` 허용, 그 외 400), `following`(팔로우 아티스트 필터) 파라미터 추가; `following=true` 시 Bearer 토큰 필요 비고 추가
- `spec/api/_index.md` — 전체 엔드포인트 목록에 `GET /api/concerts/search`, `GET /api/releases/search` 추가
- `spec/features.md` — REL-04 `q` 선택 파라미터로 변경, `type`·`following` 조합 지원 명세 반영

## 2026-06-15
- `spec/api/releases.md` — `GET /api/releases/search` 엔드포인트 신규 등록 (릴리즈명·트랙명·아티스트명·alias 검색, `q` 필수)
- `spec/features.md` — REL-04 음악 검색 기능 신규 추가 (P1)

- `spec/api/concerts.md` — `GET /api/concerts`에 `inCalendar` 파라미터 추가 및 `status` 우선순위 비고 반영; `GET /api/concerts/search` 엔드포인트 신규 등록 (공연명·아티스트명·alias LIKE 검색, `q` 필수)
- `spec/api/releases.md` — `GET /api/releases`에 `following` 파라미터 추가 (팔로우 아티스트 필터); 정렬 설명 `releaseDate DESC NULLS LAST` 갱신
- `spec/features.md` — CON-01 내 캘린더 필터(`inCalendar=true`) 추가; CON-08 공연 검색 기능 신규 추가 (P1); REL-03 `following=true` 필터 및 NULLS LAST 정렬 명세 반영
- `spec/api/concerts.md` — `GET /api/concerts/search`에 `status` 파라미터 추가 (상태별 필터 지원)
- `spec/api/releases.md` — `GET /api/releases` `following=true` 비고 수정: `type` 필터 동시 적용 가능
- `spec/features.md` — REL-03 `following=true` 동작 명세 수정: `type` 필터 병행 적용 허용

## 2026-06-12

- `spec/api/admin.md` — `GET /api/admin/concerts/{id}` (EXCLUDED 포함 단건 조회), `DELETE /api/admin/concerts/{id}/artists/{artistId}` (아티스트 매핑 제거) 엔드포인트 신규 추가
- `spec/admin.md` — ADM-10 EXCLUDED 공연 관리 흐름 갱신: 공연 수정 폼 단건 조회 및 아티스트 제거 단계 추가

- `spec/api/admin.md` — `GET /api/admin/concerts/excluded` · `GET /api/admin/artists` 엔드포인트 신규 추가; `PUT /api/admin/concerts/{id}/state` status 허용값에 `EXCLUDED` 추가 및 비고 갱신; `POST /api/admin/concerts/{id}/artists` 비고에 EXCLUDED 공연 적용 가능 명시
- `spec/admin.md` — ADM-01 비고: DB 아티스트 검색 API 추가 반영; ADM-04 비고: 복원 시 `is_coming` 자동 갱신 명시; ADM-10 EXCLUDED 공연 관리 기능 신규 추가

## 2026-06-11

- `spec/api/admin.md` — `GET /api/admin/data/search/artists` · `GET /api/admin/data/search/concerts` 응답에 `url` 필드 추가
- `spec/api/pipeline.md` — `GET /api/admin/data/search/artists` · `GET /api/admin/data/search/concerts` 응답에 `url` 필드 추가

## 2026-06-08

- `spec/api/admin.md` — `POST /api/admin/artists`(수동 등록), `POST /api/admin/concerts`(수동 등록), `DELETE /api/admin/concerts/{id}`(삭제) 제거; `POST /api/admin/concerts/{id}/artists` 설명 수정 (`concert_artist_candidate` → `concert_artist` 직접 저장); Data 파이프라인 엔드포인트 전체 `spec/api/pipeline.md`로 분리
- `spec/api/pipeline.md` — **신규** BE↔Data 파이프라인 연동 API 명세 파일. 검색 2종(`GET /api/admin/data/search/artists`, `GET /api/admin/data/search/concerts`), 수집 트리거 4종(`POST /api/admin/data/collect/artists`, `POST /api/admin/data/collect/concerts`, `.../artists/{id}/releases`, `.../concerts/{id}/setlist`) 포함
- `spec/api/_index.md` — 관리자 엔드포인트 목록 정리(수동 등록·삭제 제거, pending/approve/reject/artists 추가); Data 파이프라인 연동 섹션 신규 추가; 도메인별 문서 표에 pipeline.md 추가
- `spec/api.md` — Data 파이프라인 연동 파일 링크 추가
- `spec/admin.md` — ADM-01 비고: 수동 등록 제거, 수집 트리거 방식으로 대체 반영; ADM-03 비고: BE 구현 제거; ADM-08 비고: BE 구현 제거; ADM-09 기능명·설명 확장 (검색 2종 + 수집 4종)
- `spec/pipeline.md` — 섹션 ⑤ 갱신: `search_artists`, `search_concerts`, `collect_artist_initial` 함수 추가; BE 엔드포인트 참조 링크 추가

## 2026-06-07

- `spec/erd.md` — `concert_artist.confidence·matched_by` 컬럼 제거; `concert_artist_candidate` 테이블 추가 (파이프라인 매칭 후 어드민 검토 큐)
- `spec/api/admin.md` — `GET /api/admin/concerts/pending`, `PUT .../approve`, `PUT .../reject`, `POST .../artists` 4개 PENDING 검토 엔드포인트 추가; Data 파이프라인 트리거 3종(`POST /api/admin/data/collect/*`) 추가
- `spec/admin.md` — ADM-02 PENDING 검토 큐 BE 구현 반영; ADM-09 Data 파이프라인 수집 트리거 기능 추가
- `spec/pipeline.md` — 매칭 흐름 PENDING 큐 방식으로 갱신 (`concert_artist_candidate` 임시 저장 → 어드민 승인 후 `concert_artist` 확정); `confidence` 기반 노출 기준 제거; `is_coming` 동기화 조건 갱신


## 2026-06-04

- `spec/erd.md` — release_group·track 테이블 V12 재구성 반영: spotify_id 추가, mbid NOT NULL 제약 제거, release_group.total_tracks·track.disc_number·track.explicit 컬럼 추가

## 2026-06-03

- `spec/api/releases.md` — type 표기 UPPER_CASE → Pascal Case(`Album`/`Single`) 통일; `GET /api/releases/{id}` 응답에 `totalTracks` 추가; `tracks[]`에 `discNumber`·`explicit` 추가

## 2026-06-02


## 2026-05-30

- `spec/erd.md` — fetch_attempted_at 컬럼 setlist → concert로 이동, 변경 이력 수정

## 2026-05-28

- `spec/api/concerts.md` — `GET /api/concerts/{id}` 응답 필드 갱신: `thumbnailUrl` 제거, `posterUrls: String[]` → `posterUrl: String?`, `imageUrls: String[]` 추가 (`concert_image` 테이블)
- `spec/erd.md` — artist.image_url 컬럼 추가, concert_image 테이블 추가 및 관계 요약·변경 이력 반영

## 2026-05-27

- `spec/pipeline.md` — `artist.debut_date` 컬럼 제거 반영 (MusicBrainz `life-span.begin` 신뢰도 문제)
- `spec/pipeline.md` — Last.fm 월간 리스너 기준 아티스트 필터 정책 추가 (`LASTFM_MIN_LISTENERS`, 기본 1,000)
- `spec/pipeline.md` — 릴리즈 저장 순서 Album → EP → Single 명시

## 2026-05-24

- `spec/api/my.md` — `GET /api/my/history` `artistName` 타입 `String` → `String?` 수정 및 `confidence=HIGH` 기준 비고 추가

## 2026-05-23

- `spec/api/my.md` — `GET /api/my/history` BE 구현 완료 (MY-01 다녀온 공연, `my` 패키지 신규)

## 2026-05-23

- `spec/api/concerts.md` — `GET /api/concerts/popular` BE 반환 건수 10건 명시; `GET /api/concerts/stats` month 범위 초과 시 400 반환 정책 추가

## 2026-05-23

- `spec/admin.md` — ADM-03·04·07·08 BE 구현 완료 표시 추가
- `spec/api/admin.md` — `bookingLinks[].name`·`bookingLinks[].url` 필수 여부 Y로 수정; `bookingLinks` null/빈 배열 정책 명시

## 2026-05-22

- `spec/api/releases.md` — `tracks[].length_ms` → `tracks[].lengthMs` (camelCase 통일)
- `spec/api/admin.md` — `POST /api/admin/concerts`, `PUT /api/admin/concerts/{id}/state` status 영어 통일
- `spec/api/uploads.md` — complete에 `UPLOAD_STORAGE_UNAVAILABLE`(503) 에러 추가, R2 호출 타임아웃(1회 15초)과 클라이언트 complete 타임아웃 45초 초과 권장 비고
- `spec/data/erd.md` — V51: `concert_image` 테이블 삭제 (CREATE 블록·설명 행 제거, FK 안내·변경 이력 수정)
- `spec/api/admin.md`·`spec/api/concerts.md`·`spec/data/pipeline.md`·`spec/data/collectors/kopis.md` — `concert_image` 문구를 테이블 삭제에 맞게 수정 (`imageUrls`는 deprecated·빈 배열로 유지)
- `spec/infra/architecture.md` — R2 표에 호출 타임아웃 추가
