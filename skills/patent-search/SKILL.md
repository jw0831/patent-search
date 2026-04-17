---
name: patent-search
description: >
  특허 부서 전용 특허 검색 스킬. 국내(KIPRIS, 특허청, 국가법령정보센터), 해외(USPTO PatentsView,
  Google Patents, Espacenet EPO OPS, WIPO PATENTSCOPE), 상용(WIPS, Keywert)의 최적 접근 방법을
  인덱싱한다. 이차전지·화학 분야에 특화된 CPC/IPC 코드 맵, Semantic Scholar·arXiv의 비특허 선행기술
  대조, DOI↔특허 교차검색까지 포함. 특허성 검토·선행기술 조사·분쟁 대응·경쟁사 출원 동향 분석에 사용.
  트리거: 특허 찾아줘, 선행기술, prior art, 특허 검색, KIPRIS, USPTO, google patents, espacenet, WIPO,
  PATENTSCOPE, WIPS, 키워트, 특허청, 법령정보, 이차전지 특허, 화학 특허, CPC, IPC, 공개공보, 등록공보,
  patent landscape, FTO, freedom to operate, 무효자료, 명세서, claim, claims.
  Pair with academic-search when you need non-patent literature (NPL) — this skill covers patents only.
---

# Patent Search — 특허 부서 전용

> 특허 검색은 일반 웹 검색과 완전히 다른 게임이다. CPC/IPC 분류코드, 청구항 분석, 패밀리 추적, 법적 상태(유효/무효/계류)가 핵심.
> 이 스킬은 공개 API 우선, 상용 DB는 Phase 3 처리.

## Phase 0 — 특허 DB 인덱스

### 공개 API (무인증 또는 무료 등록)

| DB | 접근 방법 | 커버리지 | 상세 |
|----|-----------|----------|------|
| **USPTO PatentsView** | `search.patentsview.org/api/v1/` (무료 API 키) | 미국 전체 (1976~) | [uspto.md](references/uspto.md) |
| **USPTO Open Data Portal** | `api.uspto.gov` + Bulk Data | 미국 원문/서지 | [uspto.md](references/uspto.md) |
| **EPO OPS** | `ops.epo.org/3.2/rest-services/` (OAuth, 무료) | 전 세계 100+ 국가 | [espacenet.md](references/espacenet.md) |
| **WIPO PATENTSCOPE** | 웹 검색만 (API 없음) → insane-search Phase 1~3 | PCT + 각국 국내단계 | [wipo.md](references/wipo.md) |
| **Google Patents** | `patents.google.com/xhr/query` (비공식) 또는 웹 스크래핑 | 전 세계 120+ 국가 | [google-patents.md](references/google-patents.md) |
| **The Lens** | `api.lens.org/patent/search` (무료 등록) | 전 세계 + 학술-특허 매핑 | [google-patents.md](references/google-patents.md) |

### 한국 특허 (KIPRIS + 특허청)

| 서비스 | 접근 방법 | 상세 |
|--------|-----------|------|
| **KIPRIS Plus 공개 API** | `plus.kipris.or.kr/openapi/rest/` (무료 키) | [kipris.md](references/kipris.md) |
| **KIPRIS 웹** | `www.kipris.or.kr` (웹 검색) → Phase 1~3 | [kipris.md](references/kipris.md) |
| **특허청 특허로** | `www.patent.go.kr` (출원/심사 이력) → Phase 3 (로그인 필요) | [kipris.md](references/kipris.md) |
| **국가법령정보센터** | `www.law.go.kr/DRF/lawService.do` (Open API) | [korean-law.md](references/korean-law.md) |

### 상용 DB (Phase 3 전용, 로그인 필요)

| DB | 메모 |
|----|------|
| **WIPS ON** | wipson.com, 한국 대기업 IP부서 표준. Phase 3로 세션 유지 | [korean-commercial.md](references/korean-commercial.md) |
| **Keywert (키워트)** | keywert.com, 특허 랜드스케이프/AI 검색 | [korean-commercial.md](references/korean-commercial.md) |
| **Derwent Innovation (Clarivate)** | 글로벌 표준 상용 DB — 기관 계정 필요 | [korean-commercial.md](references/korean-commercial.md) |
| **PatSnap** | 특허+시장 데이터 통합 | [korean-commercial.md](references/korean-commercial.md) |

## 이차전지·화학 분류 코드 (CPC/IPC)

상세: [battery-chemistry.md](references/battery-chemistry.md)

| 기술 | CPC | IPC |
|------|-----|-----|
| 이차전지 일반 | H01M10 | H01M10 |
| LIB 양극 활물질 | H01M4/525, H01M4/505 | H01M4/52 |
| 음극 활물질 | H01M4/38 (금속 Li), H01M4/587 (탄소계) | H01M4/38 |
| 전해질 | H01M10/0525 (Li-ion), H01M10/0565 (폴리머) | H01M10/05 |
| 분리막 | H01M50/40~H01M50/46 | H01M2/16 |
| 고체 전해질 | H01M10/0562 | H01M10/056 |
| 나트륨 전지 | H01M10/054 | H01M10/054 |
| 전지 제조공정 | H01M10/04, H01M10/058 | H01M10/04 |
| 팩/모듈 | H01M50/20 | H01M2/10 |
| 전기화학 일반 | C25 | C25 |
| 유기 합성 | C07 | C07 |
| 무기 화합물 | C01 | C01 |

## 접근 순서 — 적응형 스케줄러

```
Phase 0: 특허 DB 공개 API (USPTO / EPO / KIPRIS / Lens / 법령정보)
  ↓ 검색 쿼리는 CPC/IPC + 키워드 조합
Phase 0.5: Google Patents xhr — 패밀리 연결 확인용 (비공식 JSON)
  ↓ 상용 DB 필요 시 (WIPS, Keywert, Derwent)
Phase 3: Playwright MCP — 로그인 세션 유지, 검색 UI 조작
  ↓ 로그인 불가 또는 세션 끊김
종료: "상용 DB 계정 인증 필요" 알림

병렬 사이드카:
  - The Lens (학술-특허 연결)
  - DOI → Semantic Scholar 교차 조회 (NPL 선행기술)
```

## 핵심 원칙

1. **CPC/IPC 우선** — 키워드만으로는 노이즈 과다. 분류코드로 범위를 좁힌 다음 키워드로 필터.
2. **패밀리 추적** — 하나의 발명은 여러 국가에서 출원됨. Espacenet/Google Patents의 family 정보 필수 확인.
3. **법적 상태 확인** — 등록/거절/계류/소멸/이의신청. PatentsView `rel_doc_country`, EPO `Register`, KIPRIS "법적상태".
4. **청구항 중심** — 제목/초록으로 판단 금지. 청구항 1(독립청구항) 전문을 반드시 읽는다.
5. **NPL 교차검색** — 특허만으로 선행기술 커버 불가. `academic-search`로 DOI/arXiv 병행 조회.
6. **출원일 vs 공개일 vs 등록일** — 혼동 금지. 선행기술 비교는 "출원일(priority date)" 기준.

## 빠른 참조

```bash
# USPTO PatentsView — "lithium anode" 2023~
curl -sL -H "X-Api-Key: {KEY}" \
  "https://search.patentsview.org/api/v1/patent?q=%7B%22_and%22%3A%5B%7B%22_gte%22%3A%7B%22patent_date%22%3A%222023-01-01%22%7D%7D%2C%7B%22_text_phrase%22%3A%7B%22patent_abstract%22%3A%22lithium+anode%22%7D%7D%5D%7D&f=%5B%22patent_id%22%2C%22patent_title%22%2C%22patent_date%22%2C%22patent_abstract%22%5D"

# EPO OPS — 패밀리 조회 (토큰 필요)
curl -sL -H "Authorization: Bearer {TOKEN}" \
  "https://ops.epo.org/3.2/rest-services/family/publication/docdb/US.10000000.B2"

# KIPRIS Plus — 한국 출원 검색
curl -sL "http://plus.kipris.or.kr/openapi/rest/patUtiModInfoSearchSevice/patentSearch?word=이차전지&ServiceKey={KEY}"

# Google Patents (비공식 JSON)
curl -sL "https://patents.google.com/xhr/query?url=q%3Dlithium%2Bbattery%26oq%3Dlithium%2Bbattery&exp="

# The Lens
curl -sL -H "Authorization: Bearer {TOKEN}" -H "Content-Type: application/json" \
  -d '{"query":{"match_phrase":{"title":"solid state battery"}}}' \
  "https://api.lens.org/patent/search"

# 국가법령정보센터 — 특허법 조문
curl -sL "https://www.law.go.kr/DRF/lawService.do?OC=test&target=law&LM=특허법&type=XML"
```

## 워크플로우 예시 — "선행기술 조사"

```
1. 기술 키워드 파싱 → CPC/IPC 후보 추출
   (예: "고체 전해질 리튬 전지" → H01M10/0562 + H01M10/052)

2. Phase 0 병렬 질의:
   - USPTO PatentsView (미국)
   - EPO OPS (유럽 + PCT)
   - KIPRIS Plus (한국)
   - Google Patents (패밀리 크로스체크)

3. 청구항 추출 + 필터:
   - 출원일 ≤ 기준일
   - 법적 상태: 등록/공개 (거절은 약한 선행기술)
   - 패밀리 중복 제거

4. NPL 보완 (academic-search):
   - 같은 CPC 영역의 논문 → DOI → Semantic Scholar

5. 결론 테이블:
   - 특허번호 / 출원일 / 청구항 요약 / 관련도 / 방어 전략
```

## 자주 헷갈리는 것

- **출원번호 vs 공개번호 vs 등록번호**: 같은 특허라도 국가·단계별로 번호 체계 다름. DocDB 포맷(`US.10000000.B2`) 권장.
- **우선일(priority date)**: 패밀리 전체의 선행기술 판단 기준일. 공개일과 다름.
- **INPADOC family vs DOCDB family**: INPADOC는 광의(관련성 기반), DOCDB는 협의(우선권 주장 기반).
- **CPC vs IPC**: CPC가 더 세분화됨(EPO+USPTO 공동). IPC는 WIPO 표준 (모든 국가 공유).
