## 설계
1. [API 명세서](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90AI%5D-%EC%84%A4%EA%B3%84-1%EB%8B%A8%EA%B3%84-:-API-%EB%AA%85%EC%84%B8%EC%84%9C)
2. [모델 성능 최적화](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90AI%5D-%EC%84%A4%EA%B3%84-2%EB%8B%A8%EA%B3%84-:-%EB%AA%A8%EB%8D%B8-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
3. [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90AI%5D-%EC%84%A4%EA%B3%84-3%EB%8B%A8%EA%B3%84-:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
4. [AI 파이프라인 검토](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90AI%5D-%EC%84%A4%EA%B3%84-4%EB%8B%A8%EA%B3%84-:-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI---%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)
5. [데이터 컨텍스트 보강 설계](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90AI%5D-%EC%84%A4%EA%B3%84-5%EB%8B%A8%EA%B3%84-:-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%B3%B4%EA%B0%95-%EC%84%A4%EA%B3%84)
6. [표준화 도구 통합 및 외부 API 활용](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90AI%5D-%EC%84%A4%EA%B3%84-6%EB%8B%A8%EA%B3%84-:-%ED%91%9C%EC%A4%80%ED%99%94-%EB%8F%84%EA%B5%AC-%ED%86%B5%ED%95%A9-%EB%B0%8F-%EC%99%B8%EB%B6%80-API-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84%EC%84%9C)

---
## 개선
1. [Positional Bias](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BAI%5D-LLM-%EC%83%81%ED%98%B8-%EB%B9%84%EA%B5%90-%ED%8F%89%EA%B0%80-%EC%8B%9C-%EB%B0%9C%EC%83%9D%ED%95%98%EB%8A%94-Positional-Bias-%EB%AC%B8%EC%A0%9C)
2. [평가 방법](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BAI%5D-LLM-%EC%83%81%ED%98%B8-%EB%B9%84%EA%B5%90-%ED%8F%89%EA%B0%80-%EB%B0%A9%EB%B2%95)
3. [챌린지 모드 개선](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BAI%5D-%EC%B1%8C%EB%A6%B0%EC%A7%80-%EB%AA%A8%EB%93%9C-%EC%84%A4%EA%B3%84)
4. [검색 기능 개선 (진행중)](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BAI%5D-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5-%EA%B0%9C%EC%84%A0)
---

## 1. 개요

본 문서는 'AI 기반 음성 분석 및 피드백 서비스'의 핵심 기능 구현을 위한 AI 모델 선정 근거, 사용자 시나리오별 인프라 구성 전략, 그리고 API 명세 확정 내역을 기술함. 서비스는 **Solo(정확성), PvP(속도), Challenge(대용량 처리)** 모드로 구분되며, 각 특성에 최적화된 하이브리드 아키텍처 지향.

---

## 2. 주요 인공지능 기능 및 기술 선정 (AI Model & Stack Selection)

### 2.1. STT (Speech-to-Text) : 고성능 음성 인식

- **선정 기술:** **Faster-Whisper (Large-v3)**
- **배포 방식:** RunPod Serverless (Docker Container)
- **선정 근거:**
    - **커스텀 제어:** CS 전문 용어(예: Mutex, Semaphore) 인식률을 높이기 위해 `initial_prompt` 주입과 **fine-tuning**이 필수적이며, 이는 상용 API보다 자체 호스팅이 유리함.
    - **추론 속도:** CTranslate2 기반의 **INT8 양자화** 적용 시, 순정 Whisper 대비 **4배 이상의 추론 속도** 확보 (CPU/GPU 효율 극대화).
    - **비용 효율:** 24시간 GPU를 띄우는 대신, 요청이 있을 때만 과금되는 Serverless 구조로 유휴 비용 제거.

### 2.2. LLM (Large Language Model) : 추론 및 평가

- **Main Model (Solo/Challenge):** **Google Gemini 3.0 Pro**
    - **근거:** 복잡한 CS 개념의 논리적 오류를 검출하고 RAG 기반의 상세 피드백을 생성하기 위해 높은 추론 능력(Reasoning)이 필요함.
- **Sub Model (PvP):** **Google Gemini 3.0 Flash**
    - **근거:** PvP 모드는 '실시간성'이 최우선임. Pro 대비 10배 저렴하고 응답 속도(Time-to-First-Token)가 매우 빨라 O/X 판정에 최적화됨.

### 2.3. RAG & Vector DB : 지식 검색 및 관리

- **Vector DB:** **PostgreSQL + `pgvector` Extension**
    - **근거:**
        - **관리 복잡도 감소:** 기존 RDBMS(Postgres)를 그대로 활용하여 별도의 Vector DB(Pinecone 등) 도입 및 동기화 비용 제거.
        - **하이브리드 검색:** 메타데이터(Topic, Score) 필터링과 벡터 유사도 검색을 단일 쿼리로 수행하여 정확도 확보.
- (미정) **Embedding Model:** **OpenAI `text-embedding-3-small`** (또는 Gemini Embedding)
    - **근거:** 다국어(한국어) 성능이 우수하고, 1536차원의 적절한 밀도와 저렴한 비용으로 가성비가 가장 뛰어남.

### 2.4. Audio Generation : 팟캐스트 생성

- **선정 기술:** **Podcast Gen AI API (Commercial)**
    - **근거:** TTS 및 대화 생성은 고비용 연산임. 자체 모델 구축 리소스(GPU)를 STT에 집중하고, 부가 기능인 팟캐스트는 완성도 높은 상용 API를 사용하여 개발 효율성 확보.

---

## 3. 사용자 시나리오 기반 인프라 선정 (Infrastructure Strategy)

### 3.1. [시나리오 A] PvP 모드 진입 (Latency Critical)

- **사용자 패턴:** 두 사용자가 매칭된 직후, 빠른 턴제 대결 진행. Cold Start(초기 지연)가 발생하면 UX 치명적.
- **인프라 전략:** **RunPod Serverless + Pre-warming**
    - **동작:** 사용자가 '매칭 대기열'에 진입하는 순간 Main Server가 RunPod에 Ping을 보내 컨테이너를 미리 깨움(Wake-up).
    - **GPU 선정:** **NVIDIA L4 (24GB) 또는 T4 (16GB)**
        - **근거:** Whisper Large 모델 구동에 충분한 VRAM을 제공하며, A100 대비 비용이 저렴하여 가성비가 우수함.

### 3.2. [시나리오 C] 자정 지식 업데이트 (Batch Job)

- **시스템 패턴:** 00:00에 우수 답변을 정제하여 Reference로 DB에 저장.
- **인프라 전략:** **Scheduled Task (Spring Batch)**
    - 별도의 GPU 서버 없이, 기존 AI Server(FastAPI)의 `7.1`, `7.2` API를 호출하여 처리.
    - 서버 부하가 적은 새벽 시간이므로 안정적인 데이터 처리 가능.

### 3.x. (미정)[시나리오 B] 챌린지 모드 마감 (Traffic Spike)

- **사용자 패턴:** 마감 시간(22:00 ~ 22:30) 직전에 수백 ~ 수천 건의 제출 요청 폭주.
- **인프라 전략:** **Async Queue (Redis) + Batch Processing**
    - **Main Server:** **AWS EC2 (t3.large 이상)** 또는 Auto-scaling Group.
        - 비동기 처리를 통해 요청을 즉시 받아 `202 Accepted`를 반환하고 작업을 Redis Queue에 적재.
    - **AI Worker:** Queue에 쌓인 작업을 순차적으로 가져와 처리. 트래픽 폭주 시에도 서버 다운 없이 처리량 조절(Throttling).

---

## 4. API 명세 및 협의 완료 내역

### 4.1. API 명세 확정 (v1.01)

- **문서화:** Google Sheets 및 Swagger(OpenAPI)를 통해 명세서 작성 완료.
- **주요 변경 사항 반영:**
    - 비동기 Polling 구조 (`taskId` 발급) 전면 도입.
    - RAG 지식 순환을 위한 S2S API (`/knowledge/batch`, `/knowledge/evaluations`) 추가.
    - PVP 속도 최적화를 위한 전용 엔드포인트 분리.
    - 에러 코드(Exception Spec) 및 멱등성 처리 방안 정의 완료.

### 4.2. 팀 내 협의 여부

- **아키텍처 승인:** Main Server(Spring)와 AI Server(FastAPI) 간의 역할 분담(Main: 오케스트레이션, AI: 연산)에 대해 백엔드/AI 팀 간 합의 완료.
- **데이터 스키마:** PostgreSQL의 `pgvector` 도입 및 `knowledge_store` 테이블 설계에 대해 DB 담당자와 협의 완료.