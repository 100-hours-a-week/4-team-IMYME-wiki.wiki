# 1. CD 도입배경

- 배포 시간 단축
  - 기존 수동 빅뱅 배포 방식은 FE·BE·AI 애플리케이션을 각각 직접 배포해야 하므로, `git pull → 빌드 → 실행` 과정에 시간이 오래 걸림
- 오류 발생 가능성 낮추기 위함
  - 모든 배포 과정이 수작업으로 이루어져 명령어 실수, 설정 누락 등 휴먼 에러 발생 가능성이 존제 → 단일 인스턴스 환경에서는 작은 실수도 서비스 장애로 이어질 수 있음
  - CI 단계에서 테스트를 통과하더라도, 실제 운영 서버 배포 과정에서의 환경 차이나 수동 작업으로 인해 배포 실패 및 오류 발생 가능성이 존재
- 빠른 시장성 검증을 위함
  - MVP 단계에서는 기능 개선과 수정이 잦아 배포를 자동화하여 사용자 피드백을 빠르게 반영하고 시장성을 검증하기 위함

# 2. CD 도구 선정

## 2.1 현재 상황 파악

- 팀 구성: **6명** (BE 2 / FE 1 / AI 1 / Cloud 2)
- 배포 방식: **수동 빅뱅 배포**
- 인프라: **운영 단일 인스턴스**
  - CI 이후 **테스트용 단일 인스턴스 1대 추가**
- 코드 저장소: **FE/BE/AI가 각각 독립 GitHub 레포**
- CI 도구: **GitHub Actions**

## 2.2 CD 도구 선정 결과 및 판단 근거

2.1에서 파악한 환경에서는 배포 자동화의 완성도보다 도입 비용(학습비용 등)과 운영 실수 가능성을 최소화하는 것이 우선이라고 판단하여 아래 4가지의 CD 도구들을 검토

| CD 도구                   | 특징 요약                           | 장점 (우리 서비스 기준)                                                                                                        | 단점 / 부담                                                   | 비용                                  | MVP 적합도 |
| ------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- | ------------------------------------- | ---------- |
| GitHub Actions (SSH 배포) | CI와 동일 도구에서 CD까지 수행      | - 이미 CI로 사용 중 → 추가 학습 비용 거의 없음 <br>- FE/BE/AI 레포 각각 독립 배포 가능 <br> - 단일 인스턴스에 가장 단순한 구조 | - 배포 전략/롤백을 스크립트로 직접 관리해야 함                | public repo일 경우 무료               | ⭕         |
| AWS CodeDeploy            | EC2에 Agent 설치 후 AWS가 배포 관리 | - 배포 단계관리 명확 <br>- 롤백 개념 기본 내장 <br> - Blue/Green 같은 전략에 유리                                              | - Agent 설치 + IAM 설정 필요CI <br> - 산출물 저장(S3 등) 필요 | 온프레미스환경 제외 무료              | 조건부 ⭕  |
| Argo CD                   | GitOps 기반 CD                      | - Git과 상태 불일치 자동 복구                                                                                                  | - Kubernetes 전용 <br> - 현재 단일 EC2 구조와 맞지 않음       | Argo CD 자체는 무료지만 운영비용이 듬 | ❌ 부적합  |
| Jenkins (CD용)            | 별도 CD 서버 운영                   | - 유연한 파이프라인 구성 가능                                                                                                  | - 서버 운영 부담 증가 - GitHub Actions CI와 이중 관리 발생    | Jenkins 자체는 무료지만 운영비용이 듬 | ❌ 부적합  |

- 선택: GitHub Actions
  - 이미 CI 도구로 사용 중이어서, 추가 도구 도입이나 학습 없이 CD까지 확장 가능
  - FE/BE/AI가 독립된 GitHub 레포 구조로, 각 애플리케이션을 개별적으로 자동 배포하기에 적합
  - 운영·테스트 인스턴스가 각각 1대인 환경에서도, SSH 기반 배포는 대상 서버 분기만으로 대응 가능해 구조가 단순
  - 다른 도구들은 초기 설정 비용이 MVP 단계에 과도함
- 이후 배포 빈도 증가, 운영 복잡도 상승 시 AWS CodeDeploy 도입 고려 예정

# 3. 배포 전략 선택

## 3.1 CD 적용 범위 및 방식 결정

### 3.1.1 환경 전략

| 환경      | 배포 방식                  |
| --------- | -------------------------- |
| dev 서버  | CI 성공 → 자동 배포        |
| prod 서버 | CI 성공 → 수동 승인 → 배포 |

- dev(개발) 서버
  - 개발 중인 기능들을 빠르게 확인하기 위해 CI가 성공하면 자동으로 배포
  - 통합 과정에서 생기는 문제를 바로 확인하고 수정하기 위함
- prod(운영) 서버

  - 운영 서버는 단일 인스턴스라 배포 중 문제가 생기면 바로 서비스 장애로 이어질 수 있음
  - `main` 브랜치에 실수로 머지되거나, 의도하지 않은 변경이 바로 배포되는 상황을 막기 위해

    CI 성공 후에도 한 번 더 확인하는 승인 절차를 거친 뒤 배포

    - 수동 승인 설정 방법

    ```yaml
    # 1. GutHub repo의 Environments에 prod생성 → "Required reviewers"와 "Wait timer” 설정

    # 2. workflow에 environment 코드 추가

    deploy-production:
      name: Deploy(Production)
      runs-on: ubuntu-latest
      environment: production
      steps:
        - uses: actions/checkout@v4
        - run: echo 'production deployment'
    ```

- 이후 서비스가 확장되거나 아키텍처가 복잡해질 경우, dev와 prod 서버 사이에 staging 서버를 두는 방식도 고려 예정 → 운영 환경과 유사한 조건에서 배포를 한 번 더 검증한 뒤 운영서버에 반영 가능

### 3.1.2 트리거 규칙

우리 서비스는 dev 서버와 prod 서버의 목적이 명확히 다르기 때문에, 배포 트리거 역시 브랜치 기준으로 단순하게 가져간다.

| 브랜치      | 트리거 조건       | 배포 대상 | 배포 방식                  | 비고                                                |
| ----------- | ----------------- | --------- | -------------------------- | --------------------------------------------------- |
| `develop`   | push (merge 포함) | dev 서버  | CI 성공 시 자동 배포       | 개발 통합 결과를 빠르게 확인하기 위함               |
| `main`      | push (merge 포함) | prod 서버 | CI 성공 → 수동 승인 → 배포 | 실수로 머지된 코드가 바로 운영에 반영되는 것을 방지 |
| `feature/*` | 트리거 없음       | 없음      | 배포 없음                  | PR 단위 CI 검증만 수행                              |
| `hotfix/*`  | 트리거 없음       | 없음      | 배포 없음                  | main에 merge될 때 prod 배포 규칙 적용               |

- `push (merge 포함)`은 PR merge로 인해 해당 브랜치에 커밋이 반영되는 경우를 의미한다.
- `feature/*`, `hotfix/*` 브랜치는 직접 배포되지 않으며, merge된 대상 브랜치의 배포 규칙을 따른다.
- 각 레포별로(FE, BE, AI) 변경 사항이 발생한 경우에만 해당 애플리케이션의 CD 파이프라인이 동작하도록 구성한다.

## 3.2 배포 전략 선택

### 3.2.1 무중단 배포의 필요성 판단

우리 서비스는 **말하면서 공부하는 AI 학습 플랫폼**으로, 주요 타겟은 **주니어 개발자·개발 취준생·면접 준비생**이다.

- 서비스 사용 특성 정리
  - 사용자는 특정 시간에 짧게 집중해서 학습한다.
  - 실시간 거래, 결제, 스트리밍처럼 연결이 끊기면 즉시 손실이 발생하는 서비스는 아니다.
  - 현재 제공되는 기능은 혼자 학습하는 모드 중심이며, 학습 결과는 카드 형태로 저장되어 이후 다시 확인할 수 있다.
  - MVP1 단계에서는 아직 실제 트래픽 규모가 크지 않고, 사용자가 언제, 얼마나 몰릴지도 명확하지 않은 상태이다.
  - 배포는 사용자가 적을 것으로 예상되는 월요일 오전(7~8시)에 진행할 계획이므로, 서비스 이용이 집중되는 시간대는 피할 수 있다.

따라서, 배포 시점에 학습이 잠시 중단되더라도, 데이터 손실이나 서비스 신뢰도를 크게 잃게되는 문제로 이어질 가능성은 낮다고 판단했다.

현 단계에서는 무중단 배포보다는 운영 단순성과 안정성을 우선하기로하여 중단 배포방식을 선택했다.

### 3.2.2 중단 배포 / 무중단 배포 전략 비교

| 배포 전략        | 개념                                             | 배포 중 서비스 중단            | 롤백 방식                 | 인프라 요구사항           | 운영 복잡도 | 추가되는 월 비용                                                                                          | MVP 적합도                   |
| ---------------- | ------------------------------------------------ | ------------------------------ | ------------------------- | ------------------------- | ----------- | --------------------------------------------------------------------------------------------------------- | ---------------------------- |
| **중단 배포**    | 기존 서비스를 중단한 뒤 새 버전으로 교체         | 발생                           | 재배포 필요               | 단일 인스턴스로 가능      | 낮음        | 없음                                                                                                      | ⭕ 적합                      |
| **Blue / Green** | 운영 버전과 신규 버전을 동시에 두고 트래픽 전환  | 없음                           | 트래픽 전환으로 즉시 가능 | 동일 환경 2세트 필요      | 중간        | 68.94 USD (AWS c7i-flex.large \*1대) → 교체완료 후 삭제할시에는 가격 줄수 있지만 추가적은 비용발생은 필수 | ❌ 비용·구성 부담 큼         |
| **Rolling**      | 여러 인스턴스를 순차적으로 새 버전으로 교체      | 거의 없음 (다중 인스턴스 기준) | 이전 인스턴스로 되돌림    | 인스턴스 여러 대 필요     | 중간        | 없음                                                                                                      | 🔺 단일 인스턴스라 의미 없음 |
| **Canary**       | 일부 트래픽에만 새 버전을 먼저 적용 후 점차 확대 | 없음                           | 트래픽 비율 조정          | 트래픽 분산·모니터링 필요 | 높음        | 68.94 USD (AWS c7i-flex.large \*1대)                                                                      | ❌ MVP 단계에 과도함         |

- 위 비교를 바탕으로, 현재 MVP1 단계에서는 단일 인스턴스 환경에서도 적용 가능한 중단 배포 방식을 기본으로 선택하고, 서비스 확장 및 실시간 기능 도입 시 무중단 배포 전략을 단계적으로 검토할 예정이다.

# 4. CD 파이프라인 설계

## 4.1 **CD 파이프라인 흐름도**

```
Developer
   │
   │  (push / merge)
   ▼
GitHub Repository
   │
   ▼
GitHub Actions CI
(Build / Test)
   │
   ├─ 실패 → 중단
   │
   └─ 성공
       │
       ▼
Artifact 저장
(JAR / Frontend Build / AI Code)
       │
       ▼
GitHub Actions CD
(workflow_run)
       │
       ├─ develop 브랜치
       │     └─ DEV 서버 자동 배포
       │         (백업 O / 롤백 X)
       │
       └─ main 브랜치
             └─ 승인(Production Environment)
                 │
                 ▼
               PROD 서버 배포
               (백업 O / 헬스체크 실패 시 롤백)

```

이미지 추가 예정

### 4.1.1 공통적인 CD 실행 흐름

1. Trigger
   - 특정 브랜치 CI 성공 시 CD 실행 (develop → DEV / main → PROD)
2. CI(Build/Test)
   - 빌드·테스트 통과 여부로 배포 가능 상태를 보장
3. Artifact 저장
   - 빌드 산출물(JAR)을 Artifact로 업로드하여 CD에서 재사용
4. (PROD만) 승인 단계
   - GitHub Environment(Production) 승인 후 배포 진행
5. 서버 배포 준비
   - `release` 디렉터리 생성 + 기존 버전 백업(이전 릴리즈 보관)
6. 서비스 교체 및 재시작
   - 서비스 중지 → 빌드파일 교체 → 재시작
7. 헬스체크
   - `/actuator/health` 등으로 정상 기동 여부 확인
8. 결과 처리
   - 성공**:** 배포 완료 + 오래된 릴리즈 정리
   - 실패:
     - DEV: 실패 알림/종료(자동 롤백 없음)
     - PROD: 이전 버전으로 롤백 → 재시작 후 실패 처리

### 4.1.2 운영 정책 요약

- **DEV 서버: 백업 O / 롤백 X**
  - 개발 검증 목적 서버이므로, 자동 롤백보다는 실패를 즉시 인지하고 수정하는 흐름을 우선
  - 단, 문제 추적을 위해 이전 릴리즈는 백업(보관)
- **PROD 서버: 백업 O / 헬스체크 실패 시 자동 롤백 O**
  - 운영 서버는 작은 실수/환경 이슈도 곧바로 사용자 장애로 이어질 수 있으므로, 배포 후 **헬스체크 실패 시 즉시 이전 버전으로 자동 복구(롤백)** 하여 서비스 영향을 최소화
- 서버 폴더 구조
  - 실행 시 애플리케이션은 항상 `current` 경로를 기준으로 실행되며, 이를 통해 배포 및 롤백 시 파일 복사 없이 빠른 전환이 가능하다
  ```
  /home/ubuntu/mine
  ├─ backend/
  │   ├─ current -> releases/abc123
  │   ├─ releases/
  │   └─ shared/.env
  ├─ frontend/
  │   ├─ current -> releases/def456
  │   ├─ releases/
  │   └─ shared/.env
  └─ ai/
      ├─ current -> releases/ghi789
      ├─ releases/
      └─ shared/.env
  ```
  - 각 애플리케이션은 **독립적인 배포 단위**로 관리하며, `backend / frontend / ai` 디렉터리로 분리
  - `releases` : 배포된 버전(JAR, 빌드 산출물 등)을 보관하는 공간으로, **버전 단위 백업** 역할을 수행
  - `current` : 실제 실행 대상이 되는 디렉터리를 가리키는 **심볼릭 링크**로, 배포 시 새로운 릴리즈로 교체
  - `shared` : 환경변수, 로그, PID 파일 등 버전과 관계없는 공용 자원을 관리
- 롤백 방식
  - `current` \*\*\*\*심볼릭 링크를 이전 릴리즈 디렉터리로 되돌린 후 프로세스를 재시작하는 방식으로 수행
  - DEV 서버 : 자동 롤백을 수행하지 않으며, 배포 실패 시 즉시 원인을 수정 후 재배포
  - PROD 서버 : 헬스체크 실패 시, 직전에 사용하던 릴리즈로 `current`를 되돌린 후 프로세스를 재기동하여 서비스 영향을 최소화
  - 이전 릴리즈는 `releases` 디렉터리에 일정 개수 보관하여, 필요 시 수동/자동 롤백이 가능하도록함
- 환경변수 전략
  - 환경변수 파일(`.env`)은 각 애플리케이션의 `shared` 디렉터리에 위치
  - 애플리케이션 실행 시, 환경변수를 주입한 뒤 프로세스를 실행
  - 환경변수는 버전(release)과 분리하여 관리함으로써, 코드 롤백 시에도 서버 환경 설정은 유지하도록 함
- GitHub Secrets 관리
  - CI/CD 파이프라인에서 서버 접속 정보, 인증 키, 알림 URL 등 민감한 값들을 코드 저장소에 노출하지 않기 위해 GitHub Actions Secrets를 사용
  - Secrets에 저장된 값은 워크플로 실행 중에만 환경변수 형태로 주입되며, 로그에 그대로 출력되지 않도록 주의
  - 필수 항목들
    | 항목 | 설명 | 비고 |
    | ---------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------- |
    | `SSH_PRIVATE_KEY` | GitHub Actions 러너가 EC2에 접속하기 위한 private key | 절대 공백/줄 손실 없이 그대로 저장 |
    | \*_\*\*로컬의 `~/.ssh/_.pem`또는 private key 파일 내용 전체를 복사하여 입력 |
|`SSH_USER`                                                                  | 접속 계정                                             | 일반적으로`ubuntu`사용           |
| 서버에 실제 로그인 가능한 계정인지 확인                                      |
|`DEV_HOST`                                                                  | DEV 서버 주소(IP 또는 도메인)                         | 퍼블릭 IP 또는 도메인 사용         |
| SSH로 직접 접속 가능한 주소인지 사전 확인                                    |
|`PROD_HOST`                                                                 | PROD 서버 주소(IP 또는 도메인)                        | 퍼블릭 IP 또는 도메인 사용         |
| SSH로 직접 접속 가능한 주소인지 사전 확인                                    |
|`DISCORD_WEBHOOK_URL` | PROD 배포 성공/실패 알림용 | |
  - 저장 위치
    - GitHub 저장소 → Settings → Secrets and variables → Actions → New repository secret

### 4.1.3 CD 설정 파일

- 관리포인트를 줄이기 위해 각 애플리케이션 dev/main의 cd.yml은 한번에 관리한다

#### Backend (Spring boot)

```yaml
name: Backend CD

on:
  workflow_run:
    workflows: ["Backend CI"] # CI 워크플로 name과 정확히 일치
    types: [completed]

permissions:
  actions: read
  contents: read

# 같은 브랜치에 대한 CD가 동시에 여러 개 겹쳐서 실행되는 걸 방지
concurrency:
  group: backend-cd-${{ github.event.workflow_run.head_branch }}
  cancel-in-progress: false

jobs:
  deploy-dev:
    name: Deploy Backend to DEV (backup O / rollback X)
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'develop'
    runs-on: ubuntu-latest
    steps:
      - name: Echo - Start (DEV)
        run: |
          echo "== Backend CD (DEV) Start =="
          echo "run_id : ${{ github.event.workflow_run.id }}"
          echo "sha    : ${{ github.event.workflow_run.head_sha }}"
          echo "branch : ${{ github.event.workflow_run.head_branch }}"

      # 1. 이전 CI 워크플로우에서 생성된 Artifact 다운로드
      - name: Download artifact (backend-jar)
        uses: actions/download-artifact@v4
        with:
          name: backend-jar
          path: dist
          run-id: ${{ github.event.workflow_run.id }}

      # 2. 서버 접속에 필요한 SSH private key를 러너에 로딩
      - name: Setup SSH agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      # 3. 서버를 신뢰할 수 있는 호스트로 등록 (yes/no 방지)
      - name: Add DEV host to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "${{ secrets.DEV_HOST }}" >> ~/.ssh/known_hosts

      # 4. 러너의 dist/*.jar를 서버의 /tmp/backend.jar로 전송
      - name: Upload jar to DEV
        env:
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          JAR="$(ls -1 dist/*.jar | head -n 1)"
          echo "Uploading $JAR to DEV..."
          scp "$JAR" "${{ secrets.SSH_USER }}@${{ secrets.DEV_HOST }}:/tmp/backend-${RELEASE_ID}.jar"

      # 5. Dev 서버에 배포
      - name: Deploy on DEV (nohup + pid, no rollback)
        env:
          APP_DIR: /home/ubuntu/mine/backend
          SERVICE_NAME: mine-backend
          PORT: "8080"
          HEALTH_URL: http://localhost:8080/actuator/health
          KEEP_RELEASES: "3"
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          echo "Running remote deploy on DEV..."
          ssh "${{ secrets.SSH_USER }}@${{ secrets.DEV_HOST }}" \
            "APP_DIR='${APP_DIR}' SERVICE_NAME='${SERVICE_NAME}' PORT='${PORT}' HEALTH_URL='${HEALTH_URL}' KEEP_RELEASES='${KEEP_RELEASES}' RELEASE_ID='${RELEASE_ID}' bash -s" <<'EOSSH'
          set -euo pipefail

          echo "[DEV] start deploy"

          APP_DIR="${APP_DIR:-/home/ubuntu/mine/backend}"
          SERVICE_NAME="${SERVICE_NAME:-mine-backend}"
          PORT="${PORT:-8080}"
          HEALTH_URL="${HEALTH_URL:-http://localhost:8080/actuator/health}"
          KEEP_RELEASES="${KEEP_RELEASES:-3}"
          RELEASE_ID="${RELEASE_ID:-dev-$(date +%Y%m%d%H%M%S)}"

          RELEASES_DIR="$APP_DIR/releases"
          SHARED_DIR="$APP_DIR/shared"
          RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"
          CURRENT_LINK="$APP_DIR/current"

          ENV_FILE="$SHARED_DIR/.env"
          PID_FILE="$SHARED_DIR/${SERVICE_NAME}.pid"
          LOG_DIR="$SHARED_DIR/logs"
          LOG_FILE="$LOG_DIR/backend.log"
          LOCK_FILE="$SHARED_DIR/deploy.lock"

          mkdir -p "$RELEASES_DIR" "$SHARED_DIR" "$LOG_DIR"

          # 서버 단위 배포 락(동시 배포 방지)
          exec 9>"$LOCK_FILE"
          flock -n 9 || { echo "[DEV] another deploy is running"; exit 1; }

          if [ ! -f "$ENV_FILE" ]; then
            echo "[DEV] ERROR: env file not found: $ENV_FILE"
            echo "[DEV] (hint) create $ENV_FILE with KEY=VALUE lines"
            exit 1
          fi

          # 현재 버전 출력(백업용 확인)
          if [ -L "$CURRENT_LINK" ]; then
            echo "[DEV] current -> $(readlink -f "$CURRENT_LINK" || true)"
          else
            echo "[DEV] current not set yet"
          fi

          # 새 릴리즈 디렉터리 생성 & jar 이동
          mkdir -p "$RELEASE_DIR"
          echo "[DEV] placing new jar..."
          mv "/tmp/backend-${RELEASE_ID}.jar" "$RELEASE_DIR/backend.jar"

          # current 심링크 교체 (배포 전환 스위치)
          ln -sfn "$RELEASE_DIR" "$CURRENT_LINK"
          echo "[DEV] current switched -> $RELEASE_DIR"

          # 기존 프로세스 종료 (pid 기반)
          if [ -f "$PID_FILE" ] && kill -0 "$(cat "$PID_FILE")" 2>/dev/null; then
            echo "[DEV] stopping existing process (pid=$(cat "$PID_FILE"))"
            kill "$(cat "$PID_FILE")" || true
            sleep 2
          fi

          # 포트 점유 방지(혹시 pid가 꼬인 경우)
          if command -v lsof >/dev/null 2>&1; then
            if lsof -iTCP:"$PORT" -sTCP:LISTEN >/dev/null 2>&1; then
              echo "[DEV] WARNING: port $PORT is still in use. trying to kill listener..."
              lsof -tiTCP:"$PORT" -sTCP:LISTEN | xargs -r kill -9 || true
              sleep 1
            fi
          fi

          # env 주입 후 nohup 실행
          echo "[DEV] starting new process (nohup)..."
          set -a
          . "$ENV_FILE"
          set +a

          nohup java ${JAVA_OPTS:-} -jar "$CURRENT_LINK/backend.jar" >>"$LOG_FILE" 2>&1 &
          echo $! > "$PID_FILE"
          echo "[DEV] started pid=$(cat "$PID_FILE")"

          # 헬스체크 (DEV는 실패 시 롤백하지 않음)
          echo "[DEV] health check (no rollback)..."
          ok=0
          for i in $(seq 1 20); do
            if curl -fsS "$HEALTH_URL" >/dev/null 2>&1; then
              ok=1
              break
            fi
            sleep 2
          done

          if [ "$ok" -ne 1 ]; then
            echo "[DEV] health check failed. (no rollback) please fix and redeploy."
            exit 1
          fi

          # 오래된 릴리즈 정리
          echo "[DEV] cleanup old releases (keep=$KEEP_RELEASES)"
          ls -1dt "$RELEASES_DIR/"* 2>/dev/null | tail -n +"$((KEEP_RELEASES+1))" | xargs -r rm -rf

          echo "[DEV] deploy done"
          EOSSH

  deploy-prod:
    name: Deploy Backend to PROD (backup O / rollback O)
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'main'
    runs-on: ubuntu-latest
    environment: production # GitHub Environment 승인(수동 승인) 사용

    steps:
      - name: Echo - Start (PROD)
        run: |
          echo "== Backend CD (PROD) Start =="
          echo "run_id : ${{ github.event.workflow_run.id }}"
          echo "sha    : ${{ github.event.workflow_run.head_sha }}"
          echo "branch : ${{ github.event.workflow_run.head_branch }}"
          echo "(This job requires approval via Environment: production)"

      - name: Download artifact (backend-jar)
        uses: actions/download-artifact@v4
        with:
          name: backend-jar
          path: dist
          run-id: ${{ github.event.workflow_run.id }}

      - name: Setup SSH agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add PROD host to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "${{ secrets.PROD_HOST }}" >> ~/.ssh/known_hosts

      - name: Upload jar to PROD (unique tmp)
        env:
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          JAR="$(ls -1 dist/*.jar | head -n 1)"
          echo "Uploading $JAR to PROD..."
          scp "$JAR" "${{ secrets.SSH_USER }}@${{ secrets.PROD_HOST }}:/tmp/backend-${RELEASE_ID}.jar"

      - name: Deploy on PROD (nohup + pid + rollback)
        env:
          APP_DIR: /home/ubuntu/mine/backend
          SERVICE_NAME: mine-backend
          PORT: "8080"
          HEALTH_URL: http://localhost:8080/actuator/health
          KEEP_RELEASES: "5"
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          echo "Running remote deploy on PROD..."
          ssh "${{ secrets.SSH_USER }}@${{ secrets.PROD_HOST }}" \
            "APP_DIR='${APP_DIR}' SERVICE_NAME='${SERVICE_NAME}' PORT='${PORT}' HEALTH_URL='${HEALTH_URL}' KEEP_RELEASES='${KEEP_RELEASES}' RELEASE_ID='${RELEASE_ID}' bash -s" <<'EOSSH'
          set -euo pipefail

          echo "[PROD] start deploy"

          APP_DIR="${APP_DIR:-/home/ubuntu/mine/backend}"
          SERVICE_NAME="${SERVICE_NAME:-mine-backend}"
          PORT="${PORT:-8080}"
          HEALTH_URL="${HEALTH_URL:-http://localhost:8080/actuator/health}"
          KEEP_RELEASES="${KEEP_RELEASES:-5}"
          RELEASE_ID="${RELEASE_ID:-prod-$(date +%Y%m%d%H%M%S)}"

          RELEASES_DIR="$APP_DIR/releases"
          SHARED_DIR="$APP_DIR/shared"
          RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"
          CURRENT_LINK="$APP_DIR/current"

          ENV_FILE="$SHARED_DIR/.env"
          PID_FILE="$SHARED_DIR/${SERVICE_NAME}.pid"
          LOG_DIR="$SHARED_DIR/logs"
          LOG_FILE="$LOG_DIR/backend.log"
          LOCK_FILE="$SHARED_DIR/deploy.lock"

          mkdir -p "$RELEASES_DIR" "$SHARED_DIR" "$LOG_DIR"

          exec 9>"$LOCK_FILE"
          flock -n 9 || { echo "[PROD] another deploy is running"; exit 1; }

          if [ ! -f "$ENV_FILE" ]; then
            echo "[PROD] ERROR: env file not found: $ENV_FILE"
            exit 1
          fi

          # 롤백을 위해 이전 current 저장
          PREV=""
          if [ -L "$CURRENT_LINK" ]; then
            PREV="$(readlink -f "$CURRENT_LINK" || true)"
            echo "[PROD] prev release -> $PREV"
          else
            echo "[PROD] current not set yet"
          fi

          # 새 릴리즈 생성 & jar 배치
          mkdir -p "$RELEASE_DIR"
          echo "[PROD] placing new jar..."
          mv "/tmp/backend-${RELEASE_ID}.jar" "$RELEASE_DIR/backend.jar"

          # current 전환
          ln -sfn "$RELEASE_DIR" "$CURRENT_LINK"
          echo "[PROD] current switched -> $RELEASE_DIR"

          # 기존 프로세스 종료
          if [ -f "$PID_FILE" ] && kill -0 "$(cat "$PID_FILE")" 2>/dev/null; then
            echo "[PROD] stopping existing process (pid=$(cat "$PID_FILE"))"
            kill "$(cat "$PID_FILE")" || true
            sleep 2
          fi

          # 포트 점유 방지
          if command -v lsof >/dev/null 2>&1; then
            if lsof -iTCP:"$PORT" -sTCP:LISTEN >/dev/null 2>&1; then
              echo "[PROD] WARNING: port $PORT is still in use. trying to kill listener..."
              lsof -tiTCP:"$PORT" -sTCP:LISTEN | xargs -r kill -9 || true
              sleep 1
            fi
          fi

          # 새 프로세스 시작
          echo "[PROD] starting new process (nohup)..."
          set -a
          . "$ENV_FILE"
          set +a

          nohup java ${JAVA_OPTS:-} -jar "$CURRENT_LINK/backend.jar" >>"$LOG_FILE" 2>&1 &
          echo $! > "$PID_FILE"
          echo "[PROD] started pid=$(cat "$PID_FILE")"

          # 헬스체크 + 실패 시 롤백
          echo "[PROD] health check..."
          ok=0
          for i in $(seq 1 30); do
            if curl -fsS "$HEALTH_URL" >/dev/null 2>&1; then
              ok=1
              break
            fi
            sleep 2
          done

          if [ "$ok" -ne 1 ]; then
            echo "[PROD] health check failed -> rollback"
            if [ -n "$PREV" ] && [ -d "$PREV" ]; then
              ln -sfn "$PREV" "$CURRENT_LINK"
              echo "[PROD] current rolled back -> $PREV"

              # 롤백 후 재시작
              if [ -f "$PID_FILE" ] && kill -0 "$(cat "$PID_FILE")" 2>/dev/null; then
                kill "$(cat "$PID_FILE")" || true
                sleep 2
              fi

              set -a
              . "$ENV_FILE"
              set +a

              nohup java ${JAVA_OPTS:-} -jar "$CURRENT_LINK/backend.jar" >>"$LOG_FILE" 2>&1 &
              echo $! > "$PID_FILE"
              echo "[PROD] rolled back pid=$(cat "$PID_FILE")"
            else
              echo "[PROD] rollback failed: no previous release"
            fi
            exit 1
          fi

          echo "[PROD] cleanup old releases (keep=$KEEP_RELEASES)"
          ls -1dt "$RELEASES_DIR/"* 2>/dev/null | tail -n +"$((KEEP_RELEASES+1))" | xargs -r rm -rf

          echo "[PROD] deploy done"
          EOSSH

      - name: Discord notify
        if: always()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          STATUS: ${{ job.status }}
        run: |
          if [ -z "$DISCORD_WEBHOOK_URL" ]; then
            echo "DISCORD_WEBHOOK_URL not set. skip."
            exit 0
          fi

          if [ "$STATUS" = "success" ]; then
            MSG="✅ [PROD] Backend 배포 성공\n- branch: main\n- sha: ${{ github.event.workflow_run.head_sha }}"
          else
            MSG="❌ [PROD] Backend 배포 실패(롤백 시도)\n- branch: main\n- sha: ${{ github.event.workflow_run.head_sha }}\n- run: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          fi

          curl -sS -H "Content-Type: application/json" \
            -d "{\"content\": \"${MSG}\"}" \
            "$DISCORD_WEBHOOK_URL"
```

#### Frontend (Next.js)

```yaml
name: Frontend CD

on:
  workflow_run:
    workflows: ["Frontend CI"]
    types: [completed]

permissions:
  actions: read
  contents: read

concurrency:
  group: frontend-cd-${{ github.event.workflow_run.head_branch }}
  cancel-in-progress: false

jobs:
  deploy-dev:
    name: Deploy Frontend to DEV (backup O / rollback X)
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'develop'
    runs-on: ubuntu-latest
    steps:
      - name: Echo - Start (DEV)
        run: |
          echo "== Frontend CD (DEV) Start =="
          echo "run_id : ${{ github.event.workflow_run.id }}"
          echo "sha    : ${{ github.event.workflow_run.head_sha }}"
          echo "branch : ${{ github.event.workflow_run.head_branch }}"

      # 1. 이전 CI 워크플로우에서 생성된 Artifact 다운로드
      - name: Download artifact (frontend-build)
        uses: actions/download-artifact@v4
        with:
          name: frontend-build
          path: dist
          run-id: ${{ github.event.workflow_run.id }}

      # 2. 서버 접속에 필요한 SSH private key를 러너에 로딩
      - name: Setup SSH agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      # 3. 서버를 신뢰할 수 있는 호스트로 등록 (yes/no 방지)
      - name: Add DEV host to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "${{ secrets.DEV_HOST }}" >> ~/.ssh/known_hosts

      # 4. 서버로 빌드파일 전송
      - name: Upload build tar to DEV
        env:
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          TAR="$(ls -1 dist/*.tar.gz | head -n 1)"
          echo "Uploading $TAR to DEV..."
          scp "$TAR" "${{ secrets.SSH_USER }}@${{ secrets.DEV_HOST }}:/tmp/frontend-${RELEASE_ID}.tar.gz"

      # 5. Dev 서버에 배포
      - name: Deploy on DEV
        env:
          APP_DIR: /home/ubuntu/mine/frontend
          SERVICE_NAME: mine-frontend
          PORT: "3000"
          HEALTH_URL: http://localhost:3000/health
          KEEP_RELEASES: "3"
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          ssh "${{ secrets.SSH_USER }}@${{ secrets.DEV_HOST }}" \
            "APP_DIR='${APP_DIR}' SERVICE_NAME='${SERVICE_NAME}' PORT='${PORT}' HEALTH_URL='${HEALTH_URL}' KEEP_RELEASES='${KEEP_RELEASES}' RELEASE_ID='${RELEASE_ID}' bash -s" <<'EOSSH'
          set -euo pipefail

          echo "[DEV] start deploy (frontend)"

          APP_DIR="${APP_DIR:-/home/ubuntu/mine/frontend}"
          SERVICE_NAME="${SERVICE_NAME:-mine-frontend}"
          PORT="${PORT:-3000}"
          HEALTH_URL="${HEALTH_URL:-http://localhost:3000/health}"
          KEEP_RELEASES="${KEEP_RELEASES:-3}"
          RELEASE_ID="${RELEASE_ID:-dev-$(date +%Y%m%d%H%M%S)}"

          RELEASES_DIR="$APP_DIR/releases"
          SHARED_DIR="$APP_DIR/shared"
          RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"
          CURRENT_LINK="$APP_DIR/current"

          ENV_FILE="$SHARED_DIR/.env"
          LOG_DIR="$SHARED_DIR/logs"
          LOCK_FILE="$SHARED_DIR/deploy.lock"

          mkdir -p "$RELEASES_DIR" "$SHARED_DIR" "$LOG_DIR"

          exec 9>"$LOCK_FILE"
          flock -n 9 || { echo "[DEV] another deploy is running"; exit 1; }

          if [ ! -f "$ENV_FILE" ]; then
            echo "[DEV] ERROR: env file not found: $ENV_FILE"
            echo "[DEV] (hint) create $ENV_FILE with KEY=VALUE lines (NEXT_PUBLIC_* etc.)"
            exit 1
          fi

          # 새 릴리즈 생성 + 압축 해제
          mkdir -p "$RELEASE_DIR"
          echo "[DEV] extracting build..."
          tar -xzf "/tmp/frontend-${RELEASE_ID}.tar.gz" -C "$RELEASE_DIR"
          rm -f "/tmp/frontend-${RELEASE_ID}.tar.gz"

          # current 심링크 전환
          ln -sfn "$RELEASE_DIR" "$CURRENT_LINK"
          echo "[DEV] current switched -> $RELEASE_DIR"

          # env 주입
          set -a
          . "$ENV_FILE"
          set +a

          # pm2가 없으면 설치 필요(서버 1회)
          if ! command -v pm2 >/dev/null 2>&1; then
            echo "[DEV] ERROR: pm2 not found. install once: npm i -g pm2"
            exit 1
          fi

          # Next 실행: "pnpm start" 기준
          # (RELEASE_DIR 안에 package.json, pnpm-lock.yaml, .next 등이 들어있다는 전제)
          cd "$CURRENT_LINK"

          # pnpm이 없으면 설치 필요(서버 1회)
          if ! command -v pnpm >/dev/null 2>&1; then
            echo "[DEV] ERROR: pnpm not found. install once: npm i -g pnpm"
            exit 1
          fi

          # 의존성 설치(필요 시). 빌드 산출물에 node_modules가 없다는 전제.
          # MVP 단계에서는 --frozen-lockfile로 재현성 확보 권장.
          echo "[DEV] pnpm install (prod deps)..."
          pnpm install --frozen-lockfile --prod

          echo "[DEV] start/restart pm2..."
          # 이미 있으면 reload/restart, 없으면 start
          if pm2 describe "$SERVICE_NAME" >/dev/null 2>&1; then
            PORT="$PORT" pm2 restart "$SERVICE_NAME" --update-env
          else
            PORT="$PORT" pm2 start pnpm --name "$SERVICE_NAME" -- start
          fi
          pm2 save

          echo "[DEV] health check (no rollback)..."
          ok=0
          for i in $(seq 1 20); do
            if curl -fsS "$HEALTH_URL" >/dev/null 2>&1; then
              ok=1
              break
            fi
            sleep 2
          done

          if [ "$ok" -ne 1 ]; then
            echo "[DEV] health check failed. (no rollback) please fix and redeploy."
            exit 1
          fi

          echo "[DEV] cleanup old releases (keep=$KEEP_RELEASES)"
          ls -1dt "$RELEASES_DIR/"* 2>/dev/null | tail -n +"$((KEEP_RELEASES+1))" | xargs -r rm -rf

          echo "[DEV] deploy done"
          EOSSH

  deploy-prod:
    name: Deploy Frontend to PROD (backup O / rollback O)
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'main'
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Echo - Start (PROD)
        run: |
          echo "== Frontend CD (PROD) Start =="
          echo "run_id : ${{ github.event.workflow_run.id }}"
          echo "sha    : ${{ github.event.workflow_run.head_sha }}"
          echo "branch : ${{ github.event.workflow_run.head_branch }}"
          echo "(This job requires approval via Environment: production)"

      - name: Download artifact (frontend-build)
        uses: actions/download-artifact@v4
        with:
          name: frontend-build
          path: dist
          run-id: ${{ github.event.workflow_run.id }}

      - name: Setup SSH agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add PROD host to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "${{ secrets.PROD_HOST }}" >> ~/.ssh/known_hosts

      - name: Upload build tar to PROD
        env:
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          TAR="$(ls -1 dist/*.tar.gz | head -n 1)"
          echo "Uploading $TAR to PROD..."
          scp "$TAR" "${{ secrets.SSH_USER }}@${{ secrets.PROD_HOST }}:/tmp/frontend-${RELEASE_ID}.tar.gz"

      - name: Deploy on PROD (pm2 + rollback)
        env:
          APP_DIR: /home/ubuntu/mine/frontend
          SERVICE_NAME: mine-frontend
          PORT: "3000"
          HEALTH_URL: http://localhost:3000/health
          KEEP_RELEASES: "5"
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          ssh "${{ secrets.SSH_USER }}@${{ secrets.PROD_HOST }}" \
            "APP_DIR='${APP_DIR}' SERVICE_NAME='${SERVICE_NAME}' PORT='${PORT}' HEALTH_URL='${HEALTH_URL}' KEEP_RELEASES='${KEEP_RELEASES}' RELEASE_ID='${RELEASE_ID}' bash -s" <<'EOSSH'
          set -euo pipefail

          echo "[PROD] start deploy (frontend)"

          APP_DIR="${APP_DIR:-/home/ubuntu/mine/frontend}"
          SERVICE_NAME="${SERVICE_NAME:-mine-frontend}"
          PORT="${PORT:-3000}"
          HEALTH_URL="${HEALTH_URL:-http://localhost:3000/health}"
          KEEP_RELEASES="${KEEP_RELEASES:-5}"
          RELEASE_ID="${RELEASE_ID:-prod-$(date +%Y%m%d%H%M%S)}"

          RELEASES_DIR="$APP_DIR/releases"
          SHARED_DIR="$APP_DIR/shared"
          RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"
          CURRENT_LINK="$APP_DIR/current"

          ENV_FILE="$SHARED_DIR/.env"
          LOG_DIR="$SHARED_DIR/logs"
          LOCK_FILE="$SHARED_DIR/deploy.lock"

          mkdir -p "$RELEASES_DIR" "$SHARED_DIR" "$LOG_DIR"

          exec 9>"$LOCK_FILE"
          flock -n 9 || { echo "[PROD] another deploy is running"; exit 1; }

          if [ ! -f "$ENV_FILE" ]; then
            echo "[PROD] ERROR: env file not found: $ENV_FILE"
            exit 1
          fi

          # 롤백을 위해 이전 current 저장
          PREV=""
          if [ -L "$CURRENT_LINK" ]; then
            PREV="$(readlink -f "$CURRENT_LINK" || true)"
            echo "[PROD] prev release -> $PREV"
          else
            echo "[PROD] current not set yet"
          fi

          mkdir -p "$RELEASE_DIR"
          echo "[PROD] extracting build..."
          tar -xzf "/tmp/frontend-${RELEASE_ID}.tar.gz" -C "$RELEASE_DIR"
          rm -f "/tmp/frontend-${RELEASE_ID}.tar.gz"

          ln -sfn "$RELEASE_DIR" "$CURRENT_LINK"
          echo "[PROD] current switched -> $RELEASE_DIR"

          set -a
          . "$ENV_FILE"
          set +a

          if ! command -v pm2 >/dev/null 2>&1; then
            echo "[PROD] ERROR: pm2 not found. install once: npm i -g pm2"
            exit 1
          fi
          if ! command -v pnpm >/dev/null 2>&1; then
            echo "[PROD] ERROR: pnpm not found. install once: npm i -g pnpm"
            exit 1
          fi

          cd "$CURRENT_LINK"
          echo "[PROD] pnpm install (prod deps)..."
          pnpm install --frozen-lockfile --prod

          echo "[PROD] start/restart pm2..."
          if pm2 describe "$SERVICE_NAME" >/dev/null 2>&1; then
            PORT="$PORT" pm2 restart "$SERVICE_NAME" --update-env
          else
            PORT="$PORT" pm2 start pnpm --name "$SERVICE_NAME" -- start
          fi
          pm2 save

          echo "[PROD] health check..."
          ok=0
          for i in $(seq 1 30); do
            if curl -fsS "$HEALTH_URL" >/dev/null 2>&1; then
              ok=1
              break
            fi
            sleep 2
          done

          if [ "$ok" -ne 1 ]; then
            echo "[PROD] health check failed -> rollback"
            if [ -n "$PREV" ] && [ -d "$PREV" ]; then
              ln -sfn "$PREV" "$CURRENT_LINK"
              echo "[PROD] current rolled back -> $PREV"

              cd "$CURRENT_LINK"
              set -a
              . "$ENV_FILE"
              set +a

              if pm2 describe "$SERVICE_NAME" >/dev/null 2>&1; then
                PORT="$PORT" pm2 restart "$SERVICE_NAME" --update-env
              else
                PORT="$PORT" pm2 start pnpm --name "$SERVICE_NAME" -- start
              fi
              pm2 save
            else
              echo "[PROD] rollback failed: no previous release"
            fi
            exit 1
          fi

          echo "[PROD] cleanup old releases (keep=$KEEP_RELEASES)"
          ls -1dt "$RELEASES_DIR/"* 2>/dev/null | tail -n +"$((KEEP_RELEASES+1))" | xargs -r rm -rf

          echo "[PROD] deploy done"
          EOSSH

      - name: Discord notify (PROD)
        if: always()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          STATUS: ${{ job.status }}
        run: |
          if [ -z "$DISCORD_WEBHOOK_URL" ]; then
            echo "DISCORD_WEBHOOK_URL not set. skip."
            exit 0
          fi

          if [ "$STATUS" = "success" ]; then
            MSG="✅ [PROD] Frontend 배포 성공\n- branch: main\n- sha: ${{ github.event.workflow_run.head_sha }}"
          else
            MSG="❌ [PROD] Frontend 배포 실패(롤백 시도)\n- branch: main\n- sha: ${{ github.event.workflow_run.head_sha }}\n- run: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          fi

          curl -sS -H "Content-Type: application/json" \
            -d "{\"content\": \"${MSG}\"}" \
            "$DISCORD_WEBHOOK_URL"
```

#### AI (Fast API)

```yaml
name: AI CD (FastAPI)

on:
  workflow_run:
    workflows: ["AI CI"]
    types: [completed]

permissions:
  actions: read
  contents: read

concurrency:
  group: ai-cd-${{ github.event.workflow_run.head_branch }}
  cancel-in-progress: false

jobs:
  deploy-dev:
    name: Deploy AI to DEV (backup O / rollback X)
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'develop'
    runs-on: ubuntu-latest
    steps:
      - name: Echo - Start (DEV)
        run: |
          echo "== AI CD (DEV) Start =="
          echo "run_id : ${{ github.event.workflow_run.id }}"
          echo "sha    : ${{ github.event.workflow_run.head_sha }}"
          echo "branch : ${{ github.event.workflow_run.head_branch }}"

      - name: Download artifact (ai-build)
        uses: actions/download-artifact@v4
        with:
          name: ai-build
          path: dist
          run-id: ${{ github.event.workflow_run.id }}

      - name: Setup SSH agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add DEV host to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "${{ secrets.DEV_HOST }}" >> ~/.ssh/known_hosts

      - name: Upload build tar to DEV (unique tmp)
        env:
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          TAR="$(ls -1 dist/*.tar.gz | head -n 1)"
          echo "Uploading $TAR to DEV..."
          scp "$TAR" "${{ secrets.SSH_USER }}@${{ secrets.DEV_HOST }}:/tmp/ai-${RELEASE_ID}.tar.gz"

      - name: Deploy on DEV (pm2 + uvicorn, no rollback)
        env:
          APP_DIR: /home/ubuntu/mine/ai
          SERVICE_NAME: mine-ai
          PORT: "8000"
          HEALTH_URL: http://localhost:8000/health
          KEEP_RELEASES: "3"
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}

          # 엔트리포인트 수정 가능: 예) main:app, app.main:app 등
          UVICORN_APP: "app.main:app"
          UVICORN_WORKERS: "1"
        run: |
          ssh "${{ secrets.SSH_USER }}@${{ secrets.DEV_HOST }}" \
            "APP_DIR='${APP_DIR}' SERVICE_NAME='${SERVICE_NAME}' PORT='${PORT}' HEALTH_URL='${HEALTH_URL}' KEEP_RELEASES='${KEEP_RELEASES}' RELEASE_ID='${RELEASE_ID}' UVICORN_APP='${UVICORN_APP}' UVICORN_WORKERS='${UVICORN_WORKERS}' bash -s" <<'EOSSH'
          set -euo pipefail

          echo "[DEV] start deploy (AI)"

          APP_DIR="${APP_DIR:-/home/ubuntu/mine/ai}"
          SERVICE_NAME="${SERVICE_NAME:-mine-ai}"
          PORT="${PORT:-8000}"
          HEALTH_URL="${HEALTH_URL:-http://localhost:8000/health}"
          KEEP_RELEASES="${KEEP_RELEASES:-3}"
          RELEASE_ID="${RELEASE_ID:-dev-$(date +%Y%m%d%H%M%S)}"
          UVICORN_APP="${UVICORN_APP:-app.main:app}"
          UVICORN_WORKERS="${UVICORN_WORKERS:-1}"

          RELEASES_DIR="$APP_DIR/releases"
          SHARED_DIR="$APP_DIR/shared"
          RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"
          CURRENT_LINK="$APP_DIR/current"

          ENV_FILE="$SHARED_DIR/.env"
          LOCK_FILE="$SHARED_DIR/deploy.lock"
          LOG_DIR="$SHARED_DIR/logs"
          VENV_DIR="$SHARED_DIR/venv"    # shared venv 고정(단순)
          CACHE_DIR="$SHARED_DIR/cache"  # 모델/캐시

          mkdir -p "$RELEASES_DIR" "$SHARED_DIR" "$LOG_DIR" "$CACHE_DIR"

          exec 9>"$LOCK_FILE"
          flock -n 9 || { echo "[DEV] another deploy is running"; exit 1; }

          if [ ! -f "$ENV_FILE" ]; then
            echo "[DEV] ERROR: env file not found: $ENV_FILE"
            exit 1
          fi

          # 새 릴리즈 생성 + 압축 해제
          mkdir -p "$RELEASE_DIR"
          echo "[DEV] extracting build..."
          tar -xzf "/tmp/ai-${RELEASE_ID}.tar.gz" -C "$RELEASE_DIR"
          rm -f "/tmp/ai-${RELEASE_ID}.tar.gz"

          # current 전환
          ln -sfn "$RELEASE_DIR" "$CURRENT_LINK"
          echo "[DEV] current switched -> $RELEASE_DIR"

          # env 주입 + 캐시 경로
          set -a
          . "$ENV_FILE"
          set +a
          export HF_HOME="$CACHE_DIR"
          export TRANSFORMERS_CACHE="$CACHE_DIR"

          # pm2 필수
          if ! command -v pm2 >/dev/null 2>&1; then
            echo "[DEV] ERROR: pm2 not found. install once: npm i -g pm2"
            exit 1
          fi

          # python/venv 준비(서버 1회)
          if ! command -v python3 >/dev/null 2>&1; then
            echo "[DEV] ERROR: python3 not found on server"
            exit 1
          fi

          if [ ! -d "$VENV_DIR" ]; then
            echo "[DEV] creating venv (one-time) -> $VENV_DIR"
            python3 -m venv "$VENV_DIR"
          fi

          # requirements 기반 의존성 설치/업데이트
          # (artifact 안에 requirements.txt가 있다고 가정)
          if [ -f "$CURRENT_LINK/requirements.txt" ]; then
            echo "[DEV] installing requirements..."
            "$VENV_DIR/bin/pip" install -U pip wheel setuptools
            "$VENV_DIR/bin/pip" install -r "$CURRENT_LINK/requirements.txt"
          else
            echo "[DEV] WARNING: requirements.txt not found. skipping pip install."
          fi

          # 실행 커맨드(venv uvicorn 사용)
          CMD="$VENV_DIR/bin/uvicorn $UVICORN_APP --host 0.0.0.0 --port $PORT --workers $UVICORN_WORKERS"
          echo "[DEV] start/restart pm2: $SERVICE_NAME"
          if pm2 describe "$SERVICE_NAME" >/dev/null 2>&1; then
            pm2 restart "$SERVICE_NAME" --update-env
          else
            pm2 start bash --name "$SERVICE_NAME" -- -lc "$CMD"
          fi
          pm2 save

          # 헬스체크(DEV: 롤백 없음)
          echo "[DEV] health check (no rollback)..."
          ok=0
          for i in $(seq 1 30); do
            if curl -fsS "$HEALTH_URL" >/dev/null 2>&1; then
              ok=1
              break
            fi
            sleep 2
          done

          if [ "$ok" -ne 1 ]; then
            echo "[DEV] health check failed. (no rollback) please fix and redeploy."
            exit 1
          fi

          echo "[DEV] cleanup old releases (keep=$KEEP_RELEASES)"
          ls -1dt "$RELEASES_DIR/"* 2>/dev/null | tail -n +"$((KEEP_RELEASES+1))" | xargs -r rm -rf

          echo "[DEV] deploy done"
          EOSSH

  deploy-prod:
    name: Deploy AI to PROD (backup O / rollback O)
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == 'main'
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Echo - Start (PROD)
        run: |
          echo "== AI CD (PROD) Start =="
          echo "run_id : ${{ github.event.workflow_run.id }}"
          echo "sha    : ${{ github.event.workflow_run.head_sha }}"
          echo "branch : ${{ github.event.workflow_run.head_branch }}"
          echo "(This job requires approval via Environment: production)"

      - name: Download artifact (ai-build)
        uses: actions/download-artifact@v4
        with:
          name: ai-build
          path: dist
          run-id: ${{ github.event.workflow_run.id }}

      - name: Setup SSH agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add PROD host to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "${{ secrets.PROD_HOST }}" >> ~/.ssh/known_hosts

      - name: Upload build tar to PROD (unique tmp)
        env:
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
        run: |
          TAR="$(ls -1 dist/*.tar.gz | head -n 1)"
          echo "Uploading $TAR to PROD..."
          scp "$TAR" "${{ secrets.SSH_USER }}@${{ secrets.PROD_HOST }}:/tmp/ai-${RELEASE_ID}.tar.gz"

      - name: Deploy on PROD (pm2 + rollback)
        env:
          APP_DIR: /home/ubuntu/mine/ai
          SERVICE_NAME: mine-ai
          PORT: "8000"
          HEALTH_URL: http://localhost:8000/health
          KEEP_RELEASES: "5"
          RELEASE_ID: ${{ github.event.workflow_run.head_sha }}
          UVICORN_APP: "app.main:app"
          UVICORN_WORKERS: "1"
        run: |
          ssh "${{ secrets.SSH_USER }}@${{ secrets.PROD_HOST }}" \
            "APP_DIR='${APP_DIR}' SERVICE_NAME='${SERVICE_NAME}' PORT='${PORT}' HEALTH_URL='${HEALTH_URL}' KEEP_RELEASES='${KEEP_RELEASES}' RELEASE_ID='${RELEASE_ID}' UVICORN_APP='${UVICORN_APP}' UVICORN_WORKERS='${UVICORN_WORKERS}' bash -s" <<'EOSSH'
          set -euo pipefail

          echo "[PROD] start deploy (AI)"

          APP_DIR="${APP_DIR:-/home/ubuntu/mine/ai}"
          SERVICE_NAME="${SERVICE_NAME:-mine-ai}"
          PORT="${PORT:-8000}"
          HEALTH_URL="${HEALTH_URL:-http://localhost:8000/health}"
          KEEP_RELEASES="${KEEP_RELEASES:-5}"
          RELEASE_ID="${RELEASE_ID:-prod-$(date +%Y%m%d%H%M%S)}"
          UVICORN_APP="${UVICORN_APP:-app.main:app}"
          UVICORN_WORKERS="${UVICORN_WORKERS:-1}"

          RELEASES_DIR="$APP_DIR/releases"
          SHARED_DIR="$APP_DIR/shared"
          RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"
          CURRENT_LINK="$APP_DIR/current"

          ENV_FILE="$SHARED_DIR/.env"
          LOCK_FILE="$SHARED_DIR/deploy.lock"
          LOG_DIR="$SHARED_DIR/logs"
          VENV_DIR="$SHARED_DIR/venv"
          CACHE_DIR="$SHARED_DIR/cache"

          mkdir -p "$RELEASES_DIR" "$SHARED_DIR" "$LOG_DIR" "$CACHE_DIR"

          exec 9>"$LOCK_FILE"
          flock -n 9 || { echo "[PROD] another deploy is running"; exit 1; }

          if [ ! -f "$ENV_FILE" ]; then
            echo "[PROD] ERROR: env file not found: $ENV_FILE"
            exit 1
          fi

          # 롤백용 PREV 저장
          PREV=""
          if [ -L "$CURRENT_LINK" ]; then
            PREV="$(readlink -f "$CURRENT_LINK" || true)"
            echo "[PROD] prev release -> $PREV"
          else
            echo "[PROD] current not set yet"
          fi

          # 새 릴리즈 배치
          mkdir -p "$RELEASE_DIR"
          echo "[PROD] extracting build..."
          tar -xzf "/tmp/ai-${RELEASE_ID}.tar.gz" -C "$RELEASE_DIR"
          rm -f "/tmp/ai-${RELEASE_ID}.tar.gz"

          ln -sfn "$RELEASE_DIR" "$CURRENT_LINK"
          echo "[PROD] current switched -> $RELEASE_DIR"

          set -a
          . "$ENV_FILE"
          set +a
          export HF_HOME="$CACHE_DIR"
          export TRANSFORMERS_CACHE="$CACHE_DIR"

          if ! command -v pm2 >/dev/null 2>&1; then
            echo "[PROD] ERROR: pm2 not found. install once: npm i -g pm2"
            exit 1
          fi
          if ! command -v python3 >/dev/null 2>&1; then
            echo "[PROD] ERROR: python3 not found on server"
            exit 1
          fi

          if [ ! -d "$VENV_DIR" ]; then
            echo "[PROD] creating venv (one-time) -> $VENV_DIR"
            python3 -m venv "$VENV_DIR"
          fi

          if [ -f "$CURRENT_LINK/requirements.txt" ]; then
            echo "[PROD] installing requirements..."
            "$VENV_DIR/bin/pip" install -U pip wheel setuptools
            "$VENV_DIR/bin/pip" install -r "$CURRENT_LINK/requirements.txt"
          else
            echo "[PROD] WARNING: requirements.txt not found. skipping pip install."
          fi

          CMD="$VENV_DIR/bin/uvicorn $UVICORN_APP --host 0.0.0.0 --port $PORT --workers $UVICORN_WORKERS"
          echo "[PROD] start/restart pm2: $SERVICE_NAME"
          if pm2 describe "$SERVICE_NAME" >/dev/null 2>&1; then
            pm2 restart "$SERVICE_NAME" --update-env
          else
            pm2 start bash --name "$SERVICE_NAME" -- -lc "$CMD"
          fi
          pm2 save

          # 헬스체크(모델 로딩 고려해 더 넉넉하게)
          echo "[PROD] health check..."
          ok=0
          for i in $(seq 1 60); do
            if curl -fsS "$HEALTH_URL" >/dev/null 2>&1; then
              ok=1
              break
            fi
            sleep 2
          done

          if [ "$ok" -ne 1 ]; then
            echo "[PROD] health check failed -> rollback"
            if [ -n "$PREV" ] && [ -d "$PREV" ]; then
              ln -sfn "$PREV" "$CURRENT_LINK"
              echo "[PROD] current rolled back -> $PREV"

              cd "$CURRENT_LINK"
              set -a
              . "$ENV_FILE"
              set +a
              export HF_HOME="$CACHE_DIR"
              export TRANSFORMERS_CACHE="$CACHE_DIR"

              if pm2 describe "$SERVICE_NAME" >/dev/null 2>&1; then
                pm2 restart "$SERVICE_NAME" --update-env
              else
                pm2 start bash --name "$SERVICE_NAME" -- -lc "$CMD"
              fi
              pm2 save
            else
              echo "[PROD] rollback failed: no previous release"
            fi
            exit 1
          fi

          echo "[PROD] cleanup old releases (keep=$KEEP_RELEASES)"
          ls -1dt "$RELEASES_DIR/"* 2>/dev/null | tail -n +"$((KEEP_RELEASES+1))" | xargs -r rm -rf

          echo "[PROD] deploy done"
          EOSSH

      - name: Discord notify (PROD)
        if: always()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          STATUS: ${{ job.status }}
        run: |
          if [ -z "$DISCORD_WEBHOOK_URL" ]; then
            echo "DISCORD_WEBHOOK_URL not set. skip."
            exit 0
          fi

          if [ "$STATUS" = "success" ]; then
            MSG="✅ [PROD] AI 배포 성공\n- branch: main\n- sha: ${{ github.event.workflow_run.head_sha }}"
          else
            MSG="❌ [PROD] AI 배포 실패(롤백 시도)\n- branch: main\n- sha: ${{ github.event.workflow_run.head_sha }}\n- run: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          fi

          curl -sS -H "Content-Type: application/json" \
            -d "{\"content\": \"${MSG}\"}" \
            "$DISCORD_WEBHOOK_URL"
```

# 5. 결론 및 추가 논의 사항

## 5.1 CD 전략 결정 요약

| 구분      | 결정 사항                                  | 선택 이유                                                                      | 현재 한계                                   |
| --------- | ------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------- |
| CD 도구   | **GitHub Actions**                         | 이미 CI로 사용 중인 도구 → 추가 학습 비용 없음단일 인스턴스에 가장 단순한 구조 | 배포 로직을 스크립트로 직접 관리해야 함     |
| 배포 대상 | **FE / BE / AI 개별 CD**                   | 레포가 분리되어 있어 변경된 애플리케이션만 배포 가능                           | 애플리케이션 수 증가 시 CD 관리 포인트 증가 |
| 배포 방식 | **중단 배포**                              | 사용자 트래픽·실시간성 요구 낮음운영 단순성과 안정성 우선                      | 배포 중 일시적 서비스 중단                  |
| DEV 정책  | **자동 배포 / 롤백 없음**                  | 빠른 검증과 오류 인지를 우선                                                   | 실패 시 수동 재배포 필요                    |
| PROD 정책 | **수동 승인 + 헬스체크 실패 시 자동 롤백** | 단일 인스턴스에서 사용자 장애 최소화                                           | 코드 롤백 중심                              |
| 버전 관리 | **releases + current 심볼릭 링크**         | 파일 복사 없이 빠른 전환 및 롤백 가능                                          | 릴리즈 관리 스크립트 의존                   |

## 5.2 추가 논의 사항 (향후 개선 방향)

1. 단일 인스턴스 구조
   - 현재 운영 환경은 EC2 인스턴스 1대로 구성되어 있어, 배포 중 문제가 생기거나 인스턴스 장애가 발생하면 서비스 전체가 중단된다.
   - MVP 단계에서는 비용과 관리 부담을 줄이기 위한 선택이었지만, 안정성 측면에서는 한계가 있다.
   - 향후 개선 방향 : 서비스가 트래픽이 늘어 안정성이 요구되면 인스턴스를 늘리고 로드밸런서 도입을 검토하여 장애에 대비할 수 있는 구조로 확장할 계획이다.
2. 서비스 중단 상황 발생
   - 현재는 단일 인스턴스 환경에서 중단 배포 방식을 사용하고 있어, 배포 시 애플리케이션 재시작 과정에서 일시적인 서비스 중단이 발생한다.
   - MVP 단계에서는 사용자 트래픽과 실시간성이 높지 않아 허용 가능한 수준이라고 판단했으나, 이후 사용자 수가 늘어나면 불편으로 이어질 수 있다.
   - 향후 개선 방향 : Docker 기반 배포와 다중 인스턴스 구조를 도입해, 배포 중에도 서비스가 유지되는 방식(무중단 배포)을 검토할 예정이다.
3. 모니터링 도구 부재
   - 현재는 로그와 배포 결과를 수동으로 확인하는 방식으로 운영되고 있어, 장애를 사전에 감지하기 어렵다.
   - 문제 발생 시 원인 파악에 시간이 소요될 수 있다.
   - 향후 개선 방향 : CloudWatch나 Prometheus, Grafana 같은 모니터링 도구를 도입해 서비스 상태를 한눈에 확인할 수 있도록 개선할 예정이다.
