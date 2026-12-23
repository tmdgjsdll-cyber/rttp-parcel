# 문앞택배 (parcel.rttp.kr)

우체국까지 안 가고 문 앞에서 보내는 **방문수거 택배비 비교** 무료 웹툴입니다.

- 운영 주소: https://parcel.rttp.kr
- 호스팅: GitHub Pages (main / root) + 아이티이지 DNS CNAME
- 서버비 0원 · API 0원 · 입력 정보 서버 무저장 (정적 HTML/CSS/JS)

## 기능

- 무게(kg)와 가로+세로+높이(cm), 받는 지역(내륙↔내륙 / 육지↔제주) 입력 → 3초 비교
- 프리셋: 중고 의류 / 옷·책 소형 / 일반 소형 / 큰 상자 / 쌀·김치
- 방문수거(방문택배)와 편의점·창구 접수를 나눠 비교
- 각 택배사 **공식 예약 페이지**로 바로 이동
- 주소 라벨 메모(브라우저 전용) + A4 라벨 인쇄·PDF 저장
- 방문수거 이용 팁, 자주 묻는 질문, WebApplication·FAQPage JSON-LD

## 요금 기준

2026년 12월 공개된 각 택배사 기본운임(부가세 포함)을 참고용으로 정리했습니다. 행사 할인, 쿠폰, 도서산간 도선료, 품목 할증, 재측정 규격에 따라 달라질 수 있으며 예약 화면의 최종 금액이 우선합니다.

## 연결된 공식 예약 페이지

| 서비스 | 링크 |
| --- | --- |
| CU 방문택배 (우체국·롯데·한진·CJ 선택) | https://www.cupost.co.kr/postbox/common/selectReservation.cupost |
| CU 알뜰택배(반값택배) | https://www.cupost.co.kr/postbox/store/general/reservationNote.cupost |
| GS25 방문택배 | https://www.cvsnet.co.kr/reservation-inquiry/visit/index.do |
| GS25 반값택배 | https://www.cvsnet.co.kr/reservation-inquiry/slow/index.do |
| 우체국 방문접수소포 | https://parcel.epost.go.kr/general.RetrieveGeneralNewGubun.parcel?isGuest=true |
| 우체국 창구 접수 안내 | https://parcel.epost.go.kr/ |
| CJ대한통운 개인택배예약 | https://www.cjlogistics.com/ko/tool/parcel/reservation-general |
| 한진택배 개인택배 예약 | https://hanjin.com/kor/CMS/DeliveryMgr/Reserve1.do?mCode=MN023 |
| 롯데택배 택배예약 | https://www.lotteglogis.com/home/reservation/delivery/form |

## 파일

- `index.html` — 비교 도구·이용 팁·FAQ
- `about.html`, `privacy.html` — 소개·문의, 개인정보처리방침(GA4 고지)
- `css/style.css` — 라이트/다크 대응 스타일, 인쇄 스타일
- `ads.txt`, `robots.txt`, `sitemap.xml`, `CNAME`, `favicon.svg`

## 분석·광고

- GA4: `G-WZWHDXFDX6`
- AdSense: `ca-pub-4256517596046842` (ads.txt만 배치, 광고 코드는 승인 후)
