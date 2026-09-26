# 말하면서 내 것으로, MINE

<p align="center">
  <img src="https://raw.githubusercontent.com/100-hours-a-week/4-team-IMYME-be/main/.github/readme/cover.png" width="820" alt="MINE">
</p>

### 프로젝트 기간: 2025.12.22 ~ 2026.03.26 <br>
### 서비스 운영 종료 (2026.03.26) | [디스콰이엇](https://disquiet.io/product/mine) — 출시 첫 주 주간 프로덕트 1위
<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- **이름**: mine (마인) - "말하면서 내 것으로, MINE"
- **목표**: 공부는 했는데 '진짜 내 것이 됐는지' 확신이 없는 문제를 해결하는 말하기 기반 AI 학습 및 코칭 플랫폼
- **타겟**: 개발자 취준생, CS/프레임워크 학습자, 면접·발표 준비생
- **핵심 가치**: 점수나 등수가 아닌, 말로 설명하는 과정을 통해 지식이 '내 것'이 됐는지 AI가 판정해주는 학습 경험

<br>

## 주요 기능

<p align="center">
  <img src="https://raw.githubusercontent.com/100-hours-a-week/4-team-IMYME-be/main/.github/readme/modes.png" width="820" alt="3가지 학습 모드">
  <br><sub>레벨업 · PvP · 챌린지 화면</sub>
</p>

| 기능 | 설명 | MVP |
|------|------|-----|
| 🎯 레벨업 모드 | 혼자 공부하는 모드, 키워드를 말로 설명하고 AI 피드백 받기 (잘한 점/보완점) | MVP1 |
| 📚 학습 히스토리 | 과거 학습 기록 확인 및 피드백 카드 복습 | MVP1 |
| ⚔️ PvP 모드 | 실시간 1:1 대결로 상대방 설명과 비교 학습 | MVP2 |
| 🏆 챌린지 모드 | 긴장감 있는 환경에서 다수와 대결 | MVP3 |
| 📊 랭킹 시스템 | 챌린지 랭킹으로 학습 동기 부여 | MVP3 |

<br>

## 팀원 소개

| 닉네임 | 역할 | 이름 (GitHub) |
|------|------|----------|
| Nj | Leader, Backend | 남진 [@baggytsk](https://github.com/baggytsk) |
| Mj | Backend | 박성현 [@mamc325](https://github.com/mamc325) |
| Sue | Frontend | 오수진 [@osj1405](https://github.com/osj1405) |
| Yujin | Cloud | 한유진 [@Yu-Jin22](https://github.com/Yu-Jin22) |
| Halo | Cloud | 원현섭 [@won-seoop](https://github.com/won-seoop) |
| Chris | AI | 신인철 [@sincheol](https://github.com/sincheol) |

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | Next.js 16, React 19, TypeScript, Zustand, TanStack Query, Firebase |
| Backend | Spring Boot 3.4, Java 21, Spring Security, JWT, JPA, Flyway, WebSocket(STOMP), SSE, Swagger |
| AI | FastAPI, faster-whisper (whisper-large-v3-turbo, RunPod), Gemini, sentence-transformers |
| Database | PostgreSQL 15 + pgvector, Redis, AWS S3 |
| Messaging | RabbitMQ (Amazon MQ) |
| DevOps | AWS, Terraform, Docker, Kubernetes, ArgoCD, Traefik, GitHub Actions |
| Collaboration | GitHub, Discord, Notion, Figma |

<br>

## 개발 일정

| 기간 | 주요 작업 | 비고 |
|------|-----------|------|
| 12/22 ~ 01/04 | 서비스 기획, 기능정의서, 화면설계서, 기술 스택 확정 | 스프린트 1 |
| 01/05 ~ 01/18 | API 설계, ERD 설계, 서버 아키텍처, 프로젝트 세팅 | 스프린트 2, **설계 완료** |
| 01/19 ~ 01/25 | 회원/로그인, 카테고리/키워드 선택, 음성 녹음 | 스프린트 3 |
| 01/26 ~ 02/01 | STT 연동, AI 피드백, 학습 기록 저장 | 스프린트 4 |
| 02/02 ~ 02/08 | MVP1 QA, 부하테스트, 배포 | 스프린트 5, **MVP1 출시** (v1.0.0, 02/05) |
| 02/09 ~ 02/22 | WebSocket 서버, Redis Pub/Sub, 방 생성/입장 | 스프린트 6, 설연휴 포함 |
| 02/23 ~ 03/01 | 1:1 대결 완성, 알림 기능 | 스프린트 7 |
| 03/02 ~ 03/08 | MVP2 QA | 스프린트 8, **MVP2 출시** (v2.0.0, 03/03) |
| 03/09 ~ 03/22 | 단계별 챌린지, 랭킹 시스템, MVP3 QA | 스프린트 9, **MVP3 출시** (v3.0.0, 03/24) |
| 03/23 ~ 03/26 | 최종 문서 정리, 시연 영상 업로드 | 스프린트 10, **프로젝트 종료** |

<br>

## 아키텍처 구조

<p align="center">
  <img src="https://raw.githubusercontent.com/100-hours-a-week/4-team-IMYME-be/main/.github/readme/architecture.png" width="900" alt="전체 서비스 아키텍처">
  <br><sub>Route 53 · ALB → Kubernetes(Next.js · Spring Boot · FastAPI) · RabbitMQ · Redis · PostgreSQL · S3</sub>
</p>

> 파트별 상세 구조는 각 레포 README와 하위 위키를 참고하세요. 백엔드: [BE README](https://github.com/100-hours-a-week/4-team-IMYME-be)

<br>

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1a-QD43dvrd8kDvsBQJBG5NMFxvSY1eVbbfgNk6Nt8qU/edit?gid=1878554884#gid=1878554884)


<br>

## 하위 위키 보기
- [[Frontend Wiki]]
- [[Backend Wiki]]
- [[AI Wiki]]