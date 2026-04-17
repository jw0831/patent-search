# KIPRIS — 한국 특허정보 검색

> 한국 특허의 1차 소스. KIPRIS Plus는 공개 API, KIPRIS 일반 웹은 Phase 3 처리.
> 운영: 한국특허정보원 (KIPI), 발주처: 특허청 (KIPO).

## KIPRIS Plus 공개 API

**URL**: https://plus.kipris.or.kr/
**가입**: 회원가입 → "API 신청" → ServiceKey 발급 (무료, 개인/기업 구분 없음).
**Rate**: 1,000 req/day 기본 (증액 가능).

### 주요 API 엔드포인트

| API | 용도 |
|-----|------|
| `/patUtiModInfoSearchSevice/patentSearch` | 특허·실용신안 자유 텍스트 검색 |
| `/patUtiModInfoSearchSevice/advancedSearch` | 고급 검색 (번호, 출원인, 발명자, IPC) |
| `/patUtiModInfoSearchSevice/claimInfoSearch` | 청구항 조회 |
| `/patUtiModInfoSearchSevice/bibliographicInfo` | 서지정보 |
| `/patUtiModInfoSearchSevice/abstractInfo` | 초록 |
| `/patUtiModInfoSearchSevice/fulltextInfo` | 전문 XML |
| `/patUtiModInfoSearchSevice/citationInfo` | 인용 정보 |
| `/patUtiModInfoSearchSevice/familyInfo` | 패밀리 |
| `/patUtiModInfoSearchSevice/legalStatusInfo` | 법적 상태 |
| `/DesignInfoSearchSevice/*` | 디자인 |
| `/trademarkInfoSearchService/*` | 상표 |

### 검색 예

```bash
KEY="{발급받은 ServiceKey}"

# 키워드 검색 (자유 텍스트)
curl -sL "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/patentSearch?word=이차전지&numOfRows=20&pageNo=1&ServiceKey=${KEY}"

# 고급 검색 — 출원인 + IPC
curl -sL "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/advancedSearch?applicantName=엘지에너지솔루션&ipc=H01M10&numOfRows=50&pageNo=1&ServiceKey=${KEY}"

# 출원번호로 서지 조회
curl -sL "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/bibliographicInfo?applicationNumber=1020230012345&ServiceKey=${KEY}"

# 청구항 조회
curl -sL "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/claimInfoSearch?applicationNumber=1020230012345&ServiceKey=${KEY}"

# 법적 상태 (등록/거절/소멸)
curl -sL "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/legalStatusInfo?applicationNumber=1020230012345&ServiceKey=${KEY}"
```

### 응답 형식

기본 XML. `&ServiceKey=...&type=json` 시도해볼 수 있으나 일부 API만 지원. XML 파싱 기본 권장.

```python
import requests, xml.etree.ElementTree as ET

r = requests.get(
    "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/patentSearch",
    params={"word": "고체 전해질", "numOfRows": 20, "pageNo": 1, "ServiceKey": KEY}
)
root = ET.fromstring(r.content)
for item in root.findall(".//item"):
    print({
        "번호": item.findtext("applicationNumber"),
        "제목": item.findtext("inventionTitle"),
        "출원일": item.findtext("applicationDate"),
        "출원인": item.findtext("applicantName"),
        "IPC": item.findtext("ipcNumber"),
    })
```

### 주요 검색 파라미터

| 파라미터 | 의미 |
|----------|------|
| `word` | 자유 텍스트 검색 |
| `inventionTitle` | 발명의 명칭 |
| `astrtCont` | 초록 |
| `applicantName` | 출원인 |
| `inventorName` | 발명자 |
| `applicationNumber` | 출원번호 |
| `publicationNumber` | 공개번호 |
| `registerNumber` | 등록번호 |
| `ipc` | IPC 분류 (앞부분 일치) |
| `cpc` | CPC 분류 |
| `applicationDate` | 출원일 (YYYYMMDD) |
| `startDate` / `endDate` | 범위 검색 |
| `patent` (Y/N) / `utility` (Y/N) | 특허/실용 구분 |
| `lastvalue` | 법적 상태 (A=공개, C=등록, 등) |

## KIPRIS 웹 (API 안 되는 필드 보충)

**URL**: https://www.kipris.or.kr/
- 한글 UI, 고급 검색 직관적
- CAPTCHA 없음 → Playwright Phase 3으로 가능
- 로그인 필요한 기능: 마이페이지, SDI 알림 — 일반 검색은 비로그인 가능

웹 스크래핑 패턴 (insane-search Phase 1 시도 → 403이면 Phase 2/3):
```bash
curl -sL "https://www.kipris.or.kr/khome/main.do"  # 메인
# 검색 결과 페이지는 POST 기반 세션 토큰 필요 → Playwright 권장
```

## 특허로 (특허청 공식 심사 이력)

**URL**: https://www.patent.go.kr/
- 출원 상태, 심사관 메모, 의견서/보정서 이력 열람
- **개인인증 필수** (공동인증서 또는 간편인증)
- API 없음 → 의뢰인 정보 제공 필요 시 수동 처리

## KIPO Data Service (기술별 통계)

**URL**: https://data.kipo.go.kr/
- 출원 동향 통계, 기술분류표 다운로드
- 일부 공개 데이터셋 CSV 제공

## 한국 특허번호 포맷

| 구분 | 포맷 | 예 |
|------|------|-----|
| 출원번호 (특허) | 10-YYYY-NNNNNNN | 10-2023-0012345 |
| 출원번호 (실용) | 20-YYYY-NNNNNNN | 20-2023-0012345 |
| 출원번호 (디자인) | 30-YYYY-NNNNNNN | — |
| 출원번호 (상표) | 40-YYYY-NNNNNNN | — |
| 공개번호 (특허) | 10-YYYY-NNNNNNN A | 10-2024-0012345 A |
| 등록번호 (특허) | 10-NNNNNNN B1 | 10-2712345 B1 |
| DocDB 포맷 | KR.YYYYNNNNNNN.A | KR.20230012345.A |

하이픈 제거해서 API에 입력: `1020230012345` (13자리).
