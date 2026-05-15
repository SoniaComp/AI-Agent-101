# LLM은 어떻게 동작하는가?

## Tokenization → Context → Attention → Reasoning → Agentic Workflow

---

# 왜 이 구조를 이해해야 하는가?

LLM을 단순히 "질문하면 대답하는 AI"로만 보면,
실제 운영 환경에서 왜 성능 차이가 나는지 이해하기 어렵다.

하지만 내부 동작 구조를 이해하면:

* 왜 context 품질이 중요한지
* 왜 RAG/Retrieval이 필요한지
* 왜 Agent 구조가 등장했는지
* 왜 MCP/Tool 연결이 중요한지
* 왜 Memory 구조를 분리해야 하는지
* 왜 Prompt Engineering만으로 한계가 있는지

를 이해할 수 있게 된다.

결국 현대 AI 시스템의 핵심은:

```text
LLM 자체
+
Context Engineering
+
Tool System
+
Memory
+
Feedback Loop
```

의 조합이다.

---

# 전체 흐름

```text
User Request
   ↓
Tokenization
   ↓
Embedding
   ↓
Context Construction
   ↓
Attention
   ↓
Inference / Reasoning
   ↓
Tool / Retrieval / Memory 사용 여부 판단
   ↓
Planning & Agent Loop
   ↓
Response Generation
```

---

# 1. Tokenization

## 요청을 토큰으로 분해한다

사용자가 입력:

```text
스테비아 유전체 분석 순서를 알려줘
```

LLM은 문장을 그대로 읽는 것이 아니다.

내부적으로는 작은 단위인 token으로 분해한다.

예시:

```text
[스테, 비아, 유전체, 분석, 순서, 를, 알려, 줘]
```

토큰은:

* 단어 전체일 수도 있고
* 단어 일부일 수도 있고
* 문자 조각일 수도 있다

LLM 입장에서는 결국:

```text
Token ID 배열
```

을 입력받는 것이다.

---

# 2. Embedding

## 토큰을 숫자 벡터로 변환한다

각 토큰은 고차원 벡터로 변환된다.

예시:

```text
"유전체" → [0.12, -0.45, 0.88, ...]
"분석"   → [0.31, 0.02, -0.17, ...]
```

이 벡터에는:

* 의미
* 문맥
* 자주 함께 등장하는 패턴
* 개념적 관계

등이 압축되어 있다.

이 단계에서 모델은:

```text
문자열 → 의미 공간
```

으로 변환한다.

---

# 3. 관련 정보를 찾는 두 가지 방식

LLM이 "관련 정보"를 사용하는 방식은 크게 두 가지다.

---

## A. 모델 내부 지식

모델은 사전 학습 과정에서 대규모 데이터를 학습했다.

따라서:

```text
유전체 분석
```

이라는 단어를 보면 내부적으로:

```text
PacBio
Illumina
Hi-C
assembly
annotation
BUSCO
QUAST
```

같은 개념들이 활성화된다.

중요한 점:

이것은 데이터베이스 검색처럼
"어딘가에서 문서를 꺼내오는 것"이 아니다.

정확히는:

```text
신경망 내부의 확률적 패턴이 활성화되는 것
```

에 가깝다.

---

## B. 외부 검색 (RAG / Retrieval)

Agent 환경에서는 실제로 외부 정보를 검색한다.

예시:

```text
사용자 질문
↓
관련 문서 검색
↓
검색 결과를 context에 삽입
↓
LLM이 해당 정보를 기반으로 추론
```

이 구조를:

```text
RAG
(Retrieval-Augmented Generation)
```

이라고 부른다.

즉:

```text
LLM = 추론 엔진
RAG = 외부 기억 장치
```

라고 볼 수 있다.

---

# 4. Context Construction

## 작업 공간 만들기

LLM은:

* 시스템 프롬프트
* 개발자 지시문
* 사용자 메모리
* 검색 결과
* 현재 대화
* Tool 결과

등을 하나의 긴 입력으로 합친다.

예시:

```text
[System]
너는 도움이 되는 assistant다.

[Developer]
답변은 한국어로 해라.

[Memory]
사용자는 스테비아 유전체 분석을 진행 중이다.

[Retrieved Docs]
PacBio HiFi assembly에는 Hifiasm을 사용할 수 있다.

[User]
전장유전체 분석 순서를 설명해줘.
```

이 전체를:

```text
Context Window
```

라고 부른다.

핵심 개념:

> LLM은 Context 안에 있는 것만 직접적으로 사용할 수 있다.

즉:

* 문서가 있어도 context에 안 들어오면 모른다
* 검색이 실패하면 추론 품질이 떨어진다
* context가 너무 길면 attention 효율이 떨어진다

---

# 5. Attention

## 어떤 정보가 중요한지 연결한다

Transformer의 핵심 메커니즘은:

```text
Attention
```

이다.

쉽게 말하면:

```text
현재 토큰이
어떤 이전 토큰과 관련이 깊은가?
```

를 계산한다.

예시:

```text
PacBio 데이터를 Hifiasm으로 assembly하고,
Illumina로 polishing한다.
```

여기서 "polishing"을 처리할 때:

모델은:

```text
Illumina
assembly
error correction
PacBio
```

등과 강하게 연결한다.

즉 attention은:

```text
문맥 내 관계 그래프를 동적으로 계산하는 과정
```

이라고 볼 수 있다.

---

# 6. Inference

## 추론은 다음 토큰 예측의 연쇄다

LLM의 기본 동작은:

```text
지금까지의 context를 보고
다음 token 확률을 계산하는 것
```

이다.

예시:

```text
전장유전체 분석 순서는 먼저
```

다음 후보:

```text
샘플
QC
PacBio
Illumina
데이터
```

이 중 가장 적절한 token을 선택한다.

그리고 다시:

```text
먼저 → 샘플 → QC → 를 → 수행하고
```

식으로 반복된다.

---

# 그런데 왜 "생각하는 것처럼" 보이는가?

대규모 학습을 통해:

* 논리 패턴
* 비교 패턴
* 코드 패턴
* 계획 수립 패턴
* 수학 패턴
* 설명 패턴

이 내부적으로 형성되었기 때문이다.

즉:

```text
복잡한 reasoning도
결국 token prediction의 고차원 패턴
```

이라고 볼 수 있다.

---

# 7. Agentic Workflow

## 이제 LLM은 행동까지 한다

기본 LLM:

```text
입력 → 출력
```

Agent:

```text
입력
↓
계획 수립
↓
도구 사용
↓
결과 관찰
↓
반성/검증
↓
다음 행동
↓
최종 응답
```

---

# Agent Loop

대표 구조:

```text
Plan → Act → Observe → Reflect → Repeat
```

예시:

```text
내 프로젝트 코드에서 API 에러 찾아줘
```

Agent는:

```text
1. 파일 구조 확인
2. 로그 검색
3. API route 읽기
4. DB 연결 확인
5. 원인 추론
6. 수정안 작성
7. 테스트 실행
```

같은 흐름으로 동작한다.

---

# 8. Tool Use

## LLM은 눈과 손이 필요하다

LLM 자체는:

```text
생각만 가능
```

하다.

실제 행동은 Tool이 담당한다.

예시:

* 파일 읽기
* 웹 검색
* DB 조회
* Slack 전송
* Gmail 발송
* 터미널 실행
* 코드 수정
* 캘린더 조회

즉:

```text
LLM = Brain
Tools = Eyes + Hands
```

---

# 9. Memory 구조

Memory는 크게 두 가지다.

---

## Short-term Memory

현재 context 내부 메모리.

예시:

* 현재 대화
* 방금 검색한 내용
* 현재 열려 있는 코드
* 최근 tool 결과

---

## Long-term Memory

외부 저장소 기반 메모리.

예시:

* Vector DB
* Obsidian
* 사용자 설정
* 프로젝트 구조
* 이전 대화
* 업무 문서

---

# 10. 왜 RAG/MCP/Obsidian 구조가 중요한가?

LLM 자체는:

```text
Context 안에 없는 정보는 사용할 수 없다.
```

따라서:

* 필요한 정보를 잘 검색하고
* 적절히 압축하고
* 필요한 순간 context에 삽입하는 구조

가 매우 중요하다.

이게 현대 AI OS의 핵심이다.

---

# 11. Reliability

## 왜 Agent는 불안정한가?

LLM은 확률 기반 시스템이다.

따라서:

* hallucination
* context 누락
* reasoning drift
* tool misuse
* recursive error

등이 발생한다.

그래서 Agent 환경에서는:

```text
Harness Engineering
Feedback Loop
Self Correction
Human in the Loop
Critic Agent
Validation Layer
```

같은 안정화 구조가 필요하다.

---

# 12. Multi-Agent 구조

복잡한 작업에서는 역할 분리가 발생한다.

예시:

```text
Planner Agent
↓
Research Agent
↓
Coding Agent
↓
Critic Agent
↓
Report Agent
```

즉:

```text
사람 조직 구조처럼 AI도 역할 분화
```

가 일어난다.

---

# 13. Context Engineering 시대

초기에는:

```text
Prompt Engineering
```

이 중요했다.

하지만 Agent 시대에는:

```text
어떤 context를
어떤 시점에
어떻게 구성할 것인가
```

가 더 중요해지고 있다.

즉:

```text
Prompt Engineering
→ Context Engineering
→ AI OS Design
```

으로 발전 중이다.

---

# 14. 현대 AI 시스템의 핵심 구조

현대 AI 시스템은 사실상:

```text
LLM + Retrieval + Memory + Tools + Workflow Engine
```

의 조합이다.

대표 예시:

* Claude Code
* Cursor
* Windsurf
* OpenAI Agent
* LangGraph
* CrewAI
* AutoGen
* MCP 기반 시스템

---

# 15. 실제 운영 최적화 포인트

---

## 1. Context는 작고 정확하게

나쁜 예:

```text
문서 500페이지 전체 삽입
```

좋은 예:

```text
질문과 관련된 부분만 검색
```

---

## 2. 역할을 명확히 정의

```text
너는 데이터 플랫폼 아키텍트다.
```

---

## 3. 목표를 명확히 정의

```text
운영 가능한 구조를 설계하는 것이 목표다.
```

---

## 4. 출력 포맷 정의

```text
원인 / 해결책 / 명령어 / 주의사항 순서
```

---

## 5. Tool Chain 최적화

* 검색
* 파일 접근
* 코드 수정
* DB 조회
* 로그 분석
* Slack/Gmail

등을 연결할수록 Agent 능력이 증가한다.

---

# 16. 핵심 요약

LLM은:

```text
입력을 token으로 변환하고,
context 내부 정보를 attention으로 연결하며,
다음 token을 반복적으로 예측하면서 응답을 생성한다.
```

Agent 환경에서는 여기에:

```text
검색
메모리
도구
계획
피드백 루프
```

가 추가된다.

결국 핵심은:

```text
LLM 성능
=
모델 자체 능력
×
Context 품질
×
Tool 설계
×
Memory 구조
×
Feedback Loop
```

이다.

---

# 마지막 한 줄

```text
좋은 AI 시스템은
좋은 모델 하나가 아니라,
좋은 Context 흐름과 운영 구조에서 나온다.
```
