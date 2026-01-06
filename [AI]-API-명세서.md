### 1. 설계 배경 및 목적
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


<h3>2. Solo 모드 API 명세서 (v1.0)</h3>
<h3>2.1. 공통 응답 구조 (Common Response)</h3>
<p>모든 API 응답은 아래 형식.</p>
<pre><code class="language-json">{
  &quot;success&quot;: boolean,      // true: 성공, false: 실패
  &quot;data&quot;: object | null,   // 성공 시 데이터, 실패 시 null
  &quot;error&quot;: {               // 성공 시 null, 실패 시 에러 정보
    &quot;code&quot;: string,
    &quot;message&quot;: string
  }
}
</code></pre>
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
    "feedback": {
      "summarize": "광합성의 정의에 대해 식물이 빛을 이용한다는 점을 잘 설명했습니다.",
      "keyword": ["엽록체", "이산화탄소"], // 배열 형태 추천
      "facts": "식물이 '산소를 먹는다'는 표현은 과학적으로 틀린 사실입니다.",
      "understanding": "교과서적인 정의보다는 본인의 언어로 쉽게 풀어서 설명했습니다.",
      "personalized": "비유는 훌륭하지만, 과학적 용어를 1~2개 더 섞어서 사용해보세요."
    }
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

Fail Reason | 설명 | 사용자 안내 메시지 예시
-- | -- | --
AUDIO_TOO_SHORT | 녹음 길이가 너무 짧음 (예: 1초 미만) | "음성 내용이 너무 짧습니다. 3초 이상 녹음해주세요."
AUDIO_NOISY | 잡음이 심해 STT 변환 실패 | "주변 소음이 심해 인식할 수 없습니다. 조용한 곳에서 시도해주세요."
STT_FAILURE | Whisper 모델 변환 오류 | "음성을 텍스트로 변환하는 데 실패했습니다."
LLM_TIMEOUT | Gemini 응답 지연 (Time over) | "AI 응답 시간이 초과되었습니다. 다시 시도해주세요."
FILTERED_CONTENT | 부적절한 언어 감지 | "부적절한 내용이 포함되어 분석할 수 없습니다."

###3. PvP 모드 API 명세서 (v1.0)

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
    
    // [추천] 승패의 결정적 이유 (User A vs User B 비교)
    "winning_reason": "User B는 핵심 키워드를 모두 포함하여 논리적으로 설명한 반면, User A는 사실 관계 오류가 있었습니다.",

    // 나의 상세 결과
    "my": {
      "submitted": true,
      "stt_completed": true,
      
      // 요청하신 상세 피드백 5가지
      "feedback": {
        "summarize": "광합성의 정의를 간략히 설명함.",
        "keyword": ["빛에너지", "포도당"],     // 배열 형태 추천
        "facts": "산소를 '배출'한다고 해야 하는데 '흡수'한다고 잘못 말함.",
        "understanding": "교과서 내용을 그대로 암기한 듯한 말투임.",
        "personalized": "상대방처럼 구체적인 예시를 들어 설명하면 설득력이 높아질 것입니다." // 비교 피드백 중 하나
      }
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

Status 값 | 의미 | 프론트엔드 행동 (UI)
-- | -- | --
WAITING_OPPONENT | 나는 냈고, 상대방 제출 대기 중 | "상대방의 제출을 기다리는 중..." (로딩 유지)
PROCESSING | 둘 다 냈고, AI 비교 분석 중 | "AI가 승자를 판독 중입니다..." (로딩 유지)
COMPLETED | 정상 종료 (승패 나옴) | 결과 리포트 화면 표시
OPPONENT_ESCAPED | [예외] 상대방이 제한시간 내 미제출 (Timeout) | "상대방 기권으로 승리했습니다!" 팝업 후 승리 화면
GAME_CANCELLED | [예외] 서버 오류로 매치 취소 | "일시적 오류로 대결이 취소되었습니다." 안내


<hr>
<h3>4. Challenge 모드 API 명세서 (v1.0)</h3>
<h3>4.1. 공통 응답 구조 (Common Response)</h3>
<pre><code class="language-json">{
  &quot;success&quot;: boolean,
  &quot;data&quot;: object | null,
  &quot;error&quot;: object | null
}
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
      "percentile": 15, // 상위 15% (선택 사항)
      
      // 상세 피드백
      "feedback": {
        "summarize": "프로세스의 정의에 대해서만 설명함.",
        "keyword": ["온실가스", "탄소중립"], // 빠진 키워드 배열
        "facts": "프로세스와 스레드가 같다고 언급함.",
        "understanding": "자신만의 언어로 잘 표현했으나 전문 용어가 부족함.",
        
        // ★ 핵심: 1등과의 비교 피드백 (Personalized)
        "personalized": "1위 사용자는 'OS'의 개념까지 확장하여 설명했습니다. 사용자님도 해결책을 추가하면 더 높은 점수를 받을 수 있습니다."
      }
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


<p><strong>상황:</strong> 결과를 조회할 때 발생할 수 있는 통신 에러.</p>

HTTP Code | Error Code | 발생 상황 (Condition) | 해결 가이드
-- | -- | -- | --
400 | MISSING_USER_ID | userId 파라미터 누락 | 잘못된 요청 처리
404 | CHALLENGE_NOT_FOUND | 잘못된 challengeId로 조회 | "해당 챌린지 정보를 찾을 수 없습니다."
404 | RESULT_NOT_FOUND | (오류) 집계가 끝났는데 데이터가 소실됨 | "결과 데이터를 불러올 수 없습니다."


<h3>4.5. 챌린지 진행 상태 및 예외</h3>
<p>200/ status</p>

Status 값 | 의미 | 프론트엔드 행동 (UI)
-- | -- | --
CALCULATING | [22:10 ~ 22:30] 집계 및 랭킹 산정 중 | "열심히 채점 중입니다... (오픈 예정: 22:30)" 화면 표시
COMPLETED | [22:30 ~] 집계 완료, 결과 공개 | 랭킹(Top 3) 및 내 점수/피드백 화면 표시
NOT_PARTICIPATED | 집계는 끝났는데, 나는 참여 안 함 | 명예의 전당(Top 3)만 보여주고, 내 결과는 "참여 기록 없음" 표시
FAILED | 내 오디오 분석 실패 (녹음 불량 등) | 명예의 전당은 보여주되, 내 결과에 "분석 실패" 사유 표시


