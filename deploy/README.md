# 🔮 운세 · MBTI 분석기 — 배포 가이드

이 폴더는 **웹 배포용 최종본**입니다. `index.html` 한 파일만 있으면 어디든 호스팅 가능합니다.

---

## 🚀 방법 1: Netlify Drop (가장 쉬움 · 추천)

**계정 없이 30초만에 무료 배포.**

1. 브라우저에서 https://app.netlify.com/drop 열기
2. 이 `deploy` 폴더를 **통째로** 페이지에 드래그앤드롭
3. 잠시 후 `https://랜덤이름.netlify.app` 주소가 생성됨 → 즉시 공유 가능
4. (선택) 무료 계정 만들면 사이트 이름 변경 가능 (예: `my-fortune.netlify.app`)

**장점**: 무료 · HTTPS 자동 · 글로벌 CDN · 계정 불필요
**제약**: 익명 배포는 24시간 후 만료될 수 있음 → 영구 보관하려면 무료 가입 후 claim

---

## 🚀 방법 2: GitHub Pages

GitHub 계정이 있다면:

1. 새 저장소 만들기 (예: `fortune-analyzer`) — **Public**으로 설정
2. `deploy/index.html`을 저장소 루트에 업로드
3. `Settings` → `Pages` → Source: `main` 브랜치 → Save
4. 1~2분 후 `https://사용자명.github.io/fortune-analyzer/` 접속 가능

**장점**: 영구 무료 · 커스텀 도메인 가능
**제약**: GitHub 계정 필요 · 저장소 공개

---

## 🚀 방법 3: Vercel

1. https://vercel.com 가입 (GitHub 계정으로 로그인 권장)
2. `Add New` → `Project` → 이 폴더 업로드 또는 GitHub 연동
3. 자동 배포 → `프로젝트명.vercel.app` 주소 생성

---

## 📱 모바일 카톡/SNS 공유

이미 OG 메타태그가 포함되어 있어, 링크를 카톡·페이스북·트위터에 붙이면
제목과 설명이 미리보기로 표시됩니다.

- **제목**: 🔮 운세 · MBTI 분석기
- **설명**: 사주팔자 + MBTI 16문항으로 알아보는 나의 본질과 올해 운세

---

## 🛠️ 로컬에서 미리보기

배포 전 확인하려면:

```powershell
# 브라우저에서 직접 열기
Start-Process "C:\컨설팅업무\claude\연습모드\deploy\index.html"
```

또는 간단한 로컬 서버 (Python):

```powershell
cd C:\컨설팅업무\claude\연습모드\deploy
python -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

---

## 📦 파일 구성

```
deploy/
├── index.html    # 배포용 최종본 (viewport + OG 메타 + 모바일 반응형 포함)
└── README.md     # 이 가이드
```

원본 작업 파일은 상위 폴더의 `운세분석기.html`입니다.
