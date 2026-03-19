# Kubernetes 클러스터 설계

### 목차

- [1. 도입 배경](#1-도입배경)
  - [1.1 V2 구조의 한계](#11-v2-구조의-한계)
  - [1.2 Kubernetes 도입 목적](#12-kubernetes-도입-목적)
  - [1.3 클러스터 구성 방식 선정 배경 - kubeadm](#13-클러스터-구성-방식-선정-배경---kubeadm)

- [2. 전체 아키텍처 설계](#2-전체-아키텍처-설계)
  - [2.1 Kubernetes 적용 범위](#21-kubernetes-적용-범위)
  - [2.2 클러스터 구성](#22-클러스터-구성)
  - [2.3 네트워크 구조](#23-네트워크-구조)

- [3. 워크로드 설계](#3-워크로드-설계)
  - [3.1 워크로드 구성 개요](#31-워크로드-구성-개요)
  - [3.2 Namespace 구성](#32-namespace-구성)
  - [3.3 Pod 리소스 설계](#33-pod-리소스-설계)
  - [3.4 Deployment 설계](#34-deployment-설계)
  - [3.5 Node 스펙 산정](#35-node-스펙-산정)
  - [3.6 HPA(Horizontal Pod Autoscaler) 구성](#36-hpahorizontal-pod-autoscaler-구성)
  - [3.7 워크로드 배치 전략](#37-워크로드-배치-전략)
  - [3.8 헬스체크 및 복구 전략](#38-헬스체크-및-복구-전략)

- [4. 운영 전략](#4-운영-전략)
  - [4.1 배포 전략](#41-배포-전략)
  - [4.2 CI/CD 전략 : GitHub Actions + ECR + Helm + ArgoCD](#42-cicd-전략--github-actions--ecr--helm--argocd)
  - [4.3 장애 복구 전략](#43-장애-복구-전략)

- [5. 설정 관리 전략](#5-설정-관리-전략)
  - [5.1 환경 변수 관리](#51-환경-변수-관리)
    - [5.1.1 ConfigMap과 Secret 구분](#511-configmap과-secret-구분)
    - [5.1.2 Secret 관리 : SSM Parameter Store + External Secrets Operator(ESO)](#512-secret-관리--ssm-parameter-store--external-secrets-operatoreso)

- [6. 향후 확장 방향](#6-향후-확장-방향)
  - [6.1 관리형 Kubernetes(EKS) 전환](#61-관리형-kuberneteseks-전환)
  - [6.2 클러스터 확장 및 자원 운영 고도화](#62-클러스터-확장-및-자원-운영-고도화)
  - [6.3 배포 전략 고도화](#63-배포-전략-고도화)
  - [6.4 클러스터 자동 확장](#64-클러스터-자동-확장)
  - [6.5 Secret 관리 구조 고도화 (CSP 종속성 완화)](#65-secret-관리-구조-고도화-csp-종속성-완화)

# 1. 도입배경

## 1.1 V2 구조의 한계

현재 V2 아키텍처는 ALB + ASG + Docker 기반으로 안정적으로 운영되고 있으며, 단일 인스턴스 구조(V1) 대비 가용성과 확장성을 확보한 상태이다.

그러나 V3에서 도입 예정인 챌린지 모드 및 AI 처리 고도화를 고려할 때, 다음과 같은 구조적 한계가 존재한다.

### ① 인스턴스 단위 확장 구조의 한계

현재 확장 전략은 ASG 기반의 EC2 인스턴스 단위 스케일링에 의존하고 있다.

- Backend, Frontend 또는 AI 트래픽 증가 시 EC2 인스턴스를 추가
- 애플리케이션 단위가 아닌 서버 단위 확장
- 특정 컴포넌트(AI 워커 등)만 세밀하게 확장하기 어려움

특히 **V3에서 도입될 챌린지 모드처럼 특정 시간대(예: 22시)에 요청이 집중되는 구조**에서는, 전체 인스턴스를 증설하는 방식보다 **애플리케이션 단위 수평 확장이 더 효율적**이라고 판단된다.

### ② 준비 상태 기반 트래픽 제어의 한계

현재는 중단 배포 방식으로 운영되고 있으며,

- Frontend 배포 시 평균 약 8분 소요
- AI 서버는 초기 워밍업(모델 로딩 및 캐싱) 과정에서 최대 20분 소요

특히 AI 서버의 경우 “컨테이너가 실행 중인 상태”와 “실제 요청을 처리할 준비가 완료된 상태” 사이에 시간 차가 존재한다.

현재 구조에서는 애플리케이션의 준비 상태를 기준으로 트래픽을 정교하게 제어하거나, 점진적으로 교체하는 표준화된 방식이 부족하다.

## 1.2 Kubernetes 도입 목적

MINE 서비스의 확장성과 안정성을 보장하기 위해 Kubernetes(K8s)를 도입하여 차세대 아키텍처(V3)로 전환한다.

이는 인스턴스 중심 운영 모델에서 애플리케이션 중심 오케스트레이션 모델로 전환하기 위한 구조적 변화이다.

### ① 서비스 가용성 강화 (Self-healing)

Kubernetes는 애플리케이션 단위(Pod)의 상태를 지속적으로 감시하며, 장애 발생 시 자동으로 재시작하거나 다른 노드로 재배치한다.

이를 통해:

- Backend/Frontend/AI Pod의 replica 수를 항상 유지
- 노드 장애 발생 시 자동 복구
- 준비 상태 기반 트래픽 제어(Readiness/Liveness) 가능

즉, 서버 중심 복구에서 애플리케이션 중심 복구로 전환한다.

### ② 애플리케이션 단위 수평 확장 (HPA)

V3의 챌린지 모드와 같이 특정 시간대에 트래픽이 집중되는 구조에서는, 서버 단위가 아닌 서비스 단위 확장이 필요하다.

Kubernetes는 Deployment 및 HPA(Horizontal Pod Autoscaler)를 통해:

- Backend, Frontend, AI 워커 등 특정 컴포넌트만 선택적 확장
- CPU 또는 사용자 정의 메트릭 기반 자동 확장
- 부하 종료 시 자동 축소

를 지원하여 보다 세밀한 확장 전략을 구현할 수 있다.

## 1.3 클러스터 구성 방식 선정 배경 - kubeadm

- Kubernetes 도입에 따라 관리형 서비스(EKS)와 직접 구성 방식(kubeadm)을 비교 검토하였다.
- 본 단계에서는 운영 편의성보다 **오케스트레이션 구조에 대한 이해와 설계 경험 확보**를 우선하여 kubeadm 기반 클러스터 구성을 선택하였다.
- kubeadm을 통해 Master/Worker 노드 구성, 네트워크 설정, 노드 조인 과정 등을 직접 설계함으로써 Kubernetes의 동작 원리와 클러스터 구조를 명확히 이해하고자 한다.
- 또한 기존 V2에서 VPC, Subnet, Security Group 등을 직접 설계·운영해온 경험을 바탕으로, 클러스터 역시 동일한 설계 관점에서 통합적으로 구성하고자 한다.
- 향후 서비스 규모가 확대될 경우, 관리형 Kubernetes(EKS)로의 전환도 고려할 수 있다.

# 2. 전체 아키텍처 설계

> 아키텍처 구조도

<img width="812" height="941" alt="Image" src="https://github.com/user-attachments/assets/8158d3d7-a303-43f2-8914-4d2fd22bf46f" />

## 2.1 Kubernetes 적용 범위

V3 아키텍처에서는 Kubernetes(kubeadm)를 도입하여 컨테이너 기반 애플리케이션의 운영 자동화와 확장성을 확보하고자 한다.

다만 모든 컴포넌트를 Kubernetes로 이전하기보다는 **운영 복잡도, 상태 관리(Stateful 여부), 관리형 서비스의 이점**을 고려하여 Kubernetes 적용 범위를 결정하였다.

본 프로젝트에서는 다음과 같은 기준을 바탕으로 Kubernetes 적용 대상을 선정하였다.

### 2.2.1 Kubernetes 적용 기준

1. **Stateless 서비스 여부**
   - Kubernetes는 상태를 내부에 저장하지 않는 **Stateless 애플리케이션의 수평 확장과 자동 복구(Self-Healing)에 적합**하다.
   - 따라서 **API 서버 및 AI 처리 서버와 같은 애플리케이션 계층**은 Kubernetes 내부에 배치하고,
   - 데이터 저장소와 같은 **Stateful 시스템은 외부 관리형 서비스를 유지**하는 전략을 선택하였다.
2. **운영 복잡도 대비 효과**

   데이터베이스, 캐시, 메시지 브로커를 Kubernetes 내부에서 운영할 경우 다음과 같은 추가 관리가 필요하다.
   - Persistent Volume 관리
   - 데이터 복제 및 장애 복구 전략
   - 스토리지 성능 관리

   현재 MINE 서비스는 AWS 관리형 서비스(RDS, ElastiCache, Amazon MQ)를 사용하고 있으며 이들은 고가용성과 운영 자동화를 기본적으로 제공한다.

   따라서 **운영 복잡도 증가 대비 이점이 크지 않은 컴포넌트는 Kubernetes 외부에 유지하기로 결정하였다.**

### 2.2.2 적용 범위 결정 결과

| 구성 요소           | Kubernetes 배치 여부 | 이유                                                                         |
| ------------------- | -------------------- | ---------------------------------------------------------------------------- |
| BE(Spring boot)     | Kubernetes 내부      | Stateless 서비스, 수평 확장 필요                                             |
| Frontend(Next.js)   | Kubernetes 내부      | SSR 기반 서버 애플리케이션으로 단일 장애 지점 방지를 위해 다중 Pod 운영 필요 |
| AI(FastAPI)         | Kubernetes 내부      | 작업 처리량 증가에 따른 확장 필요                                            |
| DB(PostgreSQL, RDS) | 외부 유지            | Stateful, AWS 관리형 서비스                                                  |
| Redis(ElastiCache)  | 외부 유지            | 캐시 시스템, 관리형 서비스 사용                                              |
| RabbitMQ(Amazon MQ) | 외부 유지            | 메시지 브로커, 안정성 및 운영 편의성                                         |

## 2.2 클러스터 구성

V2에서 확보한 **“가용성 중심 운영”** 특성을 유지하면서, V3에서는 Kubernetes 기반 오케스트레이션 구조로 확장한다.

특히 V2에서는 애플리케이션 계층의 가용성을 중심으로 설계하였다면, V3에서는 **클러스터 제어 계층(Control Plane)까지 가용성을 확장**하여 단일 장애 지점을 제거하는 것을 목표로 한다.

이에 따라 클러스터는 **Master Node(Control Plane) 3대 + Worker Node 4대**로 구성하였다.

### 2.2.1 Control Plane 구성 (Master Node 3)

- Control Plane은 **스케줄링, 클러스터 상태 관리, 노드 관리 등 Kubernetes의 핵심 제어 기능** 을 담당한다.
- 단일 Master 구조에서는 해당 노드 장애 시 **클러스터 제어 기능이 중단되는 단일 실패 지점(SPOF)** 이 발생하기에, 이를 방지하기 위해 **3개의 Control Plane 노드 기반 HA 구조** 를 구성하였다.
- Kubernetes의 클러스터 상태는 **etcd**에 저장되며, etcd는 **quorum(과반수) 기반 합의 알고리즘**으로 동작한다. → 따라서 **3개의 etcd 노드 중 2개 이상이 살아있으면 클러스터 상태 관리가 지속될 수 있어**, 1개 노드 장애 상황에서도 정상적인 클러스터 운영이 가능하다.
- 또한 Control Plane Endpoint를 단일화하기 위해 **Internal Network Load Balancer(NLB)** 를 구성하였다.
  - Worker Node 및 kubectl, Controller 컴포넌트는 `kube-apiserver`에 직접 연결하지 않고 **Internal NLB Endpoint를 통해 Control Plane에 접근**한다.
  - Internal NLB는 요청을 **3개의 kube-apiserver 중 정상 노드로 분산**하여 Control Plane의 가용성을 확보한다.
- 이를 통해 Control Plane 노드 중 **1개 장애 발생 시에도 클러스터 제어 기능을 유지할 수 있는 구조**를 확보하였다.

```
                 Internal NLB
                      │
             k8s-api.internal
                      │
      ┌───────────────┼───────────────┐
      │               │               │
   master1         master2         master3
      │               │               │
      └─────── etcd quorum cluster ───┘
```

### 2.2.2 Worker Node 구성

- **Worker Node: 4개**
  - Worker Node는 실제 애플리케이션 워크로드(Pod)가 실행되는 노드이다.
  - 본 서비스에서는 **Backend, Frontend와 AI Worker를 주요 워크로드로 사용**하며, Backend는 최소 3**개의 Replica**로 운영한다.
  - 이를 통해 다음과 같은 가용성을 확보한다.
    - 같은 애플리케이션 Pod를 **서로 다른 Worker Node에 분산 배치**
    - 특정 Worker Node 장애 시에도 **다른 노드의 Pod가 지속적으로 서비스 제공**
  - 특히 챌린지 모드와 같이 특정 시간대에 트래픽이 집중되는 상황에서도 **Pod 분산 배치를 통해 운영 안정성을 확보**할 수 있다.
  - 자세한 근거는 [3.5 Node 스펙 산정](#35-node-스펙-산정) 에서 확인할 수 있다.

### 2.2.3 Control Plane과 워크로드 분리

Control Plane 노드는 클러스터 제어 역할에 집중하기 위해 **control-plane taint를 유지**한다.

이를 통해 애플리케이션 워크로드가 Control Plane에 스케줄링되지 않도록 하여 **스케줄링 및 클러스터 상태 관리 기능의 안정성을 보장**한다.

특히 AI 처리 Pod는 초기 워밍업 및 외부 AI API 호출 과정에서 **CPU 및 네트워크 사용량 변동이 크기 때문에**, Control Plane과 워크로드를 분리하는 것이 중요하다고 판단했다.

### 2.2.4 CNI(Container Network Interface) 선택 : Calico

Kubernetes는 Pod 네트워크를 직접 구현하지 않기 때문에, Pod 간 통신을 위해 **CNI(Container Network Interface) 플러그인**을 사용한다.

본 프로젝트에서는 대표적인 CNI 후보인 **Flannel, Calico, Cilium**을 비교하여 최종적으로 **Calico를 선택하였다.**

| 항목            | Flannel       | ✅ Calico   | Cilium    |
| --------------- | ------------- | ----------- | --------- |
| 네트워크 방식   | VXLAN Overlay | BGP / VXLAN | eBPF      |
| NetworkPolicy   | x 지원 안함   | o 지원      | o 지원    |
| 보안 제어       | 어려움        | 가능        | 매우 강력 |
| 성능            | 보통          | 좋음        | 매우 좋음 |
| 운영 난이도     | 매우 쉬움     | 보통        | 어려움    |
| 대규모 클러스터 | 제한적        | 적합        | 매우 적합 |

- **Flannel 제외 이유**
  - Flannel은 설정이 간단하고 설치가 쉬운 장점이 있지만 **NetworkPolicy를 지원하지 않는다.**
  - 우리 서비스는 **Backend를 통해서만 AI Worker에 접근하도록 제한**되어여 하기에, Flannel은 Pod 간 통신 제어 기능이 없어 이러한 **계층 구조 기반 접근 제어를 구현하기 어렵다고 판단** 하여 제외하였다.
- **Cilium 제외 이유**
  - Cilium은 eBPF 기반 네트워크를 사용하여 높은 성능과 다양한 네트워크 가시성 기능을 제공하지만, 초기 도입 시 설정 난이도가 높고 운영 복잡도가 증가할 수 있다.
  - 현재 프로젝트는 **소규모 Kubernetes 클러스터 환경 (master 3, worker 4)** 으로 운영되며, Cilium의 고성능 기능을 활용할 필요성이 크지 않다고 판단하였다.
- 결론적으로, NetworkPolicy 지원과 안정적인 운영 경험을 고려한 현실적인 CNI로 **Calico**를 선택하기로 결정했다.

### **2.2.5 Calico 네트워크 모드 선택 : VXLAN**

Calico는 두 가지 네트워크 방식인 **BGP 기반 라우팅 방식**과 **VXLAN Overlay 방식**을 지원한다.

본 프로젝트에서는 두 방식을 비교한 뒤 **VXLAN 모드를 선택하였다.**

| 항목               | BGP Mode                      | ✅ VXLAN Mode    |
| ------------------ | ----------------------------- | ---------------- |
| 네트워크 방식      | Underlay Routing (BGP 라우팅) | Overlay Network  |
| 라우팅 방식        | 노드 간 직접 라우팅           | 터널 기반 캡슐화 |
| 네트워크 장비 연동 | 필요할 수 있음                | 필요 없음        |
| 구축 난이도        | 높음                          | 낮음             |
| 성능               | 매우 좋음                     | 약간의 오버헤드  |
| 운영 복잡도        | 높음                          | 낮음             |
| 클라우드 환경      | 설정 복잡                     | 매우 적합        |

- **BGP 방식 제외 이유**
  - BGP 모드는 각 노드가 BGP 라우팅을 통해 Pod 네트워크 경로를 서로 광고하여 Pod 트래픽을 **Underlay 네트워크에서 직접 라우팅하는 방식**이다.
  - 이 방식은 캡슐화 과정이 없어 **네트워크 성능이 우수하고 대규모 클러스터에서 확장성이 좋다.**
  - 하지만 본 프로젝트 환경에서는 다음과 같은 이유로 적용하기 어렵다고 판단하였다.
    - BGP 방식은 **L3 네트워크 라우팅 제어가 가능한 환경**이 전제되어야 한다.
    - AWS VPC 환경에서는 **Underlying 네트워크 라우팅을 직접 제어할 수 없으며**, Pod 네트워크를 BGP로 광고하기 위한 **라우터 또는 네트워크 장비 구성이 필요하다.**
    - 이러한 네트워크 인프라를 별도로 구성해야 하므로 **초기 Kubernetes 도입 단계의 소규모 클러스터 환경에서는 운영 복잡도가 높다.**
  - 특히 본 프로젝트는 다음과 같은 환경을 가진다.
    - AWS 기반 Kubernetes 환경
    - 소규모 클러스터 (Master 3, Worker 4)
    - 초기 Kubernetes 도입 단계
  - 따라서 **네트워크 성능 최적화보다 운영 단순성과 구축 안정성이 더 중요하다고 판단하여 BGP 모드는 제외하였다.**
- **VXLAN 방식 선택 이유**
  - VXLAN 모드는 **Overlay Network 방식**으로 Pod 간 트래픽을 **캡슐화하여 노드 간 터널을 통해 전달하는 방식**이다. 이 방식은 다음과 같은 특징을 가진다.
    - 별도의 네트워크 라우팅 설정 없이 **노드 간 Pod 통신 가능**
    - AWS 클라우드 환경에서 **구성 및 운영이 단순**
    - Kubernetes 초기 구축 환경에서 안정적인 네트워크 구성 가능
  - 따라서 본 프로젝트에서는 **구성 단순성과 운영 안정성을 고려하여 Calico VXLAN 모드를 선택하였다.**

### 2.2.6 kube-proxy 모드 선택 : **iptables**

Kubernetes에서 **Service는 ClusterIP라는 가상 IP를 통해 Pod에 접근할 수 있도록 하는 추상화 계층**을 제공한다. 하지만 실제 네트워크 트래픽은 Service → Pod로 전달되어야 하며, 이 과정은 **kube-proxy**가 담당한다.

kube-proxy는 노드 네트워크 레벨에서 Service 트래픽을 Pod로 전달하기 위한 규칙을 생성하며, 이를 구현하는 방식으로 **iptables 모드와 IPVS 모드**가 존재한다.

| 항목        | ✅ iptables                 | IPVS                       |
| ----------- | --------------------------- | -------------------------- |
| 동작 방식   | NAT 기반 규칙 매칭          | Linux Kernel L4 로드밸런서 |
| 트래픽 처리 | rule chain 순차 탐색        | Virtual Server 기반        |
| 성능        | 중소 규모 클러스터에서 충분 | 대규모 환경에 적합         |
| 구성 복잡도 | 단순                        | 상대적으로 복잡            |

- **IPVS 모드 제외 이유**
  - IPVS는 Linux Kernel의 L4 로드밸런서를 활용하여 Service 트래픽을 Pod로 전달하는 방식으로, 대규모 클러스터에서 높은 네트워크 처리 성능을 제공할 수 있다.
  - 그러나 본 프로젝트 환경에서는 다음과 같은 이유로 IPVS 모드를 사용하지 않았다.
    - 현재 클러스터 규모가 **Master 3 / Worker 4의 소규모 환경**
    - Service 및 Pod 수가 많지 않아 **iptables 모드로도 충분한 성능 확보 가능**
    - 최근 Kubernetes에서는 iptables 성능이 개선되어 **IPVS의 성능 차이가 크게 체감되지 않는 환경이 많음**
  - 따라서 본 프로젝트 규모에서는 **IPVS 모드의 성능 장점을 활용하기 어렵다고 판단하였다.**
- **iptables 모드 선택 이유**
  - iptables 모드는 Kubernetes의 기본 kube-proxy 동작 방식이며 다음과 같은 장점을 가진다.
    - 구성 및 운영 방식이 단순함
    - 대부분의 Kubernetes 환경에서 기본적으로 사용되는 안정적인 방식
    - 중소 규모 클러스터에서 충분한 네트워크 성능 제공
  - 또한 본 프로젝트는 다음과 같은 구조를 가진다.
    - 소규모 Kubernetes 클러스터 (Master 3, Worker 4)
    - 제한된 Pod 및 Service 수
    - 초기 Kubernetes 도입 환경
  - 따라서 **운영 단순성과 충분한 성능 확보를 고려하여 kube-proxy 모드를 iptables로 선택하였다.**

### 2.2.7 클러스터 구성 정리

본 프로젝트의 Kubernetes 클러스터는 **Control Plane 고가용성 확보, 네트워크 안정성, 서비스 확장성**을 고려하여 다음과 같은 구조로 구성하였다.

| 구성 요소              | 선택 기술                | 선택 이유                                                                                       |
| ---------------------- | ------------------------ | ----------------------------------------------------------------------------------------------- |
| Control Plane          | Master Node 3대          | etcd quorum 기반 HA 구성으로 Control Plane SPOF 제거                                            |
| Worker Node            | Worker Node 4대          | 애플리케이션 Pod 실행 및 Replica 기반 가용성 확보                                               |
| Control Plane Endpoint | Internal NLB             | kube-apiserver 접근 단일화 및 Control Plane HA                                                  |
| CNI                    | Calico                   | NetworkPolicy 지원 및 안정적인 운영                                                             |
| Calico Network Mode    | VXLAN                    | AWS 환경에서 단순한 구축과 안정적인 Pod 네트워크 구성                                           |
| kube-proxy Mode        | iptables                 | 소규모 클러스터 환경에서의 운영 단순성 확보 및 검증된 안정성을 바탕으로 한 네트워크 서비스 제공 |
| Workload 배치 정책     | Control Plane taint 유지 | Control Plane과 워크로드 분리                                                                   |

```
                        External Traffic
                               │
                             (ALB)
                               │
                            Ingress
                               │
                        Kubernetes Service
                               │
                         kube-proxy (iptables)
                               │
                     Pod Network (Calico VXLAN)
                               │
           ┌─────────────────────────────────────────┐
           │              Worker Nodes               │
           │                                         │
           │    worker1  worker2  worker3  worker4   │
           │                                         │
           └─────────────────────────────────────────┘
                               │
                      Control Plane Endpoint
                         (Internal NLB)
                               │
               ┌───────────────┬───────────────┬
               │               │               │
            master1         master2         master3
              (Control Plane + etcd quorum cluster)
```

## 2.3 네트워크 구조

### 2.3.1 네트워크 토폴로지

- **기존 VPC 자산 활용**
  - 새로운 VPC나 서브넷 생성 없이 기존 V2의 Private Subnet 대역을 공유하여 네트워크 복잡도를 최소화한다.
- **Multi-AZ 기반 워커 노드 배치**
  - Kubernetes Control Plane은 **3개의 Master Node로 구성하여 HA 구조를 적용**하였다.
  - Master Node는 **etcd quorum 구조를 유지하기 위해 2:1 형태로 AZ에 분산 배치**하였다.
  - Worker Node 역시 서로 다른 AZ에 배치하여 특정 AZ 장애 시에도 애플리케이션 Pod가 지속적으로 서비스될 수 있도록 구성하였다.

  ```
  mine-subnet-private-1 (ap-northeast-2d)
  → master1
  → master2
  → worker1
  → worker3

  mine-subnet-private-2 (ap-northeast-2c)
  → master3
  → worker2
  → worker4
  ```

- **Control Plane Endpoint 단일화**
  - Worker Node 및 Kubernetes 컴포넌트는 **Internal NLB Endpoint를 통해 kube-apiserver에 접근**한다.
  - Internal NLB는 요청을 **3개의 Master Node 중 정상 노드로 분산하여 Control Plane 가용성을 확보한다.**
- **외부 연동(Outbound) 경로**
  - Backend,Frontend 및 AI Pod는 Private Subnet 환경에서 동작하므로, 외부 API 및 관리형 서비스와의 통신은 V2 그대로 **NAT Gateway를 통한 아웃바운드 경로**를 사용한다.
  - 외부 사용자 요청은 ALB를 통해 인바운드로 유입되고, 클러스터 내부 워크로드의 외부 통신은 NAT Gateway를 통해 아웃바운드로 분리되도록 구성하였다.
- **보안 그룹(Security Group) 최적화**
  - Master-Worker 간 통신에 필요한 포트(6443, 10250 등)만 허용하고, 외부 유입은 오직 ALB를 통해서만 가능하도록 설계하여 보안성 유지한다.

### 2.3.2 클러스터 트래픽 처리 구조 (Ingress 기반 - **Traefik**)

Kubernetes 환경에서는 외부 트래픽을 클러스터 내부 서비스로 전달하기 위해 **L7(Application Layer) 기반 라우팅 구조**가 필요하다. Kubernetes에서는 이를 위해 `Ingress` 또는 `Gateway API` 기반의 트래픽 관리 방식을 사용할 수 있다.

본 프로젝트에서는 두 방식의 특성과 운영 복잡도를 고려하여 **Ingress 기반 트래픽 라우팅 구조를 채택**하였다.

| 구분          | ✅ Ingress                    | Gateway API                  |
| ------------- | ----------------------------- | ---------------------------- |
| 성격          | 기존 Kubernetes L7 라우팅 API | 차세대 네트워크 API          |
| 구조          | 단일 리소스 기반              | Gateway / Route 등 역할 분리 |
| 학습 난이도   | 낮음                          | 비교적 높음                  |
| 생태계 성숙도 | 매우 높음                     | 점진적으로 확산 중           |
| 구현체        | nginx, Traefik, HAProxy 등    | Envoy Gateway, NGF 등        |

Gateway API는 보다 확장성과 역할 분리가 뛰어난 차세대 API이지만, 구조가 비교적 복잡하며 별도의 Gateway Controller 선택 및 운영 이해가 필요하다.

따라서, 초기 학습 및 운영 부담을 줄이기 위해 **구조가 단순하고 생태계가 안정된 Ingress 기반 라우팅 방식**을 채택하였다.

향후 서비스 규모가 확장되거나 멀티 게이트웨이 구조가 필요할 경우 Gateway API 도입을 고려할 수 있다.

**Ingress Controller 선택 : Traefik**

| 구분 | ingress-nginx                                  | ✅ Traefik                                    | HAProxy Ingress                 | AWS Load Balancer Controller         |
| ---- | ---------------------------------------------- | --------------------------------------------- | ------------------------------- | ------------------------------------ |
| 특징 | 가장 널리 사용된 NGINX 기반 Ingress Controller | 클라우드 네이티브 환경에 특화된 Reverse Proxy | HAProxy 기반 고성능 프록시      | AWS ALB/NLB를 자동 생성하는 컨트롤러 |
| 장점 | 자료와 운영 사례가 매우 많음                   | 설정 단순, Kubernetes 친화적                  | 높은 성능과 안정성              | AWS 서비스와 높은 통합성             |
| 단점 | 2026년 3월 공식 지원 종료 예정                 | NGINX 대비 운영 사례는 다소 적음              | 설정 및 운영 난이도 비교적 높음 | 추가 AWS Load Balancer 생성 필요     |

본 프로젝트에서는 다음과 같은 요구사항을 고려하였다.

- 기존 **External ALB 이미 운영 중 → 추가적인 AWS Load Balancer 생성 최소화**
- Kubernetes 초기 도입 환경에서 **운영 복잡도 최소화**
- WebSocket(`/ws`) 기반 트래픽 처리 필요
- 경량 Ingress Controller 선호

또한 `ingress-nginx`는 **2026년 공식 지원 종료 예정**으로 신규 프로젝트에서 채택을 지양하였다.

Traefik은 Kubernetes 환경에 최적화된 경량 Reverse Proxy로,

- Ingress 기반 트래픽 라우팅을 간단하게 구성할 수 있으며
- WebSocket 및 HTTP/2를 기본적으로 지원한다.
- 또한 Traefik은 **Ingress와 Gateway API를 모두 지원하는 구조를 가지고 있어, 향후 Gateway API 기반 아키텍처로 전환하더라도 비교적 수월하게 확장할 수 있다는 장점이 있다.**

따라서 본 프로젝트에서는 **클라우드 네이티브 환경에서 설정이 단순하고 Kubernetes 친화적인 Traefik Ingress Controller를 채택**하였다.

**트래픽 흐름 구조 정리**

```
User
  │
  ▼
Route53
  │
  ▼
External ALB (기존 V2 인프라)
  │
  └─ NodePort (Worker Node)
         │
         ▼
   Traefik Ingress Controller
         │
         ├─ / , /api                → frontend-svc
         │                             │
         │                             ▼
         │                        Frontend Pods (Next.js)
         │
         └─ /server , /ws          → backend-svc
                                       │
                                       ▼
                                   Backend Pods
                                       │
                                       ▼
                                     ai-svc
                                       │
                                       ▼
                                     AI Pods
```

### 2.3.3 Service 및 내부 네트워크 구조

Kubernetes 클러스터 내부에서는 각 Pod가 직접 통신하는 방식이 아니라, **Service를 통해 안정적으로 연결되는 구조**를 사용한다.

Pod는 장애 복구, 재스케줄링, 오토스케일링 과정에서 IP가 변경될 수 있으므로, 애플리케이션 간 통신은 Pod IP가 아닌 **Service의 고정된 가상 IP와 DNS 이름**을 기준으로 수행하는 것이 바람직하다.

본 프로젝트에서는 외부 트래픽 유입과 내부 서비스 연결을 분리하기 위해 **Service 타입을 역할별로 구분하여 사용**하였다.

**1. Service 타입 선택**

| 서비스                     | Service 타입 | 역할                       |
| -------------------------- | ------------ | -------------------------- |
| Traefik Ingress Controller | NodePort     | 외부 ALB로부터 트래픽 수신 |
| backend-svc                | ClusterIP    | Backend Pod 연결           |
| frontend-svc               | ClusterIP    | Frontend Pod 연결          |
| ai-svc                     | ClusterIP    | AI Pod 연결                |

이 구조를 통해 외부 요청은 먼저 Traefik으로 유입되고, 이후 Traefik이 Ingress 규칙에 따라 적절한 내부 Service로 트래픽을 전달한다.

**2. 내부 네트워크 통신 방식**

클러스터 내부의 서비스 간 통신은 **Service DNS 이름 기반**으로 처리한다.

예를 들어 Backend가 AI 서비스와 통신할 경우 Pod IP를 직접 참조하지 않고, `ai-svc` 와 같은 Service 이름을 통해 요청을 전달한다.

이 방식은 다음과 같은 장점을 가진다.

- Pod 재시작 및 재배치 시에도 **고정된 접근 경로 유지**
- Replica 수 증가 시 Service가 자동으로 **로드밸런싱 수행**
- 애플리케이션 간 연결 구조를 **단순하고 안정적으로 유지 가능**

특히 본 프로젝트는 Backend와 AI가 각각 Replica 또는 재배치 가능성을 가지므로, Service 기반 내부 통신 구조를 통해 **확장성과 안정성**을 확보하였다.

또한 Frontend 역시 Kubernetes 내부 Pod 형태로 운영되므로, 외부 트래픽은 Traefik Ingress Controller를 통해 `frontend-svc`로 전달된 후 Frontend Pod로 라우팅되는 구조를 사용한다.

### 2.3.4 내부 접근 제어 (NetworkPolicy)

Kubernetes 클러스터 내부에서는 Pod 간 통신이 기본적으로 허용되므로, 별도의 제어가 없을 경우 애플리케이션 간 불필요한 직접 접근이 발생할 수 있다. 본 프로젝트에서는 서비스 계층 구조를 명확히 유지하고 내부 통신 범위를 최소화하기 위해 **NetworkPolicy 기반 접근 제어 정책**을 적용한다.

본 서비스의 내부 통신 원칙은 다음과 같다.

- 외부 요청은 반드시 **Traefik Ingress Controller**를 통해서만 유입한다.
- Frontend Pod는 사용자 요청을 처리하는 웹 애플리케이션 계층으로, **Traefik으로부터의 접근을 허용**한다.
- Backend Pod는 API 요청을 처리하는 핵심 서비스로, **Traefik 및 Frontend Pod로부터의 접근을 허용**한다.
- AI Pod는 피드백 생성 및 비동기 처리 용도로 사용되므로, **Backend Pod로부터의 접근만 허용**한다.
- 그 외 Pod 간 직접 접근은 기본적으로 제한하여 서비스 간 통신 경로를 명확하게 유지한다.

이를 통해 다음과 같은 보안 및 운영 상의 이점을 확보할 수 있다.

- 애플리케이션 계층 구조를 **네트워크 레벨에서 강제**
- 불필요한 Pod 간 직접 통신 차단
- 장애 및 오동작 시 **영향 범위 최소화**
- 향후 서비스 확장 시에도 **명확한 접근 정책 유지 가능**

| 출발지   | 목적지   | 허용 여부 | 목적                     |
| -------- | -------- | --------- | ------------------------ |
| Traefik  | Frontend | 허용      | 웹 요청 전달             |
| Traefik  | Backend  | 허용      | 외부 API 요청 전달       |
| Traefik  | AI       | 차단      | AI 직접 외부 노출 방지   |
| Frontend | Backend  | 허용      | 서버 측 API 요청 처리    |
| Backend  | AI       | 허용      | 내부 AI 피드백 요청      |
| 기타 Pod | Frontend | 제한      | 불필요한 직접 접근 차단  |
| 기타 Pod | Backend  | 제한      | 불필요한 직접 접근 차단  |
| 기타 Pod | AI       | 제한      | AI 서비스 직접 접근 차단 |

# 3. 워크로드 설계

## 3.1 워크로드 구성 개요

본 프로젝트의 Kubernetes 클러스터에는 **외부 트래픽 수신**, **비즈니스 로직 처리**, **AI 요청 처리**를 담당하는 주요 워크로드가 배포된다.

주요 워크로드는 다음과 같다.

| 워크로드                   | 역할                                                               | 특성      |
| -------------------------- | ------------------------------------------------------------------ | --------- |
| Traefik Ingress Controller | 외부 요청 수신 및 내부 Service 라우팅                              | Stateless |
| Frontend (Next.js)         | SSR 기반 페이지 렌더링, 정적 리소스 제공, 사용자 요청의 1차 진입점 | Stateless |
| Backend (Spring)           | API 처리, 비즈니스 로직 수행, AI 서비스 연동                       | Stateless |
| AI (FastAPI)               | AI API 요청 중계 및 피드백 처리                                    | Stateless |

- Traefik은 클러스터 외부에서 유입되는 HTTP 요청을 수신하여 적절한 Service로 전달하는 Ingress Controller 역할을 수행한다.
- Frontend는 Next.js 기반으로 동작하며, 사용자 요청 시 SSR 렌더링을 수행하고 정적 리소스를 제공하는 역할을 담당한다. 또한 서비스의 첫 진입점이므로 단일 인스턴스 장애가 전체 사용자 화면 접근 장애로 이어지지 않도록 다중 Pod 운영이 필요하다.
- Backend는 사용자 요청 처리, 데이터 조회 및 저장, PvP/챌린지 로직 처리, AI 서비스 호출 등의 핵심 비즈니스 로직을 담당한다.
- AI 서비스는 FastAPI 기반으로 동작하며, Backend의 요청을 받아 외부 AI API(Gemini, RunPod STT)와 연동하는 역할을 수행한다.

본 프로젝트의 주요 워크로드는 모두 **Stateless 서비스**로 구성되며, 상태 저장은 RDS, ElastiCache, Amazon MQ 등 외부 관리형 서비스에서 담당한다.

이에 따라 Kubernetes 내부에서는 워크로드의 **Replica 확장, 분산 배치, 장애 복구**가 용이하도록 설계하였다.

이후 절에서는 이러한 워크로드를 기준으로 Namespace 구성, Pod 리소스, Deployment, Replica 전략, 배치 정책을 구체적으로 설명한다.

## 3.2 Namespace 구성

본 프로젝트는 하나의 Kubernetes 클러스터 안에서 **애플리케이션 워크로드와 시스템 컴포넌트를 분리하여 관리**하기 위해 Namespace를 구분하였다.

| Namespace          | 구성 요소                                          | 역할                                           |
| ------------------ | -------------------------------------------------- | ---------------------------------------------- |
| `mine-app`         | Fe,Be, AI, Service, Ingress 리소스                 | MINE 서비스 애플리케이션 워크로드              |
| `ingress-system`   | Traefik Ingress Controller                         | 외부 트래픽 수신 및 라우팅                     |
| `kube-system`      | kube-proxy, CNI 등                                 | Kubernetes 시스템 컴포넌트                     |
| `argocd`           | ArgoCD Server, Application Controller, Repo Server | GitOps 기반 CD 시스템                          |
| `external-secrets` | External Secrets Operator, AWS 접근 Secret         | SSM Parameter Store와 Kubernetes Secret 동기화 |

Namespace는 다음 원칙에 따라 구성하였다.

- **애플리케이션 워크로드와 시스템 컴포넌트를 분리**한다.
- **Ingress 계층은 별도 Namespace**로 운영하여 외부 트래픽 처리 영역을 명확히 구분한다.
- 현재는 단일 클러스터 기준으로 단순한 구조를 유지하되, 향후 운영 환경 확장 시 구조를 확장할 수 있도록 고려한다.(`mine-staging` , `mine-prod`)

본 프로젝트의 주요 Kubernetes 리소스는 다음과 같이 Namespace 기준으로 배치한다.

| **리소스**          | **Namespace**    | **설명**                       |
| ------------------- | ---------------- | ------------------------------ |
| Frontend Deployment | `mine-app`       | Frontend 애플리케이션 Pod 관리 |
| Backend Deployment  | `mine-app`       | Backend 애플리케이션 Pod 관리  |
| AI Deployment       | `mine-app`       | AI 서비스 Pod 관리             |
| frontend-svc        | `mine-app`       | Frontend Service               |
| backend-svc         | `mine-app`       | Backend Service                |
| ai-svc              | `mine-app`       | AI Service                     |
| Ingress             | `mine-app`       | 외부 요청 라우팅               |
| Traefik Deployment  | `ingress-system` | Ingress Controller             |
| Traefik Service     | `ingress-system` | 외부 트래픽 수신               |

## 3.3 Pod 리소스 설계

Pod 리소스 설계는 각 워크로드가 Kubernetes 클러스터에서 안정적으로 실행될 수 있도록 **CPU 및 메모리의 최소 보장 자원(Request)과 최대 사용 한도(Limit)** 를 정의하는 과정이다.

- **Request**는 Pod가 스케줄링되기 위해 노드에서 보장받아야 하는 최소 자원이다.
- **Limit**는 Pod가 실행 중 사용할 수 있는 최대 자원이다.

본 프로젝트에서는 Frontend, Backend, AI, Traefik 워크로드에 대해 다음과 같이 리소스를 산정하였다.

### 3.3.1 Backend Pod

| 항목           | 값    |
| -------------- | ----- |
| CPU Request    | 500m  |
| CPU Limit      | 1000m |
| Memory Request | 512Mi |
| Memory Limit   | 1Gi   |

**CPU Request: 500m 선정 근거**

- TPS 336 부하 테스트는 **t4g.small(2 vCPU) 인스턴스 3대 환경**에서 수행되었으며, 각 인스턴스의 평균 CPU 사용률은 약 **40%(약 800m)** 수준으로 확인되었다.
- 다만 해당 테스트는 Kubernetes가 아닌 **단일 EC2 + Docker 환경**에서 수행되었기 때문에 컨테이너 애플리케이션, OS 프로세스, Docker daemo, 네트워크 처리 등의 CPU 점유가 발생하였다.
- 따라서 해당 점유율을 제외하여 500m로 선정하였다.

**CPU Limit: 1000m 선정 근거**

- Backend 서비스는 사용자 요청 증가나 특정 기능 실행 시 일시적인 CPU 사용량 증가가 발생할 수 있어 2배로 선정하였다.
- 이에 따라 평상시에는 안정적인 자원 사용을 유지하면서도 트래픽 스파이크 상황에 대응할 수 있도록 CPU Limit을 1000m로 설정하였다.

**Memory Request: 512Mi 선정 근거**

- Backend 서비스는 Spring Boot 기반 API 서버로, 일반 요청 처리 외에도 **배치 처리, 비동기 작업, 스케줄러 조회 등 특정 시점에 메모리 사용량이 증가할 수 있는 구조**를 가진다.
- 이러한 워크로드 특성과 예상 데이터 처리 규모를 고려하여 **안정적인 동작을 위한 최소 보장 메모리를 512Mi**로 설정하였다.

**Memory Limit: 1Gi 선정 근거**

- 특정 상황에서는 **대량 데이터 처리, 비동기 작업 누적, 스케줄러 실행 등으로 메모리 사용량이 일시적으로 증가**할 수 있다.
- 또한 JVM 애플리케이션 특성상 객체 생성 및 GC 과정에서 추가 메모리 여유가 필요하다.
- 따라서 메모리 burst 상황에서도 Pod가 OOMKill로 종료되지 않도록 **Memory Limit을 1Gi로 설정하였다.**

### 3.3.2 Frontend Pod

| 항목           | 값    |
| -------------- | ----- |
| CPU Request    | 300m  |
| CPU Limit      | 600m  |
| Memory Request | 512Mi |
| Memory Limit   | 1Gi   |

**CPU Request: 300m 선정 근거**

- Frontend는 Next.js 기반 SSR 서버로 동작하며, 단순 정적 파일 제공만 수행하는 구조가 아니라 요청 시점의 서버 렌더링과 라우팅 처리가 발생한다.
- 다만 Backend처럼 복잡한 비즈니스 로직이나 AI 처리 연산을 직접 수행하지는 않으므로, Backend보다 낮은 CPU Request를 적용하였다.
- 사용자 화면 요청의 첫 진입점으로서 일정 수준의 동시 요청을 안정적으로 처리할 수 있도록 **300m**를 최소 보장 CPU로 설정하였다.

**CPU Limit: 600m 선정 근거**

- 특정 시간대에는 메인 페이지 렌더링, 로그인/대시보드 진입, 챌린지 화면 접근 등으로 프론트 요청이 집중될 수 있다.
- SSR 렌더링 및 응답 생성 시 순간적인 CPU 상승이 발생할 수 있으므로 Request의 약 2배 수준인 **600m**를 Limit으로 설정하였다.

**Memory Request: 512Mi 선정 근거**

- Next.js 서버는 Node.js 런타임 위에서 동작하며, SSR 처리 과정에서 페이지 렌더링 결과, 요청 객체, 캐시성 데이터 등이 메모리에 유지될 수 있다.
- 또한 서비스 첫 진입점으로서 안정적인 렌더링 응답을 위해 최소 **512Mi** 메모리를 보장하도록 설계하였다.

**Memory Limit: 1Gi 선정 근거**

- SSR 요청 증가, 빌드 산출물 로딩, Node.js 런타임 특성상 일시적 메모리 증가 가능성을 고려하여 **1Gi**를 상한으로 설정하였다.
- 이를 통해 트래픽 집중 시에도 OOMKill 가능성을 낮추도록 하였다.

### 3.3.3 AI Pod

| 항목           | 값    |
| -------------- | ----- |
| CPU Request    | 400m  |
| CPU Limit      | 600m  |
| Memory Request | 512Mi |
| Memory Limit   | 1Gi   |

**CPU Request: 400m 선정 근거**

- TPS 336 부하 테스트는 **t4g.small 인스턴스 2대 환경**에서 수행되었으며 평균 CPU 사용률은 약 **30%(약 600m)** 수준이었다.
- AI 서비스는 직접적인 모델 추론을 수행하지 않고 **Gemini 및 STT API 호출을 중계하는 구조**로 대부분의 작업이 외부 API 응답을 기다리는 **I/O 중심 처리 방식**이다.
- 이러한 특성을 고려하여 안정적인 스케줄링과 자원 효율성을 확보하기 위해 **CPU Request를 400m**로 설정하였다.

**CPU Limit: 600m 선정 근거**

- 동시 요청 증가 또는 외부 API 응답 지연 상황에서는 **HTTP 요청 처리 및 응답 파싱 과정에서 CPU 사용량이 일시적으로 증가**할 수 있다.
- 따라서 순간적인 부하 증가 상황에 대응할 수 있도록 **CPU Limit을 600m**로 설정하였다.

**Memory Request: 512Mi 선정 근거**

- AI 서버는 FastAPI 기반 API 서버로 동작하며, 음성 데이터는 **S3 Presigned URL을 통해 직접 업로드**되므로 서버가 대용량 파일을 직접 메모리에 적재하지 않는다.
- 다만 동시 API 요청 처리 과정에서 **HTTP 연결 객체, 요청/응답 데이터, JSON 파싱 객체 등이 메모리에 유지**될 수 있으므로 안정적인 동작을 위해 **Memory Request를 512Mi**로 설정하였다.

**Memory Limit: 1Gi 선정 근거**

- Gemini API 호출, STT 응답 처리, 비동기 요청 처리 과정에서 **동시 요청 증가 시 메모리 사용량이 일시적으로 증가할 수 있다.**
- 또한 Python 런타임 특성상 객체 생성 및 GC 과정에서 추가 메모리 여유가 필요하므로 **Memory Limit을 1Gi**로 설정하였다.

### 3.3.4 Traefik Pod

| 항목           | 값    |
| -------------- | ----- |
| CPU Request    | 100m  |
| CPU Limit      | 300m  |
| Memory Request | 128Mi |
| Memory Limit   | 256Mi |

**CPU Request: 100m 선정 근거**

- Traefik은 Kubernetes Ingress Controller로 동작하며 **외부 요청을 수신하여 내부 Service로 전달하는 Reverse Proxy 역할**을 수행한다.
- 비즈니스 로직을 직접 처리하지 않기 때문에 CPU 연산 부하는 비교적 낮다.
- 따라서 예상 트래픽 규모와 프록시 특성을 고려하여 **CPU Request를 100m**로 설정하였다.

**CPU Limit: 300m 선정 근거**

- 동시 HTTP 연결 증가 및 요청 라우팅 처리 등으로 인해 **트래픽 집중 시 CPU 사용량이 일시적으로 증가**할 수 있다.
- 이에 따라 트래픽 burst 상황에 대응할 수 있도록 **CPU Limit을 300m**로 설정하였다.

**Memory Request: 128Mi 선정 근거**

- Traefik은 HTTP 요청 라우팅 및 프록시 역할을 수행하는 경량 서비스로, 대규모 데이터 처리를 수행하지 않는다.
- 다만 HTTP 연결 상태 및 라우팅 정보를 관리하기 위한 최소 메모리를 보장하기 위해 **Memory Request를 128Mi** 로 설정하였다.

**Memory Limit: 256Mi 선정 근거**

- 동시 연결 수 증가 및 프록시 처리 버퍼 증가 상황에서 **메모리 사용량이 일시적으로 증가할 수 있다.**
- 따라서 안정적인 요청 처리를 위해 **Memory Limit을 256Mi**로 설정하였다.

### 3.3.5 전체 Pod 리소스 요약

본 리소스 값은 부하 테스트 결과와 애플리케이션 특성을 기반으로 산정한 초기 운영 기준값이며, 실제 Kubernetes 운영 과정에서 모니터링 결과에 따라 조정될 수 있다.

| 서비스   | CPU Request | CPU Limit | Memory Request | Memory Limit |
| -------- | ----------- | --------- | -------------- | ------------ |
| Backend  | 500m        | 1000m     | 512Mi          | 1Gi          |
| Frontend | 300m        | 600m      | 512Mi          | 1Gi          |
| AI       | 400m        | 600m      | 512Mi          | 1Gi          |
| Traefik  | 100m        | 300m      | 128Mi          | 256Mi        |

## 3.4 Deployment 설계

Deployment는 Kubernetes에서 **Pod의 배포와 관리를 담당하는 리소스**로, Pod의 Replica 수 유지, 롤링 업데이트, 장애 복구 등을 자동으로 수행한다.

본 프로젝트의 Frontend, Backend, AI 서비스는 모두 **stateless 애플리케이션**이므로 Deployment를 통해 Pod를 관리하도록 설계하였다.

Deployment는 내부적으로 ReplicaSet을 생성하여 **지정된 Pod 수를 유지하며**, Pod 장애 발생 시 자동으로 새로운 Pod를 생성하여 서비스 가용성을 유지한다.

### 3.4.1 Backend Deployment

**Deployment 구성**

| 항목      | 값                   |
| --------- | -------------------- |
| Name      | `backend-deployment` |
| Namespace | `mine-app`           |
| Replicas  | `3`                  |
| Container | `mine-backend`       |
| Port      | `8080`               |
| Strategy  | `RollingUpdate`      |

**Replicas: 3 선정 근거**

- Backend 서비스는 최대 **TPS 336 수준의 트래픽을 분산 처리해야 하며**, Pod 장애 발생 또는 배포 과정에서도 서비스가 중단되지 않도록 **최소 2개 이상의 Pod가 항상 동작하는 구조가 필요하다.**
- 단일 Pod 장애 시에도 서비스 처리가 지속될 수 있도록 최소 2개 이상의 Pod가 필요하며, 트래픽 분산과 안정적인 롤링 업데이트를 고려하여 **Backend Pod를 3개의 Replica**로 구성하였다.

**Strategy: RollingUpdate 선정 근거**

- Backend는 사용자 요청을 처리하는 핵심 API 서비스로, 배포 과정에서도 서비스 중단이 발생하지 않도록 **무중단 배포 전략이 필요하다.**
- RollingUpdate 전략은 기존 Pod를 순차적으로 교체하면서 새로운 Pod가 준비된 후 트래픽을 전환하는 방식으로 동작하므로 서비스 중단 없이 버전 업데이트가 가능하다.
- 따라서 Backend Deployment는 **RollingUpdate 전략을 적용하였다.**

### 3.4.2 Frontend Deployment

**Deployment 구성**

| 항목      | 값                    |
| --------- | --------------------- |
| Name      | `frontend-deployment` |
| Namespace | `mine-app`            |
| Replicas  | `2`                   |
| Container | `mine-frontend`       |
| Port      | `3000`                |
| Strategy  | `RollingUpdate`       |

**Replicas: 2 선정 근거**

- Frontend는 Next.js 기반 SSR 서버로 동작하므로, 단일 Pod 장애 시 사용자 화면 접근 자체가 불가능해질 수 있다.
- 따라서 서비스 첫 진입점의 단일 장애 지점을 방지하고, 배포 중에도 사용자 접근을 유지하기 위해 **최소 2개 Replica**로 구성하였다.

**Strategy: RollingUpdate 선정 근거**

- Frontend 역시 사용자 요청의 첫 진입점이므로 배포 중에도 서비스가 중단되지 않아야 한다.
- 새로운 Pod가 준비된 후 기존 Pod를 순차적으로 교체하는 **RollingUpdate** 전략이 적합하다고 판단하였다.

### 3.4.2 AI Deployment

**Deployment 구성**

| 항목      | 값              |
| --------- | --------------- |
| Name      | `ai-deployment` |
| Namespace | `mine-app`      |
| Replicas  | `2`             |
| Container | `mine-ai`       |
| Port      | `8000`          |
| Strategy  | `RollingUpdate` |

**Replicas: 2 선정 근거**

- AI Server는 Gemini 및 STT API 호출을 중계하는 **stateless 서비스**이며, Pod 장애 발생 시에도 요청 처리가 지속되어야 한다.
- 또한 부하 테스트 결과 **AI 인스턴스 2대 구성으로 목표 트래픽을 안정적으로 처리 가능함**을 확인하였으므로, 최소 가용성을 확보하기 위해 **2개의 Replica로 구성하였다.**

**Strategy: RollingUpdate 선정 근거**

- AI 서비스 역시 배포 중에도 서비스 요청을 계속 처리할 수 있도록 Backend와 동일하게 **RollingUpdate 전략을 적용하였다.**

### 3.4.3 Traefik Deployment

**Deployment 구성**

| 항목      | 값                   |
| --------- | -------------------- |
| Name      | `traefik-deployment` |
| Namespace | `ingress-system`     |
| Replicas  | `2`                  |
| Container | `traefik`            |
| Port      | `80`                 |
| Strategy  | `RollingUpdate`      |

**Replicas: 2 선정 근거**

- Traefik은 외부 트래픽을 클러스터 내부 서비스로 전달하는 **Ingress Controller** 역할을 수행한다.
- Ingress 계층이 단일 Pod로 구성될 경우 해당 Pod 장애 시 클러스터 전체의 트래픽 유입이 중단될 수 있으므로 **Ingress 계층 역시 다중 Replica로 구성할 필요가 있다.**

### 3.4.4 공통 설정

본 프로젝트의 Deployment에는 다음과 같은 공통 설정을 적용하였다.

| 항목            | 설명                                                                           |
| --------------- | ------------------------------------------------------------------------------ |
| label           | 서비스 식별을 위한 `app` label 사용(`app: frontend`,`app: backend`, `app: ai`) |
| resources       | 앞서 산정한 CPU / Memory request, limit 적용                                   |
| restartPolicy   | Always                                                                         |
| imagePullPolicy | IfNotPresent                                                                   |
| readinessProbe  | 서비스 준비 상태 확인                                                          |
| livenessProbe   | 컨테이너 장애 감지 및 재시작                                                   |

## 3.5 Node 스펙 산정

본 절에서는 앞서 정의한 **Pod 리소스(Request)** 와 **Replica 수**를 기준으로 Master, Worker Node의 적정 스펙과 개수를 산정한다.

Kubernetes 스케줄링은 Pod의 `limit`이 아니라 **`request` 기준**으로 이루어지므로, Node 산정 역시 Request 합계를 기준으로 계산하였다.

> 참고로 Kubernetes CPU 단위에서 **1000m = 1 vCPU** 이다.

### 3.5.1 최종 Node 구성

본 프로젝트의 Kubernetes Node 구성은 다음과 같다.

| Node 종류   | 개수 | 인스턴스 타입 | vCPU | Memory |
| ----------- | ---- | ------------- | ---- | ------ |
| Master Node | 3    | `t4g.medium`  | 2    | 4Gi    |
| Worker Node | 4    | `t4g.medium`  | 2    | 4Gi    |

이 구성을 통해 다음과 같은 요구사항을 충족할 수 있다.

- Frontend / Backend / AI / Traefik 워크로드의 기본 Replica 수용
- ArgoCD 운영 컴포넌트 수용
- 롤링 업데이트 및 HPA 확장 여유 확보
- Worker Node 장애 발생 시에도 핵심 서비스 가용성 유지

아래 절에서는 해당 Node 구성이 도출된 산정 과정과 근거를 설명한다.

### 3.5.2 Control Plane (Master Node) 사양 산정 : `t4g.medium`

Control Plane은 Kubernetes의 핵심 제어 기능을 담당하며, 주요 구성 요소는 다음과 같다.

- **kube-apiserver** : 클러스터 API 진입점
- **kube-scheduler** : Pod 스케줄링 담당
- **kube-controller-manager** : 클러스터 상태 관리
- **etcd** : 클러스터 상태 저장

Kubernetes Control Plane의 최소 권장 사양은 **2 vCPU / 4GB Memory 수준**이며, 특히 `etcd`는 클러스터 상태 데이터를 메모리에 캐싱하고 지속적인 `watch` 요청을 처리하기 때문에 충분한 메모리 확보가 필요하다.

- 실제로 `kube-apiserver`, `etcd`, `controller-manager`가 함께 동작할 경우 Control Plane 메모리 사용량은 **약 2~3GB 수준까지 증가**할 수 있다.
- 따라서 본 서비스에서는 Control Plane의 안정적인 운영과 클러스터 상태 관리의 신뢰성을 확보하기 위해 4GB 메모리를 제공하는 `t4g.medium` 인스턴스를 Master Node 사양으로 선정하였다.

### 3.5.3 전체 Pod Resource 계산

**CPU Request 합계**

| 서비스   | CPU Request | Replica | 총 CPU |
| -------- | ----------- | ------- | ------ |
| Backend  | 500m        | 3       | 1500m  |
| Frontend | 300m        | 2       | 600m   |
| AI       | 400m        | 2       | 800m   |
| Traefik  | 100m        | 2       | 200m   |

- 총 CPU Request = `3100m`

**Memory Request 합계**

| 서비스   | Memory Request | Replica | 총 Memory |
| -------- | -------------- | ------- | --------- |
| Backend  | 512Mi          | 3       | 1536Mi    |
| Frontend | 512Mi          | 2       | 1024Mi    |
| AI       | 512Mi          | 2       | 1024Mi    |
| Traefik  | 128Mi          | 2       | 256Mi     |

- 총 Memory Request = `3840Mi`

즉, 기본 애플리케이션 워크로드만 보더라도 최소 **CPU 3100m / Memory 3840Mi**가 필요하다.

### 3.5.4 Worker Node 인스턴스 사양 선정 : `t4g.medium`

Worker Node는 Frontend, Backend, AI, Traefik과 같은 애플리케이션 워크로드뿐 아니라, 클러스터 내부 운영 컴포넌트인 **ArgoCD**까지 함께 수용해야 한다.

또한 본 프로젝트는 다음 조건을 함께 고려해야 한다.

- Frontend의 SSR 워크로드 추가
- ArgoCD 운영 컴포넌트 배치
- RollingUpdate 시 일시적 Pod 증가
- HPA 확장 여유 확보
- Worker Node 장애 시 재스케줄링 여유 확보

이러한 조건에서는 단순히 “현재 Pod가 겨우 올라가는 수준”이 아니라, **운영 중 일시적인 자원 증가까지 감당할 수 있는 Memory 여유**가 중요하다.

특히 Frontend는 Next.js 기반 SSR 서버로 동작하고, ArgoCD 역시 `server`, `application-controller`, `repo-server`, `redis` 등 여러 컴포넌트로 구성되므로, 기존 `t4g.small(2Gi)`보다 메모리 여유가 큰 인스턴스가 필요하다고 판단하였다.

따라서 Worker Node는 **2 vCPU / 4Gi Memory** 사양의 `t4g.medium`으로 선정하였다.

### 3.5.5 Node 안정 사용률 적용

Kubernetes에서는 Node 리소스를 100%까지 사용하는 대신, 시스템 컴포넌트와 트래픽 스파이크 대응을 고려하여 일정 수준의 여유 자원을 확보하는 것이 일반적이다.

본 프로젝트에서는 **Node 안정 사용률을 70% 기준**으로 적용하였다. 그 이유는 다음과 같다

- Pod Request 값 자체를 이미 보수적으로 산정하였음
- Control Plane과 Worker Node를 분리하여 Worker는 애플리케이션 중심으로 사용됨
- 30% 수준의 여유만으로도 시스템 오버헤드와 일시적 자원 증가를 충분히 감당 가능함

이 기준을 적용하면 Worker Node 1대(`t4g.medium`)에서 실제 워크로드에 사용할 수 있는 자원은 다음과 같다.

**CPU**

```
2 vCPU × 0.7 = 1.4 vCPU (1400m)
```

**Memory**

```
4Gi × 0.7 = 2.8Gi
```

### 3.5.6 Worker Node 수 산정 : 4개

Worker Node 1대(`t4g.medium`)에서 안정적으로 사용할 수 있는 자원은 다음과 같다.

- CPU: **1400m**
- Memory: **2.8Gi**

이를 기준으로 기본 애플리케이션 워크로드를 계산하면:

**CPU 기준**

```
3100m ÷ 1400m ≈ 2.21 node
```

**Memory 기준**

```
3840Mi ÷ 2.8Gi ≈ 1.34 node
```

즉, **기본 Replica만 수용하는 최소 기준으로는 Worker Node 3대면 가능**하다.

하지만 본 프로젝트는 단순 최소 수용이 아니라 다음 요소를 함께 고려하였다.

- Frontend / Backend / AI / Traefik 동시 운영
- ArgoCD 시스템 컴포넌트 수용
- RollingUpdate 시 일시적 Pod 증가
- HPA에 따른 제한적 확장
- Worker Node 1대 장애 시에도 핵심 서비스 유지

특히 HPA 최대 확장까지 고려할 경우 애플리케이션 CPU Request는 다음 수준까지 증가한다.

- Frontend: `2 → 3` = **+300m**
- Backend: `3 → 4` = **+500m**
- AI: `2 → 3` = **+400m**

즉 추가 CPU Request는 총 **1200m**이며, 기본 3100m와 합치면 최대 **4300m** 수준까지 증가할 수 있다.

Worker Node 3대의 안정 사용 가능 CPU는 `1400m × 3 = 4200m`으로, HPA 최대 확장과 운영 컴포넌트 여유를 함께 고려하면 충분하지 않다.

반면 Worker Node 4대의 안정 사용 가능 CPU는 `1400m × 4 = 5600m`이므로, 기본 워크로드 + HPA 확장 + ArgoCD 운영 자원까지 포함한 구조를 보다 안정적으로 수용할 수 있다.

따라서 본 프로젝트에서는 **Worker Node를 `t4g.medium` 4대로 구성**하였다.

## 3.6 HPA(Horizontal Pod Autoscaler) 구성

Kubernetes 환경에서는 트래픽 변동에 따라 Pod 수를 동적으로 조정할 수 있어야 한다.

이를 위해 본 프로젝트는 **CPU 사용률 기준 HPA**를 적용하여 제한적인 범위 내에서 Pod를 자동 확장하도록 설계하였다.

본 프로젝트는 특히 챌린지 모드 진행 시간대에 사용자가 집중될 수 있으며,

- Frontend는 SSR 요청 증가
- Backend는 API 및 WebSocket 처리 증가
- AI는 음성 처리 요청 증가

와 같은 부하가 발생할 수 있다.

다만 HPA는 무제한 확장이 아니라, **Worker Node 4대(`t4g.medium`) 기준에서 현실적으로 수용 가능한 범위** 안에서 설정하였다.

### 3.6.1 Auto Scaling 기준

본 프로젝트에서는 HPA 기준 메트릭으로 **CPU 사용률**을 사용한다.

CPU 사용률은 Kubernetes에서 가장 일반적으로 사용되는 HPA 기준이며, 트래픽 증가에 따라 애플리케이션 처리 부하가 높아질 때 비교적 직관적으로 확장 시점을 판단할 수 있다.

**Target CPU Utilization을 70%** 로 설정한 이유는 아래를 고려하여 설정한 값이다.

- CPU 사용률이 90~100%에 도달한 이후에는 이미 응답 지연이 발생할 수 있음
- 너무 낮은 기준(예: 50%)은 불필요한 확장을 자주 유발할 수 있음
- 70% 수준은 **리소스 효율성과 확장 시점의 균형**을 맞추기 위한 일반적인 시작값임
- WebSocket 연결과 챌린지 모드 집중 트래픽이 존재하는 서비스 특성상, **리소스 포화 전에 선제적으로 확장**하는 것이 유리함

### 3.6.2 Backend HPA 정책

Backend는 현재 **기본 Replica 3개**로 구성되어 있으며, 이는 Worker Node 4대 구조에서 Pod를 각 Node에 분산 배치하여 기본 가용성을 확보하기 위한 값이다.

다만 피크 시간대에는 일시적인 요청 집중이 발생할 수 있으므로, 기본 Replica를 유지하면서도 **제한적인 범위 내에서 자동 확장**이 가능하도록 HPA를 설정한다.

| 항목                   | 값  |
| ---------------------- | --- |
| minReplicas            | 3   |
| maxReplicas            | 4   |
| target CPU utilization | 70% |

**선정 근거**

- Backend는 핵심 API 계층으로, 기본 3개 Replica를 통해 가용성과 분산 배치를 확보한다.
- 챌린지 모드와 WebSocket 연결 집중 시 API 부하가 증가할 수 있으므로 **3 → 4 수준의 제한적 확장**을 적용하였다.
- 4개까지 확장하면 피크 시간대 응답 지연 완화에 도움이 되면서도 클러스터 전체 자원 범위를 크게 벗어나지 않는다.

### 3.6.3 Frontend HPA 정책

| 항목                   | 값  |
| ---------------------- | --- |
| minReplicas            | 2   |
| maxReplicas            | 3   |
| target CPU utilization | 70% |

**선정 근거**

- Frontend는 Next.js 기반 SSR 서버로, 사용자 요청의 첫 진입점이다.
- 단일 Pod 장애 시 화면 접근 장애가 발생할 수 있으므로 기본 Replica는 2개로 유지한다.
- 이벤트성 유입이나 메인/대시보드 진입 집중 시 SSR 요청 증가 가능성이 있으므로 **2 → 3 수준의 제한적 확장**을 적용하였다.

### 3.6.4 AI HPA 정책

AI 서비스는 FastAPI 기반으로 동작하며, 직접 모델 추론을 수행하기보다 **Gemini / RunPod STT API 호출을 중계하는 역할**을 담당한다.

따라서 AI 서비스의 병목은 Backend보다 CPU 사용량보다도 **외부 API 응답 시간, 동시 요청 수, I/O 대기 시간**의 영향을 크게 받을 수 있다.

그럼에도 불구하고 챌린지 모드 등 특정 시간대에는 음성 처리 요청이 집중될 수 있으므로, 기본 Replica 외에 **제한적인 자동 확장**이 가능하도록 HPA를 설정한다.

| 항목                   | 값  |
| ---------------------- | --- |
| minReplicas            | 2   |
| maxReplicas            | 3   |
| target CPU utilization | 70% |

**AI HPA 선정 근거**

- AI 서비스는 외부 API 연동 중심의 stateless 서비스이며, 기본 2개 Replica로 최소 가용성을 확보한다.
- 외부 AI API 호출 증가 시 동시 요청 수가 늘어날 수 있으므로 **2 → 3 수준의 제한적 확장**을 적용하였다.
- 다만 AI는 CPU 집약형보다 I/O 의존성이 크므로 Backend보다 보수적으로 확장 범위를 설정하였다.

### 3.6.5 **Traefik 미적용 이유**

Traefik은 외부 트래픽을 내부 서비스로 전달하는 **Ingress Controller**로, 현재 구조에서는 **Replica 2개를 고정 운영**하도록 설계하였다.

Traefik에 HPA를 적용하지 않은 이유는 다음과 같다.

- 현재 서비스 규모에서는 **Replica 2개로도 기본 가용성 확보 가능**
- Backend, AI와 달리 비즈니스 로직을 직접 처리하지 않는 **상대적으로 경량 프록시 계층**
- 현재 Worker Node 4대 구조에서는 Traefik까지 자동 확장 대상으로 포함할 경우, 전체 Node 자원 여유가 더 빠르게 줄어들 수 있음
- 우선은 Backend / AI를 주요 확장 대상으로 두는 것이 더 효과적

따라서 본 프로젝트에서는 Traefik은 **고정 Replica 2개로 운영**하고, HPA 적용 대상에서는 제외하였다.

### 3.6.6 HPA 적용 방향 정리

본 프로젝트의 HPA 전략은 다음과 같다.

| 워크로드 | 기본 Replica | HPA 적용 여부 | maxReplicas | 비고               |
| -------- | ------------ | ------------- | ----------- | ------------------ |
| Backend  | 3            | 적용          | 4           | 주요 API 처리 계층 |
| Frontend | 2            | 적용          | 3           | SSR 기반 진입점    |
| AI       | 2            | 적용          | 3           | 제한적 확장        |
| Traefik  | 2            | 미적용        | 2           | 고정 Replica 운영  |

이는 현재 **Worker Node 4대(t4g.medium) 기준의 클러스터 수용 범위**를 고려한 값이며, 향후 Worker Node 수 증가 또는 인스턴스 상향이 이루어질 경우 HPA 최대 Replica 수 역시 함께 조정할 수 있다.

즉 본 프로젝트의 HPA는 **현재 클러스터 자원 범위 안에서 동작하는 보수적이고 현실적인 자동 확장 정책**으로 설계하였다.

## 3.7 워크로드 배치 전략

Kubernetes에서는 Pod를 단순히 실행하는 것만으로는 안정적인 운영이 보장되지 않는다.

특히 다중 Node 환경에서는 **어떤 노드에 어떤 Pod가 배치되는지**에 대한 정책이 중요하다.

본 프로젝트는 **Master Node 3대, Worker Node 4대 구조**를 기반으로 클러스터를 구성하며, 애플리케이션 워크로드는 Worker Node에만 배치되도록 설계하였다.

또한 Backend, Frontend, AI, Traefik Pod가 특정 Node에 편중되지 않도록 **Replica 분산 배치 전략**을 적용하였다.

### 3.7.1 기본 배치 원칙

본 프로젝트의 워크로드 배치 전략은 다음 원칙을 기준으로 한다.

- Control Plane에는 애플리케이션 워크로드를 배치하지 않는다.
- Backend, Frontend, AI, Traefik, ArgoCD는 Worker Node에만 배치한다.
- 동일 서비스의 Replica는 가능한 서로 다른 Worker Node에 분산 배치한다.
- 특정 Node 장애 시에도 서비스가 유지될 수 있도록 편중 배치를 방지한다.

### 3.7.2 Node Label 및 nodeSelector

Control Plane Node는 클러스터 제어 역할에 집중해야 하므로 애플리케이션 워크로드가 Master Node에 스케줄링되지 않도록 해야 한다.

이를 위해 Worker Node에 label을 부여하고 애플리케이션 Pod는 `nodeSelector`를 통해 Worker Node에만 배치되도록 설계하였다.

| 항목         | 적용 여부 | 이유                                    |
| ------------ | --------- | --------------------------------------- |
| node label   | 적용      | Node 역할 구분                          |
| nodeSelector | 적용      | 애플리케이션 Pod를 Worker Node에만 배치 |

Master Node는 기본적으로 Kubernetes에서 `taint`가 적용되므로 별도의 toleration을 부여하지 않아 애플리케이션 Pod가 스케줄링되지 않는다.

### 3.7.3 Pod Anti-Affinity 적용

본 프로젝트에서는 동일 서비스의 Replica가 특정 Worker Node에 몰리지 않도록 **Pod Anti-Affinity**를 적용한다.

Pod Anti-Affinity는 `required`가 아닌 **`preferredDuringSchedulingIgnoredDuringExecution`** 수준으로 적용하며, 그 이유는 다음과 같다.

- `required`는 분산 배치가 불가능한 경우 Pod가 Pending 상태로 남을 수 있음
- `preferred`는 가능한 경우 서로 다른 Node에 우선 배치하되, 자원 상황상 어려울 경우 동일 Node 배치도 허용함
- 현재 프로젝트는 **가용성 확보와 스케줄링 유연성의 균형**이 중요함

따라서 Backend 3 Replica, Frontend 2 Replica, AI 2 Replica, Traefik 2 Replica 모두 가능한 서로 다른 Worker Node에 우선 분산되도록 설계하였다.

### 3.7.4 topology spread 적용

Topology Spread Constraints는 Pod가 특정 topology domain에 편중되지 않도록 분산 배치하는 기능이다.

본 프로젝트는 Worker Node 4개 기반 구조를 사용하므로, 우선적으로 **Node 단위 분산 배치**를 적용한다.

**적용 기준**

```
topologyKey: kubernetes.io/hostname
```

| 항목                 | 적용 여부      | 이유               |
| -------------------- | -------------- | ------------------ |
| hostname 기준 spread | 적용           | Node 편중 방지     |
| zone 기준 spread     | 향후 확장 고려 | Multi-AZ 분산 가능 |

Pod Anti-Affinity만으로도 일정 수준 분산이 가능하지만, Topology Spread를 함께 적용하면 특정 Node에 Pod가 과도하게 몰리는 상황을 더 명확하게 방지할 수 있다.

### 3.7.5 워크로드 배치 전략 정리

| 항목               | 적용 방식                               |
| ------------------ | --------------------------------------- |
| node label         | Worker Node에 역할 label 부여           |
| nodeSelector       | 애플리케이션 Pod를 Worker Node에만 배치 |
| Pod Anti-affinity  | 동일 서비스 Replica 분산                |
| topology spread    | hostname 기준 적용                      |
| Control Plane 분리 | Master Node taint 유지                  |

본 프로젝트는 소규모 Kubernetes 클러스터를 전제로 하므로, 과도하게 복잡한 스케줄링 정책보다는 **가용성 확보에 필요한 최소한의 배치 정책**을 우선 적용하였다.

향후 Worker Node 수가 증가하거나 AZ 수가 확장될 경우, zone 기준 topology spread 및 보다 정교한 affinity 정책으로 확장할 수 있다.

## 3.8 헬스체크 및 복구 전략

Kubernetes에서는 Pod가 단순히 실행 중(Running) 상태라고 해서 실제로 요청을 정상 처리할 수 있는 것은 아니다.

애플리케이션이 완전히 기동되기 전이거나, 내부적으로 비정상 상태에 빠졌거나, 초기화가 아직 끝나지 않은 경우에도 Pod는 실행 중으로 보일 수 있다.

따라서 본 프로젝트에서는 **readinessProbe**, **livenessProbe**, **startupProbe**를 활용하여 서비스 준비 상태, 장애 상태, 초기 기동 상태를 구분하여 관리하도록 설계하였다.

이를 통해 다음과 같은 운영 목표를 달성하고자 한다.

- 준비되지 않은 Pod로 트래픽이 유입되는 상황 방지
- 비정상 상태 Pod 자동 복구
- 초기 기동 시간이 긴 워크로드의 오탐지 방지
- 롤링 업데이트 시 무중단 트래픽 전환 보장

### 3.8.1 Probe 종류별 역할

| Probe 종류     | 역할                                    | 실패 시 동작                                                 |
| -------------- | --------------------------------------- | ------------------------------------------------------------ |
| readinessProbe | 서비스 요청을 받을 준비가 되었는지 확인 | Service Endpoint에서 제외                                    |
| livenessProbe  | 애플리케이션이 정상 동작 중인지 확인    | 컨테이너 재시작                                              |
| startupProbe   | 초기 기동이 완료되었는지 확인           | 실패 시 컨테이너 재시작, 성공 전까지 liveness/readiness 지연 |

### 3.8.2 readinessProbe 적용 전략

`readinessProbe`는 Pod가 **실제 요청을 처리할 준비가 되었는지**를 확인하는 Probe이다.

본 프로젝트에서는 Backend, Frontend, AI 모두 readinessProbe를 적용하여, 서비스가 준비된 Pod에만 트래픽이 전달되도록 구성하였다.

| 워크로드 | readinessProbe 적용 여부 | 이유                                        |
| -------- | ------------------------ | ------------------------------------------- |
| Backend  | 적용                     | Spring Boot 기동 완료 이후에만 요청 수신    |
| Frontend | 적용                     | Next.js SSR 서버 기동 완료 이후 요청 수신   |
| AI       | 적용                     | FastAPI 초기 로딩 완료 후에만 요청 수신     |
| Traefik  | 적용                     | Ingress Controller 준비 완료 후 트래픽 수신 |

- Backend는 Spring Boot 초기화, Bean 로딩, DB 연결 준비 등이 완료되어야 정상 응답이 가능하므로 readinessProbe를 적용한다.
- Frontend는 Next.js 기반 SSR 서버로 동작하며 컨테이너 시작 직후에는 HTTP 서버 초기화가 완료되지 않았을 수 있다. 따라서 readinessProbe를 통해 **서버 준비 완료 이후부터만 트래픽을 전달하도록 구성한다.**
- AI 역시 FastAPI 초기 로딩 완료 이전에는 요청 처리 준비가 끝나지 않을 수 있으므로 readinessProbe를 적용한다.
- Traefik 또한 준비 완료 전 외부 요청을 받지 않도록 readinessProbe 적용이 적절하다.

### 3.8.3 livenessProbe 적용 전략

`livenessProbe`는 컨테이너가 **살아는 있지만 정상적으로 동작하지 않는 상태**를 감지하기 위한 Probe이다.

| 워크로드 | livenessProbe 적용 여부 | 이유                                                                                                                                 |
| -------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Backend  | 적용                    | JVM hang / deadlock / 응답 불가 상태 복구                                                                                            |
| Frontend | 미적용                  | Node.js 서버는 비교적 경량이며 hang 발생 가능성이 낮음                                                                               |
| AI       | 적용                    | FastAPI 비정상 응답 상태 자동 복구                                                                                                   |
| Traefik  | 미적용                  | 현재 규모에서는 readinessProbe만으로도 정상 동작 여부 판단이 가능하며, 불필요한 재시작을 방지하기 위해 livenessProbe는 적용하지 않음 |

- Backend는 장시간 실행되는 JVM 서비스이므로 hang이나 응답 불가 상태가 발생할 수 있다.
- Frontend는 Node.js 기반 애플리케이션으로 비교적 단순한 구조이며, 현재 서비스 규모에서는 불필요한 재시작을 방지하기 위해 livenessProbe는 적용하지 않는다.
- AI 서비스 역시 외부 API 호출 중계 과정에서 비정상 상태에 빠질 수 있으므로 livenessProbe를 적용한다.
- Traefik은 상대적으로 단순한 프록시 역할을 수행하며, readinessProbe를 통해 트래픽 수신 가능 여부를 충분히 판단할 수 있다. 따라서 현재 클러스터 규모에서는 불필요한 재시작을 방지하기 위해 livenessProbe는 적용하지 않는다. 향후 트래픽 증가나 운영 환경 변화에 따라 필요 시 적용을 고려할 수 있다.

### 3.8.4 startupProbe 적용 전략

`startupProbe`는 초기 기동 시간이 긴 애플리케이션이 준비 중일 때 liveness/readiness 실패로 잘못 판단되어 재시작되는 것을 방지하기 위한 Probe이다.

| 워크로드 | startupProbe 적용 여부 | 이유                                       |
| -------- | ---------------------- | ------------------------------------------ |
| Backend  | 적용                   | Spring Boot 초기 기동 시간 보호            |
| Frontend | 미적용                 | Next.js 서버 기동이 빠름                   |
| AI       | 적용                   | FastAPI 초기 로딩 및 향후 초기화 시간 고려 |
| Traefik  | 미적용                 | 상대적으로 기동이 빠름                     |

- Backend는 Spring Boot 초기화 과정이 필요하므로 startupProbe 적용이 적절하다.
- AI 역시 현재는 경량 서비스이지만 향후 초기화 로직 확장 가능성을 고려해 적용하는 것이 안전하다.
- Traefik은 기동이 빠르므로 startupProbe는 미적용해도 무방하다.

### 3.8.5 워크로드별 Probe 적용 정리

| 워크로드 | readinessProbe | livenessProbe | startupProbe |
| -------- | -------------- | ------------- | ------------ |
| Backend  | 적용           | 적용          | 적용         |
| Frontend | 적용           | 미적용        | 미적용       |
| AI       | 적용           | 적용          | 적용         |
| Traefik  | 적용           | 선택 적용     | 미적용       |

### 3.8.6 Probe 경로 예시

Backend는 Spring Boot Actuator 기반 헬스체크를 사용하고, AI는 FastAPI의 `/health` 엔드포인트를 기준으로 Probe를 구성한다. Frontend는 Next.js 서버가 정상적으로 요청을 처리할 수 있는지를 확인하기 위해 `/health`를 readinessProbe 기준으로 사용한다.

| 워크로드 | Probe 경로                   | 포트 |
| -------- | ---------------------------- | ---- |
| Backend  | `/actuator/health/readiness` | 8080 |
| Backend  | `/actuator/health/liveness`  | 8080 |
| Frontend | `/health`                    | 3000 |
| AI       | `/health`                    | 8000 |

# 4. 운영 전략

## 4.1 배포 전략

본 프로젝트의 Kubernetes 환경에서는 서비스 중단을 최소화하고 안정적인 버전 교체를 수행하기 위해 **Deployment 기반 RollingUpdate 배포 전략**을 사용한다.

Frontend, Backend, AI 서비스는 모두 사용자 요청 처리와 직접적으로 연결된 워크로드이므로 배포 중에도 서비스가 지속적으로 제공되어야 한다. 따라서 기존 Pod를 한 번에 교체하는 방식이 아니라 **새로운 Pod를 준비한 뒤 점진적으로 트래픽을 전환하는 방식**을 적용하였다.

또한 Kubernetes Deployment는 기본적으로 RollingUpdate 전략을 제공하므로 별도의 복잡한 배포 도구 없이도 안정적인 무중단에 가까운 배포를 구현할 수 있다.

Blue-Green 또는 Canary 배포 방식도 Kubernetes 환경에서 구현 가능하지만, 현재 클러스터는 **Worker Node 4대 기반의 소규모 환경**이므로 추가 리소스와 운영 복잡도를 고려하여 우선 적용 대상에서 제외하였다.

### 4.1.1 워크로드별 배포 적용 방식

| 워크로드 | 배포 전략     | 설명                         |
| -------- | ------------- | ---------------------------- |
| Backend  | RollingUpdate | 사용자 API 요청 처리 계층    |
| Frontend | RollingUpdate | SSR 기반 웹 서비스 제공 계층 |
| AI       | RollingUpdate | AI API 연동 처리 계층        |
| Traefik  | RollingUpdate | Ingress Controller           |

- 워크로드 모두 Deployment 기반 RollingUpdate를 사용하되, 실제 운영상 가장 중요한 대상은 **Backend와 AI**이다.
- 특히 Backend와 AI는 사용자 요청 처리 과정에서 핵심 역할을 수행하므로 배포 중에도 서비스 가용성을 유지하는 것이 중요하다.
- Frontend 또한 SSR 기반 Next.js 서버로 동작하므로 Pod 교체 시 서비스 중단이 발생하지 않도록 RollingUpdate 방식으로 배포하도록 구성하였다.
- Traefik 역시 Kubernetes 내부에서 Deployment 형태로 실행되는 Ingress Controller이므로 설정 변경 또는 버전 업데이트 시 Pod를 순차적으로 교체하는 방식으로 배포된다.

### 4.1.2 RollingUpdate 세부 정책

본 프로젝트에서는 서비스 가용성을 우선 고려하여 다음과 같은 정책을 적용하였다.

| 항목              | 값   | 적용 이유                          |
| ----------------- | ---- | ---------------------------------- |
| `maxUnavailable`  | `0`  | 배포 중 기존 가용 Pod 수 감소 방지 |
| `maxSurge`        | `1`  | 한 번에 과도한 Pod 증가 방지       |
| `minReadySeconds` | `10` | Pod 준비 직후 불안정 상태 방지     |

- `maxUnavailable`을 `0`으로 설정함으로써 배포 중에도 기존 Pod가 유지되도록 하여 서비스 중단 가능성을 최소화하였다.
- 또한 `maxSurge`를 `1`로 제한하여 소규모 클러스터 환경에서 과도한 자원 사용을 방지하도록 설계하였다.

### 4.1.3 Probe 기반 트래픽 제어

Probe 설정은 [3.8 헬스체크 및 복구 전략](#38-헬스체크-및-복구-전략)에서 각 워크로드별 적용 여부와 목적을 이미 정의하였다.

본 절에서는 **배포 전략(RollingUpdate) 과정에서 Probe가 트래픽 전환에 어떻게 활용되는지**를 중심으로 다시 정리한다.

- RollingUpdate 배포에서는 새로운 Pod가 생성되더라도 **readinessProbe가 성공하기 전까지 Service Endpoint에 포함되지 않는다.**
- 따라서 준비되지 않은 Pod로 트래픽이 전달되는 상황을 방지할 수 있으며, 새로운 Pod가 정상적으로 준비된 이후에만 기존 Pod가 순차적으로 종료된다.

배포 과정에서의 트래픽 전환 흐름은 다음과 같다.

```
새 Pod 생성
→ 애플리케이션 초기화
→ readinessProbe 성공
→ Service Endpoint 등록
→ 기존 Pod 종료
```

또한 Backend와 AI 서비스는 초기 기동 시간이 존재할 수 있으므로 **startupProbe를 함께 적용하여 초기화 과정에서 불필요한 재시작이 발생하지 않도록 구성하였다.**

이를 통해 Kubernetes 배포 과정에서도 **준비 상태 기반 트래픽 제어와 안정적인 롤링 업데이트**가 가능하도록 설계하였다.

### 4.1.4 종료 처리(Graceful Shutdown) 전략

롤링 업데이트 과정에서 기존 Pod가 종료될 때 **처리 중인 요청이 중단되지 않도록 Graceful Shutdown 전략**을 적용하였다.

Kubernetes에서는 Pod 종료 시 다음 설정을 통해 애플리케이션 정리 시간을 보장한다.

```
terminationGracePeriodSeconds: 30
```

- Pod가 종료 신호(SIGTERM)를 받으면 즉시 종료되는 것이 아니라, 설정된 시간 동안 애플리케이션이 요청 처리를 마무리할 수 있도록 대기하게 된다.
- 이를 통해 배포 중 요청 실패나 연결 끊김 가능성을 최소화할 수 있다.

**Spring Boot Graceful Shutdown 설정**

Backend 서비스는 Spring Boot 기반 애플리케이션이므로, Kubernetes 종료 신호를 정상적으로 처리할 수 있도록 다음 설정을 적용하였다.

```
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

- `server.shutdown: graceful` 설정을 통해 SIGTERM 수신 시 신규 요청 수신을 중단하고,
- `timeout-per-shutdown-phase` 설정을 통해 진행 중인 요청을 일정 시간 동안 정상적으로 마무리할 수 있도록 구성하였다.

### 4.1.5 롤백 전략

배포 이후 신규 버전 Pod에서 문제가 발생할 경우 다음 기준으로 롤백을 수행한다.

- readinessProbe 실패 지속
- API 오류 증가
- AI 서비스 호출 실패 증가
- 응답 지연 증가

본 프로젝트는 **GitOps 기반 ArgoCD 배포 구조**를 사용하므로, 롤백은 다음 방식으로 수행할 수 있다.

1. Cloud Repository의 Helm values.yaml에서 이미지 태그를 이전 정상 버전으로 되돌림
2. Git Commit 또는 Git Revert 수행
3. ArgoCD가 변경을 감지하여 이전 버전으로 재배포 수행

또한 긴급 대응 상황에서는 Kubernetes Deployment의 이전 ReplicaSet으로 되돌리는 롤백도 가능하다.

### 4.1.6 배포 전략 요약

| 항목             | 적용 방식                      |
| ---------------- | ------------------------------ |
| 배포 방식        | Deployment 기반 RollingUpdate  |
| 서비스 중단 방지 | `maxUnavailable: 0`            |
| 배포 속도 제어   | `maxSurge: 1`                  |
| 준비 상태 확인   | readinessProbe / startupProbe  |
| 종료 처리        | Graceful Shutdown              |
| 롤백 방식        | GitOps 기반 이전 Revision 복구 |

## 4.2 CI/CD 전략 : GitHub Actions + ECR + Helm + ArgoCD

> 흐름 구성도
<img width="749" height="286" alt="image" src="https://github.com/user-attachments/assets/a2c94bd9-4fc0-46f3-8f3e-b86316cb05d5" />


본 프로젝트는 Kubernetes 환경에서의 선언형 배포와 운영 일관성을 확보하기 위해 **GitHub Actions 기반 CI + ArgoCD 기반 CD** 구조를 채택하였다.

기존 V2 환경에서는 GitHub Actions에서 Docker 이미지를 빌드한 후 SSM을 통해 EC2 인스턴스에 접속하여 `docker compose` 기반으로 배포를 수행하였다.

그러나 Kubernetes 환경에서는 클러스터 상태를 선언적으로 관리하고 배포 이력을 Git을 기준으로 추적하는 방식이 운영 안정성 측면에서 유리하다고 판단하였다.

따라서 V3 Kubernetes 환경에서는 **CI와 CD의 역할을 명확히 분리**하고, Git 저장소를 기준으로 클러스터 상태를 동기화하는 **GitOps 방식의 배포 전략**을 적용하였다.

| 역할                        | 적용 기술      |
| --------------------------- | -------------- |
| CI (Continuous Integration) | GitHub Actions |
| Container Registry          | Amazon ECR     |
| 패키징 및 배포 템플릿       | Helm Chart     |
| CD (Continuous Delivery)    | ArgoCD GitOps  |

### 4.2.1 CI 구성 (GitHub Actions)

CI 단계에서는 애플리케이션 코드의 품질 검증과 컨테이너 이미지 빌드를 수행한다.

본 프로젝트는 기존 개발 환경에서 이미 GitHub Actions 기반 CI 파이프라인을 사용하고 있으므로, 동일한 도구를 유지하여 학습 비용과 운영 복잡도를 최소화하였다.

CI 단계에서는 다음 작업을 수행한다.

- 코드 Checkout
- 정적 분석 (SpotBugs, PMD, Checkstyle)
- 테스트 및 빌드 수행
- Docker 이미지 생성
- Amazon ECR에 이미지 Push

컨테이너 이미지는 **커밋 SHA 기반의 불변 태그 전략**(ex. `ECR/imyme-backend:d47ac91`) 을 사용하여 생성한다. 불변 태그를 사용함으로써 특정 배포 버전을 명확히 추적할 수 있으며, GitOps 기반 롤백 시에도 안정적인 버전 관리가 가능하다.

### 4.2.2 GitOps 기반 CD 구성 (ArgoCD)

CD 단계에서는 Kubernetes 클러스터에 직접 배포를 수행하지 않고, **Git 저장소에 선언된 배포 상태를 기준으로 ArgoCD가 클러스터를 동기화하도록 구성하였다.**

이를 위해 애플리케이션 코드 저장소와 별도로 **Cloud 배포 전용 Git 저장소에 다음과** 같은 Kubernetes 배포 정의를 포함시킨다.

- Helm Chart
- values.yaml
- Kubernetes Manifest
- ArgoCD Application 정의

CI 단계에서 새로운 컨테이너 이미지가 ECR에 push되면, GitHub Actions가 Cloud 저장소의 Helm values 파일에 새로운 이미지 태그를 반영한다.

예시:

```
backend:
  image:
    repository: 219268921033.dkr.ecr.ap-northeast-2.amazonaws.com/imyme-backend
    tag: d47ac91
```

Cloud 저장소의 변경이 main 브랜치에 반영되면 ArgoCD가 이를 감지하여 다음 작업을 수행한다.

- Helm Chart 렌더링
- Kubernetes 리소스 비교
- 클러스터 상태 동기화
- RollingUpdate 기반 애플리케이션 배포

이를 통해 Kubernetes 클러스터는 항상 **Git 저장소에 선언된 상태와 동일한 상태를 유지하도록 관리된다.**

### 4.2.3 Helm Chart 기반 배포 관리

본 프로젝트는 Backend, Frontend, AI, Service, Ingress, HPA 등 다수의 Kubernetes 리소스를 함께 관리해야 하므로, 개별 YAML 파일을 직접 관리하는 방식보다 **Helm Chart 기반 템플릿 관리 방식**을 적용하였다.

Helm을 사용함으로써 다음과 같은 장점을 확보하여 애플리케이션 서비스의 배포 구조를 표준화하고 유지보수성을 향상시켰다

- Kubernetes 리소스 템플릿화
- 환경별 설정 분리
- 이미지 태그 및 리소스 설정 중앙 관리
- 배포 구조 일관성 확보

### 4.2.4 Cloud 저장소 구조

Cloud 저장소는 Kubernetes 배포 설정과 인프라 관리 코드를 함께 관리하지만, ArgoCD는 특정 경로만 동기화 대상으로 지정하도록 구성하였다.

```
cloud-repo
├ terraform
├ loadtest
└ k8s
   ├ argocd
   │  ├ mine-staging.yaml
   │  └ mine-prod.yaml
   ├ staging
   │  └ mine
   │     ├ Chart.yaml
   │     ├ values.yaml
   │     └ templates
   └ prod
      └ mine
         ├ Chart.yaml
         ├ values.yaml
         └ templates
```

ArgoCD Application 리소스에서는 다음 정보를 기준으로 배포 대상을 정의한다.

- Git 저장소 URL
- branch (`targetRevision : main/release`)
- 배포 디렉토리 경로 (`path : k8s/staging/mine, k8s/prod/mine`)

이를 통해 Cloud 저장소 전체가 아닌 **Kubernetes 배포 디렉토리만 클러스터와 동기화**하도록 구성하였다.

### 4.2.5 최종 CI/CD 흐름

Frontend, Backend, AI 서비스는 모두 동일한 **Kubernetes GitOps 기반 배포 흐름**을 사용한다.

```
Developer Push
      │
      ▼
GitHub Actions (CI)
- 코드 빌드 및 테스트
- Docker 이미지 생성
      │
      ▼
Amazon ECR
이미지 Push (commit SHA tag)
      │
      ▼
Cloud Repository 업데이트
Helm values.yaml 이미지 태그 변경
      │
      ▼
ArgoCD
Git 변경 감지
      │
      ▼
Helm Chart 렌더링
      │
      ▼
Kubernetes RollingUpdate 배포
```

## 4.3 장애 복구 전략

### 4.3.1 etcd quorum 상실

### 1) 적용 구성

| 항목               | 설계 값                   | 설명                         |
| ------------------ | ------------------------- | ---------------------------- |
| Control Plane 구성 | Master Node 3대           | 단일 Master 장애까지 허용    |
| etcd 구성          | stacked etcd 3멤버        | 각 Master에 etcd member 배치 |
| 허용 장애 범위     | 1개 member 장애           | 2개 이상 장애 시 quorum 상실 |
| 백업 전략          | etcd snapshot 주기적 백업 | 외부 저장소(S3)에 분리 보관  |

- 본 프로젝트는 Master Node 3대와 stacked etcd 3멤버 구조를 사용한다.
- etcd는 quorum 기반으로 동작하므로, 3멤버 기준으로 **2개 이상이 살아 있어야 클러스터 상태 변경이 가능**하다.
- 따라서 **Master Node 1대 장애까지는 클러스터 운영이 가능하지만**, **2대 이상 장애 발생 시 etcd quorum이 상실되어 Control Plane 기능이 중단**될 수 있다.

### 2) 장애 발생 시 영향

etcd quorum이 상실되면 다음과 같은 문제가 발생한다.

- kube-apiserver가 새로운 상태 변경 요청을 처리할 수 없음
- Deployment 변경, Pod 생성/삭제, 리소스 수정 불가
- Scheduler 및 Controller Manager 동작 중단

단, 이미 실행 중인 Pod는 Worker Node에서 **일정 시간 동안 계속 동작할 수 있다.**

### 3) 대응 방법

etcd quorum 상실 시 다음 절차로 복구를 수행한다.

1. 장애가 발생한 Master Node를 클러스터에서 격리
2. 가장 최신 etcd snapshot을 선택
3. snapshot을 기반으로 etcd 클러스터 복구
4. kube-apiserver 등 Control Plane 컴포넌트 재기동
5. Worker Node 및 주요 워크로드 상태 확인

즉 **etcd snapshot 기반 Control Plane 복구 절차**를 통해 클러스터 상태를 복원한다.

### 4.3.2 Worker Node 자원 부족으로 Pod 미배치

### 1) 적용 구성

| 항목          | 설계 값                           | 설명                            |
| ------------- | --------------------------------- | ------------------------------- |
| Worker Node   | t4g.medium 4대                    | 각 노드 2 vCPU / 4Gi Memory     |
| 워크로드      | Frontend / Backend / AI / Traefik | Kubernetes Deployment 기반 운영 |
| 확장 전략     | HPA (Backend / AI)                | CPU 사용률 기준 Pod 자동 확장   |
| 자원 정책     | requests / limits 설정            | 스케줄링 기준 자원 보장         |
| 모니터링 대상 | Node CPU / Memory / Pod Pending   | 자원 포화 상태 탐지             |

- 본 프로젝트는 Worker Node 4대 기준으로 Backend, Frontend, AI, Traefik 워크로드를 수용하도록 설계한다.
- 각 Pod에는 `requests / limits`를 설정하여 Kubernetes Scheduler가 적절한 노드에 Pod를 배치할 수 있도록 하였다.
- 또한 Backend,Frontend, AI 서비스에는 **HPA(Horizontal Pod Autoscaler)** 를 적용하여 트래픽 증가 시 Pod 수가 자동으로 증가하도록 구성하였다.

### 2) 장애 발생

트래픽 증가, HPA 확장, 롤링 업데이트, 또는 특정 Worker Node 장애가 동시에 발생할 경우 **남아 있는 Worker Node에 Pod를 더 이상 배치할 수 없는 상황**이 발생할 수 있다.

이 경우 새로 생성된 Pod는 `Pending` 상태로 남게 되며 Kubernetes Scheduler는 적절한 노드를 찾지 못해 Pod 배치를 완료하지 못한다.

특히 본 프로젝트처럼 **Worker Node 수가 제한적인 환경에서는 다음 상황이 동시에 발생할 경우 Pod 미배치가 발생할 수 있다.**

- Worker Node 1대 장애
- Backend /Frontend / AI HPA 확장
- 기존 Replica 유지

이 경우 Kubernetes는 Pod 생성을 시도하지만 실제 서비스에서 동작하는 **Replica 수는 기대보다 낮아질 수 있다.**

### 3) 대응 방법

1. **Pending Pod 원인 확인**
   - 먼저 `Pending` 상태 Pod의 이벤트를 확인하여 **CPU 부족, 메모리 부족, 스케줄링 제약 여부**를 확인한다.
   - 예시 : `0/3 nodes are available: 3 Insufficient cpu` → 노드에 CPU 자원이 부족하여 Pod 배치 실패

   | 확인 목적                   | 명령어                                        | 의미                         |
   | --------------------------- | --------------------------------------------- | ---------------------------- |
   | Pod 스케줄링 실패 원인 확인 | `kubectl describe pod <pod>`                  | CPU / Memory 부족 여부 확인  |
   | 클러스터 이벤트 확인        | `kubectl get events --sort-by=.lastTimestamp` | FailedScheduling 이벤트 확인 |

1. **노드 자원 상태 확인**
   - 노드 자원이 실제로 포화 상태인지 확인한다.
   - 이를 통해 **일시적 트래픽 증가인지, 구조적인 자원 부족인지** 판단할 수 있다.

   | 확인 목적                     | 명령어                         |
   | ----------------------------- | ------------------------------ |
   | 노드 CPU / Memory 사용률 확인 | `kubectl top nodes`            |
   | Pod 자원 사용량 확인          | `kubectl top pods -A`          |
   | 노드 allocatable 자원 확인    | `kubectl describe node <node>` |
   | HPA 동작 상태 확인            | `kubectl get hpa`              |

1. **운영 대응 전략**

- 단기 대응
  - 일시적인 트래픽 증가로 인해 Pod Pending이 발생한 경우 다음 방식으로 대응할 수 있다.
    - Backend / AI **HPA 최대 Replica 수 조정**
    - 우선순위가 낮은 워크로드 Replica 감소
    - 요청 대비 `requests` 값 재조정
  - 이를 통해 핵심 서비스의 가용 Replica를 우선 확보한다.
- 장기 대응 (Node 확장)
  - 구조적인 자원 부족이 발생한 경우 Worker Node 수를 확장한다.
  - 본 프로젝트에서는 **Cluster Autoscaler + AWS Auto Scaling Group**을 통해 노드 자동 확장을 지원하도록 설계하였다.
  - Cluster Autoscaler 동작 흐름은 다음과 같다.
    ```
    트래픽 증가
    → HPA가 Pod 수 증가
    → 일부 Pod Pending 발생
    → Cluster Autoscaler가 Pending Pod 감지
    → AWS Auto Scaling Group에 Node 확장 요청
    → 새로운 Worker Node 생성
    → Kubernetes Scheduler가 Pending Pod 재배치
    → 서비스 Replica 정상 확보
    ```
  - Cluster Autoscaler는 `kube-system` 네임스페이스에서 Pod 형태로 실행되며 Worker Node의 Auto Scaling Group과 연동되어 동작한다.

# 5. 설정 관리 전략

## 5.1 환경 변수 관리

Kubernetes 환경에서는 애플리케이션 이미지와 실행 설정을 분리하여 관리하는 것이 중요하다. 본 프로젝트에서는 환경 변수 관리를 위해 **ConfigMap**과 **Secret**을 구분하여 사용한다.

### 5.1.1 ConfigMap과 Secret 구분

Kubernetes의 ConfigMap은 **민감하지 않은 일반 설정값**을 저장하는 리소스이며, Secret은 **비밀번호, 토큰, API Key와 같은 민감 정보**를 저장하는 리소스이다.

본 프로젝트에서는 설정값의 성격에 따라 다음과 같이 구분하여 관리한다.

| 구분      | 저장 대상   | 예시                                                             |
| --------- | ----------- | ---------------------------------------------------------------- |
| ConfigMap | 일반 설정값 | Spring Profile, 서비스 포트, Redis / RabbitMQ Host, 로그 레벨 등 |
| Secret    | 민감 정보   | DB 계정 정보, JWT Secret, Gemini / RunPod API Key 등             |

이를 통해 애플리케이션 설정과 민감 정보를 분리하고, 배포 시 필요한 환경 변수를 보다 명확하게 관리하도록 설계하였다.

### 5.1.2 Secret 관리 : SSM Parameter Store + External Secrets Operator(ESO)

Kubernetes 환경에서는 데이터베이스 계정, API Key, JWT Secret 등 **민감한 정보를 안전하게 관리하는 체계**가 필요하다.

본 프로젝트에서는 Kubernetes 환경의 Secret 관리 방식을 검토한 결과 **AWS Systems Manager Parameter Store와 External Secrets Operator(ESO)를 연계하는 방식**을 선택하였다.

### 1) Secret 관리 방식 후보 검토

Kubernetes 환경에서 Secret을 관리하기 위해 다음 세 가지 방식을 검토하였다.

| 구분     | Sealed Secrets                                                                           | SSM + 수동 주입 방식                                                                | ✅ SSM + External Secrets Operator                                      |
| -------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **개요** | Secret을 암호화하여 Git 저장소에 저장하고 Controller가 복호화하여 Kubernetes Secret 생성 | SSM Parameter Store에 저장된 값을 배포 과정에서 스크립트로 Kubernetes Secret에 주입 | SSM Parameter Store의 값을 ESO가 읽어 Kubernetes Secret으로 자동 동기화 |
| **장점** | GitOps 환경과의 통합이 용이                                                              | 구현이 단순하고 기존 방식 유지 가능                                                 | 기존 AWS Secret 관리 체계 유지, Kubernetes와 자연스럽게 연동            |
| **한계** | Secret 원본이 Git에 존재하며 기존 AWS Secret 관리 체계와 분리됨                          | GitOps 환경에서 재현성이 낮고 배포 과정에 수동 단계가 필요                          | 초기 설정이 다소 필요                                                   |

### 2) SSM + ESO 선택 이유

본 프로젝트는 AWS 기반 인프라 환경에서 기존 V2에서도 **SSM Parameter Store를 통해 Secret을 관리**하고 있었다.

따라서 V3 Kubernetes 환경에서도 **Secret 원본을 AWS에서 일관되게 관리하는 구조**가 필요했다.

또한 본 클러스터는 **kubeadm 기반 Kubernetes와 ArgoCD 기반 GitOps 배포 구조**를 사용하고 있으므로 다음 기준을 고려하였다.

- Secret 원본을 **Git 저장소에 직접 저장하지 않을 것**
- 기존 **AWS 기반 Secret 관리 체계 유지**
- Kubernetes 환경에서 **자동화된 Secret 동기화 가능**
- 애플리케이션 구조 변경 없이 **환경 변수 방식 유지**

External Secrets Operator는 SSM에 저장된 값을 읽어 **Kubernetes Secret으로 자동 동기화**하므로 위 요구사항을 모두 충족한다.

### 3) 적용 구조

본 프로젝트의 Secret 관리 구조는 다음과 같다.

```
AWS SSM Parameter Store
        │
        ▼
External Secrets Operator
        │
        ▼
Kubernetes Secret
        │
        ▼
Deployment → Pod 환경 변수 주입
```

이를 통해 **Secret 원본은 AWS에서 관리하고, Kubernetes 내부에서는 표준 Secret 리소스로 사용**하는 구조를 구성하였다.

### 4) Secret 관리 컴포넌트 분리를 위한 네임스페이스 구성

Secret 동기화 및 GitOps 운영 컴포넌트를 명확하게 분리하기 위해 Kubernetes 클러스터에 **추가 네임스페이스를 구성하였다.**

| Namespace          | 구성 요소                                   | 역할                                           |
| ------------------ | ------------------------------------------- | ---------------------------------------------- |
| `external-secrets` | External Secrets Operator, AWS 접근 Secret  | SSM Parameter Store와 Kubernetes Secret 동기화 |
| `argocd`           | ArgoCD                                      | GitOps 기반 애플리케이션 배포 관리             |
| `mine-app`         | Backend, AI, Service 등 애플리케이션 리소스 | 실제 서비스 워크로드 실행                      |

External Secrets Operator는 `external-secrets` 네임스페이스에서 실행되며, AWS SSM Parameter Store에 접근하기 위한 **AWS Access Key Secret(`aws-secret`)** 또한 동일 네임스페이스에서 관리한다.

애플리케이션이 실행되는 `mine-app` 네임스페이스에는 다음 리소스가 배치된다.

- `SecretStore` : AWS SSM Parameter Store 연결 설정
- `ExternalSecret` : SSM 값을 Kubernetes Secret으로 동기화
- `Deployment` : 생성된 Secret을 환경 변수로 주입하여 애플리케이션 실행

이를 통해 **Secret 관리 컴포넌트와 애플리케이션 워크로드를 분리하여 운영 안정성과 관리성을 확보하였다.**

# 6. 향후 확장 방향

현재 V3 인프라는 kubeadm 기반 Kubernetes 클러스터를 직접 구성하여 운영하는 구조로 설계하였다. 이는 Kubernetes의 동작 원리를 이해하고 서비스에 맞는 클러스터 구조를 직접 설계하기 위한 목적을 가진다.

향후 서비스 규모가 확대되고 운영 환경이 안정화될 경우, 다음과 같은 방향으로 인프라 확장을 고려할 수 있다.

### 6.1 관리형 Kubernetes(EKS) 전환

현재는 kubeadm 기반으로 Control Plane과 Worker Node를 직접 관리하는 구조이지만, 서비스 규모가 증가하고 운영 부담이 커질 경우 **Amazon EKS 기반 관리형 Kubernetes 환경으로 전환**을 고려할 수 있다.

이를 통해 다음과 같은 효과를 기대할 수 있다.

- Control Plane 관리 부담 감소
- Kubernetes 버전 관리 및 업그레이드 안정성 확보
- AWS 서비스와의 통합 운영 환경 강화

### 6.2 클러스터 확장 및 자원 운영 고도화

현재 클러스터는 초기 서비스 규모를 고려하여 제한된 Worker Node와 Pod 수를 기준으로 설계하였다.

향후 사용자 수 증가 및 AI 처리량 확대에 따라 다음과 같은 확장이 가능하다.

- Worker Node 수 확장
- 인스턴스 스펙 상향을 통한 처리 성능 개선
- 서비스 특성에 따른 워크로드 분리 운영

이를 통해 서비스 부하 증가 상황에서도 안정적인 처리 성능을 유지할 수 있도록 한다.

### 6.3 배포 전략 고도화

현재 배포 전략은 Kubernetes 기본 Deployment의 **RollingUpdate 방식**을 사용하여 무중단 배포를 수행하도록 설계하였다.

향후 서비스 트래픽이 증가하고 배포 안정성이 더욱 중요해질 경우 다음과 같은 배포 전략 확장을 고려할 수 있다.

- Canary 배포
- Blue-Green 배포
- 트래픽 기반 점진적 배포(Progressive Delivery)

이를 통해 배포 과정에서 발생할 수 있는 서비스 영향도를 최소화하고 안정적인 운영 환경을 구축할 수 있다.

### 6.4 클러스터 자동 확장

현재는 HPA 기반 Pod 확장을 중심으로 자원을 관리하도록 설계하였다.

향후 트래픽 변동 폭이 커질 경우 **Cluster Autoscaler 기반 노드 자동 확장**을 도입하여 클러스터 전체 자원을 동적으로 확장하는 구조를 고려할 수 있다.

이를 통해 트래픽 증가 시 자동으로 노드와 Pod가 함께 확장되는 보다 유연한 인프라 운영이 가능하다.

### 6.5 Secret 관리 구조 고도화 (CSP 종속성 완화)

현재는 AWS 기반 인프라 환경에 맞춰 SSM Parameter Store + External Secrets Operator(ESO)를 활용하여 Secret을 관리하고 있다.

이 방식은 기존 AWS 인프라와의 통합 및 운영 단순성 측면에서 효율적이지만, Secret 원본 저장소가 AWS SSM에 위치하므로 AWS 서비스에 대한 종속성이 존재한다.

향후 멀티 클라우드 또는 온프레미스 환경까지 고려해야 하는 경우에는, 특정 CSP에 종속되지 않는 **중앙 Secret 관리 체계**로의 확장을 검토할 수 있다.

예를 들어 **HashiCorp Vault**와 같은 별도 Secret 관리 시스템을 도입하면, Secret 저장소를 특정 CSP 서비스로부터 분리하여 보다 독립적인 운영 구조를 구성할 수 있다.

이와 같은 구조로 확장할 경우 다음과 같은 고도화가 가능하다.

- 특정 CSP에 종속되지 않는 Vendor-neutral한 Secret 관리 체계 구축
- Kubernetes 인증 기반의 동적 Secret 발급 적용
- Secret Rotation 자동화 및 접근 제어 정책 세분화
- 멀티 클라우드 및 온프레미스 환경에서도 일관된 Secret 운영 방식 유지

이를 통해 현재의 운영 효율성을 유지하면서도, 향후 인프라 환경 변화에 유연하게 대응할 수 있는 Secret 관리 구조로 발전시킬 수 있다.
