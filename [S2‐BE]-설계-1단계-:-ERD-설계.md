# MINE ERD 설계서

> **서비스명**: mine (마인) - "말하면서 내 것으로"  
> **목표**: 음성 기반 학습 앱 수준의 확장성  
> **초기 사용자**: 50명 (팀원 섭외 48명 + 자연 유입 2명)

### [테이블 정의서](https://www.notion.so/MINE-ERD-2dcb5ab3a8c280e1bdb4f41352311690)
### [ERD CLOUD](https://www.erdcloud.com/d/nGvAdeciuc4X2SszK)
---

## 📋 테이블 목록 (18개)

| # | 도메인 | 테이블명 | 설명 |
|---|--------|----------|------|
| 1 | 회원 | users | 회원 정보 |
| 2 | 회원 | user_devices | 기기 및 브라우저 알림 토큰 |
| 3 | 학습 | categories | 카테고리 |
| 4 | 학습 | keywords | 키워드 |
| 5 | 학습 | scoring_criteria | 채점 기준 |
| 6 | 학습 | cards | 학습 카드 |
| 7 | 학습 | card_attempts | 카드 학습 시도 |
| 8 | 학습 | card_feedbacks | 카드 피드백 |
| 9 | PvP | pvp_rooms | PvP 대결 방 |
| 10 | PvP | pvp_submissions | PvP 제출 |
| 11 | PvP | pvp_feedbacks | PvP 피드백 |
| 12 | 챌린지 | challenges | 일일 챌린지 |
| 13 | 챌린지 | challenge_attempts | 챌린지 도전 |
| 14 | 챌린지 | challenge_results | 챌린지 결과 |
| 15 | 챌린지 | challenge_rankings | 챌린지 랭킹 |
| 16 | 공통 | notifications | 알림 |
| 17 | 공통 | notification_logs | 알림 전송 이력 |
| 18 | 공통 | forbidden_words | 금지어 |

---

## 🧑‍💻 회원 도메인

### 1. users (회원)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 회원 고유 식별자 |
| oauth_id | VARCHAR(50) | NOT NULL | - | OAuth 고유 ID |
| oauth_provider | VARCHAR(20) | ENUM, NOT NULL | 'KAKAO' | 로그인 제공자 |
| nickname | VARCHAR(20) | UNIQUE, NOT NULL | - | 닉네임 (1~20자) |
| profile_image_url | VARCHAR(500) | NULL | NULL | 프로필 이미지 URL |
| profile_image_key | VARCHAR(200) | NULL | NULL | S3 객체 키 |
| level | INT | NOT NULL | 1 | 유저 레벨 |
| total_card_count | INT | NOT NULL | 0 | 총 학습 카드 수 |
| consecutive_days | INT | NOT NULL | 0 | 연속 접속일 |
| win_count | INT | NOT NULL | 0 | PvP 승리 횟수 |
| last_login_at | TIMESTAMPTZ | NOT NULL | now() | 마지막 로그인 일시 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 가입 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |
| deleted_at | TIMESTAMPTZ | NULL | NULL | 탈퇴 일시 |

**UNIQUE**
- `uk_users_oauth_id_provider` (oauth_id, oauth_provider)
- `uk_users_nickname` (nickname) WHERE deleted_at IS NULL

**ENUM: oauth_provider_type**

| 값 | 설명 |
|----|------|
| KAKAO | 카카오 로그인 |
| GOOGLE | 구글 로그인 |
| APPLE | 애플 로그인 |

**동기화**

| 이벤트 | 업데이트 내용 |
|--------|---------------|
| 카드 생성 | total_card_count++, level 재계산 |
| 카드 삭제 | 변동 없음 |
| PvP 승리 | win_count++ |
| 로그인 | last_login_at 갱신, consecutive_days 계산 |

---

### 2. user_devices (기기 및 브라우저 알림 토큰)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 기기 고유 식별자 |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 소유 유저 ID |
| token | TEXT | NOT NULL | - | FCM 토큰 (Web Push Endpoint) |
| agent_type | VARCHAR(20) | ENUM, NOT NULL | 'CHROME' | 브라우저 타입 |
| platform | VARCHAR(20) | ENUM, NOT NULL | 'MOBILE_WEB' | 플랫폼 |
| is_standalone | BOOLEAN | NOT NULL | FALSE | PWA 모드 여부 |
| last_active_at | TIMESTAMPTZ | NOT NULL | now() | 마지막 활동 일시 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 최초 등록 일시 |
| deleted_at | TIMESTAMPTZ | NULL | NULL | 토큰 만료 일시 |

**UNIQUE**
- `uk_devices_token` (user_id, token) WHERE deleted_at IS NULL

**INDEX**
- `idx_devices_user_active` (user_id, last_active_at DESC) WHERE deleted_at IS NULL

**FK 삭제 정책**
- FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE

**ENUM: agent_type**

| 값 | 설명 |
|----|------|
| CHROME | 안드로이드 크롬, PC 크롬 |
| SAFARI | iOS 사파리, Mac 사파리 |
| SAMSUNG | 삼성 인터넷 |
| OTHER | 기타 브라우저 |

**ENUM: platform**

| 값 | 설명 |
|----|------|
| MOBILE_WEB | 스마트폰/태블릿 웹 |
| DESKTOP_WEB | PC 웹 |

**동기화**

| 이벤트 | 업데이트 내용 |
|--------|---------------|
| 알림 전송 성공 | last_active_at = NOW() |
| 토큰 무효화 응답 | deleted_at = NOW() |
| 로그아웃 | deleted_at = NOW() |

---

## 📚 학습 도메인

### 3. categories (카테고리)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 카테고리 식별자 |
| name | VARCHAR(20) | UNIQUE, NOT NULL | - | 카테고리명 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |

**UNIQUE**
- `uk_categories_name` (name)

---

### 4. keywords (키워드)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 키워드 식별자 |
| category_id | BIGINT | FK → categories.id, NOT NULL | - | 소속 카테고리 ID |
| text | VARCHAR(50) | NOT NULL | - | 키워드 텍스트 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |

**UNIQUE**
- `uk_keywords_category_text` (category_id, text)

---

### 5. scoring_criteria (채점 기준)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | IDENTITY | 채점 기준 식별자 |
| keyword_id | BIGINT | FK → keywords.id, NOT NULL | - | 기준이 적용되는 키워드 |
| criteria_json | JSONB | NOT NULL | - | 채점 기준 원본 |
| version | INT | NOT NULL | 1 | 기준 버전 |
| is_active | BOOLEAN | NOT NULL | TRUE | 현재 적용 중 여부 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**UNIQUE**
- `uk_scoring_keyword_version` (keyword_id, version)
- `uk_scoring_keyword_active` (keyword_id) WHERE is_active = TRUE

**INDEX**
- `idx_scoring_keyword_active` (keyword_id, is_active)
- `idx_scoring_created` (created_at DESC)

**동기화**
- 매일 00:00 업데이트 시: 기존 활성 row를 is_active = FALSE로 비활성화 후 새 버전 INSERT

---

### 6. cards (학습 카드)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 카드 식별자 |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 소유 유저 ID |
| category_id | BIGINT | FK → categories.id, NOT NULL | - | 카테고리 ID |
| category_text | VARCHAR(20) | NOT NULL | - | 카테고리 텍스트 |
| keyword_id | BIGINT | FK → keywords.id, NOT NULL | - | 학습 키워드 ID |
| keyword_text | VARCHAR(50) | NOT NULL | - | 키워드 텍스트 |
| title | VARCHAR(20) | NULL | NULL | 카드 이름 |
| best_level | SMALLINT | NOT NULL | 0 | 최고 달성 레벨 |
| attempt_count | SMALLINT | NOT NULL | 0 | 시도 횟수 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| updated_at | TIMESTAMPTZ | NOT NULL | now() | 수정 일시 |
| deleted_at | TIMESTAMPTZ | NULL | NULL | 삭제 일시 |

**UNIQUE**
- `uk_cards_user_keyword` (user_id, keyword_id) WHERE deleted_at IS NULL

**INDEX**
- `idx_cards_user_active` (user_id, deleted_at)
- `idx_cards_user_category` (user_id, category_id, deleted_at)
- `idx_cards_user_created` (user_id, created_at DESC) WHERE deleted_at IS NULL

**동기화**

| 이벤트 | 업데이트 내용 |
|--------|---------------|
| 카드 생성 | category_id, keyword_text 저장 |
| 피드백 생성 | attempt_count++, best_level 갱신 |

---

### 7. card_attempts (카드 학습 시도)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 시도 식별자 |
| card_id | BIGINT | FK → cards.id, NOT NULL | - | 소속 카드 ID |
| attempt_no | SMALLINT | NOT NULL, CHECK(1~5) | - | 회차 (1~5) |
| audio_url | VARCHAR(500) | NULL | NULL | 녹음 파일 URL |
| stt_text | TEXT | NULL | NULL | STT 변환 텍스트 |
| status | VARCHAR(20) | NOT NULL | 'READY' | 처리 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 시도 시각 |
| submitted_at | TIMESTAMPTZ | NULL | NULL | 제출 완료 시각 |
| finished_at | TIMESTAMPTZ | NULL | NULL | 분석 완료 시각 |

**UNIQUE**
- `uk_attempts_card_no` (card_id, attempt_no)

**INDEX**
- `idx_attempts_card_created` (card_id, created_at DESC)
- `idx_attempts_status` (status, created_at)

**ENUM: status**

| 값 | 설명 |
|----|------|
| READY | 시도 생성됨 |
| RECORDING | 녹음 중 |
| UPLOADED | 녹음 완료 |
| ANALYZING | AI 분석 중 |
| DONE | 분석 완료 |
| FAILED | 실패 |

---

### 8. card_feedbacks (카드 피드백)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| attempt_id | BIGINT | PK, FK → card_attempts.id | - | 시도 1개당 피드백 1개 |
| overall_score | INT | CHECK(0~100) | NULL | 성취도 점수 |
| level | SMALLINT | NOT NULL, CHECK(1~5) | - | 성취도 레벨 |
| feedback_json | JSONB | NOT NULL | - | AI 피드백 원본 |
| model_version | VARCHAR(20) | NOT NULL | - | 프롬프트/모델 버전 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |

**동기화**

| 이벤트 | 업데이트 대상 | 내용 |
|--------|--------------|------|
| 피드백 생성 | cards | attempt_count++, best_level 갱신 |
| 피드백 생성 | card_attempts | status = 'DONE' |

---

## ⚔️ PvP 도메인

### 9. pvp_rooms (PvP 대결 방)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 방 식별자 |
| category_id | BIGINT | FK → categories.id, NOT NULL | - | 대결 카테고리 ID |
| category_text | VARCHAR(50) | NULL | NULL | 카테고리 텍스트 |
| keyword_id | BIGINT | FK → keywords.id, NULL | NULL | 확정된 키워드 ID |
| keyword_text | VARCHAR(50) | NULL | NULL | 키워드 텍스트 |
| host_user_id | BIGINT | FK → users.id, NOT NULL | - | 호스트 ID |
| host_nickname | VARCHAR(20) | NOT NULL | - | 호스트 닉네임 |
| guest_user_id | BIGINT | FK → users.id, NULL | NULL | 게스트 ID |
| guest_nickname | VARCHAR(20) | NULL | NULL | 게스트 닉네임 |
| winner_user_id | BIGINT | FK → users.id, NULL | NULL | 승자 ID |
| room_name | VARCHAR(10) | NOT NULL | - | 방 이름 |
| status | VARCHAR(20) | NOT NULL | 'OPEN' | 방 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |
| matched_at | TIMESTAMPTZ | NULL | NULL | 매칭 완료 시각 |
| started_at | TIMESTAMPTZ | NULL | NULL | 대결 시작 시각 |
| finished_at | TIMESTAMPTZ | NULL | NULL | 대결 종료 시각 |

**INDEX**
- `idx_rooms_status_category` (status, category_id, created_at DESC)
- `idx_rooms_host` (host_user_id, created_at DESC)
- `idx_rooms_guest` (guest_user_id, created_at DESC)
- `idx_rooms_status_created` (status, created_at)

**ENUM: status**

| 값 | 설명 |
|----|------|
| OPEN | 대기 중 |
| MATCHED | 매칭 완료 |
| THINKING | 생각 시간 |
| RECORDING | 녹음 진행 중 |
| ANALYZING | AI 분석 중 |
| FINISHED | 대결 완료 |
| CANCELED | 호스트 취소 |
| EXPIRED | 시간 만료 |

**동기화**

| 이벤트 | 업데이트 내용 |
|--------|---------------|
| 방 생성 | host_nickname 저장 |
| 게스트 입장 | guest_user_id, guest_nickname, matched_at, status='MATCHED' |
| 키워드 확정 | keyword_id, keyword_text |
| 대결 종료 | winner_user_id, finished_at, status='FINISHED' |

---

### 10. pvp_submissions (PvP 제출)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 제출 식별자 |
| room_id | BIGINT | FK → pvp_rooms.id, NOT NULL | - | 방 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 제출 유저 ID |
| audio_url | VARCHAR(500) | NULL | NULL | 녹음 파일 URL |
| stt_text | TEXT | NULL | NULL | STT 변환 텍스트 |
| status | VARCHAR(20) | NOT NULL | 'READY' | 제출 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |
| submitted_at | TIMESTAMPTZ | NULL | NULL | 제출 완료 시각 |
| finished_at | TIMESTAMPTZ | NULL | NULL | 분석 완료 시각 |

**UNIQUE**
- `uk_submissions_room_user` (room_id, user_id)

**INDEX**
- `idx_submissions_room` (room_id)
- `idx_submissions_status` (status, created_at)

**ENUM: status**

| 값 | 설명 |
|----|------|
| READY | 제출 대기 |
| RECORDING | 녹음 중 |
| UPLOADED | 녹음 완료 |
| ANALYZING | AI 분석 중 |
| DONE | 분석 완료 |
| FAILED | 실패 |

---

### 11. pvp_feedbacks (PvP 피드백)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 피드백 식별자 |
| room_id | BIGINT | FK → pvp_rooms.id, NOT NULL | - | 방 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 유저 ID |
| personal_feedback_json | JSONB | NOT NULL | - | 개인 피드백 |
| model_version | VARCHAR(20) | NOT NULL | - | 프롬프트/모델 버전 |
| score | INT | CHECK(0~100) | NULL | 점수 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |
| deleted_at | TIMESTAMPTZ | NULL | NULL | 삭제 시각 |

**UNIQUE**
- `uk_feedbacks_room_user` (room_id, user_id)

**INDEX**
- `idx_pvp_feedbacks_room` (room_id)

**동기화**

| 이벤트 | 업데이트 대상 | 내용 |
|--------|--------------|------|
| 피드백 생성 | pvp_submissions | status = 'DONE' |
| 양쪽 피드백 완료 | pvp_rooms | winner_user_id, status='FINISHED' |
| 양쪽 피드백 완료 | users (승자) | win_count++ |

---

## 🏆 챌린지 도메인

### 12. challenges (일일 챌린지)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 챌린지 식별자 |
| keyword_id | BIGINT | FK → keywords.id, NOT NULL | - | 오늘의 키워드 ID |
| keyword_text | VARCHAR(50) | NOT NULL | - | 키워드 텍스트 |
| challenge_date | DATE | UNIQUE, NOT NULL | - | 챌린지 날짜 |
| start_at | TIMESTAMPTZ | NOT NULL | - | 시작 시간 (22:00) |
| end_at | TIMESTAMPTZ | NOT NULL | - | 종료 시간 (22:09:59) |
| status | VARCHAR(20) | NOT NULL | 'SCHEDULED' | 챌린지 상태 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**UNIQUE**
- `uk_challenges_date` (challenge_date)

**INDEX**
- `idx_challenges_status` (status)
- `idx_challenges_date_status` (challenge_date DESC, status)

**ENUM: status**

| 값 | 설명 |
|----|------|
| SCHEDULED | 예정됨 |
| OPEN | 참여 가능 |
| CLOSED | 참여 마감 |
| ANALYZING | AI 분석 중 |
| COMPLETED | 결과 공개됨 |

---

### 13. challenge_attempts (챌린지 도전)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 도전 식별자 |
| challenge_id | BIGINT | FK → challenges.id, NOT NULL | - | 챌린지 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 도전 유저 ID |
| audio_url | VARCHAR(500) | NULL | NULL | 녹음 파일 URL |
| stt_text | TEXT | NULL | NULL | STT 변환 텍스트 |
| status | VARCHAR(20) | NOT NULL | 'READY' | 처리 상태 |
| submitted_at | TIMESTAMPTZ | NULL | NULL | 제출 완료 시각 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |
| finished_at | TIMESTAMPTZ | NOT NULL | now() | 분석 완료 시각 |

**UNIQUE**
- `uk_attempts_challenge_user` (challenge_id, user_id)

**INDEX**
- `idx_attempts_challenge` (challenge_id, submitted_at DESC)
- `idx_attempts_status` (status, created_at)

**ENUM: status**

| 값 | 설명 |
|----|------|
| READY | 도전 대기 |
| RECORDING | 녹음 중 |
| SUBMITTED | 제출 완료 |
| ANALYZING | AI 분석 중 |
| DONE | 분석 완료 |
| FAILED | 실패 |

---

### 14. challenge_results (챌린지 결과)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| attempt_id | BIGINT | PK, FK → challenge_attempts.id | - | 도전 1개당 결과 1개 |
| score | INT | NOT NULL, CHECK(0~100) | - | AI 평가 점수 |
| personal_feedback_json | JSONB | NOT NULL | - | 피드백 원본 |
| model_version | VARCHAR(20) | NOT NULL | - | 프롬프트/모델 버전 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 시각 |

---

### 15. challenge_rankings (챌린지 랭킹)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 랭킹 레코드 식별자 |
| challenge_id | BIGINT | FK → challenges.id, NOT NULL | - | 챌린지 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 유저 ID |
| user_nickname | VARCHAR(20) | NOT NULL | - | 유저 닉네임 |
| user_profile_image_url | VARCHAR(500) | NULL | NULL | 유저 프로필 이미지 |
| rank_no | INT | NOT NULL | - | 등수 |
| score | INT | NOT NULL | - | 점수 |
| attempt_id | BIGINT | FK → challenge_attempts.id, NOT NULL | - | 근거 도전 ID |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 스냅샷 생성 시각 |

**UNIQUE**
- `uk_rankings_challenge_user` (challenge_id, user_id)

**INDEX**
- `idx_rankings_challenge_rank` (challenge_id, rank_no)
- `idx_rankings_user` (user_id, created_at DESC)

---

## 🔔 공통 도메인

### 16. notifications (알림)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 알림 식별자 |
| user_id | BIGINT | FK → users.id, NOT NULL | - | 수신 유저 ID |
| type | VARCHAR(30) | NOT NULL | - | 알림 유형 |
| title | VARCHAR(100) | NOT NULL | - | 알림 제목 |
| content | VARCHAR(500) | NULL | NULL | 알림 내용 |
| reference_id | BIGINT | NULL | NULL | 참조 ID |
| reference_type | VARCHAR(20) | NULL | NULL | 참조 타입 |
| is_read | BOOLEAN | NOT NULL | FALSE | 읽음 여부 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**INDEX**
- `idx_notifications_user_unread` (user_id, is_read, created_at DESC)
- `idx_notifications_user_created` (user_id, created_at DESC)

**ENUM: type**

| 값 | 설명 |
|----|------|
| LEVEL_UP | 레벨업 축하 |
| CARD_COMPLETE | 학습 카드 완료 |
| PVP_MATCHED | PvP 매칭 완료 |
| PVP_RESULT | PvP 결과 |
| CHALLENGE_OPEN | 챌린지 오픈 알림 |
| CHALLENGE_RESULT | 챌린지 결과 알림 |
| SYSTEM | 시스템 공지 |

---

### 17. notification_logs (알림 전송 이력)

| 컬럼명 | 타입 | 제약 | 설명 |
|--------|------|------|------|
| id | BIGINT | PK | 로그 ID |
| notification_id | BIGINT | FK, NOT NULL | 원본 알림 ID |
| device_id | BIGINT | FK, NOT NULL | 수신 기기 ID |
| user_id | BIGINT | FK, NOT NULL | 수신 유저 ID |
| status | VARCHAR(20) | NOT NULL | 전송 상태 |
| provider | VARCHAR(10) | NOT NULL | 사용된 제공자 |
| error_code | VARCHAR(50) | NULL | 실패 시 에러 코드 |
| error_message | TEXT | NULL | 실패 상세 메시지 |
| retry_count | SMALLINT | NOT NULL | 재시도 횟수 |
| sent_at | TIMESTAMPTZ | NULL | 전송 시각 |
| delivered_at | TIMESTAMPTZ | NULL | 수신 확인 시각 |
| created_at | TIMESTAMPTZ | NOT NULL | 생성일 |

**INDEX**
- `idx_logs_notification_status` (notification_id, status)
- `idx_logs_user_created` (user_id, created_at DESC)
- `idx_logs_status_retry` (status, retry_count, created_at)
- `idx_logs_sent` (sent_at)

---

### 18. forbidden_words (금지어)

| 컬럼명 | 데이터 타입 | 제약조건 | 기본값 | 설명 |
|--------|------------|---------|--------|------|
| id | BIGINT | PK | - | 금지어 식별자 |
| word | VARCHAR(50) | UNIQUE, NOT NULL | - | 금지어 텍스트 |
| type | VARCHAR(20) | NOT NULL | 'COMMON' | 적용 범위 |
| created_at | TIMESTAMPTZ | NOT NULL | now() | 생성 일시 |

**UNIQUE**
- `uk_forbidden_word` (word)

**INDEX**
- `idx_forbidden_type` (type)

**ENUM: type**

| 값 | 설명 |
|----|------|
| COMMON | 공통 (닉네임 + 방이름) |
| NICKNAME | 닉네임 전용 |
| ROOM_NAME | 방이름 전용 |

---

## 📊 반정규화 동기화 매트릭스

| 이벤트 | 대상 테이블 | 업데이트 컬럼 |
|--------|------------|---------------|
| 카드 생성 | users | total_card_count++, level 재계산 |
| 카드 생성 | cards | category_id, keyword_text |
| 피드백 생성 | cards | attempt_count++, best_level |
| PvP 방 생성 | pvp_rooms | host_nickname |
| 게스트 입장 | pvp_rooms | guest_nickname |
| 키워드 확정 | pvp_rooms | keyword_text |
| PvP 종료 (승자) | users | win_count++ |
| 챌린지 생성 | challenges | keyword_text |
| 랭킹 생성 | challenge_rankings | user_nickname, user_profile_image_url |

---

## 📐 ER 다이어그램
```
users ─┬─ 1:N ─ user_devices
       ├─ 1:N ─ cards ─ 1:N ─ card_attempts ─ 1:1 ─ card_feedbacks
       ├─ 1:N ─ notifications
       ├─ 1:N ─ pvp_rooms (host/guest/winner)
       ├─ 1:N ─ pvp_submissions
       ├─ 1:N ─ pvp_feedbacks
       ├─ 1:N ─ challenge_attempts
       └─ 1:N ─ challenge_rankings

categories ─ 1:N ─ keywords ─┬─ 1:N ─ cards
                             ├─ 1:N ─ pvp_rooms
                             ├─ 1:N ─ challenges
                             └─ 1:N ─ scoring_criteria

pvp_rooms ─┬─ 1:N ─ pvp_submissions
           └─ 1:N ─ pvp_feedbacks

challenges ─┬─ 1:N ─ challenge_attempts ─ 1:1 ─ challenge_results
            └─ 1:N ─ challenge_rankings

notifications ─ 1:N ─ notification_logs
```

---