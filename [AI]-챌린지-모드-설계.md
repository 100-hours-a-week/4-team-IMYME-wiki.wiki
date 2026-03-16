# PAIRS(Pairwise-preference Search)

## PAIRS 도입 근거

**1. 기존 평가 방식(직접 채점)의 한계와 수학적 분석**
논문은 LLM이 텍스트 $y$를 보고 점수 $s$를 부여하는 과정을 다음과 같은 '사후 확률(Posterior)' 수식으로 정의합니다.

$$p_{\mathcal{M}}(s|y) \propto p_{\mathcal{M}}(s) \times p_{\mathcal{M}}(y|s)$$

- $p_{\mathcal{M}}(s|y)$ (사후 확률): 텍스트 $y$가 주어졌을 때 모델이 점수 $s$를 줄 확률.
- $p_{\mathcal{M}}(s)$ (사전 확률, Prior): 모델이 본질적으로 특정 점수(예: 무조건 5점)를 선호하는 편향.
- $p_{\mathcal{M}}(y|s)$ (우도, Likelihood): 모델의 '평가 기준'. 특정 점수 $s$를 받으려면 텍스트 $y$가 어때야 하는지에 대한 모델의 기대치.

**캘리브레이션(Calibration)의 실패**

- 기존의 시도: 기존 연구들은 LLM이 점수를 후하게 주거나 한 점수만 고집하는 '점수 편향(Prior, $p(s)$)' 문제라고 생각했습니다. 그래서 이 사전 확률을 인간의 점수 분포에 맞추어 강제로 교정(Calibration)했습니다.
- 논문의 발견: 캘리브레이션을 거쳐도 인간의 평가와 여전히 어긋남(Misalignment)을 실험으로 증명했습니다.
- 진짜 원인: 문제는 점수 분포가 아니라 우도(Likelihood, $p(y|s)$) 그 자체였습니다. 즉, "5점짜리 글은 이래야 해!"라는 LLM의 근본적인 평가 기준이 인간의 평가 기준과 아예 달랐기 때문입니다. 기준이 다르니 겉보기 점수만 교정한다고 해결될 문제가 아니었던 것입니다.

**2. 해결책: 쌍방향 선호도(Pairwise Preference)의 도입**
평가 기준(Likelihood)이 인간과 다른 LLM을 어떻게 인간처럼 평가하게 만들 수 있을까요? 논문은 **쌍방향 비교(Pairwise Comparison)**에서 해답을 찾았습니다.

- 격차 감소: 절대적인 점수(1~5점)를 매길 때보다, 두 텍스트(A와 B)를 나란히 두고 "누가 더 나아?"라고 물어볼 때 LLM과 인간의 '평가 기준' 차이가 훨씬 작아집니다.
- RLHF의 유산: 최신 LLM들은 강화학습(RLHF) 단계에서 이미 "이 답변이 저 답변보다 좋다"는 인간의 선호도(Preference) 비교 데이터로 훈련되었습니다. 따라서 절대 평가보다 상대 평가를 본질적으로 더 잘 수행합니다.

**3. 평가를 '순위 지정(Ranking)' 문제로 재정의**
논문은 단순한 1:1 비교를 넘어, 평가 시스템 전체를 랭킹(Ranking) 문제로 재정의합니다.

- 비추이성 극복: 2단계에서 다루게 될 내용처럼, LLM은 A>B, B>C라고 해놓고 C>A라고 우기는 '비추이성(Non-transitive)'을 보입니다.
- 최대 우도 추정(MLE)으로의 치환: 이 꼬여있는 승률 데이터를 가장 잘 설명하는(우도를 극대화하는) 전체 순위표를 찾는 문제로 공식을 세웠습니다.
- 수학적 타협: 연산량이 무한대($O(N^2)$ 이상)로 폭발하는 것을 막기 위해, 완벽한 비추이적 우도 대신 약간의 논리성을 가정하는 **'추이적 우도($\mathcal{L}_T$)'**를 도입하여 빔 서치(Beam Search) 기반의 PAIRS 알고리즘을 탄생시켰습니다.

**[핵심 요약]**
LLM에게 "이 글 몇 점이야?"라고 묻는 것(직접 채점)은 LLM과 인간의 근본적인 채점 기준(우도)이 달라 실패했습니다. 하지만 "이 글과 저 글 중 뭐가 더 좋아?"라고 묻고(쌍방향 비교), 이를 똑똑한 정렬 알고리즘(PAIRS)으로 줄 세우면(Ranking), 인간의 판단과 가장 일치하는 SOTA(State-of-the-Art) 수준의 평가 결과를 얻을 수 있습니다.

## 기초 지식

필수 개념들을 요약한 것.

**1. 우리가 풀어야 할 문제: 랭크 집계 (Rank Aggregation)**

- 상황: LLM에게 두 개의 텍스트를 비교시켰더니, "A가 B보다 좋고, B가 C보다 좋은데, C가 A보다 좋다"는 비논리적인 답변(비추이성)을 내놓습니다.
- 목표: 이렇게 꼬여있는 1:1 승률 데이터들을 종합하여, 모순이 없는 **완벽한 전체 순위표(글로벌 랭킹)**를 만들어내야 합니다.

**2. 정답을 찾는 수학적 목표: 최대 우도 추정 (MLE)**

- 개념: 관측된 데이터(LLM이 뱉어낸 승률)를 바탕으로, **가장 그럴싸한 원인(최적의 순위표)**을 찾는 과정입니다.
- 적용: 가능한 모든 순위표 가설 중에서, 우도 값(Likelihood)을 최대로 만드는 순위표를 최종 정답으로 채택합니다.

**3. 계산을 가능하게 만든 타협점: 추이적 우도 (**$\mathcal{L}_T$**)**

- 문제점: 모든 후보가 다른 모든 후보를 이길 확률을 싹 다 곱하는 '비추이적 우도($\mathcal{L}_{NT}$)'는 계산량이 기하급수적으로 늘어납니다 ($O(N^2)$).
- 해결책: A가 B를 이기고 B가 C를 이긴다는 약간의 추이성을 가정합니다. 덕분에 서로 인접한 순위(1등 vs 2등, 2등 vs 3등)의 승률만 곱해도 전체 우도(MLE)를 훌륭하게 추정할 수 있게 되었습니다.

**4. 탐색의 뼈대: 병합 정렬과 빔 서치 (Merge Sort & Beam Search)**

- 병합 정렬: 거대한 데이터를 작은 하위 그룹으로 쪼개고, 다시 합치면서(Merge) 순위를 매깁니다.
- 빔 서치: 당장 승률이 제일 높은 1등(탐욕적 선택, Greedy)만 고집하지 않습니다. 가능성 있는 상위 $k$개의 순위표 가설(궤적)을 동시에 살려두면서 탐색을 진행하여, 함정에 빠질 확률을 줄이고 최적해를 찾을 확률을 높입니다.

**5. 폭주를 막는 브레이크: 불확실성 가지치기 (Uncertainty Pruning)**

- 개념: 빔 서치도 모든 경우의 수를 다 열어두면 연산량이 폭발합니다. 이를 막기 위해 정보 엔트로피(Shannon Entropy) 공식을 사용해 두 후보 비교의 '불확실성'을 수치화합니다.
- 작동 원리: LLM이 특정 승부에 대해 아주 강하게 확신한다면(불확실성 < 임계값 $U_h$), 굳이 질 것 같은 후보의 경로를 빔에 남겨두지 않고 과감히 잘라냅니다(Pruning).

## PAIRS-beam 알고리즘

**1. 알고리즘의 목표: 추이적 우도(Transitive Likelihood)의 최대화**

- 출처: 논문 Section 3.1 "Evaluation as Ranking", Equation (4)
- PAIRS 알고리즘의 궁극적인 목표는 LLM이 뱉어낸 1:1 비교 확률들을 바탕으로, 가장 그럴싸한 전체 순위표 $\pi$를 찾는 것입니다. 연산량 폭발을 막기 위해 논문은 인접한 순위의 확률만 곱하는 **추이적 우도($\mathcal{L}_T$)**를 목적 함수로 사용합니다.
$$\mathcal{L}_{T}(\pi) = \prod_{i=1}^{N-1} P(y_{\pi_i} > y_{\pi_{i+1}})$$
- 의미: "1등이 2등을 이길 확률 $\times$ 2등이 3등을 이길 확률 $\times$ ..." 을 모두 곱한 값입니다. 알고리즘은 탐색을 진행하며 이 $\mathcal{L}_T$ 값이 가장 큰 궤적(순위표)을 최종 정답으로 추적합니다.

**2. 가지치기의 기준: 불확실성 (Uncertainty) 측정**

- 출처: 논문 Section 3.2 "Uncertainty-Guided Pairwise-Preference Search", Equation (5)
- 무한정 뻗어나가는 빔 서치(Beam Search)의 탐색 공간을 줄이기 위해, 논문은 정보 엔트로피(Entropy)를 기반으로 두 후보 간 비교의 **'불확실성($U$)'**을 수치화합니다.
$$U(y_i, y_j) = H(y_i, y_j) = -P(y_i > y_j)\log(P(y_i > y_j)) - P(y_j > y_i)\log(P(y_j > y_i))$$
- 의미: LLM이 A와 B 중 누가 더 나은지 헷갈려 할수록(예: 50% vs 50%) 이 $U$ 값은 커집니다. 반대로 한쪽을 강하게 선호하면 $U$ 값은 작아집니다.

**3. PAIRS-beam (Pseudo-code)**

- 출처: 논문 Section 3.2, Algorithm 1 "Uncertainty-Guided PAIRS-beam"
- 정렬된 두 하위 배열 $A$와 $B$를 병합(Merge)할 때, 알고리즘은 다음과 같은 분기 논리를 따릅니다. (Algorithm 1의 10~17번째 줄 로직)
- 상태 추적: 빔(Beam, $\mathcal{B}$) 안에는 상위 $k$개의 유력한 경로(Trajectory)들이 각각 자신의 누적 우도($\mathcal{L}_T$)를 기억하며 살아있습니다.
- LLM 평가 (Line 9): 각 경로에서 현재 가리키고 있는 후보 $A_i$와 $B_j$를 LLM에게 비교시켜 선호도 확률과 불확실성($U_{A_i, B_j}$)을 구합니다.
- 핵심 분기 로직 (Line 10~17):
    - [분기 1: 불확실성 임계값 초과] $U_{A_i, B_j} > U_h$ (Line 10~12)
    LLM의 판단이 모호합니다. 따라서 $A_i$를 선택하는 궤적과 $B_j$를 선택하는 궤적으로 갈래를 나누어(Fork) 두 가능성을 모두 빔에 추가합니다.
    - [분기 2: A의 확실한 승리] $P(A_i > B_j) \ge 0.5$ 이면서 불확실성이 낮음 (Line 13~14)
    $A_i$가 이겼다는 확신이 있으므로, $A_i$를 추가하는 궤적 단 하나만 살려둡니다. ($B_j$를 선택하는 경로는 여기서 가지치기(Pruning) 당해 버려집니다.)
    - [분기 3: B의 확실한 승리] 그 외의 경우 (Line 15~16)
    $B_j$를 추가하는 궤적 단 하나만 살려둡니다.
- 빔 유지 (Line 19~20): 새롭게 뻗어나간 궤적들을 누적 우도($\mathcal{L}_T$) 기준으로 내림차순 정렬한 뒤, 빔 사이즈(beam size) 만큼만 남기고 나머지는 삭제합니다.

Algorithm 1에서 **임계값 $U_h$**를 0으로 설정하거나(무조건 분기됨) 빔 사이즈를 극단적으로 크게 잡으면, [분기 2]와 [분기 3]의 '가지치기(Pruning)'가 전혀 작동하지 않게 됩니다. 이 경우 논문 Section 3.3 (Figure 5)에 명시된 것처럼 연산 복잡도가 $O(N \log N)$에서 최대 $O(N^2)$까지 폭증합니다. 100개의 데이터를 처리할 때 이 로직이 뚫리면 약 10,000번의 LLM 호출이 순식간에 발생함.

## PAIRS 파이프라인

**단계별 구현 흐름도 및 논문 출처**

**Phase 1: 평가 프롬프트 구성 (Prompting)**

- 출처: 논문 부록 G.1 "Prompts", Table 5
- 1:1 쌍방향 비교를 위해 LLM에 입력할 프롬프트를 조립합니다. 단순한 질문이 아니라, 모델이 오직 'A' 또는 'B'로만 대답하도록 형식을 강제.
    - 입력 구조: [원문(Source)] + [후보 A] + [후보 B]
    - 출력 제어: "오직 선택지('A' 또는 'B')만 반환할 것."

### **Phase 2: 로짓(Logit) 기반 선호도 확률 추출**

> **출처**: 논문 Section 5.1 "Experimental Setup - Models"
> 

LLM이 생성한 텍스트 답변('1' 또는 '2')만 보는 것이 아니라, 내부 확률값을 직접 추출하여 P(A>B)*P*(*A*>*B*)를 계산합니다. `google.genai` SDK(Vertex AI)를 사용하여 최신 API 스펙에 맞게 구현합니다.

- **Vertex AI 클라이언트 초기화**:
    
    ```python
    from google import genai
    from google.genai import types
    
    client = genai.Client(vertexai=True, project=GCP_PROJECT, location=GCP_LOCATION)
    ```
    
- **Enum 스키마 강제 (API 호출 설정)**: 출력을 정확히 "1"이나 "2"로 제한하기 위해 `response_mime_type="text/x.enum"`과 `response_schema`를 사용합니다.
    
    ```python
    RESPONSE_SCHEMA = {"type": "STRING", "enum": ["1", "2"]}
    
    config = types.GenerateContentConfig(
        system_instruction="... Respond with ONLY a single character: either '1' or '2' ...",
        temperature=0.0,
        response_mime_type="text/x.enum",
        response_schema=RESPONSE_SCHEMA,
        response_logprobs=True,
        logprobs=5,  # Top-5 alternative tokens
    )
    ```
    
- **결과 파싱 및 정규화**: 반환된 `logprobs_result.top_candidates`에서 "1"과 "2" 토큰의 로그 확률(`log_probability`)을 찾아, Softmax 공식(*P*(*i*)=*eL*1+*eL*2*eLi*)으로 가공 가능한 0~1 사이의 선호도(확률값)으로 정규화합니다.
    
    $P(i) = \frac{e^{L_i}}{e^{L_1} + e^{L_2}}$
    

**Phase 3: 위치 편향 제거 (Calibration)**

- 출처: 논문 Section 5.4 "Ablation Studies - Calibration", Table 3
- LLM은 먼저 제시된 텍스트(A)를 더 선호하는 '위치 편향(Positional bias)'이 있습니다. 이를 제거하기 위해 교차 검증을 수행합니다.
    - 설계: [후보 A, 후보 B] 순서로 확률 $P_1(A>B)$를 구하고, 순서를 바꾼 [후보 B, 후보 A]로 확률 $P_2(A>B)$를 한 번 더 구합니다.
    - 최종 확률: 두 확률의 평균값을 최종 $P(A>B)$로 사용합니다.

**Phase 4: 불확실성 계산 및 PAIRS-beam 병합**

- 출처: 논문 Section 3.2 "Algorithm 1", Equation (5)
- 이전 단계에서 구한 $P(A>B)$를 사용하여 본격적인 정렬을 수행합니다.
    - 엔트로피 계산: 추출한 확률을 $U(A, B) = -P(A)\log P(A) - P(B)\log P(B)$ 공식에 넣어 불확실성을 수치화합니다.
    - 빔 서치 제어: 병합 정렬(Merge Sort)을 진행하면서, $U$ 값이 임계값($U_h$)보다 낮으면 과감히 가지치기(Pruning)를 하고, 높으면 빔 사이즈 내에서 두 갈래로 탐색을 유지합니다.

**Phase 5: 순위를 절대 점수로 변환 (Quantile Matching)**

- 출처: 논문 부록 C.3 "Ranking to Scores Conversion via Quantile Matching"
- 최종 도출된 1등 ~ 100등의 랭킹을 다시 1점 ~ 5점 척도로 변환하고 싶을 때 사용하는 후처리 단계입니다.
    - 설계: 인간 평가자의 점수 분포(Prior)를 미리 정해둡니다 (예: 상위 10%는 5점, 다음 20%는 4점 등).
    - 매핑: 전체 순위를 백분위(Percentile)로 나누어 해당 구간에 맞는 점수(1~5점)를 부여합니다.

1. **지수적 백오프 (Exponential Backoff)**
    - 원인: 빔 서치 도중 분기가 많아지면 초당 API 호출(TPS)이 급증.
2. **동시성 제한 (Concurrency Throttling)**
    - 원인: 100개의 데이터를 한 번에 비동기(Async)로 쏘면 서버가 차단.
    - `asyncio.Semaphore(10)` 등을 사용하여 동시에 실행되는 API 호출 수를 10~20개 수준으로 제한(Throttling)하는 설계가 필요
3. **빔 사이즈와 임계값 제한**
    - 원인: 잘못된 하이퍼파라미터 설정은 $O(N^2)$의 연산 폭발을 부름.