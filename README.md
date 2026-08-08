# 📝 일상 기록장

> 제목과 내용을 적어 저장하는 아주 단순한 일상 기록장

외부 라이브러리·로그인·서버 없이 동작하는 **단일 파일(`index.html`)** 웹앱입니다.
브라우저에서 파일을 열기만 하면 바로 사용할 수 있고, 작성한 기록은 브라우저에 저장되어 새로고침해도 유지됩니다.

## ✨ 기능

- ✍️ **작성** — 상단에 '제목' 한 줄과 '내용' 여러 줄을 입력하고 '저장' 버튼으로 기록
- 🗂️ **목록** — 저장하면 아래에 **최신순 카드**로 쌓임
- 🧾 **카드 정보** — 각 카드에 제목·내용·작성 날짜/시간과 '삭제' 버튼
- 💾 **자동 유지** — 브라우저 **localStorage**에 저장되어 새로고침해도 그대로 유지
- 📱 **모바일 반응형** — 깔끔한 한국어 UI, 스마트폰·PC 어디서나 편하게

## 🚀 사용하기

`index.html` 파일 하나로 동작합니다. 파일을 브라우저로 열기만 하면 됩니다.

```bash
git clone https://github.com/legoschool/lifewrite.git
cd lifewrite

# 브라우저로 index.html 열기, 또는 간단히 로컬 서버 실행
python3 -m http.server 8000
# http://localhost:8000 접속
```

## 🗃️ 데이터 저장 방식

- 모든 기록은 사용하는 브라우저의 **localStorage**에 저장됩니다.
- 서버로 전송되지 않으며, 같은 브라우저에서는 껐다 켜도 유지됩니다.
- 다른 기기·브라우저에는 자동으로 옮겨지지 않습니다.

## 🧩 기술

- 순수 **HTML / CSS / JavaScript** (프레임워크·빌드 도구 없음)
- **단일 파일**(`index.html`), 외부 의존성 없이 오프라인에서도 동작

## 🌐 GitHub Pages 배포

이 저장소에는 GitHub Pages 자동 배포 워크플로(`.github/workflows/deploy-pages.yml`)가 포함되어 있습니다.

1. 저장소 **Settings → Pages** 로 이동
2. **Build and deployment → Source** 를 **GitHub Actions** 로 선택
3. 기본 브랜치(`main`)에 푸시되면 자동 배포 (`https://legoschool.github.io/lifewrite/`)

## 📁 프로젝트 구조

```
lifewrite/
├── index.html                     # 앱 전체 (HTML + CSS + JS)
├── .nojekyll                      # GitHub Pages Jekyll 처리 비활성화
├── .github/workflows/
│   └── deploy-pages.yml           # GitHub Pages 자동 배포
└── README.md
```

## 📄 라이선스

라이선스는 추후 결정됩니다.
