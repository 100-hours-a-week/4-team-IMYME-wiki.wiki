# 📘 V3 운영 과정 및 오픈 후 이슈 리포트

### 📌 설계 문서 참조

- [설계 5단계: Kubernetes 클러스터 설계 (kubeadm 기반)](<https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BCloud%5D-%EC%84%A4%EA%B3%84-5%EB%8B%A8%EA%B3%84-:-Kubernetes-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0-%EC%84%A4%EA%B3%84-(kubeadm-%EA%B8%B0%EB%B0%98)>)

# 1. 문서 작성 배경 및 범위

## 1.1 작성 목적

- V3에서 도입한 **Kubernetes(kubeadm 기반) 아키텍처 전환 이후 실제 운영 과정에서 발생한 변경 사항과 보완 사항을 정리**
- 설계 단계에서 정의한 Kubernetes 클러스터 구조와 **실제 구현 과정에서 발생한 차이점을 기록**
- 운영 환경 전환 과정에서 발생한 **이슈 및 트러블슈팅 사례를 문서화하여 재발 방지**
- Kubernetes 기반 운영에서의 **이미지 배포 전략, 환경 변수 관리 방식, 서비스 전환 전략 등 운영 기준을 정리**
- 팀 내 Kubernetes 아키텍처 및 운영 방식에 대한 **공통 이해를 확보**

V3는 기존 V2의 **Docker 기반 3-Tier 인프라에서 Kubernetes 기반 컨테이너 오케스트레이션 환경으로 전환**한 단계이다.

이에 따라 운영 방식, 배포 전략, 환경 변수 관리 방식 등 여러 운영 요소가 변화하였으며, 본 문서는 이러한 변화와 실제 운영 경험을 정리하기 위해 작성하였다.

## 1.2 적용 범위

- V3 Kubernetes 아키텍처 전환 이후 운영 전반
  - kubeadm 기반 Kubernetes 클러스터 운영
  - 컨테이너 이미지 배포 및 ECR 연동
  - Kubernetes 환경 변수 관리 방식
  - 서비스 전환 전략 및 운영 기준
- 대상 영역
  - Kubernetes 클러스터 운영 및 배포 전략
  - 컨테이너 이미지 관리 및 인증 방식
  - 환경 변수 및 Secret 관리 전략
  - 서비스 전환 과정 및 운영 정책
  - 오픈 이후 발생한 주요 이슈 및 트러블슈팅 기록

## 1.3 아키텍처

<img width="812" height="941" alt="image" src="https://github.com/user-attachments/assets/583003a4-3879-47ac-a32c-43df6ddadc0d" />

# 2. 설계 대비 변경·보완 사항

## 2.1 ECR 이미지 Pull을 위한 CronJob 도입

### 2.1.1 도입 배경

- V3에서는 Backend, Frontend, AI 모든 애플리케이션 이미지를 **AWS ECR에 저장하고 Kubernetes에서 Pull하여 실행하는 구조** 로 운영한다.
  - ECR은 **토큰 기반 인증 방식**을 사용하며, `aws ecr get-login-password`로 발급되는 인증 토큰은 **약 12시간의 유효 기간**을 가진다.

- 관리형 Kubernetes 서비스(EKS)의 경우, ECR 인증을 위한 **IAM Role 기반 자동 인증(IAM Role for Service Account 등)** 을 사용할 수 있지만,

- 본 프로젝트는 **kubeadm 기반 self-managed Kubernetes 클러스터**이기 때문에 ECR 인증을 자동으로 관리해주는 기능이 존재하지 않는다.

- 따라서 이미지 Pull을 위해 **ECR 인증을 직접 관리해야 하는 상황**이었다.

### 2.1.2 검토했던 방식

초기에는 **노드 IAM 권한을 활용한 자동 인증 방식**을 적용하려고 시도하였다.

- Worker Node에 **ECR Pull 권한(IAM Policy)** 부여
- kubelet이 노드 IAM 권한을 통해 이미지 Pull 수행

그러나 kubeadm 기반 환경에서는

EKS처럼 **ECR 인증이 자동으로 kubelet에 연동되지 않기 때문에** 노드 IAM 권한만으로는 이미지 Pull이 정상적으로 이루어지지 않았다.

또한 kubelet credential provider 방식도 검토하였으나

- 각 노드에 별도 설정이 필요
- 클러스터 구성 복잡도 증가
- 운영 관리 부담 증가

등의 이유로 프로젝트 환경에서는 **운영 난이도가 높다고 판단하였다.**

### 2.1.3 적용 방식

결과적으로 **Kubernetes CronJob을 통해 ECR 인증 Secret을 주기적으로 갱신하는 방식**을 도입하였다.

구조는 다음과 같다.

1. CronJob이 주기적으로 실행
2. `aws ecr get-login-password`로 최신 인증 토큰 발급
3. Kubernetes `docker-registry secret` 갱신
4. Pod 생성 시 해당 Secret을 통해 이미지 Pull 수행

이 방식은

- kubeadm 환경에서도 **구현이 단순하고**
- 노드 설정 변경 없이 **클러스터 내부에서 관리 가능하며**
- ECR 토큰 만료로 인한 **이미지 Pull 실패를 방지**

할 수 있다는 장점이 있었다.

따라서 V3에서는 **운영 단순성과 안정성을 고려하여 CronJob 기반 ECR 인증 갱신 방식**을 적용하였다.

## 2.2 환경 변수 관리 방식 변경 : ConfigMap + Secret → Secret 통합 관리

### 2.2.1 설계 내용

설계 단계에서는 Kubernetes 환경 변수를 **ConfigMap과 Secret으로 분리 관리**할 계획이었다.

- **ConfigMap**
  - 서비스 URL
  - 애플리케이션 설정값
  - 일반 환경 변수
- **Secret**
  - DB 접속 정보
  - JWT Secret
  - 외부 API Key

즉, **일반 설정과 민감 정보를 분리 관리하는 일반적인 Kubernetes 구성 방식**을 고려하였다.

### 2.2.2 실제 운영 적용 방식

실제 구현 과정에서는 **모든 환경 변수를 Secret으로 통합 관리하는 방식**으로 운영하였다.

주요 이유는 다음과 같다.

- **1. 기존 환경 변수 관리 체계와의 일관성**
  - V2에서는 환경 변수를 **SSM Parameter Store에서 중앙 관리**하고 있었으며, 대부분의 값이 다음과 같은 **민감 정보**였다.
    - DB 접속 정보
    - Redis / MQ 접속 정보
    - JWT Secret
    - OAuth Key
    - 내부 서비스 Secret
  - 따라서 Kubernetes 환경에서도 대부분의 환경 변수가 Secret 성격을 가지는 값이었기 때문에 ConfigMap을 별도로 분리 관리할 필요성이 크지 않았다.

- **2. 운영 관리 단순화**
  - ConfigMap과 Secret을 혼용할 경우 환경 변수 관리 방식이 분산될 수 있다.
  - 이에 따라 V3에서는 다음과 같은 기준으로 관리 방식을 단순화하였다.
    - Parameter Store 값을 기반으로 **Kubernetes Secret 생성**
    - Pod 환경 변수는 **Secret을 통해 주입**

이를 통해

- 기존 **SSM 기반 환경 변수 관리 체계와 일관성 유지**
- 환경 변수 관리 위치 단일화
- 민감 정보 관리 정책 단순화

라는 운영상의 장점을 확보하였다.

## 2.3 서비스 전환 전략 : 중단 전환 방식 적용

### 2.3.1 적용 배경

V3에서는 기존 V2 인프라에서 Kubernetes 환경으로 서비스를 전환하는 과정에서 **중단 전환(downtime migration) 방식**을 적용하였다.

일반적으로 Kubernetes 전환 시에는 Blue-Green, Canary 등의 방식으로 **무중단 전환**을 구현할 수 있다.

그러나 본 프로젝트에서는 다음과 같은 이유로 **중단 전환 방식을 선택하였다.**

1. **프로젝트 기간 제약**
   - 본 프로젝트는 교육 과정 내에서 진행되었으며, Kubernetes 클러스터 구축, 네트워크 구성, CI/CD 연동 등 새로운 인프라 구조를 동시에 구현해야 했다.
   - 이 상황에서 무중단 전환까지 포함할 경우 **구현 복잡도와 운영 리스크가 크게 증가할 수 있다고 판단하였다.**

2. **서비스 트래픽 특성**
   - MINE 서비스는 특정 시간대에 트래픽이 집중되는 구조이며 **평일 아침 시간대에는 사용자 이용률이 매우 낮은 특성**이 있다.
   - 따라서 짧은 서비스 중단을 허용하더라도 **운영 영향이 제한적**이라고 판단하였다.

### 2.3.2 적용 방식

서비스 전환은 다음과 같은 단계로 진행하였다.

1. **서브도메인 환경에서 Kubernetes 서비스 구성**
   - Kubernetes 클러스터를 구성한 뒤
   - 기존 운영 도메인과 분리된 **서브도메인 환경에서 서비스 배포**
   - ALB를 통해 Kubernetes Ingress와 연결하여 **사전 테스트 수행**
2. **기능 검증 및 안정성 확인**
   - 주요 기능(API, WebSocket, AI 처리 등) 정상 동작 확인
   - Ingress 라우팅 및 네트워크 동작 검증
3. **ALB 전환을 통한 서비스 전환**
   - 기존 메인 도메인이 연결되어 있던 ALB 대신
   - **서브도메인에서 사용하던 ALB로 메인 도메인을 연결**

이를 통해 Kubernetes 환경으로 서비스 트래픽을 전환하였다.

### 2.3.3 운영 관점 고려사항

이 방식은 짧은 서비스 중단이 발생하지만,

- 기존 서비스 환경과 **Kubernetes 환경을 분리하여 충분한 사전 검증이 가능**
- 실제 트래픽 전환 시 **ALB 연결 변경만으로 빠르게 전환 가능**
- 전환 과정의 **구현 복잡도를 최소화**

할 수 있다는 장점이 있었다.

따라서 V3에서는 **서브도메인 기반 사전 검증 후 ALB 교체 방식의 중단 전환 전략**을 적용하였다.

# 3. 오픈 후 이슈 리포트

## 3.1 PvP WebSocket 연결 401 오류 (Traefik stripPrefix 문제)

### 3.1.1 이슈 개요

- V3 Kubernetes 환경 전환 이후 PvP 모드 접속 시 WebSocket 기반 실시간 통신이 정상 동작하지 않는 문제가 발생하였다.
- 브라우저 개발자 도구에서 다음 WebSocket 관련 요청이 `401 Unauthorized`로 실패하는 현상이 확인되었다.

  ```
  GET https://imymemine.kr/ws/info?token=...
  Status Code: 401 Unauthorized
  ```

- 백엔드 로그에서도 다음과 같이 `/info` 요청이 인증 실패로 기록되었다.

  ```
  Unauthorized error: Full authentication is required to access this resource
  path="/info"
  status="401"
  ```

- PvP 방 생성 및 조회 API는 정상 동작했지만, WebSocket 기반 실시간 상태 동기화가 동작하지 않아 PvP 기능이 정상적으로 작동하지 않는 문제가 발생하였다.

### 3.1.2 원인 분석

문제의 원인은 **Ingress(Traefik) middleware의 `stripPrefix` 설정으로 인해 WebSocket 경로가 변경된 것**이었다.

- Ingress 설정에서 다음과 같이 `/ws` 경로가 prefix 제거 대상에 포함되어 있었다.

  ```
  stripPrefixes:
    - /server
    - /ai
    - /ws
  ```

- WebSocket 연결 과정에서 SockJS는 다음 요청을 수행한다.

  ```
  /ws/info
  ```

- 그러나 Traefik middleware가 `/ws` prefix를 제거하면서 실제 백엔드에는 `/info` 같이 전달되었다.
- 백엔드 WebSocket 설정은 `/ws` 경로를 기준으로 구성되어 있었기 때문에, `/info` 경로로 전달된 요청은 WebSocket 엔드포인트로 인식되지 않았고,Spring Security에서 보호된 일반 API 요청으로 처리되면서 `401 Unauthorized`가 발생하였다.

### 3.1.3 해결 방법

- Traefik middleware에서 `/ws` 경로를 `stripPrefix` 대상에서 제거하여 WebSocket 요청 경로가 그대로 전달되도록 수정하였다.
  ```
  stripPrefixes:
    - /server
    - /ai
  ```

적용 이후 PvP WebSocket 연결이 정상적으로 동작하고 `/ws/info` 요청의 `401` 오류가 해결되었다.

### 3.1.4 운영 관점 회고

- Ingress middleware에서 path prefix를 제거할 때는 WebSocket 엔드포인트와의 호환성을 반드시 고려해야 한다는 점을 확인하였다.

- 특히 SockJS 기반 WebSocket 연결은 `/ws/info`, `/ws/**`와 같은 내부 요청을 사용하기 때문에, prefix strip 설정이 있을 경우 handshake 경로가 변경되어 인증 또는 라우팅 문제가 발생할 수 있다.

- 향후 WebSocket 경로는 prefix strip 대상에서 제외하거나 별도의 middleware로 관리하는 방식이 필요하다는 점을 확인하였다.

## 3.2 테스트 환경과 운영 자원 공유로 인한 DB 커넥션 포화

### 3.2.1 이슈 개요

- 운영 서비스 `imymemine.kr`에서 `/categories`, `/users/me` 등 주요 API 요청 시 `500 Internal Server Error`가 발생하는 문제가 확인되었다.

- 프론트엔드 문제 여부를 확인하기 위해 `curl`로 직접 API 요청을 수행했을 때도 동일하게 `500` 응답이 발생하였다.

- 백엔드 로그에서는 다음과 같은 예외가 반복적으로 기록되었다.

  ```
  Redis command timed out
  ```

- 또한 운영 서버에서 RDS 접속을 시도했을 때 다음과 같은 오류가 확인되었다.

  ```
  FATAL: remaining connec tion slots are reserved for roles with privileges of the   "rds_reserved" role
  ```

### 3.2.2 원인 분석

- 초기에는 Redis timeout 로그로 인해 캐시 장애 가능성을 먼저 의심하였다.

- 그러나 ElastiCache 지표를 확인했을 때 CPU, 메모리, 커넥션 수 모두 큰 이상이 없었으며, 캐시 자체에는 문제가 없는 것으로 판단되었다.

- 이후 RDS 상태를 확인한 결과 **일반 사용자용 DB 커넥션 슬롯이 대부분 소진된 상태**였다.

- 원인을 추적해보니 Kubernetes 테스트 환경(`mine-app-test` namespace)에서도 다음과 같은 **운영 자원을 동일하게 사용하고 있었다.**
  - 운영 RDS
  - 운영 Redis
  - 운영 MQ

- 이로 인해 테스트 환경과 운영 환경의 커넥션이 동시에 누적되었고, 결과적으로 운영 DB 커넥션 풀이 포화 상태에 도달하였다.
- DB 커넥션 확보가 지연되면서 애플리케이션 내부 요청 처리도 지연되었고, 그 과정에서 Redis timeout 및 `500 Internal Server Error`로 이어진 것으로 확인되었다.

### 3.2.3 해결 방법

문제 해결을 위해 테스트 환경에서 운영 자원으로 연결되는 워크로드를 모두 중지하였다.

주요 조치는 다음과 같다.

- `mine-app-test` namespace의 테스트 워크로드 중지
- 테스트 환경 관련 리소스 정리
- ArgoCD에서 테스트 애플리케이션 삭제

예시 작업

```
kubectl scale deployment --all --replicas=0 -n mine-app-test
kubectl scale statefulset --all --replicas=0 -n mine-app-test
kubectl delete job --all -n mine-app-test
kubectl delete pod --all -n mine-app-test
kubectl delete application mine-test -n argocd
kubectl delete namespace mine-app-test
```

테스트 환경을 중지한 이후 운영 서비스의 API가 정상적으로 응답하는 것을 확인하였다.

### 3.2.4 운영 관점 회고

- 처음에는 Redis timeout 로그만 보고 캐시 장애로 판단하기 쉬웠지만, 실제 원인은 **운영 DB 커넥션 포화와 테스트 환경의 공용 자원 사용**이었다.

- 이번 이슈를 통해 다음 운영 기준의 필요성을 확인하였다.
  - 테스트 환경과 운영 환경이 **동일한 관리형 자원을 공유하지 않도록 분리**
  - 최소한 **DB 연결 대상과 커넥션 풀 사용량을 사전에 점검**
  - 테스트 환경 배포 시 **운영 자원 영향 범위 확인**

- 이를 통해 향후 테스트 환경이 운영 서비스에 영향을 주지 않도록 운영 기준을 보완하였다.

## 3.3 Kubernetes 환경에서 GCP 인증 방식 차이로 인한 Vertex AI 초기화 실패

### 3.3.1 이슈 개요

- V3 Kubernetes 환경에서 AI 서버 기동 시 Vertex AI Client 초기화에 실패하는 문제가 발생하였다.
- 로그에서 다음과 같은 오류가 확인되었다.
  ```
  Failed to initialize Vertex AI client: Expecting value: line 1 column 1 (char 0)
  ```
- 해당 오류로 인해 V3에서 새롭게 도입된 **챌린지 기능의 평가 로직이 정상 동작하지 않는 문제가 발생하였다.**

- 챌린지 기능은 사용자 간 결과를 비교하여 랭킹을 산정하는 구조이며, 이 과정에서 **Vertex AI의 logprobs 옵션을 활용해 토큰 단위 확률(로짓 값)을 기반으로 점수를 계산**하고 있다.

- 따라서 Vertex AI Client 초기화 실패로 인해 챌린지 평가 로직이 정상적으로 수행되지 않아, 랭킹 산정 기능이 동작하지 않는 문제가 발생하였다.

### 3.3.2 원인 분석

- AI 서버는 `GCP_SA_JSON_STR` 환경 변수에 포함된 **GCP Service Account JSON 문자열**을 기반으로 Vertex AI Client를 초기화하도록 구현되어 있었다.
- 기존 release 환경에서는:
  - SSM Parameter Store 값을 가져와 `.env` 파일로 생성한 뒤 애플리케이션에 주입하는 방식 사용
  - 이 과정에서 JSON 문자열을 감싸고 있던 작은따옴표(`'`)가 제거되어 정상적인 JSON 형태로 적용됨
- 반면 Kubernetes 운영 환경에서는:
  - **SSM Parameter Store + External Secrets Operator(ESO)** 구조를 사용하여 Secret을 주입
  - Parameter Store에 저장된 문자열이 **가공 없이 그대로 환경 변수로 전달됨**
- 이로 인해 `GCP_SA_JSON_STR` 값에 포함되어 있던 작은따옴표(`'`)까지 그대로 주입되었고, 애플리케이션에서 이를 JSON으로 파싱하는 과정에서 오류가 발생하였다.
- 즉 동일한 Parameter Store 값을 사용하더라도,
  - release: `.env` 변환 과정에서 문자열 정리됨
  - Kubernetes: 원본 그대로 주입됨
    이라는 **환경 변수 주입 방식 차이**로 인해 운영 환경에서만 문제가 발생한 것이 원인이었다.

### 3.3.3 해결 방법

- Kubernetes 운영 환경 전용으로 파라미터 스토어에 `GCP_SA_JSON_STR` 값을 별도로 분리하여 관리하도록 변경하였다.
- 해당 값을 SSM Parameter Store에 저장할 때:
  - JSON 문자열 앞뒤의 작은따옴표(`'`)를 제거한 **순수 JSON 형태로 저장**
- ESO를 통해 해당 값을 Kubernetes Secret으로 주입하도록 수정하였다.
- 이후 AI Deployment를 재시작하여 변경된 환경 변수를 반영하였다.
  ```
  kubectl rollout restart deploy ai -n mine-app
  ```
- 적용 이후 Vertex AI Client가 정상적으로 초기화되고, 챌린지 모드의 AI 기능이 정상 동작하는 것을 확인하였다.

### 3.3.4 운영 관점 회고

- 동일한 Parameter Store 값을 사용하더라도, **환경 변수 주입 방식(.env vs Secret/ESO)에 따라 실제 애플리케이션에 전달되는 값이 달라질 수 있음**을 확인하였다.
- 특히 JSON 문자열과 같이 구조화된 데이터를 환경 변수로 사용할 경우:
  - 따옴표
  - 줄바꿈(`\n`)
  - escape 처리
    등의 요소가 환경별로 다르게 처리될 수 있어 사전 검증이 필요하다는 점을 확인하였다.
- 향후 운영 기준으로 다음을 적용하기로 하였다.
  - JSON 형태의 Secret은 **환경별 주입 결과까지 검증**
  - 필요 시 **환경별 Parameter Store 값 분리 관리**
  - Secret 주입 방식 변경 시 **실제 애플리케이션 파싱 로직과의 호환성 검증**
