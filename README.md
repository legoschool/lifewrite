# LifeWrite

> 구글 드라이브 연동 기록 및 게시판

LifeWrite는 개인의 일상 기록을 남기고, 다른 사람들과 글을 공유할 수 있는 게시판을 함께 제공하는 웹 서비스입니다. 작성한 기록과 첨부 파일은 **Google Drive**에 연동되어 안전하게 보관됩니다.

## 주요 기능

- ✍️ **기록(일지) 작성** — 날짜별로 일상, 생각, 메모를 자유롭게 기록합니다.
- 📋 **게시판** — 작성한 글을 게시하고 다른 사용자와 공유합니다.
- ☁️ **Google Drive 연동** — 기록과 첨부 파일을 사용자의 Google Drive에 저장하여 어디서든 접근할 수 있습니다.
- 🔐 **Google 계정 로그인** — Google OAuth를 통해 간편하고 안전하게 로그인합니다.

## 기술 스택

> 아래는 프로젝트에서 사용할 예정인 기술입니다. 개발이 진행되면서 업데이트됩니다.

- **인증 / 저장소**: Google OAuth 2.0, Google Drive API
- **프론트엔드**: (예정)
- **백엔드**: (예정)

## 시작하기

### 사전 준비

- [Google Cloud Console](https://console.cloud.google.com/)에서 프로젝트를 생성하고 **Google Drive API**를 활성화합니다.
- OAuth 2.0 클라이언트 자격 증명(Client ID / Client Secret)을 발급받습니다.

### 설치

```bash
# 저장소 클론
git clone https://github.com/legoschool/lifewrite.git
cd lifewrite

# 의존성 설치 (프로젝트 구성 후 업데이트 예정)
```

### 환경 변수

프로젝트 실행에 필요한 환경 변수 예시입니다. `.env` 파일에 설정합니다.

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/callback
```

> ⚠️ 자격 증명과 `.env` 파일은 저장소에 커밋하지 마세요.

## 프로젝트 구조

```
lifewrite/
├── README.md
└── (소스 코드는 개발 진행에 따라 추가됩니다)
```

## 로드맵

- [ ] Google OAuth 로그인 구현
- [ ] Google Drive 연동 기록 저장/불러오기
- [ ] 기록(일지) 작성 및 관리 기능
- [ ] 게시판(글 목록/작성/조회) 기능
- [ ] 파일 첨부 및 Drive 업로드

## 기여

이 프로젝트는 현재 초기 개발 단계입니다. 이슈와 제안을 환영합니다.

## 라이선스

라이선스는 추후 결정됩니다.
