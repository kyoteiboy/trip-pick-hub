# 한끼한밤 — 여행 코스 링크 허브

**맛있는 한 끼, 설레는 하룻밤** · `@hankki.hanbam`

지역별 여행 코스의 맛집·숙소·1박 2일 일정을 한 페이지에 정리한 링크 허브입니다.
라이브: https://kyoteiboy.github.io/trip-pick-hub/

## 구조

- `index.html` — 지역별 코스 목록(루트 · 강릉 01 · 속초 02 · 강릉 사천항 04 · 속초 상도문 05)
- `gangneung01/index.html` — 강릉 01 · 짬뽕순두부 1박 2일 링크 페이지 (`GANGNEUNG · EP.01`)
- `gangneung01/links.json` — 링크·기준일·제휴 설정 데이터 (`donghwa`·`stjohn`·`skybay` 3개 슬롯, 제휴 슬롯은 숙박 2곳)
- `sokcho02/index.html` — 속초 02 · 닭강정 1박 2일 링크 페이지 (`SOKCHO · EP.02`)
- `sokcho02/links.json` — 링크·기준일·제휴 설정 데이터 (`manseok`·`marinabay`·`ramada` 3개 슬롯, 제휴 슬롯은 숙박 2곳)
- `sacheon04/index.html` — 강릉 사천항 04 · 물회 1박 2일 링크 페이지 (`GANGNEUNG · EP.04`)
- `sacheon04/links.json` — 링크·기준일·제휴 설정 데이터 (`munhoe`·`chonpines`·`lamer` 3개 슬롯, 제휴 슬롯은 숙박 2곳)
- `sangdomun05/index.html` — 속초 상도문 05 · 돌담마을 순두부 1박 2일 링크 페이지 (`SOKCHO · EP.05`)
- `sangdomun05/links.json` — 링크·기준일·제휴 설정 데이터 (`yetgoeul`·`nokon`·`sorano` 3개 슬롯, 제휴 슬롯은 숙박 2곳)

## 브랜드

- 프로필 로고: `pipeline/travel-carousel/brand/hankki_hanbam_logo.png` (1080×1080)
- 원형 크롭 프리뷰: `pipeline/travel-carousel/brand/hankki_hanbam_logo_circle_preview.png`
- 색상: 미드나잇 네이비 `#0D1B2A`~`#132238` · 샴페인 골드 `#D4AF6A`

## 링크 갱신

`gangneung01/links.json` · `sokcho02/links.json` · `sacheon04/links.json` · `sangdomun05/links.json`의 `slots` 값을 바꾸면 페이지에 바로 반영됩니다.
`ga4MeasurementId`에 `G-XXXXXXXX` 값을 넣으면 GA4 `hub_click` 이벤트가 전송됩니다.
관리자 화면은 코스 페이지 주소 뒤에 `?admin`을 붙이면 열립니다.

## 제휴 상태 3단계 (`?admin` + 상단 배너)

제휴 슬롯(강릉 01 `stjohn`, `skybay` · 속초 02 `marinabay`, `ramada` · 사천항 04 `chonpines`, `lamer` · 상도문 05 `nokon`, `sorano` 숙박 2곳) 중 `affiliate: true`이고 유효한 `https://` URL이 등록된 수 기준입니다.

| 등록 수 | 표시 | 배너 |
|---|---|---|
| 0개 | 🔴 체험 상태 — 제휴 링크 0/2 등록 (실제 수익 미발생) | 표시 (빨강) |
| 1개 | 🟡 부분 수익화 — 제휴 링크 1/2 등록 (등록된 슬롯만 수익 발생) | 표시 (노랑) |
| 2개 | 🟢 전체 수익화 — 제휴 링크 2/2 등록 | 자동 숨김 |

## 제휴 고지 문구

제휴 링크(`affiliate: true`)가 1개 이상 등록되면 아래 문구가 숙소 섹션과 푸터에 자동으로 노출됩니다.

> [제휴광고] 이 게시물의 일부 링크를 통해 예약하거나 구매하시면 운영자가 일정액의 수수료를 받을 수 있습니다.

제휴 링크가 0개일 때는 아래 담백한 안내만 표시됩니다.

> 현재 등록된 제휴 링크는 없으며, 추후 숙박 예약 제휴 링크가 연결되면 일정액의 수수료가 발생할 수 있습니다.

## 문의

kyotei22@gmail.com
