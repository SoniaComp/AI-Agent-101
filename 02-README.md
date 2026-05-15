# AI M&A Investment Committee Simulation
## Agentic Workflow 기반 AI Healthcare M&A 실습 프로젝트

---

# 1. 프로젝트 개요

본 프로젝트는 Roche Diagnostics의 PathAI 인수 사례를 기반으로,
AI Agent들이 협업하여 M&A Investment Committee(IC) Memo를 생성하는
Agentic Workflow를 실습하는 것을 목표로 한다.

핵심 질문:

> "왜 Roche는 PathAI를 인수해야 하는가?"

기존 M&A workflow는:
- 수많은 문서 검토
- 반복 요약 작업
- 부서 간 정보 전달
- 느린 의사결정

등의 병목이 존재한다.

본 프로젝트는 이러한 workflow를
AI-native 방식으로 재구성하는 것을 목표로 한다.

---

# 2. 프로젝트 목표

## AI M&A Investment Committee

AI Agent 시스템이:

- 재무 분석
- 시장 분석
- 시너지 분석
- 리스크 분석

을 수행하고,

최종적으로:

> Investment Committee Memo

를 자동 생성한다.

---

# 3. AS-IS Workflow

## 기존 M&A Workflow

```text
시장 조사
→ 기업 분석
→ 재무 분석
→ 리스크 검토
→ 시너지 검토
→ PPT 작성
→ Investment Committee 보고
```

## 기존 Workflow의 문제점

### Human-driven Workflow

사람이 직접:
- 자료 읽기
- 핵심 요약
- 리스크 정리
- 시너지 분석
- 보고서 작성

을 수행한다.

## 주요 병목

| 문제 | 설명 |
|---|---|
| 문서량 과다 | 산업보고서, DD 문서, 재무자료 |
| 반복 작업 | 반복적인 요약 및 정리 |
| 정보 전달 지연 | 부서 간 협업 병목 |
| 느린 의사결정 | Deal velocity 감소 |
| 사람 의존성 | 담당자 역량 차이 발생 |

---

# 4. TO-BE Workflow

## AI-assisted M&A Workflow

```text
Document Ingestion
    ↓
Financial Agent
    ↓
Market Agent
    ↓
Synergy Agent
    ↓
Risk Agent
    ↓
IC Memo Agent
```

---

# 5. Agentic Workflow 핵심 개념

## 핵심 포인트

Agent들이 순차적으로 Context를 전달한다.

예시:

```text
Financial Agent 결과
    ↓
Market Agent 참고
    ↓
Synergy Agent 참고
    ↓
Risk Agent 참고
    ↓
IC Memo 생성
```

즉:

> "기업 조직의 전문 역할 구조를
AI Agent 구조로 치환"

하는 개념이다.

---

# 6. Agent 역할 정의

| Agent | 역할 |
|---|---|
| Financial Agent | 성장률, 수익성, 현금흐름 분석 |
| Market Agent | 시장 성장성 및 경쟁 분석 |
| Synergy Agent | Revenue/Cost Synergy 분석 |
| Risk Agent | 규제 및 기술 리스크 분석 |
| IC Memo Agent | 최종 투자 의견 생성 |

---

# 7. Confidence Score 개념

각 Agent는 결과와 함께
Confidence Score를 반환할 수 있다.

예시:

```json
{
  "financial_confidence": 0.91,
  "market_confidence": 0.84,
  "synergy_confidence": 0.76,
  "risk_confidence": 0.68
}
```

## 목적

기존 LLM은:
- 그럴듯한 답변 생성 가능
- 불확실성 표현 어려움

Agentic Workflow에서는:
- 신뢰도 표현 가능
- 불확실성 관리 가능
- Decision Support 강화 가능

---

# 8. 프로젝트 의의

## AS-IS

```text
Human-driven M&A Workflow
```

## TO-BE

```text
AI-Augmented Decision Workflow
```

---

# 핵심 메시지

이 프로젝트는 단순 문서 요약이 아니다.

핵심은:

> "기업의 의사결정 workflow 자체를
AI-native 방식으로 재구성하는 것"

이다.

---

# 9. 추천 시스템 구조

```text
기업보고서 / 산업보고서 / 재무자료
            ↓
      Python Orchestrator
            ↓
        Claude API
            ↓
      Multi-Agent Workflow
            ↓
      IC Memo Generation
```

---

# 10. 토큰 최소화 전략

## 권장 방식

- PDF 전체 입력 금지
- JSON 기반 데이터 사용
- Agent 역할 최소화
- 짧은 bullet 출력
- Python으로 계산 처리
- LLM은 narrative 생성 중심

---

# 11. Claude Brainstorming 기반 Agent 설계

본 프로젝트에서는 Claude의 brainstorming skill을 사용하여
각 Agent Prompt를 자동 생성하도록 구성할 수 있다.

즉:

- 사람이 직접 모든 prompt를 설계하지 않고
- Claude가 역할별 prompt를 생성
- 이후 Agent workflow에 연결

하는 방식이다.

---

# 12. 초기 Brainstorming Prompt

## 목적

Claude에게:
- Agent 역할 정의
- 입력 구조 설계
- 출력 포맷 설계
- JSON schema 설계
- Confidence Score 기준 설계

를 수행하게 한다.

---

# 13. Claude 초기 Prompt 예시

```text
You are designing an AI-native M&A Investment Committee workflow.

The workflow simulates Roche Diagnostics acquiring PathAI, an AI pathology startup.

Your task:
1. Design specialized AI agents for the M&A workflow
2. Define the role of each agent
3. Define:
   - required inputs
   - output format
   - JSON schema
   - confidence score logic
4. Minimize token usage
5. Keep outputs concise
6. Design the workflow so agents sequentially pass context to the next agent
7. Focus on:
   - Financial analysis
   - Market analysis
   - Synergy analysis
   - Risk analysis
   - Investment Committee memo generation

Output:
- Agent definitions
- Prompt templates
- JSON output schemas
- Recommended orchestration flow
```

---

# 14. 확장 가능 포인트

추후 다음 기능 확장 가능:

- PMI Agent
- Legal Agent
- Due Diligence Agent
- Competitive Intelligence Agent
- Deal Valuation Agent
- RAG 기반 문서 검색
- Multi-step reasoning
- Human-in-the-loop approval

---

# 15. 최종 프로젝트 메시지

본 프로젝트의 핵심은:

> "AI가 사람을 대체하는가?"

가 아니라,

> "AI가 기업 의사결정의 속도와 품질을 어떻게 향상시키는가?"

를 보여주는 것이다.

특히 M&A workflow는:
- 문서 중심
- 반복 작업 중심
- 협업 중심

이기 때문에,
Agentic Workflow의 효과를 설명하기에 매우 적합한 사례이다.
