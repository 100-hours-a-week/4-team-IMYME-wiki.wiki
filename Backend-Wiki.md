# MINE Backend Wiki

> 프로젝트 종료 (2026.03.26) · 서비스 운영 종료
> 최종 구조·기능·기술 결정은 **[BE README](https://github.com/100-hours-a-week/4-team-IMYME-be)** 에 정리되어 있습니다. 이 페이지는 백엔드 문서 목차입니다.

## 개요

| 항목 | 내용 |
|---|---|
| 기간 | 2025.12.22 ~ 2026.03.26 (10 스프린트) |
| 인원 | Backend 2명 — nj(남진 [@baggytsk](https://github.com/baggytsk), 팀장), mj(박성현 [@mamc325](https://github.com/mamc325)) |
| 릴리즈 | v1.0.0 (02.05, 레벨업) · v2.0.0 (03.03, PvP) · v2.1.0 (03.09, 성능 개선) · v3.0.0 (03.24, 챌린지) |
| 규모 | 클라이언트 API 51개 (+ 관리자 8개, STOMP 2개) · 테이블 21개 · Flyway 마이그레이션 13개 |
| 스택 | Java 21, Spring Boot 3.4, Spring Data JPA, PostgreSQL 15 + pgvector, Flyway, Redis, RabbitMQ, WebSocket(STOMP), SSE, FCM, AWS S3 |
| 코드 품질 | Checkstyle · PMD · SpotBugs (GitHub Actions에서 실행) |

## 대표 설계: 챌린지 채점 파이프라인

매일 22:00 오픈 → 제출 즉시 STT(Eager STT) → 22:11:30 게이트 마감 → 2인 비교 토너먼트(PAIRS)로 랭킹 → 알림. 자세한 내용은 [BE README](https://github.com/100-hours-a-week/4-team-IMYME-be#챌린지-모드).

<p align="center">
  <img src="https://raw.githubusercontent.com/100-hours-a-week/4-team-IMYME-be/main/.github/readme/challenge-timeline.png" width="420" alt="챌린지 타임라인">
  <img src="https://raw.githubusercontent.com/100-hours-a-week/4-team-IMYME-be/main/.github/readme/pairs-tournament.png" width="420" alt="PAIRS 토너먼트">
</p>

## 설계 문서

- [[S2‐BE 설계 1단계 : ERD 설계|[S2‐BE]-설계-1단계-:-ERD-설계]]
- [[S2‐BE 설계 2단계 : API 설계|[S2‐BE]-설계-2단계-:-API-설계]] — [API 명세 (Google Sheet)](https://docs.google.com/spreadsheets/d/1a-QD43dvrd8kDvsBQJBG5NMFxvSY1eVbbfgNk6Nt8qU/edit?gid=1878554884#gid=1878554884)
- [[S2‐BE 설계 3단계 : 기술 검토 및 선정|[S2‐BE]-설계-3단계-:-기술-검토-및-선정]]
- 도메인 테크스펙 · 인증/인가 · 비동기 아키텍처: [BE 레포 위키](https://github.com/100-hours-a-week/4-team-IMYME-be/wiki) (Notion 링크)
- 1월 설계 당시 전체 계획: [[Backend Wiki 초기 설계 (2026.01)|Backend-Wiki-초기-설계-(2026.01)]]

## 트러블슈팅 기록 (칸반 이슈)

| 이슈 | 작성 |
|---|---|
| [#170 Soft Delete 데이터 중복 가입 불가 (Partial Index)](https://github.com/100-hours-a-week/4-team-IMYME-wiki/issues/170) | nj |
| [#212 로그인 세션 중복 생성 및 동시성 이슈](https://github.com/100-hours-a-week/4-team-IMYME-wiki/issues/212) | nj |
| [#213 운영 DB 오염 및 서비스 장애 (로컬 환경 접속 실수)](https://github.com/100-hours-a-week/4-team-IMYME-wiki/issues/213) | nj |
| [#225 AI 실패 시도 횟수 불일치](https://github.com/100-hours-a-week/4-team-IMYME-wiki/issues/225) | mj |
| [#328 Solo 분석 실패 시 DB 상태 미반영](https://github.com/100-hours-a-week/4-team-IMYME-wiki/issues/328) | nj |
| [#362 CHALLENGE_OPEN 전체 유저 알림 브로드캐스트 스케일 문제](https://github.com/100-hours-a-week/4-team-IMYME-wiki/issues/362) | nj |

## 계획 대비 실제

1월 계획 문서와 다르게 진행된 주요 항목입니다.

| 계획 (2026.01) | 실제 |
|---|---|
| MVP1 02.08 / MVP2 03.08 / MVP3 03.22 배포 | v1.0.0 02.05 / v2.0.0 03.03 / v3.0.0 03.24 |
| 총 47개 API | 클라이언트 API 51개 |
| 팟캐스트 TTS | 구현하지 않음 |
| Virtual Threads | 적용하지 않음 |
| AI 결과 폴링 | SSE로 전환 (v2.1.0) |
| JaCoCo · SonarQube · Spotless | 도입하지 않음 → Checkstyle · PMD · SpotBugs 사용 |
| ECS Fargate · Blue-Green 배포 | 클라우드 파트가 EC2 → Kubernetes(ArgoCD)로 구성 |
| 브랜치: feat → dev → main | feat → dev → release → main |
