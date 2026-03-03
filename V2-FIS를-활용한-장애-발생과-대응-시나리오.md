# 1. 개요

## 1.1 문서 목적

AWS FIS를 활용하여 의도적으로 장애를 주입하고, 이에 대한 대응 프로세스와 실험 결과 및 개선 사항을 정리한 문서이다.
## 1.2 목차

1) 개요
2) 장애의 정의
3) 장애 주입 필요성
2) ASG 환경에서 인스턴스 하나가 다운된 상황
3) 1번과 같은 환경에서 AZ가 문제가 생긴 상황


# 2. 장애의 정의
## 2.1 사용자 입장에서 장애 상황
 > [장애2](https://stdict.korean.go.kr/search/searchView.do?word_no=476310&searchKeywordTo=3)(障礙)「명사」 「1」 어떤 사물의 진행을 가로막아 거치적거리게 하거나 충분한 기능을 하지 못하게 함. 또는 그런 일.[전체 보기](https://stdict.korean.go.kr/search/searchResult.do#none)

- 사용자에게 응답이  느리게 오는 것
- 사용자에게 응답이  안오게 오는 것

## 2.2 장애의 인프라적 원인 시나리오

- `애플레케이션 인스턴스가 1개 다운` :  시험기간이나 공채 기간의 오후 8시~10시에 트래픽이 너무 몰려 다운된 인스턴스로 가던 트래픽이 기존 인스턴스로 이동해, 해당 인스턴스가 받을 수 있는 트래픽보다 더 많은 트래픽이 몰려 사용자에게 응답이 느리게 가거나 안갈 수 있다.
- `AZ(가용 영역) 장애 발생` : 현재 사용 중인 서울 리전 내 특정 AZ에 인프라 장애(전원·네트워크 등)가 발생하여 해당 영역에 배포된 인스턴스들이 동시에 접근 불가 상태가 될 경우, 전체 서비스 처리 용량이 감소하고 남은 AZ 인스턴스로 트래픽이 집중되어 사용자 응답이 지연되거나 일부 요청이 실패할 수 있다.


# 3. 장애 주입의 필요성

## 3.1 AWS 관점

 현재 AWS를 사용하여 여러 AWS 서비스들이 문제가 사용자 응답에 영향을 미치는 것을 무시할 수 없다.

## 3.2 서비스적 관점
사용자에게 응답을 정상적으로 제공하지 못하게 만드는 장애가 일어날 수 있는 서비스가 4지점이나 있다. 

Mine 서비스는 현재 BE,FE, AI 및 외부 Runpod 서버를 사용하여 MVP 핵심 기능인 음성 피드백 서비스를 제공중이다. 사용자 여정에 모든 서비스가 개입중이고 해당 서비스의 인프라에 문제가 생겼을 시, 사용자는 느린 응답을 받거나 아예 응답을 못받을 수 있다.

# 4. ASG 환경에서 인스턴스 하나가 다운된 상황
## 4.1 상황

> 백엔드 인스턴스가 2개가 디폴트인 ASG에서 하나가 문제가 생겨 다운되었지만, ASG 자체에 문제가 생겨 인스턴스가 띄워지지 않아 트래픽 분산이 정상적으로 이루어지지 않는 상황

### 4.1.1  부하테스트
> k6 사용

- soak 테스트
- 동시접속자 3000명
- Get /categories
- 10분

### 4.1.2 FI

- 백엔드 인스턴스 1개 중지
- **FIS Action**: `aws:ec2:stop-instances`
- **대상**: `mine_mvp1_be_asg` 중 1개
- **주입 시간**: 5분

### 4.1.3 ASG 제한

- 백엔드 Release 서버 ASG 그룹 새로운 인스턴스 Lanch 정지
    
<img width="516" height="116" alt="Image" src="https://github.com/user-attachments/assets/5473f1da-8ae6-4fd8-b583-c6143af416e9" />    
    
- ASG의 장애를 표현하고자함

### 4.1.4 API Base Line

> 부하 없었던 정상 트래픽을 가지고 있는 release 서버 2026.02.20 00:00:00 ~ 2026.03.01 11:59:59 시간대 API별 p95 API 응답 속도 리스트 사용

| URI | p95 (ms) |
| --- | --- |
| /auth/logout | 88.4 |
| /auth/oauth/{provider} | 256 |
| /cards | 14.3 |
| /cards/{cardId} | 54.8 |
| /cards/{cardId}/attempts | 66.8 |
| /cards/{cardId}/attempts/{attemptId} | 48.7 |
| /cards/{cardId}/attempts/{attemptId}/upload-complete | 22600 |
| /categories | 20 |
| /categories/{categoryId}/keywords | 60.8 |
| /keywords | 6.75 |
| /learning/presigned-url | 66.8 |
| /learning/warmup | 22.1 |
| /pvp/histories | 167 |
| /pvp/rooms | 73.2 |
| /pvp/rooms/submissions/{submissionId}/complete | 66.3 |
| /pvp/rooms/{roomId} | 38.6 |
| /pvp/rooms/{roomId}/join | 66.4 |
| /pvp/rooms/{roomId}/result | 88.6 |
| /pvp/rooms/{roomId}/start-recording | 36.1 |
| /pvp/rooms/{roomId}/submissions | 55.1 |
| /users/me | 7.09 |
| /users/me/profile-image/presigned-url | 617 |
| /users/nickname/check | 22.1 |
| /ws/** | 85.0 |

## 4.2 실행

### 4.2.1 순서

1) 부하테스트 실행

2) FI 실행

3) 알림 관측

## 4.3 결과 예상

### 4.3.1 모니터링

<img width="1418" height="908" alt="Image" src="https://github.com/user-attachments/assets/960e8de2-09d6-4673-901d-d922d980aa3c" />

- get /catergories 의 초당 요청 횟수 증가
- get /catergories 200 응답 퍼센테이지 감소
- get /catergories의 API p95 응답지연 증가
- get /catergories의 API p99 응답지연 증가

### 4.3.2 알림

1) Discord 인스턴스 수 부족 경고

<img width="594" height="640" alt="image" src="https://github.com/user-attachments/assets/f0ca822c-7809-4b06-85f4-b56201b771c1" />

2) Discord API 응답시간 경고

<img width="734" height="760" alt="image" src="https://github.com/user-attachments/assets/43517837-c8c4-4862-aacb-62b30f3877ee" />

3) Discord 500 에러 증가 경고

<img width="738" height="694" alt="image" src="https://github.com/user-attachments/assets/cb82ebeb-2005-493e-bd84-84712a8df053" />

## 4.4 결과

### 4.4.1 모니터링

<img width="1398" height="918" alt="image" src="https://github.com/user-attachments/assets/7b10e623-8035-4176-a26a-937677f2df64" />

P95가 21:06분부터 baseline을 넘어 5분동안 지속되고 21:12분에 23.04ms를 찍는 것을 확인할 수 있다.

### 4.4.2 Discord asg 인스턴스 수 부족 경고

<img width="734" height="702" alt="image" src="https://github.com/user-attachments/assets/99225c28-9f47-45b1-b338-c9cebcad6af0" />

인스턴스의 개수가 크기조절 한도 최소값보다 작은 asg에 문제가 있는 상황에 대한 알림이 도착

### 4.4.3 API 응답시간 지연 알람

<img width="544" height="540" alt="image" src="https://github.com/user-attachments/assets/e3d0ae65-5262-4e2f-aa3e-556569f38727" />


2.4.1 에서 언급한, 5분동안 baseline을 넘은, 21:12분에 23.04ms /categores api 응답시간 지연 감지 알림이 도착

### 4.4.4 Discord 500 에러 증가 경고

500에러가 발생하지 않아 해당 알림이 오지 않았다.

## 4.5 대응 방법

### 4.5.1 AWS ASG 접속해서 문제 해결

### 4.5.2 인스턴스 정상 복구 알림 대기

<img width="640" height="674" alt="image" src="https://github.com/user-attachments/assets/de138991-2281-4c0b-b359-af59b61b40ff" />


ASG가 정상적으로 동작하여 최소 개수보다 인스턴스가 띄워지면 해당알림이 도착한다.

### 4.5.3 트래픽 관측

4.3의 알림에 나온 바로가기 (http://localhost:3333/d/adx8tjx)의 **PR 95 Requests Duration 패널과 2.4의 API baseline을 참고하여 응답시간 정상화를 확인한다.**

### 4.5.4 장애 대응 일지 작성

<img width="2466" height="700" alt="image" src="https://github.com/user-attachments/assets/ad1869f4-eada-4b89-bf45-be48e6303cc0" />


## 4.6 도입 후 개선된 사항

1) 개발자 혹은 인프라 팀원들에게 장애를 알림을 알려주어 발생시 즉시 조치할 수 있을 뿐더러, 대응 프로세스까지 제공하여 조치에 걸리는 시간을 줄일 수 있다.

2) 팀원들과 장애를 공유하여 같은 장애가 일어날 시, 추적에 용이하다.

## 4.7 고찰

1) 새로 띄워진 인스턴스 자체에 문제가 생기는 경우에 대한 알림 추가 필요

2) 해당 값이 100% 참값은 아니기 때문에 지속적인 baseline에 대한 지속적인 유효성 검사 필요

# 5. 1번과 같은 환경에서 AZ가 문제가 생긴 상황

## 5.1 시나리오 정의

- **장애 유형**: 특정 AZ 장애
- **가정 상황** : 트래픽이 있는 상태에서 AZ에 있는 `mine_mvp1_be_asg` 소속 BE 인스턴스가

전부 중지(stop)된 상황 → AZ 장애 상태를 가정

- **FIS Action**: `aws:ec2:stop-instances (AZ filter)`
- **대상**: 특정 AZ 내 `mine_mvp1_be_asg` 전체 인스턴스
- **주입 시간**: 5분

## 5.2 정상 상황

- AZ 장애 실험에 앞서, Release 환경에서의 **정상 상태(Baseline)** 를 정의하기 위해 인위적인 트래픽(k6)을 주입하여 API 응답 성능과 에러율을 측정하였다.

**실험 방법**

- 도구: k6
- 동시 사용자: 50 VUs
- 테스트 시간: 5분
- 대상 API: `GET /categories`
- 평균 RPS: 약 100~120 req/s
- 최대 피크: 약 331 req/s

> `/categories`를 선택한 이유는 Release 환경에서 인증이 필요 없는 API로, 정상 상태의 기본 처리 성능을 확인하기에 적합했기 때문이다.

**실험 결과**

- k6, Grapana 결과 확인 이미지
    
<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/7c01cf3a-14e7-4bfd-ae36-75fd6238c7df" />    

<img width="1482" height="154" alt="image" src="https://github.com/user-attachments/assets/c6987515-009b-4231-bff3-acb4b4c97769" />

    
<img width="1532" height="166" alt="image" src="https://github.com/user-attachments/assets/26002033-39a2-4371-8596-59c8d1a71585" />    

- k6(클라이언트 관점) 기준 p95: 18.3ms
- Grafana(서버 관점) 기준 `/categories` p95: 3.65ms
- 5xx 에러율: 0%
- 타임아웃 없음

100~300 RPS 구간에서도 응답시간 급등 없이 안정적으로 유지되었다.

**정상 기준정의**

- AZ 장애 실험 시 비교 기준은 다음과 같이 설정한다.
- 이 기준을 초과하는 경우 이상 상태로 판단한다.

| 항목 | 정상 기준 |
| --- | --- |
| p95 | 20ms 이하 |
| p99 | 20ms 이하 |
| 5xx 비율 | 0~0.1% |
| RPS 유지 | 100~300 RPS 구간 정상 처리 |

## 5.3 AZ 장애 실험 결과

### 5.3.1 실험 진행 순서

- k6를 통해 50 VU 트래픽을 선주입하여 정상 상태를 2분간 유지
- FIS를 통해 ap-northeast-2c AZ의 `mine_mvp1_be_asg` 인스턴스를 전체 stop
- 5분간 장애 상태 유지
- 5분 후 자동 start 설정에 따라 인스턴스 재기동
- 복구 이후 지표 정상화 여부 관측

### 5.3.2 인프라 관점 결과

<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/093bb2cd-d055-4ed3-afab-ade7a52702d9" />

<img width="1400" height="300" alt="image" src="https://github.com/user-attachments/assets/afbbddcf-c601-4e1a-b140-2c2b8b84865b" />


- 특정 AZ 인스턴스 stop 정상 동작 확인
- ASG `InService/Desired < 1` 경고 발생
- ALB HealthyHostCount 감소 확인
- 트래픽이 남은 AZ 인스턴스로 자동 재분배됨
- 5분 후 인스턴스 자동 기동 및 InService 정상 복구

### 5.3.3 API 관점 결과 (사용자 체감 관점)

**k6 결과**

<img width="1400" height="1200" alt="image" src="https://github.com/user-attachments/assets/ce04887b-ca96-43de-b0db-821d2eb616a0" />



- p95: **20.65ms**
- 평균 응답: 12.76ms
- 실패율: **0.49%**
- 총 요청: 285,098건
- RPS: 약 400 req/s 수준

**Grafana 결과**

<img width="774" height="466" alt="image" src="https://github.com/user-attachments/assets/d3c188f4-f7a4-4376-94f6-0c35038a89d0" />


<img width="2244" height="100" alt="image" src="https://github.com/user-attachments/assets/0cd8e4c7-c316-4412-8df2-cba4aaaecc71" />


- `/categories` p99: 약 69ms
- 장애 시점에 일부 API p95가 600~700ms 구간까지 순간 상승
- 이후 정상 범위로 복귀
- 5xx는 대량 발생하지 않음

### 5.3.4 장애 구간 상세 해석

장애 주입 직후:

1. stop 대상 인스턴스에서 처리 중이던 요청 일부 실패
2. ALB가 unhealthy 감지 후 타겟 제외
3. 남은 AZ 인스턴스로 트래픽 집중
4. 순간적인 latency 상승 발생
5. 이후 응답시간 안정화

실험 중:

- RPS는 유지되었으며
- 전체 서비스 중단은 발생하지 않음
- p95는 정상 기준(20ms)과 유사한 수준 유지

5분 후:

- 인스턴스 자동 start
- InService/Desired 정상 복구
- 지표 안정화

## 5.4 검증 항목

- Multi-AZ 자동 전환 여부
    - 특정 AZ 인스턴스 stop 후
    - ALB가 해당 인스턴스를 unhealthy로 제외
    - 남은 AZ 인스턴스로 자동 전환 확인
    
    → 정상 동작 확인
    
- 트래픽 재분배 여부
    - RPS 감소 없이 유지
    - HealthyHostCount 감소 후 안정화
    - 단일 AZ 인스턴스로 트래픽 집중 확인
    
    → 재분배 정상 동작
    
- 완전 중단 여부
    - 전체 서비스 중단 없음
    - 일부 요청 실패(0.49%) 발생
    - 대규모 5xx 폭증 없음
    
    → 완전 중단 없음
    
- 복구 후 재정렬 여부
    - 5분 후 인스턴스 자동 start
    - InService/Desired = 1로 회복
    - p95 정상화
    - HealthyHostCount 정상 복구
    
    → 자동 복구 정상 동작
    

### 5.4.1 결론

- 단일 AZ 장애 상황에서 일부 요청 실패(0.49%) 및 순간적인 응답시간 상승이 발생하였으나, 전체 서비스는 중단되지 않았으며 RPS도 유지되었다.
- 이는 현재 Release 인프라가 단일 AZ 손실에 대해 기본적인 고가용성을 확보하고 있음을 의미한다.
- Release와 Prod 환경이 동일한 구조로 구성되어 있으므로, Prod 환경에서도 동일한 수준의 AZ 장애 대응 능력을 기대할 수 있다.
- 다만, 장애 전환 시점에 일부 요청 실패가 발생하였으므로, 추후 connection draining 시간 조정 및 ALB 헬스체크 최적화를 통해 전환 구간의 손실을 더욱 줄일 수 있을 것으로 판단된다.
