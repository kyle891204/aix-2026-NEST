# NEST - 맞춤형 학사 및 생활 지원 서비스

> 한양대 ERICA 외국인 유학생을 위한 다국어 학사·생활 지원 서비스입니다. 나에게 해당하는 학교 공지와 할 일을 선호 언어로 확인하고, 마감일을 개인 일정에 저장할 수 있습니다.
>
> NEST helps international students at Hanyang University ERICA navigate academics and campus life. Students can see which notices apply to them, read what they need to do in their preferred language, and save deadlines to a personal calendar.

**배포 URL / Live URL** https://aix-2026-nest.vercel.app

## 시연 순서 / Demo Walkthrough

1. Google로 로그인한 뒤 동의와 프로필 입력을 마치고 선호 언어를 선택합니다.
2. **SCHOOL → 전체공지**에서 마감이 남은 공지를 열고, **쉬운 설명**에서 해당 여부·할 일·마감일을 확인합니다. 저장 버튼이 활성화된 공지는 개인 일정에 추가하고 **학사일정 → 개인 저장**에서 확인합니다.
3. **LIFE**에서 자유게시판의 외국어 예시 글과 답글을 열어 번역과 원문을 비교하고, 생활안내에서 주변 편의시설이나 긴급 연락처를 확인합니다.

공지의 AI 분석은 상세를 처음 열 때 실행되며, 분석 결과는 서버를 재시작하면 초기화됩니다. 상세에서 분석을 마친 뒤 SCHOOL 홈으로 돌아가면 **나에게 해당하는 공지**에서 ‘해당’으로 판정된 공지를 확인할 수 있습니다.

## 현재 구현 범위

- **공통** Google 로그인·서버 세션, 가입 동의·프로필 입력, 한국어·영어·중국어 화면. 동의와 프로필은 현재 탭의 브라우저 저장소에 보관합니다.
- **SCHOOL** 맞춤 공지 대시보드, 학교 공지 수집·AI 분석·번역, 과목알림, 학사일정·개인 일정, 입출국 체크리스트. 개인 일정은 같은 브라우저에 계정별로 저장합니다. 과목알림은 공통 LMS 데모 계정을 사용하며, 배포본에서 데모가 활성화된 경우 데모 암호를 입력해야 합니다. 실제 한양대 LMS에서는 데모 계정의 과제 1건을 조회하고 마감을 저장하는 흐름을 확인했습니다.
- **LIFE** 자유·장터·질문게시판과 자동 번역, 긴급 연락처, 주변 편의시설 지도. 게시판에는 다국어 예시 글·답글이 있으며, 새로 작성한 글과 답글은 현재 탭에만 저장합니다.

회원 DB·서버 동의/프로필 저장·개인별 LMS 연결은 아직 구현하지 않았습니다.

### 문서

공통

- [API 계약](docs/api.md)
- [코드 구조와 3계층 책임](docs/architecture.md)
- [배포](docs/deployment.md)
- [개발 규칙 (브랜치·PR)](docs/development.md) — 구 `development.md` + `branch_rules.md`

기능별 (`docs/features/`)

| 문서 | 내용 | 관련 코드 | 이전 파일 |
| --- | --- | --- | --- |
| [auth.md](docs/features/auth.md) | Google 로그인·세션·게스트 모드 | `auth` | `authentication.md` |
| [profile.md](docs/features/profile.md) | 가입 동의·프로필 저장, 대시보드 판별 입력 | `profile`, `auth`(가입 화면) | `demo-profile.md` |
| [notices.md](docs/features/notices.md) | 공지 목록·상세·AI 분석·번역, 수집 설정·Render 장애 진단 | `notices`, `integrations/school` | `school-notice-fetch.md` |
| [dashboard.md](docs/features/dashboard.md) | 맞춤 공지 대시보드·해당 여부 판별 규칙 | `dashboard`, `matching` | (새 문서) |
| [courses.md](docs/features/courses.md) | 과목알림 (공통 데모 계정 LMS) | `courses`, `course` | (새 문서) |
| [lms.md](docs/features/lms.md) | LMS 조회 테스트·코드 흐름·검증 기록 | `lms-test`, `integrations/lms` | `lms-testing.md`, `lms-code-walkthrough.md`, `lms-verification.md` |
| [schedule.md](docs/features/schedule.md) | 학사일정·개인 일정 | `schedule` | `frontend/src/features/schedule/README.md` |
| [immigration.md](docs/features/immigration.md) | 입출국 준비 체크리스트 | `immigration` | (새 문서) |
| [boards.md](docs/features/boards.md) | 장터·질문·자유게시판 | `market`, `questions`, `free-board` | `market-demo.md`, `frontend/src/features/free-board/README.md` |
| [translation.md](docs/features/translation.md) | 게시글·댓글·답글 자동 번역 | `translation`, `integrations/ai`, 백엔드 `community` | `community-translation-review.md` |
| [i18n.md](docs/features/i18n.md) | 화면 고정 문구 다국어 | `shared/i18n` | `i18n-auth-life.md`, `i18n-school.md` |
| [emergency-contacts.md](docs/features/emergency-contacts.md) | 긴급 연락처 | `life` | `emergency-contacts.md` |
| [nearby-facilities.md](docs/features/nearby-facilities.md) | 주변 편의시설 지도 | `life` | `nearby-facilities.md` |

초기 계획 기록 (`docs/archive/`): [초기 디렉터리 구성안](docs/archive/initial-structure.md), [와이어프레임 초안](docs/archive/wireframes.md)

## 1. 문제 정의 / Problem Definition
- 사용자 / Users: 한양대학교 ERICA 외국인 유학생
- 상황 / Situation: 한국어로 된 학교 공지에서 내가 대상인지 확인하거나 LMS 과제 안내에서 할 일과 기한을 파악할 때, 학교 근처 병원·약국을 찾거나 다른 학생과 소통할 때
- 페인포인트 / Pain point:
  - 공지 한 건을 처리하려면 ① 번역기나 생성형 AI에 원문을 옮기고, ② 번역문에서 대상·제출 방법을 다시 찾고, ③ 할 일을 직접 정리하고, ④ 마감일을 개인 일정에 따로 옮겨야 한다.
  - ⑤ 주변 생활 정보 찾기 — 국내 유학생은 병원을 찾는 등 건강정보를 알아볼 때 언어 장벽과 낯선 의료 체계로 어려움을 겪을 수 있다. [윤정원(2021)](https://doi.org/10.3743/KOSIM.2021.38.4.231)
  - ⑥ 다른 학생과의 소통 — 한국 학생과 이야기할 기회가 있어도 한국어로 대화를 이어가기 어려울 수 있다. [한대신문(2024)](https://www.hynews.ac.kr/news/articleView.html?idxno=12577)
- 성공 기준 / Success criteria:
  - **SCHOOL** — 공지 상세에서 본인 해당 여부와 그 이유, 해야 할 일과 마감일을 선호 언어로 확인하고, 저장 가능한 마감일을 개인 일정에 추가해 다시 찾을 수 있다. 대상이나 마감이 확실하지 않으면 원문 확인 경로를 안내한다.
  - **LIFE · 생활 정보** — 학교 근처 병원·약국·마트를 종류별로 찾아 지도에서 위치를 확인하고, 긴급전화와 주한 공관 연락처를 확인할 수 있다.
  - **LIFE · 소통** — 게시판에서 글과 댓글을 작성하고, 다른 언어의 글을 선호 언어로 읽으며 원문도 확인할 수 있다. 시연에서 새 글과 댓글은 작성한 탭에만 저장된다.

## 2. 사용자 확인 / User Validation
인터뷰 3명 요지 / Summary of three interviews (2026-10-29, 해외 대학 유학생):
1. A (스위스 대학 3학년): 대학보다 현지 행정기관 공지가 더 어려웠고, 학교 전담 인력의 지원은 충분하다고 느꼈다.
2. B (캐나다 대학 2학년): 할 일이 많은 긴 과제 공지가 혼란스러워 생성형 AI로 요약했다. 학교 공지 요약과 개인 상황에 맞는 행정 안내를 도움이 될 기능으로 꼽았다.
3. C (캐나다 대학 4학년): 최근 한 달간 공지 이해에 어려움을 겪은 적이 없었고, 필요한 기능도 없다고 답했다.

추가 서면 응답 1명(D)은 행사 공지의 내용과 목적을 이해하기 어려워 번역 앱에 복사해 읽었다고 답했다. 공지 때문에 마감을 놓쳤다는 응답은 없어서, 마감 누락 방지 대신 공지를 번역한 뒤 다시 읽고 찾는 수고를 줄이는 것을 목표로 정했다.

## 3. 실행 방법 / How to Run

필요 / Requirements: Git, Node.js 24 (`>=24 <25`), JDK 21 이상 (Maven은 저장소의 `mvnw`가 내려받음)

JRE만 있거나 Java 버전이 낮으면 백엔드 빌드가 `No compiler is provided in this environment` 오류로 멈춥니다. `java -version`으로 21 이상인지 확인하고, 여러 버전이 설치돼 있으면 `JAVA_HOME`을 JDK 21 폴더로 지정합니다. JDK가 없으면 [Temurin 21](https://adoptium.net/temurin/releases/?version=21)을 설치합니다.

**키 없이 실행하려면** 백엔드를 켜기 전에 `backend/.env`의 `AUTH_DEMO_GUEST`를 `true`로 바꿉니다. 게스트 세션으로 동의 → 프로필 입력 → 학교 홈까지 확인할 수 있습니다. Google 로그인을 시험하려면 `AUTH_DEMO_GUEST=false`로 두고 아래 표의 `GOOGLE_CLIENT_ID`를 설정합니다.

아래 명령은 macOS·Linux 기준이고, Windows(PowerShell) 명령은 주석에 적었습니다. 환경 파일 복사는 처음 실행할 때만 합니다.

```bash
git clone https://github.com/kyle891204/aix-2026-NEST.git
cd aix-2026-NEST

# 1) 백엔드 / Backend (터미널 1) → http://127.0.0.1:8081
cd backend
cp .env.example .env              # Windows: Copy-Item .env.example .env
# 키 없이 실행할 경우 .env의 AUTH_DEMO_GUEST=true 설정 후 다음 명령 실행
./mvnw spring-boot:run             # Windows: .\mvnw.cmd spring-boot:run

# 2) 프론트 / Frontend (새 터미널에서 aix-2026-NEST 폴더로 이동한 뒤) → http://localhost:5173
cd frontend
npm ci
cp .env.example .env.local        # Windows: Copy-Item .env.example .env.local
npm run dev
```

브라우저에서 **http://localhost:5173** 을 엽니다. 백엔드를 먼저 켜야 프론트의 `/api/v1` 요청이 전달됩니다. 백엔드는 켜지자마자 학교·국제처·단과대 공개 게시판에서 공지를 수집하므로 인터넷 연결이 필요하며, 수집 설정은 [공지 문서](docs/features/notices.md)에 있습니다.

**기능별 환경변수 / Feature configuration** 아래 값은 해당 기능을 확인할 때 설정합니다. 값이 비어 있어도 게스트 모드로 기본 화면을 볼 수 있습니다.

키·토큰은 저장소에 포함되어 있지 않습니다. 개발용 키가 필요하면 팀에 문의하고, LMS 토큰은 본인 한양대 LMS 계정에서 발급받습니다.

| 파일 | 변수 | 용도 | 없을 때 |
| --- | --- | --- | --- |
| `backend/.env` | `GOOGLE_CLIENT_ID` | Google 로그인 ([auth.md](docs/features/auth.md)) | Google 로그인 불가. 위 게스트 모드로 화면 확인 |
| `backend/.env` | `GEMINI_API_KEY` | 공지 분석·번역, 전체공지 제목·게시글 번역, 대시보드·과목알림·학사일정 제목 번역, "주변 전체" 편의시설 이름·주소 번역 | 공지 상세는 "원문을 확인해 주세요", 번역은 원문 표시 |
| `backend/.env` | `LMS_API_TOKEN` | 과목알림 (본인 한양대 LMS 토큰) | 과목알림에 "불러오지 못했어요 (LMS_NOT_CONFIGURED)" 표시 |
| `frontend/.env.local` | `VITE_KAKAO_MAP_JS_KEY` | 주변 편의시설 지도 | 지도 대신 오류 안내, 시설 목록은 표시 |

카카오 JavaScript 키는 카카오 개발자 콘솔의 JavaScript SDK 도메인에 등록한 주소에서만 동작합니다. 키에 `http://localhost:5173`을 등록하고, 터미널에 표시되는 `127.0.0.1` 대신 `localhost` 주소로 접속합니다.

서버를 재시작하면 새 게스트 ID가 발급됩니다. 동의와 프로필을 다시 입력해야 하며, 이전 게스트 ID로 저장한 개인 일정은 보이지 않습니다.

프론트의 `VITE_DEMO_GUEST=true`는 백엔드 게스트 모드(`AUTH_DEMO_GUEST`) 없이 일부 화면을 미리 보는 설정입니다. 백엔드 게스트 세션이 필요한 기능은 `AUTH_DEMO_GUEST=true`로 확인합니다. [배포 문서](docs/deployment.md)

테스트 / Tests:

```bash
(cd frontend && npm test && npm run typecheck && npm run lint && npm run build)
(cd backend && ./mvnw verify)
```

Windows PowerShell 5.1에서는 `&&`를 쓸 수 없으므로 저장소 폴더에서 아래처럼 실행합니다.

```powershell
cd frontend; npm test; npm run typecheck; npm run lint; npm run build; cd ..
cd backend; .\mvnw.cmd verify; cd ..
```

배포(Vercel·Render) 설정은 [배포 문서](docs/deployment.md)를 참고하세요.

## 4. 아키텍처 / Architecture
![architecture](docs/architecture.png)

- 표현 계층 / Presentation: 로그인·가입, SCHOOL/LIFE 화면, 공지 원문·번역과 오류 안내, 프로필·게시판·개인 일정의 브라우저 저장 (`frontend/src/app`, `frontend/src/features`, `frontend/src/shared/api`, `frontend/src/shared/i18n`)
- 로직 계층 / Logic: 세션·CSRF 확인, 공지 분석 결과 검증과 대상 판별, 번역·LMS 조회 요청 처리 (`backend/src/main/java/com/aix/team03/` 아래 `auth`, `notices`, `dashboard`, `matching`, `course`, `community`, `schedule`)
- 데이터 계층 / Data: 학교 공개 게시판 수집과 서버 메모리 보관, 학사일정 JSON, Gemini·Canvas LMS 연동 (같은 경로 아래 `integrations/school`, `integrations/ai`, `integrations/lms`, 그리고 `backend/src/main/resources/seed/academic-calendar.json`)

자세한 구조는 [코드 구조와 3계층 책임](docs/architecture.md)을 참고하세요.

## 5. 기술 스택과 선택 이유 / Tech Stack and Rationale

| 기술 | 선택 이유 |
| --- | --- |
| React 19 · TypeScript · Vite | 공지·과목·게시판 화면과 언어 상태를 기능별 폴더로 나누고, API 응답을 타입으로 관리한다. |
| Java 21 · Spring Boot 4 | 인증·세션, 공지 판별, 외부 호출과 오류 처리를 브라우저가 아닌 서버에서 맡아 키를 노출하지 않는다. |
| jsoup | 학교·국제처·단과대 공개 게시판 HTML에서 공지를 수집한다. |
| Gemini (기본 모델 `gemini-3.5-flash-lite`, `GEMINI_MODEL`로 변경) | 공지 본문에서 대상·마감·할 일·서류를 추출하고, 공지와 게시글을 한·영·중으로 번역한다. |
| Canvas LMS API | 한양대 LMS의 과목 공지·과제와 구조화된 마감을 읽는다. |
| Kakao Maps SDK | 캠퍼스 주변 병원·마트·약국을 지도에 표시한다. |
| Vercel · Render | 프론트와 백엔드를 각각 배포하고, 프론트의 `/api` 요청을 백엔드로 전달한다. |

## 6. 팀 구성 / Team
| 이름 Name | 담당 영역 Area | 주요 이슈 Issues |
|---|---|---|
| 강수연 | 사용자 인터뷰, 학교 공지 수집·AI 분석·번역, 입출국 체크리스트, 공지·과제 마감 저장, 서버 CSRF | #7, #8, #10 (PR #47, #48, #51, #61) |
| 김용태 | 로그인·회원가입, 프로필·언어 설정, 게시글 AI 번역, 다국어 UI·디자인, 주변 편의시설 지도 초기 구현·기본 탭 표시, 긴급 연락처, 배포 | #5, #13, #15, #16, #20, #27, #30 (PR #35, #79) |
| 송선우 | 장터·질문 게시판, 주변 편의시설 지도·목록 확장 및 시설명·주소 번역, 통합 검증, 개발 문서 정리 | #11, #12, #14, #18 (PR #36, #59, #65, #80) |
| 이재림 | 맞춤형 대시보드, 과목알림(LMS), 학사일정·개인 일정, 학교 데이터 번역 | #6, #9, #10, #71 (PR #40, #42, #50, #72) |

## 7. 라이선스 / License
MIT — 선택 이유 / Why: 수업 결과물로 공개한 코드이므로, 저작권 표시만 남기면 누구나 참고·수정·재사용할 수 있는 단순한 허용 라이선스를 골랐다. 주요 라이브러리(React·Vite·jsoup는 MIT, Spring Boot는 Apache 2.0)도 허용 라이선스라 함께 쓰는 데 제약이 없다. 전문은 [LICENSE](LICENSE)에 있다.

MIT는 이 저장소의 코드에만 적용된다. 아래 자료는 각 권리자의 조건을 따른다.
- 학교 공지·학사일정(`backend/src/main/resources/seed/academic-calendar.json`), 한양대 심볼(`frontend/public/images/hanyang-symbol.png`): 한양대학교 저작물. 수업 시연 목적으로만 사용한다.
- 주한공관 연락처(`frontend/src/features/life/data/emergency-contacts.ts`): 외교부 주한공관주소록, 공공누리 제1유형(출처표시). 출처: 외교부 누리집(https://www.mofa.go.kr)
