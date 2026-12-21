# 이미지 업로드 API

이미지는 클라이언트가 presigned URL로 스토리지(Cloudflare R2)에 직접 올리고, 서버는 발급과 완료 확인만 한다. 저장 규칙·제한값·보관 기간은 [image-policy.md](../policy/image-policy.md)를 따른다.

```
클라이언트 ── POST /api/uploads ──────────────▶ BE  (업로드 기록 PENDING, 스테이징 키 incoming/{UUID}에 대한 presigned PUT URL 발급)
클라이언트 ── PUT {uploadUrl} (파일 바이트) ──▶ R2  (스테이징 키)
클라이언트 ── POST /api/uploads/{id}/complete ▶ BE  (스테이징 객체 검증·메타데이터 제거 → 최종 키에 기록, 스테이징 삭제 → COMPLETED, 공개 URL 반환)
클라이언트 ── 도메인 API(프로필·게시글·공연 등)에 공개 URL 전달 ──▶ BE (ATTACHED)
```

- 업로드한 이미지를 도메인에 연결하는 방식(프로필·게시글 본문·공지·공연 포스터)은 [image-policy.md](../policy/image-policy.md) "연결 규칙"과 각 도메인 문서(`auth.md` 프로필 사진, `post-content.md` 사진, `admin.md` 포스터 URL 규칙)에 정의한다. 연결되지 않은 업로드는 24시간 뒤 삭제된다.
- Data 파이프라인이 수집한 공연 포스터는 이 API를 거치지 않고 Data가 R2에 직접 저장한다 ([pipeline.md](../data/pipeline.md)).

---

## POST /api/uploads

**용도**: 업로드를 시작하고 presigned PUT URL을 발급합니다.

### 요청

인증 필요. `NOTICE`는 ADMIN, `CONCERT_POSTER`는 ADMIN과 수집 봇(`ROLE_BOT`)만. 수집 봇은 `CONCERT_POSTER`만 요청할 수 있다.

**Request Body** (`application/json`)

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `purpose` | String | Y | `PROFILE` \| `POST` \| `NOTICE` \| `CONCERT_POSTER` |
| `contentType` | String | Y | `image/jpeg` \| `image/png` \| `image/webp` |
| `size` | long | Y | 올릴 파일의 **정확한** 크기(바이트). 1 이상, `purpose`별 상한 이하 ([image-policy.md](../policy/image-policy.md) "제한값"). presigned URL에 `Content-Length`로 서명되므로 실제 PUT 본문 길이와 다르면 R2가 거부한다 |

### 응답

`201 Created`

| 필드 | 타입 | 설명 |
|------|------|------|
| `uploadId` | Long | 업로드 ID |
| `uploadUrl` | String | 스테이징 키에 대한 presigned PUT URL. 발급 후 10분간 유효. `Content-Type`·`Content-Length` 서명 |
| `headers` | Object | PUT 요청에 그대로 붙여야 하는 헤더. 현재 `{"Content-Type": "<contentType>"}` |
| `expiresAt` | String | `uploadUrl` 만료 시각 (오프셋 없는 KST `yyyy-MM-ddTHH:mm:ss`) |

```json
{
  "uploadId": 1024,
  "uploadUrl": "https://<account>.r2.cloudflarestorage.com/coming-images/incoming/9b1c....?X-Amz-Signature=...",
  "headers": { "Content-Type": "image/webp" },
  "expiresAt": "2026-12-08T14:10:00"
}
```

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `INVALID_INPUT` | 400 | 필드 누락, `purpose` 허용 밖 값, `size` 1 미만 |
| `UPLOAD_CONTENT_TYPE_NOT_ALLOWED` | 400 | `contentType`이 허용 형식이 아님 |
| `UPLOAD_SIZE_EXCEEDED` | 400 | `size`가 `purpose`별 상한 초과 |
| `FORBIDDEN` | 403 | ADMIN 전용 `purpose`를 일반 회원이 요청, 수집 봇이 `CONCERT_POSTER` 밖의 `purpose`를 요청 |
| `UPLOAD_NOT_OPEN` | 403 | 공개 시각(`IMAGE_USER_UPLOAD_OPEN_AT`, 기본 2027-01-09 00:00 KST) 전에 `PROFILE`·`POST`를 요청 ([image-policy.md](../policy/image-policy.md) "공개 순서") |
| `USER_SUSPENDED` | 403 | 정지 회원 |
| `UPLOAD_LIMIT_EXCEEDED` | 429 | 회원별 발급 한도 초과 (최근 24시간 100건) |

### 비고

- 객체 키는 서버가 정한다. PUT은 스테이징 키 `incoming/{UUID}`로 받고, complete가 최종 키 `{purpose 경로}/{yyyy}/{MM}/{UUID}.{확장자}`(예: `posts/2026/12/3f2a….webp`)에 검증한 바이트를 쓴다. 클라이언트 파일명은 쓰지 않는다.
- PUT 요청은 `headers`의 `Content-Type`을 그대로 붙이고, 본문은 `size`와 정확히 같은 길이여야 한다(브라우저·앱 HTTP 클라이언트가 `Content-Length`를 본문 길이로 자동 설정한다). 다르면 R2가 서명 불일치(403)로 거부한다.
- complete 뒤에 같은 `uploadUrl`로 다시 PUT해도 스테이징 키에만 쓰이므로 공개 URL의 내용은 바뀌지 않는다.
- 웹은 R2 버킷 CORS에 등록된 출처(`https://www.comingg.com`, 로컬 개발 출처)에서만 PUT할 수 있다.

---

## POST /api/uploads/{uploadId}/complete

**용도**: R2에 올린 파일을 확인하고 공개 URL을 받습니다.

### 요청

인증 필요. 업로드를 시작한 회원(수집 봇 포함)만 호출할 수 있다.

### 응답

`200 OK`

| 필드 | 타입 | 설명 |
|------|------|------|
| `uploadId` | Long | 업로드 ID |
| `url` | String | 공개 URL (`https://img.comingg.com/{객체 키}`). 도메인 API에 이 값을 전달한다 |
| `contentType` | String | 확인된 형식 |
| `size` | long | 메타데이터 제거 후 크기(바이트) |

```json
{
  "uploadId": 1024,
  "url": "https://img.comingg.com/posts/2026/12/3f2a....webp",
  "contentType": "image/webp",
  "size": 482113
}
```

### 에러

| 코드 | 상태 코드 | 설명 |
|------|-----------|------|
| `UPLOAD_NOT_FOUND` | 404 | 없는 업로드, 다른 회원의 업로드, 24시간이 지나 정리됐거나 삭제 중(`DELETING`)인 업로드 |
| `UPLOAD_OBJECT_MISSING` | 400 | R2에 파일이 없음 (PUT 전이거나 실패) |
| `UPLOAD_SIZE_EXCEEDED` | 400 | 실제 파일이 `purpose`별 상한 초과. 객체는 삭제된다 |
| `UPLOAD_CONTENT_TYPE_NOT_ALLOWED` | 400 | 파일 시그니처가 시작 때 선언한 `contentType`과 다르거나, 구조가 깨져 확인할 수 없음. 객체는 삭제된다 |
| `UPLOAD_STORAGE_UNAVAILABLE` | 503 | 이미지 저장소 일시 장애(타임아웃·연결 실패). 업로드 상태는 그대로라 같은 `uploadId`로 다시 호출하면 된다. 메시지: "이미지 저장소에 일시적으로 연결할 수 없습니다. 잠시 후 다시 시도해주세요." |

### 비고

- 이미 완료된 업로드를 다시 호출하면 같은 응답을 돌려준다(멱등).
- 서버는 스테이징 객체를 `purpose`별 상한까지만 읽어 시그니처로 형식을 확인하고, 위치 정보 등 메타데이터를 다시 인코딩하지 않고 잘라낸 뒤 최종 키에 쓴다. 제거 대상: JPEG APP1(EXIF·XMP)·APP13(IPTC)·COM·APP2 MPF와 EOI 뒤 데이터(스캔 사이 포함), PNG `eXIf`·텍스트 청크와 IEND 뒤 데이터, WebP `EXIF`·`XMP ` 청크. JPEG의 EXIF 방향값이 1이 아니면 방향값만 담은 최소 APP1을 다시 넣는다. APP0·ICC(APP2)·APP14는 남긴다. 클라이언트도 올리기 전에 메타데이터를 제거한다 ([image-policy.md](../policy/image-policy.md) "메타데이터").
- 서버는 R2 호출 1회당 최대 15초(시도별 10초)에서 끊는다. complete는 R2를 최대 3번 호출하므로 클라이언트 complete 타임아웃은 45초보다 길게 둔다.
- 완료된 업로드도 도메인에 연결되지 않으면 시작 시각부터 24시간 뒤 삭제된다.
