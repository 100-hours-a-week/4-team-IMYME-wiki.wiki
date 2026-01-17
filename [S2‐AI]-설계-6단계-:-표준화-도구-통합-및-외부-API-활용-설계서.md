# 표준화된 도구 통합 및 외부 API 활용 설계서 (v1.0)

## 1. 개요 (Overview)

본 프로젝트는 STT(음성 인식), LLM(추론/평가), Audio Gen(팟캐스트)이라는 이질적인 성격의 도구들을 통합해야 함. 각 도구는 실행 환경(RunPod Serverless, Google Cloud, 3rd Party API)과 과금 체계, 응답 속도가 모두 다름.

따라서, 우리는 특정 벤더(Google, AWS, RunPod)에 종속되지 않는 **추상화 계층(Abstraction Layer)**을 FastAPI 내부에 구현하여, 향후 모델 교체나 기능 확장이 용이하도록 설계.

---

## 2. 도구 및 서비스 통합 아키텍처 (Integration Diagram)

우리는 MCP의 개념을 차용하여, AI Server(FastAPI)를 **"Tool Gateway"**로 정의함. 메인 서버는 구체적인 모델(Gemini 3 Pro인지 Flash인지)을 알 필요 없이, 표준화된 인터페이스로 요청을 보냄.

### **구성 요소 및 역할**

1. **Main Server (Orchestrator)**
    - **역할:** 사용자 요청 관리, 상태 관리, 결제 및 알림.
    - **통신:** AI Server와 REST API로 통신. (비즈니스 로직 중심)
2. **AI Server (Tool Gateway / Adapter)**
    - **역할:** 외부 API 및 인프라의 차이를 감추는 **어댑터(Adapter)** 역할.
    - **구성:**
        - `STT Controller`: RunPod Serverless 관리 및 전처리.
        - `LLM Controller`: Gemini API 호출 및 프롬프트 주입.
        - `Audio Controller`: 팟캐스트 생성 API 관리.
3. **External Providers (Tools)**
    - **RunPod (Faster-Whisper):** GPU가 필요한 무거운 STT 연산 처리.
    - **Google Gemini:** 복잡한 추론(Pro) 및 고속 판정(Flash).
    - **Podcast Gen API:** 음성 합성 서비스.

---

## 3. 상용 API 및 도구 분석 (Analysis)

자체 구축(Self-hosted)과 상용 API(Commercial API) 사용의 장단점을 분석하여, 하이브리드 전략을 채택함.

### **A. 도구별 선정 전략 및 비용/성능 분석**

도구 (Tool) | 모델/서비스 | 유형 | 선정 이유 (Rationale) | 비용 및 제약 조건 분석
-- | -- | -- | -- | --
STT | Faster-Whisper | Self-hosted(RunPod) | [커스텀 최적화]CS 용어 인식을 위한 프롬프트 제어 및 Whisper 모델의 직접 튜닝이 필요함. | 비용: 초당 과금(Serverless). 대기 상태 비용 0원.성능: Cold Start(3~5초) 이슈 존재 → Pre-warming 전략으로 해결.제약: GPU 인스턴스 확보 필요.
LLM (Main) | Gemini 3 Pro | Commercial API | [고지능 추론]Solo/Challenge 모드에서 복잡한 논리 오류를 잡아내기 위해 자체 호스팅(LLaMA 등)보다 성능 우위. | 비용: 토큰당 과금. 자체 GPU 서버(A100) 유지보다 훨씬 저렴함.성능: 응답 속도 느림 → 비동기 처리 적합.제약: Rate Limit 존재 (Circuit Breaker 필요).
LLM (Sub) | Gemini 3 Flash | Commercial API | [초저지연]PVP 모드에서 실시간성을 보장하기 위해 가장 빠른 상용 모델 채택. | 비용: 매우 저렴 (Pro 대비 1/10 수준).성능: 낮은 Latency, 긴 Context Window.제약: 복잡한 추론 시 환각 가능성 (O/X 판정용으로만 사용).
Audio | Podcast Gen API | Commercial API | [특수 목적]TTS 및 대화 생성은 고비용 연산. 직접 구축 시 개발 리소스 과다 소요. | 비용: 생성 시간당 과금 (높음) → 프리미엄/보상 기능으로 제한.성능: 생성 시간 30초 이상 소요 → Polling 필수.

### **B. 자체 구축 vs API 사용 결정 기준**

- **STT:** 데이터 보안 및 **CS 도메인 특화(Fine-tuning/Prompting)**가 핵심 경쟁력이므로 **자체 구축(RunPod)**.
- **LLM/Audio:** 모델의 '지능'과 '생성 능력'은 빅테크의 API를 따라잡기 어려우며, 초기 트래픽 변동성을 고려할 때 **API 사용(Pay-as-you-go)**이 비용 효율적임.

---

## 4. 인터페이스 설계 및 모듈화 계획

MCP를 직접 도입하기보다는, **RESTful API 기반의 인터페이스 추상화**를 통해 확장성을 확보합니다. 이는 Python의 `Abstract Base Class (ABC)`와 `Pydantic`을 활용하여 구현.

### **A. 내부 모듈화 (Interface Design)**

FastAPI 내부에서 각 도구는 공통된 인터페이스를 상속받아 구현됩니다. 이를 통해 모델 변경 시 비즈니스 로직(Controller) 수정 없이 Provider만 교체 가능합니다.

```python
# [Design Pattern] Strategy Pattern for LLM Providers

from abc import ABC, abstractmethod

class LLMProvider(ABC):
    @abstractmethod
    async def generate_feedback(self, text: str, prompt: str) -> dict:
        """모든 LLM Provider는 이 메서드를 구현해야 함"""
        pass

class GeminiProProvider(LLMProvider):
    async def generate_feedback(self, text: str, prompt: str) -> dict:
        # Google GenAI SDK 호출 로직
        return {"model": "gemini-3.0-pro", "result": ...}

class GeminiFlashProvider(LLMProvider):
    async def generate_feedback(self, text: str, prompt: str) -> dict:
        # Flash 모델 호출 및 경량화된 로직
        return {"model": "gemini-3.0-flash", "result": ...}

# Factory Pattern으로 모드에 따른 Provider 주입
def get_llm_provider(mode: str) -> LLMProvider:
    if mode == "pvp":
        return GeminiFlashProvider()
    return GeminiProProvider()
```

### **B. 외부 호출 관리 (Governance)**

상용 API 호출 시 발생할 수 있는 문제를 방어하기 위해 **Resilience4j** 패턴(Java) 또는 Python 라이브러리를 활용한 래퍼(Wrapper) 설계.

1. **Circuit Breaker (차단기):**
    - External API 응답이 5초 이상 지연되거나 500 에러 연속 발생 시, 즉시 Fail 처리하거나 Fallback(캐싱된 데이터 반환) 모드로 전환.
2. **Retry Strategy (재시도):**
    - 일시적 네트워크 오류(Transient Error)에 대해 `Exponential Backoff`(지수 백오프) 방식으로 최대 3회 재시도.

---

## 5. 확장성 및 유지보수성 영향 분석

### **A. 확장성 (Scalability)**

- **Scale-Out 용이성:** AI Server(FastAPI)는 상태를 저장하지 않는(Stateless) 구조이므로, 트래픽 폭주 시 수평 확장이 매우 쉬움.
- **모델 유연성:** 향후 GPT-5나 Claude 4 등 더 좋은 모델이 나오더라도, `LLMProvider` 인터페이스만 새로 구현하면 기존 코드를 건드리지 않고 적용 가능.

### **B. 유지보수성 (Maintainability)**

- **관심사의 분리:** Main Server는 '게임 로직'에만 집중하고, AI Server는 '모델 제어'에만 집중하므로 디버깅 포인트가 명확해짐.
- **장애 격리:** 팟캐스트 생성 API가 죽어도, 핵심 기능인 채점(LLM) 서비스에는 영향을 주지 않음.

### **C. 비용 효율성 (Cost Efficiency)**

- **PVP 최적화:** PVP 모드에서 비싼 Pro 모델 대신 Flash 모델을 사용하도록 라우팅하여 토큰 비용을 90% 이상 절감합니다.
- **Serverless 활용:** STT 서버를 상시 띄워두지 않고 RunPod Serverless를 사용하여, 유휴 시간(새벽 등) 비용 없앰.

---

## 6. 결론 및 향후 계획

### **결론**

**Main Server 중심의 오케스트레이션**과 **FastAPI의 어댑터 패턴**을 통해 유연하고 안정적인 파이프라인을 설계함.

- **PVP:** 속도 중심 (Pre-warming + Gemini Flash)
- **Solo/Challenge:** 품질 중심 (Gemini Pro)
- **Common:** 자체 구축 STT와 상용 API의 조화

### **향후 로드맵 (Long-term)**

1. **Fallback Model 도입:** Gemini API 장애 시, 자체 호스팅된 소형 LLM(예: Gemma 2B)으로 자동 전환하는 로컬 Fallback 시스템 구현 예정.
2. **전용 MCP 서버 구축:** 서비스 규모가 커져 다양한 데이터 소스(DB, 문서 등)와 AI가 상호작용해야 할 경우, 정식 MCP 프로토콜을 도입하여 AI Agent 서비스로 고도화할 예정.