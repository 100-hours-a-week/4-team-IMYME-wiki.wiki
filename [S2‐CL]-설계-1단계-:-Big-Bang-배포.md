# 1. 개요

## 1.1 서비스 소개

- MINE : 말하기 기반 AI 학습/코칭 플랫폼

## 1.2 서비스 MVP1의 목표

본 서비스는 초기 단계로, 실제 사용자 반응과 시장성을 아직 예측하기 어렵다.
따라서 MVP1의 1차 목표는 완성도 높은 확장 구조를 갖추는 것이 아니라,
핵심 기능을 빠르게 배포하여 실제 사용 환경에서 시장성과 사용성을 검증하는 것이다.

또한 내부 가설(사용 흐름, 학습 방식, AI 피드백 효과 등)을 실제 사용자 행동을 통해 확인하고,
이를 기반으로 기능 개선 및 이후 아키텍처 확장 여부를 판단하기 위한 기초 데이터를 확보하는 것을 목표로 한다.

이를 위해 MVP1 단계에서는
- 운영 복잡도를 최소화
- 빠른 배포 및 반복적인 수정이 가능한 구조
- 초기 검증 단계에 적합하도록 인프라 비용 또한 최소화

할 수 있는 방향으로 설계하였다.

## 1.2 사용자 규모 가정 (MAU / DAU / 동시접속)

### MAU : 142명

- 근거
  - KBT 사람들 + 팀원당 2명씩 = 130명 + 12명 = 142명
  - 카카오 로그인을 해야지만 서비스를 이용할 수 있다는 점에서 모두 DAU에 포함할 수 있는 활성유저라고 판단

### DAU : 57명

1) 사용자 파악
  - 말하면서 공부하고 피드백 받는 자기주도적 학습의 루틴 속에서 우리앱을 사용할 것이다. → 루틴 → 고정된 시간대 → 고정 사용자

  - 확인 필요 사항 1 : 실제 사람들이 공부법에 루틴을 적용하는가 → 40.8%가 적용중이다.   

  <img width="562" height="96" alt="image" src="https://github.com/user-attachments/assets/10649e94-efc7-41f2-8e47-834b29607a88" />

  - https://www.ijsrp.org/research-paper-0223/ijsrp-p13405.pdf?utm_source=chatgpt.com (나는 공부루틴을 가지고 있다 : 40.8) - 논문 (IJSRP)

  - 확인 필요 사항 2.  루틴과 자기주도적 학습의 관계성 → 규칙적 자율학습 습관을 가진 사람은 자기주도학습을 진행할 확률이 높다.

  <img width="1246" height="276" alt="image" src="https://github.com/user-attachments/assets/0c546db6-7faf-4ccb-a2d9-18a2e945fa68" />

https://www.researchgate.net/publication/333422083_Students%27_Study_Routines_Learning_Preferences_and_Self-regulation_Are_They_Related(규칙적인 자율 학습 습관(루틴)을 가진 학생들은 자기 조절 점수가 높았습니다) - Technology and Innovation in Learning, Teaching and Education 책의 출판사 Springer - 세계적으로 인정받는 학술 출판사

2) 사용자 분류
- 고정 사용자 → MAU중 우리 서비스를 루틴에 넣어서 사용하는 사용자 → MAU x 0.4 → 57

3) 결론
- 우리 서비스는 DAU를 고정사용자만 고려하므로 57명으로 결정

### CCU(동시접속자) : 3명

1) 사용 장소에 따른 사용 가능 시간대 : 20~24시 (4h)
  - 말하면서 공부를 하는 사용자 → 공간적 제약 → 집 → 퇴근 후나 학교 끝난 시간대 → 20~24시 → 4시간
  - 카페와 같이 소음이 있는 곳은 MVP 단계에서 별도의 필터링 기능이 추가되지 않아 고려하기 어렵다고 판단

2) 서비스 사용 시간 (10m)
- 녹음시간 1분
- 피드백 소요 시간 1분
- 피드백 읽는 시간 3분
- 피드백 이해하고 공부하는 시간 최소 5분

3) 결론
- 57(DAU)명이 240분(4시간) 동안 10분씩 사용 → 240 : 10 = 57 : **2.3** → 오차 계산해서 +0.7 =  3 = CCU : 3
- CCU 기준으로 부하 넣어서 인프라 얼마까지 버티는지 계산 예정

# 2. 배포 전략 결정
## 2.1 단일 인스턴스 빅뱅 배포

- MVP1 단계에서는 핵심 기능만 포함한 서비스를 단일 인스턴스 환경에서 빅뱅(Big Bang) 방식으로 배포

## 2.2 도입 배경
### 빅뱅 배포 선택 이유
- 빠르게 배포하여 시장성 검증 목표
- 시장성과 가치가 아직 검증되지 않은 상태에서 장기간 비용과 리소스를 투입은 초기 단계에서 리스크가 큼
- 빅뱅 배포는 기존 프로세스를 종료 후 재실행하는 방식으로, 구현과 운영이 단순하고 추가 작업이 거의 필요 없음
- 이를 통해 운영 복잡도와 비용을 최소화하면서, 빠른 수정과 재배포가 가능한 환경 구성 가능


## 2.3 단일 빅뱅배포의 한계점 및 추후 개선 방향

| 한계점 | 추후 개선 방향|
| -- | -- |
| 배포 시 서버에 직접 접속하여 소스 코드를 pull하고 빌드 및 실행을 수동으로 진행해야 하므로, 배포 과정에 개발자의 반복적인 작업이 필요함 | CI/CD 파이프라인 도입을 통해 빌드 및 배포 과정 자동화|
| 수동 빌드 및 실행 과정에서 명령어 누락이나 실행 순서 오류 등 휴먼 에러 발생 가능성 | 자동화된 배포 절차를 통해 배포 안정성 및 일관성 확보|
| 빅뱅 배포 특성상 기존 프로세스를 종료한 후 신규 버전을 실행하여, 배포 시 일시적인 서비스 중단이 발생함 | Blue-Green 또는 Canary 배포 도입으로 무중단 배포 구조로 개선 |

# 3. 애플리케이션 리소스 요구 분석

> MVP1 단계에서는 단일 인스턴스 환경에서 모든 애플리케이션을 운영하므로, 비용과 개발 속도를 최적화하기 위해, 먼저 애플리케이션의 메모리 요구량을 사전에 측정하고 이를 기준으로 클라우드별 인스턴스 후보를 비교·선정하였다.

## 3.1 애플리케이션 구성
| 구분 | 사용기술 |
| -- | --  |
| Backend | Spring Boot |
| Frontend | Next.js |
| AI Server | FastAPI |
| Database | PostgreSQL |

## 3.2 Backend (Spring Boot)
- 메모리 측정 결과
  - 빌드 시 최대 메모리 사용량 : 약 648 MB
  - 실행 시 기본 메모리 사용량 : 약 272 MB
  - 동시 접속자 3명 부하 테스트(ab -n 180 -c 3) 시 : 약 39 MB
- 최종 산정
  - 기준 메모리: 빌드 메모리
  - Backend 최종 필요 메모리 : 약 648 MB

## 3.3 Frontend (Next.js)
- 메모리 측정 결과
  - 빌드 시 최대 메모리 사용량 : 약 608.45 MB
  - 실행 시 기본 메모리 사용량 : 약 58 MB
  - 동시 접속자 3명 부하 테스트(autocannon -c 3 -d 180) 시 : 약 440~460 MB 사용
- 최종 산정
  - 기준 메모리: 빌드 메모리
  - Frontend 최종 필요 메모리: 약 608.45 MB

## 3.4 AI (FastAPI)
- 메모리 측정 결과
  - Idle 상태 기준 메모리(RSS) : 약 26.67 MB

- 최종 산정
  - AI 서버 메모리 요구량 : 약 26 MB

## 3.5 Database (PostgreSQL)
- 메모리 측정 결과
  - 실행 시 기본 메모리 사용량 : 약 19 MiB

- 최종 산정
  - DB 최종 필요 메모리: 약 19 MiB

## 3.6 메모리 산정 요약
| 구성 요소 | 메모리 사용량(측정값 반올림) |
| -- | --  |
| OS,SSH 등 | 약 600MB |
| Backend | 약 650 MB |
| Frontend | 약 610 MB |
| AI Server | 약 30 MB |
| Database | 약 20 MB |
| 총합 | 약 2.1 GB ( 600MB + 1310 MB + OS 제외한 총합의 오차 20% ) |
- 오차 20% 산정 근거
  - 서버 자원 산정 시 권장되는 20~50% 안전 여유 기준을 참고하여, MVP 단계에 적합한 20% 오차 범위를 적용
  - [참고:server-resource-allocation-best-practices](https://moss.sh/server-management/server-resource-allocation-best-practices/)
- 결론 : MVP1 환경에서 약 2.1GB의 메모리가 필요하므로, 최소 3GB 이상의 메모리를 제공하는 인스턴스를 사용하는 것이 적절하다고 판단

# 4. 클라우드 플랫폼 및 인스턴스 선택
## 4.1 클라우드 사용이유
MINE 서비스의 1차 배포는 기능 완성도보다 시장성 검증 속도가 중요한 MVP 단계이므로,
이에 따라 인프라는 빠른 구축, 낮은 초기 비용, 구조 변경의 용이성을 우선 고려

- 온프레미스 환경은 서버 준비 및 네트워크 구성에 시간이 소요되어 3주 내 MVP 배포 목표에 부적합

- 초기 사용자 57명, 동시 접속 2~3명 수준으로 고정 비용 인프라를 유지하기에는 비효율적

- 서비스 반응에 따라 인스턴스 사양 변경, 아키텍처 확장이 가능한 유연한 환경 필요

위와 같은 이유로, 초기 비용 부담이 낮고 빠른 배포가 가능한 클라우드 환경을 선택

## 4.2 인프라 인스턴스 비교
> AWS → 6개월 200$ 크레딧 <br> Azure → 30일에 200$ 크레딧<br> GCP →  90일 300$ <br> NCP → 90일 100,000원









## 3.2 AWS 선택이유

- 6개월간 200 USD 프리티어 크레딧 제공으로 MVP 단계 인프라 비용 부담 최소화
  - Azure은 1개월만 크레딧 제공 → MVP3까지 커버 불가
  - GCP는 3개월간 300 USD → MVP3가 3월말까지라 커버 불가
- 짧은 기간 내 배포가 필요한 상황에서, 팀원들이 이미 익숙한 클라우드 환경을 사용하는 것이 생산성 측면에서 유리하다고 판단
- 공식 문서, 레퍼런스, 커뮤니티 자료가 풍부하여 수작업 배포 및 장애 대응 시 문제 해결 속도가 빠름
- 약 100만원 규모의 교육 지원금 활용 가능

초기 트래픽 규모(동시 접속 2~3명) 기준에서는 클라우드 간 성능 차이가 크지 않기 때문에,
비용 효율성과 팀 숙련도를 함께 고려했을 때 AWS가 가장 합리적인 선택이라고 판단

## 3.3 RunPod 선택 이유

- 약 30만원 규모의 교육 지원금 활용 가능
- MINE 서비스의 STT 기능은 Whisper large v3 모델을 사용하며, 추론을 위해 GPU 자원이 필수
- 오디오 처리 특성과 동시 요청 증가를 고려하여 VRAM 24GB 수준의 GPU 자원이 필요하다고 판단
- VRAM 24GB 기준 비용 비교 시, RunPod은 시간당 약 $0.2~$0.4로 GCP(약 $0.5), AWS(약 $1.0) 대비 비용 효율이 가장 높음
- GCP 및 AWS는 GPU 인스턴스 사용을 위해 사전 할당량 증가 요청이 필요하여, MVP 단계에서 리소스 확보가 불확실함

초기 트래픽 규모에서는 GPU 성능 자체보다 비용 효율성과 리소스 가용성의 확실성이 더 중요하다고 판단하였으며,
이에 따라 STT 추론용 GPU 플랫폼으로 RunPod를 선택
 
# 4. 배포 아키텍처
## 4.1 전체 구성도
> 1차배포 전까지는 서비스할 배포 서버에서 테스트가 이루어지므로 서비스용 서버 1개 존재

<img width="491" height="398" alt="Image" src="https://github.com/user-attachments/assets/0b488df7-331b-4b2c-a381-49ca9faa639d" />

## 4.2 AWS 인프라 구성

### 1) 인스턴스 사양 선택

- 
### 2) Nginx

- 클라이언트 요청을 수신하고, 역할에 맞는 요청을 처리하게 하여 성능을 높이기 위해 Web Server와 Was Server로 총 2곳으로 트래픽 분배
- 서비스별 요청을 명확히 구분하기 관리하기 위해서 URL 경로에 따라 서비스 분리
- 클라이언트와 서버간 통신 암호화를 위한, HTTPS 적용으로 통신 보안 유지

### 3) Web Server

- 클라이언트가 인터넷에서 직접 접근 가능하게 하기 위해 퍼블릭 서브넷에 위치

### 4) Was Server

- 빠른 배포를 위해 단일 퍼블릭 서브넷에 배치함으로서 인프라적 보안을 낮추는 대신 인증 및 인가, 데이터 암호화, 환경변수 관리, 입력값 검증 등으로 애플리케이션 측면 보안을 보완

### 5) DB

- 빠른 배포를 위한 퍼블릭 서브넷에 단일 인스턴스에 함께 배치
- Parameter Store같은 시크릿 관리 서비스를 사용하여 비밀번호 안전하게 보안 (수정 필요)
    - 퍼블릭에 둬도 안전하게 보관할 수 있는 우리 서비스 만의 방법 고안 필요
        - 완벽한 보안은 아니여도 50명 초기 사용자 기준 보안문제 없게

## 4.3 네트워크 구성

### 1) VPC 및 서브넷

- 기본적인 1개의 네트워크 경계를 설정
- VPC 단위의 접근 제한으로 최소한의 접근 보안 설정

### 2) IGW

- 사용자 접속시에 인스턴스와 인터넷이 통신해야하기 때문에 사용
- 내부 서버에서 외부 API 및 OAuth 로그인 같은 인터넷이 필요한 아웃바운드 통신에 사용
- 서비스 개발자들이 `ssh`로 접속가능한 접근 지점으로 사용
- 결과적으로 총 3개의 통신을 위해 존재

### 3) Route 53

- 도메인 이름을 인스턴스 IP 주소와 연결하기 위해 사용
- HTTPS 인증서 발급 시, 도메인 소유 검증에 사용
- TLS Termination을 위해 사용
- 결과적으로 총 3개의 목적을 위해 존재

## 4.4 외부 AI 인프라 연동 (RunPod)
### RunPod 서버리스 구성 선택
- RunPod는 서버리스(Serverless) 형태로 구성하여 요청 시에만 GPU를 사용
- 사용자 트래픽이 일정하지 않고, 동시 요청 수가 크지 않은 MVP 초기 단계에 적합하다고 판단
- RunPod의 경우 서버리스 GPU 환경 특성상 아래와 같은 문제가 발생할 수 있어 다소 불안정할 수 있음을 인지
  - 첫 요청 시 워커 생성 지연
  - 동시 요청 증가 시 응답 시간 변동 등 

다만 MVP 1차 배포 단계에서는 기능 검증이 우선이며,
STT 기능 또한 실시간 필수 기능이 아닌 비동기 처리 가능한 영역이므로(비동기 처리는 MVP3에서 구현)
일시적인 지연은 UX적으로 감당 가능한 범위라고 판단

- 비용 효율을 우선하여 Active Workers(미리 켜두는 워커) = 0으로 시작
  - 비용 ↓ / 대신 콜드 스타트 발생 가능
- 테스트 결과 지연이 UX에 영향을 줄 경우,
  - Active Workers를 1로 조정하여 지연을 완화하는 방향으로 대응(추가 비용 발생)
  - 시간당 $0.2 ~ $0.4 → 하루당 $4.8 ~ $9.6 → 한달 기준 $144 ~ $288
- 추후 트래픽이 항상 일정해질 경우, 상시 GPU 서버(Pod) 전환도 검토 예정

### 연동 흐름
- 사용자가 음성 녹음
- 프론트엔드/백엔드에서 음성 파일을 AWS S3에 업로드
- S3 URL을 RunPod API로 전달하여 STT 수행
- 추론 결과(텍스트)를 AWS 백엔드로 반환

### 보안 및 운영 고려사항

- RunPod API Key는 백엔드에서만 사용하며, AWS Secrets Manager 등 시크릿 관리 서비스에 저장
- MVP1은 동기 방식이기에 STT 호출 시, 지속적인 장애 발생시 아래 내용을 함께 고려하여 운영할 예정
  - Max Workers(최대로 늘어날 수 있는 워커 수) 설정 ← 대기열 지연 줄이기
  - 백엔드 타임아웃 설정
  - 사용자 체감 지연(UX)

## 4.5 보안 및 모니터링

### 1) 보안그룹 및 OS 방화벽

- 보안그룹에서 인바운드 및 아웃바운드 포트를 제어하여 공격 받을 수 있는 포트 범위 축소
- OS 방화벽을 사용하여 서버 내부에서 추가적으로 IP별 및 프로토콜 별 접근 제한으로 보안 한층 더 강화

### 2) 모니터링

- CloudWatch로 서버 상태 및 성능, CPU, 메모리, 트래픽, 에러 등을 수집, 알람 설정 및 시각화를 통해 장애 대응

# 5. 배포 절차

> 각 빅뱅배포는서비스 담당 팀원이 테스트 및 실제 서비스 배포하는 시점에 진행된다.

### 1. 각 서버 개요


구성 요소 | 기술 스택
-- | --
프론트엔드 (FE) | nextjs
백엔드 (BE) | Spring Boot (JAR 실행, /api)
AI 서버 | Python FastAPI (/ai)
데이터베이스 (DB) | Postgresql (postgres db) – EC2 내부 로컬 DB


## 2. 도메인 및 라우팅

담당자 | 사용도구 | 예상 소요시간
-- | -- | --
Halo | AWS, EC2 CLI | 2시간


### 2-1 DNS 설정

1. 도메인 등록 (ex. [mine.com](http://mine.com/))
2. 호스팅 영역 생성
3. A 레코드 등록 (IPv4 → Elastic IP 연결)

### 2-2 Nginx 설정

```jsx
sudo nano /etc/nginx/sites-available/default
```

```yaml
# 1. HTTP 요청을 HTTPS로 리다이렉트
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

# 2. HTTPS 요청 처리
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    # SSL 인증서 경로
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/html;
    index index.html;

    # 정적 파일 서빙
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 백엔드 API 프록시
    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # AI 서버 프록시
    location /ai/ {
        proxy_pass http://localhost:5000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

```

```
sudo nginx -t
sudo systemctl reload nginx
```

### **2-3. SSL 인증서 발급 (Let's Encrypt)**

```jsx
sudo apt update
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d [example.com](http://example.com/) -d [www.example.com](http://www.example.com/)
```

## 3. 프론트엔드 배포 (NextJs)

담당자 | 사용도구 | 예상 소요시간 | 다운 타임 계획 | 진행 목록
-- | -- | -- | -- | --
Sue | Local bash CLI | 10분 | - | 로컬에서 빌드, EC2로 업로드
Halo | ec2 sh CLI | 5분 | 1~2분 | 배포


### 로컬에서 빌드

```jsx
cd frontend/
npm install
npm run build
npm run export
```

### EC2로 업로드

```jsx
scp -r out/* ubuntu@<EC2-IP주소>:/var/www/html/
```

### 배포

```yaml
sudo nginx -t
sudo systemctl reload nginx
```

## 4. 백엔드 배포 (Spring Boot)

담당자 | 사용도구 | 예상 소요시간 | 다운 타임 계획 | 진행 목록
-- | -- | -- | -- | --
Nj | Local bash CLI | 10분 | - | 로컬에서 빌드 및 EC2로 업로드
Yujin | ec2 sh CLI | 5분 | 1~2분 | 배포


### 로컬에서 빌드 및 EC2로 업로드

```jsx
cd backend/
./gradlew clean build

scp build/libs/app.jar ubuntu@<EC2-IP주소>:/home/ubuntu/
```

### application.yaml

```jsx
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/moa_db
    username: dev_user
    password: password
  jpa:
    hibernate:
      ddl-auto: none
    database-platform: org.hibernate.dialect.MySQL8Dialect
```

### EC2에서 실행

```yaml
cd /home/ubuntu
java -jar app.jar

```

## 5. DB 배포

담당자 | 사용도구 | 예상 소요시간 | 다운 타임 계획 | 진행 목록
-- | -- | -- | -- | --
Halo | ec2 sh CLI | 5분 | - | -


### **설치 및 초기 설정**

```jsx
sudo apt update
sudo apt install postgresql postgresql-contrib -y
```

### **DB 생성**

```jsx
-- 1. 데이터베이스 생성
CREATE DATABASE mine
WITH 
ENCODING 'UTF8'
LC_COLLATE='en_US.UTF-8'
LC_CTYPE='en_US.UTF-8'
TEMPLATE template0;

-- 2. 사용자 생성
CREATE USER dev_user WITH PASSWORD 'password';

-- 3. 권한 부여
GRANT ALL PRIVILEGES ON DATABASE mine TO dev_user;

-- 4. 권한 적용
\c mine  -- mine 데이터베이스 접속
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO dev_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO dev_user;

```

## 6. AI 서버 배포 (FastAPI)

담당자 | 사용도구 | 예상 소요시간 | 다운 타임 계획 | 진행 목록
-- | -- | -- | -- | --
Chris | Local bash CLI | 5분 | - | 로컬에서 빌드 및 EC2로 업로드,
Halo | ec2 sh CLI | 5분 | 1~2분 | 배포

### 로컬에서 빌드 및 EC2로 업로드

```jsx
cd fastapi_app/
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

scp -r fastapi_app/* ubuntu@<EC2-IP주소>:/home/ubuntu/fastapi_app/

```

### **배포**

```jsx
cd /home/ubuntu/fastapi_app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 5000

```

### **requirements.txt**
```jsx
fastapi==0.114.0
uvicorn[standard]==0.23.2
psycopg2-binary==2.9.8       # PostgreSQL 드라이버
sqlalchemy==2.0.20            # ORM 사용 시
python-dotenv==1.0.1          # 환경변수 사용 시
```

## 7. 최종 점검 체크리스트

항목 | 내용
-- | --
도메인 접속 | https://mine.com 접속 확인
SSL | 인증서 정상 적용 및 HTTPS 리다이렉션 확인
API 응답 | /api, /ai 경로 테스트
DB 연동 | 백엔드 및 AI 서버 DB 접근 테스트
모니터링 | CloudWatch 및 시스템 내부 로그 (/var/log/nginx) 확인


# 6. 추가논의 사항

### 1. CI/CD 파이프라인 도입

(추가예정)

### 2. 로컬 DB에서 관리형DB(RDS 등)으로 이전

(추가예정)

### 3. 인프라 구조 개선

(추가예정)


> 📌 본 페이지는 2026년 1월 6일에 마지막으로 업데이트되었습니다.
