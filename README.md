# apick-awesome-projects

[에이픽(APICK)](https://apick.app) REST API 를 API 키로 호출하는 실무용 프로젝트 모음입니다. 사업자·거래처 점검, 주소·지도, 경매·부동산, 차량, 웹 데이터, 검색·영상·뉴스, 문서 변환, AI 자동화 스킬까지 **223개** 저장소가 있습니다(Node.js 114개 · Python 109개).

[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![APICK](https://img.shields.io/badge/API-apick.app-0a7cff)](https://apick.app)

## 모든 프로젝트의 공통점

- 명령줄 도구 하나로 실행합니다(의존 패키지 없음: Node.js 18+ 또는 Python 3.9+).
- API 키는 `APICK_API_KEY` 환경변수(또는 `.env`)로만 받습니다. 명령줄 인자·로그에 키를 남기지 않습니다.
- CSV·텍스트·폴더를 입력으로 받아 CSV·JSON·마크다운·HTML 로 저장합니다.
- 유료 호출이 걱정되면 `--dry-run` 으로 호출 계획만 확인하고, 10회를 넘는 호출은 `--yes` 로 한 번 더 확인합니다.
- 재시도는 요청 제한(429)·일시 점검(503)만 합니다. 중복 과금을 막기 위해 그 밖의 실패는 다시 보내지 않습니다.
- 시험(`node --test` · `python -m unittest`)은 모의 응답만 사용하므로 키·네트워크가 필요 없습니다.

## 시작하기

```bash
git clone https://github.com/lead788/apick-biz-status-bulk.git
cd apick-biz-status-bulk
cp .env.example .env     # APICK_API_KEY 를 채웁니다
node bin/biz-status-bulk.mjs examples/sample.csv --out result.csv
```

API 키는 [apick.app](https://apick.app) 가입 후 마이페이지에서 발급합니다.

## 자동화 툴 (192개)

| # | 저장소 | 언어 | 이름 | 하는 일 |
| --- | --- | --- | --- | --- |
| 1 | [apick-academy-lead-finder](https://github.com/lead788/apick-academy-lead-finder) | Node.js | 학원·교육기관 찾기 | 학원·교습소·교육 서비스 사업자를 지역별로 찾아 목록으로 만듭니다. |
| 2 | [apick-address-autocomplete-cli](https://github.com/lead788/apick-address-autocomplete-cli) | Node.js | 주소 자동완성 후보 추출 | 입력한 주소 일부로 완성 후보와 우편번호·건물명을 뽑습니다. 주소 입력 UI 시험·보정에 씁니다. |
| 3 | [apick-address-confidence-filter](https://github.com/lead788/apick-address-confidence-filter) | Python | 주소 일치도 선별 | 표준화 결과의 일치도를 보고 정확히 일치하지 않은 주소만 골라 확인 대상으로 표시합니다. |
| 4 | [apick-address-duplicate-check](https://github.com/lead788/apick-address-duplicate-check) | Node.js | 주소 중복·동일 여부 비교 | 두 주소 열을 비교해 같은 장소인지 판정합니다. 고객 DB 병합·중복 제거에 씁니다. |
| 5 | [apick-address-quality-audit](https://github.com/lead788/apick-address-quality-audit) | Node.js | 주소 데이터 품질 점검 | 고객·배송 주소 DB 의 주소 품질을 등급(A~F)과 문제 항목으로 점검해 정정 대상을 가립니다. |
| 6 | [apick-address-search-cli](https://github.com/lead788/apick-address-search-cli) | Python | 도로명주소 검색기 | 검색어로 도로명·지번 주소와 우편번호를 찾아 목록으로 출력합니다. 폼 입력 보조·콜센터 주소 확인용. |
| 7 | [apick-address-standardizer](https://github.com/lead788/apick-address-standardizer) | Node.js | 주소 표준화·코드 부여 | 흩어진 주소 목록을 표준 주소·우편번호·법정동 코드·PNU·좌표로 정리하는 데이터 정제 도구입니다. |
| 8 | [apick-admin-code-mapper](https://github.com/lead788/apick-admin-code-mapper) | Python | 행정구역 코드 매핑 | 주소에 법정동·행정동·시군구 코드를 붙여 통계·지도 데이터와 조인할 수 있게 합니다. |
| 9 | [apick-admin-dong-lookup](https://github.com/lead788/apick-admin-dong-lookup) | Python | 행정동 조회 | 주소가 속한 행정동과 행정동코드를 찾아 줍니다. 법정동과 달라 헷갈리는 지역에 씁니다. |
| 10 | [apick-app-review-collector](https://github.com/lead788/apick-app-review-collector) | Python | 앱 리뷰 수집·평점 요약 | 앱스토어 앱의 리뷰를 모아 평점별 건수와 최근 불만 리뷰를 정리합니다. |
| 11 | [apick-apt-median-board](https://github.com/lead788/apick-apt-median-board) | Python | 아파트 단지별 중위 거래가 | 시군구·월별로 단지별 거래 수와 중위 거래가를 뽑아 시세판을 만듭니다. |
| 12 | [apick-apt-trade-report](https://github.com/lead788/apick-apt-trade-report) | Node.js | 아파트 실거래가 월간 리포트 | 시군구 코드와 계약월로 단지별 거래 건수·중위 거래가·㎡당 가격을 정리한 월간 시세 리포트를 만듭니다. |
| 13 | [apick-auction-address-finder](https://github.com/lead788/apick-auction-address-finder) | Python | 주소로 경매 물건 찾기 | 주소(지번·도로명 일부)로 진행 중인 경매 물건을 찾아 일치 점수와 함께 목록으로 보여 줍니다. |
| 14 | [apick-auction-apartment-search](https://github.com/lead788/apick-auction-apartment-search) | Node.js | 경매 아파트 물건 검색 | 법원경매 아파트 물건을 지역·기간별로 찾아 감정가와 최저가를 표로 만듭니다. |
| 15 | [apick-auction-bid-watch](https://github.com/lead788/apick-auction-bid-watch) | Python | 경매 물건 가격·기일 변동 감시 | 관심 조건의 경매 물건을 정기적으로 조회해 최저가·매각기일·상태가 바뀐 물건만 알려 줍니다. |
| 16 | [apick-auction-case-lookup](https://github.com/lead788/apick-auction-case-lookup) | Node.js | 경매 사건 상세 일괄 조회 | 사건번호·법원 목록으로 사건명·접수일·청구금액·진행 상태와 첫 물건의 최저가·매각기일을 조회합니다. |
| 17 | [apick-auction-change-feed](https://github.com/lead788/apick-auction-change-feed) | Python | 경매 신규·변경 피드 수집 | 지정 시각 이후 새로 나오거나 바뀐 경매 물건을 기록 순서대로 받아 신규·변경·매각·유찰 유형별로 정리합니다. |
| 18 | [apick-auction-daily-digest](https://github.com/lead788/apick-auction-daily-digest) | Node.js | 경매 물건 일일 다이제스트 | 지역·종류·기일 조건으로 경매 물건을 검색해 감정가·최저가·유찰 횟수 표를 만들고 유찰이 많은 물건을 표시합니다. |
| 19 | [apick-auction-failed-list](https://github.com/lead788/apick-auction-failed-list) | Python | 유찰 물건 모아보기 | 법원경매 물건 중 유찰이 반복된 물건을 골라 최저가와 매각기일을 정리합니다. |
| 20 | [apick-auction-market-stats](https://github.com/lead788/apick-auction-market-stats) | Node.js | 경매 시장 통계 리포트 | 지역·기간별 매각률·평균 유찰 횟수·낙찰가율(중앙값)을 물건 종류별로 비교하는 시장 리포트를 만듭니다. |
| 21 | [apick-auction-price-estimate](https://github.com/lead788/apick-auction-price-estimate) | Python | 경매 예상 낙찰가 추정표 | 사건번호·법원으로 같은 조건 매각 통계 기반의 예상 낙찰가 범위(하한·중간·상한)와 낙찰 확률을 표로 만듭니다. |
| 22 | [apick-bank-code-table](https://github.com/lead788/apick-bank-code-table) | Python | 금융기관 코드표 내보내기 | 금융기관 코드·이름 표를 내려받아 CSV 로 저장합니다. 정산 시스템 코드 매핑에 씁니다. |
| 23 | [apick-batch-geocoder](https://github.com/lead788/apick-batch-geocoder) | Node.js | 주소 좌표 변환기 | 주소 CSV 를 경도·위도와 PNU 로 바꾸고 개별공시지가까지 붙여 지도·분석용 데이터로 만듭니다. |
| 24 | [apick-beauty-shop-finder](https://github.com/lead788/apick-beauty-shop-finder) | Python | 미용·뷰티 매장 찾기 | 미용실·네일·피부관리 등 뷰티 업종 사업장을 지역별로 찾아 목록으로 저장합니다. |
| 25 | [apick-bid-award-analysis](https://github.com/lead788/apick-bid-award-analysis) | Python | 낙찰 결과 분석표 | 낙찰 결과를 모아 업체별 낙찰 건수·낙찰금액을 집계해 경쟁사 수주 현황을 봅니다. |
| 26 | [apick-bid-deadline-board](https://github.com/lead788/apick-bid-deadline-board) | Python | 입찰 마감 임박 게시판 | 입찰공고의 공고명·수요기관·마감·추정금액을 표로 모아 마감 일정을 챙깁니다. |
| 27 | [apick-bid-notice-digest](https://github.com/lead788/apick-bid-notice-digest) | Node.js | 입찰 공고 다이제스트 | 물품·공사·용역 입찰 공고를 모아 공고명·수요기관·마감·추정금액 표를 만들고 새 공고만 표시합니다. |
| 28 | [apick-biz-closure-watch](https://github.com/lead788/apick-biz-closure-watch) | Python | 거래처 폐업·휴업 변동 감시 | 거래처 사업자번호를 정기적으로 조회해 지난 실행 대비 상태가 바뀐 거래처만 알려 줍니다. |
| 29 | [apick-biz-company-package](https://github.com/lead788/apick-biz-company-package) | Python | 기업 정보 패키지 조회 | 기업 단위로 묶인 사업자 정보를 키워드와 지역으로 받아 표로 저장합니다. |
| 30 | [apick-biz-keyword-search](https://github.com/lead788/apick-biz-keyword-search) | Node.js | 사업자 키워드 검색 | 상호·업종 키워드와 지역으로 사업자를 검색해 CSV 로 저장합니다. 영업 상태·업종·직원수를 한 표로 봅니다. |
| 31 | [apick-biz-lead-package](https://github.com/lead788/apick-biz-lead-package) | Node.js | 영업 대상 패키지 조회 | 영업용으로 묶인 사업자 목록(주소 전체 포함)을 지역·키워드로 받아 표로 저장합니다. |
| 32 | [apick-biz-market-stats](https://github.com/lead788/apick-biz-market-stats) | Node.js | 지역 업종 시장 통계 | 지역별 사업자 수를 업종별로 집계해 시장 규모를 한눈에 봅니다. 창업·입지 검토용입니다. |
| 33 | [apick-biz-pro-search](https://github.com/lead788/apick-biz-pro-search) | Python | 사업자 정밀 검색(전문가용) | 기업 규모·업종 코드까지 담긴 확장 검색 결과를 표로 내보냅니다. 한 쪽에 20건씩 나옵니다. |
| 34 | [apick-biz-region-package](https://github.com/lead788/apick-biz-region-package) | Python | 지역 시장 패키지 조회 | 시·군·구 단위로 묶인 시장 통계 패키지를 받아 업종 분포를 표로 저장합니다. |
| 35 | [apick-biz-status-bulk](https://github.com/lead788/apick-biz-status-bulk) | Node.js | 사업자 상태 일괄 조회 | 사업자등록번호 CSV 를 읽어 계속·휴업·폐업 상태와 과세유형을 한 번에 조회하고 폐업 거래처를 표시합니다. |
| 36 | [apick-broken-page-check](https://github.com/lead788/apick-broken-page-check) | Node.js | 깨진 페이지 점검 | URL 목록을 열어 응답 코드가 정상(200)이 아닌 페이지를 골라냅니다. 링크 정리·리뉴얼 점검용입니다. |
| 37 | [apick-business-sector-lookup](https://github.com/lead788/apick-business-sector-lookup) | Node.js | 업태·종목 조회표 | 사업자번호로 업태·종목을 찾아 거래처 업종 분류표를 만듭니다. |
| 38 | [apick-cafe-lead-finder](https://github.com/lead788/apick-cafe-lead-finder) | Node.js | 카페·디저트 매장 찾기 | 카페·디저트 업종 사업장을 지역별로 찾아 상태와 함께 목록으로 만듭니다. |
| 39 | [apick-car-tax-by-year](https://github.com/lead788/apick-car-tax-by-year) | Python | 연식별 자동차세 계산표 | 차량 연식별로 차령·자동차세·합계를 계산해 표로 만듭니다. |
| 40 | [apick-car-tire-sheet](https://github.com/lead788/apick-car-tire-sheet) | Node.js | 차종별 타이어 규격표 | 차종·연식별 등급과 전륜 타이어 규격을 표로 정리합니다. |
| 41 | [apick-channel-top-videos](https://github.com/lead788/apick-channel-top-videos) | Node.js | 채널 영상 성과표 | 채널의 영상별 조회수·게시일을 모아 평균·최고 성과를 확인합니다. |
| 42 | [apick-clinic-directory](https://github.com/lead788/apick-clinic-directory) | Python | 의료기관 사업체 디렉터리 | 병·의원·약국 등 의료 관련 사업체를 지역별로 모아 디렉터리를 만듭니다. |
| 43 | [apick-closed-business-tracker](https://github.com/lead788/apick-closed-business-tracker) | Node.js | 폐업 사업체 추적 | 지역·업종별 폐업 사업체를 조회해 상권 이탈 현황을 표로 정리합니다. |
| 44 | [apick-company-mention-watch](https://github.com/lead788/apick-company-mention-watch) | Python | 기업 언급 뉴스 집계 | 회사명 목록의 뉴스를 모아 회사별 기사 수를 비교합니다. |
| 45 | [apick-company-news-digest](https://github.com/lead788/apick-company-news-digest) | Node.js | 기업 뉴스 다이제스트 | 회사명 목록의 최신 뉴스를 모아 거래처 이슈 모니터링 표를 만듭니다. |
| 46 | [apick-company-profile-sheet](https://github.com/lead788/apick-company-profile-sheet) | Python | 상장사 기업 개요 시트 | 고유번호 목록으로 기업 개요(대표·설립일·업종·홈페이지)를 모아 한 시트로 만듭니다. |
| 47 | [apick-competitor-sitemap-export](https://github.com/lead788/apick-competitor-sitemap-export) | Python | 경쟁사 페이지 구조 내보내기 | 경쟁 사이트의 페이지 주소 구조를 목록으로 뽑아 콘텐츠 구성을 파악합니다. |
| 48 | [apick-construction-firm-finder](https://github.com/lead788/apick-construction-firm-finder) | Node.js | 건설업체 찾기 | 건설·인테리어 업체를 지역별로 검색해 협력사 후보 목록을 만듭니다. |
| 49 | [apick-coordinate-to-zipcode](https://github.com/lead788/apick-coordinate-to-zipcode) | Node.js | 좌표 → 우편번호 변환 | 경도·위도 좌표를 도로명주소와 우편번호로 바꿔 줍니다. |
| 50 | [apick-corp-debt-ratio-sheet](https://github.com/lead788/apick-corp-debt-ratio-sheet) | Python | 기업 자산·부채 시트 | 법인의 자산·부채·자본을 표로 모아 재무 건전성을 점검합니다. |
| 51 | [apick-corp-finance-report](https://github.com/lead788/apick-corp-finance-report) | Python | 기업 재무 요약 리포트 | 법인등록번호로 매출·영업이익·순이익·자산·부채·자본을 뽑아 부채비율과 영업이익률까지 계산합니다. |
| 52 | [apick-corp-page-snapshot](https://github.com/lead788/apick-corp-page-snapshot) | Node.js | 링크드인 회사 정보 스냅샷 | 회사 페이지 URL 로 회사명·직원 수·업종·소개를 모아 영업·투자 리서치 표로 만듭니다. |
| 53 | [apick-corp-profit-board](https://github.com/lead788/apick-corp-profit-board) | Node.js | 기업 손익 현황판 | 법인의 매출·영업이익·순이익을 사업연도별로 표로 만듭니다. |
| 54 | [apick-crypto-premium-board](https://github.com/lead788/apick-crypto-premium-board) | Python | 가상자산 국내외 가격·프리미엄 보드 | 심볼 목록의 국내 거래소 가격·24시간 변동·해외 가격·프리미엄(%)을 보드로 만듭니다. |
| 55 | [apick-dart-annual-report-finder](https://github.com/lead788/apick-dart-annual-report-finder) | Python | 사업보고서 공시 찾기 | 기업의 정기공시(사업·반기·분기 보고서)만 골라 보고서명과 접수일을 정리합니다. |
| 56 | [apick-dart-balance-sheet-export](https://github.com/lead788/apick-dart-balance-sheet-export) | Python | 주요 재무 계정 내보내기 | 기업의 금액 상위 재무 계정(자산총계·매출 등)과 금액을 표로 내보냅니다. |
| 57 | [apick-dart-corp-info-bulk](https://github.com/lead788/apick-dart-corp-info-bulk) | Node.js | 상장사 기본정보 일괄 조회 | 기업코드 목록의 대표자·업종코드·홈페이지를 모아 기본정보 시트를 만듭니다. |
| 58 | [apick-debarred-company-screen](https://github.com/lead788/apick-debarred-company-screen) | Node.js | 입찰 제재 업체 스크리닝 | 사업자번호 목록이 입찰 참가 제한 등 제재 이력에 있는지 일괄 확인합니다. |
| 59 | [apick-disclosure-digest](https://github.com/lead788/apick-disclosure-digest) | Node.js | 전자공시 다이제스트 | 고유번호와 기간을 주면 공시 목록을 표로 만들어 날짜순으로 정리합니다. |
| 60 | [apick-disposable-email-filter](https://github.com/lead788/apick-disposable-email-filter) | Python | 일회용 이메일 걸러내기 | 이메일 목록에서 일회용 메일 주소를 골라 가입자 정리에 씁니다. |
| 61 | [apick-distance-calculator](https://github.com/lead788/apick-distance-calculator) | Python | 경로 거리·면적 계산기 | 경도,위도 좌표열로 총 거리·둘레·면적(㎡·평)을 계산합니다. 현장 측량 메모 정리에 씁니다. |
| 62 | [apick-district-area-report](https://github.com/lead788/apick-district-area-report) | Node.js | 행정구역 면적·경계 보고 | 행정구역 이름으로 면적(㎢·평)·둘레·중심 좌표를 조회해 표로 정리합니다. |
| 63 | [apick-dns-ip-count-audit](https://github.com/lead788/apick-dns-ip-count-audit) | Node.js | 도메인 IP 이중화 점검 | 도메인이 가리키는 IP 가 하나뿐인지 확인해 이중화가 안 된 도메인을 표시합니다. |
| 64 | [apick-dns-record-audit](https://github.com/lead788/apick-dns-record-audit) | Python | 도메인 DNS 조회 감사 | 도메인 목록의 IP 확인 결과를 정리하고 지난 실행과 달라진 도메인을 알려 줍니다. |
| 65 | [apick-domain-expiry-check](https://github.com/lead788/apick-domain-expiry-check) | Python | 도메인 만료일 점검 | 도메인 목록의 등록인·등록일·만료일을 모아 갱신 시점을 확인합니다. |
| 66 | [apick-domain-whois-report](https://github.com/lead788/apick-domain-whois-report) | Node.js | 도메인 등록 정보 보고서 | 도메인 목록의 등록인·등록일·만료일을 뽑아 만료 임박 도메인을 관리합니다. |
| 67 | [apick-ecommerce-license-check](https://github.com/lead788/apick-ecommerce-license-check) | Node.js | 통신판매업 신고 확인 | 사업자번호로 통신판매업 신고 이력과 운영 상태(정상영업·휴업·폐업)를 확인합니다. |
| 68 | [apick-email-draft-polisher](https://github.com/lead788/apick-email-draft-polisher) | Python | 이메일 초안 다듬기 | 업무 이메일 초안을 정중하고 읽기 쉬운 문장으로 다듬습니다. |
| 69 | [apick-email-lead-finder](https://github.com/lead788/apick-email-lead-finder) | Node.js | 이메일 보유 사업자 찾기 | 이메일 주소가 등록된 사업자만 모아 뉴스레터·제안서 발송 대상 목록을 만듭니다. |
| 70 | [apick-email-list-cleaner](https://github.com/lead788/apick-email-list-cleaner) | Node.js | 이메일 목록 정리기 | 이메일 주소 목록의 유효성·일회용·무료 메일 여부를 점검해 발송 전 목록을 깨끗하게 만듭니다. |
| 71 | [apick-email-risk-screen](https://github.com/lead788/apick-email-risk-screen) | Node.js | 이메일 위험도 선별 | 이메일 주소의 일회용·무료·역할 계정 여부와 위험도를 한 번에 확인해 가입·발송 대상을 걸러 냅니다. |
| 72 | [apick-employee-size-report](https://github.com/lead788/apick-employee-size-report) | Python | 거래처 직원 규모 리포트 | 사업자번호별 직원수와 설립일을 모아 거래처 규모를 비교합니다. |
| 73 | [apick-exchange-rate-report](https://github.com/lead788/apick-exchange-rate-report) | Node.js | 월평균 환율 리포트 | 월·통화를 지정해 원화 기준 월평균·연평균 환율 표를 만듭니다. 정산·결산 환산에 씁니다. |
| 74 | [apick-factory-finder](https://github.com/lead788/apick-factory-finder) | Python | 제조·공장 사업자 찾기 | 제조업·공장 사업자를 지역·키워드로 찾아 목록으로 저장합니다. |
| 75 | [apick-finance-firm-finder](https://github.com/lead788/apick-finance-firm-finder) | Python | 금융·보험 사업자 찾기 | 금융·보험·대부 관련 사업자를 지역별로 찾아 목록으로 저장합니다. |
| 76 | [apick-financials-table](https://github.com/lead788/apick-financials-table) | Node.js | 주요 재무 계정 표 | 고유번호와 사업연도로 금액이 큰 주요 재무 계정(자산총계·매출 등)을 계정·금액 표로 만듭니다. |
| 77 | [apick-fx-basket-report](https://github.com/lead788/apick-fx-basket-report) | Node.js | 통화 바스켓 환율 리포트 | 여러 통화의 단위·월평균·연평균 환율을 한 표로 비교합니다. |
| 78 | [apick-geojson-area-calculator](https://github.com/lead788/apick-geojson-area-calculator) | Python | GeoJSON 면적·둘레 계산 | GeoJSON 파일의 도형 종류·면적(㎡·평)·둘레·꼭짓점 수를 계산해 표로 보여 줍니다. |
| 79 | [apick-google-keyword-rank](https://github.com/lead788/apick-google-keyword-rank) | Node.js | 구글 키워드 순위 점검 | 키워드별 내 도메인의 구글 노출 순위를 확인해 순위가 낮은 키워드를 표시합니다. |
| 80 | [apick-google-serp-export](https://github.com/lead788/apick-google-serp-export) | Python | 구글 검색결과 내보내기 | 검색어의 구글 검색 결과 제목·요약·주소를 표로 저장합니다. 경쟁 키워드 조사용입니다. |
| 81 | [apick-hiring-signal-tracker](https://github.com/lead788/apick-hiring-signal-tracker) | Python | 채용 신호 추적기 | 키워드별 채용공고 건수 변화를 기록해 기업의 확장·축소 신호를 추적합니다. |
| 82 | [apick-holiday-calendar-export](https://github.com/lead788/apick-holiday-calendar-export) | Node.js | 공휴일 달력 내보내기 | 월 목록의 공휴일·대체공휴일 이름과 날짜를 CSV 로 내려받아 근무일 계산·일정 시스템에 씁니다. |
| 83 | [apick-holiday-month-check](https://github.com/lead788/apick-holiday-month-check) | Python | 월별 휴일 확인표 | 월별 공휴일과 대체공휴일을 표로 뽑아 영업일 계산·일정 계획에 씁니다. |
| 84 | [apick-html-source-saver](https://github.com/lead788/apick-html-source-saver) | Node.js | HTML 원본 저장 | URL 의 HTML 원본을 파일로 저장하고 글자 수를 표로 정리합니다. 구조 분석·백업용입니다. |
| 85 | [apick-image-safety-check](https://github.com/lead788/apick-image-safety-check) | Node.js | 이미지 유해성 점검 | 업로드 대기 이미지가 유해(선정적) 콘텐츠인지 일괄 점검해 걸러냅니다. |
| 86 | [apick-intl-rate-compare](https://github.com/lead788/apick-intl-rate-compare) | Python | 해외 금리 비교표 | 통화별 만기별 해외 금리를 표로 모아 최고·최저 금리를 비교합니다. |
| 87 | [apick-intl-rate-tracker](https://github.com/lead788/apick-intl-rate-tracker) | Node.js | 해외 금리 비교표 | 통화·만기별 해외 금리를 표로 모아 통화별 최고·최저 금리를 비교합니다. |
| 88 | [apick-ip-country-isp-report](https://github.com/lead788/apick-ip-country-isp-report) | Node.js | IP 국가·통신사 리포트 | IP 목록의 국가·통신사·ASN 을 모아 접속 분포를 봅니다. |
| 89 | [apick-ip-reputation-bulk](https://github.com/lead788/apick-ip-reputation-bulk) | Python | IP 평판·위치 일괄 조회 | 접속 로그의 IP 목록을 국가·통신사·VPN·중계접속·호스팅 여부로 분류해 이상 접속을 가려냅니다. |
| 90 | [apick-it-company-finder](https://github.com/lead788/apick-it-company-finder) | Python | IT 기업 목록 수집 | 소프트웨어·IT 서비스 기업을 지역별로 모아 파트너·고객 후보를 정리합니다. |
| 91 | [apick-jeonse-deposit-board](https://github.com/lead788/apick-jeonse-deposit-board) | Node.js | 단지별 전세 보증금 시세 | 시군구·월별로 단지별 중위 보증금과 거래 수를 표로 만듭니다. |
| 92 | [apick-jeonse-ratio-report](https://github.com/lead788/apick-jeonse-ratio-report) | Python | 전세가율·전월세 리포트 | 시군구·계약월의 전월세 거래로 전세 비중·중위 보증금·전세가율을 단지별로 정리합니다. |
| 93 | [apick-job-page-snapshot](https://github.com/lead788/apick-job-page-snapshot) | Python | 링크드인 채용공고 요약 | 채용공고 URL 의 직무·회사·지역·게시일을 표로 모아 채용 시장 동향을 봅니다. |
| 94 | [apick-job-postings-finder](https://github.com/lead788/apick-job-postings-finder) | Node.js | 채용공고 모음 | 직무 키워드로 채용공고를 모아 회사·지역·마감일 표를 만듭니다. 인재 시장 조사용입니다. |
| 95 | [apick-job-region-board](https://github.com/lead788/apick-job-region-board) | Python | 채용공고 지역별 현황 | 키워드 채용공고를 지역별로 세어 어느 지역에서 많이 뽑는지 봅니다. |
| 96 | [apick-juso-zip-search](https://github.com/lead788/apick-juso-zip-search) | Node.js | 도로명주소·우편번호 검색 | 검색어로 도로명주소와 우편번호·건물명을 찾아 표로 보여 줍니다. |
| 97 | [apick-keyword-news-clipping](https://github.com/lead788/apick-keyword-news-clipping) | Node.js | 키워드 뉴스 스크랩 | 키워드별 구글 뉴스 제목·언론사·날짜·링크를 스크랩해 표로 저장합니다. |
| 98 | [apick-kimchi-premium-alert](https://github.com/lead788/apick-kimchi-premium-alert) | Node.js | 김치 프리미엄 알림표 | 심볼별 국내가·해외가와 프리미엄을 보고 기준 이상 차이가 나는 심볼을 표시합니다. |
| 99 | [apick-kr-search-rank-check](https://github.com/lead788/apick-kr-search-rank-check) | Node.js | 네이버 검색 노출 순위 점검 | 키워드의 네이버 검색 노출 순위를 확인해 표로 기록합니다. |
| 100 | [apick-land-area-sheet](https://github.com/lead788/apick-land-area-sheet) | Python | 토지 면적·공시지가 시트 | 주소별 면적·지목·기준연도·공시지가를 시트 한 장으로 정리합니다. |
| 101 | [apick-land-price-geocoder](https://github.com/lead788/apick-land-price-geocoder) | Python | 주소별 공시지가 조회 | 주소 목록을 정제하고 해당 필지의 공시지가와 고시월을 함께 받아 표로 만듭니다. |
| 102 | [apick-land-price-lookup](https://github.com/lead788/apick-land-price-lookup) | Python | 토지 특성·공시지가 조회 | 주소로 지목·면적·용도지역·이용상황과 최근 공시지가를 한 표로 모아 토지 검토 자료를 만듭니다. |
| 103 | [apick-land-zone-report](https://github.com/lead788/apick-land-zone-report) | Node.js | 용도지역·지목 조회 | 주소별 지목·용도지역·토지 이용상황을 조회해 토지 검토표를 만듭니다. |
| 104 | [apick-link-inventory](https://github.com/lead788/apick-link-inventory) | Python | 페이지 링크 인벤토리 | 페이지 안의 링크를 모두 뽑아 내부·외부 구분과 함께 표로 만듭니다. |
| 105 | [apick-loan-rate-board](https://github.com/lead788/apick-loan-rate-board) | Node.js | 대출 기준금리 시세판 | 기준일의 대출 관련 금리 지표를 표로 모아 최고·최저 금리를 확인합니다. |
| 106 | [apick-loan-rate-tracker](https://github.com/lead788/apick-loan-rate-tracker) | Python | 금리 지표 변동 추적 | 기준일의 금리 지표를 표로 저장하고 지난 실행 대비 바뀐 항목을 알려 줍니다. |
| 107 | [apick-local-place-scan](https://github.com/lead788/apick-local-place-scan) | Python | 지도 장소 검색 리스트 | 키워드로 지도 장소를 검색해 이름·주소·평점·전화 목록을 만듭니다. 상권·경쟁사 조사용입니다. |
| 108 | [apick-low-rating-review-filter](https://github.com/lead788/apick-low-rating-review-filter) | Node.js | 낮은 평점 리뷰 모아보기 | 앱 리뷰 중 평점 2 이하를 골라 불만 내용을 모아 봅니다. |
| 109 | [apick-marketing-target-finder](https://github.com/lead788/apick-marketing-target-finder) | Node.js | 마케팅 대상 사업자 찾기 | 영업·마케팅 연락 대상이 될 사업자를 지역·키워드로 찾아 목록으로 저장합니다. |
| 110 | [apick-meeting-notes-summarizer](https://github.com/lead788/apick-meeting-notes-summarizer) | Node.js | 회의록 요약기 | 회의록 텍스트를 읽어 결정 사항 중심으로 짧게 요약합니다. |
| 111 | [apick-mini-site-crawler](https://github.com/lead788/apick-mini-site-crawler) | Node.js | 미니 사이트 크롤러 | 시작 URL 에서 링크를 따라 몇 장의 페이지를 읽어 제목·상태·응답시간을 표로 만듭니다. |
| 112 | [apick-mobile-lead-finder](https://github.com/lead788/apick-mobile-lead-finder) | Python | 휴대전화 보유 사업자 찾기 | 연락 가능한 휴대전화 번호가 있는 사업자만 모아 목록으로 만듭니다. |
| 113 | [apick-mobile-number-filter](https://github.com/lead788/apick-mobile-number-filter) | Node.js | 휴대전화 번호 선별 | 전화번호 목록에서 휴대전화(모바일) 번호만 골라 문자 발송 대상을 만듭니다. |
| 114 | [apick-naver-keyword-rank](https://github.com/lead788/apick-naver-keyword-rank) | Python | 네이버 키워드 순위 점검 | 키워드별 네이버 노출 순위를 확인해 10위 밖으로 밀린 키워드를 표시합니다. |
| 115 | [apick-nearby-business-scan](https://github.com/lead788/apick-nearby-business-scan) | Python | 반경 내 사업체 스캔 | 기준 지점 주변 반경 안의 사업체를 찾아 경쟁업체·제휴 후보를 정리합니다. |
| 116 | [apick-neighborhood-profile](https://github.com/lead788/apick-neighborhood-profile) | Python | 입지 주변 시설 프로필 | 주소 주변 반경 안의 편의점·지하철역 등 시설 수와 가장 가까운 곳을 표로 정리합니다. |
| 117 | [apick-new-business-radar](https://github.com/lead788/apick-new-business-radar) | Python | 신규 개업 사업체 레이더 | 신규 개업 사업체를 지역별로 모아 지난 실행과 비교해 새로 나타난 곳만 알려 줍니다. |
| 118 | [apick-news-keyword-monitor](https://github.com/lead788/apick-news-keyword-monitor) | Python | 구글 뉴스 키워드 모니터 | 키워드별 최신 뉴스를 모아 언론사·제목·링크 표로 만들고 지난 실행과 비교해 새 기사만 표시합니다. |
| 119 | [apick-news-source-count](https://github.com/lead788/apick-news-source-count) | Python | 뉴스 언론사별 집계 | 키워드 뉴스를 언론사별로 세어 어느 매체가 많이 다루는지 봅니다. |
| 120 | [apick-og-image-checker](https://github.com/lead788/apick-og-image-checker) | Python | 대표 이미지(OG) 점검 | 페이지 목록의 대표 이미지가 설정됐는지 확인해 공유 미리보기 누락을 찾습니다. |
| 121 | [apick-online-seller-finder](https://github.com/lead788/apick-online-seller-finder) | Python | 온라인 판매업자 찾기 | 통신판매업을 하는 사업자를 지역·키워드로 찾아 목록으로 저장합니다. |
| 122 | [apick-outbound-link-audit](https://github.com/lead788/apick-outbound-link-audit) | Node.js | 외부 링크 점검 | 페이지의 링크를 내부·외부로 나눠 외부로 나가는 링크를 정리합니다. |
| 123 | [apick-page-change-monitor](https://github.com/lead788/apick-page-change-monitor) | Node.js | 웹페이지 변경 감시 | URL 의 본문 지문을 저장해 두고, 다음 실행 때 내용이 바뀐 페이지만 알려 줍니다. |
| 124 | [apick-page-layout-blocks](https://github.com/lead788/apick-page-layout-blocks) | Node.js | 페이지 텍스트 블록 좌표 추출 | 페이지를 그려 텍스트 블록의 위치·크기를 좌표와 함께 표로 뽑습니다. 화면 구조 분석용입니다. |
| 125 | [apick-page-scrape-report](https://github.com/lead788/apick-page-scrape-report) | Python | 페이지 스크랩 리포트 | 페이지 하나의 제목·최종 주소·언어·본문 길이·표 개수를 스크랩해 표로 정리합니다. |
| 126 | [apick-parcel-bulk-tracker](https://github.com/lead788/apick-parcel-bulk-tracker) | Node.js | 택배 일괄 추적 | 운송장번호 목록을 조회해 택배사·현재 상태·마지막 위치를 한 표로 만들고 배송 완료 건을 집계합니다. |
| 127 | [apick-parcel-carrier-report](https://github.com/lead788/apick-parcel-carrier-report) | Node.js | 택배사 지정 추적 리포트 | 택배사와 운송장번호가 함께 적힌 CSV 를 읽어 택배사별 배송 현황을 보고서로 만듭니다. |
| 128 | [apick-parcel-timeline-export](https://github.com/lead788/apick-parcel-timeline-export) | Python | 배송 이력 타임라인 내보내기 | 운송장 하나의 전체 배송 이력(시각·위치·단계)을 행 단위로 내려받아 클레임 증빙 표를 만듭니다. |
| 129 | [apick-partner-contact-sheet](https://github.com/lead788/apick-partner-contact-sheet) | Python | 거래처 연락처 시트 | 사업자번호로 대표자·전화·주소를 모아 거래처 연락처 시트를 만듭니다. |
| 130 | [apick-phishing-lookalike-check](https://github.com/lead788/apick-phishing-lookalike-check) | Node.js | 유사 사이트(피싱 의심) 점검 | 의심 URL 이 공식 사이트와 얼마나 비슷한지 유사도로 확인해 피싱 사이트를 가려냅니다. |
| 131 | [apick-phone-list-validator](https://github.com/lead788/apick-phone-list-validator) | Python | 전화번호 목록 검증기 | 전화번호 목록의 형식·회선 유형(모바일·유선)·국가를 점검해 문자 발송 대상 목록을 정리합니다. |
| 132 | [apick-place-finder](https://github.com/lead788/apick-place-finder) | Node.js | 장소(POI) 검색 | 상호·장소명 키워드로 장소를 찾아 분류·주소·좌표를 표로 만듭니다. |
| 133 | [apick-pnu-code-extractor](https://github.com/lead788/apick-pnu-code-extractor) | Python | 주소 → PNU·법정동 코드 추출 | 주소 검색 결과에서 PNU·법정동코드·시군구코드를 뽑아 부동산 시스템에 붙일 수 있는 표로 만듭니다. |
| 134 | [apick-pnu-exporter](https://github.com/lead788/apick-pnu-exporter) | Node.js | 주소 → PNU 내보내기 | 주소 목록을 PNU(필지고유번호)와 법정동코드로 바꿔 부동산 시스템 입력용 표를 만듭니다. |
| 135 | [apick-price-drop-monitor](https://github.com/lead788/apick-price-drop-monitor) | Python | 상품 페이지 가격 변동 감시 | 상품 페이지의 현재 가격을 확인해 지난 가격과 비교하고 내린 상품을 알려 줍니다. |
| 136 | [apick-procurement-vendor-finder](https://github.com/lead788/apick-procurement-vendor-finder) | Python | 조달 납품업체 찾기 | 공공조달 납품 이력이 있는 업체를 지역·키워드로 찾아 목록으로 저장합니다. |
| 137 | [apick-public-price-cagr](https://github.com/lead788/apick-public-price-cagr) | Node.js | 공시가격 연평균 상승률 | 필지의 공시가격 시계열에서 연평균 상승률을 뽑아 비교합니다. |
| 138 | [apick-public-price-history](https://github.com/lead788/apick-public-price-history) | Node.js | 공동주택 공시가격 추이 | PNU 로 연도별 공시가격·㎡당 가격·증감률을 표로 만들고 추세와 연평균 상승률을 요약합니다. |
| 139 | [apick-public-price-trend](https://github.com/lead788/apick-public-price-trend) | Python | 공시가격 추이표 | PNU별 연도별 공시가격과 증감률·추세를 표로 만듭니다. |
| 140 | [apick-realestate-news-brief](https://github.com/lead788/apick-realestate-news-brief) | Python | 부동산 뉴스 브리핑 표 | 키워드별 부동산 뉴스 헤드라인(제목·언론사·발행일·링크)을 표로 모아 아침 브리핑에 씁니다. |
| 141 | [apick-realty-agency-leads](https://github.com/lead788/apick-realty-agency-leads) | Node.js | 부동산 업종 사업체 리드 | 부동산 중개·관리 관련 사업체를 지역별로 모아 영업 리스트를 만듭니다. |
| 142 | [apick-recall-fleet-check](https://github.com/lead788/apick-recall-fleet-check) | Python | 차량 리콜 일괄 점검 | 보유 차량 번호 목록의 리콜 대상 여부와 리콜 제목을 한 번에 확인합니다. |
| 143 | [apick-region-closure-rate](https://github.com/lead788/apick-region-closure-rate) | Python | 지역 영업·폐업 현황 | 지역의 영업·휴업·폐업 사업자 수를 상태별로 모아 폐업 비중을 확인합니다. |
| 144 | [apick-regional-lead-finder](https://github.com/lead788/apick-regional-lead-finder) | Node.js | 지역별 사업체 리드 찾기 | 시·도·시군구와 키워드로 사업체를 검색해 영업 후보 목록 CSV 를 만듭니다. |
| 145 | [apick-restaurant-lead-finder](https://github.com/lead788/apick-restaurant-lead-finder) | Node.js | 외식업 사업체 목록 | 음식점·외식업 사업체를 지역별로 모아 식자재·POS 영업용 리스트를 만듭니다. |
| 146 | [apick-reverse-geocode-csv](https://github.com/lead788/apick-reverse-geocode-csv) | Python | 좌표 주소 변환기 | 경도,위도 목록을 지번·도로명 주소와 행정구역으로 바꿉니다. 현장 수집 좌표 정리에 씁니다. |
| 147 | [apick-reverse-ip-domains](https://github.com/lead788/apick-reverse-ip-domains) | Node.js | 동일 IP 도메인 조회 | IP 하나에 연결된 도메인 목록과 마지막 확인일을 조회해 같은 서버를 쓰는 사이트를 찾습니다. |
| 148 | [apick-road-address-search](https://github.com/lead788/apick-road-address-search) | Node.js | 도로명주소 검색(좌표 포함) | 검색어로 도로명·지번 주소를 찾아 우편번호와 좌표까지 표로 정리합니다. |
| 149 | [apick-scale-company-finder](https://github.com/lead788/apick-scale-company-finder) | Node.js | 기업 규모별 사업자 찾기 | 직원수 기준 규모 정보가 담긴 사업자 목록을 지역·키워드로 찾아 표로 저장합니다. |
| 150 | [apick-seo-metadata-audit](https://github.com/lead788/apick-seo-metadata-audit) | Node.js | SEO 메타데이터 점검표 | URL 목록의 제목·설명·대표 이미지·언어를 모아 비어 있거나 너무 긴 항목을 표시합니다. |
| 151 | [apick-serp-rank-tracker](https://github.com/lead788/apick-serp-rank-tracker) | Node.js | 구글 검색 순위 추적 | 키워드별로 내 도메인의 구글 검색 순위를 확인하고 지난 실행과 비교해 변동을 표시합니다. |
| 152 | [apick-shopping-price-compare](https://github.com/lead788/apick-shopping-price-compare) | Node.js | 쇼핑 최저가 비교표 | 상품 키워드의 쇼핑 검색 결과로 판매처·가격을 모아 최저가 순으로 정리합니다. |
| 153 | [apick-sigungu-code-table](https://github.com/lead788/apick-sigungu-code-table) | Node.js | 시군구 코드표 만들기 | 주소 목록에서 시도·시군구와 시군구코드·법정동코드만 뽑아 코드표를 만듭니다. |
| 154 | [apick-site-keyword-finder](https://github.com/lead788/apick-site-keyword-finder) | Python | 사이트 안 키워드 찾기 | 사이트 안에서 키워드가 나온 페이지를 찾아 제목과 주소를 표로 만듭니다. |
| 155 | [apick-site-score-report](https://github.com/lead788/apick-site-score-report) | Node.js | 입지 점수 리포트 | 후보지 주소 목록의 입지 점수를 계산해 순위표로 만들어 점포·사무실 입지를 비교합니다. |
| 156 | [apick-site-search-cli](https://github.com/lead788/apick-site-search-cli) | Node.js | 사이트 내부 검색 도구 | 지정한 사이트 안에서 검색어와 관련된 페이지를 찾아 목록으로 보여 줍니다. |
| 157 | [apick-site-url-exporter](https://github.com/lead788/apick-site-url-exporter) | Node.js | 사이트 URL 목록 내보내기 | 사이트 하나의 페이지 주소 목록을 뽑아 CSV 로 저장합니다. 리뉴얼·SEO 점검의 첫 단계입니다. |
| 158 | [apick-sitemap-lister](https://github.com/lead788/apick-sitemap-lister) | Node.js | 사이트맵 URL 목록 | 사이트의 사이트맵을 읽어 페이지 주소 목록을 만듭니다. 검색어로 거를 수 있습니다. |
| 159 | [apick-spam-number-screen](https://github.com/lead788/apick-spam-number-screen) | Node.js | 스팸 의심 번호 판별 | 고객센터·영업팀에 걸려 오는 번호가 스팸·보이스피싱으로 신고된 번호인지 일괄 확인합니다. |
| 160 | [apick-sqm-price-ranking](https://github.com/lead788/apick-sqm-price-ranking) | Node.js | ㎡당 거래가 비교표 | 단지별 ㎡당 중위 거래가와 면적을 비교표로 만듭니다. |
| 161 | [apick-store-category-scan](https://github.com/lead788/apick-store-category-scan) | Python | 업종별 매장 분포 스캔 | 키워드로 장소를 검색해 대분류·중분류별 매장 수를 집계합니다. 상권 조사용입니다. |
| 162 | [apick-structured-extract](https://github.com/lead788/apick-structured-extract) | Node.js | 웹페이지 구조화 추출 | 페이지에서 원하는 항목(예: 상품명·가격·재고)을 지시문으로 뽑아 표로 저장합니다. |
| 163 | [apick-subsidy-finder](https://github.com/lead788/apick-subsidy-finder) | Python | 지원사업·보조금 찾기 | 키워드로 지원사업·보조금 공고를 찾아 기관·마감일·지원 내용을 표로 정리합니다. |
| 164 | [apick-tax-type-classifier](https://github.com/lead788/apick-tax-type-classifier) | Python | 과세유형별 거래처 분류 | 사업자번호 목록을 일반·간이·면세 과세유형별로 나눠 부가세 처리 방식을 한눈에 봅니다. |
| 165 | [apick-text-diff-report](https://github.com/lead788/apick-text-diff-report) | Python | 페이지 변경 비교 | 기준 URL 과 비교 URL 의 본문을 견줘 추가·삭제된 줄을 표로 정리합니다. |
| 166 | [apick-text-polisher](https://github.com/lead788/apick-text-polisher) | Node.js | 문장 다듬기 도구 | 초안 문장을 읽기 좋은 문장으로 다듬어 줍니다. 공지·메일 초안 정리에 씁니다. |
| 167 | [apick-text-summarizer](https://github.com/lead788/apick-text-summarizer) | Python | 긴 글 요약기 | 긴 글(회의록·기사·보고서) 텍스트를 읽어 핵심만 요약합니다. |
| 168 | [apick-toll-fleet-check](https://github.com/lead788/apick-toll-fleet-check) | Node.js | 법인 차량 통행료 미납 점검 | 법인 차량 번호 목록의 하이패스 통행료 미납 여부를 한 번에 점검합니다. |
| 169 | [apick-toll-unpaid-check](https://github.com/lead788/apick-toll-unpaid-check) | Python | 통행료 미납 차량 점검 | 차량번호 목록의 고속도로 통행료 미납 대상 여부와 건수를 점검합니다. |
| 170 | [apick-trade-anomaly-finder](https://github.com/lead788/apick-trade-anomaly-finder) | Node.js | 실거래 이상 거래 탐지 | 실거래 신고 중 단지 중위가 대비 크게 벗어나거나 직거래인 이상 거래를 사유와 함께 뽑아냅니다. |
| 171 | [apick-upload-image-moderator](https://github.com/lead788/apick-upload-image-moderator) | Python | 업로드 이미지 유해성 검수 | 업로드 이미지 폴더의 유해 점수를 계산해 기준을 넘는 파일을 표시합니다. |
| 172 | [apick-url-markdown-batch](https://github.com/lead788/apick-url-markdown-batch) | Python | URL → 마크다운 일괄 변환 | URL 목록을 마크다운으로 바꿔 저장하고 제목·단어 수·잘림 여부를 표로 정리합니다. |
| 173 | [apick-url-similarity-check](https://github.com/lead788/apick-url-similarity-check) | Python | 두 URL 내용 유사도 비교 | 두 페이지의 내용이 얼마나 비슷한지 점수로 비교합니다. 도용·중복 콘텐츠 점검에 씁니다. |
| 174 | [apick-usd-monthly-average](https://github.com/lead788/apick-usd-monthly-average) | Python | 달러 월평균 환율표 | 월별 달러 평균 환율을 표로 만들어 정산·결산에 씁니다. |
| 175 | [apick-vehicle-catalog-export](https://github.com/lead788/apick-vehicle-catalog-export) | Node.js | 차량 카탈로그 내보내기 | 제조사·차명·연식 조건의 차량 목록을 내려받아 타이어 규격 등과 함께 CSV 로 저장합니다. |
| 176 | [apick-vehicle-emission-lookup](https://github.com/lead788/apick-vehicle-emission-lookup) | Python | 배출가스 인증 정보 조회 | 배출가스 인증번호로 차명·제작사·연료·배기량·기준을 조회하고 인증 이력 건수를 확인합니다. |
| 177 | [apick-vehicle-recall-bulk](https://github.com/lead788/apick-vehicle-recall-bulk) | Node.js | 차량 리콜 대상 일괄 점검 | 차량번호 목록의 리콜 대상 여부와 무상수리 건수, 첫 리콜 내용을 한 번에 점검합니다. |
| 178 | [apick-vehicle-spec-lookup](https://github.com/lead788/apick-vehicle-spec-lookup) | Python | 차량 제원 조회표 | 차명으로 제조사·연식·등급별 배기량·연비·타이어·크기 등 제원을 조회해 비교표를 만듭니다. |
| 179 | [apick-vehicle-tax-calculator](https://github.com/lead788/apick-vehicle-tax-calculator) | Node.js | 자동차세 계산기 | 배기량·차령 목록으로 연 자동차세·지방교육세·합계를 계산합니다. 차량 유지비 예산 산정에 씁니다. |
| 180 | [apick-vendor-onboarding-sheet](https://github.com/lead788/apick-vendor-onboarding-sheet) | Node.js | 신규 거래처 등록 시트 | 신규 거래처 등록에 필요한 상호·대표·설립일·업태·주소·직원수를 한 번에 모읍니다. |
| 181 | [apick-vendor-profile-card](https://github.com/lead788/apick-vendor-profile-card) | Node.js | 거래처 프로필 카드 | 사업자번호로 대표자·업태·종목·주소·직원수·설립일을 모아 거래처 등록용 프로필 표를 만듭니다. |
| 182 | [apick-venture-cert-check](https://github.com/lead788/apick-venture-cert-check) | Python | 벤처기업 확인 조회 | 사업자번호로 벤처기업 확인 정보(유형·유효기간·주요 제품)를 조회해 표로 정리합니다. |
| 183 | [apick-venture-firm-finder](https://github.com/lead788/apick-venture-firm-finder) | Node.js | 벤처·스타트업 찾기 | 벤처·스타트업 성격의 사업자를 지역·키워드로 찾아 목록으로 저장합니다. |
| 184 | [apick-video-channel-audit](https://github.com/lead788/apick-video-channel-audit) | Python | 유튜브 채널 영상 목록 점검 | 채널의 최근 영상 목록을 내려받아 조회수 순위와 평균 조회수를 확인합니다. |
| 185 | [apick-video-comment-miner](https://github.com/lead788/apick-video-comment-miner) | Node.js | 유튜브 댓글 수집기 | 영상의 댓글을 모아 작성자·좋아요·내용 CSV 로 저장해 반응 분석에 씁니다. |
| 186 | [apick-video-hashtag-trends](https://github.com/lead788/apick-video-hashtag-trends) | Node.js | 유튜브 해시태그 영상 모음 | 해시태그에 붙은 영상을 모아 조회수 순으로 보여 줍니다. 트렌드 파악용입니다. |
| 187 | [apick-video-search-finder](https://github.com/lead788/apick-video-search-finder) | Node.js | 유튜브 영상 검색 리스트 | 검색어로 유튜브 영상을 찾아 제목·채널·조회수·게시일 목록을 만듭니다. |
| 188 | [apick-vpn-relay-detector](https://github.com/lead788/apick-vpn-relay-detector) | Python | VPN·중계 접속 탐지 | IP 목록 중 VPN·중계 접속·토르를 쓴 접속을 골라 표시합니다. 부정 가입 점검용입니다. |
| 189 | [apick-web-search-cli](https://github.com/lead788/apick-web-search-cli) | Python | 웹 검색 명령줄 도구 | 검색어로 웹을 검색해 제목·주소·발췌문을 표로 받습니다. 조사 자동화의 기본 도구입니다. |
| 190 | [apick-web-to-markdown](https://github.com/lead788/apick-web-to-markdown) | Python | 웹페이지 → 마크다운 저장 | URL 목록의 본문을 읽어 깔끔한 마크다운 파일로 저장합니다. 자료 수집·RAG 준비용입니다. |
| 191 | [apick-youtube-keyword-ranking](https://github.com/lead788/apick-youtube-keyword-ranking) | Python | 유튜브 키워드 영상 순위 | 키워드로 검색한 영상의 제목·채널·조회수를 표로 모아 경쟁 콘텐츠를 파악합니다. |
| 192 | [apick-zipcode-finder](https://github.com/lead788/apick-zipcode-finder) | Python | 주소 → 우편번호 찾기 | 주소 목록을 표준화해 우편번호를 채웁니다. 우편번호가 없는 주소는 따로 표시합니다. |

## 문서 발급·변환 시스템 (19개)

| # | 저장소 | 언어 | 이름 | 하는 일 |
| --- | --- | --- | --- | --- |
| 1 | [apick-bizcard-registration-ocr](https://github.com/lead788/apick-bizcard-registration-ocr) | Node.js | 사업자등록증 OCR 입력기 | 사업자등록증 이미지에서 번호·상호·대표·주소·업태·종목을 읽어 거래처 등록용 CSV 로 만듭니다. |
| 2 | [apick-building-register-export](https://github.com/lead788/apick-building-register-export) | Node.js | 건축물대장 표제부·전유부 내보내기 | 지번 코드로 건축물대장 항목(건물명·용도·구조·면적·층)을 내려받아 표로 정리합니다. |
| 3 | [apick-corp-registry-pdf-issuer](https://github.com/lead788/apick-corp-registry-pdf-issuer) | Node.js | 법인 등기사항증명서 PDF 발급 | 법인등록번호로 법인 등기사항증명서를 발급받아 PDF 로 저장합니다. |
| 4 | [apick-corp-registry-search](https://github.com/lead788/apick-corp-registry-search) | Python | 법인 등기 대상 검색 | 법인등록번호로 법인 등기 대상을 검색해 상호·관할·상태를 확인합니다. |
| 5 | [apick-docx-to-pdf-batch](https://github.com/lead788/apick-docx-to-pdf-batch) | Node.js | DOCX → PDF 일괄 변환 | 워드(.docx) 파일을 PDF 로 일괄 변환해 폴더에 저장합니다. |
| 6 | [apick-html-to-pdf-maker](https://github.com/lead788/apick-html-to-pdf-maker) | Node.js | HTML → PDF 변환기 | HTML 문서(견적서·보고서 양식)를 PDF 로 바꿔 저장합니다. |
| 7 | [apick-page-screenshot-batch](https://github.com/lead788/apick-page-screenshot-batch) | Node.js | 페이지 스크린샷 일괄 저장 | URL 목록의 화면을 이미지로 저장해 변경 이력·증빙을 남깁니다. |
| 8 | [apick-pdf-report-reader](https://github.com/lead788/apick-pdf-report-reader) | Node.js | PDF 보고서 텍스트 추출 | PDF 주소의 본문을 텍스트로 뽑아 쪽수와 글자 수를 표로 정리합니다. |
| 9 | [apick-pdf-to-docx-batch](https://github.com/lead788/apick-pdf-to-docx-batch) | Python | PDF → DOCX 일괄 변환 | PDF 파일을 편집 가능한 워드(.docx)로 변환해 저장합니다. |
| 10 | [apick-pdf-url-to-text](https://github.com/lead788/apick-pdf-url-to-text) | Python | PDF 주소 → 텍스트 추출 | 인터넷에 올라간 PDF 의 본문 텍스트를 추출해 .txt 로 저장하고 쪽수·글자 수를 정리합니다. |
| 11 | [apick-receipt-ocr-batch](https://github.com/lead788/apick-receipt-ocr-batch) | Node.js | 영수증·문서 OCR 일괄 변환 | 이미지 파일(영수증·문서 사진)을 폴더째 넣으면 글자를 읽어 텍스트 열로 정리합니다. |
| 12 | [apick-registry-doc-verifier](https://github.com/lead788/apick-registry-doc-verifier) | Python | 등기 발급확인번호 진위 확인 | 제출받은 등기사항증명서의 발급확인번호로 실제 발급 문서인지 일괄 확인합니다. |
| 13 | [apick-registry-pdf-issuer](https://github.com/lead788/apick-registry-pdf-issuer) | Node.js | 부동산 등기사항증명서 PDF 발급 | 검색어(주소)와 후보 순번으로 등기사항증명서를 발급받아 PDF 파일로 저장합니다. |
| 14 | [apick-registry-search](https://github.com/lead788/apick-registry-search) | Python | 부동산 등기 대상 검색 | 주소·건물명으로 열람 가능한 등기 대상을 검색해 고유번호·종류·상태를 표로 보여 줍니다. |
| 15 | [apick-scan-ocr-index](https://github.com/lead788/apick-scan-ocr-index) | Python | 스캔 문서 텍스트 색인 | 스캔 이미지·PDF 폴더의 글자를 인식해 파일별 텍스트 색인을 만듭니다. |
| 16 | [apick-screenshot-archiver](https://github.com/lead788/apick-screenshot-archiver) | Python | 웹페이지 스크린샷 보관 | URL 목록을 PNG 화면 캡처로 저장해 증빙·기록용으로 보관합니다. |
| 17 | [apick-stt-transcriber](https://github.com/lead788/apick-stt-transcriber) | Python | 음성 파일 받아쓰기 | 녹음 파일(회의·인터뷰)을 텍스트로 변환해 .txt 로 저장합니다. |
| 18 | [apick-video-subtitle-export](https://github.com/lead788/apick-video-subtitle-export) | Python | 유튜브 자막 내보내기 | 영상의 자막을 내려받아 텍스트 파일로 저장합니다. 회의록·요약·번역 전처리에 씁니다. |
| 19 | [apick-voice-memo-transcriber](https://github.com/lead788/apick-voice-memo-transcriber) | Node.js | 음성 메모 받아쓰기 | 음성 메모 파일을 글로 받아 적어 텍스트 파일로 저장합니다. |

## AI 자동화 스킬(Claude 스킬) (12개)

| # | 저장소 | 언어 | 이름 | 하는 일 |
| --- | --- | --- | --- | --- |
| 1 | [apick-skill-address-doctor](https://github.com/lead788/apick-skill-address-doctor) | Node.js | 주소 진단·입지 점수 스킬 | 주소를 표준화한 뒤 입지 점수까지 한 번에 계산해 주소 품질과 입지 평가를 함께 돌려줍니다. |
| 2 | [apick-skill-auction-area-brief](https://github.com/lead788/apick-skill-auction-area-brief) | Python | 지역 경매 시장 브리프 스킬 | 주소의 시·군·구를 찾아 해당 지역 경매 매각률·낙찰가율 통계를 요약합니다. |
| 3 | [apick-skill-domain-health-brief](https://github.com/lead788/apick-skill-domain-health-brief) | Node.js | 도메인 상태 브리프 스킬 | 도메인의 DNS 레코드와 등록 정보를 함께 확인해 이전·만료·설정 점검 자료를 만듭니다. |
| 4 | [apick-skill-fx-briefing](https://github.com/lead788/apick-skill-fx-briefing) | Node.js | 환율·금리 아침 브리핑 스킬 | 월평균 환율과 금리 지표를 한 번에 모아 아침 시장 브리핑 표를 만듭니다. |
| 5 | [apick-skill-ip-risk-brief](https://github.com/lead788/apick-skill-ip-risk-brief) | Python | IP 위험도 브리프 스킬 | IP 의 국가·ASN·VPN/중계접속 여부와 같은 IP 를 쓰는 도메인 수를 묶어 위험도를 요약합니다. |
| 6 | [apick-skill-new-vendor-intake](https://github.com/lead788/apick-skill-new-vendor-intake) | Python | 신규 거래처 등록 점검 스킬 | 신규 거래처의 사업자 상태와 담당자 이메일·전화번호 유효성을 한 번에 점검해 등록 가능 여부를 판단합니다. |
| 7 | [apick-skill-news-research-brief](https://github.com/lead788/apick-skill-news-research-brief) | Node.js | 회사 뉴스 리서치 스킬 | 회사명으로 기업 뉴스와 구글 뉴스를 함께 모아 이슈를 한 표로 보여 줍니다. |
| 8 | [apick-skill-property-brief](https://github.com/lead788/apick-skill-property-brief) | Node.js | 부동산 입지·시세 브리프 스킬 | 주소를 표준화하고 해당 지역의 월 실거래가 중위값과 거래 건수를 함께 보여 줍니다. |
| 9 | [apick-skill-site-location-brief](https://github.com/lead788/apick-skill-site-location-brief) | Python | 후보지 주변 환경 브리프 스킬 | 주소를 표준화하고 반경 안 편의시설·교통 시설을 요약해 후보지 입지 브리프를 만듭니다. |
| 10 | [apick-skill-site-seo-brief](https://github.com/lead788/apick-skill-site-seo-brief) | Python | 사이트 SEO 점검 스킬 | URL 의 메타데이터와 링크 구조를 함께 읽어 제목·설명 길이와 링크 수를 점검합니다. |
| 11 | [apick-skill-vehicle-check](https://github.com/lead788/apick-skill-vehicle-check) | Python | 차량 상태 점검 스킬 | 차량번호로 리콜 대상 여부와 통행료 미납 여부를 한 번에 확인합니다. |
| 12 | [apick-skill-vendor-check](https://github.com/lead788/apick-skill-vendor-check) | Node.js | 거래처 신뢰 점검 스킬 | 사업자번호 하나로 사업자 상태·제재 이력·통신판매업 신고를 한 번에 확인해 거래 전 점검표를 만듭니다. |

## 안내

- 예시 화면·시험에 쓰인 값은 모두 가상의 값입니다.
- 구글·유튜브·링크드인·네이버 등 언급된 이름은 각 권리자의 상표이며, 이 프로젝트는 해당 회사와 제휴·후원·보증 관계가 없습니다.
- 실제 응답 형식은 [에이픽 개발가이드](https://apick.app/dev_guide)를 기준으로 하며, 응답 필드가 다르면 각 저장소의 `recipe.json` 의 열 경로만 고치면 됩니다.

## 문의

helloworld@codeline.kr · [apick.app](https://apick.app)

## 라이선스

MIT
