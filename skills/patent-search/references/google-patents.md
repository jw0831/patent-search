# Google Patents + The Lens

> 공식 API 없음. 비공식 xhr 엔드포인트 + The Lens API로 보완. BigQuery Public Dataset이 대규모 쿼리에 최강.

## Google Patents — 비공식 xhr API

**URL**: `https://patents.google.com/xhr/query?url={url_encoded_params}&exp=`
브라우저에서 검색했을 때 내부적으로 호출되는 JSON 엔드포인트. 비공식이라 언제든 깨질 수 있음.

```bash
# "lithium battery" 검색 — url 파라미터는 URL 인코딩된 Google Patents URL 쿼리
URL_Q=$(python3 -c "import urllib.parse; print(urllib.parse.quote('q=lithium+battery&oq=lithium+battery&sort=new&num=25'))")
curl -sL "https://patents.google.com/xhr/query?url=${URL_Q}&exp=" \
  -H "User-Agent: Mozilla/5.0" \
  -H "Referer: https://patents.google.com/"

# 단일 특허 메타 (공식 URL 포맷 — HTML 스크래핑)
curl -sL "https://patents.google.com/patent/US10000000B2"

# JSON 메타 (XHR 경로)
curl -sL "https://patents.google.com/xhr/result?id=patent%2FUS10000000B2%2Fen"
```

### 고급 검색 연산자 (Google Patents UI 기준)

| 연산자 | 의미 | 예 |
|--------|------|-----|
| `assignee:` | 권리자 | `assignee:"LG Energy Solution"` |
| `inventor:` | 발명자 | `inventor:"Goodenough"` |
| `before:` / `after:` | 출원/등록일 | `after:filing:20230101 before:publication:20251231` |
| `country:` | 국가 | `country:US` |
| `language:` | 언어 | `language:EN` |
| `status:` | 법적 상태 | `status:GRANT` |
| `type:` | 타입 | `type:PATENT` |
| `cpc:` | CPC 분류 | `cpc:H01M10/0562` |

URL 파라미터로 직접 전달:
```
https://patents.google.com/?q=cpc:H01M10/0562+solid+electrolyte&after=filing:20230101&country:US,KR,EP
```

## Google Patents Public Datasets (BigQuery)

**가장 강력한 대량 질의 수단.** 무료 티어 1TB/월 쿼리.

```sql
-- BigQuery 콘솔에서
SELECT
  publication_number,
  title_localized,
  assignee_harmonized,
  filing_date,
  grant_date,
  cpc_inventive
FROM `patents-public-data.patents.publications`
WHERE
  ARRAY_TO_STRING(
    ARRAY(SELECT code FROM UNNEST(cpc) WHERE inventive), ','
  ) LIKE '%H01M10/0562%'
  AND filing_date >= '2023-01-01'
  AND country_code = 'US'
LIMIT 100;
```

데이터셋:
- `patents-public-data.patents.publications` — 전 세계 공개 특허 서지 + 초록 + 청구항 + CPC
- `patents-public-data.google_patents_research.publications` — Google AI 생성 임베딩 + 유사 특허
- `patents-public-data.uspto_oce_litigation.*` — 미국 특허 소송

## The Lens — 학술-특허 통합 DB

**URL**: `https://www.lens.org/`, API: `https://api.lens.org/`
**등록**: 무료 (연구자), 약간 엄격한 승인. 상업용은 별도 요금.

```bash
TOKEN="{access_token}"

# POST 검색
curl -sL -X POST -H "Authorization: Bearer ${TOKEN}" -H "Content-Type: application/json" \
  "https://api.lens.org/patent/search" \
  -d '{
    "query": {
      "bool": {
        "must": [
          {"match_phrase": {"title": "solid state battery"}},
          {"range": {"date_published": {"gte": "2024-01-01"}}}
        ]
      }
    },
    "size": 25,
    "include": ["lens_id", "publication_number", "biblio", "abstract"]
  }'

# 특허-논문 연결 (NPL citation)
curl -sL -X POST -H "Authorization: Bearer ${TOKEN}" -H "Content-Type: application/json" \
  "https://api.lens.org/scholarly/search" \
  -d '{
    "query": {"match": {"references.patent_lens_id": "{lens_id}"}},
    "size": 25
  }'
```

The Lens의 강점: 한 DB 내에서 **특허 ↔ 학술 논문** 크로스 네비게이션. academic-search 스킬과 결합 시 강력.

## 패밀리 확인 — Google Patents vs EPO

- Google Patents: CPC 기반 자동 그룹핑 + 관련 특허 추천 → 빠른 맵핑에 좋음
- EPO Espacenet: INPADOC/DOCDB 표준 패밀리 → 법적 근거 있는 정확성

**실무 추천**: 둘 다 확인. 불일치 시 EPO 우선.

## Google Patents 다운로드

- PDF 직접 URL: `patentimages.storage.googleapis.com/pdfs/{PUB_NUMBER}.pdf`
- 예: `https://patentimages.storage.googleapis.com/pdfs/US10000000B2.pdf`

## Rate Limit

- Google Patents xhr: 명시 제한 없음. 초당 1~2 req 넘기면 403 가능.
- BigQuery: 1TB/월 무료.
- The Lens: 사용자 등급별 분당 요청 수 상이.

## 주의

- Google Patents xhr는 공식 API가 아니므로 프로덕션 의존 금지.
- Google Patents는 번역(machine translated) 포함 — 원문 확인 시 언어 필터 필수.
