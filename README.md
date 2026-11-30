# 연세대 미래캠 공지 알림봇

<!-- portfolio:features:start -->
## 연세대 미래캠 공지 알림봇 — AI가 골라주는 학교 공지 알림

> 학교 공지를 30분마다 수집해 Gemini로 개인 맞춤 중요도·요약을 매겨 Discord로 보내는 알림봇임

연세대 미래캠퍼스 공지 게시판을 일일이 확인하지 않아도 되도록 만든 개인용 알림봇이다. GitHub Actions가 30분마다 새 공지를 크롤링하고, Gemini가 본문을 사용자 프로필(나이·학년·전공·관심사)과 대조해 1\~5점 중요도와 한 문장 요약을 만든다. 결과는 중요도별 색상의 Discord 임베드 메시지로 전송된다.

- **기간:** 2026.02.18 – 2026.02.25
- **형태:** 개인 프로젝트
- **내 역할:** 단독 개발. 사람이 쓴 커밋 21/21(전체 216개 중 195개는 Actions 봇의 lastId.json 자동 갱신)
- **진행 상태:** 완성
- **저장소:** [yonsei_notice_alarm](https://github.com/hyunsung213/yonsei_notice_alarm) (크롤러)
- **이 저장소:** 크롤러

### 주요 기능

#### 공지 수집

- **신규 공지 감지** — Axios와 Cheerio로 미래캠퍼스 공지 목록을 읽어 고정 공지를 빼고, 저장된 마지막 글 번호보다 큰 글만 오래된 순으로 골라낸다.
- **본문 크롤링** — 새 공지마다 상세 페이지 본문을 가져와 공백을 정리하고 LLM 입력용으로 2,000자까지 자른다.

#### AI 분석

- **맞춤 중요도 평가** — Gemini 2.5 Flash에 사용자 프로필(출생연도로 계산한 만 나이·한국 나이, 학년, 전공, 관심사, 졸업 예정 여부)과 공지 본문을 넣어 기준표에 따라 1\~5점을 매긴다.
- **지원 자격 대조** — 본문에 있는 만 나이·학년 제한을 사용자 정보와 비교해 자격이 안 되면 중요도를 2점 이하로 낮추도록 프롬프트에 규칙을 넣었다.
- **한 문장 요약** — 3점 이상 공지만 '왜 나에게 필요한지'를 한 문장으로 요약한다. 응답 JSON을 파싱하고, 실패하면 기본값(2점)으로 처리한다.

#### 알림·자동 실행

- **Discord 알림** — Discord Webhook으로 임베드 메시지를 보낸다. 별 개수와 색상으로 중요도를 표시하고 AI 요약, 등록일, 상세 링크를 넣으며 전송 사이에 3초를 쉰다.
- **30분 주기 실행** — GitHub Actions가 매시 0분·30분(수동 실행 포함)에 ts-node로 스크립트를 돌리고, Webhook URL과 Gemini 키는 저장소 Secrets로 넘긴다.
- **처리 위치 저장** — 마지막으로 보낸 공지 정보를 config/lastId.json에 쓰고 Actions 봇이 변경분을 커밋·푸시해 다음 실행이 이어서 확인하게 한다.

### 구조

- 실행 환경: GitHub Actions(ubuntu-latest, Node.js 20) cron 30분 주기 + workflow_dispatch
- 수집: TypeScript + Axios + Cheerio로 공지 목록·본문 크롤링
- AI: Google Generative AI SDK(Gemini 2.5 Flash) — 프로필 기반 중요도·요약 JSON 생성
- 알림: Discord Webhook 임베드 메시지
- 상태 저장: 저장소의 config/lastId.json을 봇이 커밋(별도 DB 없음)

### 기술 스택

`TypeScript` · `Node.js` · `ts-node` · `Axios` · `Cheerio` · `Gemini API` · `Discord Webhook` · `GitHub Actions`

<!-- portfolio:features:end -->
