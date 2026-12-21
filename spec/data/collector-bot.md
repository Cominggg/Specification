# 수집 봇 직접 등록

수집 봇이 일본 아티스트 내한 공연을 찾아 관리자 API로 등록·수정하는 절차. KOPIS 수집([collectors/kopis.md](collectors/kopis.md))을 기다리거나 의존하지 않는다. 결정 기록은 [Specification#6](https://github.com/Cominggg/Specification/issues/6), 인증과 허용 API는 [auth-policy.md](../policy/auth-policy.md) "수집 봇 인증".

아래 규칙 중 서버가 막는 것은 허용 API 목록뿐이다. 나머지는 봇 지침으로 지킨다.

## 운영 규칙

| 항목 | 규칙 |
|------|------|
| 등록 | 사용자 승인 없이 등록하고, 등록한 내용을 직후에 사용자에게 알린다. 아래 "등록 조건"을 모두 만족하는 공연만 등록한다 |
| 첫 등록 | 배포 뒤 처음에는 1건만 등록하고, 결과를 조회해 값과 아티스트 연결을 확인한 다음 나머지를 진행한다 |
| 공연 수정 | 봇이 등록하지 않은 공연도 잘못된 값이 있으면 사용자 승인 없이 수정한다. 수정 전 값을 먼저 조회해 기록하고, 변경 전후 값을 사용자에게 알린다 |
| 아티스트 수정 | 봇이 새로 추가한 아티스트만 수정한다 |
| 봇이 할 수 없는 일 | 공연 상태 변경, 승인·거절, 아티스트 연결 해제가 필요하면 사용자에게 알리고 관리자가 처리한다 |
| 실행 시각 | KOPIS 신규 공연 탐지가 도는 00:30(KST) 전후에는 등록하지 않는다 |

## 등록 조건

공연명, 아티스트, 날짜, 장소, 가격, 예매 링크가 모두 확인된 공연만 등록한다. 하나라도 없거나 불확실하면, 또는 중복이 의심되면 등록하지 않고 사용자에게 알린다.

예매 오픈 일시는 필수가 아니다. 확실하지 않으면 비우고 등록한다.

## 등록 순서

1. **중복 확인**: `GET /api/concerts?q={아티스트}`, `GET /api/admin/concerts/pending`, `GET /api/admin/concerts/excluded`에서 같은 아티스트의 기간이 겹치는 공연을 찾는다. 있으면 등록하지 않고 알린다
2. **아티스트 준비**: `GET /api/admin/artists?name=`으로 찾는다. 없으면 `GET /api/admin/data/search/artists`로 MBID를 확인하고 `POST /api/admin/data/collect/artists`로 추가한다
3. **대표 이름 변경**(새로 추가한 아티스트만): 공식 영어 활동명이 있으면 `PUT /api/admin/artists/{id}`로 `name`을 바꾼다. 원래 이름과 한글 표기를 별칭에 함께 넣는다. 별칭은 언어별 전체 교체라 기존 목록에 더해 보낸다. 한글 별칭이 없으면 한글 공연명으로 들어오는 KOPIS 공연과 매칭되지 않는다
4. **공연 등록**: `POST /api/admin/concerts`. `price`와 `bookingLinks`를 반드시 넣고, `cast`와 `posterUrl`은 보내지 않는다. `ticketOpenAt`은 확실할 때만 보낸다. 같은 날 여러 회차면 공연명에 회차를 적는다
5. **아티스트 연결**: `POST /api/admin/concerts/{id}/artists`. 실패하면 공연을 다시 등록하지 않고 같은 `concertId`로 연결만 다시 시도한다. 그래도 실패하면 `concertId`를 알린다(연결 전에도 공연은 공개된 상태다)
6. **보고**: 등록한 공연의 `concertId`와 입력한 값, 근거로 삼은 출처를 사용자에게 알린다

새 아티스트의 릴리즈는 공연과 연결된 뒤 매일 05:00 릴리즈 갱신 때 수집된다.

## 수정할 때 주의할 점

- `PUT /api/admin/concerts/{id}`에서 `ticketOpenAt`을 빼면 기존 값이 지워진다. 조회한 값을 그대로 다시 보낸다
- `bookingLinks`는 전체 교체다. 바꾸지 않을 때는 보내지 않는다
- 날짜를 바꿔도 `status`는 다시 계산되지 않는다. `UPCOMING`·`ONGOING`은 다음 날 00:00에 맞춰지고, `ENDED`·`CANCELLED`는 관리자가 바꿔야 한다
- `posterUrl`은 보내지 않는다. 빈 문자열을 보내면 기존 포스터가 바로 지워진다
