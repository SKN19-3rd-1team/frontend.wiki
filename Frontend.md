# Static Pages 디렉토리 정리 완료

**날짜**: 2025-12-08
**작업**: page1/page2/page3 → home/setting/profile 복사 및 정리

## ✅ 완료된 작업

### 1. 파일 복사
- `static_pages/page1/*` → `static_pages/home/`
- `static_pages/page2/*` → `static_pages/setting/`
- `static_pages/page3/*` → `static_pages/profile/`

### 2. 구 폴더 삭제
- ❌ `static_pages/page1/` 삭제
- ❌ `static_pages/page2/` 삭제
- ❌ `static_pages/page3/` 삭제

### 3. 인코딩 변환
- 모든 HTML, CSS, JS 파일을 UTF-8 (BOM 없음)으로 변환
- 총 12개 파일 변환 완료

## 📁 최종 디렉토리 구조

```
static_pages/
├── home/           # 랜딩 페이지 (구 page1)
│   ├── index.html
│   ├── styles.css
│   └── script.js
├── setting/        # 설정 페이지 (구 page2)
│   ├── index.html
│   ├── styles.css
│   └── script.js
├── profile/        # 프로필 페이지 (구 page3)
│   ├── index.html
│   ├── styles.css
│   └── script.js
└── chat/           # 채팅 페이지 (구 page4)
    ├── index.html
    ├── styles.css
    └── script.js
```

## 🎯 각 페이지 설명

### home (랜딩 페이지)
- **역할**: 프로젝트 소개 및 로그인/회원가입
- **주요 기능**:
  - 로그인 모달
  - 회원가입 모달
  - 비밀번호 찾기 모달
  - Chat, Setting 페이지로 네비게이션

### setting (설정 페이지)
- **역할**: 사용자 설정 관리
- **주요 기능**:
  - 계정 설정
  - 프로필 설정
  - 환경 설정

### profile (프로필 페이지)
- **역할**: 사용자 프로필 표시 및 수정
- **주요 기능**:
  - 프로필 정보 표시
  - 프로필 편집

### chat (채팅 페이지)
- **역할**: AI 챗봇과의 대화
- **주요 기능**:
  - 온보딩 질문 (4단계)
  - 전공 추천
  - 일반 대화
  - 타이핑 효과
  - 우측 패널 상태 유지

## 🔗 네비게이션 링크

모든 페이지의 네비게이션 링크가 새로운 구조에 맞게 업데이트되었습니다:

```html
<!-- 이전 -->
<a href="../page1/index.html">Home</a>
<a href="../page2/index.html">Setting</a>
<a href="../page4/index.html">Chat</a>

<!-- 현재 -->
<a href="../home/index.html">Home</a>
<a href="../setting/index.html">Setting</a>
<a href="../chat/index.html">Chat</a>
```

## 🌐 Django vs Static Pages

### Django 버전 (메인)
- **위치**: `unigo/`
- **URL**: `http://127.0.0.1:8000/chat/`
- **특징**:
  - 백엔드 API 연동
  - 데이터베이스 연동
  - 세션 관리
  - 프로덕션 배포 가능

### Static Pages 버전 (독립)
- **위치**: `static_pages/`
- **URL**: 파일 직접 열기
- **특징**:
  - 서버 없이 실행 가능
  - 빠른 프로토타이핑
  - 디자인 검토용
  - 백엔드 연동 불가

## 📝 사용 방법

### Static Pages 실행

1. **브라우저로 직접 열기**:
   ```
   static_pages/home/index.html
   static_pages/chat/index.html
   static_pages/setting/index.html
   static_pages/profile/index.html
   ```

2. **로컬 서버로 실행** (권장):
   ```bash
   cd static_pages
   python -m http.server 8080
   # 브라우저에서 http://localhost:8080/home/index.html 접속
   ```

### Django 버전 실행

```bash
cd unigo
python manage.py runserver
# 브라우저에서 http://127.0.0.1:8000/chat/ 접속
```

## ⚠️ 주의사항

1. **Static Pages는 독립 실행용**
   - Django 없이도 작동
   - 백엔드 API 호출 불가
   - 디자인 확인 및 프로토타이핑 용도

2. **Django 버전이 메인**
   - 실제 기능 구현
   - 백엔드 연동
   - 프로덕션 배포용

3. **두 버전의 동기화**
   - Static Pages에서 디자인 수정 후
   - Django 템플릿에 반영 필요

## 🔄 향후 작업

### 선택 1: Static Pages 유지
- 디자인 프로토타이핑 용도로 계속 사용
- Django 템플릿과 별도 관리

### 선택 2: Static Pages 삭제
- Django 템플릿만 사용
- 프로젝트 구조 단순화
- 중복 관리 부담 제거

**권장**: Django 버전이 안정화되면 Static Pages 삭제

---

**완료 시간**: 2025-12-08 09:41
**변환된 파일**: 12개
**최종 폴더 수**: 4개 (home, setting, profile, chat)

---

# 스트리밍 응답 및 상태 유지 기능 추가

**날짜**: 2025-12-08
**버전**: 2.0

## ✨ 새로운 기능

### 1. 타이핑 효과 (Streaming Response)

AI 응답이 실시간으로 타이핑되는 것처럼 표시됩니다.

**적용 위치**:
- ✅ 온보딩 질문 표시
- ✅ 온보딩 완료 후 추천 결과 요약
- ✅ 일반 채팅 AI 응답
- ✅ 오류 메시지

**구현 방식**:
```javascript
const appendBubbleWithTyping = async (text, type, shouldPersist = true, speed = 20) => {
    // 한 글자씩 타이핑 효과
    for (let i = 0; i < text.length; i++) {
        currentText += text[i];
        bubble.innerHTML = formattedText;
        await new Promise(resolve => setTimeout(resolve, speed));
    }
}
```

**속도 설정**:
- 온보딩 질문: 15ms/글자 (빠름)
- 일반 응답: 15ms/글자 (빠름)
- 오류 메시지: 20ms/글자 (보통)

### 2. 우측 패널 상태 유지

페이지를 이동했다가 돌아와도 추천 결과가 유지됩니다.

**저장 위치**: `sessionStorage`
**키**: `unigo.app.resultPanel`

**저장 시점**:
- 온보딩 완료 후 추천 결과 표시 시
- 추천 결과 업데이트 시

**복원 시점**:
- 페이지 로드 시 (`init()` 함수)

**구현**:
```javascript
// 저장
const updateResultPanel = (result) => {
    resultCard.innerHTML = html;
    sessionStorage.setItem(STORAGE_KEY_RESULT_PANEL, html);
};

// 복원
const restoreResultPanel = () => {
    const savedContent = sessionStorage.getItem(STORAGE_KEY_RESULT_PANEL);
    if (savedContent) {
        resultCard.innerHTML = savedContent;
    }
};
```

## 🔧 기술 상세

### 타이핑 효과 알고리즘

1. **문자 단위 렌더링**
   - 텍스트를 한 글자씩 추가
   - 각 글자마다 지정된 시간(ms) 대기

2. **Markdown 링크 실시간 파싱**
   - 타이핑 중에도 `[텍스트](URL)` 형식 감지
   - 실시간으로 클릭 가능한 링크로 변환

3. **스크롤 자동 추적**
   - 각 글자 추가 시 자동으로 스크롤
   - 사용자가 항상 최신 내용을 볼 수 있음

### 상태 관리

**SessionStorage 키 구조**:
```javascript
{
    "unigo.app.chatHistory": [...],        // 채팅 기록
    "unigo.app.onboarding": {...},         // 온보딩 상태
    "unigo.app.resultPanel": "<html>..."   // 우측 패널 HTML
}
```

**생명주기**:
- 브라우저 탭이 열려있는 동안 유지
- 탭을 닫으면 자동 삭제
- 새로고침 시에도 유지

## 📊 사용자 경험 개선

### Before (이전)
```
[사용자] 질문 입력
[AI] 즉시 전체 답변 표시 ← 갑작스러움
```

### After (현재)
```
[사용자] 질문 입력
[AI] ... (로딩)
[AI] 안녕하세요! 가장 좋아하거나... ← 타이핑 효과
     자신 있는 고등학교 과목은...
     무엇인가요?
```

**효과**:
- ✅ 더 자연스러운 대화 느낌
- ✅ AI가 "생각하는" 느낌 제공
- ✅ 긴 답변도 부담 없이 읽을 수 있음

### 우측 패널 유지

**Before (이전)**:
```
채팅 페이지 → 다른 페이지 → 채팅 페이지
                                ↓
                          추천 결과 사라짐 ❌
```

**After (현재)**:
```
채팅 페이지 → 다른 페이지 → 채팅 페이지
                                ↓
                          추천 결과 유지됨 ✅
```

## 🎨 UI/UX 고려사항

### 타이핑 속도 조정

너무 빠르면: 읽기 어려움
너무 느리면: 답답함

**최적 속도 (테스트 결과)**:
- 15ms/글자: 자연스럽고 빠름 (채택)
- 20ms/글자: 약간 느리지만 읽기 편함
- 30ms/글자: 너무 느림

### 사용자 제어

**현재 구현**:
- 타이핑 중 스킵 불가 (의도적)
- 전체 메시지가 완성될 때까지 대기

**향후 개선 가능**:
- 클릭 시 즉시 전체 텍스트 표시
- 타이핑 속도 사용자 설정

## 🔍 테스트 시나리오

### 1. 온보딩 플로우
1. 채팅 페이지 접속
2. 첫 번째 질문이 타이핑 효과로 표시되는지 확인
3. 답변 입력 후 다음 질문도 타이핑 효과 확인
4. 4개 질문 완료 후 추천 결과가 타이핑 효과로 표시되는지 확인
5. 우측 패널에 추천 결과가 표시되는지 확인

### 2. 상태 유지
1. 온보딩 완료 후 우측 패널에 추천 결과 확인
2. 홈 페이지로 이동
3. 다시 채팅 페이지로 돌아오기
4. 우측 패널에 추천 결과가 그대로 있는지 확인

### 3. 일반 채팅
1. 온보딩 완료 후 추가 질문 입력
2. AI 응답이 타이핑 효과로 표시되는지 확인
3. Markdown 링크가 클릭 가능한지 확인

## 📝 코드 변경 사항

### 수정된 파일
- `unigo/static/js/chat.js`

### 추가된 함수
- `appendBubbleWithTyping()`: 타이핑 효과로 말풍선 추가
- `restoreResultPanel()`: 우측 패널 상태 복원

### 수정된 함수
- `init()`: 패널 복원 로직 추가
- `startOnboardingStep()`: 타이핑 효과 적용
- `finishOnboarding()`: 타이핑 효과 적용
- `updateResultPanel()`: 상태 저장 로직 추가
- `handleChatInput()`: 타이핑 효과 적용

### 추가된 상수
- `STORAGE_KEY_RESULT_PANEL`: 우측 패널 저장 키

## 🐛 알려진 제한사항

1. **타이핑 중 스킵 불가**
   - 긴 답변의 경우 전체 타이핑이 완료될 때까지 대기 필요
   - 향후 클릭 시 스킵 기능 추가 예정

2. **SessionStorage 의존**
   - 브라우저 탭을 닫으면 우측 패널 내용 사라짐
   - 영구 저장이 필요하면 LocalStorage 또는 DB 사용 필요

3. **타이핑 속도 고정**
   - 현재 사용자가 속도 조정 불가
   - 향후 설정 기능 추가 가능

## 🚀 향후 개선 방향

1. **타이핑 스킵 기능**
   - 말풍선 클릭 시 즉시 전체 텍스트 표시

2. **속도 조절**
   - 설정 페이지에서 타이핑 속도 조정 가능

3. **영구 저장**
   - LocalStorage 또는 서버 DB에 추천 결과 저장

4. **애니메이션 개선**
   - 커서 깜빡임 효과
   - 더 부드러운 스크롤

---

**변경 사항 적용**: 브라우저 새로고침 (Ctrl+F5)

---

# 설정 페이지(Settings Page) 기능 구현

**작성일**: 2025-12-09
**작성자**: Antigravity

## 1. 개요
사용자 계정 정보(닉네임, 비밀번호)를 변경할 수 있는 설정 페이지를 구현했습니다. 기존 단일 페이지 디자인을 닉네임 변경과 비밀번호 변경 탭으로 분리하여 UX를 개선하였으며, 관련 백엔드 API와 프론트엔드 검증 로직을 추가했습니다. 또한, 페이지별 스타일의 통일성을 위해 CSS 리팩토링을 진행했습니다.

## 2. 주요 수정 기능

### 2.1 닉네임 변경 기능
- **통신 방식**: AJAX (Async/Await)
- **주요 로직**:
    1. **중복 확인**: 사용자가 입력한 새 닉네임이 기존 사용자의 것과 중복되는지 `api/setting/check-username` 엔드포인트를 통해 확인합니다.
    2. **비밀번호 검증**: 보안을 위해 현재 로그인된 사용자의 비밀번호를 입력받아 본인 인증을 수행합니다.
    3. **변경**: 검증 완료 시 현재 사용자의 `username`을 업데이트합니다.

### 2.2 비밀번호 변경 기능
- **통신 방식**: AJAX (Async/Await)
- **주요 로직**:
    1. **현재 비밀번호 검증**: 서버 측에서 현재 비밀번호가 일치하는지 확인합니다.
    2. **새 비밀번호 일치 확인**: 클라이언트(프론트엔드)에서 "새 비밀번호"와 "새 비밀번호 확인" 입력값이 일치하는지 실시간으로 검증합니다.
    3. **세션 유지**: 비밀번호 변경 후 Django의 `update_session_auth_hash`를 사용하여 로그아웃되지 않고 세션을 유지하도록 처리했습니다.

### 2.3 UI/UX 개선 (탭 인터페이스)
- `setting.html`을 기존 디자인에서 **탭(Tab) 구조**로 변경하였습니다.
- **초기 진입 시**: "닉네임 변경" 탭이 활성화됩니다.
- **전환 시**: 탭 클릭 시 폼 입력값이 초기화되며, 부드러운 전환 효과를 제공합니다.

### 2.4 CSS 리팩토링
- `setting.html` 내부에 `<style>` 태그로 작성되어 있던 CSS 코드를 `unigo/static/css/styles.css`로 통합하였습니다.
- 클래스명 충돌 방지를 위해 기존 `btn-primary` 클래스를 설정 페이지 전용인 `setting-btn-primary`로 변경하여 다른 페이지(로그인/회원가입 등) 레이아웃에 영향을 주지 않도록 처리했습니다.

## 3. 기술적 변경 사항 (Code Changes)

### Backend (`unigo_app/views.py`, `urls.py`)
- **API 추가**:
    - `POST /api/setting/check-username`: 닉네임 중복 확인
    - `POST /api/setting/change-nickname`: 닉네임 변경 (비밀번호 검증 포함)
    - `POST /api/setting/change-password`: 비밀번호 변경 (세션 갱신 포함)
- **View 수정**:
    - `setting`: 비로그인 사용자가 접근 시 로그인 페이지(`auth`)로 리다이렉트 처리 (`@login_required` 대신 로직 내 처리로 유연성 확보)

### Frontend (`unigo/templates/unigo_app/setting.html`)
- 사이드바에 현재 접속자 정보(Username, Email) 표시 기능 추가.
- JavaScript `fetch` API를 활용하여 페이지 새로고침 없는 비동기 처리 구현.
- 변경 성공 시 `alert` 팝업 후 페이지 리로드(`location.reload`)로 최신 상태 반영.

## 4. 문제 해결 (Troubleshooting)
- **ISSUE**: `styles.css` 통합 과정에서 공통 클래스 `btn-primary`가 다른 페이지 스타일과 충돌할 가능성 확인.
- **SOLVED**: 설정 페이지의 버튼 클래스를 `setting-btn-primary`로 분리하여 정의함으로써 기존 디자인 시스템을 해치지 않고 통합 완료.

---

# 2025-12-13 작업 내역

## 1. 설정 페이지 (Settings) UI 개선
- **레이아웃 확장**: 전체 컨테이너 너비를 `1820px`로 확장하여 다른 메인 페이지들과 통일성을 맞춤.
- **사이드바 조정**: 사이드바 너비를 `400px`로 늘리고, 패널 패딩을 확대하여 여유로운 공간 확보.
- **타이포그래피 및 입력폼**: 제목, 설명 텍스트, 입력 필드의 크기를 키워("Chunky" 스타일) 가독성과 사용성을 개선.

## 2. 프로필 이미지 동기화 (Profile Image Sync)
- **기능**: 사용자가 선택한 페르소나 캐릭터(Rabbit, Bear 등)가 설정 페이지 사이드바의 프로필 이미지로 즉시 반영되도록 구현.
- **구현**: 
  - `views.py`의 `setting` 뷰에서 캐릭터 이미지를 컨텍스트로 전달.
  - `styles.css`의 하드코딩된 배경 이미지를 제거하고 `<img>` 태그로 동적 렌더링.

## 3. 커스텀 캐릭터 이미지 업로드 (Custom Image Upload)
- **기능**: 사용자가 직접 이미지 파일을 업로드하여 캐릭터 대신 프로필로 사용할 수 있는 기능 추가.
- **백엔드 구현**:
  - `UserProfile` 모델에 `custom_image` (ImageField) 및 `use_custom_image` (BooleanField) 필드 추가.
  - `upload_character_image` API 구현 (이미지 저장 및 플래그 설정).
  - `settings.py` 및 `urls.py`에 미디어 파일 서빙 설정 추가 (`MEDIA_ROOT`, `MEDIA_URL`).
- **프론트엔드 구현**:
  - 설정 페이지 사이드바에 파일 업로드 버튼 추가.
  - 이미지 업로드 시 즉시 프로필에 반영.

## 4. 로직 및 연동 개선
- **우선순위 로직 (Last Action Wins)**:
  - 캐릭터를 선택하면 `use_custom_image=False`로 설정되어 캐릭터 이미지가 우선.
  - 이미지를 업로드하면 `use_custom_image=True`로 설정되어 커스텀 이미지가 우선.
  - 이를 통해 사용자가 가장 최근에 의도한 설정을 유지.
- **채팅 인터페이스 연동**:
  - 채팅 페이지(`chat.html`, `chat.js`)에서 사용자 아바타와 AI 아바타가 모두 커스텀 이미지를 반영하도록 수정.
  - `localStorage`와 서버 주입 데이터를 연동하여 페이지 이동 시에도 일관된 이미지 표시.

---
# 채팅 이력 관리 UI 구조 개선

**날짜**: 2025-12-13
**작업**: 대화 내역 UI 구조 정리 및 닫기 버튼 동작 개선

## 변경 사항
### 1. history 관련 코드 분리

- chat.js에 있던 대화 기록(history) 관련 HTML, CSS 코드를 각각 chat.html, chat.css로 이동
- JavaScript 파일은 로직 처리만 담당하도록 역할 분리

### 2. 비로그인 사용자 접근 제한

- 비로그인 상태에서 과거 대화 내역 조회 버튼 클릭 시
    -  대화 목록 대신 “로그인 후 이용해주세요” 안내 메시지 출력하도록 수정

### 3. 우측 패널 상태 복원 기능

- 과거 대화 목록의 “닫기” 버튼 클릭 시
    - 우측 패널이 과거 대화 목록 → 기본 결과 메시지 화면으로 전환되도록 수정
    - 초기 디폴트 추천 메시지가 다시 표시됨

---

# 2025-12-14 추천 로직 및 UX 개선 작업 내역

## 1. 학과 추천 트리거 정확도 개선

- **문제**: 사용자가 "추천 시작"을 입력했을 때, 간헐적으로 `list_departments` 툴이 호출되거나 프론트엔드 트리거가 작동하지 않는 문제 발생.
- **해결**:
  - **Frontend (`chat.js`)**: 트리거 조건을 `text === '추천 시작'`에서 공백 제거 및 포함 여부 확인(`cleanedText === '추천시작' || text.includes('추천 시작')`)으로 완화하여 인식률 개선.
  - **Backend (`nodes.py`)**: 시스템 프롬프트에 "추천 시작" 입력 시 절대 `list_departments`를 호출하지 말고, 올바른 가이드를 제공하도록 지침 추가.

## 2. 레거시 스코어링 로직 제거

- **작업**: `backend/graph/nodes.py` 내의 `SCORE_TIER_...` 상수 및 주석 처리되어 있던 복잡한 가중치 부여 로직(키워드 매칭 부스팅 등)을 완전히 삭제하여 코드 복잡도 감소.

## 3. 온보딩 설문(Survey) 최적화

- **목표**: 진로가 불분명한 예비 대학생에게 더 적합한 추천을 제공하기 위해 질문 개선.
- **변경 사항 (`chat.js`, `nodes.py`)**:
  - **직업(Job) 중심 → 성향(Vibe) 중심**:
    - `career_goal` (장래 희망) → **"관심 활동 유형"** (예: 남을 돕는 일, 분석하는 일)
    - `strengths` (성격/장점) → **"선호 환경 및 성향"** (예: 혼자 탐구 vs 팀 협력)
  - **신규 항목 추가**:
    - `topics`: **"평소 관심 주제"** (유튜브/뉴스 등에서 접하는 관심사)
    - `learning_style`: **"이론 탐구 vs 실전 활동"** (학습 방식 선호도)
  - **백엔드 매핑**: 추가된 `topics`, `learning_style`이 사용자 프로필 텍스트 생성에 반영되도록 `nodes.py` 수정.

## 4. '새 채팅' UX 개선

- **문제**: '새 채팅' 아이콘 클릭 시 즉시 온보딩(학과 추천) 모드로 진입하여 사용자 혼란 야기.
- **해결**: `resetChat` 함수 수정.
  - 온보딩 상태를 `isComplete: true`로 설정하여 일반 대화 모드로 시작.
  - "새로운 대화를 시작합니다!"라는 환영 인사를 출력하도록 변경.

## 5. 타이핑 효과(Typing Effect) 버그 수정

- **문제**: 브라우저 탭이 비활성화(백그라운드)되면 `setTimeout` 스로틀링으로 인해 AI 답변 타이핑이 멈추거나 매우 느려지는 현상.
- **해결**: `Date.now()`를 이용한 **Time-based** 로직으로 변경.
  - 탭이 백그라운드에 있다가 돌아오면, 경과된 시간에 맞춰 밀린 글자들이 즉시 출력되도록 수정.

---

# 12/14 UI/UX 개선 및 로직 수정 작업 내역

## 1. 웰컴 메시지 로직 수정 (신규 유저 구분)

### 현상

- 신규 가입 후 바로 로그인했을 때, 기존 유저에게 보여주는 "다시 만나서 반갑습니다!" 메시지가 출력되는 문제 발생.
- `chatHistory`가 비어있다는 조건만으로는 '신규 유저'와 '대화 기록이 없는 기존 유저'를 구분하지 못함.

### 수정 내용

- **Backend (`unigo_app/views.py`)**:
  - `/api/auth/me` 응답에 `has_history` 필드 추가.
  - `Conversation` 테이블에 해당 사용자의 대화 기록이 존재하는지 여부를 Boolean으로 반환.
- **Frontend (`static/js/chat.js`)**:
  - `has_history`가 `false`인 경우: "안녕하세요! 처음 뵙겠습니다. 무엇을 도와드릴까요?" (신규 유저 인사)
  - `has_history`가 `true`인 경우: "다시 만나서 반갑습니다! 무엇을 도와드릴까요?" (기존 유저 인사)

## 2. 설정 페이지(Setting Page) 레이아웃 수정

### 문제점

- `setting-container`의 좌우 여백이 비정상적으로 넓게 표시됨.
- Flex 아이템들이 내부 콘텐츠 크기만큼만 줄어드는 현상.
- 폼 입력창 크기가 들쭉날쭉함.

### 수정 내용

- **`styles.css`**:
  - `.setting-container`: `width: 100%` 추가 (화면 너비를 꽉 채우도록 변경).
  - `.setting-panel` vs `.sidebar`: 비율을 약 2.5 : 1로 조정.
  - `.form-input`: `width: 100%`, `box-sizing: border-box` 추가로 모든 입력창이 부모 컨테이너 너비를 가득 채우도록 통일.
  - 불필요한 `.input-row` 클래스 및 스타일 제거.
- **`setting.html`**:
  - `input-row` div 래퍼 제거 (수직 배치로 변경).
  - 비밀번호 변경 탭의 불필요한 "인증(더미)" 버튼 삭제.
  - 닉네임 중복 확인 버튼에 상단 여백(`margin-top`) 추가.

## 3. 캐릭터 선택 카러셀 (Carousel) 개선

### 현상

- 캐릭터 선택 화면에서 마지막 항목(거북이)에서 첫 번째(토끼)로 넘어갈 때, 회전이 자연스럽게 이어지지 않고 반대 방향으로 되감기는(Rewind) 모션 발생.

### 수정 내용

- **Circular Queue 로직 적용 (`character_select.html`)**:
  - 기존의 `0 ~ N-1` 인덱스 제한을 풀고, 무한히 증가/감소 가능한 `currentRotationIndex` 도입.
  - 회전 각도를 `-theta * currentRotationIndex`로 계산하여 끊김 없는 무한 회전 구현.
  - 클릭 이동 시 최단 거리 회전 경로를 계산하도록 로직 개선.

## 4. 기타 코드 정리

- **Backend**: `views.py` 하단에 중복 정의되어 있던 `check_username`, `change_nickname`, `change_password` 함수 제거.

---

# 대화 삭제 기능 구현 (Conversation Delete Feature)

## 개요
사용자가 자신의 과거 대화 기록을 정리할 수 있도록 대화 삭제 기능을 추가했습니다.

## 기능 스펙
- **대상**: 로그인한 사용자 (Guest는 저장된 대화 목록이 없으므로 해당 없음)
- **UI**: 대화 목록의 각 항목 우측 상단에 '휴지통(🗑️)' 아이콘 제공
- **동작**:
    1. 휴지통 아이콘 클릭
    2. 삭제 확인 팝업 (`confirm`)
    3. 확인 시 서버로 삭제 요청 (`DELETE /api/chat/delete/{id}`)
    4. 성공 시 목록에서 즉시 제거

## 구현 상세

### 1. Backend (`unigo_app`)
- **API**: `delete_conversation` 뷰 추가 (`views.py`)
    - Method: `DELETE`, `POST` 지원
    - 권한: `@login_required`
    - 로직: 요청한 `conversation_id`가 현재 로그인한 사용자의 것인지 확인 후 삭제 (`CASCADE`로 메시지 자동 삭제)
- **URL**: `api/chat/delete/<int:conversation_id>` 추가 (`urls.py`)

### 2. Frontend
- **HTML (`chat.html`)**: `conv-item-template`에 `<button class="conv-delete-btn">🗑️</button>` 추가
- **JS (`chat.js`)**:
    - `showConversationList` 내에서 삭제 버튼 이벤트 리스너 등록
    - `e.stopPropagation()`으로 항목 열기 이벤트 방지
    - 삭제 성공 시 `li.remove()`로 DOM 업데이트 및 `currentConversationId` 체크 후 초기화
- **CSS (`chat.css`)**:
    - `.conv-list-ul li`: `position: relative` 추가
    - `.conv-delete-btn`: 우측 상단 절대 배치 및 스타일링

## 트러블슈팅 / 메모
- 삭제 버튼 클릭 시 대화가 열리는 문제 발생 방지를 위해 `stopPropagation()` 필수 적용.
- `DELETE` 메소드 사용 시 CSRF 토큰 헤더 포함 필요 (`getPostHeaders()` 활용).

---

# 닉네임 변경 입력창 UI 수정

## 개요
사용자 설정 페이지(`settings.html`)에서 닉네임 변경 섹션의 UI 레이아웃을 수정하였습니다.

## 수정 내용
- **대상 파일**: `unigo/templates/unigo_app/setting.html`
- **변경 사항**:
  - 닉네임 입력 필드(`input`)와 중복 확인 버튼(`button`)을 한 줄에 나란히 배치.
  - 이를 위해 두 요소를 `div` 컨테이너로 감싸고 `display: flex` 및 `gap: 10px` 스타일 적용.
  - 버튼의 불필요한 `margin-top` 스타일 제거.

## 해결 과정
- 기존에는 줄바꿈 되어 있던 입력창과 버튼을 직관적으로 연결되어 보이게 하기 위해 Flexbox 레이아웃을 사용.
- 모바일 및 데스크탑 환경에서 일관된 간격을 유지하도록 `gap` 속성 활용.

---