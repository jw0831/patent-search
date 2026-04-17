# WIPO — PATENTSCOPE + 국제 조약

> WIPO (세계지식재산기구). PCT 국제출원의 원천. 공개 API 없음 — 웹 검색 only.

## PATENTSCOPE 웹 검색

**URL**: https://patentscope.wipo.int/search/en/search.jsf
- 검색 필드: FP (front page), DESC, CLM, IC (IPC), PA, IN, PCT 번호
- Boolean: `AND`, `OR`, `NOT`, `ANDNOT`, `NEAR`, `/5`(근접)
- 비로그인 무료, 하지만 세션 기반 → Phase 3 Playwright 권장

검색 URL 예:
```
https://patentscope.wipo.int/search/en/result.jsf?query=FP%3A%28solid+state+battery%29+AND+IC%3AH01M10%2F0562&office=&sortOption=Relevance
```

## PCT 출원 번호

PCT 출원은 단일 국제 출원 후 각국 국내 단계 진입. 형식:
- `PCT/KR2024/012345` — 한국 수리관청에서 접수
- 공개번호: `WO2024/012345` — 국제 공개

## WIPO 표준 국가 코드 (ST.3)

| 코드 | 의미 |
|------|------|
| KR | 한국 |
| US | 미국 |
| EP | 유럽특허 |
| JP | 일본 |
| CN | 중국 |
| WO | PCT 국제출원 |
| TW | 대만 |
| IN | 인도 |
| CA | 캐나다 |

## PATENTSCOPE 고급 기능

- **Chemical Compound Search**: 분자식/SMILES로 화학 특허 검색
- **Sequence Listing Search**: DNA/단백질 서열 검색
- **PATENTSCOPE AI Translator**: 자동 번역 (한국어 지원)

## 접근 방법

WIPO는 공식 REST API를 제공하지 않음. 선택지:

1. **Phase 3 Playwright** — 일반적 접근. insane-search 참고.
2. **Espacenet 우회** — PCT 건의 90%+는 EPO DOCDB에도 포함됨. OPS로 대체 가능.
3. **Google Patents** — `country:WO` 필터로 WO 공개번호 검색 가능.

```bash
# Espacenet로 PCT 조회
curl -sL -H "Authorization: Bearer ${OPS_TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/published-data/publication/docdb/WO.2024012345.A1/biblio"
```

## 관련 국제 조약 (참고)

| 조약 | 의미 |
|------|------|
| PCT (Patent Cooperation Treaty) | 국제출원 통일 절차 |
| 파리조약 | 우선권 주장 (최초 출원 12개월 내) |
| 마드리드 의정서 | 국제 상표 |
| 헤이그 협정 | 국제 디자인 |

## 검색 팁

PCT 건은 각국 국내단계 진입 여부가 핵심. PATENTSCOPE는 "Entered into national phase" 필터 제공 — 실제로 어느 국가에서 심사받는지 확인 가능.

실무에서는:
1. PATENTSCOPE에서 PCT 건 확보
2. 관심 패밀리 멤버(EP/US/KR/JP/CN) 확인
3. 각국 DB에서 법적 상태 추가 조회 (Espacenet Register, USPTO PAIR, KIPRIS 법적상태)
