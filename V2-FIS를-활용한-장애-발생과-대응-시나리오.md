# 1. 개요

## 1.1 문서 목적ㄴ

AWS ASG의 인스턴스 증가에 제한 걸린 상황일 때, 장애 알림과 대응에 대한 케이스를 정리한 문서이다.

## 1.2 목차

1) 개요
2) ASG 환경에서 인스턴스 하나가 다운된 상황
3) 1번과 같은 환경에서 AZ가 문제가 생긴 상황

# 2. ASG 환경에서 인스턴스 하나가 다운된 상황
## 2.1 상황

> 백엔드 인스턴스가 2개가 디폴트인 ASG에서 하나가 문제가 생겨 다운되었지만, ASG 자체에 문제가 생겨 인스턴스가 띄워지지 않아 트래픽 분산이 정상적으로 이루어지지 않는 상황

### 2.1.1  부하테스트
> k6 사용

- soak 테스트
- 동시접속자 3000명
- Get /categories
- 10분

### 2.1.2 FI

- 백엔드 인스턴스 1개 중지
- **FIS Action**: `aws:ec2:stop-instances`
- **대상**: `mine_mvp1_be_asg` 중 1개
- **주입 시간**: 5분

### 2.1.3 ASG 제한

- 백엔드 Release 서버 ASG 그룹 새로운 인스턴스 Lanch 정지
    
<img width="516" height="116" alt="Image" src="https://github.com/user-attachments/assets/5473f1da-8ae6-4fd8-b583-c6143af416e9" />    
    
- ASG의 장애를 표현하고자함

### 2.1.4 API Base Line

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

## 2.2 실행

### 3.2.1 순서

1) 부하테스트 실행

2) FI 실행

3) 알림 관측

## 2.3 결과 예상

### 2.3.1 모니터링

<img width="1418" height="908" alt="Image" src="https://github.com/user-attachments/assets/960e8de2-09d6-4673-901d-d922d980aa3c" />

- get /catergories 의 초당 요청 횟수 증가
- get /catergories 200 응답 퍼센테이지 감소
- get /catergories의 API p95 응답지연 증가
- get /catergories의 API p99 응답지연 증가

### 2.3.2 알림

1) Discord 인스턴스 수 부족 경고

<img width="594" height="640" alt="image" src="https://github.com/user-attachments/assets/f0ca822c-7809-4b06-85f4-b56201b771c1" />

2) Discord API 응답시간 경고

<img width="734" height="760" alt="image" src="https://github.com/user-attachments/assets/43517837-c8c4-4862-aacb-62b30f3877ee" />

3) Discord 500 에러 증가 경고

<img width="738" height="694" alt="image" src="https://github.com/user-attachments/assets/cb82ebeb-2005-493e-bd84-84712a8df053" />

## 2.4 결과

### 2.4.1 모니터링

<img width="1398" height="918" alt="image" src="https://github.com/user-attachments/assets/7b10e623-8035-4176-a26a-937677f2df64" />

P95가 21:06분부터 baseline을 넘어 5분동안 지속되고 21:12분에 23.04ms를 찍는 것을 확인할 수 있다.

### 2.4.2 Discord asg 인스턴스 수 부족 경고

<img width="734" height="702" alt="image" src="https://github.com/user-attachments/assets/99225c28-9f47-45b1-b338-c9cebcad6af0" />

인스턴스의 개수가 크기조절 한도 최소값보다 작은 asg에 문제가 있는 상황에 대한 알림이 도착

### 2.4.3 API 응답시간 지연 알람

<img width="550" height="548" alt="image" src="https://github.com/user-attachments/assets/5d169873-4772-4055-aa29-039d04bb33b3" />



2.4.1 에서 언급한, 5분동안 baseline을 넘은, 21:12분에 23.04ms /categores api 응답시간 지연 감지 알림이 도착

### 2.4.4 Discord 500 에러 증가 경고

500에러가 발생하지 않아 해당 알림이 오지 않았다.

## 2.5 대응 방법

### 2.5.1 AWS ASG 접속해서 문제 해결

### 2.5.2 인스턴스 정상 복구 알림 대기

<img width="640" height="674" alt="image" src="https://github.com/user-attachments/assets/de138991-2281-4c0b-b359-af59b61b40ff" />


ASG가 정상적으로 동작하여 최소 개수보다 인스턴스가 띄워지면 해당알림이 도착한다.

### 2.5.3 트래픽 관측

4.3의 알림에 나온 바로가기 (http://localhost:3333/d/adx8tjx)의 **PR 95 Requests Duration 패널과 2.4의 API baseline을 참고하여 응답시간 정상화를 확인한다.**

### 2.5.4 장애 대응 일지 작성

<img width="2466" height="700" alt="image" src="https://github.com/user-attachments/assets/ad1869f4-eada-4b89-bf45-be48e6303cc0" />


## 2.6 도입 후 개선된 사항

1) 개발자 혹은 인프라 팀원들에게 장애를 알림을 알려주어 발생시 즉시 조치할 수 있을 뿐더러, 대응 프로세스까지 제공하여 조치에 걸리는 시간을 줄일 수 있다.

2) 팀원들과 장애를 공유하여 같은 장애가 일어날 시, 추적에 용이하다.

## 2.7 고찰

1) 새로 띄워진 인스턴스 자체에 문제가 생기는 경우에 대한 알림 추가 필요

2) 해당 값이 100% 참값은 아니기 때문에 지속적인 baseline에 대한 지속적인 유효성 검사 필요
