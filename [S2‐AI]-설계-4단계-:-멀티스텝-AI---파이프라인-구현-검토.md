## 1. 개요

본 서비스는 사용자의 음성(CS 지식 설명)을 입력받아 텍스트로 변환(STT)하고, 이를 평가(LLM)한 뒤, 최종적으로 학습 내용을 팟캐스트 형태(Audio Gen)로 변환하는 멀티모달 파이프라인을 가짐.

각 단계는 서로 다른 인프라(EC2, RunPod Serverless, External API)와 통신해야 하며, **모드(Solo/Challenge vs PVP)**에 따라 정확도와 속도라는 상충되는 목표를 달성해야 하므로 정교한 분기 처리와 파이프라인 설계가 필수적임.

---

## 2. 파이프라인 아키텍처 다이어그램

서비스 중심으로 작성.
<img width="1000" height="600" alt="Untitled diagram-2026-01-12-074030" src="https://github.com/user-attachments/assets/73bf9599-33fd-476b-b7bd-e037abfb52c2" />


---

## 3. 핵심 설계 및 문제 해결 방안

### A. PVP 모드 속도 최적화 및 Cold Start 해결

RunPod Serverless는 사용하지 않을 때 컨테이너가 내려가므로, PVP 진입 시 **Cold Start(초기 구동 지연, 약 3~5초 이상)**가 발생하면 사용자 경험이 크게 저하. 이를 해결하기 위해 **[매칭 시점 워밍업(Pre-warming)]**을 채택하였음.

- **전략:**
    - PVP 매칭이 시작되는 순간(사용자가 대기실 입장 or 매칭 버튼 클릭 시) Main Server가 RunPod에 **Dummy Request(Ping)**를 보냄. 사용자가 1분간 발화를 마치고 STT를 요청할 쯤에는 컨테이너가 이미 활성화(Warm) 상태가 되어있음.
- **결정 사항:**
    - **매칭 시작 시점에 비동기로 RunPod에 Wake-up 신호를 전송**하는 로직을 메인 서버에 구현.
    - LLM 모델은 속도가 빠른 `Gemini 3 Flash`를 사용하여 Latency를 최소화.

### B. LLM 서비스 (AI Expert)

- **Prompt Engineering:**
    - **Solo/Challenge (Gemini 3 Pro):** "당신은 엄격한 CS 면접관입니다. 사용자의 설명에서 기술적 오류, 누락된 핵심 키워드, 논리적 비약을 상세히 분석하고 100점 만점으로 점수를 매기세요."
    - **PVP (Gemini 3 Flash):** "당신은 스피드 퀴즈 판정단입니다. 다음 설명이 해당 CS 키워드의 핵심을 뚫었는지 O/X로 판단하세요."

### C. 팟캐스트 생성 파이프라인 (Backend & AI)

- 흐름: 
1. AI Server가 Gemini 3 Pro를 통해 STT 원문과 피드백을 바탕으로 **'두 진행자의 대화 스크립트'**를 생성 (JSON 형태: Speaker A/B).
    
    2.  생성된 스크립트를 Podcast Gen AI API에 전달하여 오디오 생성.
    
    3.  생성된 오디오 URL 반환.
    
- **비동기 처리:** 팟캐스트 생성은 시간이 오래 걸리므로(수십 초~분), Main Server는 요청만 보내고 사용자에게는 "생성 시작" 알림을 준 뒤, 완료 시 Push 알림이나 Polling 방식으로 결과를 전달해야 함.

### **D. 파이프라인 전략**

(Langchain(STT & LLM) vs **Main Server Orchestration)**
• 검토 배경:
STT(음성 인식)와 LLM(피드백 생성)을 순차적으로 호출해야 하는 상황에서, ① AI 서버 내부에서 LangChain을 통해 STT-LLM을 하나의 체인으로 통합하는 방식과 ② 메인 서버가 STT와 LLM을 각각 호출하여 조율(Orchestration)하는 방식을 비교 분석.

비교 항목 | ① LangChain 통합 체인 (Rejected) | ② 메인 서버 오케스트레이션 (Adopted)
-- | -- | --
UX (사용자 경험) | STT와 LLM 처리가 모두 끝날 때까지 사용자는 대기해야 함. (체감 지연 시간 2배 증가, "Black Box" 현상) | [우수] STT 완료 즉시 텍스트를 먼저 사용자에게 보여주어 시각적 피드백 제공 가능. 이후 LLM 피드백 로딩.
안정성 (Timeout) | RunPod(STT)와 Gemini(LLM)의 지연 시간이 합산되어 HTTP 타임아웃 발생 위험 높음. | [우수] 각 단계별로 타임아웃 및 재시도(Retry) 정책을 독립적으로 설정 가능.
에러 핸들링 | 파이프라인 중간 실패 시 원인 파악 및 부분 응답 처리가 까다로움. | [우수] "STT는 성공했으나 분석 실패" 등의 상황에서 STT 결과라도 저장/반환하는 유연한 대처 가능.
PVP 적합성 | 전체 응답이 올 때까지 프로세스가 블로킹되어 실시간 대결의 긴박감을 저해함. | [우수] STT 결과가 나오자마자 상대방에게 전송하는 등 병렬 프로세스 처리가 용이함.

### E. STT text 생성 전략

(프레임워크 도입 vs 커스텀 파이프라인)

STT의 핵심 목표인 CS 전문 용어의 정확한 인식과 빠른 응답을 동시에 달성하기 위해 전처리가 필수적. ①범용 프레임워크 사용과 ②커스텀 파이프라인 방식을 비교 분석.


비교 항목 | Option A: 범용 프레임워크 사용(예: LangChain Audio Loaders, Transformers Pipeline) | Option B: 커스텀 파이프라인 (채택)(FFmpeg + Silero VAD + Faster-Whisper)
-- | -- | --
추론 엔진 최적화 | 대부분 표준 OpenAI Whisper 구현체를 래핑(Wrapping)하여 사용함. CTranslate2 같은 가속화 엔진 적용이 어렵거나 제한적임. | [우수] Faster-Whisper 라이브러리를 직접 사용하여, 정확도 손실 없이 추론 속도를 4배 이상 향상시킴.
파라미터 제어력 | initial_prompt, beam_size 등의 세부 하이퍼파라미터를 동적으로 주입하기 까다롭거나 인터페이스가 막혀있는 경우가 많음. | [우수] CS 도메인 정확도를 위해 필수적인 **initial_prompt**를 모든 요청에 강제로, 유연하게 주입 가능함.
전처리 효율성 | 오디오 로딩 및 전처리 과정에서 불필요한 추상화 계층을 거치며 오버헤드(Overhead) 발생. | [우수] Silero VAD와 FFmpeg를 직접 제어하여, 무음 구간을 물리적으로 제거한 '알짜' 데이터만 STT 엔진에 전송 (전송량 최소화).
유지보수성 | 프레임워크 버전 의존성이 높고, 특정 오디오 포맷 오류 시 대응이 어려움. | 각 모듈(전처리/STT)이 독립적이어서 엔진 교체나 로직 수정이 자유로움.

### **F. LLM 채점 및 피드백 생성 전략**

**(Single-shot** vs Multi-step)
• 검토 배경:
LLM이 사용자 답변을 채점하고 피드백을 생성할 때, ① 논리적 단계별로 여러 번 모델을 호출하는 '멀티스텝 체인(Chain-of-Thought via API calls)' 방식과 ② 정교한 프롬프트로 한 번에 결과를 받는 '단일 단계 생성(Single-shot Generation)' 방식을 비교 분석.

비교 항목 | ① 멀티스텝 체인 (Multi-step)(예: 사실 검증 → 점수 산출 → 피드백 작성 순차 호출) | ② 단일 단계 생성 (Single-shot)(예: "이 기준에 맞춰 JSON으로 점수와 피드백을 줘" 1회 호출)
-- | -- | --
속도 (Latency) | 단계마다 API 호출이 발생하여 응답 시간이 $N$배로 증가함. (치명적 단점) | [우수] 1번의 API 호출로 끝나므로 사용자 대기 시간이 최소화됨.
비용 (Cost) | 이전 단계의 문맥(Context)을 계속 다음 단계로 넘겨야 하므로 토큰 사용량이 급증함. | [우수] 필요한 텍스트만 1회 전송하므로 비용 효율적임.
일관성 | 단계가 나뉠수록 앞 단계의 오류가 뒷 단계로 전파될 위험이 있음. | [양호] Gemini 1.5 Pro/Flash 모델의 컨텍스트 창(Context Window)이 충분히 크므로 한 번에 처리 가능.
구현 복잡도 | 상태 관리(State Management)가 필요하며 코드가 복잡해짐. | [우수] 프롬프트 엔지니어링만 잘하면 코드는 매우 단순함.
## 4. 구현 코드 예시 (Pseudo Code)

### [AI Server] FastAPI - 모델 라우팅 및 프롬프트 관리

```python
import os
from enum import Enum
from fastapi import FastAPI, HTTPException, Path
from pydantic import BaseModel, Field

app = FastAPI()

# 1. URL Path Validation을 위한 Enum 정의
class GameMode(str, Enum):
    SOLO = "solo"
    PVP = "pvp"
    CHALLENGE = "challenge"

# 2. Request Body 정의 (Mode는 URL에 있으므로 제거)
class SubmitRequest(BaseModel):
    text: str = Field(..., description="STT로 변환된 사용자 발화 텍스트")
    keyword: str = Field(..., description="학습 중인 CS 키워드")

# --- [Service Layer: 로직 분리] ---

async def process_pvp_mode(text: str, keyword: str):
    """
    [PVP 모드] 속도 최우선 -> Raw SDK 사용, 가벼운 모델
    모델: Gemini 1.5 Flash (User's concept: Gemini 3 Flash)
    """
    # 실제로는 genai.GenerativeModel('gemini-1.5-flash') 사용
    # 복잡한 파싱 없이 텍스트 스트림을 바로 반환하거나 단순 스플릿 사용
    system_prompt = "CS 키워드 설명 대결 중. 핵심 포함 여부(O/X)와 이유를 1줄로 요약해."
    
    # (Mockup) 실제 API 호출 대체 코드
    # response = await model_flash.generate_content_async(...)
    return {
        "mode": "pvp",
        "result": "O", # or X
        "feedback_detail": {
            "summary": "프로세스는 ...",
            ...
        }
    }

async def process_learning_mode(text: str, keyword: str, mode: str):
    """
    [SOLO / CHALLENGE 모드] 정확도 및 구조화 최우선 -> LangChain 사용
    모델: Gemini 1.5 Pro (User's concept: Gemini 3 Pro)
    """
    # LangChain의 PydanticOutputParser를 사용하여 엄격한 JSON 구조 보장
    system_prompt = "당신은 꼼꼼한 CS 면접관입니다. 상세 피드백과 100점 만점 점수를 부여하세요."
    
    # (Mockup) 실제 LangChain Chain.invoke 대체 코드
    return {
        "mode": mode,
        "score": 85,
        "feedback_detail": {
            "summary": "프로세스는 ...",
            ...
        }
    }

# --- [Controller Layer: 엔드포인트 정의] ---

@app.post("/{mode}/submit")
async def submit_feedback(
    req: SubmitRequest, 
    mode: GameMode = Path(..., description="게임 모드 (solo, pvp, challenge)")
):
    """
    사용자의 답변을 제출받아 AI 피드백을 반환합니다.
    URL: POST /solo/submit, /pvp/submit, /challenge/submit
    """
    
    # 1. PVP 모드 (Fast Track)
    if mode == GameMode.PVP:
        return await process_pvp_mode(req.text, req.keyword)
    
    # 2. Solo / Challenge 모드 (Detailed Track)
    elif mode in [GameMode.SOLO, GameMode.CHALLENGE]:
        return await process_learning_mode(req.text, req.keyword, mode.value)
    
    # 3. 예외 처리 (Enum 덕분에 거의 발생 안 함)
    else:
        raise HTTPException(status_code=400, detail="Invalid Mode")

# 팟캐스트 생성 (기존 유지, 필요한 경우 URL 구조 통일 가능)
@app.post("/podcast/generate")
async def create_podcast_content(stt_text: str, feedback: str):
    # ... (기존 로직 동일)
    return {"status": "generating", "message": "Podcast generation started"}
```

---

## 5. 사용 모델 및 도구 목록 (Specifications)

구분 | 도구/모델명 | 역할 및 선정 이유
-- | -- | --
STT | Faster-Whisper (RunPod) | [오픈 소스] S3 URL 기반의 고성능 음성 인식. 한국어 CS 용어 인식을 위해 prompt, fine-tuning 필수.
LLM (Main) | Gemini 3 Pro | [정확도] Solo/Challenge 모드용. 복잡한 CS 개념의 오류를 정확히 짚어내기 위해 높은 추론 능력이 필요.
LLM (Sub) | Gemini 3 Flash | [속도] PVP 모드용. 긴 Context Window와 빠른 토큰 생성 속도로 실시간 대결의 지연 시간을 최소화.
GenAI | Podcast Gen AI API | [재미 요소] 텍스트 피드백을 두 화자의 자연스러운 대화형 오디오로 변환하여 학습 보상 제공.
Infra | AWS S3 | [스토리지] 대용량 음성 파일을 서버가 직접 받지 않고 URL로 처리하여 메인 서버 부하 감소 및 I/O 최적화.
Framework | Spring Boot / FastAPI | [역할 분리] 비즈니스 로직/DB 관리(안정성)와 AI 모델 서빙(유연성, Python 생태계)의 장점을 결합.

