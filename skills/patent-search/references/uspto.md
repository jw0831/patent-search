# USPTO — PatentsView + Open Data Portal

> 미국 특허의 1차 소스. PatentsView는 정규화된 구조화 DB, ODP는 원문 Bulk Data.

## PatentsView (가장 편함)

**공식 검색 API**: `https://search.patentsview.org/api/v1/`
**2024 이후 변경사항**: 기존 `api.patentsview.org`에서 `search.patentsview.org`로 이전. API Key 필수.
**발급**: https://patentsview-support.atlassian.net/servicedesk/customer/portal/1/group/1/create/4 (무료, 즉시).

```bash
# 등록특허 검색 (POST도 가능, GET+URL 인코딩이 간편)
curl -sL -H "X-Api-Key: {KEY}" \
  "https://search.patentsview.org/api/v1/patent/?q=%7B%22_and%22%3A%5B%7B%22_gte%22%3A%7B%22patent_date%22%3A%222024-01-01%22%7D%7D%2C%7B%22_text_phrase%22%3A%7B%22patent_abstract%22%3A%22solid+state+battery%22%7D%7D%5D%7D&f=%5B%22patent_id%22%2C%22patent_title%22%2C%22patent_date%22%2C%22assignees%22%2C%22cpc_current%22%5D&s=%5B%7B%22patent_date%22%3A%22desc%22%7D%5D&o=%7B%22size%22%3A25%7D"

# Python으로 작성이 더 깔끔
python3 <<'PY'
import requests, json
QUERY = {
    "_and": [
        {"_gte": {"patent_date": "2024-01-01"}},
        {"_text_phrase": {"patent_abstract": "solid state battery"}},
        {"_contains": {"cpc_current.cpc_subgroup_id": "H01M10/0562"}}
    ]
}
r = requests.get(
    "https://search.patentsview.org/api/v1/patent/",
    headers={"X-Api-Key": "YOUR_KEY"},
    params={
        "q": json.dumps(QUERY),
        "f": json.dumps(["patent_id", "patent_title", "patent_date",
                         "assignees", "cpc_current", "patent_abstract"]),
        "s": json.dumps([{"patent_date": "desc"}]),
        "o": json.dumps({"size": 25})
    }
)
print(json.dumps(r.json(), indent=2, ensure_ascii=False))
PY
```

### 주요 엔드포인트

| 엔드포인트 | 의미 |
|-----------|------|
| `/patent/` | 등록 특허 (1976~) |
| `/publication/` | 공개공보 (Pre-grant) |
| `/assignee/` | 권리자 (기업/기관) |
| `/inventor/` | 발명자 |
| `/cpc_subgroup/` | CPC 분류 |
| `/uspc_subclass/` | USPC 분류 (구버전) |

### 주요 쿼리 연산자

| 연산자 | 의미 | 예시 |
|--------|------|------|
| `_eq` / `_neq` | 일치 / 불일치 | `{"_eq": {"assignees.assignee_organization": "LG Energy Solution"}}` |
| `_gte` / `_lte` | 이상 / 이하 | `{"_gte": {"patent_date": "2023-01-01"}}` |
| `_contains` | 포함 | `{"_contains": {"cpc_current.cpc_subgroup_id": "H01M10"}}` |
| `_text_any` / `_text_all` / `_text_phrase` | 텍스트 검색 | `{"_text_phrase": {"patent_abstract": "solid electrolyte"}}` |
| `_and` / `_or` / `_not` | 논리 조합 | 중첩 가능 |
| `_begins` | 시작 | `{"_begins": {"cpc_current.cpc_subgroup_id": "H01M10/05"}}` |

### 주요 필드

| 필드 | 의미 |
|------|------|
| `patent_id` | 등록번호 (US10000000) |
| `patent_date` | 등록일 |
| `patent_title` / `patent_abstract` | 제목/초록 |
| `assignees.assignee_organization` | 권리자 |
| `inventors.inventor_name_last` | 발명자 |
| `cpc_current.cpc_subgroup_id` | CPC 분류 |
| `rel_app_text` | 관련 출원(패밀리 암시) |
| `foreign_priority` | 해외 우선권 주장 |
| `cited_patents.cited_patent_number` | 인용한 특허 |
| `citedby_patents.citedby_patent_number` | 피인용 |

## USPTO Open Data Portal (ODP)

**정식 URL**: https://developer.uspto.gov/
**주요 API**:
- **Patent Public Search API (PPUBS)** — 전문(full text) + 이미지
- **Patent Application Data (PAIR)** — 출원 이력/상태
- **Patent Trial and Appeal Board (PTAB)** — 무효심판

```bash
# Patent Public Search 간편 예 (v3)
curl -sL "https://api.uspto.gov/api/v3/patent/applications?query=solid+electrolyte&limit=25&offset=0"

# 특정 특허 전체 문서 (PDF/XML)
curl -sL "https://developer.uspto.gov/ds-api/oa-actions/v1/records?searchText=applicationNumberText:16%2F123456"
```

### Bulk Data

- **PatentsView bulk downloads**: https://patentsview.org/download/data-download-tables — CSV/TSV 대용량.
- **USPTO bulk XML**: https://bulkdata.uspto.gov/ — 매주 발행되는 XML 덤프.
- Google Patents Public Datasets (BigQuery): `patents-public-data.patents.publications` — SQL로 대규모 질의 가능.

## CPC/IPC 분류 탐색

PatentsView에서 CPC 계층 탐색:
```bash
# 특정 CPC 그룹 조회 (H01M10 = 이차전지)
curl -sL -H "X-Api-Key: {KEY}" \
  "https://search.patentsview.org/api/v1/cpc_subgroup/?q=%7B%22_begins%22%3A%7B%22cpc_subgroup_id%22%3A%22H01M10%22%7D%7D&f=%5B%22cpc_subgroup_id%22%2C%22cpc_subgroup_title%22%5D&o=%7B%22size%22%3A100%7D"
```

공식 CPC 탐색: https://www.uspto.gov/web/patents/classification/cpc/html/cpc.html

## Rate Limit

- PatentsView: 45 req/min (API key당)
- ODP: 제한은 있으나 공개되지 않음. 429 반환 시 백오프.

## 참고

- API 문서: https://patentsview.org/apis/api-endpoints
- 쿼리 빌더(테스트용): https://search.patentsview.org/docs/
