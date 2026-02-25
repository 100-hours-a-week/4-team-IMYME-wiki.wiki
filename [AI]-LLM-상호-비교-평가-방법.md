# 위키: LLM 평가에서의 쌍대 비교(Pairwise Preference) 전환

## 1. 개요

- 대형 언어 모델(LLM)을 활용한 자연어 생성 평가(NLG Evaluation) 분야에서, 전통적인 점수 기반 평가(Direct Scoring) 방식의 한계를 극복하기 위해 쌍대 비교(Pairwise Preference) 방식이 새로운 표준으로 부상하고 있음.
- 기존의 점수 기반 평가는 LLM이 1점에서 5점 사이의 점수를 직접 매기는 방식(Likert scale)이었으나, 인간의 평가 분포와 일치하지 않는 문제와 편향(Bias) 문제가 지속적으로 제기됨.
- 이에 따라 최신 연구들은 평가를 '점수 매기기(Scoring)' 문제가 아닌 '순위 매기기(Ranking)' 문제로 재정의하여 인간의 판단과 더 높은 일치도를 보이는 쌍대 비교 방법론을 채택하고 있음.

## 2. 배경 및 문제점: 왜 점수(Scoring) 평가는 실패했는가?

### 2.1 인간-AI 평가 기준의 불일치 (Misalignment)

- LLM에게 점수를 매기게 할 경우, 모델이 생각하는 점수의 분포(Posterior predictive distribution)가 인간의 분포와 크게 다름.
- 사전 확률(Prior) 교정의 실패: 기존에는 모델이 특정 점수를 선호하는 경향(Prior)만 교정하면 해결될 것이라 보았으나, 연구 결과 모델이 텍스트를 평가하는 근본적인 기준인 우도(Likelihood) 자체가 인간과 다르다는 것이 밝혀짐.
- 즉, 단순한 점수 보정(Calibration) 만으로는 LLM의 평가 기준을 인간 수준으로 끌어올리는 데 한계가 있음.

### 2.2 위치 편향 (Positional Bias)

- LLM은 평가 시 내용의 질보다 답변이 제시된 순서에 영향을 받는 심각한 편향을 보임.
- GPT-4: 첫 번째 위치에 있는 답변을 더 선호하는 경향이 있음.
- ChatGPT (GPT-3.5): 두 번째 위치에 있는 답변을 더 선호하는 경향이 있음.
- 단순히 답변 순서만 바꾸어도 평가 결과가 뒤집히는 모순이 발생하며, 이는 평가의 공정성을 크게 훼손함.

## 3. 핵심 솔루션: 쌍대 비교 (Pairwise Preference)

### 3.1 개념

- 쌍대 비교는 두 개의 응답(A와 B)을 제시하고 "어느 것이 더 나은가?"를 묻는 방식임.
- 이는 강화학습(RLHF) 단계에서 보상 모델(Reward Model)을 학습시킬 때 사용하는 방식과 동일하므로, LLM이 본질적으로 더 잘 수행할 수 있는 작업임.

### 3.2 평가의 랭킹화 (Evaluation as Ranking)

- 평가 문제를 '분류(Classification)'나 '회귀(Regression)'가 아닌 '랭킹(Ranking)' 문제로 변환함.
- 인간과 AI 사이의 평가 기준 차이(Likelihood gap)는 점수를 매길 때보다 두 대상을 비교할 때 훨씬 줄어듦.

## 4. 주요 구현 기술 및 알고리즘

단순한 쌍대 비교는 $N$개의 대상을 평가할 때 $O(N^2)$번의 비교가 필요하여 비용이 많이 든다는 단점이 있음. 이를 해결하고 정확도를 높이기 위해 다음과 같은 핵심 기술들이 개발됨.

### 4.1 PAIRS (Pairwise-preference Search) 알고리즘

- 효율적인 랭킹 산출을 위해 불확실성 기반의 탐색 알고리즘을 사용함.
- 이행성(Transitivity) 활용: A가 B보다 낫고, B가 C보다 낫다면, 모델은 A가 C보다 낫다고 판단할 가능성이 높음. 이 수학적 이행성을 활용하여 불필요한 비교 횟수를 줄임.
- 불확실성 유도 빔 서치(Uncertainty-Guided Beam Search): 모델의 예측 불확실성(Entropy)이 높은 경우에만 추가적인 탐색을 수행하고, 확실한 비교는 가지치기(Pruning)하여 계산 비용을 획기적으로 절감함.
- 확장성(Scalability): 대규모 데이터셋의 경우, 소수의 앵커(Anchor) 데이터만 먼저 랭킹을 매긴 후 나머지 데이터를 이진 탐색(Binary Search)으로 삽입하는 방식을 통해 복잡도를 $O(N)$ 수준으로 낮춤.

### 4.2 균형 위치 보정 (Balanced Position Calibration, BPC)

- 위치 편향을 제거하기 위한 기술적 장치임.
- 이중 실행(Two Runs): 동일한 질문에 대해 답변의 순서를 바꾸어 두 번 평가를 수행함.
- 점수 통합: 각 위치에서 얻은 평가 결과를 평균(Average) 내어 최종 점수를 산출함으로써, 모델이 특정 위치를 선호하는 편향을 상쇄함.

## 5. 실험적 성능 및 효과

### 5.1 인간 판단과의 일치도 향상

- 정확도 개선: 다중 증거 보정(MEC) 및 BPC 기술 적용 시, ChatGPT의 인간 평가 일치도(Accuracy)는 44.4%에서 58.7%로, GPT-4는 52.7%에서 62.5%로 대폭 향상됨.
- 상관계수 증대: PAIRS 알고리즘 적용 시, 기존의 Direct Scoring 방식이나 G-Eval보다 높은 상관계수(Spearman correlation)를 기록하며 SOTA(State-of-the-art) 성능을 달성함.

### 5.2 소형 모델의 성능 극대화

- Mistral 7B와 같은 비교적 작은 모델도 쌍대 비교 방식을 적용하면, 훨씬 거대한 모델인 GPT-3.5-turbo가 점수를 매기는 방식(Scoring)과 대등한 수준의 평가 능력을 보여줌.
- 이는 모델의 크기보다 '비교하는 방식'이 평가 품질에 더 중요함을 시사하며, PAIRS는 ELO 레이팅 등의 다른 순위 집계 방식보다 훨씬 적은 비교 횟수로도 뛰어난 효율성을 보임.

## 6. 결론

- LLM을 이용한 평가는 절대적인 점수를 부여하는 Direct Scoring 방식에서 상대적인 우위를 판별하는 Pairwise Preference 방식으로 패러다임이 변화하고 있음.
- PAIRS와 같은 랭킹 탐색 알고리즘과 BPC와 같은 위치 보정 기술의 결합은 LLM 평가자의 공정성, 정확성, 그리고 비용 효율성을 인간 수준으로 끌어올리는 핵심 요소로 작용함.

출처:

[Large Language Models are not Fair Evaluators](https://arxiv.org/pdf/2305.17926)

[Aligning with Human Judgement: The Role of Pairwise Preference in Large Language Model Evaluators](https://arxiv.org/pdf/2403.16950)
