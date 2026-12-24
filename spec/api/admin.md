# 관리자 API (ROLE_ADMIN)

모든 엔드포인트는 `ROLE_ADMIN` 권한이 필요합니다. 일반 사용자 접근 시 `403` 반환. 일부 아티스트·공연 API는 수집 봇(`ROLE_BOT`)도 호출할 수 있습니다 ([auth-policy.md](../policy/auth-policy.md) "수집 봇 인증").

---

## GET /api/admin/artists

**용도**: DB에 등록된 아티스트를 이름(별칭 포함)으로 검색합니다. EXCLUDED 공연에 아티스트를 수동 연결할 때 `artistId` 확인 용도입니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `name` | String | Y | — | 검색할 아티스트명 (대소문자 무시, 별칭 포함 부분 일치) |
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 아티스트 ID |
| `name` | String | 아티스트명 |

### 비고

- `GET /api/admin/data/search/artists`(MusicBrainz 외부 검색)와 다름 — DB 등록 아티스트 전용

---

## GET /api/admin/artists/{id}

**용도**: 어드민 전용 아티스트 단건 조회. alias를 포함한 편집 폼 초기값 로드에 사용합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 아티스트 ID |

### 응답

`200 OK`

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 아티스트 ID |
| `name` | String | 아티스트명 |
| `imageUrl` | String? | 아티스트 이미지 URL |
| `aliases.ja` | String[] | 일본어 alias 목록 (없으면 `[]`) |
| `aliases.en` | String[] | 영어 alias 목록 (없으면 `[]`) |
| `aliases.ko` | String[] | 한국어 alias 목록 (없으면 `[]`) |
| `links` | Object[] | 외부 링크 목록 (없으면 `[]`) |
| `links[].type` | String | 링크 종류 (아티스트당 type 중복 불가) |
| `links[].url` | String | 링크 URL |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `ARTIST_NOT_FOUND` | 404 | 존재하지 않는 아티스트 |

---

## PUT /api/admin/artists/{id}

**용도**: 아티스트 정보를 수정합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 아티스트 ID |

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `name` | String | N | 아티스트명 |
| `sortName` | String | N | 정렬용 이름 |
| `aliases` | Object | N | locale별 alias 목록. 미전달 시 변경 없음 |
| `aliases.ja` | String[] | N | 일본어 alias 목록. 빈 배열 `[]` 전달 시 전체 삭제, 배열 전달 시 교체 |
| `aliases.en` | String[] | N | 영어 alias 목록. 빈 배열 `[]` 전달 시 전체 삭제, 배열 전달 시 교체 |
| `aliases.ko` | String[] | N | 한국어 alias 목록. 빈 배열 `[]` 전달 시 전체 삭제, 배열 전달 시 교체 |
| `imageUrl` | String | N | 이미지 URL. 생략·`null`이면 변경 없음, 빈 문자열 `""`이면 삭제 |
| `links` | Object[] | N | 외부 링크 목록. 생략·`null`이면 변경 없음, 배열 전달 시 전체 교체(`[]`이면 전체 삭제) |
| `links[].type` | String | Y | 링크 종류 (배열 안에서 중복 불가) |
| `links[].url` | String | Y | 링크 URL |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `ARTIST_NOT_FOUND` | 404 | 존재하지 않는 아티스트 |
| `INVALID_INPUT` | 400 | `links[]`의 `type`·`url` 공백, 또는 `type` 중복 |

### 비고

- `aliases` 필드 자체를 미전달하면 alias 변경 없음
- `aliases.ja` 등 각 locale 필드는 항상 세 필드 모두 전송 권장
- 공백 문자열은 저장되지 않음 (서버에서 필터링)

---

## GET /api/admin/concerts/excluded

**용도**: EXCLUDED 상태의 공연 목록을 조회합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 공연 ID |
| `title` | String | 공연명 |
| `startDate` | String | 시작일 (`YYYY-MM-DD`) |
| `endDate` | String | 종료일 (`YYYY-MM-DD`) |
| `venueName` | String | 공연장명 |
| `posterUrl` | String? | 포스터 URL |
| `artists` | Object[] | 연결된 아티스트 목록 |
| `artists[].artistId` | Long | 아티스트 ID |
| `artists[].name` | String | 아티스트명 |
| `artists[].koreanName` | String? | 한국어 alias (ko alias가 없으면 `null`) |

### 비고

- `rejectConcert()`로 EXCLUDED된 공연은 `concert_artist`가 삭제되어 `artists` 빈 배열로 반환

---

## GET /api/admin/concerts/pending

**용도**: 관리자 검토 대기 중인 PENDING 상태 공연 목록을 조회합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 공연 ID |
| `title` | String | 공연명 |
| `startDate` | String | 시작일 (`YYYY-MM-DD`) |
| `endDate` | String | 종료일 (`YYYY-MM-DD`) |
| `venueName` | String | 공연장명 |
| `posterUrl` | String? | 포스터 URL |
| `ticketOpenAt` | String? | 티켓 오픈 일시 (ISO 8601 datetime, 미입력 시 `null`) |
| `bookingLinks` | Object[] | 예매 링크 목록 (없으면 `[]`) |
| `bookingLinks[].name` | String | 예매처 이름 |
| `bookingLinks[].url` | String | 예매처 URL |
| `candidates` | Object[] | 후보 아티스트 목록 |
| `candidates[].artistId` | Long | 아티스트 ID |
| `candidates[].name` | String | 아티스트명 |
| `candidates[].koreanName` | String? | 한국어 alias (ko alias가 없으면 `null`) |

---

## POST /api/admin/concerts

**용도**: KOPIS 연동 없이 공연을 직접 등록합니다. 상태는 날짜로 계산합니다(`today < startDate` → `UPCOMING`, `today ≤ endDate` → `ONGOING`, 그 외 `ENDED`). 아티스트는 매핑하지 않으므로 `POST /api/admin/concerts/{id}/artists`로 따로 연결합니다.

### 요청

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `title` | String | Y | 공연명 (공백 불가) |
| `cast` | String | N | 출연진 |
| `startDate` | String | Y | 시작일 (`YYYY-MM-DD`) |
| `endDate` | String | Y | 종료일 (`YYYY-MM-DD`) |
| `venueName` | String | Y | 공연장명 (공백 불가) |
| `posterUrl` | String | N | 포스터 이미지 URL. `purpose=CONCERT_POSTER` 업로드의 `complete` 응답 `url`만 받는다 (아래 "포스터 URL 규칙") |
| `imageUrls` | String[] | N | **deprecated.** 보내도 무시한다 (공연 상세 이미지 기능 제거, Specification#5) |
| `price` | String | N | 가격 정보 |
| `ticketOpenAt` | String | N | 티켓 오픈 일시 (`yyyy-MM-ddTHH:mm:ss`) |
| `bookingLinks` | Object[] | N | 예매처 링크 목록 |
| `bookingLinks[].name` | String | Y | 예매처 이름 |
| `bookingLinks[].url` | String | Y | 예매처 URL |

### 응답

`201 Created`

```json
{ "concertId": 1 }
```

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 필수 필드 누락·공백, `bookingLinks[]`의 `name`·`url` 공백 |
| `CONCERT_POSTER_INVALID` | 400 | `posterUrl`이 쓸 수 없는 값 (아래 "포스터 URL 규칙") |
| `CONCERT_ALREADY_EXISTS` | 409 | `title`·`startDate`·`endDate`가 모두 같은 공연이 이미 있음 |

### 비고

- 요청한 관리자 또는 수집 봇의 회원 번호를 `concert.created_by`에 저장한다. 응답에는 넣지 않는다

### 포스터 URL 규칙

`POST /api/admin/concerts`·`PUT /api/admin/concerts/{id}`의 `posterUrl`에 공통으로 적용한다.

| 보낸 값 | 처리 |
|------|------|
| 생략·`null` | 등록: 포스터 없음. 수정: 기존 값 유지 |
| `""` (빈 문자열) | 등록: 포스터 없음(생략·`null`과 같음). 수정: 포스터 삭제. 이전 포스터 객체는 커밋 직후 삭제 (권리자 삭제 요청 대응) |
| 현재 저장된 값과 같은 URL | 그대로 유지 (외부 URL이 아직 R2로 옮겨지지 않은 공연을 다른 필드만 고칠 때) |
| `CONCERT_POSTER` 업로드 `url` | 요청한 관리자 또는 수집 봇 본인이 올렸고 완료(`COMPLETED`)됐으며 다른 공연에 연결되지 않은 업로드여야 한다. 이 공연에 연결(`ATTACHED`)하고, 이전 포스터가 R2 객체(`img.comingg.com/concerts/posters/...`)면 커밋 직후 삭제(되돌릴 수 없음) |
| 그 밖의 값 (외부 URL 등) | 400 `CONCERT_POSTER_INVALID` |

---

## GET /api/admin/concerts/{id}

**용도**: 관리자 전용 공연 단건 조회. EXCLUDED·PENDING을 포함한 모든 status의 공연을 조회합니다. 공연 수정 폼 데이터 로드에 사용합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

### 응답

`200 OK`

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 공연 ID |
| `title` | String | 공연명 |
| `cast` | String? | 출연진 |
| `startDate` | String | 시작일 (`YYYY-MM-DD`) |
| `endDate` | String | 종료일 (`YYYY-MM-DD`) |
| `venueName` | String | 공연장명 |
| `posterUrl` | String? | 포스터 URL |
| `price` | String? | 가격 정보 |
| `status` | String | `UPCOMING` \| `ONGOING` \| `ENDED` \| `CANCELLED` \| `EXCLUDED` \| `PENDING` |
| `ticketOpenAt` | String? | 티켓 오픈 일시 (ISO 8601 datetime, 미입력 시 `null`) |
| `bookingLinks` | Object[] | 예매처 링크 목록 |
| `bookingLinks[].name` | String | 예매처 이름 |
| `bookingLinks[].url` | String | 예매처 URL |
| `artists` | Object[] | 확정 매핑(`concert_artist`) 아티스트 목록 (PENDING 공연의 후보는 포함하지 않음) |
| `artists[].artistId` | Long | 아티스트 ID |
| `artists[].name` | String | 아티스트명 |
| `artists[].koreanName` | String? | 한국어 alias |
| `imageUrls` | String[] | **deprecated.** 항상 `[]` (공연 상세 이미지 기능 제거) |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |

### 비고

- 공개 API `GET /api/concerts/{id}`와 달리 EXCLUDED·PENDING 상태도 정상 반환

---

## PUT /api/admin/concerts/{id}

**용도**: 공연 정보를 수정합니다. (상태 변경 불포함)

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `title` | String | N | 공연명 |
| `cast` | String | N | 출연진 |
| `startDate` | String | N | 시작일 (`YYYY-MM-DD`) |
| `endDate` | String | N | 종료일 (`YYYY-MM-DD`) |
| `venueName` | String | N | 공연장명 |
| `posterUrl` | String | N | 포스터 이미지 URL. 생략·`null`이면 기존 유지, `""`이면 삭제. [포스터 URL 규칙](#포스터-url-규칙) |
| `imageUrls` | String[] | N | **deprecated.** 보내도 무시한다. `concert_image` 테이블은 삭제됐다(V51). 응답에도 쓰지 않는다 |
| `price` | String | N | 가격 정보 |
| `ticketOpenAt` | String? | N | 티켓 오픈 일시 (ISO 8601 datetime, 예: `2026-06-20T10:00:00`). `null` 또는 필드 생략 시 기존 값이 `null`로 초기화됨 (다른 필드와 달리 null-reset 지원) |
| `bookingLinks` | Object[] | N | 예매처 링크 목록. `null`이면 기존 링크 유지, `[]`이면 전체 삭제 |
| `bookingLinks[].name` | String | Y | 예매처 이름 |
| `bookingLinks[].url` | String | Y | 예매처 URL |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `INVALID_INPUT` | 400 | `bookingLinks[]`의 `name`·`url` 공백 |
| `CONCERT_POSTER_INVALID` | 400 | `posterUrl`이 쓸 수 없는 값 ([포스터 URL 규칙](#포스터-url-규칙)) |

### 비고

- 상태 변경은 `PUT /api/admin/concerts/{id}/state`로만 처리

---

## PUT /api/admin/concerts/{id}/state

**용도**: 공연 상태를 강제 변경합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `status` | String | Y | `UPCOMING` \| `ONGOING` \| `ENDED` \| `CANCELLED` \| `EXCLUDED` |
| `reason` | String | N | 변경 사유 |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `INVALID_INPUT` | 400 | `status` 누락·허용 밖 값 |

### 비고

- 변경 전 또는 변경 후 상태가 `UPCOMING`·`ONGOING`이면 연결된 아티스트(`concert_artist`)의 `is_coming`을 다른 활성 공연 존재 여부로 재계산
- `reason`은 현재 저장·기록되지 않음

---

## PUT /api/admin/concerts/{id}/approve

**용도**: PENDING 상태의 공연을 승인합니다. `concert_artist_candidate`를 `concert_artist`로 이동하고, 날짜 기반으로 status를 자동 계산합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

**Request Body** (`application/json`, 선택 — 바디 전체 생략 가능)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `ticketOpenAt` | String? | N | 티켓 오픈 일시 (ISO 8601 datetime, 예: `2026-07-01T10:00:00`). `null` 또는 생략 시 미설정 |
| `bookingLinks` | Object[] | N | 예매 링크 목록. `null` 또는 생략 시 링크 미생성, `[]` 이면 no-op |
| `bookingLinks[].name` | String | Y | 예매처 이름 |
| `bookingLinks[].url` | String | Y | 예매처 URL |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `CONCERT_NOT_PENDING` | 400 | PENDING 상태가 아닌 공연 |

### 비고

- 승인 시 날짜 기반 status 자동 계산: `today < startDate` → `UPCOMING`, `today ≤ endDate` → `ONGOING`, 그 외 → `ENDED`
- 관련 아티스트의 `is_coming` 자동 동기화

---

## PUT /api/admin/concerts/{id}/reject

**용도**: PENDING 상태의 공연을 거절합니다. 공연 status를 `EXCLUDED`로 변경하고 후보 아티스트(`concert_artist_candidate`) 및 확정 매핑(`concert_artist`) 레코드를 삭제합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `CONCERT_NOT_PENDING` | 400 | PENDING 상태가 아닌 공연 |

---

## POST /api/admin/concerts/{id}/candidates

**용도**: PENDING 공연의 후보 아티스트(`concert_artist_candidate`)를 추가합니다. PENDING 공연 검토 중 파이프라인 매칭 결과를 보완하는 용도입니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `artistId` | Long | Y | 추가할 아티스트 ID |

### 응답

`201 Created` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `CONCERT_NOT_PENDING` | 400 | PENDING 상태가 아닌 공연 |
| `ARTIST_NOT_FOUND` | 404 | 존재하지 않는 아티스트 |
| `CONCERT_ARTIST_ALREADY_EXISTS` | 409 | 이미 후보로 등록된 아티스트 |

### 비고

- PENDING 전용. 확정 공연(PENDING 외 모든 상태: UPCOMING·ONGOING·ENDED·CANCELLED·EXCLUDED)에는 `POST /api/admin/concerts/{id}/artists` 사용

---

## DELETE /api/admin/concerts/{id}/candidates/{artistId}

**용도**: PENDING 공연의 후보 아티스트(`concert_artist_candidate`)를 제거합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |
| `artistId` | Long | Y | 제거할 아티스트 ID |

### 응답

`204 No Content`

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `CONCERT_NOT_PENDING` | 400 | PENDING 상태가 아닌 공연 |
| `ARTIST_NOT_FOUND` | 404 | 존재하지 않는 아티스트 |
| `CONCERT_ARTIST_NOT_FOUND` | 404 | 해당 공연의 후보로 등록되지 않은 아티스트 |

### 비고

- PENDING 전용. 확정 공연에는 `DELETE /api/admin/concerts/{id}/artists/{artistId}` 사용

---

## POST /api/admin/concerts/{id}/artists

**용도**: 확정 공연(PENDING 외 모든 상태: UPCOMING·ONGOING·ENDED·CANCELLED·EXCLUDED)에 아티스트를 직접 매핑합니다. `concert_artist`에 바로 저장합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `artistId` | Long | Y | 지정할 아티스트 ID |

### 응답

`201 Created` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `CONCERT_IS_PENDING` | 400 | PENDING 상태의 공연 — `/candidates` 엔드포인트를 사용해야 함 |
| `ARTIST_NOT_FOUND` | 404 | 존재하지 않는 아티스트 |
| `CONCERT_ARTIST_ALREADY_EXISTS` | 409 | 이미 매핑된 아티스트 |

### 비고

- PENDING 공연에는 `POST /api/admin/concerts/{id}/candidates` 사용

---

## DELETE /api/admin/concerts/{id}/artists/{artistId}

**용도**: 확정 공연(PENDING 외 모든 상태: UPCOMING·ONGOING·ENDED·CANCELLED·EXCLUDED)에서 아티스트 매핑을 제거합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공연 ID |
| `artistId` | Long | Y | 제거할 아티스트 ID |

### 응답

`204 No Content`

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `CONCERT_NOT_FOUND` | 404 | 존재하지 않는 공연 |
| `CONCERT_IS_PENDING` | 400 | PENDING 상태의 공연 — `/candidates` 엔드포인트를 사용해야 함 |
| `ARTIST_NOT_FOUND` | 404 | 존재하지 않는 아티스트 |
| `CONCERT_ARTIST_NOT_FOUND` | 404 | 해당 공연에 매핑되지 않은 아티스트 |

### 비고

- 공연이 UPCOMING / ONGOING 상태일 경우 해당 아티스트의 다른 활성 공연 존재 여부로 `is_coming` 자동 재계산
- PENDING 공연에는 `DELETE /api/admin/concerts/{id}/candidates/{artistId}` 사용

---

## GET /api/admin/inquiries

**용도**: 전체 문의 목록을 조회합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `type` | String | N | — | `ARTIST` \| `CONCERT` \| `SETLIST` \| `DATA_REQUEST` \| `FEEDBACK` |
| `status` | String | N | — | `PENDING` \| `IN_PROGRESS` \| `RESOLVED` \| `REJECTED` |
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

`GET /api/me/inquiries` `content` 항목과 동일 구조에 아래 필드 추가:

| 필드 | 타입 | 설명 |
|------|------|------|
| `userId` | Long | 문의 등록 사용자 ID |
| `userNickname` | String | 사용자 닉네임. 탈퇴 등으로 조회 불가 시 빈 문자열 |

---

## GET /api/admin/inquiries/{id}

**용도**: 문의 상세를 조회합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 문의 ID |

### 응답

`GET /api/admin/inquiries` `content` 항목과 동일 구조에 아래 필드 추가:

| 필드 | 타입 | 설명 |
|------|------|------|
| `content` | String | 문의 내용 |
| `targetId` | Long? | 문의 대상 ID. `DATA_REQUEST`·`FEEDBACK`은 `null` 가능 |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INQUIRY_NOT_FOUND` | 404 | 존재하지 않는 문의 |

---

## PATCH /api/admin/inquiries/{id}/status

**용도**: 문의 처리 상태를 변경합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 문의 ID |

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `status` | String | Y | `IN_PROGRESS` \| `RESOLVED` \| `REJECTED` |
| `adminNote` | String | N | 처리 결과 또는 반려 사유 (`inquiry.admin_note`에 저장) |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INQUIRY_NOT_FOUND` | 404 | 존재하지 않는 문의 |
| `INVALID_INQUIRY_STATUS` | 400 | `status`에 `PENDING` 전달 |
| `INVALID_INPUT` | 400 | `status` 누락·허용 밖 값 |

---

> Data 파이프라인 연동 엔드포인트(`/api/admin/data/**`)는 [pipeline.md](pipeline.md) 참고.

---

## POST /api/admin/policies

**용도**: 이용약관·개인정보처리방침의 새 버전을 등록합니다. 등록 트랜잭션 커밋 후 정책 변경 이메일 고지 배치가 자동으로 트리거됩니다.

### 요청

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `type` | String | Y | `TERMS` \| `PRIVACY` |
| `version` | String | Y | 정책 버전 (최대 50자) |
| `effectiveDate` | String | Y | 시행일 (`YYYY-MM-DD`) |
| `changeSummary` | String | Y | 변경 사항·사유 요약 (이메일 본문에 노출) |
| `detailUrl` | String | Y | 약관 원문 페이지 URL (최대 500자) |

### 응답

`201 Created`

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 정책 ID |
| `type` | String | `TERMS` \| `PRIVACY` |
| `version` | String | 정책 버전 |
| `effectiveDate` | String | 시행일 (`YYYY-MM-DD`) |
| `changeSummary` | String | 변경 사항·사유 요약 |
| `detailUrl` | String | 약관 원문 페이지 URL |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 필수 필드 누락·공백, `type` 허용 밖 값, `version` 50자·`detailUrl` 500자 초과 |
| `POLICY_VERSION_DUPLICATE` | 409 | 동일 `type`·`version`이 이미 등록된 경우 |

### 비고

- 약관 원문 전체 텍스트는 저장하지 않는다. `detailUrl`로 FE가 SSOT로 관리하는 약관 페이지에 연결한다.
- 등록 완료(커밋) 후 알림 대상 생성 및 메일 발송 배치(`policyNotificationJob`)가 자동 실행된다. 발송 대상은 `ACTIVE`·`SUSPENDED` 상태 회원이다(탈퇴 회원 제외). 발송 실패 대상은 1시간 간격으로 최대 3회까지 재시도한다.
- `POST /api/auth/register` 회원가입 시점에 시행 중인 최신 TERMS·PRIVACY 정책에 대한 동의 이력이 함께 기록된다. **시행 중인 정책이 하나도 등록되어 있지 않으면 회원가입이 `POLICY_NOT_FOUND`(404)로 실패**하므로, 배포 후 신규 가입을 받기 전 초기 정책 버전을 반드시 먼저 등록해야 한다.
- 기존 회원에 대한 정책 변경 고지는 [terms-of-service.md](../legal/terms-of-service.md) 제3조 3항의 묵시적 동의(고지 후 계속 이용 시 동의 간주) 원칙을 따른다. 로그인 시점 재동의 강제(하드 게이트)는 별도 기능으로 구현하지 않는다 — 민감정보 수집 목적 추가·제3자 제공 신설처럼 능동적 동의가 법적으로 필요한 개정이 실제로 생기기 전까지는 과설계로 판단.

---

## GET /api/admin/notices

**용도**: 전체 공지사항 목록을 활성 여부 무관하게 조회합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 공지사항 ID |
| `title` | String | 제목 |
| `active` | Boolean | 노출 여부 |
| `createdAt` | String | 작성일시 |

---

## GET /api/admin/notices/{id}

**용도**: 공지사항 상세를 활성 여부 무관하게 조회합니다.

### 요청

**Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `id` | Long | Y | 공지사항 ID |

### 응답

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 공지사항 ID |
| `title` | String | 제목 |
| `content` | Object | 본문 Tiptap JSON ([post-content.md](../client/post-content.md)). 저장된 그대로 줍니다(숨김 공연 카드 포함) |
| `active` | Boolean | 노출 여부 |
| `createdAt` | String | 작성일시 |
| `updatedAt` | String | 수정일시 |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `NOTICE_NOT_FOUND` | 404 | 존재하지 않는 공지사항 |

---

## POST /api/admin/notices

**용도**: 공지사항을 작성합니다.

### 요청

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `title` | String | Y | 제목 |
| `content` | Object | Y | 본문 Tiptap JSON. 게시글과 같은 스키마([post-content.md](../client/post-content.md))로 검증하고 허용 밖 attrs는 지워 저장합니다 |
| `active` | Boolean | N | 노출 여부. 생략 시 `true`(즉시 노출) |

### 응답

`201 Created`

```json
{ "noticeId": 1 }
```

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | `title` 누락·공백·255자 초과, `content` 누락 |
| `CONTENT_INVALID_FORMAT` | 400 | `content`가 본문 스키마 위반 ([post-content.md](../client/post-content.md) "허용 밖 내용 처리". 고유 카드 10개 제한은 없음) |
| `CONTENT_TOO_LONG` | 400 | 본문 텍스트 10000자 초과 또는 `content` JSON 50000자 초과 ([post-content.md](../client/post-content.md) "길이 제한") |
| `CONTENT_IMAGE_INVALID` | 400 | 본문 사진이 쓸 수 없는 업로드 ([post-content.md](../client/post-content.md) "사진", `purpose=NOTICE`) |

---

## PATCH /api/admin/notices/{id}

**용도**: 공지사항을 수정합니다. 노출 여부(`active`) 토글도 이 API로 처리합니다.

### 요청

**Path Parameters**: `id` (Long, Y)

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `title` | String | N | 생략·`null`이면 기존 값 유지. 공백만은 불가, 최대 255자 |
| `content` | Object | N | 본문 Tiptap JSON. 생략·`null`이면 기존 값 유지. 작성과 같은 기준으로 검증 |
| `active` | Boolean | N | 생략·`null`이면 기존 값 유지 |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `NOTICE_NOT_FOUND` | 404 | 존재하지 않는 공지사항 |
| `CONTENT_INVALID_FORMAT` | 400 | `content` 변경 시 본문 스키마 위반 (작성과 같은 기준) |
| `CONTENT_TOO_LONG` | 400 | `content` 변경 시 본문 텍스트 10000자 초과 또는 `content` JSON 50000자 초과 |
| `CONTENT_IMAGE_INVALID` | 400 | `content` 변경 시 본문 사진이 쓸 수 없는 업로드 (이미 이 공지에 연결된 사진은 통과) |
| `INVALID_INPUT` | 400 | `title`이 공백만이거나 255자 초과 |

### 비고

- `content`를 보내면 새 본문에 없는 기존 사진은 커밋 직후 삭제하고, 새로 넣은 사진은 이 공지에 연결합니다.

---

## DELETE /api/admin/notices/{id}

**용도**: 공지사항을 삭제합니다.

### 요청

**Path Parameters**: `id` (Long, Y)

### 응답

`204 No Content`

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `NOTICE_NOT_FOUND` | 404 | 존재하지 않는 공지사항 |

### 비고

- 본문 사진은 커밋 직후 R2 객체와 업로드 기록을 삭제합니다.

---

## GET /api/admin/reports

**용도**: 전체 신고 목록을 조회합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `targetType` | String | N | — | `POST` \| `COMMENT` |
| `status` | String | N | — | `PENDING` \| `RESOLVED` \| `REJECTED` |
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 신고 ID |
| `targetType` | String | `POST` \| `COMMENT` |
| `targetId` | Long | 신고 대상 ID |
| `reason` | String | 신고 사유 |
| `status` | String | `PENDING` \| `RESOLVED` \| `REJECTED` |
| `reporterId` | Long | 신고자 사용자 ID |
| `reporterNickname` | String | 신고자 닉네임. 탈퇴 등으로 조회 불가 시 빈 문자열 |
| `createdAt` | String | 신고 접수일시 |

---

## GET /api/admin/reports/{id}

**용도**: 신고 상세를 조회합니다.

### 요청

**Path Parameters**: `id` (Long, Y)

### 응답

`GET /api/admin/reports` `content` 항목과 동일 구조에 아래 필드 추가:

| 필드 | 타입 | 설명 |
|------|------|------|
| `detail` | String? | 상세 사유 |
| `adminNote` | String? | 관리자 처리 메모 |
| `targetAuthorId` | Long? | 신고 대상 게시글·댓글의 작성자 ID. 대상 게시글이 삭제돼 작성자를 알 수 없으면 `null` |
| `targetAuthorNickname` | String? | 신고 대상 작성자 닉네임. `null`이면 탈퇴 회원이거나 대상이 삭제됨 |
| `targetAuthorSuspended` | Boolean | 신고 대상 작성자가 정지(`SUSPENDED`) 상태인지 여부. 작성자를 알 수 없으면 `false` |
| `targetAuthorSuspendedUntil` | String? | 신고 대상 작성자의 정지 종료 시각(`yyyy-MM-ddTHH:mm:ss`, KST). 정지 중이 아니거나 영구 정지면 `null` — 영구 정지는 `targetAuthorSuspended=true`이면서 `null`인 경우 |

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `REPORT_NOT_FOUND` | 404 | 존재하지 않는 신고 |

---

## PATCH /api/admin/reports/{id}/status

**용도**: 신고 처리 상태를 변경합니다. `deleteTarget=true`를 함께 보내면 같은 트랜잭션에서 신고 대상 게시글·댓글을 강제 삭제합니다.

### 요청

**Path Parameters**: `id` (Long, Y)

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `status` | String | Y | `PENDING` \| `RESOLVED` \| `REJECTED` |
| `adminNote` | String | N | 처리 메모 |
| `deleteTarget` | Boolean | N | `true`면 신고 대상을 함께 강제 삭제. 생략·`false`면 삭제하지 않음 |
| `suspend` | Object | N | 지정하면 같은 트랜잭션에서 신고 대상 작성자를 정지. 생략·`null`이면 정지하지 않음 |
| `suspend.days` | Integer | N | `7` \| `30` \| `null`(영구 정지) |
| `suspend.reason` | String | Y | 정지 사유 코드(`ReportReason` 값) |
| `suspend.detail` | String | N | 상세 사유. 정지 통지 메일에 포함 |

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `REPORT_NOT_FOUND` | 404 | 존재하지 않는 신고 |
| `REPORT_TARGET_NOT_FOUND` | 404 | `suspend` 지정 시 신고 대상(게시글·댓글)이 없어 작성자를 찾을 수 없음 |
| `USER_NOT_FOUND` | 404 | `suspend` 지정 시 대상 작성자가 탈퇴한 회원 |
| `INVALID_INPUT` | 400 | `status` 누락·허용 밖 값, `suspend.days`가 지원하지 않는 값, `suspend.reason` 누락·허용 밖 값 |


### 비고

- `suspend`와 `deleteTarget=true`를 함께 보내면 작성자 정지를 먼저 처리한 뒤 대상을 삭제합니다(게시글이 물리 삭제되면 작성자를 알 수 없기 때문). 정지 처리 내용은 `POST /api/admin/users/{id}/suspension`과 같습니다.
- `deleteTarget=true`이고 `targetType=POST`이면 게시글이 물리 삭제(연관 댓글·추천·태그 포함)됩니다. `targetType=COMMENT`이면 댓글이 소프트 삭제됩니다(`DELETE /api/comments/{commentId}`와 동일한 삭제 방식).
- 대상 삭제는 신고 건별로 개별 처리됩니다. 동일 대상에 대한 다른 신고 건의 상태는 자동으로 바뀌지 않습니다.
- 신고자 정보(`reporterId`)는 관리자 화면에서만 노출되며, 피신고자에게는 노출되지 않습니다.


---

## GET /api/admin/users

**용도**: 회원을 이메일·닉네임으로 검색합니다. 탈퇴 회원은 제외합니다.

### 요청

**Query Parameters**

| 이름 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `keyword` | String | N | — | 이메일 또는 닉네임 부분 일치(대소문자 무시). 생략·공백이면 전체 회원 조회 |
| `page` | int | N | `0` | 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

### 응답

[페이지네이션 응답](_index.md#페이지네이션-응답) 형태. `content` 항목:

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | 사용자 ID |
| `email` | String? | 이메일 |
| `nickname` | String? | 닉네임 (회원가입 미완료(PENDING)면 `null`) |
| `profileImageUrl` | String? | 프로필 사진 URL. 없으면 `null` |
| `provider` | String | `google` \| `kakao` \| `apple` \| `service`(수집 봇 계정) |
| `role` | String | `USER` \| `ADMIN` \| `PENDING` |
| `status` | String | `ACTIVE` \| `SUSPENDED` |
| `suspendedUntil` | String? | 정지 종료 시각(`yyyy-MM-ddTHH:mm:ss`, KST). `status=SUSPENDED`에서 `null`이면 영구 정지 |
| `suspensionReason` | String? | 정지 사유 코드(`ReportReason`). 정지 상태가 아니면 `null` |
| `createdAt` | String | 가입일 (`yyyy-MM-dd`) |

```json
{
  "content": [
    {
      "id": 12,
      "email": "user@example.com",
      "nickname": "라이브덕후",
      "provider": "kakao",
      "role": "USER",
      "status": "SUSPENDED",
      "suspendedUntil": "2026-11-05T12:00:00",
      "suspensionReason": "SPAM",
      "createdAt": "2026-09-01"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

---

## POST /api/admin/users/{id}/suspension

**용도**: 회원을 정지합니다. 정지 시 모든 기기 세션을 삭제하고, 이메일이 있으면 정지 통지 메일을 보냅니다.

### 요청

**Path Parameters**: `id` (Long, Y) — 사용자 ID

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `days` | Integer | N | `7` \| `30` \| `null`(영구 정지) |
| `reason` | String | Y | 정지 사유 코드(`ReportReason`): `SPAM` \| `ABUSE` \| `SEXUAL` \| `ILLEGAL` \| `COPYRIGHT` \| `PRIVACY` \| `ETC` |
| `detail` | String | N | 상세 사유. 정지 통지 메일에 포함 |

```json
{ "days": 7, "reason": "SPAM", "detail": "동일 홍보 게시글 반복 작성" }
```

### 응답

`200 OK` (바디 없음)

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 지원하지 않는 `days` 값, `reason` 누락·허용 밖 값 |
| `USER_NOT_FOUND` | 404 | 존재하지 않거나 탈퇴한 회원 |

### 비고

- 정지 종료 시각은 정지 시각 + `days`일(초 단위). 이미 정지 중이면 새 기간·사유로 덮어씁니다.
- 정책은 [auth-policy.md](../policy/auth-policy.md) "회원 정지 정책" 참고.

---

## DELETE /api/admin/users/{id}/suspension

**용도**: 회원 정지를 해제합니다.

### 요청

**Path Parameters**: `id` (Long, Y) — 사용자 ID

### 응답

`204 No Content`. 정지 상태가 아니면 아무것도 하지 않고 `204`를 반환합니다.

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `USER_NOT_FOUND` | 404 | 존재하지 않거나 탈퇴한 회원 |

---

## DELETE /api/admin/users/{id}

**용도**: 회원을 대리 탈퇴 처리합니다. 정지 중이라 본인 탈퇴할 수 없는 회원의 이메일 요청 처리용입니다.

### 요청

**Path Parameters**: `id` (Long, Y) — 사용자 ID

### 응답

`204 No Content`

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `USER_NOT_FOUND` | 404 | 존재하지 않거나 이미 탈퇴한 회원 |
| `FORBIDDEN` | 403 | 수집 봇 계정(`provider=service`). 되살릴 수 없으므로 탈퇴시키지 않는다. 막으려면 정지한다 |

### 비고

- 본인 탈퇴(`DELETE /api/auth/withdraw`)와 같은 탈퇴 처리를 합니다([auth.md](auth.md) 참고). 정지 중인 회원도 처리됩니다.

---

## DELETE /api/admin/users/{id}/profile-image

**용도**: 회원의 프로필 사진을 지웁니다. 이용약관 제6조를 어긴 프로필 사진(권리 침해·음란물 등) 신고나 권리자 요청 처리용입니다.

### 요청

**Path Parameters**: `id` (Long, Y) — 사용자 ID

### 응답

`204 No Content`

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `USER_NOT_FOUND` | 404 | 존재하지 않거나 탈퇴한 회원 |

### 비고

- 사진이 없어도 204를 돌려줍니다. 지운 사진은 커밋 직후 삭제합니다.
- 회원 목록(`GET /api/admin/users`) 응답에 `profileImageUrl`(String?)을 함께 내려 관리자가 사진을 확인할 수 있게 합니다.
