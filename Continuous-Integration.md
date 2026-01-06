# MINE - GitHub Actions 기반 CI 파이프라인 구축 설계

## 1. CI 도입 배경
MINE 프로젝트는 **Frontend / Backend / AI 가 각각 독립된 레포지토리**로 구성

### 기존 수동 Big Bang 배포의 한계
- 배포 과정에서 SSH 기반 파일 전송(scp 등)을 수동으로 수행함에 따라,
  배포 절차에 다수의 수작업이 포함되고 자동화 수준이 낮음
- 이로 인해 명령어 입력 오류, 파일 누락 등 **인적 오류 발생 가능성**이 상존
- Big Bang 방식 특성상, 기존 프로세스를 종료한 후 신규 버전을 배포하는 구조이므로
  배포 중 **일시적인 서비스 중단(Downtime)** 이 불가피함
- 사전 테스트를 완료하였더라도, 실제 배포 환경에서
  서비스 간 연동 오류 또는 환경 차이로 인한 문제가
  배포 시점에 처음 발견될 가능성이 존재

### CI 도입 목적
- 머지 전에 **빌드·테스트·린트 자동 검증**으로 통합 오류 조기 차단
- 고정된 실행 환경에서의 자동화로 **환경 차이 제거**
- main 브랜치를 항상 **배포 가능한 상태**로 유지
- 빠른 MVP 배포를 위한 **개발–배포 간격 단축**

## 2. CI 도구 선정

### CI 도구 비교 및 선택 : GitHub Actions
| 항목 | GitHub Actions | GitLab CI/CD | Jenkins | CircleCI |
|------|---------------|--------------|---------|----------|
| 도입 난이도 | ✅ 매우 낮음 (YAML 추가) | ✅ 낮음 (GitLab 환경 필요) | 높음 (서버 구축 필요) | 중간 (외부 서비스 연동) |
| GitHub 연동성 | ✅ 매우 높음 (네이티브) | 낮음 | 중간 | ✅ 높음 |
| 러닝 커브 | ✅ 낮음 | 중간 | 높음 | 중간 |
| 유지보수 | ✅ 매우 낮음 | ✅ 낮음 | 높음(자체 서버 필요) | 중간 |
| 비용 구조 | ✅ 무료 티어 충분 | 무료 티어 제한적 | 서버 비용 발생 | 무료 티어 제한 |
| 확장성/커스터마이징 | ✅ 중간 | ✅ 중간 | 매우 높음 | ✅ 중간 |

#### GitHub Actions 선택 이유

- **추가 인프라 구축 불필요**  

  별도의 CI 서버(Jenkins 등)를 구축·운영할 필요 없이, GitHub 저장소에 워크플로우 파일만 추가하여 즉시 CI 적용 가능

- **GitHub 생태계와의 높은 결합도**  

  PR, 브랜치 보호 정책, 코드 리뷰 흐름과 자연스럽게 연계되어 *“CI 통과 후 머지”* 정책을 쉽게 도입 가능

- **빠른 도입 속도**  

  이미 사용 중인 GitHub 환경에서 추가 학습 비용 없이, MVP 일정 내에 안정적인 CI 구축 가능 

- **레포지토리 분리 구조에 적합**  

  FE/BE/AI 각 레포지토리에 동일한 CI 패턴을 적용하여 컴포넌트별 품질을 독립적으로 관리 가능

## 3. 브랜치 전략 및 CI 흐름도

### 브랜치 전략 

| 브랜치 | 역할 설명 | 브랜치 생성 기준 | CI 트리거 | 배포여부 | 비고|
|------|---------------|--------------|---------|---------|---------|
| `feature/*` | 기능 개발용 브랜치 | `dev` | - | 없음 | |
| `dev` | 통합 개발 브랜치 | `main` | ✅ PR to `dev` (ex. `feature/*` → `dev`) | dev 서버에 반영 | |
| `release/*` | 다음 버전 출시 준비 | `dev` | ✅ PR to `release` (ex. `dev` → `release/*`)| staging 서버에 반영 | MVP1 배포시에는 사용 X |
| `hotfix/*` | 배포 직전/후 긴급 수정 | `main` | ✅ PR to `main` (ex. `hotfix/*` → `main`) | prod 서버에 반영 | |
| `main` | 배포 기준 브랜치 (항상 안정 상태) | - | ✅ PR to `main` (ex. `dev/release/*` → `main`) <br> + ✅ Push on `main` (merge 후) | prod 서버에 반영 | |

```
#  브랜치 흐름도 요약

feature/로그인 → dev → (release/1.0.0) → main
                                         ↑
                                      hotfix/*
```
#### CI 트리거 원칙
- CI는 **PR 이벤트(pull_request)**를 기본 트리거로 사용하며, **머지 전 품질 게이트**로 운영한다.
- `dev`, `release/*`, `main`으로 **들어오는 PR(= base 브랜치 기준 PR)** 은 CI 통과를 머지 조건으로 한다.
- `main` 브랜치에 **merge된 이후(push on main)** 에는 배포 준비를 위해 CI를 추가 실행한다.

#### 트리거 설계 근거
- `dev/release`는 통합 브랜치이므로, **PR 시점에만 CI를 수행**해도 머지 전 검증이 가능하며,
  merge 후 동일 커밋에 대한 **중복 CI 실행을 방지**할 수 있다.
- `main`은 항상 배포 가능한 상태를 유지해야 하므로, merge 후에도 CI를 실행하여 **배포 산출물(artifact) 생성/보관** 등 후속 작업을 수행한다.

### repo별 CI 파이프라인

| Repo | 주요 단계 (순서) | CI Trigger | 비고 |
|------|------------------|------------|------|
| FE (Next.js) | `checkout → install → lint(ESLint) → build` | PR to `dev`,`release`,`main`<br> Push on `main` | 테스트(Jest/Vitest)는 MVP1에서 제외 |
| BE (Spring Boot) | `checkout → setup-jdk → build & test(Gradle) → lint(Spotless/Checkstyle)` | PR to `dev`,`release`,`main`<br> Push on `main` | lint 수정예정 |
| AI (FastAPI) | `checkout → setup-python → install → lint(ruff) → test(pytest)` | PR to `dev`,`release`,`main`<br> Push on `main`| lint, test 수정예정 |

## 5. GitHub Actions 설정 파일 예시
> 아래 설정 파일은 FE / BE / AI 각 레포에 적용되는 CI 파이프라인의 공통 구조를 설명하기 위한 예시이다.<br>
각 레포에서는 기술 스택에 맞게 Setup 단계, 명령어, 캐시 설정만 개별 조정한다.

```
name: CI

on:
  pull_request:
    branches: [ "dev", "release/*", "main" ]   # PR 대상(base)이 dev/release/main일 때 실행
  push:
    branches: [ "main" ]          # main merge 후 push에서 실행

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js / Java / Python
        uses: actions/setup-node@v4
        # 기술 스택마다 다르게 기재
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Run Lint ( ESLint / Spotless / Checkstyle / ruff )
        run: npm run lint

      # test 존재시 실행
      - name: Run Test ( Jest / JUnit / pytest )
        run: npm run test --if-present

      - name: Build (Next.js / Jar)
        run: npm run build
```

## 6. 향후 계획


> 📌 본 페이지는 2026년 1월 6일에 마지막으로 업데이트되었습니다