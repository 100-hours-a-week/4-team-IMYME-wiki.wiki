<h2>1. 새롭게 설계된 서비스 아키텍처 (Architecture Diagram)</h2>

본 프로젝트는 **Main Server(Spring Boot)** 가 전체 워크플로우를 통제(Orchestration)하고, **RunPod(Serverless STT)** 와 **AWS EC2(AI Logic)** 가 각각 독립된 연산 자원을 제공하는 중앙 집중형 모듈화 아키텍처를 가짐.

<ul>
<li><strong>구조 및 데이터 흐름:</strong>
<ol>
<li><strong>Client:</strong> S3에 오디오 업로드 후 <code>File URL</code> 획득 $\rightarrow$ Main Server에 분석 요청.</li>
<li><strong>Main Server (Orchestrator):</strong>
<ul>
<li><strong>Step 1 (STT):</strong> RunPod Serverless API를 호출하여 S3 URL 전달 $\rightarrow$ 텍스트 변환 결과(<code>userText</code>) 수신.</li>
<li><strong>Step 2 (LLM):</strong> 변환된 <code>userText</code>와 DB의 <code>criteria</code>, <code>history</code>를 조합하여 AWS EC2(AI Server)에 요청.</li>
<li><strong>Step 3 (Polling):</strong> AI Server로부터 <code>taskId</code>를 받고 주기적으로 상태 확인 $\rightarrow$ 완료 시 DB 저장 및 Client 응답.</li>
</ul>
</li>
<li><strong>RunPod (Worker):</strong> 요청 시에만 GPU를 할당받아(Serverless) Whisper 실행 후 소멸.</li>
<li><strong>AI Server (Logic):</strong> Gemini 3 Pro와 통신하며, 채점 로직 및 프롬프트 엔지니어링 수행.</li>
</ol>
</li>
</ul>
<h2>2. 각 모듈의 책임(Domain)과 기능 분리</h2>

모듈 (Module) | 인프라 (Infra) | 핵심 책임 (Responsibility) | 분리 사유 (Design Rationale)
-- | -- | -- | --
Main Orchestrator | Spring Boot | [워크플로우 제어] |  


<ul>
<li>STT와 LLM의 실행 순서 제어</li>
<li>RunPod 및 AI Server API 호출</li>
<li>최종 결과 조합 및 저장 | 비즈니스 로직과 워크플로우 제어권을 중앙에서 관리하여, 각 모듈(STT, LLM)을 단순한 **'기능 단위(Function)'**로 취급, 유지보수 복잡도를 낮춤. |
| <strong>STT Engine</strong> | RunPod (Serverless) | <strong>[음성-텍스트 변환]</strong></li>
<li>Whisper 모델 구동</li>
<li>S3 오디오 다운로드 및 변환 | GPU가 필요한 STT 작업을 <strong>Serverless</strong>로 분리하여, 유휴 시간(Idle time) 동안의 불필요한 GPU 비용 지출을 '0'으로 만듦. |
| <strong>AI Assessment</strong> | AWS EC2 (FastAPI) | <strong>[평가 및 피드백]</strong></li>
<li>Gemini API 통신</li>
<li>프롬프트 주입 및 후처리</li>
<li>비동기 작업 상태 관리 | 프롬프트 수정이나 평가 로직 변경 시 Main Server 재배포 없이 AI Server만 업데이트하기 위함 (관심사의 분리). |</li>
</ul>

## 3. 모듈 간 인터페이스 설계 (Interface Specification)

모든 모듈은 HTTP REST API로 통신하며, 응답 포맷은 **표준화된 JSON envelope**를 준수하여 일관성을 확보.

### 3.1 AI 평가 요청 API (Main $\rightarrow$ AWS EC2)

- **Endpoint:** `POST /api/v1/solo/analyze`
- **Description:** STT가 완료된 텍스트와 평가 기준을 전송하여 작업을 등록.
- **Request Body:**JSON
    
    ```json
    {
      "userText": "데드락은 프로세스가 자원을 점유한 상태에서...", // RunPod에서 변환된 텍스트
      "criteria": {
        "keyword": "Deadlock",
        "requirements": ["Mutual Exclusion", "Hold and Wait"]
      },
      "history": [ ... ] // 이전 대화 내역 (Context 유지용)
    }
    ```
    
- **Response (200 OK):**JSON
    
    ```json
    {
      "success": true,
      "data": {
        "taskId": "task_12345_abcde",
        "status": "PROCESSING",
        "result": null
      },
      "error": null
    }
    ```
    

### 3.2 작업 상태 및 결과 조회 API (Polling)

- **Endpoint:** `GET /api/v1/solo/result/{taskId}`
- **Description:** Main Server가 주기적으로(0.5s ~ 1s) 호출하여 작업 완료를 확인한다.
- **Response (Processing):** 위 3.1의 응답과 동일 (`status`: "PROCESSING")
- **Response (Completed):**JSON
    
    ```json
    {
      "success": true,
      "data": {
        "taskId": "task_stateless_xyz789",
        "status": "COMPLETED",
        "result": {
          "score": 85,
          "level": "A",
          "feedback": {
            "summarize": "완벽합니다.",
            "keyword": [],
            "facts": "오류 없음",
            "understanding": "매우 높음",
            "personalized": "지난번 실수했던 부분을 완벽히 이해하셨네요."
          }
        }
      },
      "error": null
    }
    ```
    
- **Response (Processing):**JSON
    
    ```json
    {
      "success": true,
      "data": {
        "taskId": "task_stateless_xyz789",
        "status": "PROCESSING", // "아직 계산 중이야!"
        "result": null
      },
      "error": null
    }
    ```
    

## 4. 모듈화로 기대되는 효과와 장점

1. **비용 최적화 (Cost Efficiency):** STT용 고성능 GPU(RunPod)를 상시 켜두지 않고, **Serverless(Case 1)** 방식을 적용함으로써 요청이 없을 때의 인프라 비용을 획기적으로 절감 가능.
2. **명확한 책임 소재 (Troubleshooting):**
    - 음성 인식 오류 $\rightarrow$ RunPod/Whisper 문제
    - 평가 내용 이상 $\rightarrow$ AWS EC2/Prompt 문제
    - 서버 접속 불가 $\rightarrow$ Spring Boot 문제
    - 위와 같이 문제 발생 시 원인 파악이 즉각적으로 가능.
3. **유연한 모델 교체:** 추후 Gemini 대신 GPT-4o로 교체하거나 Whisper 모델 버전을 올려도, Main Server의 코드(API 호출부)는 수정할 필요 없이 AI Server나 RunPod 설정만 변경하면 됨.

## 5. 설계의 서비스 시나리오 적합성 (Justification)

- **Main 중심 오케스트레이션의 적합성**

현재 아키텍처에서는 Main Server가 STT 결과(`userText`)를 DB에 저장하거나 로깅해야 하는 요구사항이 있을 수 있음. 따라서 AI Server가 STT를 숨어서 처리하는 것보다, **Main Server가 텍스트 데이터를 명시적으로 확보**하고 이를 다시 AI Server에 넘기는 구조가 데이터 정합성 관리 및 디버깅에 유리.
- **Polling 방식의 안정성**

Gemini 3 Pro와 같은 거대 모델은 응답 속도 변동폭이 큼. 이를 Main Server가 Connection을 계속 잡고 기다리는(Blocking) 구조는 위험하므로, **`taskId` 기반의 비동기 폴링**을 통해 Main Server의 스레드 점유를 방지하고 대규모 요청(챌린지 모드) 처리에 안정성을 더함.

<img width="4119" height="4207" alt="image" src="https://github.com/user-attachments/assets/051449aa-2c22-42d1-b3d4-6d2f41eb2464" />
