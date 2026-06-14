# JTour — 전주 리뷰 인사이트

전주 지역 맛집·관광지의 네이버 리뷰를 수집하여 AI로 감성 분석하고, 그 결과를 웹으로 시각화하는 데이터 파이프라인 프로젝트입니다.

## 기술 스택

- **언어/환경** : Python ≥ 3.12 (패키지 관리는 `uv`)
- **데이터/크롤링** : pandas, Playwright, BeautifulSoup
- **AI/NLP** : transformers · torch (`hun3359/klue-bert-base-sentiment` 감성분석), KoNLPy(Okt) 형태소 분석, Google Gemini(개선 리포트)
- **DB** : MySQL (utf8mb4) + PyMySQL
- **웹** : Flask + Jinja2 템플릿

## 폴더 구조

| 폴더 | 역할 |
|------|------|
| `01.design/` | HTML 컨셉 디자인 시안 |
| `02.dbms/` | DB 설계 문서 (ERD, 테이블정의서, 스키마 SQL) |
| `03.agent/` | 네이버 지도 리뷰 크롤러 |
| `04.data/` | 수집 CSV 데이터 + 전처리/AI 모델 코드 |
| `05.web/` | Flask 웹 (templates / static) |
| `06.docs/` | 프로젝트 문서 (수정사항 정리 등) |
| `06.service` | 실서비스 구축 (예정) |

## 데이터베이스 (`02.dbms/04.데이터베이스.sql`)

| 테이블 | 설명 |
|--------|------|
| `STORE` | 업체 정보 (긍정률 `PN_RATE`, AI 개선리포트 `AI_REPORT` 포함) |
| `MENU` | 메뉴 정보 (언급수 `CNT`, 대표메뉴 `BEST`) |
| `REVIEW` | 리뷰 (긍/부/중 `REVIEW_PN`, 확률 `PN_SCORE`) |
| `WORD` | 리뷰 형태소 단어 (명사/동사/형용사 + 긍부정) |

## 실행 방법

### 1. 환경 준비

```bash
uv sync                      # 의존성 설치
uv run playwright install    # 크롤러용 브라우저 설치
```

`.env` 파일을 `04.data/` 에 두고 아래 값을 채웁니다. (공유폴더에서 수령)

```env
host=localhost
user=root
passwd=비밀번호
dbname=jreview
GEMINI_API_KEY=발급받은_Gemini_API_키
```

### 2. DB 스키마 생성

```bash
mysql -u root -p < "02.dbms/04.데이터베이스.sql"
```

### 3. 데이터 적재 / 분석

```bash
uv run python 04.data/data_process.py   # CSV → DB 적재 + 감성분석 + AI 리포트
```

### 4. 웹 실행

```bash
uv run python 05.web/main.py            # http://localhost:8080
```

## 처리 파이프라인

1. **크롤링** (`03.agent/naver_place_main.py`) → 업체/리뷰 CSV 수집
2. **적재·분석** (`04.data/data_process.py`)
   - STORE / MENU / REVIEW 적재
   - 리뷰 감성분석(`review_define.py`) → `REVIEW_PN`, `PN_SCORE`
   - 형태소 분석(Okt) → `WORD`
   - 메뉴 언급수 집계 → `MENU.CNT`
   - Gemini 개선 리포트(`review_report.py`) → `STORE.AI_REPORT`
3. **시각화** (`05.web`) → 업체 목록·상세·트렌드 분석 화면

## 참고

- 수정·개선이 필요한 항목은 [06.docs/수정사항정리.md](06.docs/수정사항정리.md) 참고
- CSV 데이터 포맷은 [04.data/readme.txt](04.data/readme.txt) 참고
