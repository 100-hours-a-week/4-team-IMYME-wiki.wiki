# 말하면서 내 것으로, MINE

### 프로젝트 기간: 2025.12.22 ~ 2026.03.26 <br>
### [서비스 바로가기](https://mine.app) | [디스콰이엇](https://disquiet.io/product/mine)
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
| 기능 | 설명 | MVP |
|------|------|-----|
| 🎯 레벨업 모드 | 혼자 공부하는 모드, 키워드를 말로 설명하고 AI 피드백 받기 (잘한 점/보완점) | MVP1 |
| 📚 학습 히스토리 | 과거 학습 기록 확인 및 피드백 카드 복습 | MVP1 |
| ⚔️ PvP 모드 | 실시간 1:1 대결로 상대방 설명과 비교 학습 | MVP2 |
| 🏆 챌린지 모드 | 긴장감 있는 환경에서 다수와 대결 | MVP3 |
| 📊 랭킹 시스템 | 챌린지 랭킹으로 학습 동기 부여 | MVP3 |

<br>

## 팀원 소개

| 이름 | 역할 | 주요 업무 |
|------|------|----------|
| Nj | Leader, Backend |  |
| Mj | Backend |  |
| Sue | Frontend |  |
| Yujin | Cloud |  |
| Halo | Cloud |  |
| Chris | AI |  |

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | React 18, TypeScript, Tailwind CSS, Zustand, Vite, PWA |
| Backend | Spring Boot 3.x, Java 21, Spring Security, JWT, JPA, Swagger |
| AI | FastAPI, OpenAI Whisper API, Gemini 3 Pro |
| Database | MySQL 8.0, Redis, AWS S3 |
| DevOps | AWS (EC2, RDS, S3, CloudFront, SQS), Docker, GitHub Actions, Nginx |
| Collaboration | GitHub, Discord, Notion, Figma |

<br>

## 개발 일정

| 기간 | 주요 작업 | 비고 |
|------|-----------|------|
| 12/22 ~ 01/04 | 서비스 기획, 기능정의서, 화면설계서, 기술 스택 확정 | 스프린트 1 |
| 01/05 ~ 01/18 | API 설계, ERD 설계, 서버 아키텍처, 프로젝트 세팅 | 스프린트 2, **설계 완료** |
| 01/19 ~ 01/25 | 회원/로그인, 카테고리/키워드 선택, 음성 녹음 | 스프린트 3 |
| 01/26 ~ 02/01 | STT 연동, AI 피드백, 학습 기록 저장 | 스프린트 4 |
| 02/02 ~ 02/08 | MVP1 QA, 부하테스트, 배포 | 스프린트 5, **MVP1 출시**  |
| 02/09 ~ 02/22 | WebSocket 서버, Redis Pub/Sub, 방 생성/입장 | 스프린트 6, 설연휴 포함 |
| 02/23 ~ 03/01 | 1:1 대결 완성, 알림 기능 | 스프린트 7 |
| 03/02 ~ 03/08 | MVP2 QA | 스프린트 8, **MVP2 출시** |
| 03/09 ~ 03/22 | 단계별 챌린지, 랭킹 시스템, MVP3 QA | 스프린트 9, **MVP3 출시** |
| 03/23 ~ 03/26 | 최종 문서 정리, 시연 영상 업로드 | 스프린트 10, **프로젝트 종료** |

<br>

## 아키텍처 구조
> (이미지 혹은 도식 첨부)

<br>

## API 명세서
- [Google Sheet](#)
- [AI](https://docs.google.com/spreadsheets/d/1rJQWxRfvz-8FOcsuIFUVsdjQhSy-2x8I9h03AHU-J_8/edit?gid=0#gid=0)

<br>

## 하위 위키 보기
- [Frontend Wiki 바로가기](#)
- [Backend Wiki 바로가기](#)