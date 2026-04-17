# EPO — Espacenet / Open Patent Services (OPS)

> 유럽특허청. 전 세계 100개국+ 특허를 DOCDB/INPADOC 기준으로 통합 제공.
> Espacenet = 웹 UI, OPS = REST API.

## OPS — REST API (무료, OAuth2)

**URL**: `https://ops.epo.org/3.2/rest-services/`
**등록**: https://www.epo.org/en/searching-for-patents/data/web-services/ops — 무료, 등록 후 consumer key/secret 발급.
**무료 할당량**: 4GB/월. 초과 시 유료.

### OAuth2 토큰 발급

```bash
curl -sL -X POST "https://ops.epo.org/3.2/auth/accesstoken" \
  -H "Authorization: Basic $(echo -n '{KEY}:{SECRET}' | base64)" \
  -d "grant_type=client_credentials"
# → 응답의 access_token 사용 (20분 유효)
```

### 주요 서비스

| 서비스 | 용도 |
|--------|------|
| `/published-data/search` | 특허 검색 |
| `/published-data/publication/{format}/{number}/biblio` | 서지 |
| `/published-data/publication/{format}/{number}/abstract` | 초록 |
| `/published-data/publication/{format}/{number}/claims` | 청구항 |
| `/published-data/publication/{format}/{number}/description` | 명세서 |
| `/published-data/publication/{format}/{number}/images` | 도면 |
| `/family/publication/{format}/{number}` | 패밀리 (INPADOC) |
| `/register/publication/{format}/{number}` | 법적 상태 (유럽 특허만) |
| `/legal/publication/{format}/{number}` | 법적 이벤트 |

### 검색 예 (CQL)

```bash
TOKEN="{access_token}"

# 키워드 + IPC
curl -sL -H "Authorization: Bearer ${TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/published-data/search?q=ti%3D%22solid+electrolyte%22+AND+ic%3DH01M10%2F0562&Range=1-25"

# 특정 출원인의 2024년 이후 건
curl -sL -H "Authorization: Bearer ${TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/published-data/search?q=pa%3D%22LG+Energy+Solution%22+AND+pd%3D2024&Range=1-50"

# 단일 문헌 서지 (DocDB 포맷: US.10000000.B2)
curl -sL -H "Authorization: Bearer ${TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/published-data/publication/docdb/US.10000000.B2/biblio"

# 패밀리
curl -sL -H "Authorization: Bearer ${TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/family/publication/docdb/US.10000000.B2"

# 법적 상태
curl -sL -H "Authorization: Bearer ${TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/register/publication/epodoc/EP.1234567/biblio"
```

### CQL 검색 필드

| 필드 | 의미 | 예 |
|------|------|-----|
| `ti` | 제목 | `ti="solid electrolyte"` |
| `ab` | 초록 | `ab=lithium+anode` |
| `ta` | 제목+초록 | `ta=perovskite` |
| `ic` | IPC | `ic=H01M10/0562` |
| `cpc` | CPC | `cpc=H01M10/0562` |
| `pa` | 출원인 | `pa="Samsung SDI"` |
| `in` | 발명자 | `in="Yoshino, Akira"` |
| `pn` | 공개번호 | `pn=EP1234567` |
| `ap` | 출원번호 | `ap=EP20230012345` |
| `pr` | 우선권 번호 | `pr=US20200012345` |
| `pd` | 공개일 | `pd=2024` or `pd within "2024-01-01 2024-12-31"` |

Boolean: `AND`, `OR`, `NOT`, `PROX`.

### 번호 포맷

| 포맷 | 예 | 사용처 |
|------|-----|--------|
| DocDB | `US.10000000.B2` | 기계 가독 권장 |
| EPODOC | `EP1234567` | 유럽 표기 |
| Original | `US 10,000,000` | 사람 가독 |

## Espacenet 웹

**URL**: https://worldwide.espacenet.com/
- OPS 기반 UI. 공개 특허 검색 무료.
- CAPTCHA 있음 (5분 연속 요청 시). Phase 3 Playwright 권장.
- 다국어 번역 기능 내장 (Patent Translate, 한글 OK)

## EPO 검색 부가기능

- **CCD (Common Citation Document)**: 동일 패밀리의 각국 심사관이 인용한 선행기술 통합 — https://depatisnet.dpma.de/ipc/
- **Global Dossier**: EP/US/KR/JP/CN의 심사 이력 통합 보기 — Espacenet 상단 링크
- **Federated Register**: 여러 국가 법적 상태 한번에 — 일부만 통합됨

## 주의

- DOCDB 기본 커버리지: 1836년~ 전 세계 100+ 국가 서지.
- **전문(full-text)은 국가별 제한**: 미국·EP·일본·한국 대부분 OK. 중국은 Espacenet에 초록만, 전문은 CNIPA·PatentScope.
- INPADOC 패밀리가 DOCDB보다 광의 — 관련성 기반이라 정확도는 낮음.
