# 게시글 본문 스키마

게시글 `content`(Tiptap JSON)의 웹·앱 공통 계약입니다. 웹 에디터, 앱 블록 에디터, 양쪽 렌더러, BE 검증이 모두 이 문서를 기준으로 합니다. API 요청·응답 형태는 [posts.md](../api/posts.md)를 따릅니다.

공지사항 `content`([admin.md](../api/admin.md) 작성·수정, [posts.md](../api/posts.md) `GET /api/notices/{id}`)도 같은 스키마·길이 제한·오류 코드를 씁니다. 게시글과 다른 점은 [공지사항](#공지사항)에 있습니다.

---

## 허용 노드

| 노드 | 위치 | content | attrs |
|------|------|---------|-------|
| `doc` | 루트 | 최상위 블록 0개 이상 | — |
| `paragraph` | 최상위, `listItem`·`blockquote` 안 | 인라인 0개 이상 | — |
| `heading` | 최상위만 | 인라인 0개 이상 | `level`: `2` \| `3` |
| `bulletList` | 최상위만 | `listItem` 1개 이상 | — |
| `orderedList` | 최상위만 | `listItem` 1개 이상 | `start`: 정수 (기본 `1`) |
| `listItem` | 목록 안 | `paragraph` 1개 이상 | — |
| `blockquote` | 최상위만 | `paragraph` 1개 이상 | — |
| `entityMentionCard` | 최상위만 | 없음 (atom) | [언급 attrs](#언급-카드) |
| `image` | 최상위만 | 없음 (atom) | [사진 attrs](#사진) |
| `text` | 인라인 | — | — |
| `hardBreak` | 인라인 | — | — |

- 최상위 블록: `paragraph`, `heading`, `bulletList`, `orderedList`, `blockquote`, `entityMentionCard`, `image`
- 중첩 목록은 없습니다. `listItem`·`blockquote` 안에는 `paragraph`만 둡니다
- `heading` level 2는 "큰 소제목", level 3은 "작은 소제목"입니다. 그 밖의 level은 허용하지 않습니다

## 허용 마크

`text` 노드에만 붙습니다. 그 밖의 노드에 붙은 `marks`는 BE가 저장 전에 지웁니다 (아래 [허용 밖 내용 처리](#허용-밖-내용-처리)).

| 마크 | attrs | 비고 |
|------|-------|------|
| `bold` | — | |
| `strike` | — | |
| `link` | `href` | 자동 링크만. `href`는 `http://`·`https://`로 시작해야 함 (대소문자 무관) |

- 링크 버튼·수동 링크는 없습니다. 입력한 글자가 URL 형식일 때만 링크가 됩니다

## 언급 카드

`entityMentionCard`의 attrs입니다. 값은 `GET /api/mentions/search`의 `EntityCard`에서 채웁니다.

| attr | 타입 | 필수 | 출처 |
|------|------|------|------|
| `entityType` | String | Y | `type` — `CONCERT` \| `ARTIST` \| `RELEASE` \| `TRACK` |
| `entityId` | Long | Y | `id` |
| `title` | String | Y | `title` |
| `subtitle` | String? | N | `subtitle` |
| `thumbnailUrl` | String? | N | `thumbnailUrl` |
| `releaseGroupId` | Long? | N | `releaseGroupId` (`TRACK`만. 다른 타입은 생략하거나 `null`) |

- 고유 카드(`entityType`+`entityId`)는 10개 이하입니다. 같은 엔티티를 여러 번 넣는 것은 1개로 셉니다
- BE는 본문 카드를 게시글 태그(`entityTags`)로 저장합니다. 요청에 태그 목록을 따로 보내지 않습니다. 응답 `entityTags`는 본문에 카드가 처음 나온 순서입니다
- 작성 시 카드 바로 뒤에 빈 `paragraph`를 함께 넣습니다. 카드 뒤에 글을 이어 쓸 커서 위치를 보장하기 위함입니다
- 아티스트 언급도 카드입니다. 인라인 언급(`entityMentionChip`)은 없습니다

## 사진

`image` 노드의 attrs입니다. 사진은 [uploads.md](../api/uploads.md)로 먼저 올리고 `complete` 응답의 `url`을 `src`에 넣습니다. 저장·파기 규칙은 [image-policy.md](../policy/image-policy.md)를 따릅니다.

| attr | 타입 | 필수 | 설명 |
|------|------|------|------|
| `src` | String | Y | `complete` 응답 `url`. 게시글은 `purpose=POST`, 공지는 `purpose=NOTICE` 업로드여야 함 |
| `width` | Integer | Y | 올린 이미지의 가로 픽셀 (1 이상). 로딩 전 자리를 잡는 데 쓴다 |
| `height` | Integer | Y | 올린 이미지의 세로 픽셀 (1 이상) |

- 게시글 1개에 사진은 10장까지입니다. 같은 `src`는 본문에 한 번만 넣을 수 있습니다
- BE는 `src`가 가리키는 업로드를 확인합니다. 게시글 사진은 작성자 본인이 올린 `POST` 업로드여야 하고, 아직 어디에도 연결되지 않았거나(`COMPLETED`) 이미 이 게시글에 연결된 것(`ATTACHED`)이어야 합니다. 공지 사진은 `NOTICE` 업로드이고, 새로 넣는 사진은 저장하는 관리자 본인이 올린 것, 이미 이 공지에 연결된 사진은 올린 관리자와 관계없이 통과합니다
- 저장되면 업로드가 그 게시글·공지에 연결(`ATTACHED`)됩니다. 수정으로 본문에서 빠진 사진과 게시글·공지를 삭제할 때 함께 있던 사진은 커밋 직후 삭제됩니다
- `src`·`width`·`height` 외의 attrs 키는 BE가 저장 전에 지웁니다 (예: `alt`, `title`)

## 허용 밖 내용 처리

| 대상 | 처리 |
|------|------|
| 허용 밖 노드·마크, 위치·중첩 규칙 위반, 허용 밖 `heading` level, `http`·`https` 외 링크 | 400 `CONTENT_INVALID_FORMAT` |
| 언급 카드 attrs 위반 (필수 attr 누락, 타입 불일치, 허용 밖 `entityType`, `TRACK` 외 카드의 `releaseGroupId` 값) | 400 `CONTENT_INVALID_FORMAT` |
| 고유 언급 카드 10개 초과 (게시글만) | 400 `CONTENT_INVALID_FORMAT` |
| `image` attrs 위반 (필수 attr 누락, 타입 불일치, `width`·`height` 1 미만), 사진 10장 초과, 같은 `src` 중복 | 400 `CONTENT_INVALID_FORMAT` |
| `src`가 쓸 수 없는 업로드 (공개 이미지 도메인이 아님, 쿼리·프래그먼트가 붙음, 없는 업로드, 다른 회원의 업로드, `purpose` 불일치, 다른 글·공지에 연결됨, 완료되지 않음, 공개 시각 전 새 `POST` 업로드) | 400 `CONTENT_IMAGE_INVALID` |
| 허용 밖 attrs 키 (예: `orderedList.type`, `link.target`) | BE가 저장 전에 지움 (오류 아님) |
| `text` 외 노드에 붙은 `marks` (예: 굵게 구간 안의 `hardBreak`) | BE가 저장 전에 지움 (오류 아님) |

## 입력 규칙

웹·앱 에디터가 같게 동작해야 하는 규칙입니다.

**단축 입력** (줄 맨 앞에서 입력)

| 입력 | 결과 |
|------|------|
| `# ` | 큰 소제목 (`heading` level 2) |
| `## ` | 작은 소제목 (`heading` level 3) |
| `- ` | 글머리 목록 |
| `1. ` | 번호 목록 (`start` = 입력한 숫자) |
| `> ` | 인용 |
| `**글**` | 굵게 |
| `~~글~~` | 취소선 |

**붙여넣기**
- 외부에서 온 내용은 일반 텍스트로 받습니다. 줄바꿈은 문단으로 나뉘고, URL 글자는 자동 링크가 됩니다
- 웹은 같은 에디터에서 복사한 내용의 서식을 유지합니다. 앱은 블록마다 입력칸이 따로라 항상 일반 텍스트로 받습니다
- 어느 경우든 결과는 이 문서의 스키마를 지킵니다
- 앱 에디터는 읽을 수 없는 최상위 노드(앞으로 추가될 노드, attrs가 어긋난 카드·사진)를 지우지 않고 받은 그대로 다시 보냅니다. 서버가 그 노드를 거부하면(`CONTENT_INVALID_FORMAT`) 그 칸을 지운 뒤 다시 저장하라고 안내합니다

**메뉴 라벨** (웹 슬래시 메뉴·앱 툴바 공통): 큰 소제목 · 작은 소제목 · 글머리 목록 · 번호 목록 · 인용 · 사진 · 공연 · 아티스트 · 음악 · 트랙

**사진 넣기**
- "사진"을 고르면 기기의 사진을 1장 이상(남은 장수까지) 고르고, 고른 순서대로 커서가 있는 최상위 블록(목록·인용이면 그 목록·인용 전체) 바로 뒤에 `image` 노드로 넣습니다. 커서가 빈 `paragraph`에 있으면 그 문단 자리에 넣습니다. 각 사진 뒤에는 빈 `paragraph`를 함께 넣습니다 (언급 카드와 같은 이유)
- 올리기 전에 [image-policy.md](../policy/image-policy.md) "제한값"대로 줄이고 다시 인코딩합니다 (메타데이터 제거 포함). `width`·`height`는 다시 인코딩한 결과의 크기입니다
- 올리는 중에는 자리표시를 보여 주고, 실패하면 그 자리표시를 지우고 오류를 알립니다. 올리는 중인 사진이 있으면 등록 버튼을 막습니다
- 외부에서 붙여넣거나 끌어다 놓은 이미지 파일은 넣지 않습니다 (위 "붙여넣기" 규칙대로 일반 텍스트만 받음)
- "사진" 메뉴는 `GET /api/auth/me`의 `imageUploadEnabled`가 `true`일 때만 보여 줍니다 ([image-policy.md](../policy/image-policy.md) "공개 순서"). 이미 본문에 있는 사진의 표시·삭제·순서 유지는 값과 관계없이 동작합니다

**임시 저장** (웹)
- 새 글의 제목·카테고리·본문·대표 공연을 브라우저에 자동 저장하고, 글쓰기를 다시 열면 복원할지 묻습니다. 서버에는 저장하지 않습니다. 글 수정에는 쓰지 않습니다
- 사진은 주소만 저장합니다. 글에 연결되지 않은 사진은 업로드 24시간 뒤 서버가 지우므로([image-policy.md](../policy/image-policy.md)), 업로드 후 23시간까지만 복원하고 지난 사진은 본문에서 빼고 안내합니다
- 등록하면 저장본을 지웁니다. 등록하지 않고 나가려고 하면 경고합니다

## 표시 규칙

| 대상 | 값 |
|------|----|
| 큰 소제목 | 20 / 700 |
| 작은 소제목 | 17 / 700 |
| 굵게 | 700 |
| 취소선 | 선만 긋고 글자색은 유지 |
| 언급 카드 | 안쪽 여백 12, 모서리 12. 아티스트는 48 원형 사진과 이름(14/600)만. 카드 전체 높이 약 72 (사진 48 + 위아래 여백 12) |
| 사진 | 본문 폭에 맞추고(원본보다 키우지 않음. `width`를 웹은 CSS px, 앱은 dp로 봄) `width`·`height` 비율로 자리를 먼저 잡는다. 모서리 8. 자르지 않는다. 불러오지 못하면 같은 비율의 회색 박스 |

크기 단위는 웹 px, 앱 sp/dp입니다. 본문 크기는 플랫폼마다 다릅니다 (웹 15, 앱 16).

## 길이 제한

| 대상 | 한도 | 오류 |
|------|------|------|
| 본문 글자 수 (아래 계산식) | 10,000자 | 400 `CONTENT_TOO_LONG` |
| `content` JSON 직렬화 길이 (허용 밖 attrs·marks를 지운 뒤 저장되는 JSON 기준) | 50,000자 | 400 `CONTENT_TOO_LONG` |

**본문 글자 수 계산식** (BE 기준, 웹·앱 카운터도 같은 식을 씀)
1. 문서를 앞에서부터 돌며 `text` 노드의 글자만 이어 붙입니다. 같은 블록 안의 인접 `text` 노드는 공백 없이 붙고, 마크는 무시합니다
2. `text`가 아닌 노드는 자식을 다 돈 뒤, 그 사이 글자가 하나라도 늘었으면 공백 1자를 붙입니다. 겹친 모든 블록에 각각 적용됩니다 (`bulletList > listItem > paragraph`면 3자, `doc`의 공백은 끝이라 trim됨)
3. `text` 자손이 없는 노드(`hardBreak`, `entityMentionCard`, `image`, 빈 `paragraph`)는 0자이고 공백도 붙지 않습니다
4. 마지막에 앞뒤 공백을 지운(trim) 길이를 셉니다. `text` 안의 내부 공백은 남습니다
5. 길이 단위는 UTF-16 코드 유닛입니다 (Java `String.length()`, JS `.length`와 같음). 이모지 😀는 2자입니다
6. 10,000자 **초과**면 거부합니다. 정확히 10,000자는 통과입니다

| # | content | 추출 문자열 | 글자 수 |
|---|---------|-------------|--------|
| N1 | `p "a"` | `a` | 1 |
| N2 | `p "a"`, `p "b"` | `a b` | 3 |
| N3 | `blockquote > p "a"`, `p "b"` | `a␣␣b` | 4 |
| N4 | `bulletList > listItem > p "a"`, `p "b"` | `a␣␣␣b` | 5 |
| N5 | `bulletList > [listItem > p "a", listItem > p "b"]` | `a␣␣b` | 4 |
| N6 | `orderedList > [listItem > p "a", listItem > p "b"]`, `p "c"` | `a␣␣b␣␣␣c` | 8 |
| N7 | `heading(2) "ab"`, `p "c"` | `ab c` | 4 |
| N8 | `p ["a", hardBreak, "b"]` | `ab` | 2 |
| N9 | `p "a"`, `entityMentionCard`, `p "b"` | `a b` | 3 |
| N10 | `entityMentionCard`만 | (빈 문자열) | 0 |
| N11 | `p "a"`, 빈 `p`, `p "b"` | `a b` | 3 |
| N12 | `p ["ab", "c"]` (마크로 나뉜 text) | `abc` | 3 |
| N13 | `p "␣␣a␣␣b␣␣"` | `a␣␣b` | 4 |
| N14 | `p "😀"` | `😀` | 2 |

**경계값** (`"가"×n`은 n자 문자열)

| # | content | 글자 수 | 결과 |
|---|---------|--------|------|
| B1 | `p "가"×9999` | 9,999 | 통과 |
| B2 | `p "가"×10000` | 10,000 | 통과 |
| B3 | `p "가"×10001` | 10,001 | 거부 |
| B4 | `blockquote > p "가"×9997`, `p "나"` | 10,000 | 통과 |
| B5 | `blockquote > p "가"×9998`, `p "나"` | 10,001 | 거부 |
| B6 | `bulletList > listItem > p "가"×9996`, `p "나"` | 10,000 | 통과 |
| B7 | `bulletList > listItem > p "가"×9997`, `p "나"` | 10,001 | 거부 |

기준값은 BE `TiptapTextExtractor`(develop 517fe7d)로 뽑았습니다. 웹·앱·BE 테스트에 같은 케이스를 넣습니다.

## 공지사항

공지사항 본문은 위 스키마를 그대로 따르고, 다음만 다릅니다.

- 언급 카드를 태그로 저장하지 않습니다. 그래서 고유 카드 10개 제한이 없고, 숨김 공연(`EXCLUDED`·`PENDING`) 카드도 작성 시 거부하지 않습니다
- 사진은 `purpose=NOTICE` 업로드를 씁니다. 10장 제한은 공지에도 적용합니다
- `GET /api/notices/{id}` 응답에서는 게시글 상세와 같이 숨김 상태이거나 없는 공연의 카드를 뺍니다(DB 본문은 그대로 둡니다). 관리자 상세(`GET /api/admin/notices/{id}`)는 저장된 본문을 그대로 줍니다
- 2026-11-11 이전 평문 공지는 줄마다 `paragraph` 하나로 옮겼습니다(빈 줄은 빈 `paragraph`)

## 오류 코드

| 코드 | HTTP | 원인 |
|------|------|------|
| `CONTENT_INVALID_FORMAT` | 400 | [허용 밖 내용 처리](#허용-밖-내용-처리) 참고 |
| `CONTENT_TOO_LONG` | 400 | [길이 제한](#길이-제한) 초과 |
| `CONTENT_IMAGE_INVALID` | 400 | `image.src`가 쓸 수 없는 업로드 ([허용 밖 내용 처리](#허용-밖-내용-처리)) |
