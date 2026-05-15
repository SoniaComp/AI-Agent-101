# Gmail + Slack 기반 AI Mail Assistant 실습 가이드
## Agentic Workflow 기반 메일 자동화 Slack Bot 구축

---

# 1. 프로젝트 개요

본 프로젝트는:

- Gmail 연동
- Slack 연동
- LLM 기반 메일 분석
- AI 답변 생성
- Human Approval
- 실제 메일 발송

까지 포함하는
AI-native Mail Assistant를 구축하는 실습이다.

핵심 목표:

> "메일 업무 workflow를 AI Agent 기반으로 자동화"

하는 것이다.

---

# 2. 실습 목표

## 주요 기능

### Gmail → Slack 알림

새 메일이 도착하면:
- Gmail webhook 수신
- Slack 알림 전송
- 메일 요약 생성

---

### AI Reply Suggestion

LLM이:
- 메일 목적 분석
- 답장 초안 생성
- Tone 조절
- 일정 조율 문구 생성

수행.

---

### Human-in-the-loop Approval

사용자는 Slack에서:
- 답장 확인
- 수정 요청
- 발송 승인

가능.

---

### 실제 메일 발송

승인 완료 시:
- Gmail API 사용
- 실제 메일 자동 발송

---

# 3. 실습 시나리오

## 실습 1 — 일정 조율

예시:

```text
안녕하세요.
다음주 미팅 가능 시간을 알려주세요.
```

AI 수행:
- 메일 목적 분석
- 일정 조율 답변 생성
- Slack approval 요청
- Gmail 발송

---

## 실습 2 — 피드백 루프

예시:

```text
지난번 자료 검토 부탁드립니다.
```

AI 수행:
- 문맥 분석
- 정중한 피드백 답변 생성
- Slack approval 요청
- 수정 반영
- Gmail 발송

---

## 실습 3 — 진행상황 공유

실습 2 이후:

```text
현재 진행상황 공유드립니다.
```

AI 수행:
- 이전 thread context 활용
- 상태 요약 생성
- 진행상황 메일 초안 생성

---

# 4. 전체 시스템 구조

```text
Gmail API
    ↓
Mail Receiver
    ↓
LLM Mail Agent
    ↓
Slack Bot
    ↓
Human Approval
    ↓
Gmail Sender
```

---

# 5. AS-IS Workflow

## 기존 메일 업무

사람이:
- 메일 읽기
- 요약
- 답장 작성
- 일정 확인
- 톤 조절
- 반복 커뮤니케이션

수행.

---

## 문제점

| 문제 | 설명 |
|---|---|
| 반복 업무 | 비슷한 답장 반복 |
| Context switching | 메일 ↔ Slack ↔ 캘린더 |
| 응답 지연 | 확인 및 작성 시간 |
| 톤 관리 | 커뮤니케이션 피로 |
| Follow-up 누락 | 피드백 loop 누락 가능 |

---

# 6. TO-BE Workflow

## AI-native Communication Workflow

```text
메일 수신
    ↓
AI 분석
    ↓
답장 초안 생성
    ↓
Slack approval
    ↓
실제 발송
```

---

# 핵심 효과

| 항목 | 효과 |
|---|---|
| Response Time | 감소 |
| 반복 작업 | 자동화 |
| 커뮤니케이션 품질 | 향상 |
| Follow-up 관리 | 자동화 |
| 업무 Context 유지 | 강화 |

---

# 7. 토큰 최소화 전략

## 권장 방식

- 메일 전문 전체 입력 금지
- 최근 thread 일부만 사용
- JSON 기반 상태 관리
- 짧은 답장 생성
- Context window 제한
