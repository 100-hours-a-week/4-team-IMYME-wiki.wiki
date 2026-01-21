## 1. 설계 배경 및 목적
본 프로젝트의 핵심 기능인 'AI 기반 음성 분석 및 피드백'은 대용량 오디오 데이터 처리, STT(Speech-to-Text)와 TTS(Podcast Generation) 변환, 그리고 LLM(Large Language Model)의 추론 과정이 포함됨.

이러한 무거운 연산 작업(Heavy Computing Tasks)을 안정적으로 서비스하기 위해 다음과 같은 이유로 표준화된 API 인터페이스를 설계하였음.

### 1.1. 서비스와 모델의 결합도 감소
클라이언트(앱/웹)가 AI 모델의 복잡한 내부 로직(전처리, 추론, 후처리)을 알 필요가 없도록 **관심사를 분리(Separation of Concerns)**.

이를 통해 모델이 변경되거나 업데이트되더라도, 클라이언트 코드는 수정할 필요 없이 API 명세만 유지하면 되는 유연한 아키텍처를 확보.

### 1.2. 비동기 처리를 통한 사용자 경험(UX) 보호
AI 모델의 추론 시간은 입력 데이터의 길이나 서버 부하에 따라 가변적.

클라이언트가 응답을 받을 때까지 무한정 대기(Blocking)하는 것을 방지하기 위해, 제출(POST)과 조회(GET)를 분리한 비동기 폴링(Asynchronous Polling) 패턴을 채택.

이는 사용자가 앱이 멈춘 것처럼 느끼지 않게 하고, 진행 상황(PENDING, PROCESSING)을 시각적으로 제공할 수 있게 됨.

### 1.3. 모드별 트래픽 특성 최적화
Solo 모드: 개인화된 피드백의 정합성 보장.

PvP 모드: 실시간 경쟁을 위한 두 사용자 간의 상태 동기화.

Challenge 모드: 특정 시간대 트래픽 폭주(Spike Traffic)에 대비한 대규모 집계 및 캐싱 전략.

각 모드의 트래픽 성격이 다르므로, 범용 API 하나로 처리하지 않고 모드별 전용 엔드포인트를 설계하여 유지보수성과 확장성을 극대화함.

### 1.4. API정리
[google sheets](https://docs.google.com/spreadsheets/d/1rJQWxRfvz-8FOcsuIFUVsdjQhSy-2x8I9h03AHU-J_8/edit?gid=0#gid=0)

## 2. [공통] 유틸리티 API (Common Utilities)

모든 모듈에서 공통으로 사용하는 기능을 분리함.

## 2. [공통] 유틸리티 API (Common Utilities)

모든 모듈에서 공통으로 사용하는 기능을 분리함.

### 2.0. [Infra] GPU 인스턴스 워밍업 (v1 Serverless 전용)

**목적:** Serverless 환경의 Cold Start 문제를 해결하기 위한 임시 조치. v2(상시 가동 서버)에서는 없어짐.

- **URL:** `/api/v1/gpu/warmup`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body:** (비움)

**Payload 예시:**


```json
{}
```

**Response (HTTP 202 OK)**

```json
{
  "success": true,
  "data": {
    "status": "WARMING_UP"
  },
  "error": null
}
```

### 2.1. 음성 텍스트 변환 (STT)

**S3 Presigned URL** 접근 가능한 오디오 파일 경로를 받아 텍스트를 반환하는 **순수 함수형 API**. Solo, PvP, Challenge 모두 이 API를 Step 1에서 호출.

- **URL:** `/api/v1/transcriptions`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Parameters (Body)**

Name | Type | Required | Description
-- | -- | -- | --
audioUrl | String | ✅ | 접근 가능한 오디오 파일 경로 (S3 Presigned URL)

**Payload 예시:**

```json
{
  "audioUrl": "https://s3.ap-northeast-2.amazonaws.com/my-bucket/audio/user_123_uuid.mp3?Expires=..."
}
```

**Response (HTTP 200 OK)**

```json
{
  "success": true,
  "data": {
    "text": "프로세스는 실행 중인 프로그램입니다."
  },
  "error": null
}
```

### 2.2. 에러 및 예외 상황 (Exception Spec)

**POST `/transcriptions` (Step 1)**


HTTP Code | Error Code | 발생 상황
-- | -- | --
400 | INVALID_URL | 잘못된 URL 형식이거나 접근할 수 없는(만료된) 링크
400 | UNSUPPORTED_FORMAT | 지원하지 않는 오디오 포맷 (mp3, wav, m4a 외)
500 | DOWNLOAD_FAILURE | URL에서 파일을 다운로드하는 중 에러 발생
500 | STT_FAILURE | Whisper 변환 엔진 내부 오류
403 | SUBMISSION_CLOSED | (챌린지) 마감 시간(22:10) 이후


<h2>3. Solo 모드 API 명세서 (v1.01)</h2>
<h3>3.1. 아키텍처 흐름도 (Architecture Flow)</h3>
<ol>
<li><strong>[Step 1] STT 변환:</strong> (동기) 녹음 파일 전송 → <strong>즉시 텍스트 반환</strong></li>
<li><strong>[Step 2] 분석 요청:</strong> (비동기) 텍스트 + 학습 데이터 전송 → <strong>접수증(taskId) 발급 (202 Accepted)</strong></li>
<li><strong>[Step 3] 결과 조회:</strong> (폴링) <code>taskId</code>로 주기적 확인 → <strong>최종 피드백 반환</strong></li>
</ol>
<hr>
<h3>3.2. 공통 응답 구조</h3>

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

### 3.3. [Step 1] 심층 분석 요청 (Async - 202)

텍스트와 방대한 문맥 데이터를 받아 작업을 큐(Queue)에 넣고, **즉시 202 응답**.

- **URL:** `/api/v1/solo/submissions`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request (Body)**
<p>DB 조회 없이 모든 판단 기준을 메인서버가 보내줌.</p>

Name | Type | Required | Description
-- | -- | -- | --
userText | String | ✅ | Step 1에서 받은(혹은 수정한) 텍스트
criteria | Object | ✅ | 정답지 및 모델 가이드 (JSON)
history | Array | ✅ | 이전 피드백 기록 (JSON)

**Payload 예시:**

```json
{
  "userText": "프로세스는 실행 중인 프로그램이고...",
  "criteria": {
    "keyword": "Process",
    "modelAnswer": "..."
  },
  "history": [
    { "round": 1, "feedback": "...", "score": 50 },
    { "round": 2, "feedback": "...", "score": 60 },
    { "round": 3, "feedback": "...", "score": 90 }
  ]
} 
```

**Response (HTTP 202 Accepted)**

AI서버는 "알겠어, 작업 큐에 넣었으니 이 번호표(`taskId`) 가지고 기다려."라고 응답.

```json
{
  "success": true,
  "data": {
    "taskId": "task_stateless_xyz789", // 결과 조회용 티켓
    "status": "PENDING",
    "message": "분석 작업이 시작되었습니다. 잠시만 기다려주세요."
  },
  "error": null
}
```

---

### 3.4. [Step 2] 분석 결과 조회 (Polling)

클라이언트는 `taskId`를 가지고 결과가 나올 때까지 주기적으로 확인.

- **URL:** `/api/v1/solo/submissions/{taskId}`
- **Method:** `GET`

### **Response (HTTP 200 OK)**

**Scenario A: 아직 분석 중 (Processing)**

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

Scenario B: 분석 완료 (Completed)

Redis(임시 저장소)에서 결과를 꺼내줌.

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

---

### 3.5. 에러 및 예외 상황 (Exception Spec)

<strong>POST <code>/analyze</code> (Step 2)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
400 | MISSING_CONTEXT | userText 또는 criteria 누락
400 | INVALID_JSON | JSON 형식이 깨짐


<strong>GET <code>/result</code> (Step 3)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
404 | TASK_NOT_FOUND | taskId가 없거나 만료됨 (Redis TTL 경과)

<h3><strong>3.6. 비동기 작업 실패 (Logic Failure)</strong></h3>
<p>통신은 성공(200 OK)했지만, AI 모델 내부 사정으로 실패한 경우.</p>

Fail Reason | 설명 | 사용자 안내 메시지
-- | -- | --
TEXT_TOO_SHORT | 텍스트가 너무 짧음 (예: "음...") | "내용이 너무 짧아 분석할 수 없습니다."
FILTERED_CONTENT | 부적절한 단어 포함 | "부적절한 내용이 감지되었습니다."
LLM_TIMEOUT | Gemini 응답 시간 초과 | "AI 응답 시간이 초과되었습니다. 다시 시도해주세요."

## 4.PvP 모드 API 명세서 (v1.01)

### 4.1. 아키텍처 및 프로세스 흐름

공정성을 위해 **"텍스트 수정"은 불가능**하지만, **"제출 여부 결정(Confirm)"**은 가능하도록 단계 분리.

1. **[Step 1] 단순 변환 (Preview):** 녹음 파일 전송 → 텍스트로 변환하여 보여줌. (사용자가 확인: 오인식 심하면 재녹음)
2. **[Step 2] 최종 제출 (Submit):** 확정된 **오디오 파일**을 전송. (텍스트 변조 방지를 위해 오디오를 다시 보냄)
3. **[Step 3] 결과 조회 (Polling):** 두 명의 데이터가 모이면 AI 분석 시작 → 결과 반환.

---

### 4.2. 공통 응답 구조

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

---

### 4.3. [Step 1] PvP 대결 제출 (Submit - Text Only)

- **URL:** `/api/v1/pvp/rooms/{roomId}/submissions`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Parameters (Body)**
<p><code>userText</code>(String)를 받음.</p>

Name | Type | Required | Description
-- | -- | -- | --
userId | String | ✅ | 사용자 ID
userText | String | ✅ | Step 1에서 변환된 텍스트 (최종 답안)
criteria | Object | ✅ | 채점 기준 및 정답지 (JSON)

**Payload 예시:**

```json
{
  "userId": "user_pvp_123",
  
  "userText": "프로세스는 실행 중인 프로그램이며, 각각 독립된 메모리 영역을 가집니다.",
  
  "criteria": {
    "keyword": "process",
    "modelAnswer": "프로세스는 운영체제로부터 자원을 할당받는 작업의 단위로, 실행 중인 프로그램을 의미합니다."
  }
}
```

**Response (HTTP 202 Accepted)**

서버는 텍스트를 받아 Redis에 `WAITING` 상태로 저장.

```json
{
  "success": true,
  "data": {
    "submissionId": "sub_pvp_123",
    "status": "SUBMITTED",
    "message": "제출되었습니다. 상대방을 기다리는 중입니다."
  },
  "error": null
}
```

---

### 4.4. [Step 2] PvP 결과 및 상태 조회 (Polling)

주기적으로 상태를 조회. 서버(Redis)에 두 명의 제출이 모두 확인되면 AI 분석(`PROCESSING`)이 시작.

- **URL:** `/api/v1/pvp/rooms/{roomId}/result`
- **Method:** `GET`
- **Query Params:** `?userId={myId}`

**Response (HTTP 200 OK)**

Scenario A: 대기 중 (Waiting)

나는 제출했고, 상대방을 기다리는 중.

```json
{
  "success": true,
  "data": {
    "roomId": "room_1234",
    "status": "WAITING_OPPONENT",
    "result": null,
    
    "my": {
      "submitted": true,
      // 최종 인식된 텍스트 (Step 1에서 본 것과 동일함)
      "text": "프로세스는 실행 중인 프로그램입니다." 
    },
    "opponent": {
      "submitted": false 
    }
  },
  "error": null
}
```

Scenario B: 분석 완료 (Completed)

두 명의 텍스트를 AI가 비교하여 승자와 패자를 가린 상태.

```json
{
  "success": true,
  "data": {
    "roomId": "room_1234",
    "status": "COMPLETED",
    "result": "user_my_id", // 내가 승리 (또는 user_opponent_id)
    
    // [핵심] 비교 분석 결과 (양쪽 데이터를 종합하여 생성됨)
    "winning_reason": "회원님은 'PCB'의 역할을 정확히 설명했지만, 상대방은 해당 개념을 누락하여 논리적 완결성에서 앞섰습니다.",

    // [나의 상세 피드백]
    "my": {
      "score": 90,
      "text": "프로세스는 실행 중인 프로그램이며 PCB를 가집니다.",
      "feedback": {
        "summarize": "핵심 개념을 잘 전달했습니다.",
        "keyword": ["PCB", "실행 중인 프로그램"],
        "facts": "정확함",
        "understanding": "매우 높음",
        // ★ 상대방과의 비교 (Comparative Feedback)
        "personalized": "상대방은 '스레드'와 혼동하는 모습을 보였으나, 회원님은 둘의 차이를 명확히 구분했습니다. 아주 훌륭한 답변입니다."
      }
    },

    // [상대방 정보] (상대방 답안 벤치마킹)
    "opponent": {
      "userId": "user_opponent",
      "score": 60,
      "text": "프로세스는 메모리를 공유하는 것입니다." // 상대방의 오답 내용
    }
  },
  "error": null
}
```

---

### 4.5. 예외상황 및 오류코드

<strong>POST <code>/submissions</code> (Step 2)</strong>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
403 | FORBIDDEN_USER | 방 참가자가 아님 | 로비로 이동
409 | ALREADY_SUBMITTED | 이미 제출됨 | "이미 제출되었습니다"
409 | GAME_FINISHED | 타임아웃 종료 후 제출 | "대결 시간이 종료되었습니다"


<strong>GET <code>/result</code> (Step 3)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
404 | ROOM_NOT_FOUND | 방 정보 소실 (TTL 만료)

<hr>
<h3>4.6. 비동기 로직 상태 (Status Flow)</h3>

Status | Trigger | 설명
-- | -- | --
WAITING_OPPONENT | Count == 1 | 한 명만 제출함. Redis 대기.
PROCESSING | Count == 2 | 두 번째 제출 도착 시. 두 텍스트를 합쳐 LLM 요청.
COMPLETED | LLM Recv | AI 분석 완료. 결과 반환.


## 5.Challenge 모드 API 명세서 (v1.01)

### 5.1. 아키텍처 흐름 (Architecture Flow)

대용량 트래픽 처리를 위해 **[STT 변환]**과 **[데이터 제출]**을 분리.

1. **[Step 1] STT 변환 (Sync):** 오디오 전송 → 텍스트 반환 (사용자 확인용).
2. **[Step 2] 챌린지 제출 (Async):** 확정된 텍스트 전송 → **제출 완료 (202 Accepted)**.
3. **[Step 3] 결과 발표 (Batch):** 마감(22:30) 후 일괄 집계된 랭킹 조회.

---

### 5.2. 공통 응답 구조

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

### 5.3. [Step 1] 챌린지 제출 (Submit)

사용자의 음성 텍스트를 최종 제출.

- **URL:** `/api/v1/challenges/{challengeId}/submissions`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Parameters (Body)**

<p>서명(<code>signature</code>) 필드가 삭제되었습니다.</p>

Name | Type | Required | Description
-- | -- | -- | --
userId | String | ✅ | 사용자 ID
userText | String | ✅ | Step 1에서 변환된 텍스트 (최종 답안)
criteria | Object | ✅ | 채점 기준 및 정답지 (JSON)

**Payload 예시:**

```json
{
  "userId": "challenger_king_99",
  
  "userText": "데드락은 프로세스들이 서로 자원을 점유한 상태에서 상대방의 자원을 기다리며 무한히 대기하는 상태입니다. 발생 조건으로는 상호 배제, 점유 대기, 비선점, 순환 대기가 있습니다.",
  
  "criteria": {
    "keyword" : "deadlock",
    "modelAnswer": "데드락이란 둘 이상의 프로세스가 서로 상대방이 점유한 자원을 기다리며 무한정 대기하는 교착 상태를 말합니다. 발생 필요 조건은 상호 배제, 점유 대기, 비선점, 순환 대기 4가지이며 이 중 하나라도 충족되지 않으면 데드락은 발생하지 않습니다."
  }
}
```

**Response (HTTP 202 Accepted)**

```json
{
  "success": true,
  "data": {
    "challengeId": "20240105_earth",
    "status": "SUBMITTED",
    "message": "제출되었습니다. 22:30에 결과가 공개됩니다."
  },
  "error": null
}
```
### 5.4. [Step 2] 챌린지 결과 및 랭킹 조회 (Result)

집계 시간(22:30) 이후, 랭킹을 조회합니다. **1등과 나머지(2,3등)의 데이터 구조가 다름!**

- **URL:** `/api/v1/challenges/{challengeId}/results`
- **Method:** `GET`
- **Query Params:** `?userId={myId}`

**Response (HTTP 200 OK)**

**Scenario A: 집계 중 (Calculating) - 22:10 ~ 22:30**

```json
{
  "success": true,
  "data": {
    "challengeId": "20260105_process",
    "status": "CALCULATING",
    "message": "채점 중입니다. (22:30 공개 예정)",
    "topRanker": null,
    "my_result": null
  },
  "error": null
}
```

**Scenario B: 집계 완료 (Completed) - 22:30 이후**

```json
{
  "success": true,
  "data": {
    "challengeId": "20260105_process",
    "status": "COMPLETED",
    
    // [명예의 전당] 1위 ~ 3위
    "topRanker": [
      {
        "rank": 1,
        "userId": "AI마스터", // 닉네임
        "score": 98,
      },
      { 
        "rank": 2, 
        "userId": "스피킹고수", 
        "score": 95
        // 2등은 텍스트/코멘트 없음 (null 또는 필드 생략)
      },
      { 
        "rank": 3, 
        "userId": "도전왕", 
        "score": 92
        // 3등은 텍스트/코멘트 없음
      }
    ],

    // [나의 결과]
    "my_result": {
      "rank": 154,
      "score": 75,
      "text": "프로세스는 실행 중인 프로그램입니다.", // 내가 제출한 텍스트
      
      // 상세 피드백
      "feedback": {
        "summarize": "정의에 대해서만 설명함.",
        "keyword": ["온실가스", "탄소중립"], 
        "facts": "오개념 없음",
        "understanding": "기본 숙지함",
        
        // ★ 1등과의 비교 피드백 (Personalized)
        "personalized": "1위 유저는 'PCB'와 '문맥 교환'의 관계까지 설명했습니다. 회원님도 구조적인 특징을 더하면 더 높은 점수가 가능합니다."
      }
    }
  },
  "error": null
}
```

---

### 5.5. 예외상황 및 오류코드

<p><strong>POST <code>/submissions</code> (Step 2)</strong></p>

HTTP Code | Error Code | 발생 상황 
-- | -- | -- 
403 | SUBMISSION_CLOSED | 마감 시간(22:10) 이후 
409 | ALREADY_SUBMITTED | 중복 제출 


<p><strong>GET <code>/results</code> (Step 3)</strong></p>

HTTP Code | Error Code | 발생 상황
-- | -- | --
404 | RESULT_NOT_FOUND | 집계 데이터 누락

<h3>5.6. 챌린지 진행 상태 (Status Lifecycle)</h3>

Status | 시간대 | 의미 
-- | -- | -- 
OPEN | 22:00 ~ 22:10 | 제출 가능 시간 
CALCULATING | 22:10 ~ 22:30 | 제출 마감, 집계 중 
COMPLETED | 22:30 ~ | 집계 완료, 결과 공개 
NOT_PARTICIPATED | 22:30 ~ | 미참여 유저 접속 




<h2>6. AI 팟캐스트 생성 API 명세서 (v1.01)</h2>
<h3>6.1. 아키텍처 흐름 (Architecture Flow)</h3>
<ol>
<li><strong>생성 요청 (Async):</strong> 클라이언트가 <strong>[피드백]</strong> 데이터를 전송 → 서버가 <code>podcastId</code> 발급 (202 Accepted).</li>
<li><strong>작업 처리 (Background):</strong> 서버는 받은 데이터를 바탕으로 대본 작성(LLM) → 음성 합성(TTS) 수행.</li>
<li><strong>결과 조회 (Polling):</strong> <code>podcastId</code>로 진행률 확인 및 최종 MP3 다운로드.</li>
</ol>
<hr>
<h3>6.2. 공통 응답 구조</h3>

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```


<hr>
<h3>6.3. 팟캐스트 생성 요청 (Create)</h3>
<p>DB를 조회하지 않으므로, 팟캐스트 생성에 필요한 **모든 재료(Context)**를 Body에 담아 보냄.</p>
<ul>
<li><strong>URL:</strong> <code>/api/v1/podcasts</code></li>
<li><strong>Method:</strong> <code>POST</code></li>
<li><strong>Content-Type:</strong> <code>application/json</code></li>
</ul>
<p><strong>Request Parameters (Body)</strong></p>
<p>기존의 <code>cardId</code> 대신 <code>podcastContext</code> 객체가 핵심.</p>

Name | Type | Required | Description
-- | -- | -- | --
userId | String | ✅ | 사용자 ID (파일 경로 생성용)
podcastContext | Object | ✅ | 팟캐스트 대본 생성에 필요한 학습 데이터 (아래 상세)

**Payload 예시:**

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

**Response (HTTP 202 Accepted)**

서버는 데이터를 받아 작업 큐(Queue)에 넣고 즉시 응답.

```json
{
  "success": true,
  "data": {
    "podcastId": "podcast_stateless_abc123", // 결과 조회용 ID
    "status": "QUEUED",
  },
  "error": null
}
```

---

### 6.4. 팟캐스트 생성 상태 및 결과 조회 (Polling)

기존과 동일하게 `podcastId`를 통해 진행 상황을 확인.

- **URL:** `/api/v1/podcasts/{podcastId}`
- **Method:** `GET`
- **Content-Type:** `application/json`

**Response (HTTP 200 OK)**

**Scenario A: 생성 중 (Generating)**

```json
{
  "success": true,
  "data": {
    "podcastId": "podcast_stateless_abc123",
    "status": "TTS_PROCESSING", // 진행 상태 (SCRIPTING -> TTS_PROCESSING)
    "result": null
  },
  "error": null
}
```

**Scenario B: 생성 완료 (Completed)**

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

---

### 6.5. 예외 상황 및 오류 코드
<p><strong>POST 요청 (생성 시)</strong></p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드
-- | -- | -- | --
400 | MISSING_CONTEXT | podcastContext 또는 필수 필드(userText, aiFeedback) 누락 | "학습 데이터가 부족하여 팟캐스트를 만들 수 없습니다."
400 | TEXT_TOO_SHORT | userText가 너무 짧아 대본 생성 불가 | "학습 내용이 너무 짧습니다."
500 | QUEUE_ERROR | 작업 큐(Redis) 접속 실패 | "일시적인 오류입니다. 잠시 후 다시 시도해주세요."


<p><strong>GET 요청 (조회 시)</strong></p>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
404 | PODCAST_NOT_FOUND | podcastId가 없거나 TTL 만료 | "파일을 찾을 수 없습니다."


<h3>6.6. 비동기 로직 상태 (Status Flow)</h3>

Status | 의미 | 비고
-- | -- | --
QUEUED | 요청 접수 및 대기열 등록 | -
SCRIPTING | LLM이 podcastContext를 읽고 대본 작성 중 | "대본 쓰는 중..."
TTS_PROCESSING | 작성된 대본을 오디오로 변환 중 | "녹음 중..." (가장 오래 걸림)
COMPLETED | 생성 완료 (MP3 업로드 끝) | 재생 가능
FAILED | 시스템 오류로 생성 실패 | -


## 7. 평가 지식 업데이트 API

이 섹션의 API들은 클라이언트(앱)가 호출하지 않음. **Main Server(Spring Boot)**가 데이터의 주체로서 매일 자정(00:00) 배치 작업(Batch Job)을 통해 **AI Server(FastAPI)**를 호출하는 S2S(Server-to-Server) API.

### 🔄 프로세스 흐름

우수한 피드백 안에는 그에 대한 지식들이 내재 되어있기 때문에 이를 평가 지식 업데이트에 활용.

1. **Selection:** Main Server가 오늘 쌓인 `CardHistory` 중 95점 이상인 **우수 피드백**을 조회.
2. **Refinement (API 7.1):** 우수 피드백(Raw)을 AI에게 보내 **'지식 후보(Candidate)'**로 정제하고 벡터화.
3. **Search (Internal):** Main Server는 반환받은 후보의 벡터를 사용해 `knowledge_store`(Postgres)에서 **유사한 기존 지식(Similars)**을 검색.
4. **Evaluation (API 7.2):** '후보'와 '유사한 기존 지식'을 AI에게 보내 **비교/판단**을 요청.
5. **Execution:** AI의 판단(`INSERT`, `MERGE`, `REPLACE`, `IGNORE`)에 따라 Main Server가 DB를 업데이트.

---

### 7.1. [Batch] 지식 후보 정제 및 벡터화 (Refine Candidates)

여러 건의 우수 피드백(Raw Data)을 RAG에서 사용할 수 있는 깔끔한 **지식 후보군(Candidate)**으로 변환하고, 검색을 위한 **임베딩 벡터**를 생성.

- **URL:** `/api/v1/knowledge/candidates/batch`
- **Method:** `POST`
- **Content-Type:** `application/json`
- **Description:** "칭찬"이나 "격려"가 섞인 구어체 피드백에서 핵심 정보만 추출하여 문어체로 변환.

**Request Parameters (Body)**

Main Server는 정제되지 않은 날것의 피드백 데이터를 리스트로 전송.

Name | Type | Required | Description
-- | -- | -- | --
items | Array | ✅ | 정제할 원본 피드백 리스트(최대 50개)

`items` 상세 구조:

Name | Type | Required | Description
-- | -- | -- | --
id | String | ✅ | Main Server의 원본 History ID (매핑 및 추적용)
keyword | String | ✅ | 키워드 (예: "운영체제 - 데드락")
rawFeedback | String | ✅ | 사용자에게 제공되었던 피드백 원문

**Payload 예시 (Main -> AI):**

```json
{
  "items": [
    {
      "id": "hist_101",
      "keyword": "뮤텍스",
      "rawFeedback": "회원님! 뮤텍스가 '소유권'을 가진다는 비유는 정말 탁월했습니다. 락을 건 스레드만 락을 풀 수 있다는 점을 정확히 짚어주셨네요."
    },
    {
      "id": "hist_102",
      "keyword": "HTTP/3",
      "rawFeedback": "HTTP/3가 TCP의 HOL Blocking 문제를 해결하기 위해 UDP 기반 QUIC을 쓴다고 하신 부분, 아주 정확합니다."
    }
  ]
}
```

**Response (HTTP 200 OK)**

AI Server는 정제된 텍스트와, **Main Server가 DB 검색(Search)을 수행할 수 있도록 벡터값**을 함께 반환.

```json
{
  "success": true,
  "data": {
    "processedCount": 2,
    "candidates": [
      {
        "id": "hist_101",
        "keyword": "뮤텍스",
        
        // [Refined Text] 지식 후보 (나중에 INSERT 되거나 MERGE의 재료가 됨)
        "refinedText": "뮤텍스(Mutex)는 락(Lock)을 획득한 스레드만이 해제할 수 있는 '소유권'이 존재한다는 점이 특징입니다.",
        
        // [Vector] Main Server가 이 벡터로 '유사한 기존 지식'을 찾으러 감
        "embedding": [0.123, -0.991, 0.551, ...] 
      },
      {
        "id": "hist_102",
        "keyword": "HTTP/3",
        "refinedText": "HTTP/3는 UDP 기반의 QUIC 프로토콜을 도입하여 TCP의 구조적 문제인 Head-of-Line Blocking을 해결했습니다.",
        "embedding": [0.881, 0.224, -0.115, ...]
      }
    ]
  },
  "error": null
}
```

---

### 7.2. [Single] 지식 평가 및 통합 의사결정 (Evaluate & Merge)

Main Server가 **"새로운 후보(Candidate)"**와 DB에서 찾아낸 **"기존 유사 지식(Similars)"**을 함께 보내면, LLM이 이를 분석하여 DB 업데이트.

- **URL:** `/api/v1/knowledge/evaluations`
- **Method:** `POST`
- **Content-Type:** `application/json`
- **Description:** LLM이 판사가 되어 지식의 중복 여부와 품질을 평가하고 최종 문장 생성.

**Request Parameters (Body)**
Name | Type | Required | Description
-- | -- | -- | --
candidate | Object | ✅ | 7.1에서 정제된 새로운 지식 후보
similars | Array | ✅ | candidate.embedding으로 DB에서 검색한 기존 지식들 (Top 3)

**Payload 예시 (Main -> AI):**

```json
{
  // 1. 새로운 후보 (From API 7.1 Result)
  "candidate": {
    "text": "뮤텍스는 소유권이 있어 락을 건 스레드만 해제할 수 있습니다.",
    "sourceId": "hist_101"
  },
  
  // 2. 기존 DB에 있던 유사한 내용들 (From Postgres Search)
  "similars": [
    {
      "id": "ref_55",
      "text": "뮤텍스는 동기화 메커니즘 중 하나입니다.",
      "similarity": 0.85
    },
    {
      "id": "ref_89",
      "text": "세마포어와 달리 뮤텍스는 소유자가 있습니다.",
      "similarity": 0.91
    }
  ]
}
```

**Response (HTTP 200 OK)**

LLM은 논리적 판단 결과(`decision`)와 그에 따른 **최종 데이터(`finalContent`, `finalVector`)**를 반환합니다. Main Server는 이 결과대로 DB 쿼리만 날림.

```json
{
  "success": true,
  "data": {
    /**
     * [의사결정 결과]
     * - INSERT: 기존 지식과 겹치지 않음 -> 새로 추가.
     * - MERGE: 기존 지식(targetId)과 내용을 합쳐서 업데이트 -> 기존 ID 수정.
     * - REPLACE: 기존 지식(targetId)보다 훨씬 좋음 -> 기존 ID 내용을 덮어쓰기.
     * - IGNORE: 기존 지식이 이미 완벽함 -> 아무것도 안 함.
     */
    "decision": "MERGE",
    
    // MERGE나 REPLACE일 경우, 업데이트할 대상(기존) ID
    "targetId": "ref_89",
    
    // [최종 산출물] DB에 실제로 저장될 텍스트
    // (MERGE인 경우 두 내용을 합친 더 완벽한 문장이 됨)
    "finalContent": "뮤텍스(Mutex)는 동기화 메커니즘으로, 락을 획득한 스레드만이 해제할 수 있는 '소유권'을 가진다는 점에서 세마포어와 구별됩니다.",
    
    // [최종 벡터] finalContent에 대한 새로운 임베딩 값
    // (Main Server가 다시 임베딩 API를 호출할 필요 없게 여기서 줌)
    "finalVector": [0.125, -0.995, 0.555, ...],
    
    // 판단 근거 (로그/디버깅용)
    "reasoning": "기존 지식(ref_89)은 '소유자'를 언급했으나 설명이 짧고, 후보(candidate)는 설명이 구체적입니다. 두 내용을 합쳐서 동기화 도구로서의 정의와 차이점을 명확히 했습니다."
  },
  "error": null
}
```

### 7.3. 예외 상황 및 오류 코드

이 API는 **Server-to-Server(S2S)** 통신이므로, 일반적인 클라이언트 에러와 달리 **시스템 안정성**과 **자동 복구(Retry)** 전략이 중요. Main Server는 아래 코드를 참조하여 적절한 예외 처리를 수행함.

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 및 재시도 전략 (Action)
-- | -- | -- | --
400 | EMPTY_BATCH_DATA | items 리스트가 비어있거나 null인 상태로 요청됨 | 로직 점검: 배치 스케줄러에서 데이터가 0건일 경우 API를 호출하지 않도록(Skip) 수정하십시오.
400 | VECTOR_DIM_MISMATCH | 생성된 벡터의 차원과 DB(pgvector)에 설정된 차원이 불일치함 | 설정 확인: AI Server의 임베딩 모델 설정과 Main Server의 DB 스키마(vector(1536) 등)를 일치시키십시오.
422 | TEXT_TOO_LONG | rawFeedback 길이가 LLM의 허용 토큰(Context Window)을 초과함 | 데이터 전처리: 해당 아이템을 제외하고 나머지로 재시도하거나, 텍스트를 제한 길이만큼 자르는(Truncate) 로직을 추가하십시오.
422 | INVALID_LLM_RESPONSE | LLM이 JSON 형식을 파괴하거나, decision 필드에 정의되지 않은 값을 반환함 | 재시도 및 로깅: 1회 자동 재시도 수행. 지속 실패 시 해당 건은 IGNORE 처리하고 에러 로그를 남겨 프롬프트를 수정해야 합니다.
500 | LLM_PROVIDER_ERROR | 외부 LLM(Gemini, GPT) 공급자 측의 장애 (Timeout, 503 등) | Retry 정책: Exponential Backoff(지수 백오프) 전략을 사용하여 최대 3회까지 재시도를 수행하십시오.
500 | EMBEDDING_FAILURE | 텍스트 → 벡터 변환 라이브러리 또는 API 호출 실패 | Retry 정책: 일시적인 네트워크 오류일 가능성이 높으므로 즉시 재시도를 수행하십시오.

