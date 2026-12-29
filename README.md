# TRIP PICK — 여행 코스 링크 허브

지역별 여행 코스의 맛집·숙소·밀키트 링크를 한 페이지에 정리한 링크 허브입니다.

## 구조

- `index.html` — 지역별 코스 목록(루트)
- `gangneung01/index.html` — 강릉 01 · 짬뽕순두부 1박 2일 링크 페이지
- `gangneung01/links.json` — 링크·기준일·제휴 설정 데이터

## 링크 갱신

`gangneung01/links.json`의 `slots` 값을 바꾸면 페이지에 바로 반영됩니다.
`affiliateActive`가 `true`이고 제휴 슬롯 4곳이 모두 등록되면 체험 상태 경고 배너가 사라집니다.
`ga4MeasurementId`에 `G-XXXXXXXX` 값을 넣으면 GA4 `hub_click` 이벤트가 전송됩니다.
관리자 화면은 코스 페이지 주소 뒤에 `?admin`을 붙이면 열립니다.

## 문의

kyotei22@gmail.com
