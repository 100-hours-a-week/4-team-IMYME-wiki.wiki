# SLI SLO 설계

# 1. 개요 및 목적

본 문서는 MINE 서비스의 안정적인 운영과 지속적인 품질 관리를 위해 **서비스 수준 지표(SLI)** 와 **서비스 수준 목표(SLO)** 를 정의한다.

- **목적**

  - 서비스 품질 목표를 명확히 하여 배포 및 운영 시 객관적인 판단 기준으로 활용하고자 한다.

- **지향점**

  - 99.99% 같은 이상적인 수치가 아닌, 우리 서비스 기준에서 실제로 지킬 수 있는 최소 품질선을 설정했다.
  - 이후 사용자 트래픽과 운영 경험을 통해 점진적으로 고도화할 예정이다.

- **핵심 원칙**
  - "이 흐름이 깨지면 서비스가 안 되는 것이다"라고 판단되는 핵심 사용자 흐름에 집중했다.

# 2. 대상 핵심 사용자 흐름

모든 API가 아닌, MINE 서비스에서 사용자 경험에 가장 치명적인 '음성 기반 학습 피드백' 흐름을 집중 관리한다.

- **레벨업 모드** : 음성 녹음 → STT 분석 → AI 피드백 반환
- **PvP/챌린지** : 음성 녹음 → STT 분석 → AI 비교 피드백 반환

- **사용자 이탈(Pain Point) 포인트** :
  - 피드백 결과가 너무 늦게 나올 때 (응답 시간 지연)
  - 분석 자체가 실패할 때 (요청 실패)
  - 시스템 에러로 흐름이 끊길 때 (서버 에러)

# 3. SLI & SLO 정의

> SLI(Service Level Indicator) : 서비스 상태를 숫자로 측정하는 지표<br> SLO (Service Level Objective) : SLI에 대해 ‘이 정도는 지키자’라고 정한 목표치

사용자가 느낄 수 있는 불만 지점을 기반으로 3가지 지표를 선정했다.

| 구분   | SLI                           | SLO    | 산출 근거                                                                        |
| ------ | ----------------------------- | ------ | -------------------------------------------------------------------------------- |
| 성능   | 음성 분석 API 응답 시간 (p95) | ≤ 90초 | STT + LLM 분석을 포함한 총 시간 기준                                             |
| 안정성 | 음성 분석 요청 성공률         | ≥ 99%  | 초기 기능 실험 단계임을 고려한 최소 성공률                                       |
| 신뢰성 | 서버 5xx 에러 비율            | ≤ 1%   | - 초기 기능 실험 단계임을 고려 <br> - 사용자 경험을 해치지 않는 최소 신뢰성 기준 |

### 음성 분석 API 응답 시간 (p95)

- 정의

  - 사용자가 음성 분석을 요청한 시점부터
  - 최종 AI 피드백 결과가 사용자에게 제공 가능한 시점까지의 시간

- 측정 범위

  - GPU Warmup 단계는 실제 분석 결과와 무관하므로 제외
  - STT(Audio → Text) + LLM 분석(Solo Analysis)을 포함한 전체 음성 분석 처리 시간 기준

- 측정 결과 (로컬 테스트 기준)

  | **구간 (Phase)**     | **역할**            | **평균 소요 시간** | **비고**                                                                                         |
  | -------------------- | ------------------- | ------------------ | ------------------------------------------------------------------------------------------------ |
  | **1. GPU Warmup**    | RunPod 비동기 호출  | **약 0.57초**      | 매우 빠름 (0.4s ~ 0.9s). 비동기 (`202`) 응답이므로 즉시 반환됨.                                  |
  | **2. Transcription** | STT (Audio → Text)  | **약 7.90초**      | 안정적. (대부분 7.8s~7.9s).  *단, 1회 15초 소요된 사례형은 네트워크/ColdStart 일시적 이슈 추정.* |
  | **3. Solo Analysis** | LLM 분석 (Pro 모델) | **약 43.40초**     | **가장 느리고 변동이 큼.**  (최소 30s ~ 최대 60s+). 복잡한 프롬프트와 Pro 모델의 특성.           |
  | **총 소요 시간**     | (대기시간 5s 제외)  | **약 50 ~ 60초**   | STT 완료 후 결과가 나오기까지 사용자가 체감하는 대기 시간.                                       |

  - 평균 약 50 ~ 60초
  - LLM 분석 구간에서 최대 60초 이상 소요되는 경우도 존재
       <details>
       <summary>로컬 테스트 스크린샷</summary>
       - 아래와 같은 과정을 10~20번 정도 측정한 후에 뽑아낸 평균값으로 "음성 분석 API 응답 시간"의 SLO 설정했다.

       <img width="600" height="466" alt="Image" src="https://github.com/user-attachments/assets/6c92c008-7198-4c36-ae07-2b1190377ed4" />
       </details>

- SLO 설정 이유
  - 음성 기반 학습 피드백은 실시간 응답보다 분석 품질이 더 중요한 기능이다.
  - 사용자는 “분석 중 → 결과 확인” 흐름을 인지하고 기다리는 UX를 가진다.
  - 내부 테스트 결과, 60초 이내에는 대부분 ‘분석 중’ 상태를 수용했으나, 90초를 초과하면 ‘멈췄다’고 인식하거나 재시도/이탈 가능성이 높아졌다.
  - 이에 따라 V1 단계에서는 p95 기준 90초를 사용자 인내 한계선이라고 판단하여 최소 품질 기준으로 설정했다.
  - 이후 버전에서는 음성 분석 요청을 비동기 작업으로 분리하고, 분석 완료 시 사용자에게 알림을 제공하는 구조로 개선할 예정이다. 이를 통해 긴 분석 시간은 백그라운드에서 처리하고,
    사용자 체감 응답성 및 서비스 사용성을 향상시키는 방향으로 고도화한다.

### 음성 분석 요청 성공률

- 정의
  - 전체 음성 분석 요청 중 최종 피드백 생성에 성공한 요청의 비율
- 측정 기준
  - HTTP 2xx 응답을 성공으로 판단
- 계산 방식

  ```
  성공률 = (2xx 응답 수 / 전체 요청 수) × 100
  ```

- SLO 설정 이유
  - 핵심 사용자 흐름에서는 실패가 반복되면 서비스 신뢰도가 급격히 하락하기에 최소 안정성 기준으로 설정했다.

### 서버 5xx 에러 비율

- 정의

  - 전체 서비스에서 발생한 서버 내부 오류(5xx)의 비율

- 측정 기준

  - Nginx access log 기준

- 계산 방식
  ```
  5xx 비율 = (5xx 응답 수 / 전체 요청 수) × 100
  ```
- SLO 설정 이유
  - 사용자 경험을 크게 해치지 않는 수준으로 ≤ 1%를 최소 신뢰성 기준으로 설정했다.

# 4. 측정 및 기술 구현 방식

## Nginx Access Log + CloudWatch 기반 SLI 측정

- V1에서는 복잡한 APM/Prometheus를 도입하지 않고, Nginx access log를 단일 관측 지점(Single Source of Truth) 으로 사용한다.
- 이는 FE/BE/AI가 분리된 구조에서도 실제 사용자 요청이 통과하는 관문이 Nginx 이기 때문에, 3개 SLI를 한 번에 관측할 수 있다고 판단했다.
- Nginx access log를 CloudWatch Logs로 중앙 수집하여 핵심 SLI(응답 시간/성공률/5xx 비율)를 동일한 기준으로 관측한다.
- 성공률 및 5xx 비율은 CloudWatch Metric Filter로 자동 지표화하며, 응답 시간 p95는 CloudWatch Logs Insights에서 request_time 필드를 기반으로 산출한다.
- 자세한 구축 과정은 [장애 알림 및 대응 문서](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BCloud%5D-%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)를 참고한다.

### 4.1 측정 데이터 수집 방식

- 관측 소스 : `/var/log/nginx/access.log` (Nginx access log)
- 운영 방식
  - Nginx access log → CloudWatch Logs로 중앙 수집
  - CloudWatch Logs에서 Metric Filter로 지표화하여 대시보드

### 4.2 Nginx 로그 포맷 확장 (응답 시간 측정)

- 기본 access log만으로는 “응답 시간”을 바로 산출하기 어렵기 때문에, access log에 아래 값을 포함하도록 로그 포맷을 확장했다.
- `request_time` : Nginx가 요청을 받아 응답을 완료하기까지 걸린 총 시간(초)
- `upstream_time` : 업스트림(예: BE/FastAPI)이 실제 처리한 시간(초)

**설정 예시 (nginx.conf)**

```
log_format main
    '$remote_addr - $remote_user [$time_local] '
    '"$request" $status $body_bytes_sent '
    '"$http_user_agent" '
    'request_time=$request_time '
    'upstream_time=$upstream_response_time';

access_log /var/log/nginx/access.log main;
```

- 위 설정을 통해 access log 한 줄에 아래와 같이 시간이 기록되는걸 확인할 수 있다.

<img width="841" height="34" alt="Image" src="https://github.com/user-attachments/assets/b68127d4-a2bd-4327-9a0a-33210344e5bd" />

# 5. 운영 비용 추산 (예상)

CloudWatch는 로그 수집, 저장, 조회가 각각 별도의 과금 항목으로 구성된다.<br>
V1 기준에서는 Nginx access log 양이 매우 적을 것으로 예상되어,
무료 티어 범위 내에서 운영 가능하다고 판단했다.

- **로그 수집(Ingestion)** : 월 5GB 무료, 초과 시 GB당 $0.50
- **로그 저장(Storage)** : GB당 약 $0.03 / 월 → 단기 보관할시 저렴
- **Logs Insights 쿼리** : 월 5GB 스캔 무료, 초과 시 GB당 $0.005
- **대시보드** : 3개 무료
- **알람** : 10개 무료

# 6. 배포 후 CD 검증(Smoke Test)

## 공통 방향

- SLI/SLO는 운영 중 품질을 측정하기 위한 지표이며, CD 스모크 테스트는 SLI 위반을 사전에 막기 위한 최소 안전장치라고 생각하여 설게했다.
- 기존 CD는 `127.0.0.1:<port> `기반 내부 헬스체크만 수행했기 때문에, Nginx 라우팅/리버스 프록시/SSL/경로 설정 오류가 있어도 배포 성공으로 처리될 수 있다.
- 따라서 CD에 Nginx 경유 Smoke Test를 추가해, “배포 직후 최소 기능이 동작하는지”를 빠르게 검증한다.
- Smoke Test는 기능 완전성 검증이 아니라, 배포로 인해 서비스가 즉시 사용 불가 상태가 되는 문제(5xx/라우팅 실패)를 조기 차단하는 목적이다.

## 6.1 Backend

### 대상 API

- `GET /server/health`

  - 배포 직후 백엔드 애플리케이션이 정상 기동되었는지 확인하는 “가장 단순하고 안정적인” 엔드포인트라고 생각했다.
  - Nginx 경유로 호출함으로써, **실제 사용자 요청 경로(도메인 → Nginx → BE)**가 정상인지까지 함께 검증 가능하다.

- `GET /server/categories`
  - 로그인 없이 호출 가능하여 스모크 테스트에 적합(권한/토큰 이슈로 인한 오탐 방지)하다.
  - 사용자가 서비스 진입 시 가장 먼저 접근하는 데이터(카테고리 목록)이므로, “서버는 살아있는데 핵심 API가 깨진 배포”를 조기에 감지할 수 있다.
  - DB 연결/조회 로직까지 포함하는 가벼운 기능 검증이 가능하다.

```
- name: Post-deploy Smoke Test
  run: |
      set -euo pipefail
      # Nginx가 물려있는 엔드포인트로 헬스체크
      curl -fsS "${{ secrets.DEV_BASE_URL }}/server/health" >/dev/null
      # 카테고리 리스트업
      curl -fsS "${{ secrets.DEV_BASE_URL }}/server/categories" >/dev/null
```

- 왜 이거 했는지 설명 적기

## 6.2 Frontend

### 대상 API

- `GET /api/health`

  - 프론트에서 로그인 없이 호출 가능한 API 중 하나이며, Nginx 경유 호출로 “외부 진입점 기준 정상 동작”을 검증한다.

- `GET / (메인페이지)`
  - 사용자가 가장 먼저 접속하는 경로이며, 배포 성공 여부를 체감하는 1순위 화면이다.
  - HTML이 정상 반환되는지 확인하여 SSR/라우팅/프록시 오류(502), 리다이렉트 문제 등을 빠르게 탐지할 수 있다.
  - “서버 프로세스는 살아있지만 화면이 깨진 배포”를 조기에 차단하기 위함이다.

```
# 배포 후 스모크 테스트
- name: Post-deploy Smoke Test (Frontend via Nginx)
  run: |
    set -euo pipefail

    BASE_URL="${{ secrets.DEV_BASE_URL }}"

    echo "🔎 Smoke 1) Health check: ${BASE_URL}/api/server"
    curl -fsS "${BASE_URL}/api/server" >/dev/null

    echo "🔎 Smoke 2) Main page (follow redirect) : ${BASE_URL}/"
    curl -fsSL -o /tmp/home.html "${BASE_URL}/" >/dev/null

    # HTML인지 최소 확인(502/JSON/리다이렉트 루프 같은 경우 걸러냄)
    grep -qi "<html" /tmp/home.html || {
      echo "❌ Main page is not HTML"
      head -n 40 /tmp/home.html || true
      exit 1
    }

    echo "✅ Frontend smoke tests passed"
```

## 6.3 AI

### 대상 API

- `GET /ai/health`

  - AI(FastAPI) 서버가 정상적으로 기동했는지 확인하는 최소 엔드포인트이다.
  - Nginx 경유로 호출하여, 실제 운영 경로(도메인 → Nginx → AI)가 정상인지 검증한다.

- `POST /ai/api/v1/knowledge/candidates/batch`
  - STT나 LLM(OpenAPI) 호출처럼 비용이 발생하거나 처리 시간이 긴 작업은 CD 스모크 테스트 대상에서 제외하는 것이 적절하다고 판단했다.
  - AI 서비스 특성상 단순 헬스 체크만으로는 실제 분석 로직이 정상 동작하는지를 보장하기 어렵기 때문에, 비용이 발생하지 않으면서도 내부 처리 로직을 거치는 경량 텍스트 기반 벡터화 API를 스모크 테스트 대상으로 선택했다.
  - 해당 API는 내부 연산을 포함하므로 일반적인 스모크 테스트에 비해 실행 시간이 다소 길 수 있어, 최대 실행 시간을 제한하는 타임아웃을 적용하여 CD 파이프라인이 과도하게 지연되는 상황을 방지했다.
  - 응답 검증은 "success": true 여부만 확인하는 최소 수준으로 유지하여, 스모크 테스트의 목적(배포 실패 조기 감지)에 맞게 설계했다.

```
- name: Post-deploy Smoke Test (AI)
  run: |
    set -euo pipefail

    BASE_URL="${{ secrets.DEV_BASE_URL }}"

    echo "🔎 Smoke 1) /ai/health should return 200"
    curl -fsS "${BASE_URL}/ai/health" >/dev/null

    echo "🔎 Smoke 2) POST ai/api/v1/knowledge/candidates/batch should succeed"
    # 응답을 파일로 저장하고 HTTP 상태코드 분리
    HTTP_CODE=$(curl --max-time 180 -sS -o /tmp/ai_batch_resp.json -w "%{http_code}" \
      -X POST "${BASE_URL}/ai/api/v1/knowledge/candidates/batch" \
      -H "Content-Type: application/json" \
      --data '{
        "items": [
          {
            "id": "example",
            "keyword": "운영체제",
            "rawFeedback": "운영체제"
          }
        ]
      }')

    # 상태코드가 200~299 사이인지 확인.
    [ "$HTTP_CODE" -ge 200 ] && [ "$HTTP_CODE" -lt 300 ] || {
      echo "❌ HTTP $HTTP_CODE"
      cat /tmp/ai_batch_resp.json
      exit 1
    }

    # 응답 JSON 안에 "success": true가 포함되어 있는지 확인.
    grep -q '"success"[[:space:]]*:[[:space:]]*true' /tmp/ai_batch_resp.json || {
      echo "❌ success=true not found"
      cat /tmp/ai_batch_resp.json
      exit 1
    }

    echo "✅ AI smoke tests passed"

```

#### 참고 문서

- [Google SRE - Defining slo: service level objective meaning](https://sre.google/sre-book/service-level-objectives/)
