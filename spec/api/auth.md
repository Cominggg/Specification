# 인증 API

---

## GET /api/auth/login/{provider}

**용도**: OAuth 2.0 소셜 로그인 페이지로 리다이렉트합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `provider` | String | Y | `google` \| `kakao` |

### 응답

OAuth 제공자 로그인 페이지로 302 리다이렉트.

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 지원하지 않는 provider (`google`·`kakao` 외) |

---

## GET /api/auth/callback/{provider}

**용도**: OAuth 콜백을 처리하고 토큰을 발급합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `provider` | String | Y | `google` \| `kakao` |

### 응답

Refresh Token을 HttpOnly Cookie에 설정한 뒤 아래 URL로 302 리다이렉트.

```
{redirectBaseUri}?isNewUser=true|false
```

정지 계정이면 토큰을 발급하지 않고 아래 URL로 리다이렉트한다.

```
{redirectBaseUri}?error=USER_SUSPENDED&suspendedUntil=2026-12-09T00:00:00&reason=SPAM
```

| 쿼리 파라미터 | 타입 | 설명 |
|--------------|------|------|
| `suspendedUntil` | String | 정지 종료 시각. 오프셋 없는 KST `yyyy-MM-ddTHH:mm:ss`(앱 JSON 응답과 같은 형식). 영구 정지면 생략 |
| `reason` | String | 정지 사유 코드. 신고 사유(`ReportReason`)와 같은 값: `SPAM` \| `ABUSE` \| `SEXUAL` \| `ILLEGAL` \| `COPYRIGHT` \| `PRIVACY` \| `ETC`. 자유 서술 사유는 URL에 넣지 않고(GA4가 전체 URL을 수집) 정지 통지 메일에만 담는다 |

앱(JSON 응답)은 에러 응답에 같은 이름의 `suspendedUntil`(영구 정지면 `null`)·`reason` 필드를 담는다(`policy/auth-policy.md` "`USER_SUSPENDED` 응답 형식").

정지 중 탈퇴한 회원이 보관 기간 안에 다시 가입하려 하면 계정을 만들지 않고 아래 URL로 리다이렉트한다.

```
{redirectBaseUri}?error=REJOIN_RESTRICTED&rejoinAvailableAt=2027-01-01T12:00:00
```

| 쿼리 파라미터 | 타입 | 설명 |
|--------------|------|------|
| `rejoinAvailableAt` | String | 다시 가입할 수 있는 시각(식별자 보관 만료 시각). 오프셋 없는 KST `yyyy-MM-ddTHH:mm:ss`(`suspendedUntil`과 같은 형식). 항상 포함 |

앱(JSON 응답)은 에러 응답에 같은 이름의 `rejoinAvailableAt` 필드를 담는다(`policy/auth-policy.md` "`REJOIN_RESTRICTED` 응답 형식").

그 밖의 로그인 실패는 `{redirectBaseUri}?error=OAUTH2_FAILED`로 리다이렉트한다.

| 쿼리 파라미터 | 타입 | 설명 |
|--------------|------|------|
| `isNewUser` | Boolean | `true`: PENDING 역할 (신규 가입 또는 탈퇴 후 새 계정으로 재가입) / `false`: 기존 사용자 |

### 비고

- Refresh Token은 HttpOnly Cookie에 설정 (7일 만료)
- `isNewUser=true` → FE는 회원가입 완료 페이지로 이동, `POST /api/auth/register` 완료 후 Access Token 발급
- `isNewUser=false` → FE는 `POST /api/auth/refresh` 호출 후 홈으로 이동
- SUSPENDED 계정 로그인 시 OAuth2 인증 단계에서 차단, `USER_SUSPENDED` 에러로 실패 핸들러 호출(위 정지 리다이렉트 형식 참고). 정지 종료 시각이 지난 계정은 이 로그인에서 자동 해제되어 정상 로그인된다
- 탈퇴한 회원이 같은 소셜 계정으로 로그인하면 새 PENDING 계정으로 가입된다(`isNewUser=true`)
- 정지 중 탈퇴한 회원이 보관 기간 내 로그인하면 신규 계정 생성 직전에 가입을 거부하고 `REJOIN_RESTRICTED`로 실패 핸들러 호출(위 재가입 제한 리다이렉트 형식 참고). 일반 탈퇴 회원은 보관 기간 중에도 새 계정으로 가입된다

---

## POST /api/auth/login/nonce

**용도**: 앱 소셜 로그인(Google·Apple)용 1회용 nonce를 발급합니다.

### 요청

별도 바디 없음.

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `nonce` | String | 1회용 nonce (Base64URL). 5분 안에 한 번만 사용 가능 |

### 비고

- Google·Apple SDK 로그인 요청에 이 값을 nonce로 넣어야 하며, ID Token의 `nonce` 클레임이 미발급·만료·재사용이면 `POST /api/auth/login/{provider}/token`이 `SOCIAL_TOKEN_INVALID`

---

## POST /api/auth/login/{provider}/token

**용도**: 앱이 소셜 SDK로 받은 토큰을 검증해 로그인하고 Access/Refresh Token을 발급합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `provider` | String | Y | `google` \| `kakao` \| `apple` |

**Content-Type**: `application/json`

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `token` | String | Y | Google ID Token \| Kakao Access Token \| Apple identityToken |
| `authorizationCode` | String | 조건부 | `apple`일 때 필수 |

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `accessToken` | String | Access Token |
| `refreshToken` | String | Refresh Token (새 기기 세션) |
| `isNewUser` | Boolean | `true`: PENDING 역할(회원가입 완료 필요) / `false`: 기존 사용자 |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 지원하지 않는 provider, `apple`인데 `authorizationCode` 누락, `token` 공백 |
| `SOCIAL_TOKEN_INVALID` | 401 | 소셜 토큰 검증 실패, nonce 불일치·재사용, Apple authorizationCode와 identityToken 사용자 불일치 |
| `USER_SUSPENDED` | 403 | 정지 중인 회원. 에러 응답에 `suspendedUntil`·`reason` 포함 ([auth-policy.md](../policy/auth-policy.md) "`USER_SUSPENDED` 응답 형식") |
| `REJOIN_RESTRICTED` | 403 | 정지 중 탈퇴한 소셜 계정의 보관 기간 내 신규 가입 시도(Google·Kakao·Apple 공통). 에러 응답에 `rejoinAvailableAt` 포함 ([auth-policy.md](../policy/auth-policy.md) "`REJOIN_RESTRICTED` 응답 형식") |
| `SOCIAL_PROVIDER_UNAVAILABLE` | 502 | 소셜 제공자 일시 장애 |

### 비고

- Google·Apple은 `POST /api/auth/login/nonce`로 받은 nonce가 토큰에 담겨 있어야 한다

---

## POST /api/auth/refresh

**용도**: Refresh Token으로 Access Token을 재발급합니다.

### 요청

Cookie에서 Refresh Token 자동 추출 (별도 바디 없음).

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `accessToken` | String | 새 Access Token |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `REFRESH_TOKEN_EXPIRED` | 401 | Refresh Token 만료 — 재로그인 필요 |
| `REFRESH_TOKEN_INVALID` | 401 | 유효하지 않은 Refresh Token |
| `USER_SUSPENDED` | 403 | 정지된 회원. 에러 응답에 `suspendedUntil`(영구 정지면 `null`)·`reason` 포함 |

### 비고

- 호출마다 Refresh Token을 회전(새 값으로 교체)하고 `Set-Cookie`로 새 Refresh Token을 내려준다. 이전 Refresh Token은 즉시 사용 불가
- 세션(기기) 단위로 검증·교체하며 다른 기기 세션에는 영향이 없다 (`policy/auth-policy.md` "다중 기기 로그인 정책")
- 이미 회전된 Refresh Token이 다시 제출되면(재사용) 해당 세션을 폐기하고 `REFRESH_TOKEN_INVALID` — 해당 기기 재로그인 필요. 같은 Refresh Token으로 동시에 요청해도 재사용으로 판정되므로 클라이언트는 refresh 호출을 직렬화해야 한다
- Access Token(`typ=access`)을 Cookie에 넣어 호출하면 `REFRESH_TOKEN_INVALID`
- 정지 중인 회원이면 `REFRESH_TOKEN_INVALID` 대신 `USER_SUSPENDED`(정지 정보 포함)를 반환한다. 정지 시 모든 세션이 삭제되므로 정상 흐름에서는 정지 후 첫 refresh에서 발생한다

---

## POST /api/auth/app/refresh

**용도**: 앱에서 Refresh Token으로 Access Token을 재발급합니다.

### 요청

**Content-Type**: `application/json`

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `refreshToken` | String | Y | Refresh Token |

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `accessToken` | String | 새 Access Token |
| `refreshToken` | String | 회전된 새 Refresh Token (이전 값은 즉시 사용 불가) |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | `refreshToken` 누락·공백 |
| `REFRESH_TOKEN_EXPIRED` | 401 | Refresh Token 만료 — 재로그인 필요 |
| `REFRESH_TOKEN_INVALID` | 401 | 유효하지 않은 Refresh Token |
| `USER_SUSPENDED` | 403 | 정지된 회원. 에러 응답에 `suspendedUntil`(영구 정지면 `null`)·`reason` 포함 |

### 비고

- 회전·재사용 감지 규칙은 `POST /api/auth/refresh`와 같다

---

## POST /api/auth/logout

**용도**: 로그아웃 처리 및 토큰을 무효화합니다. **(인증 필요)**

### 요청

별도 바디 없음.

### 응답

`200 OK` (바디 없음)

### 비고

- Cookie의 Refresh Token으로 현재 기기 세션을 식별해 해당 세션만 삭제 (다른 기기 세션 유지)
- Refresh Token Cookie가 없거나 유효하지 않아도 `200 OK` (세션은 TTL 만료로 정리)
- 현재 Access Token 블랙리스트 등록
- Refresh Token Cookie 삭제

---

## POST /api/auth/app/logout

**용도**: 앱 로그아웃 처리. **(인증 필요 — USER·ADMIN·PENDING)**

### 요청

**Content-Type**: `application/json` (바디 선택)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `refreshToken` | String | N | 현재 기기 세션의 Refresh Token |

### 응답

`200 OK` (바디 없음)

### 비고

- 현재 Access Token 블랙리스트 등록
- `refreshToken`이 본인 세션이면 그 세션만 삭제. 없거나 유효하지 않아도 `200 OK` (세션은 TTL 만료로 정리)

---

## DELETE /api/auth/withdraw

**용도**: 회원 탈퇴 처리합니다. **(인증 필요)**

### 요청

별도 바디 없음.

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `USER_SUSPENDED` | 403 | 정지 중인 회원. 본인 탈퇴 불가 — 운영 이메일로 요청하면 관리자 대리 탈퇴(`DELETE /api/admin/users/{id}`). 에러 응답에 `suspendedUntil`·`reason` 포함 |
| `USER_NOT_FOUND` | 404 | 이미 탈퇴한 회원 |

### 비고

- 개인정보(이메일·닉네임·출생연도·마케팅 동의) 즉시 파기, 연관 데이터(별점, 캘린더, 팔로우, 문의) 함께 삭제
- 프로필 사진은 커밋 직후 R2 객체와 업로드 기록을 삭제한다(관리자 대리 탈퇴 포함). 게시글 본문 사진은 게시글과 함께 남는다 ([image-policy.md](../policy/image-policy.md) "파기")
- `provider_id`를 `withdrawn:{id}`로 바꿔 같은 소셜 계정으로 재로그인하면 새 PENDING 계정으로 가입된다(종전 계정 재활성화 없음)
- 게시글·댓글은 삭제하지 않고 작성자를 "탈퇴 회원"으로 표시(작성자 닉네임 `null`)
- Kakao 가입자는 Admin 키로 연결 끊기(unlink), Apple 가입자는 토큰 revoke를 탈퇴 커밋 후 호출. 실패해도 탈퇴는 유지
- 현재 Access Token 블랙리스트 등록, Refresh Token Cookie 삭제
- 시행일(2026-12-02) 이후 탈퇴부터 소셜 로그인 식별자 HMAC 해시를 보관 기간 동안 별도 보관(`auth-policy.md` "회원 탈퇴 및 재가입 제한")
- 해당 사용자의 모든 기기 세션(Refresh Token) 삭제

---

## GET /api/auth/me

**용도**: 로그인한 사용자의 프로필 정보를 조회합니다. **(인증 필요 — USER·ADMIN·PENDING)**

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 사용자 ID |
| `nickname` | String? | 닉네임 (PENDING 상태일 때 null 가능) |
| `birthYear` | Integer? | 출생연도 (PENDING 상태일 때 null) |
| `role` | String | `USER` \| `ADMIN` \| `PENDING` |
| `agreedMarketing` | Boolean | 마케팅 수신 동의 여부 (미동의 또는 PENDING 상태이면 `false`) |
| `profileImageUrl` | String? | 프로필 사진 URL (`https://img.comingg.com/profiles/...`). 없으면 `null` |
| `imageUploadEnabled` | Boolean | 회원 사진 업로드(`PROFILE`·`POST`) 공개 여부. `false`면 웹·앱이 프로필 사진 등록·게시글 사진 넣기 버튼을 숨긴다 ([image-policy.md](../policy/image-policy.md) "공개 순서") |
| `provider` | String | 가입에 쓴 소셜 로그인. `google` \| `kakao` \| `apple` |
| `createdAt` | String | 계정 생성 일시 (ISO 8601). 첫 소셜 로그인 시각이라 가입 완료 시각과 다를 수 있다 |

```json
{
  "id": 1,
  "nickname": "라이브덕후",
  "birthYear": 1995,
  "role": "USER",
  "agreedMarketing": true,
  "profileImageUrl": null,
  "imageUploadEnabled": false,
  "provider": "google",
  "createdAt": "2026-09-08T10:00:00"
}
```

---

## PUT /api/auth/me

**용도**: 닉네임을 수정합니다. **(인증 필요)**

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `nickname` | String | N | 닉네임 (최대 20자) |

### 응답

`GET /api/auth/me` 응답과 동일 구조.

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `NICKNAME_REQUIRED` | 400 | 닉네임이 공백 |
| `NICKNAME_TOO_LONG` | 400 | 닉네임 20자 초과 |
| `NICKNAME_DUPLICATE` | 409 | 다른 회원이 사용 중인 닉네임 (자신의 현재 닉네임과 같으면 통과) |
| `USER_SUSPENDED` | 403 | 정지 중인 회원. 에러 응답에 `suspendedUntil`·`reason` 포함 ([auth-policy.md](../policy/auth-policy.md) "`USER_SUSPENDED` 응답 형식") |
| `USER_NOT_FOUND` | 404 | 탈퇴한 회원(탈퇴 직후 다른 기기에 남은 Access Token으로 요청) |

---

## PUT /api/auth/me/profile-image

**용도**: 프로필 사진을 등록하거나 바꿉니다. **(인증 필요 — USER·ADMIN)**

사진은 먼저 [uploads.md](uploads.md)로 `purpose=PROFILE` 업로드를 마친 뒤, `complete` 응답의 `url`을 보냅니다. 클라이언트는 512×512px 정사각형 webp(인코딩할 수 없으면 JPEG)로 만들어 올립니다 ([image-policy.md](../policy/image-policy.md) "제한값").

### 요청

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `imageUrl` | String | Y | `complete` 응답 `url` |

### 응답

`GET /api/auth/me` 응답과 동일 구조.

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | `imageUrl` 누락·공백 |
| `PROFILE_IMAGE_INVALID` | 400 | 쓸 수 없는 업로드 (공개 이미지 도메인이 아님, 없는 업로드, 다른 회원의 업로드, `purpose`가 `PROFILE`이 아님, 완료되지 않았거나 이미 다른 곳에 연결됨, 공개 시각 전) |
| `FORBIDDEN` | 403 | 가입 미완료(PENDING) 회원 |
| `USER_SUSPENDED` | 403 | 정지 중인 회원. 에러 응답에 `suspendedUntil`·`reason` 포함 |
| `USER_NOT_FOUND` | 404 | 탈퇴한 회원 |

### 비고

- 새 업로드를 이 회원의 프로필에 연결(`ATTACHED`)하고, 이전 프로필 사진은 커밋 직후 삭제합니다.
- 현재 프로필 사진과 같은 URL을 보내면 아무것도 바꾸지 않고 200을 돌려줍니다.
- 프로필 사진은 게시글·댓글 작성자 옆에 다른 회원에게 공개됩니다 ([posts.md](posts.md) `authorProfileImageUrl`).

---

## DELETE /api/auth/me/profile-image

**용도**: 프로필 사진을 지웁니다. **(인증 필요 — USER·ADMIN)**

### 응답

`GET /api/auth/me` 응답과 동일 구조 (`profileImageUrl`은 `null`).

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `USER_NOT_FOUND` | 404 | 탈퇴한 회원 |

### 비고

- 정지 중인 회원도 지울 수 있습니다 (등록·변경만 막음).
- 사진이 없어도 200을 돌려줍니다(멱등). 지운 사진은 커밋 직후 삭제합니다.

---

## PATCH /api/auth/me/marketing

**용도**: 마케팅 수신 동의 여부를 변경합니다. **(인증 필요)**

### 요청

**Content-Type**: `application/json`

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `agreedMarketing` | Boolean | Y | 마케팅 수신 동의 여부. 필드를 생략하면 검증 에러 없이 `false`로 처리된다 |

### 응답

`204 No Content` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `USER_SUSPENDED` | 403 | 정지 중인 회원. 에러 응답에 `suspendedUntil`·`reason` 포함 ([auth-policy.md](../policy/auth-policy.md) "`USER_SUSPENDED` 응답 형식") |
| `USER_NOT_FOUND` | 404 | 탈퇴한 회원(탈퇴 직후 다른 기기에 남은 Access Token으로 요청) |

---

## POST /api/auth/register

**용도**: 회원가입을 완료하고 USER 역할의 Access Token을 발급합니다. **(인증 필요 — PENDING)**

### 요청

**Content-Type**: `application/json`

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `nickname` | String | Y | 닉네임 (최대 20자) |
| `birthYear` | Integer | Y | 출생연도 |
| `agreedTerms` | Boolean | Y | 이용약관 동의 (반드시 `true`) |
| `agreedPrivacy` | Boolean | Y | 개인정보처리방침 동의 (반드시 `true`) |
| `agreedMarketing` | Boolean | N | 마케팅 정보 수신 동의 (선택) |

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `accessToken` | String | USER 역할 Access Token (30분 만료) |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 닉네임 누락·공백·20자 초과, `birthYear` 누락, `agreedTerms`·`agreedPrivacy` 누락(`null`) |
| `TERMS_NOT_AGREED` | 400 | `agreedTerms` 또는 `agreedPrivacy`가 `false` |

| `NICKNAME_DUPLICATE` | 409 | 닉네임 중복 |
| `USER_SUSPENDED` | 403 | 정지 중인 회원. 에러 응답에 `suspendedUntil`·`reason` 포함 ([auth-policy.md](../policy/auth-policy.md) "`USER_SUSPENDED` 응답 형식") |
| `USER_NOT_FOUND` | 404 | 탈퇴한 회원(탈퇴 직후 다른 기기에 남은 Access Token으로 요청) |

---

## GET /api/auth/check-nickname

**용도**: 닉네임 중복 여부를 확인합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `nickname` | String | Y | 확인할 닉네임 |

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `available` | Boolean | `true`: 사용 가능 / `false`: 중복 |
