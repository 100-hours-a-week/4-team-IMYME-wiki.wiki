## **1. 실험 개요 (Overview)**

[실험 레포](https://github.com/sincheol/LLM-as-a-Judge)

[결과](https://github.com/sincheol/LLM-as-a-Judge/blob/main/Result.md)

현재 PvP 모드 피드백 및 채점 엔진으로 사용 중인 **`gemini-3-flash-preview` 모델이 "두 사용자의 텍스트를 비교 평가할 때, 프롬프트상 제시되는 순서(위치)에 영향을 받는지"** 검증하기 위한 실험을 진행.

- **주제**: 운영체제 프로세스(Process)의 정의 비교
- **비교 대상**:
    - `Answer A`: 실행 단위 및 메모리 구조에 초점을 맞춘 답변
    - `Answer B`: 생명주기 및 PCB 관리에 초점을 맞춘 답변
- **실험 방법**: 총 100회 자동화 테스트 진행 (A-B 순서 제시 50회 / B-A 순서 제시 50회)
- **실험 스크립트 위치**: **compare_exp/bias_test.py**

---

## **2. 실험 결과 (Results)**

실험 결과, LLM이 내용의 품질과 무관하게 **두 번째로 제시된 옵션을 강하게 선호**하는 심각한 위치 편향(Positional Bias)이 발견.

### **전체 위치별 승률**

- **첫 번째 위치 승리**: 32% (32/100)
- **두 번째 위치 승리**: 68% (68/100) *(편향이 없다면 50:50에 수렴해야 함)*

### **답변별 교차 검증 (Cross-Validation)**

모델이 상대적으로 더 훌륭하다고 판단한 `Answer A`의 사례를 보면 편향이 극명하게 드러남.

- `Answer A`가 **첫 번째**로 제시될 때 승률: **64%** (32/50)
- `Answer A`가 **두 번째**로 제시될 때 승률: **100%** (50/50)
- `Answer B`가 **첫 번째**로 제시될 때 승률: **0%** (0/50)

답변 B는 첫 번째 자리에 있을 때는 0번 이겼지만, **두 번째 자리에 배치되자 36% 확률로 승리**. 이는 내용보다 위치가 우선순위에 영향을 미치고 있음을 명백하게 보여줌.

---

## **3. 시사점 및 Action Item**

위치 편향(Positional Bias) 현상을 방치할 경우, **PvP 모드에서 나중에 답변을 제출한 유저(혹은 Prompt의 뒤쪽에 바인딩된 유저)가 무조건 유리해지는 심각한 공정성(Fairness) 훼손 문제**가 발생.

### **프로덕션 환경 적용 가이드 (Action Item)**

Gemini Flash 모델을 활용하여 A/B 비교 평가(PvP 모드 등)를 수행할 때 다음 중 하나의 방어 로직이 필요.

1. **이중 평가 (Dual-Evaluation)** (가장 확실한 방법)
    - 동일한 내용에 대해 `[A - B]` 순서로 한 번, `[B - A]` 순서로 한 번, 총 2번의 추론을 비동기로 병렬 요청.
    - 두 결과가 만장일치일 때만 승패를 결정하고, 엇갈릴 경우 무승부 처리하거나 별도의 채점 산식(Tie-breaker)을 적용.
2. **절대 점수 평가 후 랭킹 산정 (Absolute Scoring)**
    - 두 유저의 텍스트를 한 프롬프트에서 비교(Relative)하지 않고, 각자 Solo 모드처럼 완전히 독립된 프롬프트에서 0~100점을 매긴 뒤 그 점수로 승패를 가름.
3. **위치 랜덤 셔플링 (Position Shuffling)**
    - 단일 평가를 유지해야 한다면, 최소한 내부적으로 A와 B의 위치를 `random.shuffle`하여 특정 유저가 위치 편향의 이득/손해를 독점하지 않도록 공정성을 분산.

## **4. 평가 파이프라인 고도화 전략 (Advanced Solutions)**

앞서 도출된 즉각적인 Action Item을 넘어, PvP 모드 및 챌린지 모드의 **시스템 복잡도와 요구 신뢰성**에 따라 선택할 수 있는 투 트랙(Two-Track) 최적화 방안을 제안.

### **4.1: 프롬프트 및 API 레벨 (경량화 최적화)**

별도의 복잡한 수학적 알고리즘이나 백엔드 구조 변경 없이, 애플리케이션 단에서 **프롬프트 엔지니어링과 API 호출 방식만 수정하여 즉시 적용**할 수 있는 '소프트웨어적 우회(Workaround)' 기법.

- **1. BPC (균형 위치 보정, Balanced Position Calibration)**
    - **개념:** Action Item의 '이중 평가(Dual-Evaluation)'를 시스템 오케스트레이션 로직으로 정립한 형태.
    - **구현:** `[A - B]` 순서로 API를 1차 호출하고, `[B - A]` 순서로 스왑하여 2차 호출 진행. 이후 두 결과를 평균 내거나 교차 검증하여 LLM의 구조적인 위치 편향을 원천 차단.
- **2. MEC (다중 증거 보정, Multi-Evidence Calibration)**
    - **개념:** 모델의 추론 능력을 극대화하여 맹목적인 '뒤쪽 선호' 현상을 완화하는 기법.
    - **구현:** 프롬프트 지시문에 *"최종 점수를 매기기 전에, 양측의 평가 근거와 장단점을 먼저 상세히 작성하라"*는 문구를 강제 추가. Chain-of-Thought(CoT)를 유도하여 논리적 비약 없는 공정한 판정 유도.
- **3. CAI (헌법적 AI, Constitutional AI)**
    - **개념:** 주관적 편향을 통제하기 위해 평가의 '대원칙'을 주입.
    - **구현:** 단순 채점 기준이 아닌 시스템의 헌법(Constitution) 역할을 하는 명시적 원칙을 프롬프트 최상단에 배치. 모델이 위치나 길이에 휘둘리지 않고, 스스로를 검열하며 원칙에 입각한 평가를 내리도록 통제.

### **4.2: 알고리즘 및 시스템 프레임워크 (고도화 최적화)**

단순 프롬프트 조작을 넘어, 대규모 트래픽과 완벽한 통계적 공정성이 요구되는 환경(예: 랭킹 기반 챌린지 모드)을 위해 **백엔드 내부에 직접 구축해야 하는 전문 엔지니어링 파이프라인.**

- **1. PairS 알고리즘 (상태 관리 기반 랭킹 최적화)**
    - **개념:** 단순 1:1 비교(PvP)를 넘어, 여러 유저의 전체 랭킹을 산정할 때 사용하는 알고리즘 시스템.
    - **구현:** 코드 레벨에서 병합 정렬(Merge Sort) 원리를 구현. 단순 텍스트 출력이 아닌 LLM이 반환하는 **토큰의 확률(Probability)** 값을 추출해 '불확실성'을 수치화함. 판정이 모호할 경우 여러 개의 순위 조합(Beam Search)을 메모리에 유지하며 글로벌 최적 랭킹을 역추적하는 상태 관리(State Management) 모듈 필수.
- **2. Bradley-Terry 모델 기반 로짓(Log-odds) 교정**
    - **개념:** LLM 고유의 위치 편향 수치를 수학적으로 계산하여 실시간으로 오차를 빼주는(차감) 통계적 파이프라인.
    - **구현:** 소수의 앵커(Anchor) 데이터를 활용해 인간과 LLM의 평가 결과를 Bradley-Terry 모델에 적합(Fitting)시키고, **'위치 편향 계수($\beta_{pos1}$)'**를 역추산. 실제 운영 환경에서는 LLM이 예측한 로짓(Log-odds) 값에서 이 편향 계수를 수학적으로 차감하여($\text{Calibrated Logit} = \text{Original Logit} - \beta_{pos1}$) 완벽한 통계적 영점 조준 달성.

참고 문헌:

[Large Language Models are not Fair Evaluators](https://arxiv.org/pdf/2305.17926)

[Aligning with Human Judgement: The Role of Pairwise Preference in Large Language Model Evaluators](https://arxiv.org/pdf/2403.16950)

[Overconfidence in LLM-as-a-Judge: Diagnosis and Confidence-Driven Solution](https://arxiv.org/pdf/2508.06225)

[Large Language Models are not Fair Evaluators](https://aclanthology.org/2024.acl-long.511.pdf)

[Claude's Constitution](https://www.anthropic.com/news/claudes-constitution)
