# AI 바이브 코딩에서 에이전틱 엔지니어링의 시대

## — “코드를 짜는 시대”에서 “AI가 일하는 시스템을 설계하는 시대”로

---

# 1. AI의 흐름 변화

초기의 AI 활용은 단순했다.

- 질문하기
- 코드 생성하기
- 문서 요약하기

하지만 이제 AI는 단순 도구가 아니라:

- 계획하고
- 행동하고
- 기억하고
- 수정하는

“에이전트(Agent)”로 진화하고 있다.

즉:

```text
사람이 직접 일하는 시대
↓
AI 에이전트가 일하는 시대
```

그리고 사람의 역할은:

```text
코드 작성자
↓
AI 시스템 설계자
```

로 이동 중이다.

---

# 2. Claude Code와 Agentic System

특히 Claude ecosystem에서는:

- Skills
- MCP
- Hooks
- Subagents

같은 개념들이 등장하고 있다.

이것은 단순 채팅 AI가 아니라:

> “실제로 일하는 AI 운영 구조”

를 만들기 위한 흐름이다.

---

# 3. Claude Code의 핵심 구성요소

## (1) Skills

Skills는 에이전트의 전문화된 행동 패턴이다.

예시:

- 코드 리뷰
- 데이터 분석
- PPT 생성
- 투자 리서치
- M&A 분석

즉:

```text
LLM 자체 지능
+
업무 수행 방식
```

을 결합한 개념이다.

---

## (2) MCP (Model Context Protocol)

AI가 외부 시스템과 연결되는 인터페이스.

예시:

- Gmail
- Slack
- GitHub
- Database
- Obsidian

구조:

```text
LLM
↕
MCP
↕
External Systems
```

AI는 이제 단순 답변이 아니라 실제 행동(Action)을 수행한다.

---

## (3) Hooks

특정 이벤트 발생 시 자동 실행되는 구조.

예시:

- 메일 수신 시 자동 분석
- PR 생성 시 코드 리뷰
- 장애 발생 시 Slack 알림

구조:

```text
Event
→ AI Agent Trigger
→ Action
```

---

## (4) Subagents

작은 역할 기반 에이전트들.

예시:

- Research Agent
- Financial Agent
- Coding Agent
- Risk Agent
- Critic Agent

핵심은:

> 하나의 강력한 AI보다
> 여러 역할 AI의 협업 구조

이다.

---

# 4. Agent의 핵심 구조

현대 Agent는 보통 4가지 요소로 구성된다.

---

## (1) Brain

LLM 자체.

예시:

- Claude
- GPT
- Gemini

---

## (2) Memory

장기 기억 시스템.

예시:

- Obsidian
- Vector DB
- RAG
- Knowledge Graph

AI는 이제 지속적으로 context를 기억하며 일한다.

---

## (3) Tools / Action

실제 행동 시스템.

예시:

- Gmail
- Slack
- GitHub
- Browser
- Database

AI는 실제 업무를 수행한다.

---

## (4) Planner

작업 계획 생성기.

예시:

```text
데이터 수집
→ 분석
→ 리포트 생성
→ 슬랙 공유
```

---

# 5. Agentic Loop

에이전트의 핵심은 반복 루프다.

```text
Plan
→ Action
→ Observe
→ Reflect
→ Correct
→ Retry
```

즉 AI는:

- 계획하고
- 실행하고
- 결과를 확인하고
- 실패를 수정하고
- 다시 시도한다.

---

# 6. 왜 Reliability가 중요한가?

AI는 아직 자주 실패한다.

예시:

- Hallucination
- 잘못된 API 호출
- Context loss
- 무한 루프
- 잘못된 코드 수정

즉:

> “똑똑한 AI”와
> “안정적으로 일하는 AI”는 다르다.

그래서 중요한 것이:

# Reliability Engineering

이다.

---

# 7. Reliability Engineering

## (1) Harness Engineering

AI 실행 환경 통제.

예시:

- Sandbox
- Permission 제한
- Output Validation
- Retry 제한

핵심:

> AI를 믿는 것이 아니라,
> AI가 실수해도 안전한 시스템을 설계하는 것

---

## (2) Feedback Loop / Self Correction

AI가 스스로 수정하는 구조.

```text
실행
→ 검증
→ 수정
→ 재시도
```

예시:

- 테스트 실패 시 코드 재수정
- 데이터 품질 이상 시 재분석

---

## (3) Human in the Loop

중요 결정은 사람이 승인.

예시:

- 메일 발송 승인
- PR Merge 승인
- 투자 실행 승인

사람의 역할은:

```text
직접 실행자
↓
감독자 / 승인자
```

로 이동한다.

---

## (4) Critic Agent

AI를 검증하는 AI.

```text
Worker Agent
→ Critic Agent
→ Revised Output
```

특히:

- 금융
- 의료
- 법률
- 보안

같은 고신뢰 영역에서 중요하다.

---

# 8. Multi-Agent 시대

미래에는 하나의 AI보다:

# 역할 기반 Multi-Agent System

이 중요해진다.

예시:

```text
Research Agent
↓
Financial Agent
↓
Risk Agent
↓
Critic Agent
↓
Presentation Agent
```

핵심:

- 역할 분리
- 검증 가능성
- 병렬 처리
- 안정성 증가

---

# 9. AI Operating System 시대

AI는 점점 “운영체제(OS)”처럼 변하고 있다.

---

## (1) Retrieval-Centric

필요한 지식을 검색 기반으로 연결.

예시:

- Obsidian
- Notion
- Vector DB

AI 시대에는:

> 기억 자체보다
> 올바른 context retrieval이 중요하다.

---

## (2) Continuous Context

AI가:

- 과거 대화
- 프로젝트 상태
- 업무 기록

을 기억하며 이어서 작업한다.

---

## (3) Persistent Agent

AI가 항상 시스템 안에서 동작한다.

예시:

- 메일 감시 에이전트
- 장애 대응 에이전트
- 투자 분석 에이전트

즉:

```text
필요할 때 호출하는 AI
↓
항상 시스템 안에서 일하는 AI
```

---

# 10. 개발자의 역할 변화

과거:

```text
사람이 직접 코드 작성
```

현재:

```text
사람 + AI 협업
```

미래:

```text
사람은 시스템 설계
AI는 실제 구현과 실행
```

즉 개발자의 역할은:

- Prompt Engineer
→
- Workflow Architect
→
- Reliability Engineer
→
- AI OS Designer

로 진화하고 있다.

---

# 11. 앞으로 중요한 사람

앞으로 중요한 사람은:

> “AI를 잘 쓰는 사람”

보다

> “AI가 안정적으로 일하는 구조를 설계할 수 있는 사람”

이다.

핵심 역량:

- Context 설계
- Workflow 설계
- Reliability 설계
- Multi-Agent 구조 설계
- Human Approval 구조 설계
- Knowledge System 설계

---

# 12. 결론

AI 시대의 핵심은 단순 프롬프트가 아니다.

핵심은:

```text
좋은 모델
→
좋은 에이전트 구조
→
좋은 운영 시스템
```

이다.

앞으로 AI 산업의 경쟁력은:

- 더 큰 모델
보다
- 더 안정적인 Agentic System

이 될 가능성이 높다.

그리고 미래의 소프트웨어는:

```text
Code-centric
↓
Agent-centric
↓
Context-centric
```

구조로 이동하게 될 것이다.