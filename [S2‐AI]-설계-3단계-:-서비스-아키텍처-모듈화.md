## 1. 서비스 아키텍처 (Architecture Diagram)
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/49bc8992-a1ee-437e-a502-af4385664e2b" />


본 프로젝트는 **Main Server(Spring Boot)** 가 전체 워크플로우를 통제하며, 핵심 학습 과정인 **[분석 프로세스]**와 부가 기능인 **[팟캐스트 생성 프로세스]**가 **서로 독립적으로 동작**하는 이벤트 기반의 모듈화 아키텍처를 가짐.

### 1.1 전체 데이터 흐름 (Two-Track Flow)

- **Track A: 학습 분석 (Core Loop)**
    1. **Client:** 오디오 업로드 및 분석 요청.
    2. **Main Server:** RunPod(STT) 호출 → 텍스트 획득.
    3. **Main Server:** AI Server(EC2)에 **`analyze`** API 호출.
    4. **AI Server:** Gemini 3 Pro로 채점 및 피드백 생성 → 반환.
    5. **Main Server:** 결과 DB 저장 및 Client 응답 (성적표 출력).
- **Track B: 팟캐스트 생성 (On-Demand Loop)**
    1. **Client:** 성적표 확인 후 "이 내용으로 팟캐스트 만들어줘" 버튼 클릭.
    2. **Main Server:** 학습 컨텍스트(주제, 피드백 요약 등)를 담아 AI Server(EC2)에 **`podcast`** API 호출.
    3. **AI Server:**
        - **Step 1 (Scripting):** Gemini를 통해 재미있는 대본 작성.
        - **Step 2 (Generation):** 작성된 대본을 **External Podcast API**로 전송.
    4. **External API:** BGM이 포함된 오디오 생성 후 URL 반환.
    5. **AI Server:** 최종 Audio URL을 Main Server로 반환.
    6. **Main Server:** Client에게 오디오 URL 전달 및 재생.

## 2. 각 모듈의 책임(Domain)과 기능 분리


모듈 (Module) | 인프라 (Infra) | 핵심 책임 (Responsibility) | 분리 사유 (Design Rationale)
-- | -- | -- | --
Main Orchestrator | Spring Boot | [워크플로우 분기 제어]• 분석 요청과 팟캐스트 요청을 구분하여 처리• 각 단계별 데이터(Text, Audio URL) 영속화 | 사용자의 의도(채점 vs 팟캐스트)에 따라 필요한 API만 선별적으로 호출하여 시스템 리소스 낭비 방지.
STT Engine | RunPod (Serverless) | [음성-텍스트 변환]• Track A(분석) 단계에서만 작동 | 분석 단계에서만 필요한 고비용 GPU 작업을 격리.
AI Logic Server | AWS EC2 (FastAPI) | [지능형 로직 처리]• Endpoint 1: /analyze (평가 로직)• Endpoint 2: /podcast (대본+생성 로직)• External API 연동 담당 | 평가 로직과 콘텐츠 생성 로직을 한 서버에 두되, 엔드포인트를 분리하여 각각 독립적인 변경과 배포가 가능하도록 설계.
Podcast Generator | External API | [미디어 합성 유틸리티]• Text → Audio 변환• BGM/Speed 처리 | 정확도보다는 **'흥미/속도'**가 중요한 기능이므로, 직접 모델을 띄우지 않고 외부 서비스를 도구로 활용.



## 3. 모듈 간 인터페이스 설계 (Interface Specification)

모든 모듈은 HTTP REST API로 통신하며, 응답 포맷은 **표준화된 JSON envelope**를 준수하여 일관성을 확보. **분석 API**와 **팟캐스트 API**가 분리되어있음.

### 3.1 [Track A] 학습 평가 요청 API (Main → AI Server)

- **Endpoint:** `POST /api/v1/solo/analyze`
- **Description:** 오직 학습 결과(점수, 피드백)만 계산.
- **Request Body:**JSON
    
    ```json
    {
      "userText": "데드락은...",
      "criteria": { ... }
    }
    ```
    
- **Response:**JSON
    
    ```json
    {
      "success": true,
      "data": {
        "score": 85,
        "feedback": { "summarize": "...", "personalized": "..." }
      },
      "error" : null
    }
    ```
    

### 3.2 [Track B] 팟캐스트 생성 요청 API (Main → AI Server)

- **Endpoint:** `POST /api/v1/solo/podcast`
- **Description:** 사용자가 별도로 요청했을 때 호출. Main Server는 분석 결과를 바탕으로 `context`를 구성해 보냄.
- **Request Body:**JSON
    
    ```json
    {
      "userId": "user_123456",
      "podcastContext": {
        "topic": "운영체제 - 프로세스와 스레드", // 팟캐스트 주제
        "aiFeedback": {
          "score": 75,
          "summary": "프로세스의 정의는 맞지만 메모리 구조에서 오개념이 있음.",
          ...
          "personalized": "메모리 공유는 스레드의 특징입니다. 이 부분을 집중적으로 복습해보세요."
        }
      }
    }
    ```
    
- **Internal Logic (AI Server):**
    1. **LLM:** `context`를 읽고 "라디오 DJ 톤으로 1분짜리 대본 써줘" 프롬프팅.
    2. **External API:** 대본 + BGM 옵션 전송 → MP3 URL 수신.
- **Response:**JSON
    
    ```json
    {
      "success": true,
      "data": {
        "podcastId": "podcast_stateless_abc123",
        "status": "COMPLETED",
        "result": {
          "title": "오늘의 학습 정리: 프로세스와 스레드",
          "audioUrl": "https://s3.ap-northeast-2.amazonaws.com/bucket/podcast_abc123.mp3",
          "durationSec": 185,
        }
      },
      "error": null
    }
    ```
    

## 4. 모듈화로 기대되는 효과와 장점

1. **비용 최적화 (Cost Efficiency):** STT용 고성능 GPU(RunPod)를 상시 켜두지 않고, **Serverless(Case 1)** 방식을 적용함으로써 요청이 없을 때의 인프라 비용을 획기적으로 절감. 또한 모든 사용자가 팟캐스트를 듣는 것은 아니기 때문에 On-Demand로 분리해, 사용하지 않는 기능에 대한 외부 API 호출 비용을 완벽하게 차단.
2. **명확한 책임 소재 (Troubleshooting):**
    - 음성 인식 오류 $\rightarrow$ RunPod/Whisper 문제
    - 평가 내용 이상 $\rightarrow$ AWS EC2/Prompt 문제
    - 서버 접속 불가 $\rightarrow$ Spring Boot 문제
    - 위와 같이 문제 발생 시 원인 파악이 즉각적으로 가능.
3. **유연한 모델 교체:** 추후 Gemini 대신 GPT-4o로 교체하거나 Whisper 모델 버전을 올려도, Main Server의 코드(API 호출부)는 수정할 필요 없이 AI Server나 RunPod 설정만 변경하면 됨.
4. 단일 책임 원칙 (SRP)
AI 서버내에서도 `/analyze`는 “정확성”에 집중, `/podcast`는 “창의성/재미”에 집중하도록 로직을 분리

## 5. 설계의 서비스 시나리오 적합성 (Justification)

- **Main 중심 오케스트레이션의 적합성**
현재 아키텍처에서는 Main Server가 STT 결과(`userText`)를 DB에 저장하거나 로깅해야 하는 요구사항이 있을 수 있음. 따라서 AI Server가 STT를 숨어서 처리하는 것보다, **Main Server가 텍스트 데이터를 명시적으로 확보**하고 이를 다시 AI Server에 넘기는 구조가 데이터 정합성 관리 및 디버깅에 유리.
- **Polling 방식의 안정성**
Gemini 3 Pro와 같은 거대 모델은 응답 속도 변동폭이 큼. 이를 Main Server가 Connection을 계속 잡고 기다리는(Blocking) 구조는 위험하므로, **`taskId` 기반의 비동기 폴링**을 통해 Main Server의 스레드 점유를 방지하고 대규모 요청(챌린지 모드) 처리에 안정성을 더함.
- **사용자 흐름(User Flow)에 맞춘 기술 설계**
일반적인 학습자는 `[녹음] -> [점수 확인]` 과정을 반복(Loop)하며 학습. 이 과정은 **빨라야** 함. 반면, 팟캐스트는 학습을 마치고 이동 중이거나 복습할 때 `[생성 요청] -> [청취]` 하는 **별도의 소비 행위**.
    
    따라서 기술적으로도 이 두 과정을 **'하나의 무거운 API'**로 묶는 것보다, **'가벼운 분석 API'와 '무거운 생성 API'로 분리**하는 것이 실제 사용자 경험과 서비스 아키텍처 관점에서 훨씬 합리적.