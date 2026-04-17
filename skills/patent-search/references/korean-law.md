# 국가법령정보센터 + 특허청 제도 정보

> 특허 분쟁·심판·무효소송 대응 시 **법조문 원문**이 필요할 때. 대한민국 법령 공식 DB.
> URL: https://www.law.go.kr/

## 공개 API (DRF)

**URL**: https://open.law.go.kr/LSO/main.do
**등록**: https://open.law.go.kr/ — OC(OpenContent) ID 발급 (무료, 이메일만 필요).

### 주요 API

| 엔드포인트 | 의미 |
|-----------|------|
| `/DRF/lawSearch.do` | 법령 검색 |
| `/DRF/lawService.do` | 법령 본문 조회 |
| `/DRF/admRulSearch.do` | 행정규칙 |
| `/DRF/licBylSearch.do` | 자치법규 |
| `/DRF/prec­Search.do` | 판례 검색 |
| `/DRF/trtyInfoR.do` | 조약 |

### 검색 예

```bash
OC="your_oc_id"

# 특허법 조문 검색
curl -sL "https://www.law.go.kr/DRF/lawSearch.do?OC=${OC}&target=law&type=XML&query=특허법"

# 특허법 본문 전체 (법령ID로)
curl -sL "https://www.law.go.kr/DRF/lawService.do?OC=${OC}&target=law&LM=특허법&type=XML"

# 특허법 특정 조문 (조번호 JO로)
curl -sL "https://www.law.go.kr/DRF/lawService.do?OC=${OC}&target=law&LM=특허법&JO=0029&type=XML"
# JO=0029 → 29조 (신규성 — 특허요건)

# 판례 검색 (특허 관련)
curl -sL "https://www.law.go.kr/DRF/precSearch.do?OC=${OC}&target=prec&type=XML&query=특허+진보성"

# 특정 판례 본문
curl -sL "https://www.law.go.kr/DRF/precService.do?OC=${OC}&target=prec&ID=223861&type=XML"
```

### 응답 형식

기본 XML. `type=JSON` 시도해볼 수 있으나 일부 API만. XML 파싱 권장.

```python
import requests, xml.etree.ElementTree as ET

r = requests.get(
    "https://www.law.go.kr/DRF/lawService.do",
    params={"OC": OC, "target": "law", "LM": "특허법", "type": "XML"}
)
root = ET.fromstring(r.content)

# 조문 리스트
for 조 in root.iter("조문단위"):
    print({
        "조번호": 조.findtext("조문번호"),
        "조제목": 조.findtext("조문제목"),
        "내용": 조.findtext("조문내용"),
    })
```

## 특허 부서에서 자주 참조하는 법령

| 법령 | 메모 |
|------|------|
| 특허법 | 핵심. 29조(신규성/진보성), 42조(명세서 기재요건), 136조(정정) |
| 실용신안법 | 기술적 사상 — 특허보다 진보성 기준 완화 |
| 디자인보호법 | 의장 |
| 상표법 | — |
| 부정경쟁방지법 | 영업비밀 침해, 퍼블리시티권 |
| 발명진흥법 | 직무발명 보상 |
| 특허협력조약(PCT) | 국제출원 |
| 마드리드 의정서 | 국제상표 |

## 특허심판원·특허법원 판례

- **특허심판원**: 특허청 내부 준사법 — 무효심판, 적극적 권리범위확인심판 등
  - https://ipt.kipo.go.kr/ipt/ — 사건 조회 (비로그인 일부만)
- **특허법원**: 서울에 소재한 전문법원 — 심결취소 소송 2심
  - https://patent.scourt.go.kr/ — 판결 검색

법원 판례는 `law.go.kr`의 판례 검색 API로 커버 가능. 특허심판원 심결은 별도.

## KIPO 심사기준·고시

- **특허실용심사기준**: https://www.kipo.go.kr/ → 자료마당 → 심사기준
  - 명세서 기재요건, 진보성 판단기준, 보정 허용범위 등 — 실무 필수 레퍼런스
- **특허청 고시/예규**: 출원 절차, 수수료, 증명서 양식 등

## 법령 개정 추적

- `lawService.do`에 `efYd=현행` 파라미터: 현행법
- `efYd=YYYYMMDD`: 특정 시점 시행법 (소급 적용 대상)
- 개정이력: `lawSearch.do`의 `history=Y` 파라미터

## 판례 인용 형식 (실무)

```
대법원 2019. 1. 17. 선고 2017후1946 판결 (특허무효)
특허법원 2022. 5. 13. 선고 2021허4768 판결 (진보성)
특허심판원 2023. 3. 15. 심결 2022당1234 (적극적 권리범위확인)
```

## 참고: 국제 조약 원문

- WIPO 조약 모음: https://www.wipo.int/wipolex/en/
- 국내법 외 국제 조약 번역문: `law.go.kr` "조약" 메뉴
