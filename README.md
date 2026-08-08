# 📝 일상 기록장 (구글 드라이브 연동)

> 제목·내용·사진을 적어 **내 구글 드라이브**에 저장하는 단순한 일상 기록장

브라우저에서 바로 쓰는 **단일 파일(`index.html`)** 웹앱입니다. 서버 없이 동작하며,
글과 사진을 사용자 본인의 **Google Drive**에 저장해 여러 기기에서 이어 볼 수 있습니다.
드라이브를 연결하기 전에도 이 기기(브라우저)에 저장되고 사진 첨부도 됩니다.

## ✨ 기능

- ✍️ **작성** — 제목 + 내용 + **사진 첨부(여러 장)** 후 저장
- 🗂️ **목록** — 최신순 카드로 쌓이며, 카드에 제목·내용·사진·날짜·삭제 버튼
- 🖼️ **사진 보기** — 카드의 사진을 누르면 원본 크게 보기
- ☁️ **구글 드라이브 저장** — 로그인하면 글과 사진이 내 드라이브에 저장·동기화
- 💾 **오프라인/미연결 대비** — 드라이브 연결 전에는 브라우저(localStorage)에 저장되고, 연결하면 대기 중이던 글·사진이 업로드됨
- 📱 **반응형** — 깔끔한 한국어 UI, 모바일·PC 대응

## ☁️ 구글 드라이브 연동 설정 (처음 한 번)

드라이브에 저장하려면 구글에서 무료로 발급하는 **OAuth 클라이언트 ID**가 한 번 필요합니다.
(클라이언트 ID는 비밀번호가 아니라 공개용 식별자라 브라우저에 노출되어도 안전합니다.)

1. [Google Cloud Console](https://console.cloud.google.com/)에서 새 **프로젝트**를 만듭니다.
2. **API 및 서비스 → 라이브러리**에서 **Google Drive API**를 **사용 설정**합니다.
3. **OAuth 동의 화면**을 **외부**로 만들고, 앱 이름·이메일 입력 후 **테스트 사용자**에 본인 계정을 추가합니다.
4. **사용자 인증 정보 → OAuth 클라이언트 ID → 웹 애플리케이션**을 생성합니다.
5. **승인된 자바스크립트 원본**에 앱 주소를 추가합니다:
   - GitHub Pages: `https://legoschool.github.io`
   - 로컬 테스트: `http://localhost:8000`
6. 생성된 **클라이언트 ID**(`...apps.googleusercontent.com`)를 복사합니다.
7. 앱 오른쪽 위 **드라이브 연결/설정** 버튼 → 안내창에 클라이언트 ID를 붙여넣고 **저장하고 연결**을 누릅니다.

> 앱 안의 설정 창에도 위 단계와 “승인된 자바스크립트 원본”에 넣을 정확한 주소가 표시됩니다.

### 저장 방식

- 요청하신 대로 **최소 권한(`drive.file`)** 만 사용합니다. 이 앱이 만든 파일에만 접근하며,
  드라이브의 다른 파일은 읽지 못합니다.
- 글 목록은 드라이브의 `일상기록장-data.json` 파일 한 개에, 사진은 개별 이미지 파일로 저장됩니다.

## 🚀 실행

`index.html` 하나로 동작합니다.

```bash
git clone https://github.com/legoschool/lifewrite.git
cd lifewrite
python3 -m http.server 8000   # http://localhost:8000 접속
```

> 구글 로그인(OAuth)은 `file://` 로 열면 동작하지 않으니, 로컬 테스트 시 위처럼 서버로 여세요.
> (드라이브 없이 글·사진을 기기에만 저장하는 용도라면 그냥 파일을 열어도 됩니다.)

## 🧩 기술

- 순수 **HTML / CSS / JavaScript** + 구글 로그인 스크립트(Google Identity Services)
- **단일 파일**(`index.html`)
- 저장: 미연결 시 브라우저 **localStorage**, 연결 시 **Google Drive API**(`drive.file`)

## 🌐 GitHub Pages 배포

이 저장소에는 GitHub Pages 자동 배포 워크플로가 포함되어 있습니다.

1. **Settings → Pages → Source** 를 **GitHub Actions** 로 설정
2. 기본 브랜치에 푸시되면 자동 배포 (`https://legoschool.github.io/lifewrite/`)
3. 배포 주소를 구글 클라이언트 ID의 **승인된 자바스크립트 원본**에 넣어야 로그인이 됩니다.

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
