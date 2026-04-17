# 한국·국제 상용 특허 DB (WIPS, Keywert, Derwent, PatSnap)

> 대기업 IP부서의 표준 도구들. 공개 API 없음 — 모두 유료 구독 + 로그인 세션 기반.
> insane-search Phase 3 (Playwright MCP)로 세션 유지하며 접근.

## WIPS ON

**URL**: https://wipson.com/
**운영**: (주)윕스. 한국 대기업·특허법인 표준.

**주요 기능**
- 한국/미국/일본/중국/유럽 특허 통합 검색
- 상용 분류 체계 (윕스 인덱스) — CPC/IPC보다 세분화된 자체 태깅
- 패밀리 자동 클러스터링
- Excel/CSV 대량 다운로드
- 인용 분석, 랜드스케이프, 화이트스페이스 분석

**접근**
- 로그인 필수 (ID 기반, 세션 쿠키)
- Playwright로 로그인 후 세션 유지:

```python
# insane-search Phase 3 예
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    ctx = browser.new_context(storage_state="wips_session.json")  # 이전 세션 로드
    page = ctx.new_page()
    page.goto("https://wipson.com/")
    # 로그인 안 되어 있으면 ID/PW 입력
    if page.url.endswith("/login"):
        page.fill("#userId", USER_ID)
        page.fill("#userPw", USER_PW)
        page.click("button[type='submit']")
        ctx.storage_state(path="wips_session.json")
    # 검색
    page.goto("https://wipson.com/service/search/searchMain.wips?key=...")
```

**주의**
- 로그인 정보 공유 금지 (약관 위반)
- Claude 세션에서 credential 직접 노출 피할 것 — 환경변수 또는 키체인 참조

## Keywert (키워트)

**URL**: https://keywert.com/
**운영**: 키워트(주). AI 기반 특허 랜드스케이프·클러스터링·유사성 분석 특화.

**주요 기능**
- AI 임베딩 기반 유사 특허 추천
- 자연어 쿼리 → 관련 특허군 자동 매핑
- 기업·기술 랜드스케이프 대시보드
- R&D 포트폴리오 분석

**공개 API 부재** — 모두 웹 UI 기반. Phase 3 처리.

## Derwent Innovation (Clarivate)

**URL**: https://www.derwentinnovation.com/
**운영**: Clarivate Analytics. 글로벌 IP 부서 표준. 유료 구독 연 수만달러 단위.

**특징**
- DWPI (Derwent World Patents Index): 100+ 국가 특허를 영문으로 재편집한 2차 DB
- DWPI Titles/Abstracts: 원문 초록보다 명료 — 실무 검색 효율 ↑
- 인용 네트워크, 패밀리, 법적 상태 통합

**접근**: 기관 계정 + SSO + IP 제한. 외부 Playwright 자동화는 약관 위반 가능 — 주의.

## PatSnap

**URL**: https://www.patsnap.com/
**특징**
- 특허 + 시장 데이터 + 기업 재무 통합
- AI 요약, Chemical Similarity Search, Bioinformatics
- 한국어 UI 지원

## 상용 DB 사용 가이드

| 상황 | 추천 도구 |
|------|-----------|
| 한국 특허 기본 검색 | KIPRIS Plus (무료) |
| 미국 기본 | PatentsView (무료) |
| 유럽·글로벌 서지 | EPO OPS (무료) |
| 패밀리 크로스체크 | Google Patents + OPS (무료) |
| 초기 리서치·학술 연결 | The Lens, Semantic Scholar (무료) |
| **화학 구조 검색** | PatSnap, SciFinder (유료) |
| **대규모 랜드스케이프** | WIPS ON, Derwent, PatSnap (유료) |
| **한국어 심층 분석** | WIPS ON, Keywert (유료) |
| **소송·심판 대응** | Derwent Innovation + 특허심판원 + law.go.kr |

## 비용 절감 전략

1. **무료 DB로 80% 커버**: 대부분의 선행기술 조사·경쟁사 모니터링은 KIPRIS + PatentsView + OPS + Google Patents로 가능.
2. **상용 DB는 "심층 분석"에 한정**: 화학구조 검색, 글로벌 랜드스케이프, 소송 자료는 상용 DB가 효율 우수.
3. **BigQuery public dataset**: 대규모 정량분석은 유료 DB보다 BigQuery가 저렴하고 빠름.
4. **학술 DB 병용**: The Lens + Semantic Scholar로 NPL 선행기술 커버 (비특허 선행기술 놓치기 쉬움).

## 자동화 제약

상용 DB의 이용약관은 대부분 **자동화 스크레이핑 금지**. Playwright로 세션 유지는 "수동 검색의 보조"로만 제한하고, 대량 다운로드는 공식 Export 기능 사용할 것.
