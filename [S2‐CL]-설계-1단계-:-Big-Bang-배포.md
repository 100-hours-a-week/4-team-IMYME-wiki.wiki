# 1. 서비스 및 사용자 소개

## 1.1 서비스 소개

- MINE : 말하기 기반 AI 학습/코칭 플랫폼
- 말하면서 공부를 하고 피드백을 받는 자기주도적 학습 플랫폼
- 타겟: 개발자 취준생, CS/프레임워크 학습자, 면접·발표 준비생 등 개발 관련 공부를 하고 싶은 사람들

## 1.2 사용자 규모

### 1.2.1 MAU : 142명

- KBT 사람들 + 팀원당 2명씩 = 130명 + 12명 = 142명
- 카카오 로그인을 해야지만 서비스를 이용할 수 있다는 점에서 모두 DAU에 포함할 수 있는 활성유저라고 판단

### 1.2.2 DAU : 57명

#### 1.2.2.1) 사용자 파악

- 말하면서 공부하고 피드백 받는 자기주도적 학습의 루틴 속에서 우리앱을 사용할 것이다. → 루틴 → 고정된 시간대 → 고정 사용자

- 실제 사람들이 공부법에 루틴을 적용하는가? → 40.8%가 적용중이다. ([참고: 논문 (IJSRP)](https://www.ijsrp.org/research-paper-0223/ijsrp-p13405.pdf))
  <img width="562" height="96" alt="image" src="https://github.com/user-attachments/assets/77ed7e28-4a30-4402-b38b-a9488e6808e8" />

- 루틴과 자기주도적 학습의 관계성 → 규칙적 자율학습 습관을 가진 사람은 자기주도학습을 진행할 확률이 높다. ( [참고: Technology and Innovation in Learning, Teaching and Education 책의 출판사 Springer - 세계적으로 인정받는 학술 출판사 ](https://www.researchgate.net/publication/333422083_Students%27_Study_Routines_Learning_Preferences_and_Self-regulation_Are_They_Related)

<img
  width="1246"
  height="276"
  alt="image"
  src="https://github.com/user-attachments/assets/0c546db6-7faf-4ccb-a2d9-18a2e945fa68"
  style="margin-left:40px;"
/>

#### 1.2.2.2) 사용자 분류

- 고정 사용자 → MAU중 우리 서비스를 루틴에 넣어서 사용하는 사용자 → MAU x 0.4 → 57

#### 1.2.2.3) 결론

- 우리 서비스는 DAU를 고정사용자만 고려하므로 57명으로 결정

### 1.2.3 CCU(동시접속자) : 3명

#### 1.2.3.1) 사용 장소에 따른 사용 가능 시간대 : 20~24시 (4h)

- 말하면서 공부를 하는 사용자 → 공간적 제약 → 집 → 퇴근 후나 학교 끝난 시간대 → 20~24시 → 4시간
- 카페와 같이 소음이 있는 곳은 MVP 단계에서 별도의 필터링 기능이 추가되지 않아 고려하기 어렵다고 판단

#### 1.2.3.2) 서비스 사용 시간 (10m)

- 녹음시간 1분
- 피드백 소요 시간 1분
- 피드백 읽는 시간 3분
- 피드백 이해하고 공부하는 시간 최소 5분

#### 1.2.3.3) 결론

- 57(DAU)명이 240분(4시간) 동안 10분씩 사용 → 240 : 10 = 57 : **2.3** → 오차 계산해서 +0.7 = 3 = CCU : 3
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

| 한계점                                                                                                                                 | 개선 방향                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 배포 시 서버에 직접 접속하여 소스 코드를 pull하고 빌드 및 실행을 수동으로 진행해야 하므로, 배포 과정에 개발자의 반복적인 작업이 필요함 | CI/CD 파이프라인 도입을 통해 빌드 및 배포 과정 자동화        |
| 수동 빌드 및 실행 과정에서 명령어 누락이나 실행 순서 오류 등 휴먼 에러 발생 가능성                                                     | 자동화된 배포 절차를 통해 배포 안정성 및 일관성 확보         |
| 빅뱅 배포 특성상 기존 프로세스를 종료한 후 신규 버전을 실행하여, 배포 시 일시적인 서비스 중단이 발생함                                 | Blue-Green 또는 Canary 배포 도입으로 무중단 배포 구조로 개선 |

# 3. 애플리케이션 구성 및 메모리 산정

MVP1 단계에서는 단일 인스턴스 환경에서 모든 애플리케이션를 운영하므로, 비용과 개발 속도를 최적화하기 위해 <br>
먼저 애플리케이션들의 메모리 요구량을 사전에 측정하고 이를 기준으로 클라우드별 인스턴스 후보를 비교·선정하였다.

## 3.1 애플리케이션 구성

| 구분      | 사용기술    |
| --------- | ----------- |
| Backend   | Spring Boot |
| Frontend  | Next.js     |
| AI Server | FastAPI     |
| Database  | PostgreSQL  |

## 3.2 Backend (Spring Boot)

- 메모리 측정 결과
  - 빌드 시 최대 메모리 사용량 : 1,515(빌드 전 메모리)-944(빌드 후 메모리) = 567 MB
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

| 구성 요소 | 메모리 사용량(측정값 반올림)                              |
| --------- | --------------------------------------------------------- |
| OS,SSH 등 | 약 600MB                                                  |
| Backend   | 약 570 MB                                                 |
| Frontend  | 약 610 MB                                                 |
| AI Server | 약 30 MB                                                  |
| Database  | 약 20 MB                                                  |
| 총합      | 약 2.1 GB ( 600MB + 1230 MB + OS 제외한 총합의 오차 20% ) |

- 오차 20% 산정 근거
  - 서버 자원 산정 시 권장되는 20~50% 안전 여유 기준을 참고하여, MVP 단계에 적합한 20% 오차 범위를 적용
  - [참고:server-resource-allocation-best-practices](https://moss.sh/server-management/server-resource-allocation-best-practices/)
- 결론 : MVP1 환경에서 약 2.1GB의 메모리가 필요하므로, 최소 3GB 이상의 메모리를 제공하는 인스턴스를 사용하는 것이 적절하다고 판단

# 4. 클라우드

## 4.1 클라우드 사용이유

MINE 서비스의 1차 배포는 기능 완성도보다 시장성 검증 속도가 중요한 MVP 단계이므로,
이에 따라 인프라는 빠른 구축, 낮은 초기 비용, 구조 변경의 용이성을 우선 고려

- 온프레미스 환경은 서버 준비 및 네트워크 구성에 시간이 소요되어 3주 내 MVP 배포 목표에 부적합

- 초기 사용자 57명, 동시 접속 2~3명 수준으로 온프레미스와 같은 대규모 고정 인프라를 선행 구축하는 것은 비용 대비 활용도가 낮음

- 클라우드 환경 역시 인스턴스 비용이라는 기본적인 고정 비용은 존재하지만,
  온프레미스 대비 초기 비용 부담이 낮고, 서비스 반응에 따라 인스턴스 사양 조정, 아키텍처 확장 또는 축소가 가능하다는 장점 존재

- 특히 MVP 이후 사용자 증가가 확인될 경우, 추가 서버 증설, 네트워크 확장 등을 점진적으로 대응할 수 있어 장기적인 관점에서 리스크가 낮은 선택이라고 판단

위와 같은 이유로, 초기에는 최소 비용으로 빠르게 배포하고, 향후 서비스 확장 가능성을 함께 고려할 수 있는 클라우드 환경을 선택

## 4.2 인프라 인스턴스 비교 : AWS c7i-flex.large

> AWS → 180일 200$ 크레딧 <br> Azure → 30일에 200$ 크레딧<br> GCP → 90일 300$ <br> NCP → 90일 100,000원

| 플랫폼    | 인스턴스 이름  | vCPU | 메모리(GiB) | 시간당 요금(USD) | 월 비용 (USD) | 프리티어 가능 여부 | MVP1 기간중 체감 비용 |
| --------- | -------------- | ---- | ----------- | ---------------- | ------------- | ------------------ | --------------------- |
| AWS(선택) | c7i-flex.large | 2    | 4           | 0.09576          | 68.94         | o                  | 0                     |
| NCP       | c2-g2-h50      | 2    | 4           | 0.069            | 48.16         | o                  | 0                     |
| AWS       | t4g.medium     | 2    | 4           | 0.0416           | 29.95         | x                  | 29.95                 |
| Azure     | B2als_v2       | 2    | 4           | 0.047            | 34.16         | o                  | 0                     |
| Azure     | B2ls_v2        | 2    | 4           | 0.052            | 37.96         | o                  | 0                     |
| GCP       | E2             | 2    | 4           | 0.04             | 32.68         | o                  | 0                     |
| NCP       | Standard-g1    | 2    | 4           | 0.06             | 48.01         | o                  | 0                     |
| GCP       | N1             | 1    | 3.75        | 0.04             | 31.66         | o                  | 0                     |

- 클라우드 플랫폼별 비용 비교 결과, GCP가 가장 저렴한 선택지
- 그러나 MVP1 단계에서는
  - 새로운 클라우드 환경 학습에 따른 시간 소요
  - 수동 배포 및 운영 과정에서 발생할 수 있는 시행착오
  - 장애 발생 시 대응 지연 가능성
    등이 개발 리스크로 작용할 수 있음
- 특히 제한된 기간 내 MVP를 완성해야 하는 상황에서, 월 20~30달러 수준의 인프라 비용 절감보다 실패 확률을 낮추는 것이 더 중요하다고 판단히여 AWS c7i-flex.large를 선택

# 5. 시스템 아키텍처

## 5.1 전체 구성도

<img width="491" height="398" alt="Image" src="https://github.com/user-attachments/assets/ff6041d8-8330-47a2-bde8-94db20d2e992" />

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
  - 낮은 메모리 베이스라인 : 서비스 실행 및 빌드에 메모리를 우선 할당하기 위함

- 웹 서버 비교 요약

|               | Apache HTTP Server                               | Caddy                                         | Nginx                                             | Traefik                                       |
| ------------- | ------------------------------------------------ | --------------------------------------------- | ------------------------------------------------- | --------------------------------------------- |
| 요청처리 방식 | MPM (Multi-Process): 연결당 프로세스/스레드 생성 | 이벤트 루프 (Go 루틴): 가볍고 비동기적인 처리 | 이벤트 기반-비동기 : 적은 자원으로 대량 연결 처리 | 이벤트 루프 (Go 루틴): 가볍고 비동기적인 처리 |
| 특징          | 각 프로세스/스레드는 고정 메모리를 가지고 있음   | HTTPS 자동 발급                               | 적은 메모리로 수만 개의 동시 접속 처리            | 컨테이너 환경 특화                            |
| 팀 숙련도     | 낮음                                             | 낮음                                          | 높음                                              | 낮음                                          |

위 내용을 참고하여 NginX를 선택한 이유는 아래와 같다.

- 기술적 효율성

  - Nginx, Caddy, Traefik 모두 이벤트 기반 비동기 구조로, Apache(MPM 방식) 대비 적은 자원으로 다수의 요청 처리 가능

- 메모리 최적화(단일 인스턴스 환경)

  - Nginx는 Go 기반의 Caddy나 Traefik처럼 런타임이나 가비지 컬렉션(GC)을 위한 추가 메모리가 거의 필요 없음 → 아껴진 메모리를 실제 비즈니스 로직(Spring, FastAPI)에 더 할
  - Apache는 프로세스/스레드 단위의 고정 메모리 사용이 발생하며, Go 기반 웹 서버(Caddy, Traefik)는 GC 및 런타임 오버헤드가 존재

- 팀의 숙련도
  - 팀 내 사용 경험이 있는 웹 서버로, 설정 오류 및 배포 장애 가능성을 줄이고 빠른 문제 대응이 가능

# 6. 배포 절차 설명서

## 6.1 배포 일정

### 6.1.1 배포 주기 및 시간대

1. 배포 주기

- 정기 배포 주기: 주 1회

- 배포 요일: 매주 월요일

- 선택 근거
  - 서비스의 주요 타겟은 개발 취업 준비생 / 주니어 개발자 / 면접 준비생으로, 주중 초반(월요일)에 서비스 사용 빈도가 상대적으로 낮을 것으로 판단
  - 주말 학습 이후 월요일은 학습 리듬을 다시 정비하는 날로, 적극적인 서비스 사용 가능성이 낮음
  - 월요일에 배포함으로써, 주중 전체 기간(월~금)을 안정화 및 모니터링 기간으로 확보 가능

2. 배포 시간대

- 배포 시간: 오전 07:00 ~ 08:00 (KST)

- 선택 근거
  - Big Bang 배포 특성상 리스크가 집중되므로, 가장 안전한 시간대를 선택하여 안정적으로 운영하는것이 목표
  - 서비스 특성상 ‘말하면서 학습’하려면 출근·등교 전 이른 아침 시간대의 사용률은 낮을 것으로 예상
  - 반대로 심야 시간대(새벽)는 취업 준비생·개발자들의 학습 사용 가능성이 높아 서비스 영향도를 최소화하기 위해 선택하지 않음
  - 오전 일찍 배포를 진행함으로써:
    - 오전 중 1차 안정성 확인
    - 오후 시간대에 에러 대응 및 긴급사항 처리
    - 업무 시간 내 팀원 간 소통 원활

## 6.2 사전 환경 세팅

### 6.2.1 DNS 설정

1. 가비아에서 도메인 구매 ([imymemine.kr](https://imymemine.kr))
2. 호스팅 영역 생성
3. EC2의 Elastic IP를 A 레코드로 등록

### 6.2.2 Nginx 설정

1. 서버에 NginX 수동 설치, SSL 인증서 발급(Let's Encrypt)

```jsx
# 1. 시스템 패키지 업데이트
sudo apt update

# 2. nginx 설치
sudo apt install nginx -y

# 3. nginx 실행상태 확인 → 설치하면 자동 실행됨
# 성공 결과 : Active: active (running)
sudo systemctl status nginx

# 4. 실행안되어 있을시에 실행시키고 자동 시작 설정
sudo systemctl start nginx
sudo systemctl enable nginx

# 5. 방화벽(ufw) 확인
sudo ufw status

# 6. UFW를 사용하는 경우, HTTP(80), HTTPS(443) 트래픽을 허용
sudo ufw allow 'Nginx Full'

# 7. SSL 인증서 발급
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d imymemine.kr
```

2. NginX 설정 파일 작성

```
# 1. 기본 설정파일 수정
sudo nano /etc/nginx/sites-available/default

# default 파일 내부 코드
server {
    listen 80;
    server_name imymemine.kr;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name imymemine.kr;

    # SSL 설정 (Let's Encrypt)
    ssl_certificate     /etc/letsencrypt/live/imymemine.kr/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/imymemine.kr/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # 공통 프록시 헤더
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;


    # 백엔드 API
    location /api/ {
        proxy_pass http://localhost:8080/;

    }

    # AI 서버
    location /ai/ {
        proxy_pass http://localhost:8000/;
    }

     # 프론트엔드
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

```

3. 설정 수정 시 reload 적용

```
# 설정 문법 체크
sudo nginx -t
sudo systemctl reload nginx
```

### 6.2.3 DB : PostGreSql

1. DB 설치

```
sudo apt update
sudo apt install -y wget ca-certificates

wget -qO - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /usr/share/keyrings/postgresql.gpg

echo "deb [signed-by=/usr/share/keyrings/postgresql.gpg] http://apt.postgresql.org/pub/repos/apt \
$(lsb_release -cs)-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list

sudo apt update
sudo apt install -y postgresql-16
```

- 최신 버전(PostgreSQL 16)을 설치하려면 공식 저장소 등록 → apt update → 설치 과정을 거쳐야 함.

2. DB 생성

```
# PostgreSQL 접속
sudo -u postgres psql;

# db 생성
CREATE DATABASE mine;

# 사용자 및 비밀번호 설정
CREATE USER admin WITH ENCRYPTED PASSWORD '1234';

```

### 6.2.4 FrontEnd : NextJs

1. Node.js 설치

```
# Node.js 설치 (NodeSource)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 설치 확인
node -v
npm -v

# pnpm 설치
sudo npm i -g pnpm
pnpm -v

# pm2 설치
sudo npm i -g pm2
pm2 -v

```

2. 레포지토리 클론 및 실행 테스트
   > 클론 후에 `.env`가 존재한다는 가정

```
# 클론
git clone https://github.com/100-hours-a-week/4-team-IMYME-fe

# 레포지토리로 이동
cd 4-team-IMYME-fe

# 의존성 설치
npm install

# 정상 실행 테스트
npm run dev

```

### 6.2.5 Backend : SpringBoot

1. OpenJDK 21 설치

```
sudo apt update
sudo apt install -y openjdk-21-jre-headless

```

2. application.yaml 추가(예시)

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mine
    username: admin
    password: 1234
  jpa:
    hibernate:
      ddl-auto: update
    database-platform: org.hibernate.dialect.PostgreSQLDialect

```

2. 레포지토리 클론 및 실행 테스트
   > 클론 후에 `.env`가 존재한다는 가정

```
# 클론
git clone https://github.com/100-hours-a-week/4-team-IMYME-be

# 정상적인 실행을 테스트 하기 위해 빌드 파일 생성
cd ./4-team-IMYME-be
./gradlew clean build -x test

# 빌드된 파일 실행
java -jar build/libs/snapshot.jar
```

### 6.2.6 AI : FastAPI

1. FastApi 설치

```
# FastAPI 설치
pip install fastapi

# ASGI 서버(Uvicorn)도 같이 설치
pip install "uvicorn[standard]"
```

2. 레포지토리 클론 및 실행 테스트

```
# 클론
git clone https://github.com/100-hours-a-week/4-team-IMYME-ai

# 실행 테스트
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

## 6.3 배포

- `./deploy.sh` : bash 파일 형태로 인스턴스 내부에 존재

```bash
#!/bin/bash
set -e  # 에러 발생 시 즉시 중단

# 1. 환경 변수
APP_DIR=/home/ubuntu/imyme
FE_REPO=https://github.com/100-hours-a-week/4-team-IMYME-fe
BE_REPO=https://github.com/100-hours-a-week/4-team-IMYME-be
AI_REPO=https://github.com/100-hours-a-week/4-team-IMYME-ai
LOG_DIR="$APP_DIR/logs"
NOW=$(date +%Y-%m-%d)

# 2. 서비스 중지
echo "=== 기존 서비스 중지 ==="
pkill -f "java -jar" 2>/dev/null || true
pkill -f "uvicorn" 2>/dev/null || true
fuser -k 3000/tcp 2>/dev/null || true

# 3. 디렉토리 생성
mkdir -p "$APP_DIR" "$LOG_DIR"

# 4. 코드 준비
echo "=== 코드 준비 ==="
pull_or_clone() {
    local dir=$1 repo=$2
    if [ -d "$dir" ]; then
        cd $dir && git fetch && git reset --hard origin/main
    else
        git clone --depth 1 $repo $dir
    fi
}

pull_or_clone $APP_DIR/fe $FE_REPO &
pull_or_clone $APP_DIR/be $BE_REPO &
pull_or_clone $APP_DIR/ai $AI_REPO &
wait

# 5. 빌드 (병렬)
echo "=== 빌드 시작 ==="
cd $APP_DIR/fe && npm ci --silent &
cd $APP_DIR/be && ./gradlew bootJar -x test --no-daemon --quiet &
cd $APP_DIR/ai && pip install -q -r requirements.txt &
wait

# 6. Frontend 빌드
echo "=== 프론트엔드 빌드 ==="
cd $APP_DIR/fe && npm run build

# 7. 서비스 실행
echo "=== 서비스 실행 ==="
cd "$APP_DIR/fe" && nohup npm start >> "$LOG_DIR/fe-$NOW.log" 2>&1 &
cd "$APP_DIR/be" && nohup java -jar build/libs/*[!-plain].jar >> "$LOG_DIR/be-$NOW.log" 2>&1 &
cd "$APP_DIR/ai" && nohup uvicorn main:app --host 0.0.0.0 --port 8000 >> "$LOG_DIR/ai-$NOW.log" 2>&1 &


# 8. 헬스체크
echo "=== 헬스체크 ==="
sleep 10
for port in 3000 8080 8000; do
    curl -sf http://localhost:$port > /dev/null && echo "✓ 포트 $port 정상" || echo "✗ 포트 $port 실패"
done

echo "=== 배포 완료 ==="

```

## 6.4 롤백 시나리오

- `./rollback` : Git 코드를 롤백하여 빌드후 재배포하는 bash 파일 형태로 인스턴스 내부에 존재

```
#!/bin/bash
set -e

APP_DIR=/home/ubuntu/imyme
LOG_DIR="$APP_DIR/logs"
NOW=$(date +%Y-%m-%d)

# 1. 롤백할 커밋 수 (기본 1)
ROLLBACK_COUNT=${1:-1}

echo "=== $ROLLBACK_COUNT 커밋 전으로 롤백 ==="

# 2. 서비스 중지
echo "=== 서비스 중지 ==="
pkill -f "java -jar" 2>/dev/null || true
pkill -f "uvicorn" 2>/dev/null || true
fuser -k 3000/tcp 2>/dev/null || true

# 3. 롤백 함수
rollback() {
    local dir=$1 name=$2
    if [ -d "$dir" ]; then
        cd $dir
        echo "[$name] 현재: $(git log --oneline -1)"
        git reset --hard HEAD~$ROLLBACK_COUNT
        echo "[$name] 롤백: $(git log --oneline -1)"
    fi
}

rollback $APP_DIR/fe "FE"
rollback $APP_DIR/be "BE"
rollback $APP_DIR/ai "AI"

# 4. 재빌드 (병렬), requirements.txt 미정
echo "=== 재빌드 ==="
cd $APP_DIR/fe && npm ci --silent &
cd $APP_DIR/be && ./gradlew bootJar -x test --no-daemon --quiet &
cd $APP_DIR/ai && pip install -q -r requirements.txt &
wait

# 5. 프론트엔드 빌드
cd $APP_DIR/fe && npm run build

# 6. 서비스 실행
echo "=== 서비스 실행 ==="
cd "$APP_DIR/fe" && nohup npm start >> "$LOG_DIR/fe-$NOW.log" 2>&1 &
cd "$APP_DIR/be" && nohup java -jar build/libs/*[!-plain].jar >> "$LOG_DIR/be-$NOW.log" 2>&1 &
cd "$APP_DIR/ai" && nohup uvicorn main:app --host 0.0.0.0 --port 8000 >> "$LOG_DIR/ai-$NOW.log" 2>&1 &

# 7. 헬스체크
sleep 10
for port in 3000 8080 8000; do
    curl -sf http://localhost:$port > /dev/null && echo "✓ $port 정상" || echo "✗ $port 실패"
done

echo "=== 롤백 완료 ==="

```

## 6.5 최종 점검 체크리스트

| 항목             | 내용                                      |
| ---------------- | ----------------------------------------- |
| 도메인 접속      | https://mine.com 접속 확인                |
| SSL              | 인증서 정상 적용 및 HTTPS 리다이렉션 확인 |
| API 응답         | /api, /ai 경로 테스트                     |
| DB 연동          | 백엔드 및 AI 서버 DB 접근 테스트          |
| 주요기능 테스트  | 로그인, 음성녹음, 피드백 확인             |
| 로그 & 모니터링  | 시스템 내부 로그 확인(nginx,be,fe,ai)     |
| 릴리즈 노트 작성 | 배포 전 릴리즈 노트 작성 여부 확인        |

# 7. 추가논의 사항

## 7.1 CI/CD 파이프라인 도입

> CI : 코드를 중앙 저장소에 통합하고각 통합 시 자동 빌드와 테스트가 실행되어 코드 품질을 즉시 확인하는 것 <br>
> CD : 검증된 코드가 자동으로 운영 환경에 배포되는 것

### 현재 방식의 문제점

- 현재 테스팅을 목적으로 하는 배포 과정이 없다.
- 현재 테스트의 품질을 확인하는 과정이 존재하지 않는다.
- 현재 서비스를 목적으로 하는 배포가 자동화 되어있지 않아 별도의 일이 들어간다.
- 현재 서비스를 목적으로 하는 배포가 수동이라 오류 가능성이 존재한다.

### 해결방안

- CI/CD 파이프라인을 구축하여 코드 품질 확인 및 통합 그리고 배포를 자동화 시킨다.
- 유닛테스트, 통합 테스트 그리고 E2E 테스트를 CI/CD에 포함하여 코드 품질을 한층 더 강화한다.
- 도커를 사용하여 코드관리가 아닌 실행파일 단위로 롤백을 진행한다.

## 7.2 인프라 구조 개선

### 7.2.1 최대 동시 접속자 : 700명

- 동시접속자가 700명 까지는 서버가 응답을 해주는 것을 확인 → 최대 사용자 700명

### 7.2.2 750명 이상 스파이크

- 동시접속자 750명의 쓰기 9, 읽기 1의 요청이 3초만에 750 달성 → 부하 → 서버가 응답 못하는 상황 → 한계
- CPU 2개가 100%가 된 모습
  ![image.png](https://github.com/user-attachments/assets/555a406a-81cd-44fb-a3dd-2224a9010c73)
- 최대 사용자 750명일 때, Conection reset by peer → 서버가 부하를 버티지 못해 연결을 강제로 끊는 상황
  ![image.png](https://github.com/user-attachments/assets/416d8ed9-b308-42da-ae73-dc7ca6b21a80)
- 결론
  - 동시에 최대로 접속가능한 사용자 : 700명 = 인프라 확장 기준점
