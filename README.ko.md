# patent-search

> 특허 부서 전용 Claude Code 스킬. [insane-search](https://github.com/fivetaku/insane-search), [academic-search](https://github.com/jw0831/academic-search)와 짝.

특허 검색은 일반 웹 검색과 다르다 — CPC/IPC 분류, 청구항 분석, 패밀리 추적, 법적 상태가 핵심. 이 스킬은 작업에 맞는 DB를 인덱싱하고, 이차전지·화학 CPC 코드를 맵으로 내장.

## 커버리지

### 공개 API (무료/무료 등록)

| DB | 접근 |
|----|------|
| **USPTO PatentsView** | `search.patentsview.org/api/v1/` (무료 API 키) — 미국, 1976~ |
| **USPTO Open Data Portal** | `api.uspto.gov` + Bulk Data |
| **EPO Open Patent Services (OPS)** | `ops.epo.org/3.2/rest-services/` (OAuth, 월 4GB 무료) — DOCDB / INPADOC, 100+개국 |
| **WIPO PATENTSCOPE** | 웹 only — PCT + 각국 국내단계 |
| **Google Patents** | 비공식 xhr API + `patents-public-data` BigQuery |
| **The Lens** | `api.lens.org/patent/search` (무료 등록) — 특허 ↔ 학술 교차 |

### 한국 전용

| 서비스 | 접근 |
|--------|------|
| **KIPRIS Plus** | `plus.kipris.or.kr/openapi/rest/` (무료 ServiceKey) — 한국 특허·실용 |
| **특허로** | 로그인 필수 — 출원 심사 이력 |
| **국가법령정보센터 (law.go.kr)** | DRF Open API — 특허법, 판례, 행정규칙 |

### 상용 DB (Playwright Phase 3 세션 유지)

WIPS ON, Keywert (키워트), Derwent Innovation, PatSnap — 각 DB별 사용 가이드 + 세션 관리 방법 수록. 상용 DB의 약관은 대부분 대량 스크레이핑 금지 — 수동 검색 보조 워크플로우만 문서화.

## 이차전지·화학 CPC 맵 (내장)

이차전지 업계 자주 쓰는 CPC를 사전 매핑 — 키워드 검색만으로는 소음이 압도:

| 기술 | CPC |
|------|-----|
| NCM 양극 | H01M4/525 |
| LFP / LMFP | H01M4/58 |
| 실리콘 음극 | H01M4/38 |
| 흑연 음극 | H01M4/587 |
| 전고체 (산화물/황화물) | H01M10/0562 |
| 폴리머 전해질 | H01M10/0565 |
| 분리막 (PE/PP) | H01M50/403, H01M50/449 |
| Cell-to-Pack / Chassis | H01M50/20 |
| 재활용 | H01M10/54, Y02W30 |

핵심 출원인 리스트 포함 (LG에너지솔루션, 삼성SDI, SK온, 포스코퓨처엠, CATL, BYD, Panasonic, Toyota 등) — 검색용 영문 표기 변형도.

## 설치

Claude Code가 필요함.

```bash
/plugin marketplace add https://github.com/jw0831/patent-search.git
/plugin install patent-search
```

또는 `skills/patent-search/` 폴더를 볼트의 `.claude/skills/`에 복사.

## Phase 0 → Phase 3 워크플로우

```
Phase 0: 특허 DB 공개 API (USPTO / EPO / KIPRIS / Lens / 법령정보)
  ↓ 쿼리 = CPC/IPC + 키워드
Phase 0.5: Google Patents xhr — 패밀리 크로스체크
  ↓ 상용 DB 필요 (WIPS, Keywert, Derwent)
Phase 3: Playwright MCP — 로그인 세션 유지, 검색 UI 조작
  ↓ 로그인 불가 or 세션 끊김
"상용 DB 계정 인증 필요"

사이드카 (병렬):
  - The Lens — 특허 ↔ 학술 브릿지
  - DOI → academic-search로 비특허 선행기술(NPL)
```

## 핵심 원칙

1. **CPC/IPC 우선** — 키워드만으로는 노이즈 과다
2. **패밀리 추적** — 하나의 발명은 여러 국가 (Espacenet / Google Patents)
3. **법적 상태 확인** — 등록 / 계류 / 거절 / 소멸
4. **청구항 1을 읽어라** — 제목·초록만으로 판단 금지
5. **NPL 교차검색** — 특허만으로는 선행기술 커버 불가 (academic-search와 병용)
6. **우선일 기준** — 공개일이 아닌 출원일/우선일이 판단 기준

## 파일 구조

```
patent-search/
├── .claude-plugin/plugin.json
├── LICENSE
├── README.md
├── README.ko.md
└── skills/patent-search/
    ├── SKILL.md
    └── references/
        ├── uspto.md                 # PatentsView + ODP + BigQuery
        ├── kipris.md                # KIPRIS Plus API + 특허로
        ├── espacenet.md             # EPO OPS (OAuth, CQL, 패밀리)
        ├── google-patents.md        # xhr API + BigQuery + The Lens
        ├── wipo.md                  # PATENTSCOPE + PCT 번호
        ├── korean-law.md            # law.go.kr DRF API + 특허심판원
        ├── korean-commercial.md     # WIPS / Keywert / Derwent / PatSnap
        └── battery-chemistry.md     # 이차전지 · 화학 CPC 맵
```

## 같이 쓰면 좋은 스킬

- [insane-search](https://github.com/fivetaku/insane-search) — 특허 사이트 접근 차단 시 자동 폴백
- [academic-search](https://github.com/jw0831/academic-search) — 비특허 선행기술(NPL)

## 라이선스

MIT © 2026 jw0831

## 주의사항

이 스킬은 공개 및 상용 특허 DB의 일반적인 접근 경로를 설명한다. 각 제공처의 이용약관을 준수해야 한다. 상용 DB 자동화는 권장하지 않으며, 이 문서는 수동 검색 보조 워크플로우를 전제로 한다.
