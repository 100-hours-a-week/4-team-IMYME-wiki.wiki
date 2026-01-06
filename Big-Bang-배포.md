# 1. 개요

## 배포 방식

### MVP 단일 인스턴스 빅뱅 배포

- 개발 2주 후 배포를 목적으로 하는 N개의 최소기능만 모아놓은 서비스를 단일 인스턴스에서 빅뱅 배포로 진행

## 도입 배경

- 한정된 돈과 시간같은 회사의 자원을 낭비하지 않기 위한 빠른 시장성 검증을 목표로하는 3주 이내의 MVP 배포 필요
- 서비스 인지도 및 정기 사용자 부재로 인해 예상되는 낮은 약 초기 50명 정도의 사용자 트래픽에 적합한 낮은 사양의 인스턴스 고려 필요
- 기능 검증과 최소한의 운영이 목적인 MVP 단계에서 배포의 빈도수가 10회 이하로 낮기 때문에 CI/CD 도입의 긴급성이 낮음

> 위의 도입배경으로 인해 단일 인스턴스 + 빅뱅 배포 선택
> 

## 한계점 및 추후 개선 방향

한계점 | 추후 개선 방향
-- | --
배포시에 ssh를 활용한 scp 명령어를 사용하여 파일을 서버에 전송하기 때문에, 1회 배포시 평균 5줄의 코드를 작성해야한다는 점에서 개발자에게 별도의 Task 부여 | CI/CD를 사용한 배포 자동화 도입으로 개발자 Task 부담 감소하는 방향으로 해결 가능
위의 경우로 인한 코드 오타 및 여러 이유로 잦은 실수 가능성 | 이 한계점 또한 위의 방법으로 해결가능
빅뱅 배포시에는 기존 프로세스를 먼저 종료하고 새 버전을 올리기 때문에, 1회 배포시 서비스가 약 5분간  중단된다는 위험성 존재 | Blue-Green 또는 Canary 배포 등 점진적 배포 방식 도입으로 개선 가능


# 2. 아키텍쳐

> 1차배포 전까지는 서비스할 배포 서버에서 테스트가 이루어지므로 서비스용 서버 1개 존재

<img width="632" height="554" alt="image" src="https://github.com/user-attachments/assets/f50a960a-45a7-41e1-928d-f02f6831b850"/>


## 서비스 구성

### 1) Nginx

- 클라이언트 요청을 수신하고, 역할에 맞는 요청을 처리하게 하여 성능을 높이기 위해 Web Server와 Was Server로 총 2곳으로 트래픽 분배
- 서비스별 요청을 명확히 구분하기 관리하기 위해서 URL 경로에 따라 서비스 분리
- 클라이언트와 서버간 통신 암호화를 위한, HTTPS 적용으로 통신 보안 유지
- 프론트 정적파일 서빙

### 2) Web Server

- 클라이언트가 인터넷에서 직접 접근 가능하게 하기 위해 퍼블릭 서브넷에 위치

### 3) Was Server

- 빠른 배포를 위해 단일 퍼블릭 서브넷에 배치함으로서 인프라적 보안을 낮추는 대신 인증 및 인가, 데이터 암호화, 환경변수 관리, 입력값 검증 등으로 애플리케이션 측면 보안을 보완

### 4) DB

- 빠른 배포를 위한 퍼블릭 서브넷에 단일 인스턴스에 함께 배치
- Parameter Store같은 시크릿 관리 서비스를 사용하여 비밀번호 안전하게 보안 (수정 필요)
    - 퍼블릭에 둬도 안전하게 보관할 수 있는 우리 서비스 만의 방법 고안 필요
        - 완벽한 보안은 아니여도 50명 초기 사용자 기준 보안문제 없게

## 네트워크 구성

### 1) AWS

- 초기 개발 환경을 2주안에 빠르게 구축하기 위한 Devops 엔지니어들이 익숙한 툴 사용
- VPC, Route 53, Internet Gateway, IAM 및 CloudWatch 총 5개의 서비스 연결

### 2) VPC 및 서브넷

- 기본적인 1개의 네트워크 경계를 설정
- VPC 단위의 접근 제한으로 최소한의 접근 보안 설정

### 3) IGW

- 사용자 접속시에 인스턴스와 인터넷이 통신해야하기 때문에 사용
- 내부 서버에서 외부 API 및 OAuth 로그인 같은 인터넷이 필요한 아웃바운드 통신에 사용
- 서비스 개발자들이 `ssh`로 접속가능한 접근 지점으로 사용
- 결과적으로 총 3개의 통신을 위해 존재

### 4) Route 53

- 도메인 이름을 인스턴스 IP 주소와 연결하기 위해 사용
- HTTPS 인증서 발급 시, 도메인 소유 검증에 사용
- TLS Termination을 위해 사용
- 결과적으로 총 3개의 목적을 위해 존재


## 보안 및 모니터링

### 1) 보안그룹 및 OS 방화벽

- 보안그룹에서 인바운드 및 아웃바운드 포트를 제어하여 공격 받을 수 있는 포트 범위 축소
- OS 방화벽을 사용하여 서버 내부에서 추가적으로 IP별 및 프로토콜 별 접근 제한으로 보안 한층 더 강화

### 2) 모니터링

- CloudWatch로 서버 상태 및 성능, CPU, 메모리, 트래픽, 에러 등을 수집, 알람 설정 및 시각화를 통해 장애 대응

# 3. 배포 절차 설명서

> 각 빅뱅배포는서비스 담당 팀원이 테스트 및 실제 서비스 배포하는 시점에 진행된다.

## 1. 각 서버 개요


구성 요소 | 기술 스택
-- | --
프론트엔드 (FE) | nextjs (정적 파일 빌드)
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


### 3-1. 로컬에서 빌드

```jsx
cd frontend/
npm install
npm run build
npm run export
```

### 3-2.EC2로 업로드

```jsx
scp -r out/* ubuntu@<EC2-IP주소>:/var/www/html/
```

### 3-3.배포

```yaml
sudo nginx -t
sudo systemctl reload nginx
```

## 4. 백엔드 배포 (Spring Boot)

담당자 | 사용도구 | 예상 소요시간 | 다운 타임 계획 | 진행 목록
-- | -- | -- | -- | --
Nj | Local bash CLI | 10분 | - | 로컬에서 빌드 및 EC2로 업로드
Yujin | ec2 sh CLI | 5분 | 1~2분 | 배포


### 4-1. 로컬에서 빌드 및 EC2로 업로드

```jsx
cd backend/
./gradlew clean build

scp build/libs/app.jar ubuntu@<EC2-IP주소>:/home/ubuntu/
```

### application.yaml

```jsx
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mine
    username: dev_user
    password: password
  jpa:
    hibernate:
      ddl-auto: none
    database-platform: org.hibernate.dialect.PostgreSQLDialect

```

### 4-2.EC2에서 실행

```yaml
cd /home/ubuntu
java -jar app.jar

```

## 5. DB 배포

담당자 | 사용도구 | 예상 소요시간 | 다운 타임 계획 | 진행 목록
-- | -- | -- | -- | --
Halo | ec2 sh CLI | 5분 | - | -


### 5-1. **설치 및 초기 설정**

```jsx
sudo apt update
sudo apt install postgresql postgresql-contrib -y
```

### 5-2.**DB 생성**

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

### 6-1. 로컬에서 빌드 및 EC2로 업로드

```jsx
cd fastapi_app/
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

scp -r fastapi_app/* ubuntu@<EC2-IP주소>:/home/ubuntu/fastapi_app/

```

### 6-2. **배포**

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

# 5. 추가 자료

### 1. 배포 플로우 차트
<img width="2750" height="312" alt="image" src="https://github.com/user-attachments/assets/6f1314a6-a488-4405-bfb9-aba024cfc744" />



# 6. 추가 개선 요구 사항

## 1. 로컬 DB에서 관리형DB(RDS 등)으로 이전

- 현재는 EC2에 하나의 PostgreSQL의 로컬 DB를 구성하고 있음, 하지만 아래와 같은 이유로 AWS RDS와 같은 관리형 DB 서비스로의 이전 논의
    - **운영 편의성 향상**
        - 백업, 복구, 패치, 모니터링 등 DB 관리 작업이 자동화되어 관리 부담 감소.
    - **보안 강화**
        - VPC 접근 제어, IAM 연동 등 기본 보안 기능 제공.
    - **확장성 확보**
        - 트래픽 증가에 따라 인스턴스 스케일 업/아웃이 용이, 초기 사용량이 적더라도 장기 성장 대비 가능.
    - **운영 비용 예측 용이**
        - 관리형 서비스 요금 체계로 운영 비용을 명확히 산정 가능.

## 2.  CI/CD 파이프라인 논의

문제점 | 개선 방향
-- | --
SSH 접속 후 수동 배포로 인한 명령어 오타, 파일 누락 등 배포 오류 가능 | CI/CD 도구를 활용한 배포 자동화로 오류 최소화
동일한 배포 과정이 반복적으로 수작업으로 진행되어 시간과 노력 낭비 | 스크립트 기반 자동 배포로 반복 작업 효율화
빅뱅 배포로 인해 서비스 잠시 중단, 점진적 배포 및 롤백 어려움 | Blue-Green, Canary 배포 등 점진적 배포 방식 도입으로 다운타임 최소화
배포 과정과 서비스 상태를 실시간으로 확인하기 어려움 | 배포 모니터링과 알람 자동화 연계, 상태 실시간 확인 가능


## 3. 인프라 구조 개선

- 현재 MVP 단계에서는 단일 퍼블릭 서브넷에 모든 서버를 배치하고 있으며, 빅뱅 배포로 인해 다운타임이 발생하고 보안과 확장성 측면에서 한계가 있음.

### 개선 방향

1. **서브넷 분리 및 네트워크 구조 강화**
    - Web Server, Was Server, DB를 퍼블릭/프라이빗 서브넷으로 분리하여 보안 강화
    - NAT Gateway를 통해 프라이빗 서브넷 서버가 안전하게 외부와 통신 가능
2. **로드밸런서 도입**
    - Nginx 앞단에 ALB(Application Load Balancer) 적용으로 트래픽 분산
    - 서비스 확장 시 단일 서버 부담 완화 및 가용성 향상
3. **점진적 배포 기반 인프라 구성**
    - Blue-Green 또는 Canary 배포를 고려하여 배포 시 기존 서비스와 신규 서비스 동시 운영 가능
4. **모니터링 및 로그 중앙화**
    - CloudWatch 또는 ELK(Stack) 연동으로 서버/애플리케이션 로그 통합 관리
    - 배포 후 상태, 성능 지표를 실시간 확인 가능
5. **자동 스케일링 고려**
    - 초기 사용자는 적지만, 향후 트래픽 증가를 대비하여 EC2 Auto Scaling 그룹 구성
    - 필요 시 서버 수 자동 조정으로 안정적인 서비스 유지
- 목표: **보안 강화 + 다운타임 최소화 + 확장성 확보 + 운영 효율화**.

> 📌 본 페이지는 2026년 1월 6일에 마지막으로 업데이트되었습니다.
