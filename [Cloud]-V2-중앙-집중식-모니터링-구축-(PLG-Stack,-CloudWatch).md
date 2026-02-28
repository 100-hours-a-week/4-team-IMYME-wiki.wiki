# 1. 개요

## 1.1 문서 목적

본 문서는 MINE V2 인프라 확장 이후 재설계한 중앙 집중식 모니터링 체계를 정리한 문서이다.

- V1 단일 인스턴스 환경에서의 모니터링 경험을 기반으로
- 멀티 인스턴스 + ASG + ALB 환경에 맞는 모니터링 체계를 재구성하였다.
- 또한 팀원들이 대시보드를 동일한 기준으로 해석하고 활용할 수 있도록, 지표/로그 확인 방법을 정리한다.

> [V1 단일 인스턴스 모니터링 문서 보러가기](https://github.com/100-hours-a-week/4-team-IMYME-wiki/wiki/%5BCloud%5D--%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%ED%8C%8C%EC%95%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EA%B5%AC%EC%B6%95)

## 1.2 V2 모니터링 대상 구성(요약)

```
                              Internet
                                  │
                ┌─────────────────┴─────────────────┐
                │                                   │
      ┌─────────▼─────────┐           ┌────────────▼────────────┐
      │   ALB (Release)   │           │       ALB (Prod)        │
      └─────────┬─────────┘           └────────────┬────────────┘
                │                                   │
      ┌─────────┴───────────────────────────────────┴─────────┐
      │                Private Subnets (Multi-AZ)              │
      │  ┌───────────────────────┐  ┌───────────────────────┐  │
      │  │          AZ1          │  │         AZ2           │  │
      │  │                       │  │                       │  │
      │  │  BE: 1 ~ 3대           │  │  BE: 1 ~ 3대          │  │
      │  │  FE: 1 ~ 3대           │  │  FE: 1 ~ 3대          │  │
      │  │  AI: 1 ~ 3대           │  │  AI: 1 ~ 3대          │  │
      │  │  Monitor 서버          │  │                       │  │
      │  └───────────────────────┘  └───────────────────────┘  │
      └─────────────────────────────────────────────────────────┘
                                  │
      ┌─────────────────────────────────────────────────────────┐
      │                      Data Subnets                       │
      │                                                         │
      │   - RDS (PostgreSQL)                                    │
      │   - ElastiCache (Redis)                                 │
      │   - Amazon MQ (RabbitMQ)                                │
      │                                                         │
      └─────────────────────────────────────────────────────────┘
```

- Release/Prod는 동일한 구성으로 분리 운영하며, 각 서비스(BE/FE/AI)는 ASG로 최대 3대까지 자동 확장된다.
- ASG는 인스턴스가 수시로 바뀌므로, Prometheus는 EC2 태그 기반 Auto Discovery로 대상 추가/제거를 자동 반영한다.
- Grafana에서는 “단일 서버”가 아니라 “환경(prod/release) + 역할(be/fe/ai)” 기준으로 필터링하여 확인한다.
- 로그는 서버 개별 접속 대신, Alloy가 컨테이너 로그를 Loki로 수집하여 중앙에서 조회한다.
- AI 서버는 커스텀 JSON 메트릭을 제공하므로, json-exporter를 통해 Prometheus 포맷으로 변환해 통합 대시보드에 포함한다.

# 2. V2 운영 구조 변화로 달라진 관측 포인트

- V1에서는 단일 인스턴스를 중심으로 상태를 확인했다면, V2에서는 트래픽 진입점(ALB), 자동 확장(ASG), 컨테이너 로그까지 운영 관측 범위가 확장되었다.

## 2.1 MINE 서비스 특성과 모니터링 필요성

1. 실시간 응답이 핵심

   - 음성 → STT → LLM → 피드백 파이프라인에서 지연 발생 시 서비스 핵심 가치 훼손

2. 외부 AI 서비스 의존성

   - Gemini, RunPod 등 외부 API 호출이 핵심 → NAT Gateway 트래픽 상태 실시간 파악 필요

3. 멀티 인스턴스 환경
   - ASG로 BE/FE/AI 최대 3대씩 운영 → 개별 인스턴스 상태 통합 모니터링 필요

## 2.2 ALB(Application Load Balancer) 도입

MINE은 사용자 요청이 최초로 유입되는 단일 진입점으로 ALB를 사용한다

- 애플리케이션 서버를 직접 외부에 노출하지 않아 보안 강화
- Prod/Release 환경별 ALB 분리로 배포 안정성 확보
- Health Check로 장애 인스턴스 자동 제외

→ 모니터링 필요: ALB의 요청 수, 응답 시간, 5xx 에러율을 실시간 추적하여 서비스 장애 조기 감지

## 2.3 ASG(Auto Scaling Group) 도입

V2 PvP/챌린지 모드에서 다수 유저가 동시에 음성 업로드 + AI 피드백 요청:

- BE/FE/AI 각각 ASG로 구성 (Min: 1, Max: 3)
- 멀티 AZ 배치로 가용성 확보
- 트래픽 증가 시 자동 스케일 아웃으로 응답 지연 방지

→ 모니터링 필요: 인스턴스별 CPU/Memory, 요청 처리량 추적으로 스케일링 정책 검증 및 병목 구간 식별

## 2.4 컨테이너 기반 배포

- Frontend (Next.js): 런타임 환경 고정으로 "로컬/CI/운영" 불일치 방지
- Backend (Spring Boot): JDK 버전, 실행 옵션 고정으로 배포 안정성 확보
- AI (FastAPI): STT/LLM 연동은 패키지 버전에 민감, 검증된 이미지로 재현성 확보

→ 모니터링 필요: 컨테이너 로그 중앙 집중화로 장애 원인 특정 및 롤백 판단 근거 확보

# 3. 모니터링 툴 선정

## 3.1 후보 툴 비교

| 항목           | Datadog       | New Relic     | Prometheus+Grafana |
| -------------- | ------------- | ------------- | ------------------ |
| 월 비용 (12대) | $180~372      | $300~         | ~$40 (EC2만)       |
| 로그 수집      | $0.10/GB      | $0.30/GB      | 무료 (Loki)        |
| 인스턴스 추가  | 호스트당 과금 | 호스트당 과금 | 추가 비용 없음     |
| 커스터마이징   | 제한적        | 제한적        | 자유로움           |

## 3.2 MINE 관점에서의 선정 이유

✅ 최종 선정: Prometheus + Grafana + Loki (Self-hosted)

- 비용 효율: 현재 12대 인스턴스 기준, SaaS 대비 월 $140~260 절감
- 확장성: ASG 스케일 아웃 시에도 추가 비용 없음
- 커스터마이징: MINE AI 파이프라인 특화 대시보드 구성 가능
- 로그 통합: Loki로 BE/FE/AI 로그를 환경별(Prod/Release) 분리 조회

## 3.3 모니터링 서버 구성

```yaml
# 모니터링 서버
인스턴스: mine-v2-monitor
타입: t4g.small (2 vCPU, 2GB RAM)
서브넷: mine-subnet-private-1

# 실행 컨테이너
- Prometheus (:9090) - 메트릭 수집/저장
- Grafana (:3000) - 대시보드 시각화
- Loki (:3100) - 로그 집계
```

# 4. 서비스별 모니터링 상황

## 4.1 Backend (Spring Boot)

### 4.1.1 JVM

- JVM(Java Virtual Machine) 상태를 모니터링하는 대시보드로 메모리, GC, 스레드 상태를 확인 가능

<img width="2118" height="1464" alt="Image" src="https://github.com/user-attachments/assets/9d691b58-b3da-4b7d-9eed-1d78bfe7ce3f" />

1. **Heap Memory Usage (힙 메모리 사용량)**

   - 의미: JVM이 사용 중인 힙 메모리 크기
   - 정상 범위: 최대 힙의 70% 이하 유지 권장
   - 주의사항: 지속적으로 증가하면 메모리 누수 의심

   > 문제 해결: 메모리 부족 → 힙 덤프 분석, 메모리 누수 코드 확인, -Xmx 값 조정

2. **GC Pause Time (GC 중단 시간)**

   - 의미: Garbage Collection으로 인한 애플리케이션 중단 시간
   - 정상 범위: 100ms 이하
   - 주의사항: 긴 GC pause는 응답 지연 원인

3. **Thread Count (스레드 수)**

   - 의미: JVM에서 실행 중인 스레드 개수
   - 정상 범위: 트래픽 증가와 함께 완만하게 변동하는 수준 (평소 패턴을 기준으로 이상치 탐지)
   - 주의사항: 트래픽이 없는데도 스레드 수가 지속 증가하면 외부 API 대기, DB 대기, 스레드 누수 가능성이 있다

### 4.1.2 api 응답 속도

- Spring Boot 애플리케이션의 HTTP 요청/응답 메트릭을 모니터링하는 대시보드

<img width="2234" height="1418" alt="Image" src="https://github.com/user-attachments/assets/51340ebb-73b5-4516-a5bd-f79f707aab7f" />

1. **Total Requests (총 요청 수)**

   - 의미: 선택한 기간 동안 서버가 받은 총 HTTP 요청 수
   - 정상 범위: 정해진 숫자보다 "평소 대비 급증/급감"이 핵심이며, 릴리즈 직후/이벤트성 트래픽은 별도 기준으로 본다.
   - 주의사항: 급격한 증가 시 비정상 트래픽 또는 특정 기능 사용 급증 가능

   > 요청 급증 시 → ALB 연결 제한 확인, 서버 스케일 아웃 검토

2. **Total Exceptions (5xx 에러 수)**

   - 의미: 서버 내부 오류(500번대) 발생 횟수
   - 정상 범위: 0에 가까울수록 좋음
   - 주의사항: 1개라도 발생하면 로그 확인 필요

   > 문제 해결: Exception 발생 시 → BE Logs 대시보드에서 에러 로그 확인, DB 연결 풀 상태 점검, OOM 여부 확인

3. **Requests Count (URI별 요청 수)**

   - 의미: 각 API 엔드포인트별 요청 횟수
   - 활용: 어떤 API가 가장 많이 호출되는지 파악
   - 주의사항: 특정 URI에 요청 집중 시 캐싱 적용 검토

4. **Requests Average Duration (평균 응답 시간)**

   - 의미: HTTP 요청 처리에 걸린 평균 시간 (초 단위)
   - 정상 범위: API 성격에 따라 다르며, MINE에서는 아래처럼 3개 그룹으로 나눠 본다.
     - 일반 조회/인증 API: 수백 ms 수준
     - 파일 업로드/처리 트리거 API: 수 초까지 허용(네트워크/스토리지 영향)
     - AI 피드백 연동 API: 외부 호출 포함으로 더 길어질 수 있으므로 p95 기준으로 추세를 본다
   - 주의사항: 1초 초과 시 성능 최적화 필요

   > 문제 해결: 응답 느림 → DB 쿼리 최적화, N+1 문제 확인, 외부 API 호출 시간 점검

5. **Request Per Sec (초당 요청 수)**

   - 의미: 1초당 처리하는 요청 수 (RPS/TPS)
   - 정상 범위: 인스턴스 스펙과 API 유형에 따라 다르므로, 현재 운영 기준값(평시/피크)을 baseline으로 잡고 deviation(편차)을 감지
   - 활용: 서버 처리량 파악, 부하 테스트 기준

### 4.1.3 Logs

- Backend 애플리케이션 로그를 실시간으로 확인하는 대시보드

<img width="2250" height="1168" alt="Image" src="https://github.com/user-attachments/assets/db1bf5ed-7aee-426b-aee4-5862e99e1593" />

1. **All Logs (전체 로그)**

   - 의미: 모든 레벨의 로그 출력 (DEBUG, INFO, WARN, ERROR)
   - 활용: 요청 흐름 추적, 디버깅

2. **Error Logs (에러 로그)**

   - 의미: ERROR, WARN 레벨 로그만 필터링
   - 활용: 장애 발생 시 빠른 원인 파악
   - 필터 패턴: [ERROR] 또는 [WARN] 포함 로그

3. **Error Count (1h) - 에러 수**

   - 의미: 최근 1시간 동안 발생한 에러 로그 수
   - 정상 범위: 0에 가까울수록 좋음
   - 색상: 초록(정상) → 노랑(주의) → 빨강(위험)

## 4.2 Frontend (Next.js)

### 4.2.1 성능 지표

- Next.js 애플리케이션의 Web Vitals 성능 지표를 모니터링하는 대시보드로, 사용자 경험(UX) 품질을 측정

<img width="2252" height="1212" alt="Image" src="https://github.com/user-attachments/assets/c9ee866b-aade-4b01-990e-afa58f8cb1fd" />

1. **LCP (Largest Contentful Paint)**

   - 의미: 페이지에서 가장 큰 콘텐츠가 화면에 렌더링되는 시간
   - 정상 범위: 2.5초 이하 (좋음), 4초 이하 (개선 필요), 4초 초과 (나쁨)
   - 측정 대상: 이미지, 비디오, 텍스트 블록 등

   > LCP 개선 방법: <br>
   > • 이미지 최적화 (WebP, lazy loading)<br>
   > • 서버 응답 시간 단축<br>
   > • CSS/JS 번들 크기 최소화<br>
   > • CDN 활용

2. **FID (First Input Delay)**

   - 의미: 사용자의 첫 입력(클릭, 탭)에 브라우저가 반응하는 시간
   - 정상 범위: 100ms 이하 (좋음), 300ms 이하 (개선 필요), 300ms 초과 (나쁨)
   - 중요성: 인터랙션 반응성 측정

   > FID 개선 방법:<br>
   > • JavaScript 실행 시간 줄이기<br>
   > • 긴 작업을 작은 단위로 분할<br>
   > • 불필요한 서드파티 스크립트 제거

3. **CLS (Cumulative Layout Shift)**

   - 의미: 페이지 로딩 중 레이아웃이 얼마나 이동했는지 측정
   - 정상 범위: 0.1 이하 (좋음), 0.25 이하 (개선 필요), 0.25 초과 (나쁨)
   - 영향: 사용자가 잘못된 버튼을 클릭하는 원인

   > CLS 개선 방법:<br>
   > • 이미지/비디오에 크기 속성 명시 (width, height)<br>
   > • 동적 콘텐츠 로딩 시 공간 예약<br>
   > • 웹폰트 FOUT/FOIT 방지

4. **TTFB (Time To First Byte)**

   - 의미: 브라우저가 서버로부터 첫 바이트를 받는 시간
   - 정상 범위: 800ms 이하
   - 영향: 서버 응답 속도, 네트워크 지연

5. **FCP (First Contentful Paint)**

   - 의미: 첫 번째 콘텐츠가 화면에 렌더링되는 시간
   - 정상 범위: 1.8초 이하 (좋음)
   - 차이점: LCP는 가장 큰 콘텐츠, FCP는 첫 콘텐츠

### 4.2.2 로그

<img width="1497" height="795" alt="Image" src="https://github.com/user-attachments/assets/5677fc05-c3a5-4b97-8c32-0b2576ce177f" />

1. **All Logs (전체 로그)**

   - 의미: FE 서버의 모든 로그 출력
   - 활용: 전체 동작 흐름 파악, 디버깅

2. **Error Logs (에러 로그)**

   - 의미: error, warn, fail, exception 키워드 포함 로그
   - 활용: 클라이언트/SSR 에러 추적

3. **Log Rate / Error Rate**

   - 의미: 분당 로그 발생량 추이
   - 활용: 트래픽 패턴 파악, 에러 급증 감지

4. **Error/Warning Count (1h)**

   - 의미: 최근 1시간 에러/경고 로그 수
   - 색상: 초록(0~10) → 노랑(10~50) → 빨강(50+)

## 4.3 AI Server (FastAPI)

### 4.3.1 지표

- AI 서버(FastAPI)의 시스템 리소스와 요청 처리 메트릭을 모니터링하는 대시보드

<img width="2256" height="1268" alt="Image" src="https://github.com/user-attachments/assets/d0146367-aa82-43e0-a803-f97cedd4c882" />

1. **CPU Usage (CPU 사용률)**

   - 의미: AI 서버의 CPU 사용 비율
   - 정상 범위: 70% 이하 유지 권장
   - 주의사항: 지속적 80% 이상 시 스케일업/아웃 검토

   > CPU 과부하 시:<br>
   > • AI 모델 추론 배치 크기 조정 <br>
   > • 동시 요청 수 제한<br>
   > • GPU 가속 활용 검토

2. **Memory Usage (메모리 사용률)**

   - 의미: 서버 메모리 사용 비율
   - 정상 범위: 80% 이하 유지 권장
   - 주의사항: AI 모델 로딩 시 메모리 급증 정상

   > 메모리 부족 시:<br>
   > • 모델 최적화 (quantization)<br>
   > • 불필요한 캐시 정리<br>
   > • 인스턴스 메모리 증설

3. **Request Duration (요청 처리 시간)**

   - 의미: AI API 요청 처리에 걸린 시간
   - 정상 범위: 오디오 길이(초)와 요청 유형(STT/피드백)에 비례해 변동. 따라서 평균보다 p95/p99 추세를 우선 확인.
   - 주의사항: 평균은 정상인데 p95만 튀면 일부 요청(긴 오디오/외부 API 지연)이 병목일 가능성이 높다.

4. **Request Rate (요청 비율)**

   - 의미: 초당 또는 분당 AI API 호출 횟수
   - 활용: 트래픽 패턴 파악, 용량 계획 수립

### 4.3.2 로그

- AI 서버(FastAPI)의 요청/응답 로그를 실시간으로 확인하는 대시보드

<img width="2256" height="1198" alt="Image" src="https://github.com/user-attachments/assets/859a90c1-79b7-4db4-a55e-8c728c52bc4f" />

1. **All Logs (전체 로그)**

   - 의미: AI 서버의 모든 HTTP 요청/응답 로그
   - 활용: 요청 흐름 추적, API 호출 확인

2. **Error Logs (4xx/5xx)**

   - 의미: HTTP 4xx(클라이언트 에러), 5xx(서버 에러) 응답만 필터링
   - 필터 패턴: HTTP 상태 코드가 400~599인 로그
   - 활용: API 오류 원인 분석

3. **Request Rate by Status**

   - 의미: HTTP 상태 코드별 요청 비율 추이
   - 활용: 200(성공) vs 에러 비율 모니터링
   - 주의사항: 4xx/5xx 비율 급증 시 즉시 확인

4. **Error Count (1h)**

   - 의미: 최근 1시간 동안 발생한 4xx/5xx 에러 수
   - 색상: 초록(0~10) → 노랑(10~50) → 빨강(50+)
   - 정상 범위: 0에 가까울수록 좋음

## 4.4 DB (PostgreSql)

### 4.4.1 지표

<img width="2360" height="1410" alt="Image" src="https://github.com/user-attachments/assets/4c3f7718-3971-468f-9c5e-57bdd9632971" />

#### 연결 관련 패널

1. **Active Connections (활성 연결 수)**

   - 의미: 현재 DB에 연결된 클라이언트 수
   - 정상 범위: max_connections의 80% 이하
   - 주의사항: 연결 풀 고갈 시 요청 처리 불가

   > 연결 부족 시: <br>
   > • 애플리케이션 커넥션 풀 크기 조정<br>
   > • 유휴 연결 타임아웃 설정 확인<br>
   > • max_connections 파라미터 증가

2. **Idle Connections (유휴 연결 수)**

   - 의미: 연결되어 있지만 작업을 하지 않는 연결 수
   - 주의사항: 너무 많으면 연결 자원 낭비

#### 쿼리 성능 패널

1. **Transactions Per Second (TPS)**

   - 의미: 초당 처리되는 트랜잭션 수
   - 활용: DB 처리량 측정, 용량 계획
   - 정상 범위: 트래픽과 함께 자연스럽게 변동
   - 주의사항: TPS는 높은데 Rows Returned가 급증하거나, Active Connections가 동시에 증가하면 느린 쿼리/인덱스 부재 가능성

2. **Rows Fetched/Returned**

   - 의미: 쿼리로 조회된 행 수
   - 주의사항: 비정상적으로 많으면 인덱스 누락 의심

   > 쿼리 성능 저하 시:<br>
   > • EXPLAIN ANALYZE로 실행 계획 확인<br>
   > • 인덱스 추가 검토<br>
   > • 쿼리 최적화 (불필요한 SELECT \* 제거)

3. **Slow Queries (느린 쿼리)**

   - 의미: 설정된 임계값보다 오래 걸린 쿼리 수
   - 정상 범위: 0에 가까울수록 좋음
   - 활용: 성능 개선이 필요한 쿼리 식별

#### 리소스 패널

1. **Database Size (DB 크기)**

   - 의미: 데이터베이스 전체 용량
   - 주의사항: 디스크 용량 한계 도달 전 모니터링

2. **Cache Hit Ratio (캐시 적중률)**

   - 의미: 디스크 대신 메모리(캐시)에서 데이터를 읽은 비율
   - 정상 범위: 99% 이상 권장
   - 주의사항: 낮으면 shared_buffers 증가 검토

   > 캐시 적중률 낮을 때:<br>
   > • shared_buffers 파라미터 증가<br>
   > • 불필요한 데이터 정리 (VACUUM)<br>
   > • 인덱스 최적화

3. **Deadlocks (교착 상태)**

   - 의미: 두 개 이상의 트랜잭션이 서로를 기다리며 멈춘 횟수
   - 정상 범위: 0
   - 주의사항: 발생 시 애플리케이션 트랜잭션 로직 점검

#### 락(Lock) 패널

1. **Locks (잠금 현황)**

   - 의미: 현재 설정된 락의 수와 유형
   - 유형: AccessShare, RowExclusive, AccessExclusive 등
   - 주의사항: 장시간 락 유지 시 병목 발생

   > 락 문제 해결:<br>
   > • pg_locks 뷰로 블로킹 쿼리 확인<br>
   > • 장시간 실행 쿼리 종료 (pg_terminate_backend)<br>
   > • 트랜잭션 범위 최소화

## 4.5 ElastiCache(Redis)

- Redis는 MINE에서 세션 캐싱, Pub/Sub, 기준표 캐싱 등 실시간 데이터 처리에 사용된다.
- Redis 병목은 곧 WebSocket 지연, AI 피드백 지연, DB 부하 증가로 이어질 수 있다.
- 따라서 단일 지표가 아닌 CPU + Memory + Evictions + Connections의 상관관계를 함께 본다.

<img width="2000" height="410" alt="Image" src="https://github.com/user-attachments/assets/140904e7-f617-4783-8673-990ca56ca179" />

#### 리소스 지표

1. **EngineCPUUtilization / CPUUtilization**

   - **EngineCPUUtilization**
     - 의미: Redis 엔진 프로세스가 실제로 사용하는 CPU 비율
   - **CPUUtilization**
     - 의미: 인스턴스 전체 CPU 사용률 (OS 포함)
   - 정상 기준:
     - 일시적 스파이크는 정상
     - **80~90% 이상이 수 분 이상 지속될 경우 위험**
   - 위험 신호:
     - CPU 상승 + 응답 지연 + 타임아웃 발생
     - EngineCPU만 높은 경우 → Redis 명령 과부하
     - 둘 다 높은 경우 → 인스턴스 리소스 부족

2. **FreeableMemory**

   - 의미: 사용 가능한 여유 메모리
   - 정상 기준:
     - 메모리 사용은 증가/감소 반복 가능
     - **100MB 이하로 지속 하락 시 위험 (0.5GiB 인스턴스 기준)**
   - 위험 신호:
     - FreeableMemory ↓ + Evictions 발생
     - 메모리 부족으로 캐시 강제 삭제 시작

3. **Evictions**

   - 의미: TTL 만료가 아닌 **메모리 부족으로 강제 삭제된 키 수**
   - 정상 기준: 0 유지 권장
   - 위험 신호:
     - 지속 증가 시 → 캐시 붕괴(Cache Collapse) 전조
     - HitRate는 높은데 Evictions 발생 → 메모리 부족 구조

#### 트래픽 지표

1. **CurrConnections**

   - 의미: 현재 Redis에 연결된 클라이언트 수
   - 정상 기준: 트래픽과 함께 자연스럽게 변동
   - 위험 신호:
     - 계속 증가하고 내려오지 않음
     - 폭증 후 유지 → 연결 누수 또는 Pub/Sub 병목 가능성

2. **NetworkBytesIn / NetworkBytesOut**

   - 의미: Redis로 들어오고 나가는 데이터 양
   - 정상 기준: 트래픽 패턴과 함께 변동
   - 위험 신호:
     - 네트워크 트래픽 급증 + CPU 상승
     - Pub/Sub 폭증 또는 대용량 키 사용 의심

#### 캐시 효율 지표

1. **CacheHits / CacheMisses**

   - 의미:
     - Hit: Redis에서 바로 반환
     - Miss: 키 없음 → DB 조회 발생
   - 위험 신호:
     - Miss 급증 + DB CPU 상승 → 캐시 무력화
     - Hit 높음 + Evictions 발생 → 메모리 부족 구조

2. **CacheHitRate**

   - 의미: 캐시 효율 비율
   - 기준:
     - 70% 이상 → 정상
     - 50% 이하 → 캐시 전략 재검토 필요

## 4.6 Amazon MQ(RabbitMQ)

- Amazon MQ는 비동기 처리(이벤트, 후처리, AI 요청 등)에 사용된다.
- MQ 병목은 사용자 체감 지연으로 직접 연결되지 않더라도, 백엔드 처리 지연 및 대기열 적체로 이어질 수 있다.
- 핵심은 CPU가 아니라 Backlog(큐 적체 여부) 판단이다.

<img width="2000" height="408" alt="Image" src="https://github.com/user-attachments/assets/ccd5e4ee-d8c0-40f1-8309-be3ed61db750" />

#### 큐 적체 지표

1. **MessageReadyCount**

   - 의미: 소비되지 않고 대기 중인 메시지 수
   - 정상 기준:
     - 증가 후 일정 시간 내 감소
   - 위험 신호:
     - 5~10분 이상 지속 증가
     - 계속 증가하고 내려오지 않음 → 소비 속도 < 생성 속도

2. **MessageUnacknowledgedCount**

   - 의미: 소비는 되었지만 ACK되지 않은 메시지 수
   - 위험 신호:
     - 지속 증가 → 컨슈머 처리 지연
     - 외부 API 지연 또는 DB 병목 가능성

3. **ConsumerCount**

   - 의미: 큐를 소비하는 애플리케이션 수
   - 정상 기준: 설정한 컨슈머 수 유지
   - 위험 신호:
     - 갑자기 감소
     - 0이 되는 경우 → 컨슈머 프로세스 장애

#### 리소스 지표

1. **RabbitMQMemUsed**

   - 의미: 브로커 메모리 사용량
   - 정상 기준:
     - 80% 이하 유지 권장
   - 위험 신호:
     - 80~90% 접근 시 메시지 차단 가능성
     - 메모리 한계 도달 시 성능 급격히 저하

# 5. 모니터링 시스템 구현 상세

## 5.1 모니터링 서버 Docker Compose

- 모니터링 서버에서 Prometheus, Grafana, Loki, PostgreSQL Exporter를 Docker Compose로 실행한다.

```yaml
# docker-compose.yml (모니터링 서버)
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - /opt/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --web.enable-lifecycle
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=<ADMIN_USER>
      - GF_SECURITY_ADMIN_PASSWORD=<PW>
    volumes:
      - grafana_data:/var/lib/grafana
    restart: unless-stopped

  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - loki_data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    restart: unless-stopped
```

### PostgreSQL Exporter (RDS 모니터링)

```yaml
  # docker-compose.yml 계속
  postgres-exporter-release:
    image: prometheuscommunity/postgres-exporter:latest
    container_name: postgres-exporter-release
    ports:
      - "9187:9187"
    environment:
      - DATA_SOURCE_NAME=postgresql://USER:PASS@RDS_ENDPOINT:port/DB?sslmode=require
    restart: unless-stopped

  postgres-exporter-prod:
    image: prometheuscommunity/postgres-exporter:latest
    container_name: postgres-exporter-prod
    ports:
      - "9188:9187"
    environment:
      - DATA_SOURCE_NAME=postgresql://USER:PASS@RDS_ENDPOINT:port/DB?sslmode=require
    restart: unless-stopped

  json-exporter:
    image: prometheuscommunity/json-exporter:latest
    container_name: json-exporter
    ports:
      - "7979:7979"
    volumes:
      - /opt/json_exporter/config.yml:/config.yml
    command: --config.file=/config.yml
    restart: unless-stopped

volumes:
  prometheus_data:
    external: true
  grafana_data:
    external: true
  loki_data:
```

## 5.2 Prometheus 설정 (EC2 Auto Discovery)

- ASG 인스턴스를 자동으로 감지하여 메트릭을 수집한다.
- ec2_sd_configs를 사용해 인스턴스 추가/제거 시 자동 반영된다.

```yaml
# /opt/prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # PostgreSQL Exporter
  - job_name: "postgres_exporter_release"
    static_configs:
      - targets: ["postgres-exporter-release:9187"]
        labels: { env: release, service: db }

  - job_name: "postgres_exporter_prod"
    static_configs:
      - targets: ["postgres-exporter-prod:9187"]
        labels: { env: prod, service: db }

  # Node Exporter (EC2 Auto Discovery)
  - job_name: "node_exporter"
    ec2_sd_configs:
      - region: ap-northeast-2
        port: 9100
    relabel_configs:
      - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
        regex: mine_.+
        action: keep
      - source_labels: [__meta_ec2_private_ip]
        target_label: instance
      - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
        regex: .*-prod
        replacement: prod
        target_label: env
      - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
        regex: .*_fe_.*
        replacement: fe
        target_label: service
```

### Backend 메트릭 수집 (Spring Actuator)

```yaml
# prometheus.yml 계속
- job_name: "app_backend"
  metrics_path: /actuator/prometheus
  ec2_sd_configs:
    - region: ap-northeast-2
      port: 8080
  relabel_configs:
    - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
      regex: mine_.+
      action: keep
    - source_labels: [__meta_ec2_private_ip]
      target_label: instance
    - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
      regex: .*-prod
      replacement: prod
      target_label: env
    - replacement: be
      target_label: service
```

## 5.3 AI 서버 메트릭 수집 (JSON Exporter)

- FastAPI의 커스텀 /metrics 엔드포인트가 JSON 형식이므로, json-exporter를 통해 Prometheus 형식으로 변환한다.

```yaml
# /opt/json_exporter/config.yml
modules:
  ai_metrics:
    headers:
      X-Internal-Secret: YOUR_SECRET_KEY
    metrics:
      - name: ai_latency_avg_ms
        help: Average latency in ms
        path: "{ .latency.avg_ms }"
      - name: ai_latency_p95_ms
        help: P95 latency in ms
        path: "{ .latency.p95_ms }"
      - name: ai_requests_total
        help: Total requests
        path: "{ .throughput.requests_total }"
      - name: ai_rps_60s_avg
        help: Average RPS over 60s
        path: "{ .throughput.rps_60s_avg }"
      - name: ai_cpu_percent
        help: Process CPU percent
        path: "{ .resource_utilization.cpu_percent_process }"
      - name: ai_memory_rss_bytes
        help: Memory RSS bytes
        path: "{ .resource_utilization.memory_rss_bytes }"
```

## 5.4 Grafana Alloy 설정 (로그 수집)

- 각 애플리케이션 서버에서 Grafana Alloy(Promtail 후속)를 실행하여 Docker 컨테이너 로그를 Loki로 전송한다.

### 5.4.1 Alloy 컨테이너 실행

```bash
# 각 애플리케이션 서버에서 실행
docker run -d \
  --name alloy \
  -v /home/ubuntu/alloy/config.alloy:/etc/alloy/config.alloy \
  -v /var/run/docker.sock:/var/run/docker.sock \
  grafana/alloy:latest \
  run --server.http.listen-addr=0.0.0.0:12345 /etc/alloy/config.alloy
```

### 5.4.2 Alloy 설정 파일 (BE Prod 예시)

```hcl
# /home/ubuntu/alloy/config.alloy
# Docker 컨테이너 자동 감지
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

# 레이블 설정 (환경, 서비스 구분)
discovery.relabel "containers" {
  targets = discovery.docker.containers.targets
  rule {
    source_labels = ["__meta_docker_container_name"]
    target_label  = "container"
  }
  rule {
    target_label = "env"
    replacement  = "prod"  # 또는 "release"
  }
  rule {
    target_label = "service"
    replacement  = "be"    # 또는 "fe", "ai"
  }
}

# Docker 로그 수집 → Loki 전송
loki.source.docker "containers" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.relabel.containers.output
  forward_to = [loki.write.loki.receiver]
}

# Loki 엔드포인트 설정
loki.write "loki" {
  endpoint {
    url = "http://<MONITOR_PRIVATE_IP>:3100/loki/api/v1/push"
  }
}
```

## 5.5 서비스 시작 명령어

```bash
# 1. 모니터링 서버에서 실행
cd /home/ubuntu
docker volume create prometheus_data
docker volume create grafana_data
docker-compose up -d

# 2. 각 애플리케이션 서버에서 Alloy 실행
mkdir -p /home/ubuntu/alloy
# config.alloy 파일 생성 (env, service 값 수정)
docker run -d --name alloy \
  -v /home/ubuntu/alloy/config.alloy:/etc/alloy/config.alloy \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --restart unless-stopped \
  grafana/alloy:latest run /etc/alloy/config.alloy

# 3. Prometheus 설정 리로드 (설정 변경 시)
curl -X POST http://localhost:9090/-/reload
```

# 6. 정리

MINE은 음성 기반 AI 학습 플랫폼으로, "즉각적인 피드백"이 서비스의 핵심 가치다. ALB, ASG, 멀티 AZ 구성으로 확장성과 가용성을 확보했으며, 이 인프라를 효과적으로 운영하기 위해 모니터링 시스템을 구축하였다.

핵심 성과는 다음과 같다:

1. 비용 효율: SaaS 대비 월 $140~260 절감, 인스턴스 추가 시 비용 증가 없음

2. 통합 가시성: BE/FE/AI/DB 전 영역을 환경별(Prod/Release)로 분리 조회

3. 빠른 장애 대응: 대시보드에서 즉시 원인 파악, MTTR 단축

4. 데이터 기반 최적화: AI 파이프라인 병목 구간 식별 가능

## 6.1 향후 계획

- 운영 중 이상 징후(지연/오류/리소스 급증)가 반복되는 구간이 확인되면 해당 원인을 설명할 수 있는 지표를 추가한다.
- V2 PvP 모드 대응: 동시 접속자 급증 시나리오 대시보드 추가
- AI 호출 추적: Gemini/RunPod 외부 API 응답 시간 별도 메트릭화
