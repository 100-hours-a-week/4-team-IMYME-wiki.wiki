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
<p>JSON</p>
<p><code>{   &quot;success&quot;: boolean,   &quot;data&quot;: object | null,   &quot;error&quot;: object | null }</code></p>
<hr>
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
    "text": "프로세스는 실행 중인 프로그램입니다." // AI가 변환한 텍스트 (사용자가 수정 가능)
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
200 | status: FAILED | 중요: 통신은 됐으나 AI가 분석 포기 (사유: LLM_TIMEOUT, FILTERED_CONTENT)





## 3. PvP 모드 API 명세서 (v1.0)

### 3.1. 공통 응답 구조 (Common Response)

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

---

### 3.2. PvP 대결 제출 (Submit)

매칭된 방(`roomId`)에서 나의 음성을 제출.

- **URL:** `/api/v1/pvp/submit`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`

**Request Parameters (Body)**

Name | Type | Required | Description
-- | -- | -- | --
roomId | String | ✅ | 매칭된 방 번호
userId | String | ✅ | 사용자 ID
userRecord | File | ✅ | 음성 녹음 파일

**Response (HTTP 202 Accepted)**

```json
{
  "success": true,
  "data": {
    "roomId": "room_1234",
    "status": "UPLOADED",
    "message": "제출이 완료되었습니다."
  },
  "error": null
}
```

---

### 3.3. PvP 결과 및 상태 조회 (Polling)

방의 상태를 주기적으로 조회하여, 상대방의 제출 여부와 최종 승패 결과를 확인.

- **URL:** `/api/v1/pvp/result/{roomId}`
- **Method:** `GET`
- **Content-Type:** `application/json`
- **Query Params:** `?userId={myId}` (누가 요청했는지 식별하기 위함)

**Response (HTTP 200 OK)**

**Scenario A: 진행 중 (상대방 미제출 or 분석 중)**

```json
{
  "success": true,
  "data": {
    "roomId": "room_1234",
    "status": "WAITING_OPPONENT", // or "PROCESSING"
    "result": null,               // 아직 승자 없음
    
    // 나의 상태
    "my": {
      "submitted": true,
      "stt_completed": true,
      "feedback": null            // 아직 결과 안 나옴
    },
    
    // 상대방 상태 (이걸 보고 UI 로딩바 처리)
    "opponent": {
      "submitted": false,         // 아직 안 냄
      "stt_completed": false
    }
  },
  "error": null
}
```

**Scenario B: 대결 완료 (Completed)**

```json
{
  "success": true,
  "data": {
    "roomId": "room_1234",
    "status": "COMPLETED",
    "result": "user_b", // 승자 ID

    // 나의 상세 결과
    "my": {
      "submitted": true,
      "stt_completed": true,
      
      // 상세 피드백 5가지
      "feedback": "---\n### [평가 기준]\n**주제**: 프로세스 (Process)\n**필수 포함 키워드**:\n1. **실행 중인 프로그램**: 가장 기본이 되는 정의.\n2. **메모리 적재**: 프로그램이 프로세스가 되기 위한 물리적 위치 변화.\n3. **PCB (프로세스 제어 블록)**: 운영체제가 프로세스를 관리하는 핵심 데이터 구조.\n4. **문맥 교환 (Context Switching)**: CPU를 다른 프로세스로 넘겨주는 과정.\n5. **독립적 메모리 공간 (Code, Data, Stack, Heap)**: 스레드와 구분되는 프로세스만의 가장 큰 특징(자원 할당).\n\n---\n### [피드백] (미싱 링크 헌터 스타일)\n\n0. **요약**: \"정적인 프로그램이 동적인 프로세스로 변환되는 과정과, 이를 관리하는 PCB의 역할까지 논리적인 흐름으로 잘 설명해 주셨습니다.\"\n\n1. **키워드 체크 (40점 구간)**:\n   - 위 [평가 기준]과 대조해 보겠습니다. '실행 중인 프로그램', '메모리 적재', 'PCB', '문맥 교환'까지 아주 잘 짚어내셨습니다.\n   - 하지만 핵심 키워드 5개 중 **'[독립적 메모리 공간 (Code, Data, Stack, Heap)]'**에 대한 언급이 빠져서 **20점**이 감점되었습니다. 프로세스가 운영체제로부터 구체적으로 '무엇'을 할당받는지 설명하지 않으면, 스레드(Thread)와의 차이점을 설명할 때 막히게 됩니다.\n\n2. **팩트 체크 (30점 구간 - 감점형)**:\n   - 팩트 오류는 없습니다. 특히 \"하드디스크의 정적인 코드가 메모리에 적재되어 CPU 할당 가능 상태가 된다\"는 설명은 아주 정확합니다.\n\n3. **이해도 체크 (30점 구간 - 파인만)**:\n   - PCB와 문맥 교환의 인과관계를 본인의 언어로 자연스럽게 연결하셨기에 이해도 점수는 **30점 만점**입니다.\n\n4. **소크라테스 질문 (Plus Alpha - 전략적 배치)**:\n   - 방금 놓치신 키워드가 **'독립적 메모리 공간(Code, Data, Stack, Heap)'**인데요, 왜 운영체제는 프로세스마다 이 공간을 **'독립적'**으로 할당할까요?\n   - 만약 프로세스끼리 메모리 공간을 공유한다면 어떤 치명적인 문제가 발생할지 상상해 보시겠습니까? (이 질문에 답할 수 있어야 프로세스의 '안정성'을 이해하게 됩니다.)\n\n5. **동료 학습자 비교 (강점 분석 모드)**:\n   - **승부처 발견 (Winning Point)**: 동료 학습자는 정의와 구성 요소를 나열하는 데 그쳤지만, 회원님은 **'PCB가 왜 필요한지(Why)'**에 대한 인과관계를 훨씬 명확하게 설명했습니다.\n   - **구체적 비교 분석 (Evidence)**: 상대방은 \"PCB에 상태를 저장하며...\"라고 기능만 서술했지만, 회원님은 \"PCB에는... 중요한 정보가 담겨 있는데, **나중에 문맥 교환이 일어날 때 현재 상태를 저장하기 위해 반드시 필요합니다**\"라고 *목적과 수단*을 완벽하게 연결했습니다.\n   - **가치 부여 (Value Assertion)**: 단순히 \"무엇이다\"라고 아는 것과 \"왜 필요하다\"를 아는 것은 천지 차이입니다. 흐름을 꿰뚫는 논리력(Logic) 면에서는 회원님의 설명이 훨씬 설득력 있고 이해하기 쉽습니다. 이 부분은 완벽한 승리(Perfect Win)입니다!"
    },

    // 상대방 정보 (벤치마킹용, 필요 시 feedback 포함 가능)
    "opponent": {
      "submitted": true,
      "stt_completed": true
    }
  },
  "error": null
}
```

### 3.4. 예외상황과 오류코드

`POST`요청
<p>상황: 사용자가 녹음 파일을 제출하려고 할 때 발생할 수 있는 에러</p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드 (Front Action)
-- | -- | -- | --
400 | INVALID_PARAMETER | roomId 또는 userId 누락 | 필수 파라미터 확인
403 | FORBIDDEN_USER | 해당 방(roomId)의 참가자가 아닌 유저가 제출 시도 | "잘못된 접근입니다." 경고 후 로비로 이동
404 | ROOM_NOT_FOUND | roomId가 없거나 이미 폭파된 방일 때 | "존재하지 않거나 종료된 대결입니다." 안내
409 | ALREADY_SUBMITTED | 이미 제출했는데 또 제출 버튼을 누름 (중복 제출) | "이미 제출되었습니다. 결과를 기다려주세요." 안내
409 | GAME_FINISHED | 대결이 이미 종료된 후 제출 시도 (타임아웃 등) | "대결 시간이 종료되었습니다." 안내


<p><code>GET</code>요청</p>
<p>상황: 방의 상태를 조회하는 과정에서 발생하는 통신 에러</p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드
-- | -- | -- | --
400 | MISSING_USER_ID | Query Param에 userId가 없음 | 개발자 수정 필요 (요청 규격 오류)
404 | ROOM_NOT_FOUND | 방 정보가 Redis/DB에서 소실됨 | "대결 정보를 찾을 수 없습니다." 안내
500 | SERVER_ERROR | 조회 중 DB 장애 | 재시도(Retry) 로직 수행


<h3>3.5. 비동기 로직 상태</h3>
<p>200/ status에 대한 정의</p>

Status 값 | 의미 
-- | -- 
WAITING_OPPONENT | 나는 냈고, 상대방 제출 대기 중 
PROCESSING | 둘 다 냈고, AI 비교 분석 중 
COMPLETED | 정상 종료 (승패 나옴) 
OPPONENT_ESCAPED | [예외] 상대방이 제한시간 내 미제출 (Timeout) 
GAME_CANCELLED | [예외] 서버 오류로 매치 취소 


<hr>
<h2>4. Challenge 모드 API 명세서 (v1.0)</h2>
<h3>4.1. 공통 응답 구조 (Common Response)</h3>

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```


<hr>
<h3>4.2. 챌린지 제출 (Submit)</h3>
<p>매일 정해진 시간(예: 22:00~22:10) 내에 특정 챌린지에 도전.</p>
<ul>
<li><strong>URL:</strong> <code>/api/v1/challenge/submit</code></li>
<li><strong>Method:</strong> <code>POST</code></li>
<li><strong>Content-Type:</strong> <code>multipart/form-data</code></li>
</ul>
<p><strong>Request Parameters (Body)</strong></p>

Name | Type | Required | Description
-- | -- | -- | --
challengeId | String | ✅ | 챌린지 회차 ID (예: "20240105_earth")
userId | String | ✅ | 사용자 ID
userRecord | File | ✅ | 음성 녹음 파일


**Response (HTTP 202 Accepted)**

```json
{
  "success": true,
  "data": {
    "challengeId": "20240105_earth",
    "status": "UPLOADED",
    "message": "제출되었습니다. 22:30에 결과가 공개됩니다."
  },
  "error": null
}
```

---

### 4.3. 챌린지 결과 및 랭킹 조회 (Ranking)

집계 시간(22:30) 이후, 전체 순위(명예의 전당)와 나의 분석 결과를 조회.

- **URL:** `/api/v1/challenge/result/{challengeId}`
- **Method:** `GET`
- **Content-Type:** `application/json`
- **Query Params:** `?userId={myId}` (내 등수를 찾기 위함)

**Response (HTTP 200 OK)**
**Scenario A: 집계 중 (Calculating) - 22:10 ~ 22:30**

```json
{
  "success": true,
  "data": {
    "challengeId": "20260105_process",
    "status": "CALCULATING", // 아직 결과 안 나옴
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
    
    // [명예의 전당] 1위 ~ 3위 정보
    "topRanker": [
      {
        "rank": 1,
        "userId": "AI마스터",
        "score": 98,
        "stt_summary": "프로세스의 정의와 해결책을 완벽히 설명함" // 1등이 무슨 말 했는지 요약
      },
      { "rank": 2, "userId": "스피킹고수", "score": 95, "stt_summary": "..." },
      { "rank": 3, "userId": "도전왕", "score": 92, "stt_summary": "..." }
    ],

    // [나의 결과]
    "my_result": {
      "rank": 154,
      "score": 75,
      
      // 상세 피드백
      "feedback": "---\n### [평가 기준]\n**주제**: 프로세스 (Process)\n**필수 포함 키워드**:\n1. **실행 중인 프로그램**: 가장 기본이 되는 정의.\n2. **메모리 적재**: 프로그램이 프로세스가 되기 위한 물리적 위치 변화.\n3. **PCB (프로세스 제어 블록)**: 운영체제가 프로세스를 관리하는 핵심 데이터 구조.\n4. **문맥 교환 (Context Switching)**: CPU를 다른 프로세스로 넘겨주는 과정.\n5. **독립적 메모리 공간 (Code, Data, Stack, Heap)**: 스레드와 구분되는 프로세스만의 가장 큰 특징(자원 할당).\n\n---\n### [피드백] (미싱 링크 헌터 스타일)\n\n0. **요약**: \"정적인 프로그램이 동적인 프로세스로 변환되는 과정과, 이를 관리하는 PCB의 역할까지 논리적인 흐름으로 잘 설명해 주셨습니다.\"\n\n1. **키워드 체크 (40점 구간)**:\n   - 위 [평가 기준]과 대조해 보겠습니다. '실행 중인 프로그램', '메모리 적재', 'PCB', '문맥 교환'까지 아주 잘 짚어내셨습니다.\n   - 하지만 핵심 키워드 5개 중 **'[독립적 메모리 공간 (Code, Data, Stack, Heap)]'**에 대한 언급이 빠져서 **20점**이 감점되었습니다. 프로세스가 운영체제로부터 구체적으로 '무엇'을 할당받는지 설명하지 않으면, 스레드(Thread)와의 차이점을 설명할 때 막히게 됩니다.\n\n2. **팩트 체크 (30점 구간 - 감점형)**:\n   - 팩트 오류는 없습니다. 특히 \"하드디스크의 정적인 코드가 메모리에 적재되어 CPU 할당 가능 상태가 된다\"는 설명은 아주 정확합니다.\n\n3. **이해도 체크 (30점 구간 - 파인만)**:\n   - PCB와 문맥 교환의 인과관계를 본인의 언어로 자연스럽게 연결하셨기에 이해도 점수는 **30점 만점**입니다.\n\n4. **소크라테스 질문 (Plus Alpha - 전략적 배치)**:\n   - 방금 놓치신 키워드가 **'독립적 메모리 공간(Code, Data, Stack, Heap)'**인데요, 왜 운영체제는 프로세스마다 이 공간을 **'독립적'**으로 할당할까요?\n   - 만약 프로세스끼리 메모리 공간을 공유한다면 어떤 치명적인 문제가 발생할지 상상해 보시겠습니까? (이 질문에 답할 수 있어야 프로세스의 '안정성'을 이해하게 됩니다.)\n\n5. **동료 학습자 비교 (강점 분석 모드)**:\n   - **승부처 발견 (Winning Point)**: 동료 학습자는 정의와 구성 요소를 나열하는 데 그쳤지만, 회원님은 **'PCB가 왜 필요한지(Why)'**에 대한 인과관계를 훨씬 명확하게 설명했습니다.\n   - **구체적 비교 분석 (Evidence)**: 상대방은 \"PCB에 상태를 저장하며...\"라고 기능만 서술했지만, 회원님은 \"PCB에는... 중요한 정보가 담겨 있는데, **나중에 문맥 교환이 일어날 때 현재 상태를 저장하기 위해 반드시 필요합니다**\"라고 *목적과 수단*을 완벽하게 연결했습니다.\n   - **가치 부여 (Value Assertion)**: 단순히 \"무엇이다\"라고 아는 것과 \"왜 필요하다\"를 아는 것은 천지 차이입니다. 흐름을 꿰뚫는 논리력(Logic) 면에서는 회원님의 설명이 훨씬 설득력 있고 이해하기 쉽습니다. 이 부분은 완벽한 승리(Perfect Win)입니다!"
    }
  },
  "error": null
}
```
<h3>4.4. 예외상황과 오류코드</h3>
<p><code>POST</code>요청</p>
<p><strong>상황:</strong> 정해진 제출 시간(예: 22:00 ~ 22:10) 외에 접근하거나, 중복 제출을 시도할 때 발생하는 에러.</p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드 (Front Action)
-- | -- | -- | --
400 | INVALID_PARAMETER | challengeId 누락 또는 파일 없음 | 필수 파라미터 확인
403 | SUBMISSION_CLOSED | [핵심] 마감 시간(22:10) 이후 제출 시도 | "제출 시간이 마감되었습니다." 안내 (가장 빈번함)
403 | SUBMISSION_NOT_OPEN | 시작 시간(22:00) 이전에 제출 시도 | "아직 챌린지 시작 전입니다." 안내
404 | CHALLENGE_NOT_FOUND | challengeId가 유효하지 않음 | "존재하지 않는 챌린지입니다." 안내
409 | ALREADY_SUBMITTED | 이미 제출했는데 다시 제출 시도 (중복 방지) | "이미 제출하셨습니다. 결과를 기다려주세요."
413 | FILE_TOO_LARGE | 오디오 용량 초과 | "10MB 이하의 파일만 가능합니다."
429 | TOO_MANY_REQUESTS | 마감 직전 트래픽 폭주로 인한 차단 | "접속자가 많습니다. 잠시 후 다시 시도해주세요."

<p><code>GET</code>요청</p>
<p><strong>상황:</strong> 결과를 조회할 때 발생할 수 있는 통신 에러.</p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드
-- | -- | -- | --
400 | MISSING_USER_ID | userId 파라미터 누락 | 잘못된 요청 처리
404 | CHALLENGE_NOT_FOUND | 잘못된 challengeId로 조회 | "해당 챌린지 정보를 찾을 수 없습니다."
404 | RESULT_NOT_FOUND | (오류) 집계가 끝났는데 데이터가 소실됨 | "결과 데이터를 불러올 수 없습니다."


<h3>4.5. 챌린지 진행 상태 및 예외</h3>
<p>200/ status</p>

Status 값 | 의미 
-- | -- 
CALCULATING | [22:10 ~ 22:30] 집계 및 랭킹 산정 중 
COMPLETED | [22:30 ~] 집계 완료, 결과 공개 
NOT_PARTICIPATED | 집계는 끝났는데, 나는 참여 안 함 
FAILED | 내 오디오 분석 실패 (녹음 불량 등) 


<h2>5. AI 팟캐스트 생성 API 명세서 (v1.0)</h2>
<h3>5.1. 공통 응답 구조 (Common Response)</h3>
<p>모든 API 응답은 아래 구조를 따릅니다.</p>

```json
{
  "success": boolean,
  "data": object | null,
  "error": object | null
}
```

<hr>
<h3>5.2. 팟캐스트 생성 요청 (Create)</h3>
<p>사용자의 학습 기록을 바탕으로 맞춤형 팟캐스트 생성을 요청. (비동기 처리)</p>
<ul>
<li><strong>URL:</strong> <code>/api/v1/podcasts</code></li>
<li><strong>Method:</strong> <code>POST</code></li>
<li><strong>Content-Type:</strong> <code>application/json</code></li>
</ul>
<h3>Request Parameters (Body)</h3>

Name | Type | Required | Description
-- | -- | -- | --
userId | String | ✅ | 사용자 ID
cardId | Long/String | ✅ | 생성할 학습 카드의 고유 ID (PK)

### Response (HTTP 202 Accepted)

JSON

```json
{
  "success": true,
  "data": {
    "podcastId": 501,
    "status": "QUEUED",
    "message": "팟캐스트 생성이 시작되었습니다. 잠시만 기다려주세요."
  },
  "error": null
}
```

---

### 5.3. 팟캐스트 생성 상태 및 결과 조회 (Polling)

`podcastId`를 통해 생성 진행률을 확인하고, 완료 시 재생 URL과 대본을 받음.

- **URL:** `/api/v1/podcasts/{podcastId}`
- **Method:** `GET`
- **Content-Type:** `application/json`
- **Query Params:** `?userId={myId}` (본인 확인용)

### Response (HTTP 200 OK)

### Scenario A: 생성 중 (Generating)

JSON

```json
{
  "success": true,
  "data": {
    "podcastId": 501,
    "status": "SCRIPTING", // or "TTS_PROCESSING"
    "result": null
  },
  "error": null
}
```

### Scenario B: 생성 완료 (Completed)

JSON

```json
{
  "success": true,
  "data": {
    "podcastId": 501,
    "status": "COMPLETED",
    "progress": 100,
    "result": {
      "title": "5월 20일, Docker 완전 정복하기",
      "audioUrl": "https://s3.ap-northeast-2.amazonaws.com/bucket/podcast_501.mp3",
      "durationSec": 185,  // 3분 5초
      "topics": ["Docker", "Container", "Layer"], // 다룬 주제 태그
    }
  },
  "error": null
}
```

---

### **5.4. 예외 상황 및 오류 코드**

단일 카드 처리에 특화된 에러 코드.

<p><strong>POST 요청 (생성 시)</strong></p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드
-- | -- | -- | --
400 | MISSING_CARD_ID | cardId가 비어있음 | "잘못된 요청입니다. 카드 정보가 없습니다."
403 | ACCESS_DENIED | 본인의 카드가 아닌 cardId를 요청함 | "권한이 없는 카드입니다."
404 | CARD_NOT_FOUND | cardId에 해당하는 카드가 DB에 없음 | "존재하지 않거나 삭제된 카드입니다."
409 | DUPLICATE_REQUEST | 이미 해당 카드로 생성된(혹은 생성 중인) 팟캐스트가 있음 | (선택사항) 기존에 생성된 팟캐스트 ID를 반환하거나 재생성 안내

<p><strong>GET 요청 (조회 시)</strong></p>

HTTP Code | Error Code | 발생 상황 | 해결 가이드
-- | -- | -- | --
404 | PODCAST_NOT_FOUND | 잘못된 팟캐스트 ID | "파일을 찾을 수 없습니다."
500 | GENERATION_FAILED | AI 모델 오류로 생성 실패 | "생성에 실패했습니다. 잠시 후 다시 시도해주세요."

<h3>5.5. 비동기 로직 상태 (Status Flow)</h3>
<p>서버 내부에서 처리되는 단계별 상태값 정의.</p>

Status 값 | 의미
-- | --
QUEUED | 요청이 접수되어 대기열에 들어감
ANALYZING | 학습 데이터를 수집하고 분석 중
SCRIPTING | LLM이 대본을 작성 중
TTS_PROCESSING | 텍스트를 오디오로 변환 중 (가장 오래 걸림)
COMPLETED | 생성 완료 (MP3 업로드 끝)
FAILED | 시스템 오류로 생성 실패
