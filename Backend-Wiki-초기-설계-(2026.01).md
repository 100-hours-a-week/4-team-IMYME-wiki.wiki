> ⚠️ **2026년 1월 설계 당시의 계획 문서입니다.** 일정·배포 환경·품질 도구·API 목록 등 상당 부분이 실제와 다릅니다.
> 실제 결과는 [[Backend Wiki]]와 [BE README](https://github.com/100-hours-a-week/4-team-IMYME-be)를 참고하세요.

---

# Mine Backend Wiki

### [서비스 바로가기](https://app.mine.com)
[Backend Repository](https://github.com/100-hours-a-week/4-team-IMYME-be)

---

## 📑 목차
- [개발 일정](#개발-일정)
- [컨벤션 룰](#컨벤션-룰)
- [트러블 슈팅](#트러블-슈팅)
- [ERD](#erd)
- [API](#api)
- [배포 환경 및 CICD 파이프라인](#배포-환경-및-cicd-파이프라인)
- [코드 품질 관리 도구](#코드-품질-관리-도구)

---

## 개발 일정

### 전체 로드맵

```
Sprint 1-2   (1/13 ~ 1/25)  ──┐
Sprint 3-4   (1/27 ~ 2/8)   ──┼─→ MVP1 배포 (2/8)
                              │
Sprint 5-6   (2/10 ~ 2/22)  ──┤
Sprint 7-8   (2/24 ~ 3/8)   ──┼─→ MVP2 배포 (3/8)
                              │
Sprint 9-10  (3/10 ~ 3/22)  ──┴─→ MVP3 배포 (3/22)
```

---

### MVP1 개발 일정 (3주: 1/13 ~ 2/8)

**목표**: 핵심 학습 기능 출시

| 기간 | 주요 작업 | 담당 | 상태 |
|------|-------------|------|------|
| **Week 1**<br>(1/13 ~ 1/19) | **기반 구축**<br>• OAuth 카카오 로그인 (nj)<br>• JWT 토큰 시스템 (nj)<br>• 프로필 API (nj)<br>• 마스터 데이터 API (mj)<br>• AI Mock Server (mj) | nj, mj | 진행중 |
| **Week 2**<br>(1/20 ~ 1/26) | **핵심 기능 개발**<br>• 카드 CRUD + S3 업로드 (nj)<br>• 학습 시도 라이프사이클 (mj)<br>• AI 파이프라인 연동 (mj) | nj, mj | 대기 |
| **Week 3**<br>(1/27 ~ 2/2) | **통합 + 배포 준비**<br>• E2E 테스트 (공동)<br>• API 문서화 (공동)<br>• 운영 환경 구축 (공동) | nj, mj | 대기 |
| **배포 주**<br>(2/3 ~ 2/8) | **최종 검증 및 배포**<br>• 프론트엔드 연동 테스트<br>• 버그 수정<br>• MVP1 운영 배포 | nj, mj | 대기 |

**MVP1 완성 기능**:
- ✅ 회원 및 인증 도메인 (OAuth 로그인, JWT 인증)
- ✅ 학습 및 카드 도메인 (카드 CRUD, 5회 시도, AI 피드백)
- ✅ 공통 도메인 (마스터 데이터)

**배포 범위**: 25개 API

---

### MVP2 개발 일정 (4주: 2/10 ~ 3/8)

**목표**: 경쟁 요소 추가 (PvP + 챌린지)

| 기간 | 주요 작업 | 담당 | 상태 |
|------|-------------|------|------|
| **Week 1**<br>(2/10 ~ 2/16) | **PvP 대결 기반**<br>• PvP 방 생성/입장 API (nj)<br>• 방 상태 관리 (OPEN → MATCHED) (nj)<br>• 키워드 자동 배정 (mj)<br>• 타이머 관리 (사고 30초, 녹음 2분) (mj) | nj, mj | 대기 |
| **Week 2**<br>(2/17 ~ 2/23) | **PvP 대결 완성**<br>• 제출물 업로드 (nj)<br>• 양측 제출 완료 감지 (nj)<br>• AI 동시 분석 (mj)<br>• 승패 판정 및 이력 저장 (mj) | nj, mj | 대기 |
| **Week 3**<br>(2/24 ~ 3/2) | **챌린지 도메인**<br>• 일일 챌린지 생성 (관리자) (nj)<br>• 챌린지 참여 API (nj)<br>• 실시간 랭킹 집계 (mj)<br>• Top 100 조회 (mj) | nj, mj | 대기 |
| **Week 4**<br>(3/3 ~ 3/8) | **알림 + 통합**<br>• FCM 푸시 알림 (mj)<br>• 통계 대시보드 (mj)<br>• E2E 테스트 (공동)<br>• MVP2 배포 | nj, mj | 대기 |

**MVP2 추가 기능**:
- ✅ PvP 대결 도메인 (1:1 실시간 대결)
- ✅ 챌린지 및 랭킹 도메인 (일일 챌린지, 랭킹)
- ✅ 공통 도메인 (알림, 통계)

**누적 배포 범위**: 47개 API

---

### MVP3 개발 일정 (2주: 3/10 ~ 3/22)

**목표**: 성능 최적화 및 고도화

| 기간 | 주요 작업 | 담당 | 상태 |
|------|-------------|------|------|
| **Week 1**<br>(3/10 ~ 3/16) | **학습 고도화**<br>• 팟캐스트 TTS 생성 (nj)<br>• SSE 방식 전환 (mj)<br>• Ghost Card 배치 처리 (nj)<br>• Virtual Threads 적용 (mj) | nj, mj | 대기 |
| **Week 2**<br>(3/17 ~ 3/22) | **성능 최적화**<br>• N+1 쿼리 개선 (nj)<br>• 인덱스 최적화 (nj)<br>• Redis 캐싱 전략 (mj)<br>• 부하 테스트 및 튜닝 (공동)<br>• MVP3 배포 | nj, mj | 대기 |

**MVP3 개선 사항**:
- ✅ 팟캐스트 TTS (AI 음성으로 피드백 듣기)
- ✅ SSE 실시간 상태 업데이트 (폴링 → SSE)
- ✅ 비동기 처리 최적화 (Virtual Threads)
- ✅ 성능 최적화 (쿼리, 캐싱, 인덱스)

**최종 배포**: 안정화된 프로덕션 서비스

---

### 마일스톤 체크포인트

| 일자 | 마일스톤 | 주요 검증 항목 |
|------|---------|---------------|
| **2/8** | **MVP1 배포** | • 로그인 → 카드 생성 → 5회 시도 → 완료 플로우<br>• AI 피드백 정상 수신<br>• 50명 동시 접속 테스트 통과 |
| **3/8** | **MVP2 배포** | • PvP 1:1 대결 전체 플로우<br>• 챌린지 참여 및 랭킹 조회<br>• 푸시 알림 발송<br>• 100명 동시 접속 테스트 통과 |
| **3/22** | **MVP3 배포** | • 팟캐스트 생성 정상 동작<br>• SSE 실시간 업데이트<br>• 응답 시간 200ms 이하<br>• 200명 동시 접속 테스트 통과 |

---

## 컨벤션 룰

### 1. 코드 스타일 가이드

#### EditorConfig 설정
| 설정 항목 | 값 | 설명 |
|-----------|-----|------|
| charset | utf-8 | 파일 인코딩 |
| end_of_line | lf | 줄바꿈 문자 (Unix 스타일) |
| indent_style | space | 탭 대신 스페이스 사용 |
| indent_size | 4 | 들여쓰기 4칸 (Java 표준) |
| insert_final_newline | true | 파일 끝에 빈 줄 추가 |
| trim_trailing_whitespace | true | 줄 끝 공백 제거 |
| max_line_length | 120 | 최대 라인 길이 |

---

### 2. CheckStyle 설정

#### 네이밍 규칙
| 항목 | 규칙 | 예시 |
|------|------|------|
| 클래스명 | PascalCase | `UserService`, `CardRepository` |
| 변수명 및 메서드명 | camelCase | `userId`, `createCard()` |
| 상수명 | UPPER_SNAKE_CASE | `MAX_ATTEMPT_COUNT`, `JWT_SECRET_KEY` |
| 패키지명 | lowercase | `com.mine.backend.auth` |
| 테스트 클래스명 | `{ClassName}Test` | `UserServiceTest` |

#### 코드 포맷팅
| 항목 | 규칙 |
|------|------|
| 탭 사용 | 4칸 스페이스 (탭 문자 사용 금지) |
| 줄 바꿈 | 메서드 체이닝 시 `.` 앞에서 줄바꿈 |
| 최대 라인 길이 | 120자 |
| 제어문 블록 `{}` | 항상 사용 (한 줄이어도 중괄호 필수) |
| 연산자 배치 | 연산자 앞뒤 공백 1칸 |
| import 순서 | 1) java/javax<br>2) 써드파티<br>3) 프로젝트 내부<br>4) static import |
| 주석 스타일 | JavaDoc 주석 (`/** */`) 사용<br>한 줄 주석은 `//` 사용 |

#### 코드 예시
```java
// ✅ Good
public class UserService {
    
    private static final int MAX_LOGIN_ATTEMPTS = 5;
    
    private final UserRepository userRepository;
    
    /**
     * 사용자 ID로 프로필을 조회합니다.
     * 
     * @param userId 사용자 고유 ID
     * @return 사용자 프로필 정보
     * @throws NotFoundException 사용자를 찾을 수 없을 때
     */
    public UserResponse getProfile(Long userId) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new NotFoundException("USER_NOT_FOUND"));
        
        return UserResponse.from(user);
    }
}
```

---

### 3. 커밋 메시지 컨벤션 (GitMoji)

#### 커밋 메시지 형식
```
{gitmoji} {type}: {제목} (#{이슈번호})

{본문 - 선택사항}
```

#### GitMoji 타입 규칙
| Emoji | 타입 | 설명 | 예시 |
|-------|------|------|------|
| ✨ | feat | 새로운 기능 추가 | `✨ feat: OAuth 카카오 로그인 구현 (#12)` |
| 🐛 | fix | 버그 수정 | `🐛 fix: JWT 만료 시간 검증 오류 수정 (#23)` |
| 📝 | docs | 문서 수정 | `📝 docs: API 명세서 업데이트` |
| 💄 | style | 코드 포맷팅, 세미콜론 누락 등 | `💄 style: CheckStyle 규칙 적용` |
| ♻️ | refactor | 코드 리팩토링 | `♻️ refactor: 토큰 검증 로직 공통 메서드로 추출` |
| ⚡ | perf | 성능 개선 | `⚡ perf: N+1 쿼리 개선 (Fetch Join 적용)` |
| ✅ | test | 테스트 추가/수정 | `✅ test: 5회 시도 제한 로직 단위 테스트 추가` |
| 🔧 | chore | 빌드, 설정 파일 수정 | `🔧 chore: Gradle 의존성 버전 업데이트` |
| 🚀 | deploy | 배포 관련 | `🚀 deploy: 운영 환경 배포` |
| 🔥 | remove | 코드/파일 삭제 | `🔥 remove: 사용하지 않는 유틸리티 클래스 삭제` |
| 🚑 | hotfix | 긴급 버그 수정 | `🚑 hotfix: 로그인 세션 만료 버그 긴급 수정` |
| 🔀 | merge | 브랜치 병합 | `🔀 merge: feature/auth를 develop에 병합` |

#### 제목 규칙
- 제목은 **50자 이내**로 작성
- 제목 끝에 **마침표(.) 사용 금지**
- **명령문 사용** (과거형 X)
  - ✅ "추가", "수정", "삭제"
  - ❌ "추가했음", "수정함"
- **이슈 번호 필수 포함** (있는 경우)

#### 본문 규칙 (선택사항)
- 제목과 본문 사이 **빈 줄 1줄** 추가
- 본문은 **"무엇을", "왜"** 변경했는지 설명
- 72자마다 줄바꿈

#### 커밋 예시
```bash
# 기본 형태
✨ feat: 카드 CRUD API 구현 (#15)

# 본문 포함
✨ feat: 5회 시도 제한 로직 구현 (#20)

- attempt_count 컬럼으로 시도 횟수 관리
- 5회 초과 시 CARD_ALREADY_COMPLETED 예외 발생
- 5회차 완료 시 best_level 갱신 및 history 초기화

# 여러 작업 포함
🐛 fix: AI 파이프라인 타임아웃 처리 (#28)

- STT 타임아웃: 20초 → 30초로 변경
- AI 피드백 타임아웃: 40초 → 60초로 변경
- 타임아웃 발생 시 상태를 FAILED로 전환
```

---

### 4. 브랜치 전략

#### GitHub Flow + develop 방식

```
backend: feat/* ──┐
frontend: feat ──┼→ dev (테스트 서버) → main (운영 서버)
ai: feat ────────┘
```

#### 브랜치 구조
| 브랜치 | 역할 | 보호 규칙 |
|--------|------|----------|
| `main` | 운영 서버 배포 브랜치 | PR 필수, 리뷰 1명 이상, CI 통과 필수 |
| `dev` | 테스트 서버 배포 브랜치, 통합 검증 | PR 필수, CI 통과 필수 |
| `feat/*` | 기능 개발 브랜치 | 자유롭게 푸시 가능 |

#### feat 브랜치 명명 규칙
Backend는 2명의 개발자(nj, mj)가 동시에 기능을 개발하므로, 기능 단위 작업을 명확히 구분하기 위해 `feat/*` 형태를 사용

**형식**: `feat/{도메인}-{기능명}`

**예시**:
```bash
feature/auth-oauth-login       # OAuth 로그인
feature/auth-jwt-token         # JWT 토큰 시스템
feature/card-crud              # 카드 CRUD
feature/card-attempt           # 학습 시도
feature/learning-ai-pipeline   # AI 파이프라인
feature/pvp-room               # PvP 방 관리
feature/challenge-ranking      # 챌린지 랭킹
```

#### 브랜치 전략 선택 이유

**Git Flow vs GitHub Flow 비교**
| 항목 | Git Flow | GitHub Flow |
|------|----------|-------------|
| 브랜치 구조 | main, develop, feature, release, hotfix | main, feature |
| 배포 방식 | develop → release → main | feature → main |
| 테스트 기준 | develop 기준 테스트 환경 운영<br>release 기준 스테이징 환경 운영 | PR별 임시 환경 필요 |
| 운영 부담 | 현재 개발자 인원과 MVP에 비해<br>브랜치 수가 많아 관리 비용 큼 | 구조가 단순해 관리 부담 낮음 |

**GitHub Flow + develop 선택 이유**:
- ✅ **GitHub Flow 기반**: 구조가 단순하고 빠른 개발에 적합
- ✅ **develop 추가**: 테스트 서버 배포 및 통합 검증을 위한 중간 브랜치
- ✅ **release 제외**: MVP 단계에서 release까지 운영하면 배포 절차가 복잡해짐
- ✅ **hotfix는 develop에서 수정** 후 main 반영으로 브랜치 수 최소화

#### 작업 플로우

**1. 기능 개발**
```bash
# 1. develop에서 feature 브랜치 생성
git checkout develop
git pull origin develop
git checkout -b feature/auth-oauth-login

# 2. 개발 및 커밋
git add .
git commit -m "✨ feat: 카카오 OAuth 로그인 구현 (#12)"

# 3. 원격 저장소에 푸시
git push origin feature/auth-oauth-login
```

**2. PR 생성 및 병합 (develop)**
```
1. GitHub에서 feature/auth-oauth-login → develop PR 생성
2. CI 자동 실행 (빌드, 테스트, 정적 분석)
3. 코드 리뷰 (1명 이상 승인 필요)
4. develop에 병합
5. 테스트 서버 자동 배포
```

**3. 운영 배포 (main)**
```
1. develop → main PR 생성
2. CI 자동 실행
3. 최종 리뷰 및 승인
4. main에 병합
5. 운영 서버 자동 배포
```

#### CI 트리거 정책
| 브랜치 | 트리거 조건 | 동작 | 비고 |
|--------|------------|------|------|
| `main` | PR 생성/업데이트, PR merge 시 | 서비스 서버 배포용 CI 동작 | 운영 서버 반영 전 최종 검증<br>(배포 가능한 상태 확인) |
| `develop` | PR 생성/업데이트, PR merge 시 | 테스트 서버 배포용 CI 동작 | 테스트 서버 반영 전 빌드/테스트/정적 검증 |
| `feature` | 트리거 없음 | 동작 없음 | develop 병합 시점에 검증 |

**CI 트리거 정책 목적**:
- ✅ dev, main을 대상으로 한 **PR 생성/업데이트 시 CI 수행**하여 병합 이전 단계에서 오류를 사전 차단
- ✅ **PR merge 이후**에는 실제 브랜치에 반영된 최종 결과를 기준으로 CI를 한 번 더 수행하여 배포 가능 상태 확인
- ✅ feature는 빠른 기능 개발을 위한 작업 브랜치로, develop 병합 시점에 검증이 이루어지는 것으로 충분
- ✅ PR → 코드 리뷰 → 문제 조기 발견 → 배포 안정성 확보

---

### 5. 추가 규칙

#### PR 규칙
- PR 제목은 커밋 메시지와 동일한 형식 유지
  ```
  ✨ feat: OAuth 카카오 로그인 구현 (#12)
  ```
- **한 번의 PR은 하나의 목적**을 가져야 함 (Single Responsibility)
- PR 설명에 다음 내용 포함:
  - 변경 사항 요약
  - 테스트 방법
  - 스크린샷 (필요 시)
  - 관련 이슈 번호

#### 코드 리뷰 규칙
- **모든 PR은 최소 1명 이상의 승인 필요**
- 리뷰어는 24시간 이내 응답
- Approve 전에 로컬에서 직접 실행 권장
- 사소한 수정은 "nit:" 접두사 사용
- 중요한 이슈는 "blocker:" 접두사 사용

#### 병합 규칙
- **Squash and Merge** 사용 (커밋 히스토리 정리)
- develop → main 병합은 **Merge Commit** 사용 (이력 보존)
- 병합 후 feature 브랜치는 자동 삭제

---

**이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!** 🚀

---

## 트러블 슈팅
- [1. JWT 토큰 검증 필터 순서 이슈](링크)
- [2. N+1 쿼리 문제 해결 (Fetch Join 적용)](링크)
- [3. AI API 타임아웃 처리](링크)
- [4. Refresh Token Rotation 동시성 이슈](링크)
- [5. S3 Presigned URL 만료 시간 설정](링크)
- [6. Virtual Threads 적용 및 성능 비교](링크)

---

## ERD

### 전체 ERD
![1월 초기 설계 ERD](images/erd-initial-2026-01.png)

> 1월 초기 설계 ERD입니다. `podcast_cache`, `scoring_criteria`는 만들지 않았고, 최종 스키마(21개 테이블)에는 `knowledge_base`, `notification_preferences`가 추가되었습니다.

### 도메인별 ERD 링크
- [회원 및 인증 도메인 ERD](링크)
- [학습 및 카드 도메인 ERD](링크)
- [PvP 대결 도메인 ERD](링크)
- [챌린지 및 랭킹 도메인 ERD](링크)
- [공통 도메인 ERD](링크)

### ERD 요약
**총 21개 테이블, 5개 도메인**

| 도메인 | 테이블 수 | 주요 테이블 |
|--------|----------|------------|
| 회원 및 인증 | 3개 | users, devices, user_sessions |
| 학습 및 카드 | 4개 | cards, card_attempts, card_feedbacks, podcast_cache |
| PvP 대결 | 4개 | pvp_rooms, pvp_histories, pvp_submissions, pvp_feedbacks |
| 챌린지 및 랭킹 | 4개 | challenges, challenge_attempts, challenge_results, challenge_rankings |
| 공통 | 6개 | categories, keywords, scoring_criteria, forbidden_words, notifications, notification_logs |

---

## API

### 1. API 인증 흐름
- OAuth 2.0 + JWT 하이브리드 전략
- Next.js BFF 패턴
- Refresh Token Rotation

**인증 플로우**:
```
[사용자] → [카카오 로그인] → [Authorization Code]
    ↓
[Next.js BFF] → [Backend API] → [카카오 API]
    ↓
[JWT 발급] + [Refresh Token (HttpOnly Cookie)]
    ↓
[클라이언트: Access Token 메모리 저장]
```

---

### 2. API 응답 규격

#### 성공 응답
```json
{
  "success": true,
  "data": {
    // 실제 응답 데이터
  },
  "timestamp": "2026-01-19T10:30:00Z"
}
```

#### 에러 응답
```json
{
  "success": false,
  "code": "CARD_NOT_FOUND",
  "message": "카드를 찾을 수 없습니다.",
  "timestamp": "2026-01-19T10:30:00Z"
}
```

---

### 3. 에러 메시지 목록

#### 인증/인가 (4xx)
| HTTP 코드 | 에러 코드 | 메시지 |
|----------|----------|--------|
| 401 | `INVALID_TOKEN` | 유효하지 않은 토큰입니다. |
| 401 | `TOKEN_EXPIRED` | 토큰이 만료되었습니다. |
| 401 | `INVALID_REFRESH_TOKEN` | 유효하지 않은 Refresh Token입니다. |
| 401 | `REFRESH_TOKEN_EXPIRED` | Refresh Token이 만료되었습니다. |
| 403 | `FORBIDDEN` | 접근 권한이 없습니다. |

#### 학습 카드 (4xx)
| HTTP 코드 | 에러 코드 | 메시지 |
|----------|----------|--------|
| 404 | `CARD_NOT_FOUND` | 카드를 찾을 수 없습니다. |
| 404 | `ATTEMPT_NOT_FOUND` | 시도를 찾을 수 없습니다. |
| 400 | `ATTEMPT_LIMIT_EXCEEDED` | 5회 시도 제한을 초과했습니다. |
| 400 | `INVALID_FILE_EXTENSION` | 지원하지 않는 파일 형식입니다. (m4a, webm, mpeg만 가능) |
| 408 | `STT_TIMEOUT` | 음성 인식 시간이 초과되었습니다. |
| 408 | `AI_TIMEOUT` | AI 분석 시간이 초과되었습니다. |
| 400 | `INVALID_ATTEMPT_STATE` | 유효하지 않은 시도 상태입니다. |

#### PvP 대결 (4xx)
| HTTP 코드 | 에러 코드 | 메시지 |
|----------|----------|--------|
| 404 | `ROOM_NOT_FOUND` | 방을 찾을 수 없습니다. |
| 400 | `ROOM_ALREADY_FULL` | 방이 이미 가득 찼습니다. |
| 400 | `ROOM_ALREADY_STARTED` | 이미 시작된 방입니다. |
| 403 | `NOT_ROOM_HOST` | 방장만 삭제할 수 있습니다. |

#### 챌린지 (4xx)
| HTTP 코드 | 에러 코드 | 메시지 |
|----------|----------|--------|
| 404 | `CHALLENGE_NOT_FOUND` | 챌린지를 찾을 수 없습니다. |
| 400 | `CHALLENGE_ALREADY_PARTICIPATED` | 이미 참여한 챌린지입니다. |
| 400 | `CHALLENGE_EXPIRED` | 만료된 챌린지입니다. |

#### 서버 오류 (5xx)
| HTTP 코드 | 에러 코드 | 메시지 |
|----------|----------|--------|
| 500 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류가 발생했습니다. |
| 503 | `AI_SERVICE_UNAVAILABLE` | AI 서비스를 일시적으로 사용할 수 없습니다. |
| 503 | `S3_SERVICE_UNAVAILABLE` | 파일 업로드 서비스를 일시적으로 사용할 수 없습니다. |

---

### 4. API 문서
- [Swagger UI](https://api.mine.com/swagger-ui.html)
- [Postman Collection](링크)

---

### 5. 도메인별 API 목록

#### 회원 및 인증 API (10개)
```
POST   /auth/oauth/kakao              # 카카오 로그인
POST   /auth/refresh                  # 토큰 갱신
POST   /auth/logout                   # 로그아웃
GET    /users/me                      # 내 프로필 조회
PATCH  /users/me                      # 프로필 수정
POST   /users/me/profile-image        # 프로필 이미지 업로드
DELETE /users/me                      # 회원 탈퇴
GET    /users/me/devices              # 내 기기 목록
POST   /users/me/devices/fcm          # FCM 토큰 등록
DELETE /users/me/devices/{device_id}  # 원격 로그아웃
```

#### 학습 및 카드 API (12개)
```
POST   /cards                                    # 카드 생성
GET    /cards                                    # 내 카드 목록
GET    /cards/{card_id}                          # 카드 상세
PATCH  /cards/{card_id}                          # 카드 수정
DELETE /cards/{card_id}                          # 카드 삭제
POST   /learning/presigned-url                   # 업로드 URL 발급
POST   /cards/{card_id}/attempts                 # 학습 시도 생성
PUT    /cards/{card_id}/attempts/{attempt_id}/upload-complete  # 업로드 완료
GET    /cards/{card_id}/attempts/{attempt_id}    # 시도 결과 조회
DELETE /cards/{card_id}/attempts/{attempt_id}    # 시도 삭제
POST   /cards/{card_id}/attempts/{attempt_id}/podcast  # 팟캐스트 생성
GET    /cards/{card_id}/attempts                 # 카드별 시도 이력
```

#### PvP 대결 API (10개)
```
POST   /pvp/rooms                              # 방 생성
GET    /pvp/rooms                              # 방 목록 조회
POST   /pvp/rooms/{room_id}/join               # 방 입장
DELETE /pvp/rooms/{room_id}                    # 방 삭제
GET    /pvp/rooms/{room_id}                    # 방 상태 조회
POST   /pvp/rooms/{room_id}/submissions        # 제출물 생성
PUT    /pvp/rooms/{room_id}/submissions/{submission_id}/submit  # 제출 완료
GET    /pvp/rooms/{room_id}/result             # 대결 결과
GET    /pvp/histories                          # 내 대결 이력
GET    /pvp/histories/{history_id}             # 대결 상세
```

#### 챌린지 및 랭킹 API (7개)
```
GET    /challenges/today                      # 오늘의 챌린지
POST   /challenges/{challenge_id}/attempts    # 챌린지 참여
GET    /challenges/{challenge_id}/attempts/{attempt_id}  # 참여 결과
GET    /challenges/{challenge_id}/rankings    # 챌린지 랭킹
GET    /challenges/{challenge_id}/my-rank     # 내 순위
GET    /challenges/histories                  # 내 챌린지 이력
GET    /users/me/stats                        # 내 통계 대시보드
```

#### 공통 도메인 API (8개)
```
GET    /categories                   # 카테고리 목록
GET    /keywords                     # 키워드 목록
GET    /scoring-criteria             # 채점 기준 조회
GET    /notifications                # 내 알림 목록
PATCH  /notifications/{id}/read      # 알림 읽음 처리
DELETE /notifications/{id}           # 알림 삭제
POST   /admin/forbidden-words        # 금지어 추가 (관리자)
DELETE /admin/forbidden-words/{id}   # 금지어 삭제 (관리자)
```

**총 47개 API**

---

## 배포 환경 및 CI/CD 파이프라인

### 배포 환경

#### 인프라 아키텍처
```
[사용자] 
   ↓
[CloudFront (CDN)]
   ↓
[Next.js BFF (EC2)]
   ↓
[Application Load Balancer]
   ↓
[Backend API (ECS Fargate)]
   ├─ develop 브랜치 → 테스트 서버 (test-api.mine.com)
   └─ main 브랜치 → 운영 서버 (api.mine.com)
   ↓
[RDS PostgreSQL]
[S3 (음성 파일)]
[ElastiCache Redis (세션, 캐시)]
```

#### 환경별 설정
| 환경 | 도메인 | 브랜치 | 인스턴스 수 | DB | 비고 |
|------|--------|--------|------------|-----|------|
| **테스트** | test-api.mine.com | develop | 1개 (고정) | test-db (t3.medium) | 통합 테스트용 |
| **운영** | api.mine.com | main | 2~4개 (Auto Scaling) | prod-db (t3.large) | 프로덕션 서비스 |

---

### CI/CD 파이프라인

#### GitHub Actions Workflow

**develop 브랜치 (테스트 서버 배포)**
```yaml
name: Deploy to Test Server

on:
  pull_request:
    branches: [develop]
  push:
    branches: [develop]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
        
      - name: Set up JDK 21
        uses: actions/setup-java@v3
        with:
          java-version: '21'
          distribution: 'temurin'
          
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
        
      - name: Build with Gradle
        run: ./gradlew clean build
        
      - name: Run Tests
        run: ./gradlew test
        
      - name: CheckStyle
        run: ./gradlew checkstyleMain checkstyleTest
        
      - name: JaCoCo Coverage Report
        run: ./gradlew jacocoTestReport
        
      - name: SonarQube Analysis
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: ./gradlew sonarqube
      
  deploy:
    needs: build-and-test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker Image
        run: docker build -t mine-backend:test .
        
      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REGISTRY
          docker tag mine-backend:test $ECR_REGISTRY/mine-backend:test
          docker push $ECR_REGISTRY/mine-backend:test
          
      - name: Deploy to ECS (Test)
        run: aws ecs update-service --cluster mine-test --service backend --force-new-deployment
        
      - name: Notify Slack
        run: |
          curl -X POST -H 'Content-type: application/json' \
          --data '{"text":"✅ Test 서버 배포 완료"}' \
          ${{ secrets.SLACK_WEBHOOK_URL }}
```

**main 브랜치 (운영 서버 배포)**
```yaml
name: Deploy to Production

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  build-and-test:
    # develop과 동일
    
  deploy:
    needs: build-and-test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker Image
        run: docker build -t mine-backend:prod .
        
      - name: Push to ECR
        run: |
          docker tag mine-backend:prod $ECR_REGISTRY/mine-backend:prod
          docker push $ECR_REGISTRY/mine-backend:prod
          
      - name: Deploy to ECS (Production)
        run: aws ecs update-service --cluster mine-prod --service backend --force-new-deployment
        
      - name: Health Check
        run: ./scripts/health-check.sh
        
      - name: Rollback on Failure
        if: failure()
        run: aws ecs update-service --cluster mine-prod --service backend --task-definition previous
        
      - name: Notify Slack
        run: |
          curl -X POST -H 'Content-type: application/json' \
          --data '{"text":"🚀 운영 서버 배포 완료"}' \
          ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

### CI/CD 파이프라인 단계
```
1. PR 생성/업데이트
   ↓
2. CI 트리거
   ├─ Checkout Code
   ├─ JDK 21 Setup
   ├─ Gradle Build
   ├─ Unit Test (JUnit 5)
   ├─ Integration Test
   ├─ CheckStyle (코드 스타일 검증)
   ├─ JaCoCo (테스트 커버리지 80% 이상)
   └─ SonarQube (정적 분석, Quality Gate 통과)
   ↓
3. 코드 리뷰 (1명 이상 승인)
   ↓
4. develop/main 브랜치 병합
   ↓
5. CD 트리거
   ├─ Docker 이미지 빌드
   ├─ ECR Push
   ├─ ECS 배포 (Blue-Green)
   ├─ Health Check (200 응답 확인)
   ├─ Rollback on Failure (실패 시 이전 버전으로 자동 롤백)
   └─ Slack 알림 (배포 성공/실패)
```

---

### 배포 전략

#### Blue-Green Deployment
```
[현재 운영 중] Blue (v1.0)  ──┐
                              ├─ ALB (트래픽 100%)
[새 버전 배포] Green (v1.1) ──┘
    ↓
[Health Check 통과]
    ↓
[트래픽 전환] ALB → Green (v1.1)
    ↓
[Blue (v1.0) 종료 대기 (10분)]
    ↓
[문제 발생 시 즉시 Blue로 롤백]
```

**장점**:
- 무중단 배포
- 빠른 롤백 (Blue 인스턴스 유지)
- 프로덕션 환경에서 실제 트래픽으로 테스트

---

### 모니터링

#### CloudWatch
- **로그 수집**: 애플리케이션 로그, 에러 로그
- **메트릭 모니터링**:
  - CPU/Memory 사용률
  - API 응답 시간 (P50, P95, P99)
  - 요청 수 (RPS)
  - 에러율 (5xx)

#### Sentry
- **에러 트래킹**: 예외 발생 시 실시간 알림
- **성능 모니터링**: 느린 API 자동 감지
- **릴리즈 추적**: 버전별 에러율 비교

#### Slack 알림
- 배포 성공/실패
- 에러 발생 (5xx, 타임아웃)
- Health Check 실패
- Auto Scaling 이벤트

---

## 코드 품질 관리 도구

| 도구 | 역할 | 목적 | 설정 파일 |
|------|------|------|----------|
| **EditorConfig** | 코드 포맷 통일 | 개발자 간 일관된 코드 스타일 유지<br>(들여쓰기, 줄바꿈, 인코딩) | `.editorconfig` |
| **CheckStyle** | 코드 스타일 검증 | Google Java Style Guide 준수 확인<br>(네이밍, 포맷팅, import 순서) | `config/checkstyle/checkstyle.xml` |
| **JaCoCo** | 테스트 커버리지 측정 | 라인 커버리지 **80% 이상** 유지<br>(테스트되지 않은 코드 식별) | `build.gradle`<br>`jacocoTestReport` |
| **JUnit 5** | 단위 테스트 프레임워크 | 비즈니스 로직 정확성 검증<br>(Given-When-Then 패턴) | `@Test`, `@SpringBootTest` |
| **Mockito** | Mock 테스트 | 외부 의존성 격리 테스트<br>(Repository, API Client Mocking) | `@Mock`, `@InjectMocks` |
| **SonarQube** | 정적 코드 분석 | 코드 품질, 보안 취약점, 기술 부채 검사<br>(Quality Gate 통과 필수) | `sonar-project.properties` |
| **Swagger UI** | API 문서 자동 생성 | 프론트엔드 연동 가이드 제공<br>(실시간 API 테스트 가능) | `@OpenAPIDefinition`<br>`SpringDoc` |
| **Spotless** | 코드 자동 포맷팅 | 커밋 전 자동 포맷팅 적용<br>(CheckStyle 위반 사전 방지) | `build.gradle`<br>`spotlessApply` |

---

### 품질 기준

#### 필수 통과 조건 (CI 단계)
- ✅ **빌드 성공**: `./gradlew clean build`
- ✅ **테스트 통과**: 모든 단위 테스트 100% 통과
- ✅ **테스트 커버리지**: 라인 커버리지 **80% 이상**
- ✅ **CheckStyle**: 위반 **0건**
- ✅ **SonarQube Quality Gate**: **Pass**
- ✅ **빌드 경고**: **0건**

#### SonarQube Quality Gate 기준
| 항목 | 기준 |
|------|------|
| Code Coverage | ≥ 80% |
| Duplicated Lines | < 3% |
| Maintainability Rating | A |
| Reliability Rating | A |
| Security Rating | A |
| Code Smells | < 50 |
| Bugs | 0 |
| Vulnerabilities | 0 |

---

### 로컬 개발 시 실행

#### 코드 품질 검증
```bash
# CheckStyle 검증
./gradlew checkstyleMain checkstyleTest

# 테스트 + 커버리지 리포트
./gradlew test jacocoTestReport
# 결과: build/reports/jacoco/test/html/index.html

# 코드 자동 포맷팅
./gradlew spotlessApply

# SonarQube 로컬 분석 (선택)
./gradlew sonarqube
```

#### 전체 검증 (CI와 동일)
```bash
# 전체 빌드 + 테스트 + 검증
./gradlew clean build

# 성공 시 PR 생성 가능
```

#### Swagger UI 로컬 확인
```bash
# 애플리케이션 실행
./gradlew bootRun

# 브라우저에서 확인
http://localhost:8080/swagger-ui.html
```

---

### 코드 리뷰 체크리스트

#### 기능
- [ ] 요구사항을 정확히 구현했는가?
- [ ] 예외 상황을 모두 처리했는가?
- [ ] 비즈니스 로직이 명확한가?

#### 테스트
- [ ] 단위 테스트가 작성되었는가?
- [ ] Edge Case가 모두 테스트되었는가?
- [ ] 테스트 커버리지 80% 이상인가?

#### 코드 품질
- [ ] CheckStyle 위반이 없는가?
- [ ] 변수명/메서드명이 명확한가?
- [ ] 중복 코드가 없는가?
- [ ] 매직 넘버를 상수로 정의했는가?

#### 성능
- [ ] N+1 쿼리가 발생하지 않는가?
- [ ] 불필요한 DB 조회가 없는가?
- [ ] 적절한 인덱스가 설정되었는가?

#### 보안
- [ ] SQL Injection 가능성이 없는가?
- [ ] XSS 취약점이 없는가?
- [ ] 민감 정보가 로그에 남지 않는가?

---

**Last Updated**: 2026-01-19  
**Maintained by**: Mine Backend Team (nj, mj)