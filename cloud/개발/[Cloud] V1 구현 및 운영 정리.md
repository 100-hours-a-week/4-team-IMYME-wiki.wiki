# 📘 V1 구현 및 운영 정리 (설계 대비 변경사항 포함)

### 📌 설계 문서 참조 (1~3단계)

- [설계 1단계: Big Bang 배포](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90CL%5D-%EC%84%A4%EA%B3%84-1%EB%8B%A8%EA%B3%84-:-Big-Bang-%EB%B0%B0%ED%8F%AC)
- [설계 2단계: CI(지속적 통합) 파이프라인 구축](<https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90CL%5D-%EC%84%A4%EA%B3%84-2%EB%8B%A8%EA%B3%84-:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95>)
- [설계 3단계: CD(지속적 배포) 파이프라인 구축](<https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90CL%5D-%EC%84%A4%EA%B3%84-3%EB%8B%A8%EA%B3%84-:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95>)

# 1. 문서 작성 배경 및 범위

## 1.1 작성 목적

- 설계 단계 이후 구현 과정에서 발생한 변경 사항을 추적
- 팀원 간 현재 시스템 상태에 대한 공통 이해 확보

## 1.2 적용 범위

- V1 배포 단계
  - 1단계: 수동 Big Bang 배포
  - 2단계: CI 도입
  - 3단계: CD 도입
- 인프라 / CI·CD / 보안 / 운영 설정 전반

## 1.3 아키텍처

> [기존 설계 문서](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90CL%5D-%EC%84%A4%EA%B3%84-1%EB%8B%A8%EA%B3%84-:-Big-Bang-%EB%B0%B0%ED%8F%AC)와 동일한 아키텍처

<img width="491" height="398" alt="Image" src="https://github.com/user-attachments/assets/ff6041d8-8330-47a2-bde8-94db20d2e992" />

# 2. 설계 대비 변경·보완 사항

# 2. 설계 대비 변경·보완 사항

### 2.1 인스턴스 변경

#### 가. 변경 내용

- 기존: c7i-flex.large
- 변경: t4g.medium

#### 나. 운영 기간

- 1/19 ~ 2/27 (총 40일)
- MVP2 배포 예정일 2/28일
- MVP1 개발 서버가 실서비스 서버로 전환되어 MVP2 배포 전까지 운영 예정

#### 다. 비용 산정 (환율 $1 = ₩1,446.36 기준 및 메모리 4G 기준)

> [메모리 4G 비교 표 참고](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BS2%E2%80%90CL%5D-%EC%84%A4%EA%B3%84-1%EB%8B%A8%EA%B3%84-:-Big-Bang-%EB%B0%B0%ED%8F%AC#42-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%B9%84%EA%B5%90--aws-c7i-flexlarge)

##### c7i-flex.large

- 시간당 $0.09576 (₩138.50)
- 40일 비용: 40 x 24 x ₩138.50 = ₩132,960
- 크레딧 $50 (₩72,317) 적용 후: ₩60,643 부담

##### t4g.medium

- 시간당 $0.0416 (₩60.17)
- 40일 비용: 40 x 24 x ₩60.17 = ₩57,763
- 프리티어 미적용으로 크레딧 사용 불가, 전액 부담

#### 라. 비용 비교

| 인스턴스       | 총 비용  | 크레딧  | 실제 부담 |
| -------------- | -------- | ------- | --------- |
| c7i-flex.large | ₩132,960 | ₩72,317 | ₩60,643   |
| t4g.medium     | ₩57,763  | 없음    | ₩57,763   |

#### 마. 결론

t4g.medium이 크레딧 적용이 안 되지만, 실제 부담액이 약 5.8만원 수준으로 c7i-flex.large 대비 약 3천원 절감됨.

## 2.2 인프라 구성의 코드화(Terraform) 적용

### 2.2.1 수작업 구성 → IaC 전환 전략

- V1 초기 단계에서는 인프라에 대한 이해를 높이고, 구성 요소 간 관계를 빠르게 파악하기 위해 AWS 콘솔 기반의 수작업 구성을 먼저 진행했다.

- 이후 인프라 구조가 어느 정도 안정화되었다고 판단한 시점에,
  해당 구성을 **Terraform으로 코드화(IaC)** 하여 재현 가능한 형태로 전환했다.

- 이러한 접근은 다음을 전제로 한 전략적 선택이다.

  - 초기에는 속도와 이해도를 우선하여 수작업 구성
  - 구조가 명확해진 이후 IaC로 전환하여 관리·확장성 확보
  - 이후 테스트 서버, 스테이징 서버 구성 시 동일한 Terraform 코드를 재사용하여 빠르게 환경 생성 가능

- 즉, Terraform은 처음부터 모든 것을 자동화하기 위한 도구라기보다는,
  **검증된 수동 구성을 기반으로 안정성을 확보한 뒤 적용한 관리 수단**으로 사용하고 있다.

### 2.2.2 현재 적용 범위 (V1 기준)

- 현재 Terraform은 V1의 단순한 Big-Bang 배포 구조를 그대로 코드로 옮기는 수준으로 적용되어 있다.
- 관리 대상 리소스
  - VPC
  - Internet Gateway
  - Subnet
  - Route Table
  - Security Group
  - EC2 Instance

### 2.2.3 Terraform State 관리 전략

- Terraform state는 현재 인프라의 실제 상태를 기록하는 핵심 정보로, 로컬에 저장할 경우 사용자별 상태 불일치 및 협업 시 충돌 위험이 존재한다.
- 이를 방지하기 위해 Terraform 공식 문서와 실무 사례에서는 보통 다음 조합을 권장한다.

**Best Practice : S3 + DynamoDB**

- **S3**: Terraform state 파일을 중앙에서 안전하게 저장하기 위한 저장소
- **DynamoDB**: state 변경 시 동시 실행을 방지하기 위한 상태 잠금(State Locking) 용도

**결정 : AWS S3**

- 인프라가 이미 AWS 환경에서 운영되고 있어 별도의 외부 저장소를 추가할 필요가 없었고
- 팀 내에서 S3 사용 경험이 있어 학습 비용 없이 바로 적용할 수 있었으며
- 현재 인프라를 관리하는 인원이 많지 않아 <br>
  동시에 Terraform을 실행할 가능성이 낮다고 판단했기 때문입니다.

불필요한 구성 요소를 처음부터 추가하기보다는,
**운영 복잡도를 최소화하면서 필요한 수준의 안정성만 확보하는 방향**을 선택했다.

향후 인프라 규모가 커지거나,
Terraform을 동시에 사용하는 인원이 늘어날 경우에는
**DynamoDB를 통한 State Locking 도입을 검토할 예정**이다.

### 2.2.4 향후 확장 방향

서비스 성장에 따라 Terraform 구성은 다음 방향으로 점진적 확장을 고려하고 있다.

- V2 단계

  - 애플리케이션 컨테이너화
  - 환경 분리 (dev / prod)
  - 다중 인스턴스 및 오토스케일링 구조 반영
  - ALB, RDS, Redis 등 관리 대상 리소스 확대
  - 무중단 배포 구조를 고려한 인프라 설계 반영

- V3 단계
  - 네트워크 구성 고도화
  - 보안 그룹 및 네트워크 정책 세분화
  - Terraform 모듈화 및 관리 범위 확대
  - DynamoDB 기반 Terraform State Locking 적용 검토

### 2.2.5 참고

Terraform 코드의 상세 구성, 실행 방법 등 실제 코드 기준의 내용은 [Cloud Repository](https://github.com/100-hours-a-week/4-team-IMYME-cloud)에 정리되어 있다.

본 문서에서는 인프라 구성의 의도와 적용 범위를 중심으로 설명하며, 구체적인 코드 구현은 [Cloud Repository](https://github.com/100-hours-a-week/4-team-IMYME-cloud)의 README 문서에서 확인 할 수 있다.

# 3. 보안 보완 및 설정 변경 사항

- V1 단계에서는 단일 EC2 인스턴스 기반 Big Bang 배포 구조를 사용하고 있으며,
  초기 설계 대비 실제 운영 과정에서 최소한의 비용과 리스크로 보안을 강화하는 방향으로 일부 설정을 보완·변경했다.

## 3.1 방화벽(UFW) 설정

### 3.1.1 방화벽 도입 배경

- 초기 서버 구성 단계에서는 **빠른 기능 구현과 배포 검증을 우선 목표**로 설정했다.
- 인프라 복잡도를 낮추기 위해 **AWS 보안그룹** 만으로 접근 제어했다.

  - 프론트엔드, 백엔드, AI 서버, DB 포트는 **개발 및 디버깅 편의성을 위해 임시적으로 0.0.0.0/0** 범위로 개방
  - 이를 통해 초기 기능 검증 및 서비스 통합 테스트를 신속하게 진행

- 서비스 배포 이후, 해당 구조가 **외부 공격 표면을 불필요하게 넓히는 방식임을 인지**했다.
- V1 배포 시점부터 운영 환경에 적합한 최소 보안 수준 확보를 목표로 OS 레벨 방화벽(UFW)을 도입하여 네트워크 접근 정책을 재정비했다.

- V1 단계에서는 다음 목표를 기준으로 방화벽을 도입했다.
  - 외부 공개 포트를 필수 포트(80, 443)로 최소화
  - 애플리케이션 내부 포트(3000, 8080, 8000, 5432)의 직접 접근 차단
  - AWS 보안그룹 설정 실수에 대비한 OS 레벨 2차 방어선 확보

### 3.1.2 최종 방화벽 적용 정책

1. 외부 공개 포트 정책

- 허용:

  - 80 / 443 : Nginx 웹 서버 (HTTP / HTTPS)
  - 22 (SSH) : AWS 보안그룹에서 개발자 개인 IP로 제한

- 차단:
  - 3000 (Frontend)
  - 8080 (Backend)
  - 8000 (AI/FastAPI)
  - 5432 (PostgreSQL)

2. 방화벽 계층 구조

- 1차 방어: AWS 보안그룹 <br>
  → 외부 트래픽의 IP 및 포트 필터링

- 2차 방어: UFW (서버 내부 방화벽) <br>
  → 보안그룹 설정 실수 시에도 서버 내부 접근 차

<img width="790" height="300" alt="Image" src="https://github.com/user-attachments/assets/550c39a4-30b4-4184-81a1-f9556887ef69" />

### 3.1.3 방화벽 적용 후 발생한 문제들

1. **로컬 개발 환경 ↔ 서버 DB 접근 이슈 및 대응**

- **발생현상**

  - 백엔드 개발자가 로컬에서 서버 PostgreSQL을 사용하여 개발 중인 상태였다.
  - DB 접속 시도 시:
    - 초기에는 아예 접속 불가
    - UFW에서 개발자 IP만 허용 후에는 접속은 되지만 매우 느림
    - 결국 Java 애플리케이션에서 DB 커넥션 불안정으로 타임아웃 발생

- **원인 분석**

  - AWS 보안그룹에서는 PostgreSQL(5432)을 개발자 IP만 허용
  - UFW에서 5432를 명시적으로 허용하지 않은 경우, 패킷이 서버 내부에서 차단됨
  - 일부 IP 허용 후에도 방화벽 경유로 인한 네트워크 지연으로 DB 커넥션 안정성 저하 발생

- **설계 대비 변경된 해결 방향**
  - 초기에는 개발자 IP를 UFW에 직접 허용하는 방식으로 대응하였으나, 이는 다음과 같은 한계를 가졌다.
    - IP 변경 시 반복 설정 필요
    - DB 포트가 외부에 노출되는 구조
    - 방화벽 경유로 인한 지연 발생
  - 이에 따라 V1 운영 기준에서는 아래 원칙으로 방향을 정리했다.
    - 개발 단계에서도 **DB 포트(5432)를 외부에 직접 개방하지 않음**
    - **SSH 터널링을 통한 DB 접근 방식 채택**
    ```
    ssh -L 5432:127.0.0.1:5432 ubuntu@<SERVER_IP>
    ```
    - 로컬에서는 localhost:5432로 DB 접근

2. **Swagger 문서 접근 방식 변경**

- **발생현상**

  - 방화벽 적용 전에는 Swagger 문서를 `http://<서버IP>:8080/swagger-ui/index.html` 형태로 직접 접근하고 있었으나, 8080 포트 차단 이후 Swagger 접근이 불가능해졌다.

- **원인 분석**

  - 방화벽 정책상 애플리케이션 포트(8080)는 외부 접근 차단이 정상
  - 기존 Swagger 접근 방식이 포트 직접 접근에 의존하고 있었다.

- **해결 방법**

  - Nginx를 통해 Swagger 요청을 백엔드로 프록시하도록 아래 설정 추가
  - 결과적으로 Swagger 접근을 도메인 기준으로 가능하게 수정했다.

  ```
  # nginx 설정 파일

  # 모든 API 목록, request/response 스펙이 들어있는 메인 JSON
  location ^~ /v3/api-docs/ {
      proxy_pass http://127.0.0.1:8080/v3/api-docs/;
  }

  location = /v3/api-docs {
      proxy_pass http://127.0.0.1:8080/v3/api-docs;
  }

  # Swagger UI 설정 파일
  location = /v3/api-docs/swagger-config {
      proxy_pass http://127.0.0.1:8080/v3/api-docs/   swagger-config;
  }
  ```

### 3.2 GitHub Actions 기반 배포 환경에서의 SSH 보안 강화

#### 3.2.1 문제점

- SSH 포트(22번)가 모든 IP에 열려있음에 따라 모든 사람이 접근을 시도할 수 있는 상태라 보안상 위험.
- 깃허브 액션에서 Runner IP와 팀원들의 IP만 할당 필요
- 깃허브 액션의 Runner IP가 매번 바뀌는 문제 발생

#### 3.2.2 개선 방향

- 동적으로 깃허브 액션 Runner IP를 인스턴스 보안 그룹에 추가하는 로직 방법 구현 필요

| 방법                        | 장점                             | 단점                       |
| --------------------------- | -------------------------------- | -------------------------- |
| AWS SSM Session Manager     | 가장 안전하고 AWS 권장 방식      | 초기 설정이 복잡           |
| 동적 IP 기반 보안 그룹 관리 | 기존 구조 유지, 빠르게 적용 가능 | IP 변경 시마다 처리 필요   |
| Self-hosted Runner          | SSH 자체가 필요 없음             | Runner 서버 별도 관리 필요 |
| CodeDeploy                  | AWS 네이티브 배포 서비스         | 소규모에선 과함            |

SSM이 제일 좋긴 한데, 당장 빠르게 적용하려면 동적 IP 관리가 현실적이라고 판단. 구현 방식은 아래와 같다.

1. IAM에서 보안 그룹 수정 권한만 부여

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupIngress"
      ],
      "Resource": "arn:aws:ec2:ap-northeast-2:<ACCOUNT_ID>:security-group/<SECURITY_GROUP_ID>"
    }
  ]
}
```

2. GitHub Actions 워크플로우에서 Runner IP 조회
3. 해당 IP를 보안 그룹에 임시로 추가
4. 배포 완료 후 IP 삭제

이렇게 하면 배포하는 순간에만 SSH 접근이 열림.

#### 3.2.3 결과

- SSH 22번 포트 접근 범위가 "전체 공개"에서 "GitHub Actions Runner IP만 허용"으로 변경
- 배포 자동화는 그대로 유지하면서 보안 강화

### 3.3 애플리케이션 Prefix 변경 및 Nginx 설정 수정

- 초기 설계 단계에서는 프론트엔드를 정적 파일 서빙 방식으로 운영할 것을 가정하고,
  Nginx의 초기 라우팅 설계는 다음과 같았다.

  ```
  / → Frontend (정적 파일)

  /api/ → Backend (Spring Boot)

  /ai/ → AI Server (FastAPI)
  ```

- **발생 배경**
  - V1 구현 단계에서 프론트엔드가 Next.js 기반 SSR(Server Side Rendering) 구조가 추가되면서, 정적 파일 서빙만으로는 프론트엔드 요청을 처리할 수 없게 되었다.
  - 이에 따라 아래와 같은 문제들이 발생했다.
    - 프론트엔드는 Next.js 서버(3000 포트) 를 통해 동작
    - Next.js 서버가 `/api/*` 요청을 자체적으로 처리하려고 시도
    - 기존 `/api` prefix가 프론트와 백엔드 간 충돌
- **설계 대비 변경 사항**

  - 위 문제를 해결하기 위해 애플리케이션 Prefix 구조를 재정의했다.

    - 프론트엔드(Next.js) :
      - `/` 및 `/api/*` 요청 처리
      - 클라이언트 사이드 API 호출은 Nginx를 통해 백엔드로 전달
    - 백엔드(Spring Boot) :
      - `/server/*` prefix로 이동
    - AI 서버(FastAPI) :
      - 기존 `/ai` 유지

  - **카카오 로그인 Redirect URI 이슈 대응**
    - **문제 상황** : Next.js가 Nginx Reverse Proxy 뒤에서 실행되며 Redirect URL을 내부 주소(localhost:3000) 기준으로 생성하는 문제가 발생했다.
    - **해결 방법** : MVP 단계에서는 Nginx의 `X-Forwarded-*` 헤더 및 `proxy_redirect` 설정으로 우회 해결했으며, 추후 애플리케이션 코드 레벨에서 동적으로 호스트를 감지하도록 개선할 예정이다.

- **변경된 Nginx 설정 파일 최종본**

  ```
  server {
      listen 80;
      listen [::]:80;

      server_name imymemine.kr www.imymemine.kr;

      location ^~ /.well-known/acme-challenge/ {
          root /var/www/certbot;
      }

      location / {
          return 301 https://$host$request_uri;
      }
  }

  server {
      listen 443 ssl;
      listen [::]:443 ssl;

      server_name imymemine.kr www.imymemine.kr;

      ssl_certificate     /etc/letsencrypt/live/imymemine.kr/ fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/imymemine.kr/ privkey.pem;

      include /etc/letsencrypt/options-ssl-nginx.conf;
      ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

      # 공통 프록시 헤더
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For    $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;

      # Next가 외부 origin 추론할 때 도움되는 헤더
      proxy_set_header X-Forwarded-Host $host;
      proxy_set_header X-Forwarded-Port $server_port;

      # Swagger(FastAPI)
      location = /openapi.json {
          proxy_pass http://127.0.0.1:8000/api/v1/openapi.json;
      }

      location = /api/v1/openapi.json {
          proxy_pass http://127.0.0.1:8000/api/v1/openapi.json;
      }

      # Swagger(Spring boot)
      # 모든 API 목록, request/response 스펙이 들어있는 메인 JSON
      location ^~ /v3/api-docs/ {
          proxy_pass http://127.0.0.1:8080/v3/api-docs/;
      }

      location = /v3/api-docs {
          proxy_pass http://127.0.0.1:8080/v3/api-docs;
      }

      # Swagger UI 설정 파일
      location = /v3/api-docs/swagger-config {
          proxy_pass http://127.0.0.1:8080/v3/api-docs/swagger-config;
      }

      # 프론트 서버(Next.js 서버)
      location ^~ /api/ {
          proxy_pass http://127.0.0.1:3000;  # prefix 미제거
          proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
          proxy_cache_bypass $http_upgrade;
      }

      # 백엔드 API (Spring Boot)
      location ^~ /server/  {
          proxy_pass http://127.0.0.1:8080/; # prefix 제거
      }

      # AI 서버 (FastAPI)
      location /ai/ {
          proxy_pass http://127.0.0.1:8000/; # prefix 제거
      }

      # 프론트 (Next.js)
      location / {
          proxy_pass http://127.0.0.1:3000;
          proxy_http_version 1.1;

          proxy_set_header Host $host;
          proxy_set_header X-Forwarded-Host $host;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_set_header X-Forwarded-Port $server_port;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

          proxy_redirect http://localhost:3000/ /;
          proxy_redirect https://localhost:3000/ /;
          proxy_redirect http://127.0.0.1:3000/ /;
          proxy_redirect https://127.0.0.1:3000/ /;
      }
  }
  ```
