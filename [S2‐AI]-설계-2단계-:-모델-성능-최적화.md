## 1. 각 모드별 최적화 전략

### 1. 솔로 모드 (Solo Mode)

> 핵심 가치: "깊이 있는 피드백 (Deep Insight)"
> 
- **분석:** 사용자가 혼자 연습할 때는 속도보다 **"내가 뭘 틀렸고, 어떻게 고쳐야 하는지"**를 알고 싶어함. 특히 솔로모드는 학습 목적의 성격이 강하므로, 단순 점수보다는 구체적인 교정(Correction)이 핵심.

### 2. PvP 모드 (1:1 PvP Mode)

> 핵심 가치: "즉각적인 반응성 (Real-time Responsiveness)"
> 
- **분석:** 경쟁 상황에서 1분 말하기 후 결과가 늦게 나오면 긴장감이 떨어짐. CS 지식을 겨루는 것이지만, 게임적 허용을 통해 속도를 확보해야 함.

### 3. 챌린지 모드 (Challenge Mode - Ranking)

> 핵심 가치: "평가의 공정성 (Fairness)" & "변별력 (Discrimination)"
> 
- **분석:** 랭킹이 걸린 문제는 민감. A유저는 점수를 잘 주고, B유저는 짜게 준다면 서비스 신뢰도가 무너짐. 또한 상위권 유저를 가리기 위해서는 대충 맞으면 점수를 주는 게 아니라, **얼마나 정확하게 설명했는지** 까다롭게 봐야 함.

## 2. 최적화 계획

### **1. 기존 모델 추론의 성능 지표 (Baseline & Problem Definition)**

• **지연 시간 (Latency):** 오디오 업로드부터 피드백 수신까지 **평균 15~20초 소요** 예상.

    • 특히 STT(Whisper Large) 변환에만 약 8초 이상, Gemini 3 Pro의 복잡한 추론에 약 7초 이상 소요되어 실시간성(PvP 모드) 저해.

• **CS 전문 용어 인식률 (STT Accuracy):**

    • 일반적인 대화 모델 사용 시, CS 도메인 특유의 영문 혼용(예: "Deadlock", "Throughput")이나 약어(API, DI)를 일반 명사로 오인식할 확률 높음. (예: 'Docker' 
$\rightarrow$ 'Doctor', 'Java' $\rightarrow$ '잡아')

• **평가 신뢰도 (Evaluation Reliability):**

    • LLM이 사전 학습된 지식에만 의존할 경우, 엄밀한 CS 정의와 다른 '유사하지만 틀린 설명'을 정답으로 처리하거나, 환각(Hallucination) 현상 발생 가능성 존재.

### **2. 식별된 성능 병목 요소와 원인 분석**

병목 구간 | 원인 분석
-- | --
STT 연산 부하 (GPU Bound) | Whisper Large 모델의 메모리 과다 점유: OpenAI 순정 구현체는 16GB VRAM에서 병렬 처리가 비효율적이며, 추론 속도가 느림. 챌린지 모드(다수 접속) 시 OOM(Out of Memory) 발생 위험.
STT 도메인 불일치 (Quality) | Context 부재: CS 용어는 발음이 영어와 섞여(Konglish) 들리는 경우가 많으나, 모델은 앞뒤 문맥 없이 소리만 듣고 판단하여 인식 오류 발생.
LLM 응답 지연 (Network Bound) | 범용 모델의 무거움: Gemini 3 Pro는 고성능이나 속도가 느림. 특히 PvP 모드와 같이 '속도'가 경쟁력인 상황에서 과도한 스펙임.
평가 기준의 모호성 | Ground Truth 미활용: DB에 정확한 정의가 있음에도 LLM의 지식에만 의존하면, 팩트 체크가 부정확해짐.

## 3. 적용할 최적화 기법의 구체적 계획

**가. STT 최적화: 경량화 및 문맥 주입**

• **1: Faster-Whisper (CTranslate2 + INT8 Quantization) 도입**

    • **내용:** 기존 PyTorch 기반 Whisper 대신 CTranslate2 기반의 최적화 엔진을 적용하고, 모델을 **INT8로 양자화**하여 메모리 사용량을 10GB $\rightarrow$ **약 2~3GB**로 축소.

    • **효과:** 추론 속도 **향상**, VRAM 여유 공간 확보로 동시 처리량(Throughput) 증대.

• **2: 키워드 기반 프롬프트 주입 (Keyword Injection)**

    • **내용:** CS 지식 특성상 영단어와 전문 용어가 많음. 추론 시 `initial_prompt` 파라미터에 **"Target Keyword"**와 **"관련 CS 용어 리스트"**를 함께 주입.

    • **예시:** 키워드가 'Docker'인 경우 $\rightarrow$ `prompt="keywords: Docker, Container, Image, Virtualization."`

    • **효과:** 발음이 모호한 전문 용어의 인식 정확도를 획기적으로 개선.

**나. LLM 최적화: RAG 기반 이원화 전략**

• **3: RAG Lite (Retrieval-Augmented Generation) 적용**

    • **내용:** Main Server(Spring Boot)가 DB에서 **'키워드에 대한 정확한 정의(Ground Truth)'**를 조회하여, 사용자 STT 텍스트와 함께 AI Server로 전송.

    • **프롬프트 전략:** "사용자의 답변이 아래 제공된 <정답 정의>의 핵심 사실 관계(Fact)와 일치하는지 비교하여 채점하라"고 지시.

    • **효과:** LLM의 환각을 방지하고, CS 지식의 **'사실 관계 정확성'**을 엄밀하게 평가 가능.

• **4: 모드별 모델 이원화 (Model Selection)**

    • **솔로/챌린지 모드 (정확도 우선):** **Gemini 3 Pro** 사용. 심층 분석과 구체적인 피드백 제공.

    • **PvP 모드 (속도 우선):** **Gemini Flash** (1.5 or 3) 사용. RAG로 정확도는 보정하되, 모델 자체의 응답 속도를 극대화.

## 4. 비용 효율성 및 운영 비용 최적화 (Cost Efficiency)

LLM 도입 시 가장 큰 리스크인 운영 비용(OpEx)을 절감하기 위해 **Gemini Context Caching** 기술을 적용, 고비용 트래픽을 효율화하고 손익분기점을 명확히 설정함.

### **4.1. 과금 구조 분석 및 절감 효과**

Gemini API의 캐싱 기능을 활용할 경우, 반복되는 입력 토큰(System Prompt, CS 지식 베이스)에 대해 **90%의 비용 절감**이 가능함.

구분 | 일반 호출 (Standard) | 캐싱 호출 (Cached) | 비고
-- | -- | -- | --
입력 비용 | $2.00 / 1M tokens | $0.20 / 1M tokens | ▼ 90% 절감
저장 비용 | 없음 | $4.50 / 1M tokens / hour | 시간당 고정비 발생
출력 비용 | $12.00 / 1M tokens | $12.00 / 1M tokens | 변동 없음

### **4.2. 손익분기점(BEP) 및 도입 기준**

저장 비용(Cost) 대비 입력 할인액(Benefit)을 분석하여 캐싱 도입이 경제적으로 유효한 **'최소 호출 빈도'**를 산출함.

- **BEP 산출:** (시간당 저장비 $4.50) ÷ (1회 절약액 $1.80) = **2.5회**
• **운영 전략:** 트래픽이 집중되는 시간대(18:00~24:00)에 **시간당 3회 이상 호출**이 발생할 경우 캐싱을 활성화하고, 심야 시간대에는 해제하여 비용 효율을 극대화함.

### **4.3. 데이터 최적화 전략 (한국어 토큰 기준)**

캐싱 생성의 기술적 제약 사항(최소 토큰)을 준수하기 위해 CS 데이터셋을 패키징하여 관리함.

- **최소 조건:** 32,768 Tokens 이상 (한국어 환산 시 **약 30,000자 ~ 45,000자**)
• **적용 대상:** 단순 프롬프트가 아닌, **'방대한 CS 전공 서적 요약본'** 및 **'모범 답안 데이터베이스'**를 캐싱하여, LLM이 외부 지식 없이도 정확한 전공 지식을 인출(Retrieval)하도록 유도.

## **5. 최적화 적용 후의 기대 성능 지표 (Expected Outcome)**

구분 | 최적화 전 (Before) | 최적화 후 (After)
-- | -- | --
STT 추론 속도 | 약 8~10초 (Whisper Large) | 2초 이내 (Faster-Whisper INT8)
CS 용어 인식률 | 전문 용어 오인식 빈번 (약 85%) | Context 주입으로 95% 이상
LLM 응답 시간 | 약 7초 (Pro 단일) | PvP: 1.5초 / 솔로: 5초
평가 정확도 | LLM 지식 의존 (변동성 큼) | DB 정답 비교 (RAG)
인프라 효율 | 동시 요청 2~3건 처리 한계 | 동시 요청 10건 이상 처리 가능


## 6. 결과
### STT Model Comparison Report

### 6.1. Executive Summary
Performance of 5 models on Korean STT tasks.

### Overall Ranking (by CER)
| model_name                             |    cer |   inference_time |
|:---------------------------------------|-------:|-----------------:|
| faster-whisper-large-v3-turbo-ct2-int8 | 0.0949 |           3.9900 |
| faster-whisper-large-v3-int8           | 0.1149 |           8.4900 |
| whisper-large-v3                       | 0.1575 |          23.8720 |
| faster-whisper-large-v3                | 0.1622 |          14.3500 |
| faster-whisper-large-v3-turbo-ct2      | 0.1960 |           4.9360 |
| whisper-large-v3-turbo                 | 0.2243 |           5.9100 |
| wav2vec2-korean                        | 0.3026 |           0.7440 |
| wav2vec2-korean-int8                   | 0.3034 |           0.5300 |

### 6.2. Detailed Performance by Section
### Character Error Rate (CER)
| model_name                             |   Acronyms/Numbers/Symbols |   Basic Definition |   High-Density Code Switching |   Homophones & Confusion |   Logical Flow |
|:---------------------------------------|---------------------------:|-------------------:|------------------------------:|-------------------------:|---------------:|
| faster-whisper-large-v3                |                     0.0490 |             0.0106 |                        0.5790 |                   0.0194 |         0.1531 |
| faster-whisper-large-v3-int8           |                     0.0490 |             0.0106 |                        0.3426 |                   0.0194 |         0.1531 |
| faster-whisper-large-v3-turbo-ct2      |                     0.1026 |             0.0159 |                        0.3692 |                   0.0097 |         0.4825 |
| faster-whisper-large-v3-turbo-ct2-int8 |                     0.0559 |             0.0185 |                        0.3236 |                   0.0097 |         0.0666 |
| wav2vec2-korean                        |                     0.3613 |             0.1667 |                        0.4893 |                   0.2476 |         0.2479 |
| wav2vec2-korean-int8                   |                     0.3706 |             0.1667 |                        0.4842 |                   0.2476 |         0.2479 |
| whisper-large-v3                       |                     0.0490 |             0.0106 |                        0.4804 |                   0.0194 |         0.2280 |
| whisper-large-v3-turbo                 |                     0.0583 |             0.0132 |                        0.9621 |                   0.0097 |         0.0782 |

### Inference Time (Seconds)
| model_name                             |   Acronyms/Numbers/Symbols |   Basic Definition |   High-Density Code Switching |   Homophones & Confusion |   Logical Flow |
|:---------------------------------------|---------------------------:|-------------------:|------------------------------:|-------------------------:|---------------:|
| faster-whisper-large-v3                |                       8.12 |               6.79 |                         41.29 |                     3.47 |          12.08 |
| faster-whisper-large-v3-int8           |                       8.86 |               6.54 |                         11.78 |                     3.53 |          11.74 |
| faster-whisper-large-v3-turbo-ct2      |                       2.67 |               2.66 |                          8.61 |                     1.27 |           9.47 |
| faster-whisper-large-v3-turbo-ct2-int8 |                       2.30 |               2.70 |                          3.60 |                     1.21 |          10.14 |
| wav2vec2-korean                        |                       0.53 |               1.37 |                          0.82 |                     0.29 |           0.71 |
| wav2vec2-korean-int8                   |                       0.47 |               0.55 |                          0.73 |                     0.26 |           0.64 |
| whisper-large-v3                       |                      12.73 |              15.56 |                         60.53 |                     7.54 |          23.00 |
| whisper-large-v3-turbo                 |                       3.02 |               3.67 |                         15.97 |                     1.82 |           5.07 |

### 6.3. 결과 요약
- **Most Accurate**: faster-whisper-large-v3-turbo-ct2-int8 (CER: 0.0949)
- **Fastest**: wav2vec2-korean-int8 (0.53s avg)
- **Test Scripts**: [notion link](https://www.notion.so/script-2f01715a156080efa01ee11961acfd9d?source=copy_link)

