# 부하테스트 설계

# 1. 개요 및 목적

본 문서는 MINE 서비스에 대한 부하테스트 설계 및 구현을 작성한다.

- **목적**

  1. 실제환경과 비슷한 환경에서 테스트 함으로서 배포전에 일어날 수 있는 문제상황들을 사전에 해결함에 목적이 있다.
  2. 트래픽으로 인한 인프라 확장시의 기준점을 찾는데에 목적이 있다.

- **핵심 원칙**
  - MINE MVP1 서비스 측면에서 필요한 부하테스트 위주로 설계를 진행한다.

# 2. 범위

## 가. 시나리오 테스트
### 1. 목적
레벨업 모드 (카테고리 선택 -> 키워드 선택 -> 음성 녹음 -> 피드백)와 같은 일련의 사용자 여정이 실제와 비슷한 환경에서 문제없이 동작하는지를 배포 전에 확인하기 위함이다.


### 2. 진행 방법

> 사용자 유입이 가장 많은 시나리오 순서대로 우선수위 부여

| 우선순위 | 시나리오 | 흐름 |  우선순위 이유 |
| --- | --- | --- | --- | 
| 1 | 첫 학습 | 로그인 → 메인페이지 → 카테고리 선택 → 키워드 선택 → 녹음 및 피드백 요청 → 피드백 카드 조회 | MVP 특성상 첫 사용자가 많고 고정 사용자가 적어, 첫 학습이 많이 이루어질 것으로 판단 |
| 2 | 이어하기 | 로그인 → 메인페이지 → 마이페이지(학습 목록 조회) → 녹음 및 피드백 요청 → 피드백 카드 조회 |  이전에 사용했던 사용자가 재 방문시 해당 서비스를 가장 먼저 사용할 것이라고 판단 |
| 3 | 복습 | 로그인 → 메인페이지 → 마이페이지(학습 목록 조회) → 피드백 카드 조회 |  학습 후, 본인이 피드백 받은 내용을 다시 보는 사용자가 존재할 것이라고 예상 |

- 위 세개의 케이스 모두 유사한 API를 사용하므로 시나리오 "첫 학습" 위주로 부하테스트 진행 예정
- 프론트와 AI가 데이터를 제공해야하는 부분은 목업데이터 처리 예정

## 나. API 테스트
### 1. 목적
시나리오 테스트에서 문제가 발생하면 더 좁은 범위인 API 테스트를 통해 어떠한 부분에 문제가 생기는지 학인하기 위함이다.

### 2. 진행 방법

> 시나리오 테스트에 포함되어 있고 사용자가 가장 많이 쓰며 문제가 생기면 안되는 부분들의 API 위주로 테스트를 진행한다.

 1순위 (사용자가 가장 많이 쓰는 기능)

- 메인페이지 프로필 조회 API
- 녹음된거 및 피드백 요청 API 
- 피드백 받은 카드 조회 API 
- 마이페이지 학습 목록 리스트 조회 API 




# 3. Tool 선정
| 툴 | API 테스트 | 시나리오 테스트 | 부하 종류 | 대시보드 (API별 분리) | 비용 | 언어 |
| --- | --- | --- | --- | --- | --- | --- |
| ✅**Locust** | O| O | O | O 기본 제공 | 무료 | Python |
| K6 | O | O | O | ❌ Grafana 연동 필요 | 무료 | JavaScript |
| JMeter | O | O | O | ❌ 플러그인 필요 | 무료 | GUI/XML |
| nGrinder | O | O | O | O | 무료 | Groovy |
| Gatling | O | O | O | O | 무료/유료 | Scala |

### 선정 결과: **Locust**

- **대시보드 기본 제공** : 설정 없이 API별, 시나리오별 실시간 모니터링 가능
- **시나리오 테스트 지원** : 순차 실행 + 가중치 설정 가능
- **부하 종류 전부 지원** : Load, Stress, Spike 테스트 모두 가능
- **무료** : 오픈소스
- **팀 적합성** : Python 기반으로 팀에서 익숙한 언어



# 4. 방법
## 가. Load Test

### 1) 목적
1. 매주 특정 시간대에 공부 루틴이 존재하는 고정 사용자가 있을 것으로 예상되기 때문에 일정한 사용자가 요청을 보내는 로드테스트가 필요하다고 판단
2. 다른 테스트의 응답속도와 같은 기준점 결정

### 2) 진행 방법
1. 시나리오 테스트를 진행하여 각각의 API 별 응답속도 체크

### 3) 측정 항목

>  p95가 UX와 가장 밀접하다고 판단되어 해당 수치를 응답속도 측정 기준으로 선정

1. MVP1 예상한 동시사용자수 기준 p95 측정



### 4) 결과
- 로드테스트 CCU 10명 10분 진행

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/5803bfb6-5a4c-4382-b6b1-a1c14bc847cb" />


- 시나리오 1 모든 API가 p95 82 이내로 관측되는 것으로 보아, MVP1 때 예상한 CCU인 10명에서는 문제 없다고 판단


### 5) 사용된 코드

실행 명령어
```bash
locust -f load_test/scenario/first_learning/load_test/load_test.py.py \
  --host=http://3.39.31.181:8080

```

코드
```python
"""
=============================================================================
MINE 부하 테스트 - 첫 학습 시나리오 (Load Test)
=============================================================================
목적:
  - 매주 특정 시간대에 공부 루틴이 존재하는 고정 사용자가 있을 것으로 예상
  - 일정한 사용자가 요청을 보내는 상황에서 시스템 안정성 확인
  - 다른 테스트의 응답속도 기준점 결정

테스트 설정:
  - 동시 사용자: 10명 (피크 타임 기준)
  - 증가율: 초당 2명
  - 실행 시간: 10분
  - 특징: 일정한 부하 유지

실행 방법:
  locust -f load_test/scenario/first_learning/load_test.py \\
    --host=http://3.39.31.181:8080 \\
    --users 10 --spawn-rate 2 --run-time 10m --headless

기대 결과:
  - 성공률: ≥ 99%
  - 평균 응답 시간: < 200ms
  - 5xx 에러율: ≤ 1%
=============================================================================
"""

import random
import sys
import os
import time

sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", ".."))

from locust import HttpUser, task, between, SequentialTaskSet
from config.settings import (
    AUTH_TOKEN,
    JWT_TOKENS,
    TEST_USER_IDS,
    TEST_CARD_IDS,
    TEST_CATEGORY_IDS,
    TEST_KEYWORD_IDS,
)


class FirstLearningScenario(SequentialTaskSet):
    """
    첫 학습 시나리오: 신규 사용자가 처음으로 학습하는 전체 흐름
    - 카테고리 → 키워드 → 카드 생성 → 녹음 → 피드백 조회
    """

    def on_start(self):
        """시나리오 시작 시 CSV에서 로드된 JWT 토큰 할당"""
        if JWT_TOKENS:
            user_id = random.choice(TEST_USER_IDS)
            self.auth_token = JWT_TOKENS.get(user_id, AUTH_TOKEN)
            self.user_id = user_id
        else:
            self.auth_token = AUTH_TOKEN
            self.user_id = 1

        # 전체 시나리오 시작 시간 기록
        self.scenario_start_time = None

    def get_headers(self):
        """인증 헤더 반환"""
        return {
            "Authorization": getattr(self, "auth_token", AUTH_TOKEN),
            "Content-Type": "application/json",
        }

    @task
    def step1_main_page(self):
        """Step 1: 메인페이지"""
        # 시나리오 시작 시간 기록
        self.scenario_start_time = time.time()

        self.client.get(
            "/users/me",
            headers=self.get_headers(),
            name="[Load] 1. 메인페이지(프로필)",
        )

    @task
    def step2_select_category(self):
        """Step 2: 카테고리 선택 (목록 조회)"""
        self.client.get(
            "/categories?isActive=true",
            headers=self.get_headers(),
            name="[Load] 2. 카테고리 선택",
        )

    @task
    def step3_select_keyword(self):
        """Step 3: 키워드 선택 (카테고리별 키워드 조회)"""
        category_id = random.choice(TEST_CATEGORY_IDS)
        self.client.get(
            f"/categories/{category_id}/keywords",
            headers=self.get_headers(),
            name="[Load] 3. 키워드 선택",
        )

    @task
    def step4_create_card(self):
        """Step 4: 카드 생성"""
        payload = {
            "categoryId": random.choice(TEST_CATEGORY_IDS),
            "keywordId": random.choice(TEST_KEYWORD_IDS),
            "title": f"테스트 카드 {random.randint(1, 9999)}",
        }
        with self.client.post(
            "/cards",
            json=payload,
            headers=self.get_headers(),
            name="[Load] 4. 카드 생성",
            catch_response=True,
        ) as response:
            if response.status_code == 201:
                data = response.json()
                self.created_card_id = data.get("data", {}).get("id") or data.get("id", random.choice(TEST_CARD_IDS))
                response.success()

    @task
    def step5_create_attempt(self):
        """Step 5: Attempt 생성 (녹음 시도 생성)"""
        card_id = getattr(self, "created_card_id", random.choice(TEST_CARD_IDS))
        payload = {
            "durationSeconds": random.randint(30, 120),
        }
        with self.client.post(
            f"/cards/{card_id}/attempts",
            json=payload,
            headers=self.get_headers(),
            name="[Load] 5. Attempt 생성",
            catch_response=True,
        ) as response:
            if response.status_code == 201:
                data = response.json()
                self.attempt_id = data.get("data", {}).get("attemptId") or data.get("attemptId", 1)
                response.success()
            else:
                response.failure(f"Failed with status {response.status_code}: {response.text}")

    @task
    def step6_check_feedback(self):
        """Step 6: 피드백 결과 조회"""
        card_id = getattr(self, "created_card_id", random.choice(TEST_CARD_IDS))
        attempt_id = getattr(self, "attempt_id", 1)

        self.client.get(
            f"/cards/{card_id}/attempts/{attempt_id}",
            headers=self.get_headers(),
            name="[Load] 6. 피드백 결과 조회",
        )

        # 전체 시나리오 완료 시간 계산 및 기록
        if self.scenario_start_time:
            total_time = int((time.time() - self.scenario_start_time) * 1000)
            self.client.request(
                "SCENARIO",
                "/full_scenario",
                name="[Load] 전체 시나리오",
                response_time=total_time,
                response_length=0,
                exception=None,
                context={}
            )

        self.interrupt()


class LoadTestUser(HttpUser):
    """Load Test 사용자 - 일정한 부하 유지"""
    wait_time = between(2, 5)  # 각 태스크 사이 2~5초 대기
    tasks = [FirstLearningScenario]

```

## 나. Stress Test
### 1) 목적
밥을 먹고 공부하는 사용자, 밥을 먹고 조금 쉬었다가 공부하는 사용자 그리고 밥을 먹고 개인적인 시간을 보내다가 일을 하는 사용자처럼 공부를 하면서 MINE 서비스를 사용하는 사용자는 누적될 것이라고 판단하였기 때문에 Stress Test로 누적 부하를 견디는지 확인하기 위함

### 2) 진행 방법

>  p95가 UX와 가장 밀접하다고 판단되어 해당 수치를 응답속도 측정 기준으로 선정

1. Locust 툴을 사용하여 시나리오 1에 대한 스트레스 테스트를 진행한다
2. 각 API 별로 p95 응답속도를 측정한다.
3. 사용자가 느려지다고 느끼는 400ms와 서비스 불능시의 동시접속자 및 RPS등의 수치를 얻어낸다.
4. 해당 수치들로 서비스 가용성을 예상하고 확장성 기준시에 사용한다.

### 3) 측정 항목 기준점 이유

1. 400ms -> 사용자 입장에서 느리다고 판단
- 이유 찾을 필요
2. 백엔드 Response Fail
- 백엔드 서비스가 더 이상 응답을 해주지 못할 시, 서버가 다운되었다고 판단하여 해당 상황이 되는 동시 사용자 수 측정


### 4) 결과
#### 4.1 응답속도 400ms : 초당 10초 증가 980명
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/0344640d-6538-4742-8705-380f166bad04" />

- 초당 10명씩 증가한 980명 동시접속자 도달시 450ms 도달
- 동시접속자 980명 및 RPS 약 136 일 때, 서비스 느려짐

#### 4.2 서비스 다운 : 초당 5명 증가 4000명
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/9c6ef98b-3815-4aaa-acc9-4b8293cc1036" />
- 초당 5명씩 증가하는 동시접속자 4000명일시, 서버가 다운되는것을 확인 가능

#### 4.3 측정시 사용된 코드

실행 명령어
```bash
locust -f load_test/scenario/first_learning/stress_test/p95_threshold.py \
  --host=http://3.39.31.181:8080

```

실행 코드
```python
"""
=============================================================================
MINE 스트레스 테스트 - p95 임계점 찾기
=============================================================================
목적:
  - p95 응답 시간이 400ms를 넘어가는 지점 파악
  - 사용자가 누적될 때 성능 저하가 시작되는 시점 확인

테스트 설정:
  - 동시 사용자: 0 → 50명 (점진적 증가, 필요시 더 늘림)
  - 증가율: 초당 1명 (천천히 증가하여 세밀하게 관찰)
  - 실행 시간: 수동 중단 (p95 > 400ms 도달 시)
  - 특징: 사용자가 누적되면서 응답 시간 추이 관찰

실행 방법:
  # Web UI 모드 (권장)
  locust -f load_test/scenario/first_learning/stress_test/p95_threshold.py \\
    --host=http://3.39.31.181:8080

  # Headless 모드
  locust -f load_test/scenario/first_learning/stress_test/p95_threshold.py \\
    --host=http://3.39.31.181:8080 \\
    --users 50 --spawn-rate 1 --headless

측정 방법:
  1. Web UI에서 Charts 탭 열기
  2. Response Times (ms) 그래프에서 95th percentile 라인 주시
  3. p95가 400ms를 넘어가는 순간 Stop 버튼 클릭
  4. Statistics 탭에서 해당 시점의 동시 사용자 수 기록

측정 목표:
  - p95 = 400ms 시점의 동시 사용자 수
  - 해당 시점의 평균 응답 시간
  - 해당 시점의 RPS (Requests Per Second)
=============================================================================
"""

import random
import sys
import os
import time

sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "..", ".."))

from locust import HttpUser, task, between, SequentialTaskSet, events
from locust.runners import STATE_STOPPING, STATE_STOPPED
from config.settings import (
    AUTH_TOKEN,
    JWT_TOKENS,
    TEST_USER_IDS,
    TEST_CARD_IDS,
    TEST_CATEGORY_IDS,
    TEST_KEYWORD_IDS,
)

# p95 임계값 (ms)
P95_THRESHOLD = 400


@events.request.add_listener
def check_p95_threshold(request_type, name, response_time, response_length, exception, context, **kwargs):
    """p95가 임계값을 넘으면 자동으로 테스트 중단"""
    if context and hasattr(context, 'environment'):
        runner = context.environment.runner

        if runner.state in [STATE_STOPPING, STATE_STOPPED]:
            return

        stats = runner.stats.total

        if stats.num_requests > 10:  # 최소 10개 요청 후부터 체크
            p95 = stats.get_response_time_percentile(0.95)

            if p95 and p95 > P95_THRESHOLD:
                user_count = runner.user_count
                avg_response_time = stats.avg_response_time
                rps = stats.total_rps

                print(f"\n{'='*80}")
                print(f"🚨 p95 임계값 초과 감지!")
                print(f"{'='*80}")
                print(f"p95 응답 시간: {p95:.2f}ms (임계값: {P95_THRESHOLD}ms)")
                print(f"동시 사용자 수: {user_count}명")
                print(f"평균 응답 시간: {avg_response_time:.2f}ms")
                print(f"RPS: {rps:.2f} req/s")
                print(f"총 요청 수: {stats.num_requests}")
                print(f"성공률: {(1 - stats.fail_ratio) * 100:.2f}%")
                print(f"{'='*80}\n")

                runner.quit()



class FirstLearningScenario(SequentialTaskSet):
    """첫 학습 시나리오"""

    def on_start(self):
        if JWT_TOKENS:
            user_id = random.choice(TEST_USER_IDS)
            self.auth_token = JWT_TOKENS.get(user_id, AUTH_TOKEN)
            self.user_id = user_id
        else:
            self.auth_token = AUTH_TOKEN
            self.user_id = 1

        # 전체 시나리오 시작 시간 기록
        self.scenario_start_time = None

    def get_headers(self):
        return {
            "Authorization": getattr(self, "auth_token", AUTH_TOKEN),
            "Content-Type": "application/json",
        }

    @task
    def step1_main_page(self):
        # 시나리오 시작 시간 기록
        self.scenario_start_time = time.time()

        self.client.get(
            "/users/me",
            headers=self.get_headers(),
            name="[Stress-P95] 1. 메인페이지",
        )

    @task
    def step2_select_category(self):
        self.client.get(
            "/categories?isActive=true",
            headers=self.get_headers(),
            name="[Stress-P95] 2. 카테고리 선택",
        )

    @task
    def step3_select_keyword(self):
        category_id = random.choice(TEST_CATEGORY_IDS)
        self.client.get(
            f"/categories/{category_id}/keywords",
            headers=self.get_headers(),
            name="[Stress-P95] 3. 키워드 선택",
        )

    @task
    def step4_create_card(self):
        payload = {
            "categoryId": random.choice(TEST_CATEGORY_IDS),
            "keywordId": random.choice(TEST_KEYWORD_IDS),
            "title": f"테스트 카드 {random.randint(1, 9999)}",
        }
        with self.client.post(
            "/cards",
            json=payload,
            headers=self.get_headers(),
            name="[Stress-P95] 4. 카드 생성",
            catch_response=True,
        ) as response:
            if response.status_code == 201:
                data = response.json()
                self.created_card_id = data.get("data", {}).get("id") or data.get("id", random.choice(TEST_CARD_IDS))
                response.success()

    @task
    def step5_create_attempt(self):
        card_id = getattr(self, "created_card_id", random.choice(TEST_CARD_IDS))
        payload = {
            "durationSeconds": random.randint(30, 120),
        }
        with self.client.post(
            f"/cards/{card_id}/attempts",
            json=payload,
            headers=self.get_headers(),
            name="[Stress-P95] 5. Attempt 생성",
            catch_response=True,
        ) as response:
            if response.status_code == 201:
                data = response.json()
                self.attempt_id = data.get("data", {}).get("attemptId") or data.get("attemptId", 1)
                response.success()
            else:
                response.failure(f"Failed with status {response.status_code}: {response.text}")

    @task
    def step6_check_feedback(self):
        card_id = getattr(self, "created_card_id", random.choice(TEST_CARD_IDS))
        attempt_id = getattr(self, "attempt_id", 1)

        self.client.get(
            f"/cards/{card_id}/attempts/{attempt_id}",
            headers=self.get_headers(),
            name="[Stress-P95] 6. 피드백 조회",
        )
        self.interrupt()


class P95ThresholdUser(HttpUser):
    """p95 임계점 찾기 사용자"""
    wait_time = between(2, 5)
    tasks = [FirstLearningScenario]

```





## 다. Spike Test
### 1) 목적
시험기간이나 면접기간 때 많이 확 몰리는 환경에서의 트래픽을 테스트 하기 위함




### 2. 진행 방법
- 스트레스 테스트와 동일


### 3. 결론 
#### 4.1 응답속도 400ms : 95명 스파이크
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/d7d60e7b-509c-448c-b689-f0e0293ce9a3" />

- 기존 동시접속자 10명 잔류 중, 스파이크 95명일때 440ms 도달 확인 가능
- 스파이 95명이상 들어오면 사용자 입장에서 느리다고 판단 가능


#### 4.2 서비스 다운 : 3000명 스파이크

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/83d675f3-6bf7-4587-b0f2-0dcf96afecf0" />

- 동시접속자 3000명시, 서버가 요청의 80%가 Request Failed를 내는 것을 확인 가능
- 80% 사용자에게 응답을 못하므로가 서비스 다운이라고 판단 가능



#### 4.3 측정시 사용된 코드



실행 명령어
```bash
locust -f load_test/scenario/first_learning/spike_test/p95_threshold.py \
  --host=http://3.39.31.181:8080

```



실행 코드
```python
"""
=============================================================================
MINE 스파이크 테스트 - p95 임계점 찾기
=============================================================================
목적:
  - 급격한 트래픽 증가 시 p95 응답 시간이 400ms를 넘어가는 지점 파악
  - 시험기간/면접기간처럼 갑자기 몰리는 상황에서 성능 저하 시작 지점 확인

테스트 설정:
  - 동시 사용자: 0 → 100명 (빠르게 증가)
  - 증가율: 초당 5명 (급격한 증가)
  - 실행 시간: 수동 중단 (p95 > 400ms 도달 시)
  - 특징: 짧은 시간에 급격한 부하 증가, 성능 한계 지점 관찰

실행 방법:
  # Web UI 모드 (권장)
  locust -f load_test/scenario/first_learning/spike_test/p95_threshold.py \
    --host=http://3.39.31.181:8080

  # Headless 모드
  locust -f load_test/scenario/first_learning/spike_test/p95_threshold.py \
    --host=http://3.39.31.181:8080 \
    --users 100 --spawn-rate 5 --headless

측정 방법:
  1. Web UI에서 Charts 탭 열기
  2. Response Times (ms) 그래프에서 95th percentile 라인 주시
  3. p95가 400ms를 넘어가는 순간 자동으로 중단됨
  4. 콘솔 출력에서 해당 시점의 동시 사용자 수 확인

측정 목표:
  - 급격한 트래픽 증가 시 p95 = 400ms 시점의 동시 사용자 수
  - 해당 시점의 평균 응답 시간
  - 해당 시점의 RPS (Requests Per Second)
=============================================================================
"""

import random
import sys
import os
from locust import constant


sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "..", ".."))

from locust import HttpUser, task, between, SequentialTaskSet, events
from locust.runners import STATE_STOPPING, STATE_STOPPED
from config.settings import (
    AUTH_TOKEN,
    JWT_TOKENS,
    TEST_USER_IDS,
    TEST_CARD_IDS,
    TEST_CATEGORY_IDS,
    TEST_KEYWORD_IDS,
)

# p95 임계값 (ms)
P95_THRESHOLD = 400


@events.request.add_listener
def check_p95_threshold(request_type, name, response_time, response_length, exception, context, **kwargs):
    """p95가 임계값을 넘으면 자동으로 테스트 중단"""
    if context and hasattr(context, 'environment'):
        runner = context.environment.runner

        if runner.state in [STATE_STOPPING, STATE_STOPPED]:
            return

        stats = runner.stats.total

        if stats.num_requests > 10:  # 최소 10개 요청 후부터 체크
            p95 = stats.get_response_time_percentile(0.95)

            if p95 and p95 > P95_THRESHOLD:
                user_count = runner.user_count
                avg_response_time = stats.avg_response_time
                rps = stats.total_rps

                print(f"\n{'='*80}")
                print(f"🚨 p95 임계값 초과 감지! (Spike Test)")
                print(f"{'='*80}")
                print(f"p95 응답 시간: {p95:.2f}ms (임계값: {P95_THRESHOLD}ms)")
                print(f"동시 사용자 수: {user_count}명")
                print(f"평균 응답 시간: {avg_response_time:.2f}ms")
                print(f"RPS: {rps:.2f} req/s")
                print(f"총 요청 수: {stats.num_requests}")
                print(f"성공률: {(1 - stats.fail_ratio) * 100:.2f}%")
                print(f"{'='*80}\n")

                runner.quit()



class FirstLearningScenario(SequentialTaskSet):
    """첫 학습 시나리오"""

    def on_start(self):
        if JWT_TOKENS:
            user_id = random.choice(TEST_USER_IDS)
            self.auth_token = JWT_TOKENS.get(user_id, AUTH_TOKEN)
            self.user_id = user_id
        else:
            self.auth_token = AUTH_TOKEN
            self.user_id = 1

    def get_headers(self):
        return {
            "Authorization": getattr(self, "auth_token", AUTH_TOKEN),
            "Content-Type": "application/json",
        }

    @task
    def step1_main_page(self):
        self.client.get(
            "/users/me",
            headers=self.get_headers(),
            name="[Spike-P95] 1. 메인페이지",
        )

    @task
    def step2_select_category(self):
        self.client.get(
            "/categories?isActive=true",
            headers=self.get_headers(),
            name="[Spike-P95] 2. 카테고리 선택",
        )

    @task
    def step3_select_keyword(self):
        category_id = random.choice(TEST_CATEGORY_IDS)
        self.client.get(
            f"/categories/{category_id}/keywords",
            headers=self.get_headers(),
            name="[Spike-P95] 3. 키워드 선택",
        )

    @task
    def step4_create_card(self):
        payload = {
            "categoryId": random.choice(TEST_CATEGORY_IDS),
            "keywordId": random.choice(TEST_KEYWORD_IDS),
            "title": f"테스트 카드 {random.randint(1, 9999)}",
        }
        with self.client.post(
            "/cards",
            json=payload,
            headers=self.get_headers(),
            name="[Spike-P95] 4. 카드 생성",
            catch_response=True,
        ) as response:
            if response.status_code == 201:
                data = response.json()
                self.created_card_id = data.get("data", {}).get("id") or data.get("id", random.choice(TEST_CARD_IDS))
                response.success()

    @task
    def step5_create_attempt(self):
        card_id = getattr(self, "created_card_id", random.choice(TEST_CARD_IDS))
        payload = {
            "durationSeconds": random.randint(30, 120),
        }
        with self.client.post(
            f"/cards/{card_id}/attempts",
            json=payload,
            headers=self.get_headers(),
            name="[Spike-P95] 5. Attempt 생성",
            catch_response=True,
        ) as response:
            if response.status_code == 201:
                data = response.json()
                self.attempt_id = data.get("data", {}).get("attemptId") or data.get("attemptId", 1)
                response.success()
            else:
                response.failure(f"Failed with status {response.status_code}: {response.text}")

    @task
    def step6_check_feedback(self):
        card_id = getattr(self, "created_card_id", random.choice(TEST_CARD_IDS))
        attempt_id = getattr(self, "attempt_id", 1)

        self.client.get(
            f"/cards/{card_id}/attempts/{attempt_id}",
            headers=self.get_headers(),
            name="[Spike-P95] 6. 피드백 조회",
        )
        self.interrupt()


class P95ThresholdUser(HttpUser):
    """Spike p95 임계점 찾기 사용자"""
    wait_time = constant(1)  # Spike 상황에서는 대기 시간을 짧게
    tasks = [FirstLearningScenario]


```






# 6. 결과


가. 시나리오 중, 사용자가 가장 많이 사용되어질 것으로 예상되는 복습에 사용되는 api들의 응답속도를 측정

나. 기준 동시접속자 10명 로듵 테스트 진행시 p95 82ms까지 나오는거 확인

다. 스트레스 테스트

- 초당 10명씩 증가한 980 동시접속자 도달시 400ms 도달 → 동시접속자 980명 및 RPS 약 750 일 때, 서비스 느려진다고 판단 가능
- 초당 10명씩 증가한 4000명 동시접속자 10분동안 부하시 서버 다운되는 것을 확인할 수 있음

마. 스파이크 테스트

- 95명 동시접속자 스파이크시 메인 페이지 접속 440ms → 95명 동시 접속자부터 사용자는 서비스가 느려진다고 체감
- 3000명 동시접속자 스파이크시 request failed 반환 → 3000명 부터 서비스가 정상응답을 답하지 못한다고 판단

# 7. 결과 요약

## 서비스 개요

| 항목 | 내용 |
| --- | --- |
| 서비스 설명 | 말하면서 공부하고 피드백을 받아 학습 내용을 내 것으로 만드는 MINE 플랫폼 |

## 인프라 스펙

| 항목 | 내용 |
| --- | --- |
| 인스턴스 | t4g.medium (단일 인스턴스) |
| CPU | 2 Core |

## 서비스 구성

| 구분 | 기술 |
| --- | --- |
| 백엔드 | Spring Boot |
| 프론트엔드 | Next.js |
| AI 서버 | FastAPI |

## 커버 가능 동시접속자

| 구분 | 스트레스 테스트 (누적 증가) | 스파이크 테스트 (급격 증가) |
| --- | --- | --- |
| 증가 방식 | 초당 10명 증가 | 순간 유입 (스파이크) |
| 사용자 체감 느려짐 (p95 ≥ 400ms) | 980명 | 95명 |
| 서비스 다운 (정상 응답 불가) | 4000명 | 3000명 |


