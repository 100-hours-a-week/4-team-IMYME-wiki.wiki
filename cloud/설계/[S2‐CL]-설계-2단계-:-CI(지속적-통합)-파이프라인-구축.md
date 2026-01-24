# 1. CI 도입배경

## 1.1 현재 개발과정의 문제점

- 코드 병합 이후 오류 및 지연 발생
  - 변경 사항의 영향이 병합 이후에 드러나, 재수정이나 되돌림 작업으로 일정이 지연됨
  - Git에서 감지되지 않는 논리적 충돌(삭제된 함수 호출 등)은 병합 시점에 확인하기 어려움
- 테스트 수행의 강제성 부족
  - 테스트 실행 여부가 개발자 개인의 판단에 맡겨짐
  - 기능 추가·수정 시 기존 기능에 대한 검증이 누락될 수 있음
- 환경 차이로 인한 빌드 불안정
  - 각 개발자는 로컬 환경에서만 빌드 및 실행을 확인
  - 로컬과 배포환경의 차이로 인해, 코드 병합시 로컬에서 빌드가 성공해도 배포 환경에서 실패할 가능성 존재
- 코드 품질 관리 도구 미존재
  - 코드 스타일, 정적 분석, 기본 품질 검사에 대한 공통 기준 없음
  - 개발자마다 다른 코드스타일로 인해 코드 일관성 유지가 어려운 상태

## 1.2 CI 도입 필요성

- 위 문제들은 수동 프로세스로는 관리하기 어려운 부분으로 판단
- 특히 오류가 병합 이후 발견되면, 수정 비용과 배포 일정 지연으로 이어질 가능성 존재
- 따라서 현재 시점에서 CI를 도입하여
  - 병합 이전 단계에서 검증을 완료하고
  - 통합 환경 기준의 검증 절차를 자동화하고자 함

# 2. 브랜치 전략

## 2.1 현재 상황 파악

- 팀 구성: **6명** (BE 2 / FE 1 / AI 1 / Cloud 2)
- 배포 방식: **수동 빅뱅 배포**
- 인프라: **운영 단일 인스턴스**
- 코드 저장소: **FE/BE/AI가 각각 독립 GitHub 레포**
- 애플리케이션 구성 : FE(Next.js), BE(Spring boot), AI(FastAPI)
- 문제 인식
  - 코드 병합 이후에야 빌드·테스트·연동 문제가 드러나는 구조
  - 병합 전 검증을 강제할 수 있는 기준 지점이 없음
  - 운영 서버 이전에 검증 가능한 배포 지점이 필요함

→ 결론 : CI 검증을 어디에서 강제할지, 어떤 브랜치를 어떤 서버에 연결할지를 명확히 하기 위해 브랜치 전략이필요하다고 판단

## 2.2 브랜치 전략 선정

### 2.2.1 브랜치 전략 흐름

```bash
backend: feat/* ──┐
frontend: feat/* ──┼→ dev (테스트 서버) → main (운영 서버)
ai: feat/* ────────┘
```

**브랜치 명명 규칙**

- 기능 단위 개발을 기본으로 하여, 모든 신규 작업은 feat/\* 형태의 브랜치에서 진행
- 기능 구현이 완료되면 dev 브랜치로 병합하여 테스트 서버에서 기능 검증을 수행
- 테스트가 완료된 기능은 main 브랜치로 병합하여 운영 서버에 배포
- 해당 규칙은 팀원들이 기능 단위로 작업을 세분화하는 개발 방식에 익숙하다는 점과,
  기능별 변경 범위를 명확히 관리하는 것이 팀 프로젝트에 적합하다고 판단한 점을 반영하여 결정

### 2.2.2 전략 비교

| 항목        | Git Flow                                                           | GitHub Flow                  |
| ----------- | ------------------------------------------------------------------ | ---------------------------- |
| 브랜치 구조 | main, develop, feature, release, hotfix                            | main, feature                |
| 배포 방식   | develop → release → main                                           | feature → main               |
| 테스트 기준 | develop 기준 테스트 환경 운영 <br> release 기준 스테이징 환경 운영 | PR별 임시 환경 필요          |
| 운영 부담   | 현재 개발자 인원과 MVP에 비해 브랜치 수가 많아 관리 비용 큼        | 구조가 단순해 관리 부담 낮음 |

- **Git Flow**
  - 배포 단계가 명확하여 대규모 서비스에는 적합
  - 그러나 현재 개발자 인원과 MVP 단계에서는 브랜치 수 증가가 상대적으로 부담으로 작용
- **GitHub Flow**
  - 구조가 단순하고 빠른 개발에 적합
  - 다만 feature → main 구조만으로는
    - 여러 기능이 동시에 합쳐졌을 때의 동작
    - 운영 서버 배포 전 실제 환경 검증
      을 수행하기에 한계가 있음

→ 우리 서비스는 MVP 단계이지만, 이미 운영 중인 서비스이므로 단순함과 사전 검증을 모두 고려한 전략이 필요하다고판단

### 2.2.3 브랜치 전략 GitHub Flow + develop 선택

- **GitHub Flow를 기본으로 선택한 이유**
  - FE / BE / AI가 독립 레포로 운영되어 구조가 복잡해질 경우 관리 비용 증가
  - CI와 연계하여 병합 전 검증을 하기에도 무리 없음
- **develop 브랜치를 추가한 이유**
  - 테스트 서버와 서비스 서버 분리를 결정했기에, 각 서버에 배포할 브랜치 필요
  - develop 브랜치를 통합 검증 브랜치, 테스트 서버 배포 기준 브랜치로 사용
- **release 브랜치를 사용하지 않은 이유**
  - MVP 단계에서 release 브랜치까지 운영할 경우 배포 절차가 복잡해짐
  - develop 브랜치로 통합 테스트, 배포 전 검 역할을 충분히 대체 가능하다고 판단
  - 추후 트래픽 증가 또는 배포 안정성 요구가 커질 경우 release 브랜치 도입을 검토
- MVP라 hotfix 또한 develop에서 수정하여 바로 main에 반영하여 브랜치 수 최소화

## 2.3 CI 트리거 정책

| 브랜치  | 트리거 조건                   | 동작                       | 비고                                             |
| ------- | ----------------------------- | -------------------------- | ------------------------------------------------ |
| main    | PR 생성/업데이트, PR merge 시 | 서비스 서버 배포용 CI 동작 | 운영 서버 반영 전 최종 검(배포 가능한 상태 확인) |
| dev     | PR 생성/업데이트, PR merge 시 | 테스트 서버 배포용 CI 동작 | 테스트 서버 반영 전 빌드테스트/정적검증          |
| feat/\* | 트리거 없음                   | 동작 없음                  |                                                  |

- dev, main을 대상으로 한 PR 생성/업데이트 시 CI를 수행하여 병합 이전 단계에서 오류를 사전 차단한다.
- PR merge 이후에는 실제 브랜치에 반영된 최종 결과를 기준으로 CI를 한 번 더 수행하여 배포 가능 상태를 확인한다.
- feat는 빠른 기능 개발을 위한 작업 브랜치로, dev 병합 시점에 검증이 이루어지는 것으로 충분하다 판단되어 CI 트리거를 두지 않는다.
- PR을 하게 함으로서 깃허브에서 머지 체크를 한번 거친 후에 CI 작동하게 동작 → 코드 리뷰 → 문제 조기 발견 → 배포 안정성 확보한다.

# 3. CI 파이프라인 설계

## 3.1 CI 파이프라인 흐름도

<img width="614" height="950" alt="Image" src="https://github.com/user-attachments/assets/61696d36-704a-45ad-9b2a-3af60b65ecd7" />

### 3.2 정적분석

- 정적 분석은 애플리케이션을 실행하거나 빌드하지 않고, 코드 자체를 분석하여 잠재적인 문제를 사전에 탐지하는 단계이다.
- 정적분석은 빌드할 필요가 없고 코드 자체로 진행되기 때문에 실행 시간이 짧다.
  - CI 초기에 정적 분석에서 실패할 경우, 이후 빌드·테스트 단계를 수행하지 않아 불필요한 CI 실행 시간 및 비용을 줄일 수 있다.
    - 예시
    - 7분 : Build (2분) → Test (5분) → Lint 실패 (5초)
    - 5초 : Lint 실패 (5초) → 끝

#### 3.2.1 코드 품질 확인

- 사용되지 않는 코드, 중복 코드, Null 체크 누락 등은 즉각적인 오류를 발생시키지 않더라도
  추후 코드 이해 및 수정 과정에서 불필요한 시간 낭비 가능성 존재한다.
- 정적 분석을 통해 이러한 문제를 조기에 발견하여 코드 품질 저하로 인한 개발 비용 증가를 방지한다.

#### 3.2.2 하드 코딩 방지

- API 키, JWT Secret, Base URL 등의 민감 정보가 코드에 하드코딩될 경우 보안 사고 및 요금 과다 청구로 이어질 수 있다.
- 정적 분석을 통해 하드코딩된 값의 사용을 사전에 차단하여 보안 유지한다.

#### 3.2.3 코드 스타일 상이 방지

- 공통된 코드 스타일이 없을 경우, 코드 리뷰 및 협업 과정에서 불필요한 커뮤니케이션 비용이 발생한다.
- 정적 분석을 통해 네이밍 규칙, 들여쓰기, 코드 구조를 통일하여 팀 전체의 개발 생산성을 향상시킨다.

### 3.3 Build

- 작업자 로컬 환경과 배포환경의 차이로 인해 코드가 빌드가 안될 수도 있기 때문에 배포 환경과 비슷하게 CI 환경을 맞추고 빌드 테스트를 진행한다.
- CI에서 빌드를 수행하여 실행 파일이 생성되지 않는 코드의 병합을 사전에 차단한다.

#### 3.3.1 Build 도구 선정

- Backend : Gradle

  - Spring Boot 프로젝트의 기본 빌드 도구
  - 백엔드 팀 내에서 이미 사용 중인 도구로, 추가 학습 비용 없이 CI에 적용 가능

- Frontend : pnpm

  - 프론트엔드 팀에서 사용하는 패키지 매니저 및 빌드 도구

- AI (FastAPI) : 빌드 단계 없음
  - FastAPI는 Python 기반 애플리케이션으로, 컴파일을 통한 빌드 산출물이 존재하지 않음
  - CI에서는 의존성 설치 및 테스트 단계만 수행

### 3.4 Test

- 빌드 단계에서는 확인할 수 없는 기능 오류를 사전에 검증하기 위해 사용한다.
- CI에서 테스트를 강제함으로써, 개발자가 로컬 환경에서 테스트를 누락하더라도
  테스트를 통과하지 못한 코드는 병합되지 않도록 한다.

#### 3.4.1 Test 항목

- 기능 단위 테스트 : 클래스 및 함수 단위로 핵심 로직이 정상적으로 동작하는지 확인
- API 단위 테스트 : 각 API 엔드포인트가 의도한 요청·응답을 반환하는지 검증
- AI 모델 동작 확인 : 모델 호출 및 결과 반환 과정이 정상적으로 정상 동작하는지 확인

### 3.5 실행파일 저장 (Artifact)

- CI 파이프라인에서 빌드 및 테스트를 모두 통과한 실행 파일을 아티팩트로 저장한다.
- 아티팩트는 main 브랜치에서만 저장하여, 실제 배포 대상으로 판단된 결과물만 관리한다.
- CI에서 테스트를 통과한 실행 파일 자체를 저장함으로써, 문제없이 동작한다고 검증된 결과물을 롤백시 그대로 재사용할 수 있다.

### 3.6 브랜치별 파이프라인 적용 전략

- 브랜치의 역할에 따라 CI 파이프라인의 적용 범위를 다르게 가져간다.
- 모든 브랜치에 동일한 CI를 적용하는 것은 시간·비용 측면에서 비효율적이라 판단하였다.

| 브랜치            | 정적 분석 | 빌드 | 테스트 | 아티팩트 저장 | 적용 이유                                                                       |
| ----------------- | --------- | ---- | ------ | ------------- | ------------------------------------------------------------------------------- |
| feat/\*           | X         | X    | X      | X             | 변경이 잦고 실험적 코드가 많아 CI 및 저장 비용 대비 효율이 낮음                 |
| develop (PR 기준) | O         | O    | O      | X             | 코드 품질 및 기능 검증은 필요하지만, 배포 대상은 아니므로 실행 파일 저장 불필요 |
| main              | O         | O    | O      | O             | 실제 배포 대상 브랜치로, 검증된 실행 파일을 아티팩트로 보관                     |

### 3.7 서비스별 파이프라인 적용 판단

- 각 서비스 파트의 개발 인원 구성과 기술 특성을 고려하여 정적 분석, 빌드, 테스트 적용 여부를 판단하였다.

| 서비스   | 정적 분석 | 빌드 | 테스트 |
| -------- | --------- | ---- | ------ |
| Backend  | O         | O    | O      |
| Frontend | O         | O    | O      |
| AI       | O         | O    | O      |

**서비스별 적용 판단 근거**

- 정적 분석

  - Backend

    - 2인 이상 협업으로 코드 일관성 확보 필요
    - 규칙 위반 코드 및 하드코딩 방지 목적

  - Frontend
    - 1인 개발이지만, API 키 등 민감 정보 하드코딩 방지 필요
  - AI
    - 1인 개발이지만, 모델 경로·환경 값 하드코딩 방지 목적

- 빌드

  - 모든 서비스는 로컬 환경과 배포 환경의 차이가 존재
  - CI 환경에서 빌드를 수행하여 실행 파일 생성 여부를 사전에 검증
  - AI(FastAPI)는 컴파일 기반 빌드 산출물은 없으나, CI 단계에서 의존성 설치 및 실행 가능 여부 검증을 수행하므로 빌드 단계 적용 대상으로 판단

- 테스트
  - 로컬 테스트 성공이 배포 환경 성공을 보장하지 않음
  - CI 환경에서 테스트를 수행하여 기능 오류가 포함된 코드의 병합을 방지

# 4. CI 도구 선정

## 4.1 CI 도구 선정의 전제

- 현재는 MVP 단계로, 빠른 구축과 낮은 운영 부담을 우선한다.
- 현재 코드 저장소로 GitHub를 사용 중이며, CI는 “커밋”이 아니라 “PR 이벤트”를 중심으로 돈다
- CI 비용은 실제 과금 단위(PR당 CI 실행 시간) 를 기준으로 추정한다.

## 4.2 CI 도구 리스트업 기준

- 기술 기업·플랫폼·전문 DevOps 매체에서 발행한 CI/CD 도구 비교 문서 5종을 기준으로, 4회 이상 반복 언급된 도구만을 후보군으로 선정한다.
- 여러 전문 매체에서 공통적으로 언급되는 도구는 실제 사용 사례가 많고, 문서·예제·트러블슈팅 자료가 충분하며, 초기 설정 과정에서 시행착오가 상대적으로 적다고 판단하였다.
  - [Apidog – Best CI/CD Tools 비교 가이드](https://apidog.com/kr/blog/best-ci-cd-tools-2)
  - [SIIT (DevOps 전문 매체) – Best CI/CD Tools Overview](https://www.siit.io/blog/best-ci-cd-tools)
  - [BrowserStack – Continuous Integration Tools Guide](https://www.browserstack.com/guide/continuous-integration-tools)
  - [JetBrains (TeamCity 공식 블로그) – Best CI Tools (2025)](https://blog.jetbrains.com/teamcity/2023/07/best-ci-tools/)
  - [Northflank – Best CI/CD Tools for Modern DevOps](https://northflank.com/blog/best-ci-cd-tools)
- 이 중에서 **[4.3 CI 도구 선정 기준](#43-ci-도구-선정-기준)** 에 부합한 경우 채택한다.

| 도구           | 무료 한도                                   | 팀 숙련도 | GitHub 연계 용이성     | 비고                                          |
| -------------- | ------------------------------------------- | --------- | ---------------------- | --------------------------------------------- |
| Jenkins        | 도구 자체는 무료(운영비 발생)               | 낮음      | 보통(연동필요)         | 자체 호스팅 필요 → MVP 단계에서 운영 부담 큼  |
| GitHub Actions | public repo 무료<br>private repo 2,000분/월 | 높음      | 높음                   | 팀 내 사용 경험 있음 → 설정/운영 비용 최소    |
| GitLab CI/CD   | 400분/월                                    | 낮음      | 낮음(GitLab 환경 필요) | 코드 저장소가 GitHub → 우선순위 낮음          |
| CircleCI       | 6000분/월                                   | 낮음      | 보통(연동필요)         | 빠른 빌드 장점 있으나, CI 병목 여부 판단 불가 |

## 4.3 CI 도구 선정 기준

1. GitHub와의 연계 용이성
   - 현재 코드 저장소로 GitHub를 사용 중이므로, **추가 연동 설정 없이 PR / 브랜치 이벤트를 바로 트리거할 수 있는 CI 도구**를 우선 고려한다.
   - 연계 설정이 복잡할 경우, 초기 설정 비용이 증가한다고 판단하였다.
2. 비용 구조 (MVP 운영 가능 여부)

   - 무료 플랜 내에서 MVP 기간 동안 CI 운영이 가능한지를 주요 기준으로 삼는다.
   - 단순 “무료/유료” 여부가 아니라, 비용 예측 가능성(분 단위 한도, 과금 구조)도 고려해본다.
   - 참고1 ) 팀원별 PR 발생량 추정
     - 팀원들의 개인 프로젝트 경험을 바탕으로, **MVP 단계에서 하루 평균 약 3~4개의 PR이 발생할 것으로 가정**하였다.
       | 파트 | 현재 인원 | 하루당 PR 개수 |
       | --------- | --------- | ------------------------ |
       | Frontend | 1명 | 0.5개 |
       | Backend | 2명 | 1명 - PR안함(1개로 계산) <br> 1명 - 1개 |
       | AI | 1명 | 0.5개 ~ 1개 |
       | 총합 | | 약 3.5개의 PR |
   - 참고 2) CI 실행 시간 산정 기준

     - 모든 애플리케이션이 동일한 CI 비용을 발생시키지는 않으므로, **가장 실행 시간이 길 것으로 예상되는 Backend(Spring Boot)를 기준으로 전체 CI 자원 사용량을 추정** 하였다.

     - 빌드: 약 44초
     - 테스트: 약 34초
     - 기타 (Checkout, JDK 설정, Artifacts 저장 등): 약 40초 ~ 1분
     - **합계: 약 120초 (2분 내외)** (경험 기반 추정, MVP 단계에서는 합리적인 보수적 가정이라고 판단)
       <details>
       <summary>개인 프로젝트(Spring Boot) 기준 CI 실행 시간 측정</summary>
       <img width="1228" height="478" alt="image" src="https://github.com/user-attachments/assets/ac049b76-d21a-4ed5-a38d-ab624e88dbf2" />
       <img width="1320" height="332" alt="image" src="https://github.com/user-attachments/assets/2934a3a9-2288-454c-94fb-4cdd0a2dec8f" />
       </details>   
     **[계산식]**

     1. PR 생성 시 CI 실행: 3.5개 × 2분 = 7분
     2. 수정 및 재푸시 (PR당 평균 2회 가정) : 3.5개 × 2회 × 2분 = 14분
     3. Merge 후 CI 실행 (Develop/Main) 가정 : 약 3.5회 × 2분 = 7분

        - 하루 총 CI 사용 시간 : 약 28분
        - 한달(30일) 기준 : 약 840분

        > 이 수치는 **모든 PR이 Backend 기준으로 CI를 실행한다고 가정한 추정치**로, 실제 사용량은 이보다 더 낮을 가능성이 높다.

## 4.4 CI 도구 선정 결과 및 판단 근거 : Github Actions

- CI 비용을 **PR 기반으로 산정**하였으며, Backend(Spring Boot) 기준으로 **빌드·테스트·아티팩트 저장 시간을 보수적으로 가정**하여 **월 약 840분의 CI 사용량**을 추정하였다.
- 해당 수치는
  - 모든 PR이 Backend 기준으로 CI를 실행하고
  - 수정 및 재푸시, merge 이후 CI까지 모두 포함한
    **비교적 크게 잡은 계산값**으로, 실제 사용량은 이보다 낮을 가능성이 있다.
- 향후 CD가 도입되더라도
  - 배포는 주로 develop / main 기준으로 제한될 예정이며
  - CI 대비 실행 빈도가 낮아 **CI + CD를 합산하더라도 GitHub Actions의 월 2,000분 무료 한도 내에서 운영 가능할 가능성이 높다고 판단하였다.**
- 또한 GitHub Actions는
  - 현재 사용 중인 GitHub 저장소와의 **높은 통합도**,
  - 팀 내 기존 사용 경험에 따른 **높은 개발 숙련도**,
  - 별도의 CI 서버 운영이 필요 없는 구조로 인한 **낮은 운영 부담**을 고려할 때
    **MVP 단계에서 비용 및 운영 리스크가 가장 낮은 CI 도구**로 판단되었다.
- 이에 따라 CI 도구로 **GitHub Actions를 최종 채택**하였다.

# 5. CI 파이프라인 상세

## 5.1 CI 다이어그램

[3.1 CI 파이프라인 흐름도](#31-ci-파이프라인-흐름도)

## 5.2 정적 분석

### 5.2.1 코드 품질 확인

#### 가. 확인 항목

1. AI 툴 사용 측면 (출처 : (https://www.infoworld.com/article/3844363/why-ai-generated-code-isnt-good-enough-and-how-it-will-get-better.html))
   - AI를 활용한 코딩으로 인해 코드 중복 증가하여 제거할 필요성이 있다.
     <img width="1218" height="224" alt="image" src="https://github.com/user-attachments/assets/ef0623cb-92d5-4b2b-a487-459735193aca" />
   - 안쓰는 코드 제거 : AI를 활용한 코딩으로 인해 안쓰는 코드가 존재하여 제거할 필요가 있다.
     <img width="1240" height="170" alt="image" src="https://github.com/user-attachments/assets/18d0d82c-f0b9-42ed-9f6e-df274606862b" />
2. 빠른 개발 측면
   - MVP 단계에서는 빠른 개발을 우선하기 때문에, 개발 과정에서 일부 Null 체크가 누락될 수 있다.

#### 나. 사용 도구

1. Backend : Spot Bugs + PWD

   |                         | SpotBugs       | PMD                | Checkstyle    |
   | ----------------------- | -------------- | ------------------ | ------------- |
   | 비용                    | 무료           | 무료               | 무료          |
   | 구현 난이도             | 쉬움           | 쉬움               | 쉬움          |
   | 코드 중복 체크여부      | X              | O                  | X             |
   | 안 쓰는 코드 체크여부   | O              | O                  | X             |
   | Null 체크 누락 체크여부 | O              | △                  | X             |
   | 특징                    | 버그 패턴 탐지 | 안 쓰는 코드, 중복 | 코드 스타일만 |

   - 안쓰는 코드, 중복 → PMD
   - null → SpotBugs
   - SpotBugs와 PMD 두개 사용

<br>

2. Frontend : ESLint

   |                       | ESLint              | Prettier  | Biome     |
   | --------------------- | ------------------- | --------- | --------- |
   | 비용                  | 무료                | 무료      | 무료      |
   | 구현 난이도           | 쉬움 (Next.js 내장) | 쉬움      | 쉬움      |
   | 코드 중복 체크여부    | △                   | X         | △         |
   | 안 쓰는 코드 체크여부 | O                   | X         | O         |
   | Null 체크여부         | O (TS)              | X         | O (TS)    |
   | Next.js 지원          | 내장                | 별도 설치 | 별도 설치 |

   - 안쓰는 코드, 중복, null 체크 → ESLint
   - Nextjs 내장이므로 별도 설치가 필요 없어 ESLint 사용

3. AI : Ruff

   |                       | Ruff          | Flake8      | Pylint             |
   | --------------------- | ------------- | ----------- | ------------------ |
   | 비용                  | 무료          | 무료        | 무료               |
   | 구현 난이도           | 쉬움          | 쉬움        | 중간               |
   | 코드 중복 체크여부    | O             | X           | O                  |
   | 안 쓰는 코드 체크여부 | O             | O           | O                  |
   | Null 체크여부         | △             | X           | △                  |
   | 속도                  | 매우 빠름     | 보통        | 느림               |
   | 특징                  | Flake8+α 통합 | 스타일 위주 | 기능 많지만 무거움 |

   - 빠른 정적 코드 확인으로 인한 개발 속도 향상을 위해 속도 측면에서 Ruff를 사용한다.

### 5.2.2 코드 스타일 확인

#### 가. 확인 항목

- 들여쓰기, 줄바꿈
- 네이밍 컨벤션
  - Backend (Java/Spring): camelCase (변수, 메서드), PascalCase (클래스)
  - Frontend (Next.js/JS): camelCase (변수, 함수), PascalCase (컴포넌트)
  - AI (Python/FastAPI): snake_case (변수, 함수), PascalCase (클래스)

#### 나. 도구

1. Backend : Checkstyle

   |                           | Checkstyle | Prettier (Java) | Google Java Format |
   | ------------------------- | ---------- | --------------- | ------------------ |
   | 비용                      | 무료       | 무료            | 무료               |
   | 구현 난이도               | 쉬움       | 중간            | 쉬움               |
   | 들여쓰기, 줄바꿈 체크여부 | O          | O               | O                  |
   | 네이밍 컨벤션 체크여부    | O          | X               | X                  |

   - 구현 난이도 쉬워 빠르게 개발 가능한 Checkstyle 선정

2. Frontend : Prettier + ESLint

   |                           | Prettier    | ESLint       | Biome |
   | ------------------------- | ----------- | ------------ | ----- |
   | 비용                      | 무료        | 무료         | 무료  |
   | 구현 난이도               | 쉬움 (내장) | 쉬움 (내장)  | 쉬움  |
   | 들여쓰기, 줄바꿈 체크여부 | O           | △            | O     |
   | 네이밍 컨벤션 체크여부    | X           | O (플러그인) | O     |

   - Prettier (들여쓰기, 줄바꿈) + ESLint (네이밍) 사용하여 낮은 구현 나이도로 빠른 개발

3. AI : Ruff

   |                           | Black | Ruff | autopep8 |
   | ------------------------- | ----- | ---- | -------- |
   | 비용                      | 무료  | 무료 | 무료     |
   | 구현 난이도               | 쉬움  | 쉬움 | 쉬움     |
   | 들여쓰기, 줄바꿈 체크여부 | O     | O    | O        |
   | 네이밍 컨벤션 체크여부    | X     | O    | X        |

   - 개발 난이도 쉬워 빠른 개발 가능하고 코드 품질에서 사용했던 Ruff로 진행

### 5.2.3 하드 코딩 확인

#### 가. 도구

1. Backend : PMD

   |                   | PMD  | Checkstyle | SpotBugs |
   | ----------------- | ---- | ---------- | -------- |
   | 비용              | 무료 | 무료       | 무료     |
   | 구현 난이도       | 쉬움 | 쉬움       | 쉬움     |
   | 하드코딩 체크여부 | O    | △          | △        |

   - 구현 난이도 낮고 코드 품질에서 사용중인 PMD 사용

2. Frontend : ESLint

   |                   | ESLint       | Biome |
   | ----------------- | ------------ | ----- |
   | 비용              | 무료         | 무료  |
   | 구현 난이도       | 쉬움 (내장)  | 쉬움  |
   | 하드코딩 체크여부 | O (플러그인) | △     |

   - ESLint (core rule: no-magic-numbers)

3. AI : Ruff

   |                   | Ruff | Pylint | Flake8 |
   | ----------------- | ---- | ------ | ------ |
   | 비용              | 무료 | 무료   | 무료   |
   | 구현 난이도       | 쉬움 | 중간   | 쉬움   |
   | 하드코딩 체크여부 | O    | O      | △      |

   - 이전에 사용중인 Ruff로 가능, Pylint도 잡는데 무거움

## 5.3 빌드

> 로컬 환경과 동일한 빌드 도구 통일 필요

### 5.3.1 백엔드

- 백엔드는 현재 Gradle로 빌드 진행 예정이라 CI에도 그대로 적용하여 환경을 통일시킨다.

### 5.3.2 프론트

- 프론트는 현재 pnpm으로 빌드 도구를 선정하여 로컬환경과 배포환경 차이를 통일시킨다.

### 5.3.3 AI

- FastAPI는 Python 기반으로 컴파일 빌드가 없음
- CI에서는 `pip install -r requirements.txt`로 의존성 설치 수행
- `requirements.txt`는 ai 폴더 루트에 위치

- requrements.txt 예시

  ```
  fastapi==0.109.0
  uvicorn==0.27.0
  pydantic==2.5.3
  python-dotenv==1.0.0
  requests==2.31.0
  ```

## 5.4 테스트

#### 5.4.1 선택 전략

- 프레임 워크 기본 내장 → 프레임 워크 호환성이 보장되므로 추가적인 오류 발생 감소로 인한 개발 속도가 향상된다.
- 비용 부담이 적은 도구 → MVP 초기 비용 적은 예산에 적합하다.
- CI 툴을 Github Actions으로 선택했기 때문에, 연관성이 높은 테스트 툴을 선정한다.
- 하나로 여러 기능이 되는 툴을 사용함으로서 관리가 쉬운 툴을 선정한다.

#### 5.4.2 테스트 방법

- 단위테스트만 main/develop 브랜치 PR 시에만 진행한다.
- 단위테스트 진행 이유 : 각 기능의 테스트를 로컬 환경과는 다른 실제 서비스할 배포 환경에서 진행하기 위해서이다.
- 통합테스트 미진행 이유 : MVP1기간중, 팀원들이 통합테스트까지는 개발 어렵다고 판단

#### 5.4.3 테스트 툴

##### 5.4.3.1 Backend : JUnit

|             | JUnit       | TestNG |
| ----------- | ----------- | ------ |
| 비용        | 무료        | 무료   |
| 구현 난이도 | 쉬움 (내장) | 중간   |

- 백엔드 팀원이 사용이 가능하고 빠른 구현을 위해 난이도가 상대적으로 낮은 JUnit으로 결정하였다.

##### 5.4.3.2 Frontend : Jest

|             | Jest | Vitest |
| ----------- | ---- | ------ |
| 비용        | 무료 | 무료   |
| 구현 난이도 | 쉬움 | 쉬움   |
| 속도        | 보통 | 빠름   |

- 프론트 팀원이 익숙한 Jest를 선정하였다.

##### 5.4.3.3 AI : pytest

|             | pytest | unittest    |
| ----------- | ------ | ----------- |
| 비용        | 무료   | 무료        |
| 구현 난이도 | 쉬움   | 쉬움 (내장) |
| 가독성      | 좋음   | 보통        |

- AI 팀원이 사용하기로 결정하고 가독성 좋아 개발 빠르게 가능한 pytest 결정하였다.

#### 5.4.4 테스트 커버리지 제외

- MVP 단계에서는 잦은 기능 변경 → 테스트 잦은 변경 → 커버리지 높이려고 시간 쓰기 → 시간 낭비 -> 개발 속도 저하라고 판단하여 테스트 커버리지는 제외하였다

## 5.5 빌드 결과 저장

### 5.5.1 필요성

- 프로덕션 서버에서 배포 실패시 롤백 필요 → 기존의 특정 커밋 이동 방식 롤백 문제점 존재한다.
  - CD에서 다룰 예정
- 테스트(develop브랜치) 서버에서는 지속적으로 배포 환경에서 에러 확인이 필요 → 롤백 필요 하다

### 5.5.2 저장 방법

- 깃허브 아티펙트에는 각 서비스별 1개의 빌드 파일이 저장됨 → 백엔드 1개(70mb ~ 100mb) + 프론트 1개(90mb ~ 100mb)
  - 바로 직전의 빅뱅배포 실행 파일만 저장 → 이전에 정상적으로 실행된 파일만 가져오면 되기 때문이다.
- 백엔드 + 프론트해서 전체 최대 용량 200mb으로 결정하였고 FastAPI는 빌드가 안되기 대문에 제외하였다.

### 5.5.3 GitHub Artifact 아티팩트 선정

| 항목                | GitHub Artifact   | S3            | Nexus            |
| ------------------- | ----------------- | ------------- | ---------------- |
| 비용                | $0 (500MB 무료)   | $0.023/GB/월  | $0 (Self-hosted) |
| 보관 기간           | 90일 (기본)       | 무제한        | 무제한           |
| 설정 시간           | 0분 (GitHub 내장) | 10분          | 30분+            |
| 추가 서버           | X                 | X             | O (메모리 1GB+)  |
| GitHub Actions 연동 | O (기본)          | O (설정 필요) | O (설정 필요)    |

- GitHub Artifact 선정을 선정하였다.
- 이유는 아래와 같다.

        1. Github 사용으로 인한 빠른 설정 시간
        2. 가격 무료
        3. 추가 서버 필요 X → 시간 절약

- 현재는 빅뱅 배포 단계로 최신 빌드 결과만 있으면 충분하며, 오류 시 재빌드로 대응 가능해 대규모 아티팩트 저장은 필요하지 않다고 판단했다.
- 이후 기능 개발이 증가하고 배포 빈도가 높아져 빌드 이력 관리, 롤백을 위한 다중 아티팩트 보관, 배포 안정성이 중요해지는 단계에 진입할 경우 다른 저장소 도입을 재논의할 예정이다.

## 5.6 CI.yaml 코드

### 5.6.1 Backend

- Backend CI

```yaml
on:
  push:
    branches: [main, develop]
    paths:
      - "backend/**"
  pull_request:
    branches: [main, develop]
    paths:
      - "backend/**"

jobs:
  ci:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"

      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      # 코드 품질 확인 (SpotBugs + PMD)
      - name: Run SpotBugs
        run: ./gradlew spotbugsMain

      - name: Run PMD
        run: ./gradlew pmdMain

      # 코드 스타일 확인 (Checkstyle)
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 빌드
      - name: Build
        run: ./gradlew build -x test

      # 테스트 (JUnit)
      - name: Test
        run: ./gradlew test

      # 이전 아티팩트 삭제 (main만)
      - name: Delete old artifacts
        if: github.ref == 'refs/heads/main'
        uses: actions/github-script@v7
        with:
          script: |
            const artifacts = await github.rest.actions.listArtifactsForRepo({
              owner: context.repo.owner,
              repo: context.repo.repo,
            });
            for (const artifact of artifacts.data.artifacts) {
              if (artifact.name === 'backend-latest') {
                await github.rest.actions.deleteArtifact({
                  owner: context.repo.owner,
                  repo: context.repo.repo,
                  artifact_id: artifact.id,
                });
              }
            }

      # 빌드 결과 저장 (main만)
      - name: Upload artifact
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-latest
          path: build/libs/*.jar
          overwrite: true

      # 실패 시 Discord 알림
      - name: Discord notification on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: ${{ job.status }}
          content: "<@&백엔드담당자역할ID> 백엔드 CI 실패!"
          title: "Backend CI Failed"
          description: |
            Branch: ${{ github.ref_name }}
            Commit: ${{ github.sha }}
```

### 5.6.2 FrontEnd

- front_ci.yaml

```yaml
name: Frontend CI

on:
  push:
    branches: [main, develop]
    paths:
      - "frontend/**"
  pull_request:
    branches: [main, develop]
    paths:
      - "frontend/**"

jobs:
  ci:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install pnpm
        uses: pnpm/action-setup@v2
        with:
          version: 8

      - name: Cache pnpm
        uses: actions/cache@v4
        with:
          path: ~/.pnpm-store
          key: ${{ runner.os }}-pnpm-${{ hashFiles('**/pnpm-lock.yaml') }}

      - name: Install dependencies
        run: pnpm install

      # 코드 품질 + 하드코딩 확인 (ESLint)
      - name: Run ESLint
        run: pnpm lint

      # 코드 스타일 확인 (Prettier)
      - name: Run Prettier
        run: pnpm prettier --check .

      # 빌드
      - name: Build
        run: pnpm build

      # 테스트 (Jest)
      - name: Test
        run: pnpm test

      # 이전 아티팩트 삭제 (main만)
      - name: Delete old artifacts
        if: github.ref == 'refs/heads/main'
        uses: actions/github-script@v7
        with:
          script: |
            const artifacts = await github.rest.actions.listArtifactsForRepo({
              owner: context.repo.owner,
              repo: context.repo.repo,
            });
            for (const artifact of artifacts.data.artifacts) {
              if (artifact.name === 'frontend-latest') {
                await github.rest.actions.deleteArtifact({
                  owner: context.repo.owner,
                  repo: context.repo.repo,
                  artifact_id: artifact.id,
                });
              }
            }

      # 빌드 결과 저장 (main만)
      - name: Upload artifact
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-latest
          path: .next/
          overwrite: true

      # 실패 시 Discord 알림
      - name: Discord notification on failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: ${{ job.status }}
          content: "<@&프론트담당자역할ID> 프론트 CI 실패!"
          title: "Frontend CI Failed"
          description: |
            Branch: ${{ github.ref_name }}
            Commit: ${{ github.sha }}
```

### 5.6.3 AI

- AI.yaml

  ```yaml
  name: AI CI

  on:
    push:
      branches: [main, develop]
      paths:
        - "ai/**"
    pull_request:
      branches: [main, develop]
      paths:
        - "ai/**"

  jobs:
    ci:
      runs-on: ubuntu-latest
      defaults:
        run:
          working-directory: ai

      steps:
        - uses: actions/checkout@v4

        - name: Set up Python
          uses: actions/setup-python@v5
          with:
            python-version: "3.11"
            cache: "pip"

        - name: Install dependencies
          run: |
            pip install --upgrade pip
            pip install ruff pytest
            pip install -r requirements.txt

        # 코드 품질 + 하드코딩 확인 (Ruff Lint)
        - name: Run Ruff Lint
          run: ruff check .

        # 코드 스타일 확인 (Ruff Format)
        - name: Run Ruff Format Check
          run: ruff format --check .

        # 테스트 (pytest)
        - name: Test
          run: pytest

        # 실패 시 Discord 알림
        - name: Discord notification on failure
          if: failure()
          uses: sarisia/actions-status-discord@v1
          with:
            webhook: ${{ secrets.DISCORD_WEBHOOK }}
            status: ${{ job.status }}
            content: "<@&AI담당자역할ID> AI CI 실패!"
            title: "AI CI Failed"
            description: |
              Branch: ${{ github.ref_name }}
              Commit: ${{ github.sha }}
  ```

# 6. 알림 설정

- **대상**: Discord
- **조건**: CI 빌드 또는 테스트 실패 시
- **내용**: 실패한 job, 브랜치, 커밋 정보, 담당자
- **목적**: 빠른 실패 인지 및 대응

# 7. 결론 및 추가 논의 사항

## 7.1 CI 전략 결정 요약

| 구분            | 결정 사항                                                     |
| --------------- | ------------------------------------------------------------- |
| **CI 도구**     | **GitHub Actions**                                            |
| **브랜치 전략** | `feat/* → dev → main`                                         |
| CI 적용 범위    | dev,main : PR 생성 / 수정 / merge 시 자동 실행                |
| **CI 흐름**     | `Push → 정적 분석 → 빌드 → 테스트 → 실행 파일 저장(Artifact)` |

## 7.2 추가 논의 사항 (향후 개선 방향)

1. 정적 분석 및 테스트 범위 확장
   - 현재는 핵심 규칙 위주의 정적 분석과 최소한의 테스트를 적용하고 있다.
   - 서비스 안정화 이후에는
     - 정적 분석 규칙 강화
     - 테스트 커버리지 확대
     - 실패 유형별 테스트 보강
       등을 통해 품질 기준을 점진적으로 향상시킬 수 있도록 검토한다.
2. CI 실행 시간 및 비용 최적화
   - 현재는 MVP 단계로, CI 실행 시간과 비용이 허용 가능한 수준인지 실제 운영을 통해 먼저 확인한다.
   - CI 실행 시간이 과도하게 길어지거나 무료 사용 한도 초과 가능성이 발생할 경우에만,
     캐시 적용이나 CI 실행 조건 세분화 등 추가 최적화를 검토한다.
   - 초기에는 구조를 단순하게 유지하고, 문제가 확인될 때 점진적으로 개선하는 전략을 취한다.
