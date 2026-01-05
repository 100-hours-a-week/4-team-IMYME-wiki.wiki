## 배포 방식

### MVP 단일 인스턴스 빅뱅 배포

- N개의 최소기능만 모아놓은 서비스를 단일 인스턴스에서 빅뱅 배포를 진행

## 도입 배경

- 시장 반응 확인을 위한 3주 이내의 빠른 MVP 배포 필요
- 서비스 인지도 및 정기 사용자 부재로 인해 예상되는 낮은 약 초기 50명 정도의 사용자 트래픽에 적합한 인스턴스 고려 필요
- 기능 검증과 최소한의 운영이 목적인 MVP 단계에서 배포의 빈도수가 10회 이하로 낮기 때문에 CI/CD 도입의 긴급성이 낮음

## 한계점

- 배포시에 ssh를 활용한 scp 명령어를 사용하여 파일을 서버에 전송하기 때문에, 1회 배포시 평균 5줄의 코드를 작성해야한다는 점에서 개발자에게 별도의 Task 부여
- 위의 경우로 인한 코드 오타 및 여러 이유로 잦은 실수 가능성
- 빅뱅 배포시에는 기존 프로세스를 먼저 종료하고 새 버전을 올리기 때문에, 1회 배포시 서비스가 약 5분간  중단된다는 위험성 존재
- 테스트가 완료되었더라도, 실제 배포 시점에 서비스 간 연결 오류가 발견될 위험이 존재

## 

# 아키텍쳐

> 1차배포 전까지는 별도의 테스트 서버가 필요없다고 판단하에 서비스용 서버 1개

<img width="632" height="554" alt="image" src="https://github.com/user-attachments/assets/f50a960a-45a7-41e1-928d-f02f6831b850"/>

## 주요 기술적 요소

### 1) 보안

- 인프라 보안을 최소화하고 데이터 보호는 필수적으로 진행한 1개의 단일 인스턴스 구축
    - 추가 예정

## 서비스 구성

### 1) Nginx

- 클라이언트 요청을 수신하고, 역할에 맞는 요청을 처리하게 하여 성능을 높이기 위해 Web Server와 Was Server로 총 2곳으로 트래픽 분배
- 서비스별 요청을 명확히 구분하기 관리하기 위해서 URL 경로에 따라 서비스 분리
- 클라이언트와 서버간 통신 암호화를 위한, HTTPS 적용으로 통신 보안 유지

### 2) Web Server

- 클라이언트가 인터넷에서 직접 접근 가능하게 하기 위해 퍼블릭 서브넷에 위치

### 3) Was Server

- 빠른 배포를 위해 서브넷 미분리로 인프라적 보안을 낮추는 대신 인증 및 인가, 데이터 암호화, 환경변수 관리, 입력값 검증 등으로 애플리케이션 측면 보안을 보완

### 4) DB

- 빠른 배포를 위한 퍼블릭 서브넷에 단일 인스턴스에 함께 배치
- Parameter Store같은 시크릿 관리 서비스를 사용하여 비밀번호 안전하게 보안 (수정 필요)
    - 퍼블릭에 둬도 안전하게 보관할 수 있는 우리 서비스 만의 방법 고안 필요
        - 완벽한 보안은 아니여도 50명 초기 사용자 기준 보안문제 없게

## 네트워크 구성

### 1) AWS

- 초기 개발 환경을 2주안에 빠르게 구축하기 위한 Devops 엔지니어들이 익숙한 툴 사용
- VPC, Route 53 및 Internet Gateway 등 약 5개의 다양한 서비스 연결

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

## 보안 및 모니터링

### 1) IAM

- 인스턴스 접근 권한을 사용자/역할별로 제한하기 위해 사용
- SSH, API, 서비스 접근 권한을 최소 권한 원칙으로 관리

### 2) 모니터링

- 서버 상태, 애플리케이션 성능, 로그를 실시간으로 관찰하기 위해 사용
- CloudWatch로 CPU, 메모리, 트래픽, 에러 등을 수집 및 알람 설정

# 4. 배포 절차 설명서

> 각 빅뱅배포는서비스 담당 팀원이 테스트 및 실제 서비스 배포하는 시점에 진행된다.
> 

## 1. 각 서버 개요


구성 요소 | 기술 스택
-- | --
프론트엔드 (FE) | nextjs (정적 파일 빌드, Nginx로 서빙)
백엔드 (BE) | Spring Boot (JAR 실행, /api)
AI 서버 | Python FastAPI (/ai)
데이터베이스 (DB) | Postgresql (postgres db) – EC2 내부 로컬 DB


## 2. 도메인 및 라우팅

### 2-1 DNS 설정

### 2-2 Nginx 설정

```jsx
sudo nano /etc/nginx/sites-available/default
```

```
server {
    listen 80;
    server_name moa.com www.moa.com;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
    }

    location /ai/ {
        proxy_pass http://localhost:5000/;
        proxy_set_header Host $host;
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

### 배포 방법

1. 

## 4. 백엔드 배포 (Spring Boot)
### 빌드

```jsx
cd backend/
./gradlew clean build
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
      ddl-auto: update
    database-platform: org.hibernate.dialect.MySQL8Dialect
```

### **EC2 업로드 및 systemd 등록**

```jsx
scp build/libs/app.jar ubuntu@<EC2-IP주소>:/home/ubuntu/
```

```jsx
sudo nano /etc/systemd/system/backend.service
```

```jsx
[Unit]
Description=Spring Boot Backend
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/app.jar
Restart=always

[Install]
WantedBy=multi-user.target
```

## 5. DB 배포

### **설치 및 초기 설정**

```jsx
sudo apt install mysql-server
sudo mysql_secure_installation
```

### **DB 생성**

```jsx
CREATE DATABASE moa_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dev_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON moa_db.* TO 'dev_user'@'localhost';
```

## 6. AI 서버 배포 (FastAPI)

```jsx
from fastapi import FastAPI
import mysql.connector

app = FastAPI()

@app.get("/ai/ping")
def ping():
    return {"status": "ok"}

@app.get("/ai/log")
def log_model_usage():
    conn = mysql.connector.connect(
        host="localhost",
        user="dev_user",
        password="password",
        database="moa_db"
    )
    cursor = conn.cursor()
    cursor.execute("INSERT INTO ai_logs (message) VALUES ('used')")
    conn.commit()
    cursor.close()
    conn.close()
    return {"result": "logged"}
```

### **requirements.txt**

```jsx
fastapi
uvicorn
mysql-connector-python
```

### **배포 및 서비스 등록**

```jsx
scp -r ai-server/ ubuntu@<EC2-IP주소>:/home/ubuntu/
cd /home/ubuntu/ai-server
pip3 install -r requirements.txt
```

```jsx
sudo nano /etc/systemd/system/aiservice.service
```

```jsx
[Unit]
Description=AI Service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/ai-server
ExecStart=/usr/bin/python3 -m uvicorn app:app --host 0.0.0.0 --port 5000
Restart=always

[Install]
WantedBy=multi-user.target
```

```jsx
sudo systemctl daemon-reexec
sudo systemctl enable aiservice
sudo systemctl start aiservice
```

## 7. 최종 점검 체크리스트

항목 | 내용
-- | --
도메인 접속 | https://moa.com 접속 확인
SSL | 인증서 정상 적용 및 HTTPS 리다이렉션 확인
API 응답 | /api, /ai 경로 테스트
DB 연동 | 백엔드 및 AI 서버 DB 접근 테스트
로그 확인 | journalctl -u backend, aiservice, /var/log/nginx
백업 | mysqldump 통한 정기 백업 고려
모니터링 | CloudWatch 및 시스템 내부 로그 (/var/log/nginx) 확인


# 5. 추가논의 사항

### 1. CI/CD 계획

### 2.

(추가예정)

### 2. (추가예정)

> 📌 본 페이지는 2025년 4월 22일에 마지막으로 업데이트되었습니다.
>