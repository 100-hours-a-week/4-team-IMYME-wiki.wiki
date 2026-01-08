## MINE ERD
### [테이블 정의서](https://www.notion.so/MINE-ERD-2dcb5ab3a8c280e1bdb4f41352311690)
### [ERD CLOUD](https://www.erdcloud.com/d/nGvAdeciuc4X2SszK)

<br>

## 🧑‍💻 회원 도메인

---

### 1. users (회원)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 회원 고유 식별자 |
| oauth_provider | VARCHAR(20) | NOT NULL | - | OAuth 제공자 (KAKAO) |
| oauth_id | VARCHAR(50) | UNIQUE, NOT NULL | - | OAuth 고유 ID |
| nickname | VARCHAR(20) | NOT NULL | - | 닉네임 (1~20자) |
| profile_image_url | VARCHAR(500) | NULL | NULL | 프로필 이미지 URL |
| level | INT | NOT NULL | 1 | 유저 레벨 |
| total_card_count | INT | NOT NULL, CHECK(>=0) | 0 | 총 학습 카드 수 |
| consecutive_days | INT | NOT NULL, CHECK(>=0) | 0 | 연속 접속일 |
| win_count | INT | NOT NULL, CHECK(>=0) | 0 | PvP 승리 횟수 |
| last_login_at | TIMESTAMPTZ | NOT NULL | now() | 마지막 로그인 일시 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 가입 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |
| deleted_at | TIMESTAMPTZ | NOT NULL | now() | 탈퇴 일시 |

**UNIQUE**

- `uk_users_oauth_id_provider` (oauth_id, oauth_provider)

**INDEX**

- `idx_users_nickname` (nickname) - 닉네임 검색용

**동기화**

| 이벤트 | 업데이트 내용 |
| --- | --- |
| 카드 생성 | total_card_count++, level = total_card_count / 5 + 1 |
| 카드 삭제 | total_card_count--, level 재계산 |
| PvP 승리 | win_count++ |
| PvP 패배 | lose_count++ |
| 로그인 | last_login_at, consecutive_days 계산 |

---

## 📚 학습 도메인

---

### 2. categories (카테고리) ✅

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 카테고리 식별자 |
| name | VARCHAR(20) | UNIQUE, NOT NULL | - | 카테고리명 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |

**UNIQUE**

- `uk_categories_name` (name)

**동기화**

- 없음 (마스터 데이터)

---

### 3. keywords (키워드) ✅

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 키워드 식별자 |
| category_id | BIGINT | FK → [categories.id](http://categories.id/), NOT NULL | - | 소속 카테고리 ID |
| text | VARCHAR(50) | NOT NULL | - | 키워드 텍스트 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |

**UNIQUE**

- `uk_keywords_category_text` (category_id, text)

**동기화**

- 없음 (마스터 데이터)

---

### 4. cards (학습 카드)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 카드 식별자 |
| user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 소유 유저 ID |
| category_id | BIGINT | FK → [categories.id](http://categories.id/), NOT NULL | - | 카테고리 ID |
| category_text | VARCHAR(50) | NOT NULL | - | 카테고리 텍스트 |
| keyword_id | BIGINT | FK → [keywords.id](http://keywords.id/), NOT NULL | - | 학습 키워드 ID |
| keyword_text | VARCHAR(50) | NOT NULL | - | 키워드 텍스트 |
| title | VARCHAR(20) | NULL | NULL | 카드 이름 |
| best_level | SMALLINT | NOT NULL | 0 | 최고 달성 레벨 |
| attempt_count | SMALLINT | NOT NULL | 0 | 시도 횟수 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |
| deleted_at | TIMESTAMPTZ | NULL | NULL | 삭제 일시 (Soft Delete) |

**UNIQUE (부분)**

- `uk_cards_user_keyword_no` (user_id, keyword_id, card_no) WHERE deleted_at IS NULL

**INDEX**

- `idx_cards_user_active` (user_id, deleted_at) - 내 카드 목록
- `idx_cards_user_category` (user_id, category_id, deleted_at) - 카테고리별 필터링
- `idx_cards_user_created` (user_id, created_at DESC) WHERE deleted_at IS NULL - 최근 카드

**동기화**

| 이벤트 | 업데이트 내용 |
| --- | --- |
| 카드 생성 | category_id, keyword_text 저장 (keywords 조인) |
| 피드백 생성 | attempt_count++, best_level = MAX(기존, 새 level) |

---

### 5. card_attempts (카드 학습 시도)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 시도 식별자 |
| card_id | BIGINT | FK → [cards.id](http://cards.id/), NOT NULL | - | 소속 카드 ID |
| attempt_no | SMALLINT | NOT NULL, CHECK(1~5) | - | 회차 (1~5) |
| audio_url | VARCHAR(500) | NULL | NULL | 녹음 파일 URL |
| stt_text | TEXT | NULL | NULL | STT 변환 텍스트 |
| status | VARCHAR(20) | NOT NULL | 'READY' | 처리 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 시도 시각 |

**UNIQUE**

- `uk_attempts_card_no` (card_id, attempt_no)

**INDEX**

- `idx_attempts_card_created` (card_id, created_at DESC) - 카드별 최신 시도 조회
- `idx_attempts_status` (status, created_at) - 비동기 작업 처리용

**ENUM: status**

| 값 | 설명 |
| --- | --- |
| READY | 시도 생성됨 |
| RECORDING | 녹음 중 |
| UPLOADED | 녹음 완료 |
| ANALYZING | AI 분석 중 |
| DONE | 분석 완료 |
| FAILED | 실패 |

**동기화**

- 없음 (상태 변경은 직접 UPDATE)

---

### 6. card_feedbacks (카드 피드백)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| attempt_id | BIGINT | PK, FK → card_attempts.id | - | 시도 1개당 피드백 1개 |
| overall_score | INT | CHECK(0~100) | NULL | 성취도 점수 |
| level | SMALLINT | NOT NULL, CHECK(1~5) | - | 성취도 레벨 |
| feedback_json | JSONB | NOT NULL | - | AI 피드백 원본 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |

**feedback_json 구조**

```json
{
  "summary": "3줄 요약",
  "keyword_check": { "found": [...], "missing": [...] },
  "fact_check": { "correct": [...], "incorrect": [...] },
  "understanding": "이해도 분석",
  "situational": "상황별 피드백"
}
```

**동기화**

| 이벤트 | 업데이트 대상 | 내용 |
| --- | --- | --- |
| 피드백 생성 | cards | attempt_count++, best_level 갱신 |
| 피드백 생성 | card_attempts | status = 'DONE' |

---

## ⚔️ PvP 도메인

---

### 7. pvp_rooms (PvP 대결 방) ✅

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 방 식별자 |
| category_id | BIGINT | FK → [categories.id](http://categories.id/), NOT NULL | - | 대결 카테고리 ID |
| category_text | VARCHAR(50) | NULL | NULL | 카테고리 텍스트 |
| keyword_id | BIGINT | FK → [keywords.id](http://keywords.id/), NULL | NULL | 확정된 키워드 ID |
| keyword_text | VARCHAR(50) | NULL | NULL | 키워드 텍스트 |
| host_user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 호스트 ID |
| host_nickname | VARCHAR(20) | NOT NULL | - | 호스트 닉네임 |
| guest_user_id | BIGINT | FK → [users.id](http://users.id/), NULL | NULL | 게스트 ID |
| guest_nickname | VARCHAR(20) | NULL | NULL | 게스트 닉네임 |
| winner_user_id | BIGINT | FK → [users.id](http://users.id/), NULL | NULL | 승자 ID |
| room_name | VARCHAR(10) | NOT NULL | - | 방 이름 (2~10자) |
| status | VARCHAR(20) | NOT NULL | 'OPEN' | 방 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| matched_at | TIMESTAMPTZ | NULL | NULL | 매칭 완료 시각 |
| started_at | TIMESTAMPTZ | NULL | NULL | 대결 시작 시각 |
| finished_at | TIMESTAMPTZ | NULL | NULL | 대결 종료 시각 |
| deleted_at |  |  |  |  |

**INDEX**

- `idx_rooms_status_category` (status, category_id, created_at DESC) - 대기방 목록
- `idx_rooms_host` (host_user_id, created_at DESC) - 내가 만든 방
- `idx_rooms_guest` (guest_user_id, created_at DESC) - 내가 참가한 방
- `idx_rooms_status_created` (status, created_at) - 만료 방 정리용

**ENUM: status**

| 값 | 설명 |
| --- | --- |
| OPEN | 대기 중 (게스트 모집) |
| MATCHED | 매칭 완료 (키워드 생성 중) |
| THINKING | 생각 시간 (30초) |
| RECORDING | 녹음 진행 중 |
| ANALYZING | AI 분석 중 |
| FINISHED | 대결 완료 |
| CANCELED | 호스트 취소 |
| EXPIRED | 시간 만료 |

**동기화**

| 이벤트 | 업데이트 내용 |
| --- | --- |
| 방 생성 | host_nickname 저장 |
| 게스트 입장 | guest_user_id, guest_nickname, matched_at, status='MATCHED' |
| 키워드 확정 | keyword_id, keyword_text |
| 대결 종료 | winner_user_id, is_draw, finished_at, status='FINISHED' |

---

### 8. pvp_submissions (PvP 제출)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 제출 식별자 |
| room_id | BIGINT | FK → pvp_rooms.id, NOT NULL | - | 방 ID |
| user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 제출 유저 ID |
| audio_url | VARCHAR(500) | NULL | NULL | 녹음 파일 URL |
| stt_text | TEXT | NULL | NULL | STT 변환 텍스트 |
| duration_sec | SMALLINT | CHECK(0~60) | NULL | 녹음 시간 (초) |
| status | VARCHAR(20) | NOT NULL | 'READY' | 제출 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |
| submitted_at | TIMESTAMPTZ | NULL | NULL | 제출 완료 시각 |

**UNIQUE**

- `uk_submissions_room_user` (room_id, user_id)

**INDEX**

- `idx_submissions_room` (room_id) - 방별 제출 목록
- `idx_submissions_status` (status, created_at) - 비동기 작업 처리용

**ENUM: status**

| 값 | 설명 |
| --- | --- |
| READY | 제출 대기 |
| RECORDING | 녹음 중 |
| UPLOADED | 녹음 완료 |
| ANALYZING | STT/AI 분석 중 |
| DONE | 분석 완료 |
| FAILED | 실패 |

**동기화**

- 없음 (상태 변경은 직접 UPDATE)

---

### 9. pvp_feedbacks (PvP 피드백)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 피드백 식별자 |
| room_id | BIGINT | FK → pvp_rooms.id, NOT NULL | - | 방 ID |
| user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 유저 ID |
| personal_feedback_json | JSONB | NOT NULL | - | 개인 피드백 |
| score | INT | CHECK(0~100) | NULL | 점수 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |
| deleted_at | TIMESTAMPTZ | NULL | NULL | 삭제(숨김) 일시. `NULL`이면 활성 데이터, 값이 있으면 소프트 삭제됨 |

**UNIQUE**

- `uk_feedbacks_room_user` (room_id, user_id)

**INDEX**

- `idx_pvp_feedbacks_room` (room_id) - 방별 피드백 조회

**personal_feedback_json 구조**

```json
{
  "summary": "요약",
  "keyword_check": { ... },
  "fact_check": { ... },
  "understanding": "..."
}

```

**compare_feedback_json 구조**

```json
{
  "winning_point": "승부처 분석",
  "benchmarking": {
    "style": { "me": "...", "opponent": "..." },
    "core_keyword": { "me": "...", "opponent": "..." },
    "structure": { "me": "...", "opponent": "..." }
  },
  "emotion_analysis": "감정 분석",
  "cognitive_analysis": "인지 발달",
  "missed_points": ["놓친 부분들"]
}

```

**동기화**

| 이벤트 | 업데이트 대상 | 내용 |
| --- | --- | --- |
| 피드백 생성 | pvp_submissions | status = 'DONE' |
| 양쪽 피드백 완료 | pvp_rooms | winner_user_id, is_draw, status='FINISHED' |
| 양쪽 피드백 완료 | users (승자) | win_count++ |
| 양쪽 피드백 완료 | users (패자) | lose_count++ |

---

## 🏆 챌린지 도메인

---

### 10. challenges (일일 챌린지)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 챌린지 식별자 |
| keyword_id | BIGINT | FK → [keywords.id](http://keywords.id/), NOT NULL | - | 오늘의 키워드 ID |
| keyword_text | VARCHAR(50) | NOT NULL | - | 키워드 텍스트 |
| challenge_date | DATE | UNIQUE, NOT NULL | - | 챌린지 날짜 |
| start_at | TIMESTAMPTZ | NOT NULL | - | 시작 시간 (22:00:00) |
| end_at | TIMESTAMPTZ | NOT NULL | - | 종료 시간 (22:09:59) |
| status | VARCHAR(20) | NOT NULL | 'SCHEDULED' | 챌린지 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**UNIQUE**

- `uk_challenges_date` (challenge_date)

**INDEX**

- `idx_challenges_status` (status) - 상태별 조회
- `idx_challenges_date_status` (challenge_date DESC, status) - 최근 챌린지 조회

**ENUM: status**

| 값 | 설명 |
| --- | --- |
| SCHEDULED | 예정됨 |
| OPEN | 참여 가능 (22:00 ~ 22:09:59) |
| CLOSED | 참여 마감 |
| ANALYZING | AI 분석 중 (22:12 ~) |
| COMPLETED | 결과 공개됨 |

**동기화**

| 이벤트 | 업데이트 내용 |
| --- | --- |
| 챌린지 생성 | keyword_text 저장 |
| 22:00 | status = 'OPEN' |
| 22:10 | status = 'CLOSED' |
| 22:12 | status = 'ANALYZING' |
| 분석 완료 | status = 'COMPLETED' |

---

### 11. challenge_attempts (챌린지 도전)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 도전 식별자 |
| challenge_id | BIGINT | FK → [challenges.id](http://challenges.id/), NOT NULL | - | 챌린지 ID |
| user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 도전 유저 ID |
| audio_url | VARCHAR(500) | NULL | NULL | 녹음 파일 URL |
| stt_text | TEXT | NULL | NULL | STT 변환 텍스트 |
| status | VARCHAR(20) | NOT NULL | 'READY' | 처리 상태 |
| submitted_at | TIMESTAMPTZ | NULL | NULL | 제출 완료 시각 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |

**UNIQUE**

- `uk_attempts_challenge_user` (challenge_id, user_id)

**INDEX**

- `idx_attempts_challenge` (challenge_id, submitted_at DESC) - 챌린지별 도전 목록
- `idx_attempts_status` (status, created_at) - 비동기 작업 처리용

**ENUM: status**

| 값 | 설명 |
| --- | --- |
| READY | 도전 대기 |
| RECORDING | 녹음 중 |
| SUBMITTED | 제출 완료 |
| ANALYZING | AI 분석 중 |
| DONE | 분석 완료 |
| FAILED | 실패 |

**동기화**

- 없음 (상태 변경은 직접 UPDATE)

---

### 12. challenge_results (챌린지 결과)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| attempt_id | BIGINT | PK, FK → challenge_attempts.id | - | 도전 1개당 결과 1개 |
| score | INT | NOT NULL, CHECK(0~100) | - | AI 평가 점수 |
| personal_feedback_json | JSONB | NOT NULL | - | 피드백 원본 |
| compare_feedback_json | JSONB | NOT NULL | - | 비교/랭킹 기반 피드백 |
| generated_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |

**feedback_json 구조**

```json
{
  "summary": "요약",
  "keyword_check": { ... },
  "fact_check": { ... },
  "understanding": "..."
}
```

**동기화**

| 이벤트 | 업데이트 대상 | 내용 |
| --- | --- | --- |
| 결과 생성 | challenge_attempts | status = 'DONE' |

---

### 13. challenge_rankings (챌린지 랭킹)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 랭킹 레코드 식별자 |
| challenge_id | BIGINT | FK → [challenges.id](http://challenges.id/), NOT NULL | - | 챌린지 ID |
| user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 유저 ID |
| user_nickname | VARCHAR(20) | NOT NULL | - | 유저 닉네임 |
| user_profile_image_url | VARCHAR(500) | NULL | NULL | 유저 프로필 이미지 |
| rank_no | INT | NOT NULL, CHECK(>=1) | - | 등수 |
| score | INT | NOT NULL, CHECK(0~100) | - | 점수 |
| attempt_id | BIGINT | FK → challenge_attempts.id, NOT NULL | - | 근거 도전 ID |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 스냅샷 생성 시각 |

**UNIQUE**

- `uk_rankings_challenge_user` (challenge_id, user_id)

**INDEX**

- `idx_rankings_challenge_rank` (challenge_id, rank_no) - Top N 조회
- `idx_rankings_user` (user_id, created_at DESC) - 내 랭킹 히스토리

**동기화**

| 이벤트 | 업데이트 내용 |
| --- | --- |
| 랭킹 생성 | user_nickname, user_profile_image_url 스냅샷 저장 |

---

## 🔔 공통 도메인

---

### 14. notifications (알림)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 알림 식별자 |
| user_id | BIGINT | FK → [users.id](http://users.id/), NOT NULL | - | 수신 유저 ID |
| type | VARCHAR(30) | NOT NULL | - | 알림 유형 |
| title | VARCHAR(100) | NOT NULL | - | 알림 제목 |
| content | VARCHAR(500) | NULL | NULL | 알림 내용 |
| reference_id | BIGINT | NULL | NULL | 참조 ID |
| reference_type | VARCHAR(20) | NULL | NULL | 참조 타입 |
| is_read | BOOLEAN | NOT NULL | FALSE | 읽음 여부 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**INDEX**

- `idx_notifications_user_unread` (user_id, is_read, created_at DESC) - 안 읽은 알림
- `idx_notifications_user_created` (user_id, created_at DESC) - 전체 알림 목록

**ENUM: type**

| 값 | 설명 |
| --- | --- |
| LEVEL_UP | 레벨업 축하 |
| CARD_COMPLETE | 학습 카드 완료 (5회) |
| PVP_MATCHED | PvP 매칭 완료 |
| PVP_RESULT | PvP 결과 |
| CHALLENGE_OPEN | 챌린지 오픈 알림 |
| CHALLENGE_RESULT | 챌린지 결과 알림 |
| SYSTEM | 시스템 공지 |

**ENUM: reference_type**

| 값 | 설명 |
| --- | --- |
| CARD | 학습 카드 |
| PVP_ROOM | PvP 방 |
| CHALLENGE | 챌린지 |
| USER | 유저 |

**동기화**

- 없음 (INSERT only)

---

### 15. forbidden_words (금지어)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | PK | - | 금지어 식별자 |
| word | VARCHAR(50) | UNIQUE, NOT NULL | - | 금지어 텍스트 |
| type | VARCHAR(20) | NOT NULL | 'COMMON' | 적용 범위 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**UNIQUE**

- `uk_forbidden_word` (word)

**INDEX**

- `idx_forbidden_type` (type) - 검사 시 필터링

**ENUM: type**

| 값 | 설명 |
| --- | --- |
| COMMON | 공통 (닉네임 + 방이름) |
| NICKNAME | 닉네임 전용 |
| ROOM_NAME | 방이름 전용 |

**동기화**

- 없음 (마스터 데이터)