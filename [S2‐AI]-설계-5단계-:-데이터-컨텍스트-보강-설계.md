## 1. 개요 및 설계 전략 (Why & Strategy)

본 서비스는 CS 지식의 정확한 평가와 피드백을 제공해야 하므로, LLM의 일반적인 지식에 의존하는 대신 **통제된 '정답지(Golden Reference)'**를 기반으로 한 RAG 시스템을 구축.

특히, 정적인 지식 베이스의 한계를 극복하기 위해 **'자가 진화형(Self-Evolving) RAG 파이프라인'**을 도입 예정. 매일 수집되는 고품질의 사용자 답변과 피드백 데이터를 활용하여, RAG를 통해 기존 정답지를 검색하고 내용을 통합(Synthesis)하여 지속적으로 정답지의 품질을 고도화 할 것임.

---

## 2. 전체 데이터 흐름도 (Architecture)

### A. 실시간 서비스 파이프라인 (Real-time Grading)

사용자의 답변을 평가하기 위해 정답지를 검색하여 LLM에 제공하는 흐름.

<img width="1000" height="250" alt="Untitled diagram-2026-01-13-122046" src="https://github.com/user-attachments/assets/c35e2cc1-81a4-4b31-beea-1a7d39eea4e1" />


### B. 정답지 자가 진화 파이프라인 (Offline Batch Update)

**핵심 설계:** 00시에 배치 작업으로 새로운 정보를 기존 정답지와 통합하여 업데이트하는 흐름.
<img width="500" height="700" alt="Untitled diagram-2026-01-14-000032" src="https://github.com/user-attachments/assets/889ac340-4f85-4ea8-890a-69834ae7f520" />

---

## 3. 상세 설계 과제 및 구현 내용

### A. 텍스트/LLM 서비스: 자가 진화형 RAG (Self-Evolving RAG)

- **목표:** DB에 저장되어있는 CS 지식은 고정되어있는것이 아니라, 사용자들이 쉽게 설명한 우수 사례(Analogy), 추가되는 최근 기술들을 통해 업데이트됨.
- **구현 로직:**
    1. **Retrieve (업데이트 대상 식별):** 새로 수집된 텍스트(예: "데드락은 사거리 교차로와 같다")를 쿼리로 하여 Vector DB를 검색, 가장 유사한 기존 정답지(Topic: Deadlock)를 찾는다.
    2. **Synthesize (지식 통합):** LLM에게 `[기존 정답] + [새로운 훌륭한 비유]`를 프롬프트로 제공하고, "기존의 정확성을 유지하되, 이 비유를 포함하여 더 이해하기 쉬운 설명으로 재작성하라"고 지시한다.
    3. **Evaluate (안전장치):** **'LLM Critic(비평가 모델)'**을 두어, 새로 생성된 정답지가 기술적으로 왜곡되지 않았는지(Data Poisoning 방지) 검증 후 DB에 반영한다.

---

## 4. 사용 데이터 소스 및 선택 이유

데이터 소스 | 유형 | 선택 이유 및 역할
-- | -- | --
AI 생성(HITL로 검수) / 기술 문서 | Static (정적) | [Baseline] 서비스 초기 구축 시 정답지의 뼈대(Ground Truth) 역할. 신뢰성 보장.
User High-Score Answers | Dynamic (동적) | [Enhancement] 실제 학습자들이 이해하기 쉬워하는 표현, 참신한 비유 등을 정답지에 반영하여 콘텐츠를 풍부하게 함.

## 5. 검색·임베딩 구현 및 문서 통합

- **임베딩 모델:** `qwen3-embedding-0.6b`
    - 가벼운 모델들과 비교해 다국어 처리 능력 우수([MTEB](https://huggingface.co/spaces/mteb/leaderboard)).
- **검색 알고리즘:** **Hybrid Search (Semantic + Keyword)**
    - CS 용어(Keyword)의 정확성과 문맥(Semantic)의 유사성을 결합하여, 업데이트할 정답지 타겟을 정확히 식별.
- **통합 방법 (Prompt Engineering):**
    - **Update Prompt 예시:**Plaintext
        
        ```python
        prompt = 
        '''
        당신은 CS 지식 편집자입니다.
        [기존 정답]: {original_ref}
        [새로운 정보]: {new_insight}
        
        지시: 기존 정답의 기술적 정확성을 유지하면서, 새로운 정보의 직관적인 예시를 통합하여 '개정된 정답'을 작성하세요. JSON 포맷으로 출력하세요.
        '''
        ```
        

---

## 6. 기대 효과 및 검증 계획

### **도입 전후 예상 효과**

1. **지식의 최신성 및 풍부함:** 정적인 교과서 내용을 넘어, 집단 지성(User Data)이 반영된 **'살아있는 정답지'** 구축 가능.
2. **유지보수 비용 절감:** 관리자가 일일이 정답지를 수정하지 않아도, 시스템이 자동으로 콘텐츠를 개선함 (Automation).
3. **피드백 품질 향상:** 더 풍부해진 정답지를 기반으로 채점하므로, Solo 모드 사용자의 학습 만족도 증가.

### **검증 계획**

1. **Golden Set 평가 (RAGAS):** 업데이트된 정답지가 기존 정답지보다 '정보 밀도'와 '이해 용이성'이 높은지 LLM 기반 지표로 평가.
2. **Regression Test (회귀 테스트):** 업데이트 후 과거의 정답 데이터를 다시 채점했을 때 점수가 급격히 변동하지 않는지(일관성) 확인.
3. **Critic Log 모니터링:** LLM Critic이 "업데이트 거부" 판정을 내린 비율을 모니터링하여, 수집되는 사용자 데이터의 품질 관리.