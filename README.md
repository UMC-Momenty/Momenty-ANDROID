<p align="center"><img src="docs/images/banner.png" width="100%" alt="Momenty banner"/></p>

<h1 align="center">Momenty</h1>

<p align="center">
  <b>반려동물과의 모든 순간을 기록하다</b><br/>
  반려동물의 일상을 기록하고, 일정을 챙기고, 다른 보호자와 나누는 Android 앱
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hilt-FF9B4E?style=flat-square"/>
  <img src="https://img.shields.io/badge/Retrofit-48B983?style=flat-square"/>
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white"/>
</p>

<p align="center">2026.01 – 2026.02 · UMC 프로젝트</p>

---

## 프로젝트 소개

반려동물과 함께하는 하루는 금방 지나가고, 사진은 갤러리 속에 흩어지기 쉽습니다.

**Momenty**는 반려동물과의 순간(Moment)을 모아 기록하는 앱입니다. 매일 하나씩 주어지는 **오늘의 질문**에 답하고, 사진과 기분을 담은 **모먼트**를 남기며, 산책 · 식사 · 병원 같은 **일정과 알림**을 한곳에서 관리합니다. 기록은 **커뮤니티**에서 다른 보호자와 나눌 수 있고, 궁금한 점은 **AI 챗봇**에게 물어볼 수 있습니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 🐾 **오늘의 질문** | 매일 한 개씩 주어지는 반려동물 질문에 답하며 하루를 기록 |
| 📸 **모먼트 기록** | 사진과 기분을 함께 남기는 기록, 월별 기록 캘린더와 기분 통계 |
| 🖼 **앨범** | 기록한 사진을 앨범으로 모아 보기 |
| 📅 **캘린더 · 알림** | 산책, 식사, 미용, 건강, 약, 간식 등 활동별 일정 등록과 푸시 알림 (FCM) |
| 💬 **커뮤니티** | 게시글 작성 · 수정, 사진 첨부, 댓글로 다른 보호자와 소통 |
| 🤖 **AI 챗봇** | 반려동물 관련 궁금증을 대화로 물어보는 챗봇 |
| 🔐 **소셜 로그인** | 카카오 · 네이버 · Google 로그인, 반려동물 프로필 등록 |
| ⚙️ **마이페이지** | 반려동물 관리, 공지사항, 고객센터(FAQ · 1:1 문의), 알림 설정 |

## 실행 화면

| 로그인 | 홈 · 오늘의 질문 | 모먼트 기록 | 기록 통계 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/screen-login.png" width="190"/> | <img src="docs/images/screen-home.png" width="190"/> | <img src="docs/images/screen-record.png" width="190"/> | <img src="docs/images/screen-stats.png" width="190"/> |

| 일정 관리 | 커뮤니티 | AI 챗봇 | 마이페이지 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/screen-calendar.png" width="190"/> | <img src="docs/images/screen-community.png" width="190"/> | <img src="docs/images/screen-chatbot.png" width="190"/> | <img src="docs/images/screen-mypage.png" width="190"/> |

## 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| Language | Kotlin, Coroutines |
| Architecture | MVVM, Repository 패턴, Hilt (DI) |
| UI | XML, ViewBinding, Navigation Component (Safe Args), SplashScreen API |
| Network | Retrofit2, OkHttp, Gson, Mock API Interceptor (Debug) |
| Auth | Kakao SDK, Naver Login SDK, Google Sign-In, EncryptedSharedPreferences |
| Push | Firebase Cloud Messaging |
| Image | Glide, Presigned URL 기반 S3 업로드 |

## 개발 포인트

- **Mock API 기반 사전 개발** · 서버 응답이 확정되기 전 Debug 빌드에서 `MockApiInterceptor`로 가짜 응답을 내려 화면과 흐름을 먼저 검증했습니다.
- **내비게이션 그래프 분리** · 기능별로 내비게이션 그래프를 나눠 화면 이동 구조를 관리했습니다.
- **토큰 보안 저장** · `EncryptedSharedPreferences`와 인증 인터셉터로 로그인 토큰을 관리했습니다.

---

# Android 프로젝트 개발 가이드라인

## 브랜치 흐름

| Branch | Description |
| --- | --- |
| main | 최종본 |
| develop | 기능 통합용 |

### 브랜치 작업 프로세스

1. 초기 프로젝트 설정 시 main → develop 브랜치 생성
2. 각 기능마다 새로운 브랜치 생성
   - 브랜치 이름: `feature_기능명`
3. 기능 구현 후 develop으로 PR 생성
4. 리뷰 및 테스트 후 main으로 병합
5. main으로 병합 후 해당 기능 브랜치 삭제

---

## 네이밍 규칙

### Class / Interface
- PascalCase 사용
- 예시: `CommunityClass`, `AIChat`, `QuestionForToday`

### Method
- camelCase 사용
- 예시: `getPetId()`, `getUserId()`

### Variable
- camelCase 사용
- 예시: `userName`, `petName`, `petList`

### XML ID
- snake_case 사용
- 접두사 규칙 준수 (tv_, iv_, btn_ 등)
- 예시: `tv_today_answer`, `iv_login_logo`

---

## 코드 스타일

- **연산자 및 콤마 뒤 공백**: 가독성을 위해 공백 추가
- **주석**:
  - 메소드 상단에 간결하게 기능 작성
  - 복잡한 로직에 간결하게 작성
- **들여쓰기**: 4 spaces

---

## 이슈 & PR 규칙

### 이슈 규칙

**제목 형식**: `[커밋 메시지] : where / what`
- 예시: `[Feat] 로그인 페이지 / 로그인 기능 구현`

**내용**:
- 기능 설명, 작업 내용 정리
- 개발 중 이슈, 이슈 해결
- 팀원 리뷰 요청

### PR 규칙

**제목 형식**: `커밋 메시지: PR 설명 (#이슈번호)`
- 예시: `Feat: 로그인 기능 구현 (#10)`

**내용**:
- 이슈 번호
- 작업 내용 정리
- 개발 중 이슈, 개발 화면 사진, 이슈 해결
- 팀원 리뷰 요청

### 커밋 메시지 규칙

| 타입 | 설명 |
| --- | --- |
| Feature | 새로운 기능 구현 |
| Delete | 쓸모없는 코드나 파일 삭제 |
| Chore | 버전 코드 수정, 타입 및 변수명 변경 등의 작은 작업 |
| UI | UI 작업 |
| Fix | 버그 및 오류 해결 |
| Hotfix | issue나 QA에서 문의된 급한 버그 및 오류 해결 |
| Move | 프로젝트 내 파일이나 코드의 이동 |
| Rename | 파일 이름 변경 |
| Refactor | 전면 수정 |
| Docs | README 등의 문서 개정 |

---

## 안드로이드 스튜디오 기본 설정

### 버전
- Android Studio: 현재 최신 버전으로 통일

### SDK 버전
- minSDK: 24
- targetSDK: 36

### 기능 테스트
- 실제 기기 또는 Emulator 사용

---

## Git 작업 방식

### 1. feature 브랜치 생성

```bash
git checkout develop
git pull origin develop  # 최신 상태 받아오기
git checkout -b feature/login  # 예: 로그인 기능
```

### 2. 각자 작업 후 커밋

```bash
git add .
git commit -m "feat: 로그인 화면 UI 구현"
git push origin feature/login
```

### 3. 이슈 & PR 생성
- feature/login → develop으로 PR 생성
- 팀원들 코드 리뷰
- 승인 후 merge

### 4. develop 최신화

```bash
git checkout develop
git pull origin develop  # 타 팀원들의 작업 반영
```

### 5. 새 기능 작업 시 1번부터 반복

---

## 주의사항

> 💡 **작업 시작 전 항상 `git pull origin develop`** → 최신 코드 받기

> 💡 **충돌 발생 시**: feature 브랜치에서 develop을 merge해서 로컬에서 해결 후 push

---
