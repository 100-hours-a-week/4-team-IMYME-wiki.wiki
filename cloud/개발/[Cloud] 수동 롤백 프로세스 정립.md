# 1. 롤백 기준 정의

- 본 문서는 서비스 장애 발생 시 수동 롤백 여부를 판단하기 위한 기준을 정의한다.
- MINE 서비스는 사용자 체감 장애를 최소화하기 위해 빠른 롤백 판단 기준을 명확히 하는 것을 목표로 한다.

## 1.1 롤백 판단 원칙

1. 롤백 여부는 서버 내부 오류 자체가 아닌, 해당 오류로 인해 사용자 핵심 기능에 실제 영향이 발생했는지 여부를 기준으로 판단한다.
   - 서버 로그 및 리소스 경고는 롤백 여부를 판단하기 위한 보조 지표로 활용한다.
2. 장애 발생 시 “원인 분석을 기다리기보다”, 서비스 정상화가 가능한 가장 빠른 수단으로서 롤백을 우선 고려한다.

3. 롤백은 배포 직후 발생한 장애를 주요 대상으로 한다.

## 1.2 롤백 트리거 (즉시 롤백 검토 조건)

다음 조건 중 하나라도 충족할 경우, 즉시 롤백을 검토한다.<br>
아래 기준은 운영자가 추가 해석 없이 판단할 수 있도록 최소한의 정량 기준을 포함한다.

본 항목에서 정의하는 주요 페이지 및 핵심 API는<br>
사용자가 서비스 진입 또는 핵심 기능 이용 초기에 직접 오류를 인지할 수 있으며,<br>
오류 발생 시 서비스 이용 지속이 어렵다고 판단되는 요소를 기준으로 선정했다.

### ① 주요 페이지 렌더링 실패

- 롤백 기준

  - 메인·로그인·레벨업 모드 시작 페이지 중 하나라도

    - 연속 5회 접속 실패, 또는
    - 1분 이상 정상 렌더링되지 않는 경우

### ② 핵심 API 요청 5xx 오류 지속 발생

- 롤백 기준

  - 로그인, 마이페이지 리스트 등 아래 정의된 핵심 API 중 하나라도
    - 동일 요청을 5회 이상 연속 시도했을 때 모두 5xx 오류가 발생하거나
    - 1분 이내에 반복 요청 시 정상 응답을 확인할 수 없는 경우

- 핵심 API 정의
  - 로그인
  - 메인페이지 진입 후 정보 조회
  - 마이페이지에서 개인이 학습한 목록 조회
  - 레벨업모드 진입시 카테고리, 키워드 조회

### ③ AI 서버 응답 실패 또는 피드백 처리 불가

- 롤백 기준
  - 레벨업 모드에서 AI 피드백 요청이
    - 연속 3회 이상 실패하거나
    - 요청은 성공하나 응답 지연이 2분 이상 지속되는 경우

### ④ 헬스체크 엔드포인트 실패

- 롤백 기준
  - 배포 이후 헬스체크 엔드포인트가
    - 연속 5회 이상 실패하거나
    - 1분 이상 정상 응답하지 않는 경우

## 1.3 장애 등급 분류

본 항목은 1.2 롤백 트리거 가 충족된 이후,
해당 장애의 영향 범위와 긴급도에 따라 대응 수준을 구분하기 위한 기준이다.

장애 등급은 롤백 여부를 자동으로 결정하기 위한 것이 아니라,
롤백을 즉시 수행할지, 관찰 후 판단할지, 또는 롤백 없이 조치할지를 구분하기 위해 사용한다.

### P1 – 즉시 롤백 대상

다음 조건에 해당하는 경우, 추가 분석 없이 즉시 롤백을 수행한다.

- 주요 페이지(메인, 로그인, 레벨업 모드 시작) 중 하나라도 정상 접근이 불가한 경우
- 핵심 API 요청이 반복적으로 실패하여 사용자가 서비스 이용을 지속할 수 없는 상태
- AI 피드백 기능이 전면 불가하여 학습 흐름이 중단된 경우
- 배포 이후 헬스체크 실패로 서비스 정상 동작 여부를 확인할 수 없는 경우

> P1 장애는 서비스의 핵심 사용자 흐름이 즉각적으로 중단되는 상황으로, 원인 분석보다 서비스 정상화가 최우선이다.

### P2 – 관찰 후 롤백 판단

다음 조건에 해당하는 경우, 단기 관찰 후 롤백 여부를 판단한다.

- AI 피드백 응답이 지연되었으나, 재시도 시 정상 처리되는 경우
- 특정 기능에서만 오류가 발생하며, 사용자가 우회 가능한 상태

> P2 장애는 즉각적인 전체 서비스 중단은 아니지만, 지속될 경우 사용자 경험에 영향을 줄 수 있는 상태로 판단한다.

### P3 – 롤백 미수행

다음 조건에 해당하는 경우, 롤백 없이 원인 기록 및 후속 조치만 수행한다.

- 서버 로그 또는 내부 처리 과정에서 오류가 발생했으나 사용자 영향이 없는 경우
- 일시적인 성능 저하가 발생했으나 서비스 이용에는 큰 지장이 없는 경우

> P3 장애는 서비스 안정성 관점에서 추적 및 개선 대상이지만, 롤백을 수행할 정도의 영향은 없는 상태로 본다.

## 1.4 롤백 트리거 ↔ 장애 등급 매핑

| 롤백 트리거 항목                         | 기본 장애 등급 | 대응 원칙                               |
| ---------------------------------------- | -------------- | --------------------------------------- |
| 주요 페이지 렌더링 실패                  | P1             | 즉시 롤백                               |
| 핵심 API 요청 5xx 오류 지속 발생         | P1             | 즉시 롤백                               |
| AI 서버 응답 실패 또는 피드백 처리 불가  | P1 / P2        | 전면 불가 시 P1, 지연·간헐적 실패 시 P2 |
| 헬스체크 엔드포인트 실패                 | P1             | 즉시 롤백                               |
| 내부 로그 오류만 존재 (사용자 영향 없음) | P3             | 롤백 미수행                             |

# 2. 수동 롤백 Runbook

## 2.1 수동 롤백 공통 개요

### 2.1.1 적용 대상 및 목적

- 배포 직후 장애(P1/P2) 발생 시 수동 롤백을 통해 빠르게 서비스 상태를 복구하는 것을 목표로 한다.
- 롤백은 원인 분석보다 서비스 정상화를 우선하는 대응 절차이다.

### 2.1.2 공통 배포/롤백 구조

모든 애플리케이션(FE,BEAI)은 아래 구조를 따른다.

```
<app>/
 ├─ releases/
 │   ├─ <release_id_1>/
 │   ├─ <release_id_2>/
 │   └─ <release_id_3>/
 ├─ current -> releases/<release_id>
 └─ shared/
     ├─ .env
     ├─ logs/
     └─ *.pid (애플리케이션별)

```

- `releases/<release_id>` : 배포 시점의 실행 단위(불변)
- `current` : 현재 서비스 중인 릴리즈를 가리키는 심볼릭 링크
- `shared/`: 릴리즈 간 공유 자원(env, log, pid)

### 2.1.3 롤백 기본 원칙 (공통)

- 롤백은 current 심볼릭 링크 변경을 통해 수행한다.
- 롤백 대상은 기본적으로 직전 릴리즈이며, 필요 시 특정 릴리즈 ID로 지정할 수 있다.
- 롤백 절차는 다음 순서를 따른다.
  ```
  ① 현재 프로세스 종료
  ② current → 이전 릴리즈로 변경
  ③ 애플리케이션 재기동
  ④ 헬스체크 및 스모크 테스트
  ```

### 2.1.4 공통 설치 위치 및 실행 방식

- 모든 롤백 스크립트는 아래 디렉토리에 위치한다.
  ```
  /home/ubuntu/mine/rollback/
   ├─ rollback_backend.sh
   ├─ rollback_frontend.sh
   └─ rollback_ai.sh
  ```
- 공통 실행 방식
  ```
  cd /home/ubuntu/mine/rollback
  ./rollback_<app>.sh
  ```
- 공통 옵션 설명
  | 옵션 | 설명 |
  | ------------------- | -------------------- |
  | `--to <release_id>` | 특정 릴리즈로 롤백 |
  | `--base-url <url>` | Nginx 경유 스모크 테스트 수행 |
  | `--note "<메모>"` | (추후) 릴리즈 히스토리에 남길 메모 |

## 2.2 Backend 수동 롤백 Runbook

> Backend(Spring Boot) 애플리케이션에 대한 수동 롤백 절차

### 2.2.1 Backend 특이사항

- 프로세스 관리: backend.pid 기반

- 실행 파일: backend.jar

### 2.2.2 `rollback_backend.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

#############################################
# 경로/파일 설정 (스크립트 실행 중에만 유효)
#############################################
SCRIPT_DIR="/home/ubuntu/mine/rollback"
APP_DIR="/home/ubuntu/mine/backend"
RELEASES_DIR="$APP_DIR/releases"
SHARED_DIR="$APP_DIR/shared"

CURRENT_LINK="$APP_DIR/current"
PID_FILE="$SHARED_DIR/backend.pid"
ENV_FILE="$SHARED_DIR/.env"
APP_LOG_FILE="$SHARED_DIR/logs/backend.log"
ROLLBACK_LOG_FILE="$SHARED_DIR/logs/rollback_backend.log"

LOCAL_HEALTH_URL="http://127.0.0.1:8080/health"

#############################################
# 릴리즈 히스토리(State file) 설정
#############################################

# 전체 서비스 배포/롤백 상태를 남길 히스토리 파일(서버 공통)
# HISTORY_FILE="/home/ubuntu/mine/deployment_history.tsv"

# 동시 기록 충돌 방지를 위한 flock 락 파일
# HISTORY_LOCK="/home/ubuntu/mine/deployment_history.lock"

#############################################
# 옵션(인자) 기본값
#############################################

# --to 옵션으로 특정 릴리즈 ID 지정 시 사용
TARGET_ID=""

# --base-url 옵션으로 Nginx 경유 스모크 테스트를 하고 싶을 때 사용
BASE_URL=""

# 히스토리 파일에 남길 메모(옵션 --note로 덮어쓰기)
NOTE="수동 롤백"

#############################################
# 유틸 함수들
#############################################

# 사용법 출력 함수
usage() {

  cat <<'EOF'
백엔드 수동 롤백 스크립트 사용법

기본 동작:
  - 현재(current)가 가리키는 릴리즈의 "직전 릴리즈"로 롤백합니다.

사용 예시:
  1) 직전 릴리즈로 롤백
     ./rollback_backend.sh

  2) 특정 릴리즈 ID로 롤백 (releases/<release_id>)
     ./rollback_backend.sh --to 20260129113000

  3) Nginx 경유 스모크 테스트까지 수행
     ./rollback_backend.sh --base-url "https://your-domain.com"

  4) 히스토리 기록에 남길 메모 지정
     ./rollback_backend.sh --note "BE 롤백: 배포 직후 5xx"

옵션:
  --to <release_id>     특정 릴리즈로 롤백 (예: 20260129113000)
  --base-url <url>      Nginx 경유 스모크 테스트 수행
                        (<url>/server/health, <url>/server/categories)
  --note <메모>         히스토리 파일에 남길 메모(기본: "수동 롤백")
  -h, --help            도움말 출력
EOF
}

# 롤백 로그 파일 + 화면에 동시에 남기는 함수
log() {

  local msg="$*"
  local ts
  ts="$(date '+%Y-%m-%d %H:%M:%S%z')"
  echo "[$ts] $msg" | tee -a "$ROLLBACK_LOG_FILE"
}
# 특정 커맨드가 설치되어 있는지 확인하는 함수
need() {
  command -v "$1" >/dev/null 2>&1 || { echo "필수 명령어가 없습니다: $1"; exit 1; }
}

# 필요한 로그 디렉토리 생성(없으면 생성)
ensure_dirs() {
  mkdir -p "$SHARED_DIR/logs"
}

# current가 가리키는 실제 릴리즈 경로(절대경로)를 읽음
read_current_release() {
  readlink -f "$CURRENT_LINK" 2>/dev/null || true
}

# releases 폴더를 최신순으로 나열
list_releases_newest_first() {
  ls -1dt "$RELEASES_DIR"/* 2>/dev/null || true
}

# PID 파일 기반으로 프로세스를 종료하고, 종료 확인 루프까지 수행
stop_process_by_pidfile() {

  if [[ -f "$PID_FILE" ]]; then
    local pid
    pid="$(cat "$PID_FILE" 2>/dev/null || true)"

    if [[ -n "${pid:-}" ]] && kill -0 "$pid" 2>/dev/null; then
      log "기존 백엔드 프로세스 종료 시도(pid=$pid)"
      kill "$pid" || true

      # kill 후 프로세스가 실제로 사라졌는지 확인(최대 10초)
      for i in {1..10}; do
        if kill -0 "$pid" 2>/dev/null; then
          log "프로세스 종료 대기 중... ($i/10)"
          sleep 1
        else
          log "프로세스 종료 확인 완료(pid=$pid)"
          return 0
        fi
      done

      # 10초가 지나도 살아있으면 강제 종료 시도
      log "프로세스가 종료되지 않아 SIGKILL 시도(pid=$pid)"
      kill -9 "$pid" || true
      sleep 1

      if kill -0 "$pid" 2>/dev/null; then
        log "❌ SIGKILL 이후에도 프로세스가 남아있습니다(pid=$pid). 수동 확인 필요"
        return 1
      fi

      log "SIGKILL로 프로세스 종료 확인 완료(pid=$pid)"
    else
      log "PID 파일은 있으나 실행 중 프로세스가 아닙니다(pid=${pid:-empty})"
    fi
  else
    log "PID 파일이 없습니다. (이미 중지 상태일 수 있음)"
  fi
}

# current/backend.jar를 실행하고 PID 파일을 갱신
start_backend() {

  log "백엔드 재시작 시작"

  # .env 로드(자동 export)
  set -a
  . "$ENV_FILE"
  set +a

  # 백그라운드 실행(nohup)
  nohup java -jar "$CURRENT_LINK/backend.jar" \
    --spring.profiles.active=dev \
    >> "$APP_LOG_FILE" 2>&1 </dev/null &

  # PID 저장
  local new_pid=$!
  echo "$new_pid" > "$PID_FILE"
  log "백엔드 실행됨(pid=$new_pid)"
}

# 로컬 헬스체크를 여러 번 재시도
health_check_local() {
  log "로컬 헬스체크 시작: $LOCAL_HEALTH_URL"

  for i in {1..10}; do
    if curl -sf "$LOCAL_HEALTH_URL" >/dev/null; then
      log "✅ 로컬 헬스체크 성공"
      return 0
    fi
    log "헬스체크 대기 중... ($i/10)"
    sleep 3
  done

  log "❌ 로컬 헬스체크 실패"
  log "백엔드 로그 마지막 200줄 출력(원인 파악용)"
  tail -n 200 "$APP_LOG_FILE" | tee -a "$ROLLBACK_LOG_FILE" >/dev/null || true
  return 1
}

# base-url이 주어진 경우 Nginx 경유 스모크 테스트 수행
smoke_test_via_nginx() {
  if [[ -n "$BASE_URL" ]]; then
    log "Nginx 경유 스모크 테스트 시작: $BASE_URL"
    curl -fsS "$BASE_URL/server/health" >/dev/null
    curl -fsS "$BASE_URL/server/categories" >/dev/null
    log "✅ Nginx 스모크 테스트 성공"
  fi
}

#############################################
# 인자 파싱
#############################################

while [[ $# -gt 0 ]]; do
  case "$1" in
    --to)
      TARGET_ID="${2:-}"; shift 2;;
    --base-url)
      BASE_URL="${2:-}"; shift 2;;
    --note)
      NOTE="${2:-}"; shift 2;;
    -h|--help)
      usage; exit 0;;
    *)
      echo "알 수 없는 옵션: $1"
      usage
      exit 1;;
  esac
done

#############################################
# 사전 점검(필수 커맨드/경로)
#############################################

need readlink

need ln

need curl

ensure_dirs

# 롤백 로그 파일이 없으면 생성(권한 이슈도 여기서 바로 드러남)
touch "$ROLLBACK_LOG_FILE"


log "===== 백엔드 롤백 시작 ====="
log "스크립트 위치: $SCRIPT_DIR"
log "앱 경로: $APP_DIR"

if [[ ! -d "$RELEASES_DIR" ]]; then
  log "❌ releases 디렉토리가 없습니다: $RELEASES_DIR"
  exit 1
fi

if [[ ! -f "$ENV_FILE" ]]; then
  log "❌ 환경변수 파일(.env)이 없습니다: $ENV_FILE"
  exit 1
fi

#############################################
# 현재 릴리즈/대상 릴리즈 결정
#############################################

# current가 가리키는 실제 릴리즈 경로
current_real="$(read_current_release)"

if [[ -z "$current_real" || ! -d "$current_real" ]]; then
  log "❌ current 링크가 유효하지 않습니다: $CURRENT_LINK"
  exit 1
fi

# 롤백 목표 릴리즈 경로
target_release=""

if [[ -n "$TARGET_ID" ]]; then
  # --to 옵션이 있으면 지정된 릴리즈로 롤백
  target_release="$RELEASES_DIR/$TARGET_ID"
  if [[ ! -d "$target_release" ]]; then
    log "❌ 지정한 대상 릴리즈가 없습니다: $target_release"
    exit 1
  fi
else
  # 옵션 없으면 "직전 릴리즈" 자동 선택
  mapfile -t releases < <(list_releases_newest_first)

  if [[ ${#releases[@]} -lt 2 ]]; then
    log "❌ 롤백할 이전 릴리즈가 부족합니다(최소 2개 필요)."
    log "현재 releases 개수: ${#releases[@]}"
    exit 1
  fi

  # current가 목록에서 몇 번째인지 찾음
  idx=-1
  for i in "${!releases[@]}"; do
    if [[ "${releases[$i]}" == "$current_real" ]]; then
      idx=$i
      break
    fi
  done

  if [[ $idx -eq -1 ]]; then
    log "❌ current 릴리즈가 releases 목록에 없습니다."
    log "current: $current_real"
    log "releases:"
    for r in "${releases[@]}"; do log "  - $r"; done
    exit 1
  fi

  if [[ $idx -ge $((${#releases[@]} - 1)) ]]; then
    log "❌ current가 가장 오래된 릴리즈입니다. 롤백 대상이 없습니다."
    exit 1
  fi

  # 직전(=현재보다 한 단계 이전) 릴리즈로 설정
  target_release="${releases[$((idx+1))]}"
fi

log "현재 릴리즈: $current_real"
log "대상 릴리즈: $target_release"

#############################################
# 롤백 실행: 종료 → 링크 변경 → 재시작 → 헬스체크
#############################################

# 현재 실행 중인 백엔드 프로세스를 안전하게 종료(종료 확인 루프 포함)
stop_process_by_pidfile

# current -> target_release 로 교체
log "current 링크를 대상 릴리즈로 변경"
ln -sfn "$target_release" "$CURRENT_LINK"

# 변경된 current를 기준으로 백엔드 재시작
start_backend

# 로컬 헬스체크(실패 시 앱 로그 일부를 롤백 로그에 첨부하고 종료)
health_check_local

# 옵션으로 base-url을 줬다면 nginx 경유 스모크 테스트까지 수행
smoke_test_via_nginx

# 롤백 완료 후 서버 상태(Fe/Be/Ai 버전)를 히스토리 파일에 한 줄 기록
# write_history_row

log "✅ 백엔드 롤백 완료"
log "===== 백엔드 롤백 종료 ====="

```

## 2.3 Frontend 수동 롤백 Runbook

> Frontend(Next.js) 애플리케이션에 대한 수동 롤백 절차

### 2.3.1 Frontend 특이사항

- 프로세스 관리: PM2
- 실행 방식: npx next start
- 로그 관리: PM2 로그 사용 (별도 파일 미생성)

### 2.3.2 `rollback_frontend.sh`

<details>
<summary> 스크립트 보기 </summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

#############################################
# 경로/파일 설정 (스크립트 실행 중에만 유효)
#############################################
SCRIPT_DIR="/home/ubuntu/mine/rollback"
APP_DIR="/home/ubuntu/mine/frontend"
RELEASES_DIR="$APP_DIR/releases"
SHARED_DIR="$APP_DIR/shared"

CURRENT_LINK="$APP_DIR/current"
ENV_FILE="$SHARED_DIR/.env"
ROLLBACK_LOG_FILE="$SHARED_DIR/logs/rollback_frontend.log"

LOCAL_HEALTH_URL="http://127.0.0.1:3000/api/health"

#############################################
# 릴리즈 히스토리(State file) 설정
#############################################
# HISTORY_FILE="/home/ubuntu/mine/deployment_history.tsv"
# HISTORY_LOCK="/home/ubuntu/mine/deployment_history.lock"

#############################################
# 옵션(인자) 기본값
#############################################

# --to 옵션으로 특정 릴리즈 ID 지정 시 사용
TARGET_ID=""

# --base-url 옵션으로 Nginx 경유 스모크 테스트를 하고 싶을 때 사용
BASE_URL=""

# 히스토리 파일에 남길 메모(옵션 --note로 덮어쓰기)
NOTE="수동 롤백"

#############################################
# 유틸 함수들
#############################################

usage() {
  cat <<'EOF'
프론트엔드 수동 롤백 스크립트 사용법

기본 동작:
  - 현재(current)가 가리키는 릴리즈의 "직전 릴리즈"로 롤백합니다.

사용 예시:
  1) 직전 릴리즈로 롤백
     ./rollback_frontend.sh

  2) 특정 릴리즈 ID로 롤백 (releases/<release_id>)
     ./rollback_frontend.sh --to 20260129113000

  3) Nginx 경유 스모크 테스트까지 수행
     ./rollback_frontend.sh --base-url "https://your-domain.com"

  4) (추후) 히스토리 기록에 남길 메모 지정
     ./rollback_frontend.sh --note "FE 롤백: 배포 직후 SSR 깨짐"

옵션:
  --to <release_id>     특정 릴리즈로 롤백 (예: 20260129113000)
  --base-url <url>      Nginx 경유 스모크 테스트 수행
                        (<url>/api/health, <url>/)
  --note <메모>         (추후) 히스토리 파일에 남길 메모(기본: "수동 롤백")
  -h, --help            도움말 출력
EOF
}

# 롤백 로그 파일 + 화면에 동시에 남기는 함수
log() {
  local msg="$*"
  local ts
  ts="$(date '+%Y-%m-%d %H:%M:%S%z')"
  echo "[$ts] $msg" | tee -a "$ROLLBACK_LOG_FILE"
}

# 특정 커맨드가 설치되어 있는지 확인하는 함수
need() {
  command -v "$1" >/dev/null 2>&1 || { echo "필수 명령어가 없습니다: $1"; exit 1; }
}

# 필요한 로그 디렉토리 생성(없으면 생성)
ensure_dirs() {
  mkdir -p "$SHARED_DIR/logs"
}
# current가 가리키는 실제 릴리즈 경로(절대경로)를 읽음
read_current_release() {
  readlink -f "$CURRENT_LINK" 2>/dev/null || true
}

# releases 폴더를 최신순으로 나열
list_releases_newest_first() {
  ls -1dt "$RELEASES_DIR"/* 2>/dev/null || true
}

# pm2 프로세스(frontend)를 종료
pm2_stop_frontend() {
  log "PM2 frontend 프로세스 중지 시도"
  pm2 delete frontend >/dev/null 2>&1 || true
}

# current 디렉토리에서 next start를 pm2로 실행
#  - FE는 런타임에 env가 필요하므로 shared/.env를 export 상태로 로드해야 함
pm2_start_frontend() {
  if [[ ! -f "$ENV_FILE" ]]; then
    log "❌ env 파일이 없습니다: $ENV_FILE"
    exit 1
  fi

  # env를 export 상태로 로드
  set -a
  source "$ENV_FILE"
  set +a

  # current로 이동 후 실행
  cd "$CURRENT_LINK"
  log "PM2 frontend 재시작 시작 (next start -p 3000)"
  pm2 start npx --name frontend --time -- next start -p 3000
}

# 로컬 헬스체크를 여러 번 재시도
health_check_local() {
  log "로컬 헬스체크 시작: $LOCAL_HEALTH_URL"

  for i in {1..10}; do
    if curl -sf "$LOCAL_HEALTH_URL" >/dev/null; then
      log "✅ 로컬 헬스체크 성공"
      return 0
    fi
    log "헬스체크 대기 중... ($i/10)"
    sleep 3
  done

  log "❌ 로컬 헬스체크 실패"
  log "PM2 로그 마지막 50줄 출력(원인 파악용)"
  pm2 logs frontend --lines 50 | tee -a "$ROLLBACK_LOG_FILE" >/dev/null || true
  return 1
}

# base-url이 주어진 경우 Nginx 경유 스모크 테스트 수행
smoke_test_via_nginx() {
  if [[ -n "$BASE_URL" ]]; then
    log "Nginx 경유 스모크 테스트 시작: $BASE_URL"

    # 1) 헬스 체크
    curl -fsS "$BASE_URL/api/health" >/dev/null

    # 2) 메인 페이지가 HTML인지 최소 확인 (CD에서 하던 방식 그대로)
    tmp_html="/tmp/home_rollback_test.html"
    curl -fsSL -o "$tmp_html" "$BASE_URL/" >/dev/null

    grep -qi "<html" "$tmp_html" || {
      log "❌ 메인 페이지가 HTML이 아닙니다(502/JSON/리다이렉트 루프 가능)"
      head -n 40 "$tmp_html" | tee -a "$ROLLBACK_LOG_FILE" >/dev/null || true
      return 1
    }

    log "✅ Nginx 스모크 테스트 성공"
  fi
}

#############################################
# 인자 파싱
#############################################
while [[ $# -gt 0 ]]; do
  case "$1" in
    --to)
      TARGET_ID="${2:-}"; shift 2;;
    --base-url)
      BASE_URL="${2:-}"; shift 2;;
    --note)
      NOTE="${2:-}"; shift 2;;
    -h|--help)
      usage; exit 0;;
    *)
      echo "알 수 없는 옵션: $1"
      usage
      exit 1;;
  esac
done

#############################################
# 사전 점검(필수 커맨드/경로)
#############################################
need readlink
need ln
need curl
need pm2
need grep

# 롤백 로그 파일이 없으면 생성(권한 이슈도 여기서 드러남)
ensure_dirs
touch "$ROLLBACK_LOG_FILE"

log "===== 프론트엔드 롤백 시작 ====="
log "스크립트 위치: $SCRIPT_DIR"
log "앱 경로: $APP_DIR"

if [[ ! -d "$RELEASES_DIR" ]]; then
  log "❌ releases 디렉토리가 없습니다: $RELEASES_DIR"
  exit 1
fi

#############################################
# 현재 릴리즈/대상 릴리즈 결정
#############################################

# current가 가리키는 실제 릴리즈 경로
current_real="$(read_current_release)"

if [[ -z "$current_real" || ! -d "$current_real" ]]; then
  log "❌ current 링크가 유효하지 않습니다: $CURRENT_LINK"
  exit 1
fi

# 롤백 목표 릴리즈 경로
target_release=""

if [[ -n "$TARGET_ID" ]]; then
  # --to 옵션이 있으면 지정된 릴리즈로 롤백
  target_release="$RELEASES_DIR/$TARGET_ID"
  if [[ ! -d "$target_release" ]]; then
    log "❌ 지정한 대상 릴리즈가 없습니다: $target_release"
    exit 1
  fi
else
  # 옵션 없으면 "직전 릴리즈" 자동 선택
  mapfile -t releases < <(list_releases_newest_first)

  if [[ ${#releases[@]} -lt 2 ]]; then
    log "❌ 롤백할 이전 릴리즈가 부족합니다(최소 2개 필요)."
    log "현재 releases 개수: ${#releases[@]}"
    exit 1
  fi

  # current가 목록에서 몇 번째인지 찾음
  idx=-1
  for i in "${!releases[@]}"; do
    if [[ "${releases[$i]}" == "$current_real" ]]; then
      idx=$i
      break
    fi
  done

  if [[ $idx -eq -1 ]]; then
    log "❌ current 릴리즈가 releases 목록에 없습니다."
    log "current: $current_real"
    log "releases:"
    for r in "${releases[@]}"; do log "  - $r"; done
    exit 1
  fi

  if [[ $idx -ge $((${#releases[@]} - 1)) ]]; then
    log "❌ current가 가장 오래된 릴리즈입니다. 롤백 대상이 없습니다."
    exit 1
  fi

  # 직전(=현재보다 한 단계 이전) 릴리즈로 설정
  target_release="${releases[$((idx+1))]}"
fi

log "현재 릴리즈: $current_real"
log "대상 릴리즈: $target_release"

#############################################
# 롤백 실행: PM2 중지 → 링크 변경 → PM2 재시작 → 헬스체크
#############################################

# PM2가 프로세스를 관리하므로 PM2로 중지
pm2_stop_frontend

# current -> target_release 로 교체
log "current 링크를 대상 릴리즈로 변경"
ln -sfn "$target_release" "$CURRENT_LINK"

# 변경된 current를 기준으로 next start 재기동
pm2_start_frontend

# 로컬 헬스체크(실패 시 pm2 로그 일부를 롤백 로그에 첨부하고 종료)
health_check_local

# 옵션으로 base-url을 줬다면 nginx 경유 스모크 테스트까지 수행
smoke_test_via_nginx

# 롤백 완료 후 서버 상태(Fe/Be/Ai 버전)를 히스토리 파일에 한 줄 기록(현재는 비활성)
# write_history_row

log "✅ 프론트엔드 롤백 완료"
log "===== 프론트엔드 롤백 종료 ====="

```

</details>

## 2.4 AI 수동 롤백 Runbook

> AI(FastAPI) 애플리케이션에 대한 수동 롤백 절차

### 2.4.1 AI 특이사항

### 2.4.2 `rollback_ai.sh`

- 프로세스 관리: uvicorn 직접 실행
- 가상환경: shared/.venv 공용 사용

<details>
<summary> 스크립트 보기 </summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

#############################################
# 경로/파일 설정 (스크립트 실행 중에만 유효)
#############################################
SCRIPT_DIR="/home/ubuntu/mine/rollback"
APP_ROOT="/home/ubuntu/mine/ai"
RELEASES_DIR="$APP_ROOT/releases"
SHARED_DIR="$APP_ROOT/shared"
CURRENT_LINK="$APP_ROOT/current"

ENV_FILE="$SHARED_DIR/.env"
VENV_DIR="$SHARED_DIR/.venv"
PID_FILE="$SHARED_DIR/ai.pid"

LOG_DIR="$SHARED_DIR/logs"
APP_LOG_FILE="$LOG_DIR/ai.log"
ROLLBACK_LOG_FILE="$LOG_DIR/rollback_ai.log"

# 로컬 헬스체크(내부 포트 직접 체크)
LOCAL_HEALTH_URL="http://127.0.0.1:8000/health"

#############################################
# 옵션(인자) 기본값
#############################################
TARGET_ID=""      # --to 로 특정 릴리즈 지정
BASE_URL=""       # --base-url 로 Nginx 경유 스모크 테스트
NOTE="수동 롤백"  # --note (추후 history row에 쓸 예정)

#############################################
# 유틸 함수들
#############################################

# 사용법
usage() {
  cat <<'EOF'
AI 서버 수동 롤백 스크립트 사용법

기본 동작:
  - 현재(current)가 가리키는 릴리즈의 "직전 릴리즈"로 롤백합니다.

사용 예시:
  1) 직전 릴리즈로 롤백
     ./rollback_ai.sh

  2) 특정 릴리즈 ID로 롤백 (releases/<release_id>)
     ./rollback_ai.sh --to 20260129113000

  3) Nginx 경유 스모크 테스트까지 수행
     ./rollback_ai.sh --base-url "https://your-domain.com"

  4) (추후) 히스토리 기록에 남길 메모 지정
     ./rollback_ai.sh --note "AI 롤백: 배포 직후 5xx"

옵션:
  --to <release_id>     특정 릴리즈로 롤백 (예: 20260129113000)
  --base-url <url>      Nginx 경유 스모크 테스트 수행
                        (<url>/ai/health + (옵션) 보호된 API 호출은 추후 확장)
  --note <메모>         (추후) 히스토리 파일에 남길 메모(기본: "수동 롤백")
  -h, --help            도움말 출력
EOF
}

# 로그(화면 + 파일)
log() {
  local msg="$*"
  local ts
  ts="$(date '+%Y-%m-%d %H:%M:%S%z')"
  echo "[$ts] $msg" | tee -a "$ROLLBACK_LOG_FILE"
}

# 필수 명령어 확인
need() {
  command -v "$1" >/dev/null 2>&1 || { echo "필수 명령어가 없습니다: $1"; exit 1; }
}

# 로그 폴더 생성
ensure_dirs() {
  mkdir -p "$LOG_DIR"
}

# current가 가리키는 실제 릴리즈 경로 읽기
read_current_release() {
  readlink -f "$CURRENT_LINK" 2>/dev/null || true
}

# releases 폴더를 최신순으로 나열
list_releases_newest_first() {
  ls -1dt "$RELEASES_DIR"/* 2>/dev/null || true
}

#############################################
# 프로세스 종료/시작 함수
#############################################

# PID 파일 기준으로 AI 프로세스를 종료하고, 종료 확인 루프까지 수행
stop_ai_by_pidfile() {
  if [[ -f "$PID_FILE" ]]; then
    local pid
    pid="$(cat "$PID_FILE" 2>/dev/null || true)"

    if [[ -n "${pid:-}" ]] && kill -0 "$pid" 2>/dev/null; then
      log "기존 AI 프로세스 종료 시도(pid=$pid)"
      kill "$pid" || true

      # 종료 확인(최대 10초)
      for i in {1..10}; do
        if kill -0 "$pid" 2>/dev/null; then
          log "프로세스 종료 대기 중... ($i/10)"
          sleep 1
        else
          log "프로세스 종료 확인 완료(pid=$pid)"
          return 0
        fi
      done

      # 아직 살아있으면 강제 종료
      log "프로세스가 종료되지 않아 SIGKILL 시도(pid=$pid)"
      kill -9 "$pid" || true
      sleep 1

      if kill -0 "$pid" 2>/dev/null; then
        log "❌ SIGKILL 이후에도 프로세스가 남아있습니다(pid=$pid). 수동 확인 필요"
        return 1
      fi

      log "SIGKILL로 프로세스 종료 확인 완료(pid=$pid)"
    else
      log "PID 파일은 있으나 실행 중 프로세스가 아닙니다(pid=${pid:-empty})"
    fi
  else
    log "PID 파일이 없습니다. (이미 중지 상태일 수 있음)"
  fi
}

# current 기준으로 uvicorn 실행 + PID 갱신
start_ai() {
  log "AI 재시작 시작"

  if [[ ! -d "$VENV_DIR" ]]; then
    log "❌ shared venv가 없습니다: $VENV_DIR"
    log "먼저 CD 배포로 venv를 생성하거나, venv 생성 로직을 수행하세요."
    exit 1
  fi

  if [[ ! -f "$ENV_FILE" ]]; then
    log "❌ env 파일이 없습니다: $ENV_FILE"
    exit 1
  fi

  # venv 활성화
  # (uvicorn을 venv 환경에서 실행하기 위함)
  source "$VENV_DIR/bin/activate"

  # env를 export 상태로 로드하여 uvicorn에 전달
  set -a
  source "$ENV_FILE"
  set +a

  # current 기준으로 실행
  cd "$CURRENT_LINK/ai_server"

  # uvicorn을 백그라운드 실행하고 로그는 APP_LOG_FILE로 축적
  nohup uvicorn app.main:app \
    --host 0.0.0.0 \
    --port 8000 \
    >> "$APP_LOG_FILE" 2>&1 </dev/null &

  local new_pid=$!
  echo "$new_pid" > "$PID_FILE"
  log "AI 실행됨(pid=$new_pid)"
}

#############################################
# 헬스체크/스모크 테스트
#############################################

# 로컬 헬스체크(내부 포트 직접)
health_check_local() {
  log "로컬 헬스체크 시작: $LOCAL_HEALTH_URL"

  for i in {1..10}; do
    if curl -sf "$LOCAL_HEALTH_URL" >/dev/null; then
      log "✅ 로컬 헬스체크 성공"
      return 0
    fi
    log "헬스체크 대기 중... ($i/10)"
    sleep 2
  done

  log "❌ 로컬 헬스체크 실패"
  log "AI 로그 마지막 200줄 출력(원인 파악용)"
  tail -n 200 "$APP_LOG_FILE" | tee -a "$ROLLBACK_LOG_FILE" >/dev/null || true
  return 1
}

# base-url 제공 시 Nginx 경유 헬스체크
smoke_test_via_nginx() {
  if [[ -n "$BASE_URL" ]]; then
    log "Nginx 경유 스모크 테스트 시작: $BASE_URL"
    curl -fsS "$BASE_URL/ai/health" >/dev/null
    log "✅ Nginx 스모크 테스트 성공"
  fi
}

#############################################
# 인자 파싱
#############################################
while [[ $# -gt 0 ]]; do
  case "$1" in
    --to)
      TARGET_ID="${2:-}"; shift 2;;
    --base-url)
      BASE_URL="${2:-}"; shift 2;;
    --note)
      NOTE="${2:-}"; shift 2;;
    -h|--help)
      usage; exit 0;;
    *)
      echo "알 수 없는 옵션: $1"
      usage
      exit 1;;
  esac
done

#############################################
# 사전 점검
#############################################
need readlink
need ln
need curl
need nohup
need tail

ensure_dirs
touch "$ROLLBACK_LOG_FILE"

log "===== AI 롤백 시작 ====="
log "스크립트 위치: $SCRIPT_DIR"
log "앱 루트: $APP_ROOT"

if [[ ! -d "$RELEASES_DIR" ]]; then
  log "❌ releases 디렉토리가 없습니다: $RELEASES_DIR"
  exit 1
fi

#############################################
# 현재 릴리즈/대상 릴리즈 결정
#############################################
current_real="$(read_current_release)"

if [[ -z "$current_real" || ! -d "$current_real" ]]; then
  log "❌ current 링크가 유효하지 않습니다: $CURRENT_LINK"
  exit 1
fi

target_release=""

if [[ -n "$TARGET_ID" ]]; then
  # 지정 롤백
  target_release="$RELEASES_DIR/$TARGET_ID"
  if [[ ! -d "$target_release" ]]; then
    log "❌ 지정한 대상 릴리즈가 없습니다: $target_release"
    exit 1
  fi
else
  # 직전 릴리즈 자동 선택
  mapfile -t releases < <(list_releases_newest_first)

  if [[ ${#releases[@]} -lt 2 ]]; then
    log "❌ 롤백할 이전 릴리즈가 부족합니다(최소 2개 필요)."
    log "현재 releases 개수: ${#releases[@]}"
    exit 1
  fi

  # current가 목록에서 몇 번째인지 찾기
  idx=-1
  for i in "${!releases[@]}"; do
    if [[ "${releases[$i]}" == "$current_real" ]]; then
      idx=$i
      break
    fi
  done

  if [[ $idx -eq -1 ]]; then
    log "❌ current 릴리즈가 releases 목록에 없습니다."
    log "current: $current_real"
    log "releases:"
    for r in "${releases[@]}"; do log "  - $r"; done
    exit 1
  fi

  if [[ $idx -ge $((${#releases[@]} - 1)) ]]; then
    log "❌ current가 가장 오래된 릴리즈입니다. 롤백 대상이 없습니다."
    exit 1
  fi

  # 직전(=현재보다 한 단계 이전) 릴리즈
  target_release="${releases[$((idx+1))]}"
fi

log "현재 릴리즈: $current_real"
log "대상 릴리즈: $target_release"

#############################################
# 롤백 실행: 종료 → 링크 변경 → 재시작 → 헬스체크
#############################################

# 1) 기존 프로세스 종료(pid 기반)
stop_ai_by_pidfile

# 2) current -> target_release 변경
log "current 링크를 대상 릴리즈로 변경"
ln -sfn "$target_release" "$CURRENT_LINK"

# 3) current 기준으로 재시작
start_ai

# 4) 로컬 헬스체크
health_check_local

# 5) (옵션) nginx 경유 스모크 테스트
smoke_test_via_nginx

# 6) (추후) 히스토리 기록 - 현재는 비활성
# write_history_row

log "✅ AI 롤백 완료"
log "===== AI 롤백 종료 ====="

```

</details>

## 2.5 DB 수동 롤백

### 2.5.1 DB 롤백 적용 범위 및 전제

- MINE 서비스는 현재 단일 인스턴스 환경에서 PostgreSQL이 로컬 설치(EC2 내부 디스크/EBS) 되어 운영된다.
- V1 단계의 배포는 주로 컬럼 추가(Expand) 중심이며, 기존 기능에 영향을 주는 컬럼 삭제/타입 변경 등은 지양한다.

- DB 롤백은 아래 우선순위를 따른다.

**DB 롤백 우선순위(핵심 원칙)**

1. 1순위: 코드 롤백만 수행 (DB는 유지)

   - DB는 변경되었더라도, 하위호환 설계로 인해 이전 버전 코드가 정상 동작하도록 한다.

2. 2순위: 수동 Undo SQL 실행 (가능한 경우에 한함)

   - “되돌릴 수 있는 변경”에 대해서만 제한적으로 수행한다.

3. 3순위: DB 백업 복구 (최후의 수단)
   - 백업 시점 이후 데이터 유실 가능성이 있으므로 장애 대응(Incident)로 간주한다.

### 2.5.2 Flyway 운영 방식

1. Forward-only 기본 운영

   - Flyway 마이그레이션은 기본적으로 Forward-only(앞으로만 적용) 방식으로 운영한다.
   - “자동 롤백”을 전제로 하지 않는다.

2. 하위호환(Backward Compatibility) 원칙 적용
   - 배포 시 DB 변경은 다음 원칙을 기본으로 한다.
   - 컬럼 추가 시:
     - NULL 허용 또는 DEFAULT 값 제공
     - 기존 코드가 해당 컬럼을 몰라도 정상 동작하도록 설계
   - 기존 컬럼 삭제/타입 변경/이름 변경은 :
     - V1 단계에서는 원칙적으로 금지
     - 필요 시 별도 배포로 분리

결론적으로, V1 단계의 DB 변경은 **“롤백을 DB가 아니라 코드로 해결”** 하는 방향이다.

### 2.5.3 마이그레이션(DDL) 변경 배포 전 체크리스트

DB 변경이 포함된 배포는 아래 항목을 배포 직전에 반드시 수행한다.

**① 마이그레이션 파일 점검**

- flyway_schema_history에 적용될 신규 버전 파일 확인
- 기존 코드 또는 기존 데이터의 정상 동작을 깨뜨릴 수 있는 DB 변경 여부 확인
  - `DROP COLUMN`, `ALTER TYPE`, `RENAME COLUMN` 등 포함 시 → 롤백 계획 필수(Undo 코드 준비 또는 별도 배포)

**② 배포 직전 DB 백업 수행(필수)**

- 목적: 최후의 수단(3순위) 확보
- 주의: 복구 시 백업 이후 데이터는 유실될 수 있음
- DB 백업 파일은 운영 편의를 위해 `/home/ubuntu/mine/db_backup` 디렉토리에 저장한다.

```
# 커스텀 포맷(.dump) 백업: 복구 시 pg_restore 사용
mkdir -p /home/ubuntu/mine/db_backup
chown ubuntu:ubuntu /home/ubuntu/mine/db_backup

pg_dump -U <user> -h localhost -Fc -d <db_name> \
  -f /home/ubuntu/mine/db_backup/$(date +%Y%m%d_%H%M%S)_predeploy.dump

```

### 2.5.4 롤백 시나리오

#### 시나리오 1) 코드 롤백만 수행

- 조건:

  - 마이그레이션은 컬럼 추가/테이블 추가 등 확장 변경
  - 이전 코드가 DB 변경 영향을 받지 않도록 하위호환이 보장되는 경우

- 절차:

  - Backend/AI를 우선적으로 직전 릴리즈로 롤백하며, 장애 증상이 프론트엔드에도 영향을 미치는 경우 Frontend 또한 동일 기준으로 롤백한다.
  - DB는 변경된 상태로 유지

- 기대 결과:
  - 가장 빠르고 안전하게 서비스 정상화 가능

#### 시나리오 2) 수동 Undo SQL 실행

- 조건:

  - 변경 내용이 되돌릴 수 있는 수준이고,
  - Undo 수행 시 데이터 유실 영향이 명확히 통제 가능한 경우

- 운영 원칙:

  - 마이그레이션이 추가될 때, 가능한 경우 롤백용 SQL도 함께 준비한다.
  - 단, Undo SQL은 항상 안전하지 않으므로(특히 DROP 계열) 기본 롤백 방식이 아니다.

- ex) 컬럼 추가에 대한 Undo SQL

  ```
  -- 적용(V)
  ALTER TABLE feedback ADD COLUMN ai_score INTEGER;

  -- 되돌림(U) : 데이터 유실 가능
  ALTER TABLE feedback DROP COLUMN ai_score;
  ```

- 주의
  - `DROP COLUMN`은 해당 컬럼에 이미 값이 존재하면 되돌릴 수 없다.(유실)
  - Undo SQL 수행은 운영자가 “유실 허용 여부”를 판단한 뒤 수행한다.

#### 시나리오 3) DB 백업 복구 (최후의 수단)

- 조건:

  - 마이그레이션 적용 후 서비스가 전면 장애 상태이며
  - 코드 롤백/Undo SQL로도 정상화가 불가능한 경우

- 영향:
  - 백업 시점 이후 데이터 유실 가능
  - 사용자 영향이 발생할 수 있으므로 장애 대응 절차로 간주

**복구 절차(덤프 복구)**

```
# 1. 서비스/애플리케이션 중지
# - BE/AI 먼저 중지하여 DB 쓰기를 차단

# 2. DB 재생성
dropdb   -U <user> <db_name>
createdb -U <user> <db_name>

# 3. 복구
pg_restore -U <user> -h localhost -d <db_name> --clean --if-exists \
  /home/ubuntu/mine/db_backup/<backup_file>.dump

```

**복구 후 필수 확인**

- flyway_schema_history 상태 확인(버전 정합성)
- BE/AI 재기동 후 헬스체크 및 핵심 API 스모크 테스트 수행

### 2.5.5 DB 롤백 후 검증 항목(필수)

DB 관련 롤백(Undo/백업복구)을 수행한 경우 아래 항목을 반드시 확인한다.

- 헬스체크 엔드포인트 정상 응답(1.2-④ 기준)
- 핵심 API 정상 응답(1.2-② 기준)
  - 로그인
  - 메인 진입 후 정보 조회
  - 마이페이지 학습 목록 조회
  - 레벨업 모드 진입 시 카테고리/키워드 조회
- AI 피드백 흐름 정상 동작(1.2-③ 기준)
- Flyway 스키마 히스토리 정합성 확인
  - flyway_schema_history에서 최근 버전이 기대값인지 확인

### 2.5.6 RDS 전환시 고려 사항

#### 1) RDS에서도 롤백은 “코드 롤백 우선”이 기본

- RDS로 옮겨도 운영에서 기본 롤백은:
  - 코드(BE/AI/FE)만 이전 릴리즈로 롤백
  - DB는 forward-only 마이그레이션으로 하위호환 유지
- 이유:
  - DB를 과거로 되돌리면 데이터 손실/정합성 이슈가 생기기 쉽기 때문에 첫번째 기본이 되는 롤백은 코드롤백으로 하는게 낫다고 판단했다.

#### 2) DB 자체 롤백이 필요할 때는 “RDS 복구 기능”을 사용

V1의 `pg_dump/pg_restore`가 V2에서는 아래로 대체된다.

- RDS Snapshot 복구
  - 특정 시점의 스냅샷으로 새 인스턴스 생성 → 엔드포인트 전환
  - 이 방식도 “복구 시점 이후 데이터는 사라질 수 있다”는 성격이 있으므로 여전히 최후의 수단(Incident 대응)으로 둔다.
