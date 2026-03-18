
## 1.1 목적

이번 작업은 kubeadm 기반으로 AWS 상에 Kubernetes HA 클러스터를 구성하고, Ingress/ALB/도메인/HTTPS 까지 포함해 실제 서비스 트래픽을 받을 수 있는 운영 형태로 완성하는 것을 목표로 진행했다.
구성 범위는 Control Plane 3대 + Worker 다수, CNI/핵심 컴포넌트, Traefik 기반 Ingress, Route53 도메인 연동, 앱 배포(frontend/backend/ai), 운영 검증까지다.

## 1.2 목차

1. 개요
2. 사전 준비 및 노드/AMI 베이스 정리
3. 인프라 프로비저닝 (Master/Worker/VPC/Subnet/SG)
4. HA Control Plane 구성 (Internal NLB + kubeadm init/join)
5. 클러스터 핵심 컴포넌트 구성 (Calico, CoreDNS, kube-proxy)
6. Worker 조인 및 클러스터 상태 안정화
7. 애플리케이션 배포 및 서비스 라우팅 구성
8. 도메인/인증서/HTTPS 구성 (Route53 + ACM + ALB 443)
9. 환경변수/시크릿 운영 체계 정리 (Parameter Store -> K8s Secret)
10. 최종 검증 및 운영 전환 준비 완료

## 1.3 클러스터 아키텍쳐
<img width="1672" height="500" alt="image" src="https://github.com/user-attachments/assets/c8d26cd9-5520-4a00-85bc-b1f903bd093e" />

## 1.4 인프라 아키텍쳐


<img width="1572" height="1000" alt="image" src="https://github.com/user-attachments/assets/2f8fb3d1-217d-41ab-8cee-079295d3a02c" />




# 2. 사전 준비 및 노드/AMI 베이스 정리

## 2.1 필요성

쿠버네티스 노드를 빠르고 안전하게 늘리려면, 매번 처음부터 설치하지 않고 “검증된 베이스 AMI”로 찍어내는 방식이 가장 효율적이다.
특히 HA 환경에서는 master/worker를 동일한 기준 상태로 맞춰야 join 실패, 설정 불일치, 런타임 충돌을 줄일 수 있다.

## 2.2 방법

1. 기준 서버 1대를 준비한다.
2. 이 서버를 “쿠버네티스 도구는 설치됨 + 클러스터 미조인 상태”로 만든다.
3. 이전 init/join 흔적이 있으면 정리한다.
4. 필수 기본 설정만 유지한다.
    - `swap 비활성화`
    - `kernel module / sysctl 적용`
    - `containerd 정상 실행`
    - `kubelet enable 유지`
5. containerd와 kubelet의 cgroup 설정을 맞춘다.
6. kubeadm/kubelet/kubectl 버전을 통일한다.
7. 로그/캐시/임시파일을 정리해 AMI를 경량화한다.
8. 최종 점검 후 이 상태를 베이스 AMI로 생성한다.

### 

# 3. 인프라 프로비저닝 (Master/Worker/VPC/Subnet/SG)

## 3.1 필요성

먼저 용어부터 정리하면, 프로비저닝은
서버, 네트워크, 보안 설정 같은 인프라를 미리 만들어 두는 작업이다.

쿠버네티스에서는 보통 아래를 준비하는 단계가 프로비저닝이다.

- VPC 준비
- Subnet(public/private) 구성
- Security Group 포트 정책 구성
- Master/Worker EC2 생성 및 분산 배치

이 단계가 제대로 되어 있어야 이후 kubeadm init/join, Ingress, 서비스 배포가 안정적으로 진행된다.

## 3.2 방법

1. VPC와 private subnet 구조를 확정한다.
2. master 3대를 private subnet에 AZ 분산 배치한다.
3. worker 노드도 같은 방식으로 분산 배치한다.
4. Kubernetes 통신에 필요한 보안그룹 정책을 반영한다.
5. 인스턴스 태그(Name/Role) 기준으로 운영 식별 체계를 맞춘다.
6. SSM 접속 가능 상태를 확인해 원격 운영 기반을 만든다.

## 3.3 현재 진행 상황

- VPC mine_mvp1_vpc 기준으로 작업 진행 완료
- private subnet(2개 AZ) 기준으로 노드 분산 배치 완료
- `mine-k8s-sg (sg-07a2d55ded65cca83) 적용 완료`
    - `인바운드 규칙`
- Master 3대 생성 완료
    - mvp3-k8s-master-1
    - mvp3-k8s-master-2
    - mvp3-k8s-master-3
- Worker 노드도 생성 및 클러스터 조인 완료 (현재 Ready 상태)
- 즉, 인프라 프로비저닝 단계는 완료되었고, 이후 단계(Control Plane 구성/Ingress/도메인 연동)까지
진행된 상태다.

# 4. HA Control Plane 구성 (kubeadm + Internal NLB)

<aside>
🔥

 **HA (High Availability)**: 하나가 죽어도 다른 노드가 계속 서비스 유지

</aside>

## 4.1 필요성

Master 1대만 쓰면 해당 노드 장애 시 클러스터 제어 기능이 멈춘다.
그래서 kubeadm 기반 HA 구성에서는 master 3대와 공통 endpoint(Internal NLB)를 사용해 control plane
가용성을 확보한다.

## 4.2 방법

1. `kube-apiserver 앞단에 Internal NLB를 둔다.`
2. NLB 6443 트래픽을 master 노드들로 전달한다.
3. master1에서 kubeadm init --control-plane-endpoint=<NLB_DNS>:6443로 초기화한다.
4. master2, master3을 kubeadm join --control-plane으로 합류시킨다.
5. 세 master가 모두 Ready인지, etcd 3멤버가 정상인지 확인한다.

## 4.3 현재 진행 상황

- Internal NLB 생성 및 control-plane endpoint로 적용 완료
- 초기에 NLB health check가 실패했으나, 이는 apiserver 미기동 상태에서 발생한 정상 현상이었음
- master1 init 완료 후 apiserver가 올라오면서 health 정상 전환
- master2/master3 join 과정에서 kubelet config 누락 이슈를 진단/정리 후 재조인 완료
- 현재 master 3대 모두 control-plane으로 정상 합류됨
- stacked etcd 3멤버 정상 상태 확인 완료

# 5. CNI 및 클러스터 핵심 컴포넌트 안정화

## 5.1 필요성

Control Plane만 구성된 상태에서는 **Pod 네트워크가 완전히 구성되지 않기 때문에 실제 워크로드를 정상적으로 운영할 수 없습니다.**

클러스터가 정상적으로 동작하기 위해서는 다음 네트워크 컴포넌트가 안정적으로 동작해야 합니다.

- Calico 기반 **CNI 네트워크 구성**
- kube-proxy 기반 **Service 트래픽 라우팅**
- CoreDNS 기반 **클러스터 내부 DNS 서비스**

따라서 Pod 간 통신, Service 라우팅, DNS 해석이 정상적으로 동작하는지 확인하여 **클러스터 네트워크 계층의 안정성을 확보하는 과정이 필요합니다.**

---

# 5.2 적용 방법

클러스터 네트워크 계층 안정화를 위해 다음 작업을 수행했습니다.

1. **CNI 설치**
    - Calico 기반 CNI 네트워크 플러그인 설치
2. **Service 라우팅 방식 설정**
    - `kube-proxy 모드를 iptables 방식으로 운영`
3. **네트워크 CIDR 검증**
    - Pod CIDR 대역 확인
    - 노드 간 라우팅 정상 여부 확인
4. **핵심 시스템 컴포넌트 상태 점검**
    - CoreDNS
    - kube-proxy
    - calico-node
5. **클러스터 네트워크 동작 검증**
    - 노드 간 Pod 통신 확인
    - Service DNS 해석 정상 여부 확인

---

# 5.3 현재 진행 상태

현재 클러스터 네트워크 계층은 다음과 같이 정상 동작하고 있습니다.

- Calico CNI 설치 및 정상 동작 확인 완료
- kube-proxy (iptables 모드) 정상 동작 확인 완료
- CoreDNS 정상 동작 확인 완료
- Master 3대 / Worker 4대 **모든 노드 Ready 상태**
- 클러스터 내부 네트워크 계층 정상 동작 확인

---

# 5.4 네트워크 구성 요약

| 구분 | 구성 | 상태 |
| --- | --- | --- |
| CNI | Calico | 정상 동작 |
| kube-proxy 모드 | iptables | 정상 적용 |
| Pod 네트워크 대역 | 192.168.0.0/16 | kubeadm init 시 반영 완료 |
| Service 네트워크 대역 |   - Service CIDR: Service(ClusterIP) 전용 대역 (보통 기본값 10.96.0.0/12) | 정상 동작 |
| DNS | CoreDNS | 정상 동작 |
| Node 간 Pod 통신 | Calico 라우팅 기반 | 정상 |
| 외부 트래픽 진입 경로 | ALB → Worker NodePort → Traefik → Service | 정상 |
| Control Plane 접근 경로 | Internal NLB:6443 → kube-apiserver | 정상 |

---

# 5.5 트래픽 흐름 (운영 관점)

### Kubernetes 제어 요청

```
kubectl / kubelet
        ↓
Internal NLB : 6443
        ↓
kube-apiserver (master nodes)
```

---

### 사용자 HTTP / HTTPS 요청

```
Client
   ↓
Route53
   ↓
ALB
   ↓
Worker NodePort
   ↓
Traefik Ingress
   ↓
Kubernetes Service
   ↓
Pod
```

---

### 클러스터 내부 서비스 호출

```
Pod
  ↓
Service (ClusterIP)
  ↓
Pod
```

---

### DNS 질의

```
Pod
  ↓
CoreDNS
  ↓
Upstream DNS
```

# 6. Ingress Controller(Traefik) 및 L7 진입 경로 구성

## 6.1 필요성

클러스터 내부 Service만으로는 외부 사용자가 접근할 수 없다.
운영 트래픽을 받기 위해서는 Ingress Controller와 외부 Load Balancer(ALB)를 연결한 L7 진입 구
조가 필요하다.

## 6.2 방법

1. Traefik Ingress Controller를 배포한다.
2. Traefik Service를 NodePort(HTTP/HTTPS)로 노출한다.
3. ALB가 Worker NodePort로 전달하도록 Target Group/Listener를 구성한다.
4. Ingress 리소스로 경로 기반 라우팅(/, /server, /ai, /ws)을 정의한다.
5. 필요 시 prefix strip 미들웨어를 적용해 백엔드 기대 경로와 맞춘다.

## 6.3 현재 진행 상황

- Traefik Ingress Controller 설치 완료
- Traefik NodePort 구성 완료
    - HTTP: 30080
    - HTTPS: 30443
- ALB -> Worker NodePort -> Traefik -> Service 경로 정상 확인 완료
- mine-app namespace 기준 Ingress 라우팅 적용 완료
- /server, /ai 경로는 prefix 처리 정책 반영 완료
- 현재 Ingress 계층 자체는 정상 동작 상태

## 6.4 라우팅 기준(운영)

| 외부 경로 | 내부 대상 | 비고 |
| --- | --- | --- |
| / | frontend service | 기본 프론트 경로 |
| /server/* | backend service | prefix 처리 후 전달 |
| /ai/* | ai service | prefix 처리 후 전달 |
| /ws/* | backend service | 웹소켓/실시간 경로 |

## 6.5 주의사항

Ingress/ALB가 정상이어도, 뒤쪽 앱 컨테이너가 테스트 이미지(busybox)면 실제 API는 동작하지 않
는다.
즉, “경로 계층 정상”과 “애플리케이션 기능 정상”은 별도로 확인해야 한다.

# 7. 도메인(Route53) 및 HTTPS(ACM/ALB) 전환

## 7.1 필요성

운영 서비스는 ALB DNS 직접 노출 대신, 고정된 도메인과 HTTPS를 기준으로 제공해야 한다.
그래야 배포 교체 시에도 사용자 접점(URL/인증서)을 유지할 수 있다.

## 7.2 방법

1. Route53에서 운영 도메인 현재 대상(ALB)을 먼저 확인한다.
2. 신규 ALB 준비 후 target health를 확인한다.
3. ACM 인증서가 연결된 443 listener를 ALB에 구성한다.
4. 도메인 레코드(CNAME/ALIAS)를 신규 ALB로 전환한다.
5. DNS 전파 후 HTTP/HTTPS 응답을 확인한다.

## 7.3 현재 진행 상황

- 신규 ALB(mine-mvp3-traefik-alb) 준비 완료
- Route53 [[prod.imymemine.kr](http://prod.imymemine.kr/)](http://prod.imymemine.kr/) 레코드를 신규 ALB로 전환 완료
- k8s.imymemine.kr도 신규 ALB 경로로 사용 중
- ACM 인증서 연결된 ALB 443 리스너 구성 완료
- https://k8s.imymemine.kr/login 응답 정상(200) 확인
- 도메인/HTTPS 전환 계층은 현재 정상 상태

## 7.4 운영 체크 포인트

| 항목 | 확인 내용 |
| --- | --- |
| DNS 대상 | 도메인이 의도한 ALB DNS를 가리키는지 |
| ALB 리스너 | 80/443 리스너 및 규칙 정상 여부 |
| 인증서 | ACM 인증서 상태 Issued, 도메인 매칭 여부 |
| Target Health | Worker 대상이 healthy인지 |
| 최종 응답 | 도메인 기준 HTTP/HTTPS 응답 코드와 리다이렉트 흐름 |

## 7.5 주의사항

도메인/인증서가 정상이어도 앱 환경변수가 이전 도메인을 바라보면 의도치 않은 리다이렉트가 발
생할 수 있다.
운영 전환 시에는 DNS/ALB뿐 아니라 프론트/백엔드 도메인 환경변수까지 함께 맞춰야 한다.

# 8. 애플리케이션 배포 상태 점검 및 운영 이미지 전환

## 8.1 필요성

클러스터/Ingress/도메인이 정상이어도, 실제 앱 컨테이너가 테스트 이미지면 서비스 기능은 동작
하지 않는다.
따라서 운영 전환 전에는 반드시 frontend/backend/ai를 실제 운영 이미지로 교체해야 한다.

## 8.2 방법

1. mine-app namespace의 Deployment 이미지 상태를 먼저 확인한다.
2. 테스트 이미지(busybox 등)면 운영 이미지(ECR)로 교체한다.
3. rollout 상태를 확인해 새 Pod가 정상 기동되는지 검증한다.
4. Ingress 경로 기준으로 실제 기능 응답을 점검한다.
5. 문제 발생 시 Ingress가 아니라 앱 레벨(코드/환경변수/외부연결)부터 분리 진단한다.

## 8.3 현재 진행 상황

- 초기 확인 시 frontend/backend/ai가 테스트 이미지 기반으로 올라와 있었음
- 이후 운영 이미지 기준으로 전환 작업 진행
- frontend는 k8s-latest 기준 반영 및 롤아웃 완료
- backend/ai도 운영 이미지 기반으로 교체 진행
- 현재 인프라/Ingress는 정상이며, 남은 이슈는 앱 로직/환경변수 정합성 중심으로 관리 중

## 8.4 운영 전환 판단 기준

| 항목 | 기준 |
| --- | --- |
| 이미지 | frontend/backend/ai 모두 운영 태그 사용 |
| 롤아웃 | Deployment rollout 성공, CrashLoop 없음 |
| 경로 응답 | /, /server, /ai, /ws가 의도한 앱 응답 반환 |
| 인증 흐름 | 로그인/토큰 갱신/보호 API 호출 정상 |
| 외부 연동 | RDS/Redis/RabbitMQ/AI 서버 연결 정상 |

## 8.5 주의사항

“ALB/Ingress는 정상인데 API가 실패”하는 경우 대부분 원인은 앱 이미지/환경변수/외부 의존성이
다.
즉, 네트워크 계층 성공과 애플리케이션 기능 성공은 별도로 검증해야 한다.

# 9. 파라미터 스토어 기반 환경변수/시크릿 운영 정리

## 9.1 필요성

운영 환경에서는 민감정보(DB, Redis, MQ 비밀번호 등)를 이미지에 포함하면 안 된다.
SSM Parameter Store를 기준 소스로 두고, Kubernetes Secret으로 동기화해 배포에 주입하는 방식
이 안전하고 관리가 쉽다.

## 9.2 방법

1. 환경변수를 COMMON(공통)과 PROD/K8S(환경별)로 분리 관리한다.
2. 앱(frontend/backend/ai)별 필요한 키만 명확히 정의한다.
3. SSM 값을 읽어 Kubernetes Secret으로 동기화한다.
4. Secret 변경 후 Deployment를 재시작해 반영한다.
5. Pod 내부 환경변수와 실제 동작(로그인/API/연동)을 함께 검증한다.

## 9.3 현재 진행 상황

- `FE K8S 파라미터 경로(/MINE/MVP1/FE/ENV/K8S/*) 생성/정리 완료`
- BE는 요청 기준으로 PROD의 특정 키만 K8S로 분리 반영 완료
(COMMON은 유지, 불필요 확장 복사는 제거)
- 백엔드 Secret 재동기화 및 재시작 완료
- CORS_ALLOWED_ORIGINS 변경분도 재반영 완료
- 현재 Secret 반영 파이프라인(SSM -> K8s Secret -> rollout) 기준 동작 중

## 9.4 운영 원칙

| 구분 | 원칙 |
| --- | --- |
| 소스 오브 트루스 | AWS SSM Parameter Store |
| 공통값 | /COMMON 경로에서 관리 |
| 환경분리 | /PROD, /K8S 등으로 분리 |
| 배포 반영 | Secret 갱신 후 롤아웃 재시작 |
| 보안 | 민감값은 코드/이미지/Git에 저장 금지 |

## 9.5 주의사항

환경변수 키가 맞아도 값(도메인, redirect URI, CORS origin)이 운영 경로와 다르면 인증/리다이
렉트 오류가 발생한다.
따라서 “키 존재 여부”보다 “실제 운영 도메인 기준 값 정합성”을 우선 확인해야 한다.

# 10. 서비스 검증 및 운영 전환 결과

## 10.1 필요성

구성이 끝났다고 바로 운영 전환하면 위험하다.
실제 사용자 요청 경로(도메인, API, 인증, 실시간 연결) 기준으로 끝단까지 검증해야 안전하게 전
환할 수 있다.

## 10.2 방법

1. 내부 경로부터 확인한다.
    - NodePort -> Ingress -> Service -> Pod
2. 외부 경로를 확인한다.
    - ALB DNS -> 도메인(Route53) -> HTTPS 응답
3. 인증/실시간 기능을 확인한다.
    - 로그인, 토큰, ws/xhr_send 등
4. 실패 시 계층을 분리한다.
    - 네트워크 문제인지, 앱 문제인지 구분

## 10.3 현재 진행 상황 요약

- 클러스터 계층: 정상
    - HA control plane, worker, etcd, Calico, CoreDNS, kube-proxy 정상
- 트래픽 계층: 정상
    - ALB -> NodePort -> Traefik -> Service 경로 정상
- 도메인/HTTPS: 정상
    - [[prod.imymemine.kr](http://prod.imymemine.kr/)](http://prod.imymemine.kr/), [[k8s.imymemine.kr](http://k8s.imymemine.kr/)](http://k8s.imymemine.kr/) 신규 ALB 연동 및 TLS 적용
- 애플리케이션 계층: 대부분 반영 완료, 일부 기능성 검증 이슈 해결 진행 병행
    - 원인 대부분은 경로/환경변수/외부 의존성 정합성 문제였고 인프라 문제는 아님

## 10.4 최종 상태 표시

| 계층 | 상태 | 비고 |
| --- | --- | --- |
| Control Plane HA | 완료 | master 3대 정상 |
| Worker Join | 완료 | worker 4대 Ready |
| CNI/CoreDNS/kube-proxy | 완료 | 네트워크 정상 |
| Ingress(Traefik) | 완료 | 경로 라우팅 동작 |
| ALB/Route53/HTTPS | 완료 | 운영 도메인 응답 |
| 앱 이미지 전환 | 진행 완료(주요) | 기능 검증 지속 |
| Secret/Env 동기화 | 완료 | SSM 기반 반영 |

## 10.5 운영 전환 판정

현재 기준으로 인프라/클러스터/도메인 전환은 운영 가능 상태다.
남은 리스크는 인프라가 아니라 앱 기능 단위(인증/특정 API/실시간 처리) 검증 마무리 영역이다.