# 🚀 오픈이노베이션 스타트업 매칭 시스템

오픈이노베이션 챌린지 공고 URL을 붙여넣으면 챌린지 정보를 자동으로 분석하고, 조건에 맞는 스타트업을 검색하여 엑셀로 다운로드할 수 있는 웹 애플리케이션입니다.

**[▶ 라이브 데모 보기](https://your-username.github.io/open-innovation-matcher)**

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🔗 **URL 자동 분석** | 챌린지 공고 URL을 붙여넣으면 제목·분야·내용·키워드를 자동 추출 |
| ✏️ **수동 편집** | 추출된 정보를 직접 수정하여 검색 품질 향상 |
| 🔍 **스타트업 검색** | 키워드 기반으로 관련 스타트업 검색 (4가지 검색 엔진 지원) |
| 📊 **엑셀 다운로드** | 검색 결과와 챌린지 정보를 .xlsx 파일로 저장 |
| 📱 **반응형 디자인** | 모바일·태블릿·데스크탑 모두 지원 |

---

## 🛠 사용 방법

### 1단계 — URL 분석
1. 오픈이노베이션 챌린지 공고 페이지의 URL을 복사합니다.
   - 예: K-Startup(`k-startup.go.kr`), 창업진흥원, 각 대기업 채널 등
2. 입력창에 URL을 붙여넣고 **[분석하기]** 버튼을 클릭합니다.
3. 자동으로 챌린지 정보가 추출됩니다.

### 2단계 — 정보 확인
- 자동 추출된 **제목, 분야, 키워드**를 확인하고 필요하면 수정합니다.
- **키워드**가 검색 품질에 가장 큰 영향을 주므로 정확하게 입력하세요.

### 3단계 — 검색 설정
검색 엔진을 선택하고 **[스타트업 검색 시작]** 버튼을 클릭합니다.

| 검색 엔진 | API 키 필요 | 무료 한도 | 추천 |
|-----------|------------|----------|------|
| 데모 모드 | ❌ 불필요 | 무제한 | 테스트용 |
| **Tavily AI** | ✅ 필요 | 월 1,000회 | ⭐ 추천 |
| Google CSE | ✅ 필요 | 일 100회 | |
| SerpAPI | ✅ 필요 | 월 100회 | |

### 4단계 — 결과 다운로드
- 결과 테이블에서 스타트업 목록을 확인합니다.
- **[엑셀 다운로드]** 버튼으로 `.xlsx` 파일을 저장합니다.
  - Sheet 1: 챌린지 정보
  - Sheet 2: 검색된 스타트업 목록

---

## 🔑 API 키 발급 방법

### Tavily AI Search (추천)
> 월 1,000회 무료, 가입만 하면 즉시 발급

1. [tavily.com](https://tavily.com) 접속 → 회원가입
2. Dashboard → API Keys에서 키 복사
3. 앱의 **Tavily API Key** 입력란에 붙여넣기

---

### Google Custom Search API
> 일 100회 무료

1. [Google Cloud Console](https://console.cloud.google.com) → 프로젝트 생성
2. **API 및 서비스** → **Custom Search JSON API** 활성화
3. **사용자 인증 정보** → **API 키** 생성
4. [Programmable Search Engine](https://programmablesearchengine.google.com) → 검색엔진 생성
   - "전체 웹 검색" 활성화
   - 생성 후 **검색엔진 ID(cx)** 복사
5. 앱에 **API Key**와 **CX** 모두 입력

---

### SerpAPI
> 월 100회 무료

1. [serpapi.com](https://serpapi.com) → 회원가입
2. Dashboard에서 **API Key** 복사
3. 앱의 **SerpAPI Key** 입력란에 붙여넣기

---

## 🚀 GitHub Pages 배포

### 방법 1 — 직접 업로드
1. GitHub에서 새 레포지토리 생성 (예: `open-innovation-matcher`)
2. `index.html`, `README.md` 파일을 업로드
3. **Settings** → **Pages** → Source: `main` 브랜치 → **Save**
4. `https://[username].github.io/open-innovation-matcher` 에서 접근 가능

### 방법 2 — Git CLI
```bash
git init
git add .
git commit -m "Initial commit: Open Innovation Startup Matcher"
git branch -M main
git remote add origin https://github.com/[username]/open-innovation-matcher.git
git push -u origin main
```
그 후 GitHub Settings → Pages에서 활성화.

---

## 📁 파일 구조

```
open-innovation-matcher/
├── index.html     # 단일 페이지 앱 (모든 기능 포함)
└── README.md      # 이 문서
```

외부 CDN 라이브러리 (인터넷 연결 필요):
- [Bootstrap 5](https://getbootstrap.com) — UI 프레임워크
- [Bootstrap Icons](https://icons.getbootstrap.com) — 아이콘
- [SheetJS (xlsx)](https://sheetjs.com) — 엑셀 내보내기

---

## ⚠️ 주의사항

- **CORS 프록시 사용**: 일부 사이트는 크롤링 차단 정책으로 인해 URL 파싱이 되지 않을 수 있습니다. 이 경우 정보를 직접 입력하세요.
- **API 키 보안**: API 키는 브라우저 메모리에만 임시 저장되며, 서버로 전송되지 않습니다. 단, 공개 PC에서 사용 시 주의하세요.
- **검색 결과**: 검색 엔진의 결과에 따라 실제 스타트업이 아닌 기사·블로그 링크가 포함될 수 있습니다. 수동 검토가 필요합니다.

---

## 🛡 라이선스

MIT License — 자유롭게 사용, 수정, 배포 가능합니다.

---

## 💬 문의 / 기여

Issues와 Pull Requests를 환영합니다!
