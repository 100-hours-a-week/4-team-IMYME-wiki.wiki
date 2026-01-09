# 1. 서비스 및 사용자 소개

## 1.1 서비스 소개

- MINE : 말하기 기반 AI 학습/코칭 플랫폼
- 말하면서 공부를 하고 피드백을 받는 자기주도적 학습 플랫폼입니다.
- 타겟: 개발자 취준생, CS/프레임워크 학습자, 면접·발표 준비생 등 개발 관련 공부를 하고 싶은 사람들


## 1.2 사용자 규모

### MAU : 142명
  - KBT 사람들 + 팀원당 2명씩 = 130명 + 12명 = 142명
  - 카카오 로그인을 해야지만 서비스를 이용할 수 있다는 점에서 모두 DAU에 포함할 수 있는 활성유저라고 판단

### DAU : 57명

1) 사용자 파악
  - 말하면서 공부하고 피드백 받는 자기주도적 학습의 루틴 속에서 우리앱을 사용할 것이다. → 루틴 → 고정된 시간대 → 고정 사용자

  - 확인 필요 사항 1 : 실제 사람들이 공부법에 루틴을 적용하는가? → 40.8%가 적용중이다.   

  <img width="562" height="96" alt="image" src="https://github.com/user-attachments/assets/10649e94-efc7-41f2-8e47-834b29607a88" />

  - [참고: 논문 (IJSRP)](https://www.ijsrp.org/research-paper-0223/ijsrp-p13405.pdf)

  - 확인 필요 사항 2.  루틴과 자기주도적 학습의 관계성 → 규칙적 자율학습 습관을 가진 사람은 자기주도학습을 진행할 확률이 높다.

  <img width="1246" height="276" alt="image" src="https://github.com/user-attachments/assets/0c546db6-7faf-4ccb-a2d9-18a2e945fa68" />

  - [참고: Technology and Innovation in Learning, Teaching and Education 책의 출판사 Springer - 세계적으로 인정받는 학술 출판사 ](https://www.researchgate.net/publication/333422083_Students%27_Study_Routines_Learning_Preferences_and_Self-regulation_Are_They_Related)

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

# 2. 선정 이유와 한계점 및 개선 방향
## 2.1 단일 인스턴스 빅뱅 배포

- MVP1 단계에서는 핵심 기능만 포함한 서비스를 단일 인스턴스 환경에서 빅뱅(Big Bang) 방식으로 배포

> 빅뱅배포 : 애플레케이션 전체 혹은 대부분을 한번에 업데이트 하는 방식

## 2.2 선정 이유
- 빠르게 배포하여 시장성 검증 목표
- 시장성과 가치가 아직 검증되지 않은 상태에서 장기간 비용과 리소스를 투입은 초기 단계에서 리스크가 큼
- 빅뱅 배포는 기존 프로세스를 종료 후 재실행하는 방식으로, 구현과 운영이 단순하고 추가 작업이 거의 필요 없음
- 이를 통해 운영 복잡도와 비용을 최소화하면서, 빠른 수정과 재배포가 가능한 환경 구성 가능


## 2.3 단일 빅뱅배포의 한계점 및 추후 개선 방향

| 한계점 | 개선 방향|
| -- | -- |
| 배포 시 서버에 직접 접속하여 소스 코드를 pull하고 빌드 및 실행을 수동으로 진행해야 하므로, 배포 과정에 개발자의 반복적인 작업이 필요함 | CI/CD 파이프라인 도입을 통해 빌드 및 배포 과정 자동화|
| 수동 빌드 및 실행 과정에서 명령어 누락이나 실행 순서 오류 등 휴먼 에러 발생 가능성 | 자동화된 배포 절차를 통해 배포 안정성 및 일관성 확보|
| 빅뱅 배포 특성상 기존 프로세스를 종료한 후 신규 버전을 실행하여, 배포 시 일시적인 서비스 중단이 발생함 | Blue-Green 또는 Canary 배포 도입으로 무중단 배포 구조로 개선 |

# 3. 애플리케이션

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
  - 빌드 시 최대 메모리 사용량 : 약 567 MB
    - ![image.png](https://github.com/user-attachments/assets/e4aba8f5-f965-4600-a78c-8cf7e948c481)
  - 실행 시 기본 메모리 사용량 : 약 272 MB
  - 동시 접속자 3명 부하 테스트(ab -n 180 -c 3) 시 : 약 39 MB
    - 부하 전 ![image.png](https://github.com/user-attachments/assets/61ee4764-0892-4017-a762-1d6cc5a4001a)
    - 부하 후![image.png](https://github.com/user-attachments/assets/46872146-ac29-4d9d-ac25-2192659e1973)
- 최종 산정
  - 기준 메모리: 빌드 메모리
  - Backend 최종 필요 메모리 : 약 567 MB

## 3.3 Frontend (Next.js)
- 메모리 측정 결과
  - 빌드 시 최대 메모리 사용량 : 약 608.45 MB
    - ![image.png](https://github.com/user-attachments/assets/7dffe7a9-2322-43b2-b4bb-08e74541ae81)
    - 638009344 (단위: Bytes) → 638,009,344 / 1,024 / 1,024 → 약 608.45MB
  - 실행 시 기본 메모리 사용량 : 약 58 MB
      ![image.png](https://github.com/user-attachments/assets/7bdbdab6-0fdb-42ac-ba20-bb1e939212f6)

  - 동시 접속자 3명 부하 테스트(autocannon -c 3 -d 180) 시 : 약 440~460 MB 사용
      ![image.png](https://github.com/user-attachments/assets/aa2b7d4c-3253-444b-aee7-e6a66ba4b4e2)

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
  - 실행 시 기본 메모리 사용량 : 약 19 MB

- 최종 산정
  - DB 최종 필요 메모리: 약 19 MB

## 3.6 메모리 산정 요약
| 구성 요소 | 메모리 사용량(측정값 반올림) |
| -- | --  |
| OS,SSH 등 | 약 600MB |
| Backend | 약 570 MB |
| Frontend | 약 610 MB |
| AI Server | 약 30 MB |
| Database | 약 20 MB |
| 총합 | 약 2.1 GB ( 600MB + 1230 MB + OS 제외한 총합의 오차 20% ) |
- 오차 20% 산정 근거
  - 서버 자원 산정 시 권장되는 20~50% 안전 여유 기준을 참고하여, MVP 단계에 적합한 20% 오차 범위를 적용
  - [참고:server-resource-allocation-best-practices](https://moss.sh/server-management/server-resource-allocation-best-practices/)
- 결론 : MVP1 환경에서 약 2.1GB의 메모리가 필요하므로, 최소 3GB 이상의 메모리를 제공하는 인스턴스를 사용하는 것이 적절하다고 판단

# 4. 클라우드
## 4.1 클라우드 사용이유
MINE 서비스의 1차 배포는 기능 완성도보다 시장성 검증 속도가 중요한 MVP 단계이므로,
이에 따라 인프라는 빠른 구축, 낮은 초기 비용, 구조 변경의 용이성을 우선 고려

- 온프레미스 환경은 서버 준비 및 네트워크 구성에 시간이 소요되어 3주 내 MVP 배포 목표에 부적합

- 초기 사용자 57명, 동시 접속 2~3명 수준으로 고정 비용 인프라를 유지하기에는 비효율적

- 서비스 반응에 따라 인스턴스 사양 변경, 아키텍처 확장이 가능한 유연한 환경 필요

위와 같은 이유로, 초기 비용 부담이 낮고 빠른 배포가 가능한 클라우드 환경을 선택

## 4.2 인프라 인스턴스 비교 : AWS c7i-flex.large
> AWS → 180일 200$ 크레딧 <br> Azure → 30일에 200$ 크레딧<br> GCP →  90일 300$ <br> NCP → 90일 100,000원

플랫폼 | 인스턴스 이름 | vCPU | 메모리(GiB) | 시간당 요금(USD) | 월 비용 (USD) | 프리티어 가능 여부 | MVP1 기간중 체감 비용 | 
-- | -- | -- | -- | -- | -- | -- | -- | -- 
AWS(선택) | c7i-flex.large | 2 | 4 | 0.09576 | 68.94  | o | 0
NCP | c2-g2-h50 | 2 | 4 | 0.069 | 48.16 | o | 0
AWS | t4g.medium | 2 | 4 | 0.0416 | 29.95 | x | 29.95
Azure | B2als_v2 | 2 | 4 | 0.047 | 34.16 | o | 0
Azure | B2ls_v2 | 2 | 4 | 0.052 | 37.96 | o | 0
GCP | E2 | 2 | 4 | 0.04 | 32.68 | o | 0
NCP | Standard-g1 | 2 | 4 | 0.06 | 48.01 | o | 0
GCP | N1 | 1 | 3.75 | 0.04 | 31.66 | o | 0

- 클라우드 플랫폼별 비용 비교 결과, GCP가 가장 저렴한 선택지
- 그러나 MVP1 단계에서는
  - 새로운 클라우드 환경 학습에 따른 시간 소요
  - 수동 배포 및 운영 과정에서 발생할 수 있는 시행착오
  - 장애 발생 시 대응 지연 가능성
등이 개발 리스크로 작용할 수 있음
- 특히 제한된 기간 내 MVP를 완성해야 하는 상황에서, 월 20~30달러 수준의 인프라 비용 절감보다 실패 확률을 낮추는 것이 더 중요하다고 판단히여 AWS c7i-flex.large를 선택


# 5. 시스템 아키텍처
## 5.1 전체 구성도
<img width="491" height="398" alt="Image" src="https://github.com/user-attachments/assets/0b488df7-331b-4b2c-a381-49ca9faa639d" />

## 5.2 인프라 구성요소
### 5.2.1 네트워크 구성
#### Public Subnet 

아래와 같은 이유로 Public Subnet에 배치
- MVP1은 단일 인스턴스로 운영되며, 외부 사용자 트래픽 수신과 운영을 위한 SSH 접근이 필수
- 핵심 기능을 빠르게 배포하여 실제 사용 환경에서 시장성과 사용성을 검증하는 것이 목표
- Private Subnet구성시에는 NAT Gateway/Bastion/ALB 같은 구성은 운영 복잡도/비용 증가 → MVP1 목표(빠른 검증)와 상충 

#### 보안 설정 및 접근 제어 방침
- 보안 그룹 인바운드 규칙 최소화
  - 서비스 접근에 필요한 포트만 허용
  - HTTP/HTTPS 트래픽을 위한 80 / 443 포트만 외부에 개방
- SSH 접근 제한
  - 운영 및 배포를 위한 22번 포트는 팀원들의 고정 IP만 허용
  - 불필요한 외부 접근 차단을 통해 보안 리스크 최소화
- 데이터베이스 접근 제한
  - DB는 외부 네트워크에서 직접 접근할 수 없도록 설정
  - 내부 네트워크에서만 접근 가능하도록 바인딩
  - DB 포트는 외부 인바운드 규칙에 포함하지 않음
- 추가 보안 조치
  - 비밀번호 기반 로그인 대신 SSH 키 기반 인증 사용

### 5.2.2 웹 서버 구성

#### Nginx
- 웹 서버 선택 배경
  - MVP1은 단일 인스턴스 환경에서 FE, BE, AI, DB를 함께 운영하는 구조
  - 서버 내에서 Frontend(Next.js)와 Backend(Spring Boot)를 직접 빌드하므로, 웹 서버는 메모리 점유율이 낮고, 구성 및 운영이 단순해야 함
  - 운영 단계에서 설정 실수로 인한 장애를 최소화하기 위해 검증된 구성과 낮은 운영 난이도를 우선 고려함

- 웹 서버 요구사항
  - 리버스 프록시 기능 필수 : 단일 인스턴스에서 FE/BE 요청 분기 처리
  - 정적 파일 서빙 필요 : 웹 서버 레벨에서 정적 리소스 제공
  - 낮은 메모리 베이스라인 : 애플리케이션 실행 및 빌드에 메모리를 우선 할당하기 위함

- 웹 서버 비교 요약

| | Apache HTTP Server | Caddy | Nginx | Traefik |
| -- | -- | -- | -- |--|
| 요청처리 방식 | MPM (Multi-Process): 연결당 프로세스/스레드 생성 | 이벤트 루프 (Go 루틴): 가볍고 비동기적인 처리 | 이벤트 기반-비동기 : 적은 자원으로 대량 연결 처리 | 이벤트 루프 (Go 루틴): 가볍고 비동기적인 처리 |
| 특징 | 각 프로세스/스레드는 고정 메모리를 가지고 있음 | HTTPS 자동 발급 | 적은 메모리로 수만 개의 동시 접속 처리 | 컨테이너 환경 특화 | 
| 팀 숙련도 | 낮음 | 낮음 | 높음 | 낮음 |

위 내용을 참고하여 NginX를 선택한 이유는 아래와 같다.
- 기술적 효율성
  - Nginx, Caddy, Traefik 모두 이벤트 기반 비동기 구조로, Apache(MPM 방식) 대비 적은 자원으로 다수의 요청 처리 가능

- 메모리 최적화(단일 인스턴스 환경)
  - Nginx는 Go 기반의 Caddy나 Traefik처럼 런타임이나 가비지 컬렉션(GC)을 위한 추가 메모리가 거의 필요 없음 → 아껴진 메모리를 실제 비즈니스 로직(Spring, FastAPI)에 더 할
  - Apache는 프로세스/스레드 단위의 고정 메모리 사용이 발생하며, Go 기반 웹 서버(Caddy, Traefik)는 GC 및 런타임 오버헤드가 존재

- 팀의 숙련도
  - 팀 내 사용 경험이 있는 웹 서버로, 설정 오류 및 배포 장애 가능성을 줄이고 빠른 문제 대응이 가능

# 6. 배포 절차 설명서
## 6.1 배포 흐름요약

## 6.2 배포 일정
### 6.2.1 배포 주기 및 시간대


## 6.3 배포 절차
- 배포 전 사전 준비
- 배포중
- 배포 완료 확인 - 테스트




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


# 7. 추가논의 사항

### 1. CI/CD 파이프라인 도입

(추가예정)

### 2. 로컬 DB에서 관리형DB(RDS 등)으로 이전

(추가예정)

### 3. 인프라 구조 개선

(추가예정)


> 📌 본 페이지는 2026년 1월 6일에 마지막으로 업데이트되었습니다.
