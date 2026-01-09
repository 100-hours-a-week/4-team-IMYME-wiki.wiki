## 1. 설계 배경 및 목적
본 프로젝트의 핵심 기능인 'AI 기반 음성 분석 및 피드백'은 대용량 오디오 데이터 처리, STT(Speech-to-Text)와 TTS(Podcast Generation) 변환, 그리고 LLM(Large Language Model)의 추론 과정이 포함됨.

이러한 무거운 연산 작업(Heavy Computing Tasks)을 안정적으로 서비스하기 위해 다음과 같은 이유로 표준화된 API 인터페이스를 설계했습니다.

### 1.1. 서비스와 모델의 결합도 감소
클라이언트(앱/웹)가 AI 모델의 복잡한 내부 로직(전처리, 추론, 후처리)을 알 필요가 없도록 **관심사를 분리(Separation of Concerns)**.

이를 통해 모델이 변경되거나 업데이트되더라도, 클라이언트 코드는 수정할 필요 없이 API 명세만 유지하면 되는 유연한 아키텍처 확보.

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

<h2>Solo 모드 API 명세서 (v1.01)</h2>
<h3>2.1. 아키텍처 흐름도 (Architecture Flow)</h3>
<ol>
<li><strong>[Step 1] STT 변환:</strong> (동기) 녹음 파일 전송 → <strong>즉시 텍스트 반환</strong></li>
<li><strong>[Step 2] 분석 요청:</strong> (비동기) 텍스트 + 학습 데이터 전송 → <strong>접수증(taskId) 발급 (202 Accepted)</strong></li>
<li><strong>[Step 3] 결과 조회:</strong> (폴링) <code>taskId</code>로 주기적 확인 → <strong>최종 피드백 반환</strong></li>
</ol>
<hr>
<h3>2.2. 공통 응답 구조</h3>

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

<h3>2.3. [Step 1] 음성 텍스트 변환 (Sync)</h3>
<p>빠른 수정을 위해 이 단계는 **동기(200 OK)**로 처리.</p>
<ul>
<li><strong>URL:</strong> <code>/api/v1/solo/stt</code></li>
<li><strong>Method:</strong> <code>POST</code></li>
<li><strong>Content-Type:</strong> <code>multipart/form-data</code></li>
</ul>
<h3><strong>Request (Body)</strong></h3>

Name | Type | Required | Description
-- | -- | -- | --
userRecord | File | ✅ | 사용자의 음성 녹음 파일

**Response (HTTP 200 OK)**

```json
{
  "success": true,
  "data": {
    "text": "프로세스는 실행 중인 프로그램입니다." // AI가 변환한 텍스트
  },
  "error": null
}
```

---

### 2.4. [Step 2] 심층 분석 요청 (Async - 202)

텍스트와 방대한 문맥 데이터를 받아 작업을 큐(Queue)에 넣고, **즉시 202 응답**.

- **URL:** `/api/v1/solo/analyze`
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
    "keywords": ["PCB", "Context Switching"],
    "modelAnswer": "..."
  },
  "history": [
    { "round": 1, "feedback": "...", "score": 50 }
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

### 2.5. [Step 3] 분석 결과 조회 (Polling)

클라이언트는 `taskId`를 가지고 결과가 나올 때까지 주기적으로 확인.

- **URL:** `/api/v1/solo/result/{taskId}`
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

### 2.6. 에러 및 예외 상황 (Exception Spec)
<strong>POST <code>/stt</code> (Step 1)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
400 | INVALID_FILE | 파일 손상 또는 미지원 형식
500 | STT_FAILURE | Whisper 변환 실패

<strong>POST <code>/analyze</code> (Step 2)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
400 | MISSING_CONTEXT | userText 또는 criteria 누락
400 | INVALID_JSON | JSON 형식이 깨짐
500 | QUEUE_ERROR | 작업 대기열(Redis/RabbitMQ) 접속 실패

<strong>GET <code>/result</code> (Step 3)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
404 | TASK_NOT_FOUND | taskId가 없거나 만료됨 (Redis TTL 경과)

<h3><strong>2.7. 비동기 작업 실패 (Logic Failure)</strong></h3>
<p>통신은 성공(200 OK)했지만, AI 모델 내부 사정으로 실패한 경우.</p>

Fail Reason | 설명 | 사용자 안내 메시지
-- | -- | --
TEXT_TOO_SHORT | 텍스트가 너무 짧음 (예: "음...") | "내용이 너무 짧아 분석할 수 없습니다."
FILTERED_CONTENT | 부적절한 단어 포함 | "부적절한 내용이 감지되었습니다."
LLM_TIMEOUT | Gemini 응답 시간 초과 | "AI 응답 시간이 초과되었습니다. 다시 시도해주세요."

## 3.PvP 모드 API 명세서 (v1.01)

### 3.1. 아키텍처 및 프로세스 흐름

공정성을 위해 **"텍스트 수정"은 불가능**하지만, **"제출 여부 결정(Confirm)"**은 가능하도록 단계 분리.

1. **[Step 1] 단순 변환 (Preview):** 녹음 파일 전송 → 텍스트로 변환하여 보여줌. (사용자가 확인: 오인식 심하면 재녹음)
2. **[Step 2] 최종 제출 (Submit):** 확정된 **오디오 파일**을 전송. (텍스트 변조 방지를 위해 오디오를 다시 보냄)
3. **[Step 3] 결과 조회 (Polling):** 두 명의 데이터가 모이면 AI 분석 시작 → 결과 반환.

---

### 3.2. 공통 응답 구조

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

---

## 3.3. [Step 1] 단순 변환 및 확인 (STT Preview)

백엔드에서 결과물 확인 후 DB에 저장.

- **URL:** `/api/v1/pvp/stt`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`

<strong>Request Parameters (Body)</strong>

Name | Type | Required | Description
-- | -- | -- | --
userRecord | File | ✅ | 확인해볼 음성 녹음 파일

**Response (HTTP 200 OK)**

```json
{
  "success": true,
  "data": {
    "text": "프로세스는 실행 중인 프로그램입니다." // 변환된 텍스트
  },
  "error": null
}
```

---

### 3.4. [Step 2] PvP 대결 제출 (Submit - Text Only)

- **URL:** `/api/v1/pvp/submit`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Parameters (Body)**
<p><code>userText</code>(String)를 받음.</p>

Name | Type | Required | Description
-- | -- | -- | --
roomId | String | ✅ | 매칭된 방 번호
userId | String | ✅ | 사용자 ID
userText | String | ✅ | Step 1에서 변환된 텍스트 (최종 답안)
criteria | Object | ✅ | 채점 기준 및 정답지 (JSON)

**Response (HTTP 202 Accepted)**

서버는 텍스트를 받아 Redis에 `WAITING` 상태로 저장.

```json
{
  "success": true,
  "data": {
    "roomId": "room_1234",
    "status": "SUBMITTED",
    "message": "제출되었습니다. 상대방을 기다리는 중입니다."
  },
  "error": null
}
```

---

### 3.5. [Step 3] PvP 결과 및 상태 조회 (Polling)

주기적으로 상태를 조회. 서버(Redis)에 두 명의 제출이 모두 확인되면 AI 분석(`PROCESSING`)이 시작.

- **URL:** `/api/v1/pvp/result/{roomId}`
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

### 3.6. 예외상황 및 오류코드
<strong>POST <code>/stt</code> (Step 1)</strong>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
400 | INVALID_FILE | 오디오 파일이 없거나 손상됨 | "파일을 다시 확인해주세요"
500 | STT_FAILURE | 서버에서 STT 변환 실패 | "음성 인식 실패. 다시 녹음해주세요."

<strong>POST <code>/submit</code> (Step 2)</strong>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
403 | FORBIDDEN_USER | 방 참가자가 아님 | 로비로 이동
409 | ALREADY_SUBMITTED | 이미 제출됨 | "이미 제출되었습니다"
409 | GAME_FINISHED | 타임아웃 종료 후 제출 | "대결 시간이 종료되었습니다"
500 | STT_MISMATCH | (보안) 오디오 검증 실패 | "제출 과정에 오류가 있습니다."

<strong>GET <code>/result</code> (Step 3)</strong>

HTTP Code | Error Code | 발생 상황
-- | -- | --
404 | ROOM_NOT_FOUND | 방 정보 소실 (TTL 만료)

<hr>
<h3>3.7. 비동기 로직 상태 (Status Flow)</h3>

Status | Trigger | 설명
-- | -- | --
WAITING_OPPONENT | Count == 1 | 한 명만 제출함. Redis 대기.
PROCESSING | Count == 2 | 두 번째 제출 도착 시. 두 텍스트를 합쳐 LLM 요청.
COMPLETED | LLM Recv | AI 분석 완료. 결과 반환.
OPPONENT_ESCAPED | Timeout | 상대방 미제출 시 부전승 처리.

## 4.Challenge 모드 API 명세서 (v1.01)

### 4.1. 아키텍처 흐름 (Architecture Flow)

대용량 트래픽 처리를 위해 **[STT 변환]**과 **[데이터 제출]**을 분리.

1. **[Step 1] STT 변환 (Sync):** 오디오 전송 → 텍스트 반환 (사용자 확인용).
2. **[Step 2] 챌린지 제출 (Async):** 확정된 텍스트 전송 → **제출 완료 (202 Accepted)**.
3. **[Step 3] 결과 발표 (Batch):** 마감(22:30) 후 일괄 집계된 랭킹 조회.

---

### 4.2. 공통 응답 구조

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```



### 4.3. [Step 1] 음성 텍스트 변환 (Preview)

오디오를 텍스트로 변환

- **URL:** `/api/v1/challenge/stt`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`

<p><strong>Request Parameters (Body)</strong></p>

Name | Type | Required | Description
-- | -- | -- | --
userRecord | File | ✅ | 사용자의 음성 녹음 파일
challengeId | String | ✅ | 챌린지 ID (로그용)

**Response (HTTP 200 OK)**

```json
{
  "success": true,
  "data": {
    "text": "프로세스는 실행 중인 프로그램입니다." // 사용자 확인용 텍스트
  },
  "error": null
}
```

---

### 4.4. [Step 2] 챌린지 제출 (Submit)

사용자의 음성 텍스트를 최종 제출.

- **URL:** `/api/v1/challenge/submit`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Parameters (Body)**

<p>서명(<code>signature</code>) 필드가 삭제되었습니다.</p>

Name | Type | Required | Description
-- | -- | -- | --
challengeId | String | ✅ | 챌린지 회차 ID
userId | String | ✅ | 사용자 ID
userText | String | ✅ | Step 1에서 변환된 텍스트 (최종 답안)
criteria | Object | ✅ | 채점 기준 및 정답지 (JSON)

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
### 4.5. [Step 3] 챌린지 결과 및 랭킹 조회 (Result)

집계 시간(22:30) 이후, 랭킹을 조회합니다. **1등과 나머지(2,3등)의 데이터 구조가 다름!**

- **URL:** `/api/v1/challenge/result/{challengeId}`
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
        // [1등 특전] 전체 텍스트와 코멘트 공개 (모범 답안 역할)
        "text": "프로세스는 실행 중인 프로그램이며, PCB를 통해 문맥 교환이 이루어집니다...", 
        "ai_comment": "군더더기 없는 완벽한 정의입니다."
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
      "percentile": 15, // 상위 15%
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

### 4.6. 예외상황 및 오류코드
<p><strong>POST <code>/stt</code> (Step 1)</strong></p>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
403 | SUBMISSION_CLOSED | 마감 시간(22:10) 이후 | "제출 시간이 마감되었습니다."
500 | STT_FAILURE | 서버 STT 변환 실패 | "음성 인식 실패. 다시 시도해주세요."

<p><strong>POST <code>/submit</code> (Step 2)</strong></p>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
403 | SUBMISSION_CLOSED | 마감 시간(22:10) 이후 | "아쉽게도 시간이 마감되었습니다."
409 | ALREADY_SUBMITTED | 중복 제출 | "이미 제출하셨습니다."
400 | MISSING_TEXT | 텍스트 누락 | "내용이 없습니다."

<p><strong>GET <code>/result</code> (Step 3)</strong></p>

HTTP Code | Error Code | 발생 상황
-- | -- | --
404 | RESULT_NOT_FOUND | 집계 데이터 누락
200 | status: FAILED | 내 텍스트 분석 실패

<h3>4.7. 챌린지 진행 상태 (Status Lifecycle)</h3>

Status | 시간대 | 의미 
-- | -- | -- | --
OPEN | 22:00 ~ 22:10 | 제출 가능 시간 
CALCULATING | 22:10 ~ 22:30 | 제출 마감, 집계 중 
COMPLETED | 22:30 ~ | 집계 완료, 결과 공개 
NOT_PARTICIPATED | 22:30 ~ | 미참여 유저 접속 




<h2>5. AI 팟캐스트 생성 API 명세서 (v2.0 - Stateless)</h2>
<h3>5.1. 아키텍처 흐름 (Architecture Flow)</h3>
<ol>
<li><strong>생성 요청 (Async):</strong> 클라이언트가 <strong>[피드백]</strong> 데이터를 전송 → 서버가 <code>podcastId</code> 발급 (202 Accepted).</li>
<li><strong>작업 처리 (Background):</strong> 서버는 받은 데이터를 바탕으로 대본 작성(LLM) → 음성 합성(TTS) 수행.</li>
<li><strong>결과 조회 (Polling):</strong> <code>podcastId</code>로 진행률 확인 및 최종 MP3 다운로드.</li>
</ol>
<hr>
<h3>5.2. 공통 응답 구조</h3>
<pre><code class="language-json">{
  &quot;success&quot;: boolean,
  &quot;data&quot;: object | null,
  &quot;error&quot;: object | null
}
</code></pre>
<hr>
<h3>5.3. 팟캐스트 생성 요청 (Create)</h3>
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

**JSON Body 예시:**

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

### 5.4. 팟캐스트 생성 상태 및 결과 조회 (Polling)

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

### 5.5. 예외 상황 및 오류 코드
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
200 | status: FAILED | AI 대본 생성 또는 TTS 변환 실패 | "생성에 실패했습니다." (재시도 버튼 노출)


<h3>5.6. 비동기 로직 상태 (Status Flow)</h3>

Status | 의미 | 비고
-- | -- | --
QUEUED | 요청 접수 및 대기열 등록 | -
SCRIPTING | LLM이 podcastContext를 읽고 대본 작성 중 | "대본 쓰는 중..."
TTS_PROCESSING | 작성된 대본을 오디오로 변환 중 | "녹음 중..." (가장 오래 걸림)
COMPLETED | 생성 완료 (MP3 업로드 끝) | 재생 가능
FAILED | 시스템 오류로 생성 실패 | -


