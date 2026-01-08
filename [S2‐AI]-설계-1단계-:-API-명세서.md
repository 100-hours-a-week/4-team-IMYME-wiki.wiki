## 1. 설계 배경 및 목적
본 프로젝트의 핵심 기능인 'AI 기반 음성 분석 및 피드백'은 대용량 오디오 데이터 처리, STT(Speech-to-Text) 변환, 그리고 LLM(Large Language Model)의 추론 과정을 포함합니다. 

이러한 무거운 연산 작업(Heavy Computing Tasks)을 안정적으로 서비스하기 위해 다음과 같은 이유로 표준화된 API 인터페이스를 설계했습니다.

### 1.1. 서비스와 모델의 결합도 감소
클라이언트(앱/웹)가 AI 모델의 복잡한 내부 로직(전처리, 추론, 후처리)을 알 필요가 없도록 **관심사를 분리(Separation of Concerns)**했습니다.

이를 통해 모델이 변경되거나 업데이트되더라도, 클라이언트 코드는 수정할 필요 없이 API 명세만 유지하면 되는 유연한 아키텍처를 확보했습니다.

### 1.2. 비동기 처리를 통한 사용자 경험(UX) 보호
AI 모델의 추론 시간은 입력 데이터의 길이나 서버 부하에 따라 가변적입니다.

클라이언트가 응답을 받을 때까지 무한정 대기(Blocking)하는 것을 방지하기 위해, 제출(POST)과 조회(GET)를 분리한 비동기 폴링(Asynchronous Polling) 패턴을 채택했습니다.

이는 사용자가 앱이 멈춘 것처럼 느끼지 않게 하고, 진행 상황(PENDING, PROCESSING)을 시각적으로 제공할 수 있게 합니다.

### 1.3. 모드별 트래픽 특성 최적화
Solo 모드: 개인화된 피드백의 정합성 보장.

PvP 모드: 실시간 경쟁을 위한 두 사용자 간의 상태 동기화.

Challenge 모드: 특정 시간대 트래픽 폭주(Spike Traffic)에 대비한 대규모 집계 및 캐싱 전략.

각 모드의 트래픽 성격이 다르므로, 범용 API 하나로 처리하지 않고 모드별 전용 엔드포인트를 설계하여 유지보수성과 확장성을 극대화했습니다.

### 1.4. API정리
[google sheets](https://docs.google.com/spreadsheets/d/1rJQWxRfvz-8FOcsuIFUVsdjQhSy-2x8I9h03AHU-J_8/edit?gid=0#gid=0)

<h2>2. Solo 모드 API 명세서 (v1.0)</h2>
<h3>2.1. 공통 응답 구조 (Common Response)</h3>
<p>모든 API 응답은 아래 형식.</p>

```json
{
  "success": boolean,      // true: 성공, false: 실패
  "data": object | null,   // 성공 시 데이터, 실패 시 null
  "error": {               // 성공 시 null, 실패 시 에러 정보
    "code": string,
    "message": string
  }
}
```

<hr>
<h3>2.2. 학습 제출 및 분석 요청 (Submit)</h3>
<p>사용자의 음성 녹음과 학습 정보를 전송하여 분석 작업을 시작.</p>
<ul>
<li><strong>URL:</strong> <code>/api/v1/solo/submit</code></li>
<li><strong>Method:</strong> <code>POST</code></li>
<li><strong>Content-Type:</strong> <code>multipart/form-data</code></li>
</ul>
<p><strong>Request Parameters (Body)</strong></p>

Name | Type | Required | Description
-- | -- | -- | --
userId | String | ✅ | 사용자 고유 ID
cardId | String | ✅ | 학습 카드의 ID (주제 식별용)
keyword | String | ✅ | 학습 목표 키워드
userRecord | File | ✅ | 사용자의 음성 녹음 파일 (.mp3, .wav, .m4a)

**Response (HTTP 202 Accepted)**

- 비동기 처리가 시작되었음을 알림.

```json
{
  "success": true,
  "data": {
    "taskId": "task_a1b2c3d4",  // 이 ID로 결과를 조회.
    "status": "PENDING",
    "message": "분석 작업이 큐에 등록되었습니다."
  },
  "error": null
}
```

<h3>2.3. 분석 결과 조회 (Polling)</h3>
<p>작업 ID(<code>taskId</code>)를 통해 분석 진행 상황과 최종 결과를 조회합니다.</p>
<ul>
<li><strong>URL:</strong> <code>/api/v1/solo/result/{taskId}</code></li>
<li><strong>Method:</strong> <code>GET</code></li>
<li><strong>Content-Type:</strong> <code>application/json</code></li>
</ul>
<p><strong>Request Parameters (Path)</strong></p>

Name | Type | Required | Description
-- | -- | -- | --
taskId | String | ✅ | 제출 시 발급받은 작업 ID
**Response (HTTP 200 OK)**

**Scenario A: 분석 진행 중 (Processing)**

```json
{
  "success": true,
  "data": {
    "taskId": "task_a1b2c3d4",
    "status": "PROCESSING", // 진행 상태
    "level": null,
    "feedback": null
  },
  "error": null
}
```

**Scenario B: 분석 완료 (Completed)**
```json
{
  "success": true,
  "data": {
    "taskId": "task_a1b2c3d4",
    "status": "COMPLETED",
    "level": "B",  // 사용자의 학습 레벨 또는 등급 (예: S, A, B, C)
    "feedback": "---\n### [평가 기준]\n**주제**: 프로세스 (Process) - 오개념 교정\n**필수 포함 키워드**: (프로세스와 스레드를 명확히 구분하고 오개념을 바로잡기 위한 핵심 단어 5개)\n1. **실행 중인 프로그램** (기본 정의)\n2. **독립된 메모리 영역 (Code/Data/Stack/Heap)** (가장 중요한 구조적 특징)\n3. **PCB** (관리 객체)\n4. **문맥 교환 (Context Switching)의 오버헤드** (성능적 특징)\n5. **IPC (Inter-Process Communication)** (독립성의 반증)\n\n---\n### [피드백] (미싱 링크 헌터 스타일)\n\n0. **요약**: \"PCB와 상태 전이(Running/Ready/Blocked)에 대한 설명은 정확합니다. 하지만, **프로세스와 스레드의 개념이 머릿속에서 완전히 뒤섞여 있습니다.** 현재 답변은 프로세스에 대한 설명이라기보다 '스레드'에 대한 설명에 가깝습니다.\"\n\n1. **키워드 체크 (40점 구간)**:\n   - 위 [평가 기준]과 대조해 보겠습니다.\n   - 핵심 키워드 5개 중 **'[독립된 메모리 영역]'**이라는 개념이 완전히 누락되었을 뿐만 아니라, 정반대로 설명하셨기에 **[20]점**이 감점되었습니다.\n   - **[심각한 퇴보 감지]**: 학습자님은 과거 **#2번 대화**에서 \"코드, 데이터, 스택, 힙 같은 메모리 공간을 독립적으로 가진다\"고 완벽하게 답변하신 적이 있습니다. 그런데 이번에는 \"메모리 공간을 공유한다\"고 잘못된 지식으로 회귀하셨습니다. 알고 있던 지식이 왜곡된 상태입니다.\n\n2. **팩트 체크 (30점 구간 - 감점형)**:\n   - **[치명적 오류 지적]**:\n     1. \"메모리 공간을 다른 프로세스와 공유한다\" -> **틀렸습니다.** 프로세스는 운영체제로부터 **독립된** 메모리를 할당받습니다. 공유하는 것은 **스레드(Thread)**입니다.\n     2. \"문맥 교환이 아주 빠르다\" -> **틀렸습니다.** 프로세스는 독립된 메모리 영역(캐시, TLB 등)을 교체해야 하므로 문맥 교환 비용(Overhead)이 **크고 무겁습니다.**\n     3. \"서로 긴밀하게 연결된 실행 흐름\" -> **틀렸습니다.** 프로세스는 기본적으로 남남입니다.\n\n3. **이해도 체크 (30점 구간 - 파인만)**:\n   - \"효율성을 위해 공유한다\"는 논리 자체는 맞지만, 그 주체가 '프로세스'가 아닌 '스레드'여야 했습니다. 용어의 정의가 뒤바뀌어 있어, 이대로 면접에 가시면 탈락 1순위가 됩니다. 이해도 점수는 **[10점]** 드립니다.\n\n4. **소크라테스 질문 (Plus Alpha - 전략적 배치)**:\n   - **피드백 내용**: 답변에서 가장 치명적인 오개념인 **'[독립된 메모리 영역]'**을 주제로 질문을 던져 바로잡겠습니다.\n   - \"답변하신 대로 프로세스가 메모리를 공유한다면 참 효율적이겠죠. 하지만 운영체제는 굳이 비용을 들여 프로세스마다 **'독립된 벽(메모리 공간)'**을 세웁니다.\n   \n   **만약 프로세스끼리 메모리를 자유롭게 공유한다면, '크롬 브라우저'의 탭 하나(프로세스 A)가 오류로 멈췄을 때, 옆에 켜둔 '유튜브' 탭(프로세스 B)에는 어떤 일이 벌어질까요? 이 상황을 통해 왜 프로세스에는 '독립성'이 필수적인지 설명해 보시겠습니까?**\ "
},
  "error": null
}
```

<h3>2.4. 예외상황과 오류코드</h3>
<p><code>POST</code> 요청</p>
<p><strong>상황:</strong> 클라이언트가 데이터를 전송했으나, 서버가 접수를 거부한 경우.</p>

HTTP Code | Error Code (Internal) | 발생 상황 (Condition) | 해결 가이드 (Front Action)
-- | -- | -- | --
400 | INVALID_PARAMETER | 필수 파라미터(userId, cardId) 누락 또는 공백 | 필수 입력값을 확인하는 경고창 표시
404 | CARD_NOT_FOUND | 요청한 cardId가 DB에 존재하지 않음 | "존재하지 않는 학습 카드입니다" 안내 후 목록 이동
429 | RATE_LIMIT_EXCEEDED | 단시간 내 과도한 요청 발생 | "잠시 후 다시 시도해주세요" 안내
500 | SERVER_ERROR | 서버 내부 오류 (S3 업로드 실패, DB 연결 실패 등) | "일시적인 오류입니다. 잠시 후 다시 시도해주세요"

<p><code>GET</code>요청</p>
<p>상황: 클라이언트가 데이터를 요청했으나, 유효하지 않은 요청인 경우</p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드
-- | -- | -- | --
400 | INVALID_TASK_ID | taskId 형식이 잘못됨 (UUID가 아님 등) | 잘못된 접근 처리
401 | UNAUTHORIZED_ACCESS | 본인의 taskId가 아닌 작업에 접근 시도 | "접근 권한이 없습니다" 안내
404 | TASK_NOT_FOUND | 해당 taskId 데이터가 없음 (잘못된 ID) | "유효하지 않은 작업입니다" 안내
500 | SERVER_ERROR | 조회 도중 DB/Redis 장애 발생 | 자동 재시도(Retry) 또는 에러 페이지 표시

<h3>2.5. 비동기 작업실패</h3>
<p>200/ status:failed</p>

Fail Reason | 설명 
-- | -- 
AUDIO_TOO_SHORT | 녹음 길이가 너무 짧음 (예: 1초 미만) 
AUDIO_NOISY | 잡음이 심해 STT 변환 실패 
STT_FAILURE | Whisper 모델 변환 오류 
LLM_TIMEOUT | Gemini 응답 지연 (Time over) 
FILTERED_CONTENT | 부적절한 언어 감지 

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

</code></pre>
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

###4.3. 챌린지 결과 및 랭킹 조회 (Ranking)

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
<p>JSON</p>
<pre><code class="language-json">{
  &quot;success&quot;: boolean,
  &quot;data&quot;: object | null,
  &quot;error&quot;: object | null
}
</code></pre>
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
    "progress": 50,        // (Optional) 진행률 % 표시용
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
      
      // 플레이어 자막용 스크립트
      "script": [
        {"time": "00:00", "speaker": "Host A", "text": "안녕하세요! 오늘의 개발 공부를 정리해 드리는 AI 팟캐스트입니다."},
        {"time": "00:05", "speaker": "Host B", "text": "오늘 사용자님은 Docker의 Layer 개념을 조금 헷갈려 하셨더라고요."}
      ]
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
