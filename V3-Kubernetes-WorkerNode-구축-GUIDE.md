## 1. 작업 개요

### 1.1 문서 목적

본 문서는 Kubernetes 클러스터 구성 과정 중 Worker Node 중심으로 진행한 작업 내용을 정리하기
위한 문서이다.

특히 다음 내용을 중심으로 정리한다.

- Worker Node용 베이스 AMI 준비
- Worker Node 생성 및 클러스터 조인
- Worker Node 기반 Ingress/NodePort 경로 구성
- Worker Node 네트워크 및 접근 제어 구성
- Worker Node 관점에서 확인한 현재 상태와 남은 작업

즉, 본 문서는 Worker Node 계층이 어떤 방식으로 준비되고 구성되었는지, 그리고 현재 어떤 상태
까지 구현되었는지를 정리하는 것을 목적으로 한다.

### 1.2 목차

1. 작업 개요
2. Worker Node 베이스 AMI 구성
3. Worker Node 생성 및 클러스터 조인
4. Worker Node 기반 Ingress 경로 구성
5. Worker Node 네트워크 트러블슈팅
6. Worker Node 기준 내부 접근 제어 구성
7. Worker Node 현재 상태
8. 남은 작업

## 2. Worker Node 베이스 AMI 구성

### 2.1 필요성

`같은 설정의 Worker Node를 여러 대 쉽게 만들기 위해 기본 이미지(AMI)가 필요하다.`

### 2.2 방법

1. Ubuntu 기반 EC2 인스턴스를 하나 준비한다.
2. 이 인스턴스가 Worker Node로 사용할 수 있는 상태인지 확인한다.
    - kubelet
    - kubeadm
    - kubectl
    - containerd
3. Worker Node에 필요한 기본 조건도 확인한다.
    - swap이 꺼져 있는지
    - containerd가 정상 실행 중인지
    - 필요한 시스템 설정이 들어가 있는지
4. 예전에 다른 클러스터에 붙었던 흔적이 있으면 지운다.
5. 로그, 캐시 같은 불필요한 파일도 정리한다.
6. 정리된 상태를 AMI로 저장한다.

### 2.3 현재 진행 상황

- Ubuntu 24.04 ARM64 인스턴스를 Worker 베이스로 사용했다.
- Worker에 필요한 기본 프로그램이 이미 설치되어 있는 것을 확인했다.
    - kubelet
    - kubeadm
    - kubectl
    - containerd
- Worker Node로 쓰기 위한 기본 조건도 확인했다.
    - swap 꺼짐
    - containerd 정상 실행
    - 필요한 시스템 설정 정상
- 예전 클러스터에 붙었던 흔적이 남아 있어 이를 정리했다.
- 로그, 캐시, 불필요한 파일도 함께 정리했다.
- 정리된 인스턴스를 Worker Node 베이스 AMI로 저장했다.

생성된 AMI는 다음과 같다.

- `ami-0709e2c9ffd9d7f4c`

즉, 이후에는 이 이미지를 이용해서
같은 상태의 Worker Node를 여러 대 쉽게 만들 수 있게 되었다.

## 3. Worker Node 생성 및 클러스터 조인

### 3.1 필요성

애플리케이션이 실행될 Worker Node를 실제로 만들고 클러스터에 연결해야 한다.

### 3.2 방법

1. 준비된 Worker Node 베이스 AMI로 인스턴스를 생성한다.
2. Worker Node를 private subnet에 나누어 배치한다.
3. Worker Node가 join 가능한 상태인지 먼저 확인한다.
    - kubelet
    - kubeadm
    - kubectl
    - containerd
4. Control Plane에서 kubeadm join 명령을 발급한다.
5. Worker Node 4대를 클러스터에 조인시킨다.
6. 조인 후 Ready 상태인지 확인한다.

### 3.3 현재 진행 상황

- Worker Node 베이스 AMI를 이용해 Worker 4대를 생성했다.
- Worker Node는 private subnet 2개에 나누어 배치했다.
- `생성된 Worker는 다음과 같다.`
    - `mvp3-k8s-worker-1`
    - `mvp3-k8s-worker-2`
    - `mvp3-k8s-worker-3`
    - `mvp3-k8s-worker-4`
- 조인 전에 Worker 상태를 점검했다.
    - 필요한 Kubernetes 도구 설치 확인
    - containerd 실행 확인
    - swap 비활성화 확인
    - 이전 join 흔적 없음 확인
- `이후 kubeadm join으로 Worker 4대를 클러스터에 연결했다.`
- `최종적으로 Worker 4대 모두 Ready 상태를 확인했다.`

즉, 애플리케이션이 올라갈 Worker 실행 환경은
클러스터 안에서 정상적으로 준비된 상태다.

## 5. Worker Node 기준 내부 접근 제어 구성

### 5.1 필요성

Worker Node 위에서 실행되는 `Pod 간 통신을
필요한 범위로만 제한`해야 한다.

### 5.2 방법

1. Worker Node 위에서 실행 중인 Pod label을 확인한다.
2. frontend, backend, ai, traefik 구성을 기준으로 정책을 설계한다.
3. mine-app namespace에 NetworkPolicy를 적용한다.
4. 허용할 통신과 차단할 통신을 구분한다.
5. 적용 후 실제 통신이 의도대로 동작하는지 확인한다.

### 5.3 현재 진행 상황

- frontend, backend, ai Pod label을 확인했다.
- Traefik 경로도 함께 고려해 정책을 설계했다.
- `mine-app namespace에 NetworkPolicy를 적용했다.`
- `현재 허용 구조`는 다음과 같다.
    - `Traefik -> frontend`
    - `Traefik -> backend`
    - `frontend -> backend`
    - `backend -> ai`
- 그 외 직접 접근은 기본적으로 제한되도록 구성했다.
- 적용 후 통신 확인도 완료했다.

즉, 현재 Worker Node 위 Pod 간 통신은
설계한 흐름 기준으로 제한된 상태다.

## 6. 현재 Pod 및 서비스 상태

### 6.1 필요성

현재 Worker Node 위에 어떤 Pod와 서비스가 올라가 있는지
정리할 필요가 있다.

### 6.2 방법

1. Worker Node 위에서 실행 중인 Pod를 확인한다.
2. 각 Pod가 어떤 Service와 연결되는지 확인한다.
3. 외부 요청이 실제로 해당 서비스까지 전달되는지 확인한다.

### 6.3 현재 진행 상황

- `현재 Worker Node 위에는 다음 서비스가 Pod 형태로 올라가 있다.`
    - `frontend`
    - `backend`
    - `ai`
- `각 서비스는 Kubernetes Service와 연결되어 있다.`
    - `frontend-svc`
    - `backend-svc`
    - `ai-svc`
- `외부 요청은 다음 경로로 들어오도록 구성되어 있다.`
    - `ALB -> Worker NodePort -> Traefik -> Service -> Pod`
- 내부에서는 Service를 통해 Pod로 연결되도록 구성되어 있다.
- 현재 Pod 및 서비스 연결 상태는 정상적으로 구성되어 있다.
- 정상 동작 테스트도 완료한 상태