# 이미지 정책

이미지 저장·업로드·사용·파기 기준. 결정 근거는 [Specification#5](https://github.com/Cominggg/Specification/issues/5).

> 적용 시점: 저장소·업로드·메타데이터·업로드 정리는 Backend#158(이미지 스토리지 Run 1). 프로필·게시글·공지·공연 연결과 파기, 공연 포스터 이전은 Run 2에서 각 도메인 문서와 함께 반영한다.

## 저장소

| 항목 | 값 |
|------|-----|
| 스토리지 | Cloudflare R2 버킷 `coming-images` (로컬·개발은 `coming-images-dev`) |
| 공개 도메인 | `https://img.comingg.com` (R2 자체 도메인, Cloudflare 캐시 경유) |
| 업로드 | presigned PUT URL로 클라이언트가 직접 업로드 ([uploads.md](../api/uploads.md)). Data 파이프라인은 자체 키로 직접 저장 |
| 캐시 | 객체 키에 UUID가 들어가 내용이 바뀌지 않으므로 오래 캐시한다. 바꿀 때는 새 키로 올리고 옛 키를 지운다 |

### 객체 키

| 대상 | 키 | 올리는 쪽 |
|------|-----|---------|
| 프로필 사진 | `profiles/{yyyy}/{MM}/{UUID}.{ext}` | 회원 (`purpose=PROFILE`) |
| 게시글 사진 | `posts/{yyyy}/{MM}/{UUID}.{ext}` | 회원 (`purpose=POST`) |
| 공지 사진 | `notices/{yyyy}/{MM}/{UUID}.{ext}` | 관리자 (`purpose=NOTICE`) |
| 공연 포스터 (관리자 업로드) | `concerts/posters/{yyyy}/{MM}/{UUID}.{ext}` | 관리자 (`purpose=CONCERT_POSTER`) |
| 공연 포스터 (수집·백필) | `concerts/posters/kopis/{kopis_id}.{ext}` 등 Data가 정함 | Data 파이프라인 |
| 스테이징 (업로드 중) | `incoming/{UUID}` — presigned PUT 대상. 공개 도메인에서 차단(WAF). complete 때 검증 후 최종 키로 옮기고 삭제. 정리 배치가 24시간 지난 스테이징 객체도 지운다 | 회원·관리자 |

업로드 기록(`image_upload`)이 없는 객체(Data 수집분)는 업로드 정리 배치가 건드리지 않는다.

## 제한값

| 항목 | 값 |
|------|-----|
| 형식 | `image/jpeg`, `image/png`, `image/webp` |
| 형식 제외 | GIF·HEIC 등은 받지 않는다. 앱·iOS Safari 선택기는 HEIC를 JPEG로 바꿔 넘긴다 |
| 회원 업로드 (`PROFILE`·`POST`) | 클라이언트는 원본 20MB 초과 파일을 거부하고, 긴 변 2048px·품질 0.85로 다시 인코딩해 **2MB 이하**로 올린다(넘으면 품질을 낮춰 한 번 더 시도). 서버 상한 2MB |
| 프로필 사진 | 클라이언트가 512×512px 정사각형으로 자르고 줄여 webp로 올린다 |
| 게시글 사진 | 게시글 1개당 최대 10장. 업로드 1건은 게시글 1개에만 연결할 수 있다 (다른 글·다른 회원의 업로드 URL 거부) |
| 관리자 업로드 (`NOTICE`·`CONCERT_POSTER`) | 원본 그대로, 서버 상한 10MB |
| 발급 한도 | 회원별 최근 24시간 100건. 회원별 총 저장 용량 상한은 두지 않는다 (R2 사용량 알림으로 감시) |
| 업로드 불가 회원 | 정지 회원(`USER_SUSPENDED`), 가입 미완료 회원(`FORBIDDEN`) |
| presigned URL 유효 시간 | 10분 |

## 메타데이터

- 사진의 위치 정보(GPS) 등 메타데이터는 저장하지 않는다.
- 클라이언트: 올리기 전에 제거한다 (웹은 canvas 재인코딩, 앱은 재인코딩 또는 EXIF 제거).
- 서버: 완료 확인 때 다시 인코딩하지 않고 메타데이터 블록만 잘라내 최종 키에 쓴다 ([uploads.md](../api/uploads.md) `complete` 비고). JPEG 방향값은 최소 APP1로 다시 넣어 관리자 원본 업로드의 회전이 유지되게 한다.
- Data가 수집한 공연 포스터는 원본 그대로 저장한다 (회원 개인정보가 아님).

## 수명 주기

```
PENDING ──(PUT + complete)──▶ COMPLETED ──(도메인 연결)──▶ ATTACHED ──(도메인에서 빠짐)──▶ DELETING ──▶ 객체·기록 삭제
   └─────────── 시작 후 24시간 동안 ATTACHED가 되지 않으면 ──────────────────────────────▶ DELETING ──▶ 객체·기록 삭제
```

| 상태 | 뜻 |
|------|-----|
| `PENDING` | URL만 발급됨 |
| `COMPLETED` | 파일 확인 완료, 아직 어디에도 연결되지 않음 |
| `ATTACHED` | 프로필·게시글·공지·공연에 연결됨 |
| `DELETING` | 삭제 대상. R2 객체 삭제에 성공하면 기록도 지운다. 실패하면 이 상태로 남아 정리 배치가 다시 시도한다 |

- 정리 배치는 매시 정각에 돈다. ① `PENDING`·`COMPLETED`이면서 생성 후 24시간이 지난 기록을 `DELETING`으로 바꾸고 ② `DELETING` 기록의 객체를 지운 뒤 기록을 삭제한다. 1회에 최대 500건, 남으면 다음 회차에 처리한다.
- 도메인에서 빠진 사진은 커밋 직후(AFTER_COMMIT) 바로 `DELETING` 처리·삭제한다. 실패분은 정리 배치가 다시 시도한다.
- 객체 삭제는 중복 실행돼도 안전해야 한다 (이미 없는 객체 삭제는 성공으로 본다). 블루-그린 전환 중 두 슬롯이 동시에 배치를 돌릴 수 있다.

## 파기

| 대상 | 시점 |
|------|------|
| 프로필 사진 | 회원 탈퇴 시 즉시 (관리자 대리 탈퇴 포함). 프로필 사진을 바꾸거나 지우면 이전 사진 즉시 |
| 게시글 사진 | 게시글 삭제 시(관리자 삭제 포함), 또는 수정으로 본문에서 빠질 때 커밋 직후. 보관 기간 없음. 회원 탈퇴 후에는 게시글과 함께 남는다 |
| 공지 사진 | 공지 삭제 시, 또는 수정으로 본문에서 빠질 때 |
| 공연 포스터 | 포스터를 바꾸면 이전 객체 삭제. 공연 행은 지우지 않으므로 그 밖에는 유지 |
| 연결되지 않은 업로드 | 업로드 시작 후 24시간 |

## 공연 포스터 사용 기준

- 공연 정보 화면(목록·상세·캘린더·공유 미리보기 `og:image`)에서만 쓴다.
- Coming 자체 홍보물(광고, 앱스토어 스크린샷, 배너, 푸시 이미지)에는 쓰지 않는다. 포스터 속 출연자 초상은 부정경쟁방지법 제2조 제1호 (타)목 대상이 될 수 있다.
- 포스터 위에 배지를 얹거나, 블러 배경으로 쓰거나, 모양을 바꿔 자르지 않는다.
- 권리자가 삭제를 요청하면 즉시 노출을 멈춘다 (관리자가 포스터 삭제).
- 공연 상세 이미지(KOPIS `styurls`)는 수집·저장·노출하지 않는다.

## 쓰지 않는 이미지

- Spotify 이미지(아티스트 사진, 앨범 커버)는 복사하지 않고 Spotify URL을 그대로 쓴다 (Spotify Developer Terms IV 3.1·3.2).

## 운영

- R2 사용량 알림 (Cloudflare Alerts, 이메일)
  - Usage Based Billing: R2 저장 용량 8GB(무료 한도 10GB의 80%)
  - Billing budget alert: 청구 금액 $1. 무료 한도 안에서는 청구액이 $0이므로 이 알림은 무료 한도(저장 용량·Class A·Class B)를 넘었다는 뜻이다
- 개발 버킷 `coming-images-dev`는 운영과 같은 규칙을 쓴다. 공개 주소는 r2.dev 개발 URL이라 WAF가 적용되지 않아 `incoming/` 객체도 공개로 읽힌다. 시험 데이터만 올린다
- 로컬 자격 증명(dev 버킷 전용 토큰)은 gitignore된 로컬 설정(`.env` 또는 `application-local.yaml`)에만 둔다. 운영 값은 GitHub Secrets([deployment.md](../infra/deployment.md))
