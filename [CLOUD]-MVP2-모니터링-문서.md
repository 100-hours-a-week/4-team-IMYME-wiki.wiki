<h1>1. 개요</h1>
<h2>1.1 문서 목적</h2>
<p>본 문서는 MINE 서비스의 안정적인 운영을 위해 구축한 모니터링 시스템의 도입 배경, 기술 선정 과정, 구현 내용 및 개선 효과를 정리한 문서입니다.</p>
<h2>1.2 MINE 서비스 소개</h2>
<p>MINE은 음성 녹음과 AI 피드백을 핵심으로 하는 학습 플랫폼입니다. 사용자가 음성으로 학습 내용을 말하면, STT(Speech-to-Text)로 변환 후 LLM(Gemini)이 즉각적인 피드백을 제공합니다.</p>
<p>&lt;aside&gt;
🎯 핵심 가치: &quot;말하면서 공부하고, 즉각적인 AI 피드백을 받는다&quot;
→ 응답 지연 = 사용자 이탈로 직결되는 서비스 특성</p>
<p>&lt;/aside&gt;</p>
<h2>1.3 목차</h2>
<ol>
<li>개요</li>
<li>모니터링 도입 이유</li>
<li>모니터링 툴 선정 (가격)</li>
<li>서비스별 모니터링 상황</li>
<li>개선 효과</li>
<li>결론</li>
</ol>
<h2>1.4 VPC 멀티 인스턴스 환경 구성</h2>
<h3>VPC 구성</h3>

VPC | CIDR | 용도
-- | -- | --
mine_mvp1_vpc | 10.0.0.0/16 | 메인 서비스 VPC


<h2>6.2 AI 파이프라인 병목 식별</h2>
<ul>
<li>AI 서버의 http_request_duration_seconds로 외부 AI 호출 시간 추적</li>
<li>Backend API별 응답 시간으로 presigned URL 발급 지연 확인</li>
<li>데이터 기반으로 병목 구간 분석 가능</li>
</ul>
<h2>6.3 멀티 인스턴스 통합 관리</h2>
<ul>
<li>12대 인스턴스 상태를 단일 대시보드에서 확인</li>
<li>ASG 스케일 아웃 시 새 인스턴스 자동 메트릭 수집</li>
<li>인스턴스별 또는 평균 지표 선택 조회 가능</li>
</ul>
<h1>7. 결론</h1>
<p>MINE은 음성 기반 AI 학습 플랫폼으로, &quot;즉각적인 피드백&quot;이 서비스의 핵심 가치입니다. ALB, ASG, 멀티 AZ 구성으로 확장성과 가용성을 확보했으며, 이 인프라를 효과적으로 운영하기 위해 모니터링 시스템을 구축했습니다.</p>
<p>&lt;aside&gt;
🎯 핵심 성과:</p>
<p>1️⃣ 비용 효율: SaaS 대비 월 $140~260 절감, 인스턴스 추가 시 비용 증가 없음</p>
<p>2️⃣ 통합 가시성: BE/FE/AI/DB 전 영역을 환경별(Prod/Release)로 분리 조회</p>
<p>3️⃣ 빠른 장애 대응: SSH 없이 대시보드에서 즉시 원인 파악, MTTR 단축</p>
<p>4️⃣ 데이터 기반 최적화: AI 파이프라인 병목 구간 식별</p>
<p>&lt;/aside&gt;</p>
<h2>7.1 향후 계획</h2>
<ul>
<li>알림 규칙 고도화: CPU 80%+, 5xx 에러 발생 시 Slack/Discord 알림</li>
<li>V2 PvP 모드 대응: 동시 접속자 급증 시나리오 대시보드 추가</li>
<li>AI 호출 추적: Gemini/RunPod 외부 API 응답 시간 별도 메트릭화</li>
</ul>
<!-- notionvc: 4ef034cb-bc88-404c-a08a-7b33bc0fe058 --># 1. 개요

## 1.1 문서 목적

본 문서는 MINE 서비스의 안정적인 운영을 위해 구축한 모니터링 시스템의 도입 배경, 기술 선정 과정, 구현 내용 및 개선 효과를 정리한 문서입니다.

## 1.2 MINE 서비스 소개

MINE은 음성 녹음과 AI 피드백을 핵심으로 하는 학습 플랫폼입니다. 사용자가 음성으로 학습 내용을 말하면, STT(Speech-to-Text)로 변환 후 LLM(Gemini)이 즉각적인 피드백을 제공합니다.

<aside>
🎯 핵심 가치: "말하면서 공부하고, 즉각적인 AI 피드백을 받는다"
→ 응답 지연 = 사용자 이탈로 직결되는 서비스 특성

</aside>

## 1.3 목차

1. 개요
2. 모니터링 도입 이유
3. 모니터링 툴 선정 (가격)
4. 서비스별 모니터링 상황
5. 개선 효과
6. 결론

## 1.4 VPC 멀티 인스턴스 환경 구성

### VPC 구성

| VPC | CIDR | 용도 |
| --- | --- | --- |
| mine_mvp1_vpc | 10.0.0.0/16 | 메인 서비스 VPC |

### 서브넷 구조

| 서브넷 | CIDR | AZ | 용도 |
| --- | --- | --- | --- |
| mine-subnet-public-1 | 10.0.1.0/24 | 2d | 퍼블릭 (ALB, NAT) |
| mine-subnet-public-2 | 10.0.2.0/24 | 2c | 퍼블릭 (ALB, NAT) |
| mine-subnet-private-1 | 10.0.3.0/25 | 2d | 프라이빗 (앱 서버) |
| mine-subnet-private-2 | 10.0.4.0/25 | 2c | 프라이빗 (앱 서버) |
| mine-subnet-db-1/2 | 10.0.5~6.0/25 | 2d/2c | DB 전용 |

### Auto Scaling Groups 예시 (Prod 환경)

| ASG | Min/Desired/Max | 인스턴스 IP (AZ-2d) | 인스턴스 IP (AZ-2c) |
| --- | --- | --- | --- |
| BE (Prod) | 0 / 2 / 3 | 10.0.3.101 | 10.0.4.108 |
| FE (Prod) | 0 / 2 / 3 | 10.0.3.24 | 10.0.4.104 |
| AI (Prod) | 0 / 2 / 3 | 10.0.3.49 | 10.0.4.126 |

### Auto Scaling Groups 예시(Release 환경)

| ASG | Min/Desired/Max | 인스턴스 IP (AZ-2d) | 인스턴스 IP (AZ-2c) |
| --- | --- | --- | --- |
| BE (Release) | 0 / 2 / 3 | 10.0.3.28 | 10.0.4.49 |
| FE (Release) | 0 / 2 / 3 | 10.0.3.6 | 10.0.4.89 |
| AI (Release) | 1 / 2 / 3 | 10.0.3.94 | 10.0.4.44 |

### 아키텍처 다이어그램

```
                              Internet
                                  │
                ┌─────────────────┴─────────────────┐
                │                                   │
      ┌─────────▼─────────┐           ┌────────────▼────────────┐
      │  ALB (Release)    │           │     ALB (Prod)          │
      └─────────┬─────────┘           └────────────┬────────────┘
                │                                   │
      ┌─────────┴───────────────────────────────────┴─────────┐
      │                  Private Subnets (Multi-AZ)            │
      │  ┌───────────────────────┐  ┌───────────────────────┐  │
      │  │  AZ: ap-northeast-2d  │  │  AZ: ap-northeast-2c  │  │
      │  │  (10.0.3.0/25)        │  │  (10.0.4.0/25)        │  │
      │  │  BE: .101/.28         │  │  BE: .108/.49         │  │
      │  │  FE: .24/.6           │  │  FE: .104/.89         │  │
      │  │  AI: .49/.94          │  │  AI: .126/.44         │  │
      │  │  Monitor: .54         │  │                       │  │
      │  └───────────────────────┘  └───────────────────────┘  │
      └────────────────────────────────────────────────────────┘
                │                                   │
      ┌─────────┴───────────────────────────────────┴─────────┐
      │  DB Subnets: RDS Release / RDS Prod (PostgreSQL)       │
      └────────────────────────────────────────────────────────┘
```

# 2. 모니터링 도입 이유

## 2.1 MINE 서비스 특성과 모니터링 필요성

<aside>
⚡ 1️⃣ 실시간 응답이 핵심
음성 → STT → LLM → 피드백 파이프라인에서 지연 발생 시 서비스 핵심 가치 훼손

2️⃣ 외부 AI 서비스 의존성
Gemini, RunPod 등 외부 API 호출이 핵심 → NAT Gateway 트래픽 상태 실시간 파악 필요

3️⃣ 멀티 인스턴스 환경
ASG로 BE/FE/AI 각 2대씩 운영 → 개별 인스턴스 상태 통합 모니터링 필요

</aside>

## 2.2 ALB(Application Load Balancer) 도입과 모니터링

MINE은 사용자 요청이 최초로 유입되는 단일 진입점으로 ALB를 사용합니다:

- 애플리케이션 서버를 직접 외부에 노출하지 않아 보안 강화
- Prod/Release 환경별 ALB 분리로 배포 안정성 확보
- Health Check로 장애 인스턴스 자동 제외

→ 모니터링 필요: ALB의 요청 수, 응답 시간, 5xx 에러율을 실시간 추적하여 서비스 장애 조기 감지

## 2.3 ASG(Auto Scaling Group) 도입과 모니터링

V2 PvP/챌린지 모드에서 다수 유저가 동시에 음성 업로드 + AI 피드백 요청:

- BE/FE/AI 각각 ASG로 구성 (Min: 0~1, Desired: 2, Max: 3)
- 멀티 AZ(ap-northeast-2c, 2d) 배치로 가용성 확보
- 트래픽 증가 시 자동 스케일 아웃으로 응답 지연 방지

→ 모니터링 필요: 인스턴스별 CPU/Memory, 요청 처리량 추적으로 스케일링 정책 검증 및 병목 구간 식별

## 2.4 컨테이너 기반 배포와 모니터링

- Frontend (Next.js SSR): 런타임 환경 고정으로 "로컬/CI/운영" 불일치 방지
- Backend (Spring Boot): JDK 버전, 실행 옵션 고정으로 배포 안정성 확보
- AI (FastAPI): STT/LLM 연동은 패키지 버전에 민감, 검증된 이미지로 재현성 확보

→ 모니터링 필요: 컨테이너 로그 중앙 집중화로 장애 원인 특정 및 롤백 판단 근거 확보

# 3. 모니터링 툴 선정 (가격)

## 3.1 후보 툴 비교

| 항목 | Datadog | New Relic | Prometheus+Grafana |
| --- | --- | --- | --- |
| 월 비용 (12대) | $180~372 | $300~ | ~$40 (EC2만) |
| 로그 수집 | $0.10/GB | $0.30/GB | 무료 (Loki) |
| 인스턴스 추가 | 호스트당 과금 | 호스트당 과금 | 추가 비용 없음 |
| 커스터마이징 | 제한적 | 제한적 | 자유로움 |

## 3.2 MINE 관점에서의 선정 이유

<aside>
✅ 최종 선정: Prometheus + Grafana + Loki (Self-hosted)

</aside>

- 비용 효율: 현재 12대 인스턴스 기준, SaaS 대비 월 $140~260 절감
- 확장성: ASG 스케일 아웃 시에도 추가 비용 없음
- 커스터마이징: MINE AI 파이프라인 특화 대시보드 구성 가능
- 로그 통합: Loki로 BE/FE/AI 로그를 환경별(Prod/Release) 분리 조회

## 3.3 모니터링 서버 구성

```yaml
# 모니터링 서버
인스턴스: mine-mvp2-moniter (10.0.3.54)
타입: t4g.small (2 vCPU, 2GB RAM)
서브넷: mine-subnet-private-1

# 실행 컨테이너
- Prometheus (:9090) - 메트릭 수집/저장
- Grafana (:3000) - 대시보드 시각화  
- Loki (:3100) - 로그 집계
```

# 4. 서비스별 모니터링 상황

## 4.1 Backend (Spring Boot)

> 지표 설명

[[Backend (BE) 모니터링 대시보드 가이드 (1)](https://www.notion.so/Backend-BE-1-313b5ab3a8c2804e9861e88b02aa4b64?pvs=21)](https://www.notion.so/Backend-BE-1-313b5ab3a8c2804e9861e88b02aa4b64?pvs=21)

### 4.1.1 JVM

![image.png](attachment:9222d5e9-8a25-4a1e-b0ad-7d4087ddae8e:image.png)

### 4.1.2 Logs

![image.png](attachment:a2da57b8-2572-4a5d-9efd-5a3b65e5b986:image.png)

### 4.1.3 api 응답 속도

![image.png](attachment:64c49cfc-ad66-4a16-8089-448a04c68ec3:image.png)

## 4.2 Frontend (Next.js)

> 지표 설명

[[Frontend (FE) 모니터링 대시보드 가이드 (1)](https://www.notion.so/Frontend-FE-1-313b5ab3a8c280eeaaf3f881e062494d?pvs=21)](https://www.notion.so/Frontend-FE-1-313b5ab3a8c280eeaaf3f881e062494d?pvs=21)

### 4.2.1 로그

![image.png](attachment:7b2f267f-ac2c-46fe-8242-54559b3b6607:image.png)

현재 아직 프론트 에러가 관측되어지지 않은 상태

### 4.2.2 성능 지표

![image.png](attachment:6738c458-2ecd-415c-8714-2f018de9791a:image.png)

## 4.3 AI Server (FastAPI)

> 지표 설명

[[AI 모니터링 대시보드 가이드 (1)](https://www.notion.so/AI-1-313b5ab3a8c280dea91ed8f50626686a?pvs=21)](https://www.notion.so/AI-1-313b5ab3a8c280dea91ed8f50626686a?pvs=21)

### 4.3.1 로그

![image.png](attachment:55416935-d0bd-4dfb-8d4e-2a25e1c6cc04:image.png)

### 4.3.2 지표

![image.png](attachment:04236bcf-ade1-4db1-b25c-b9cdd65a035b:image.png)

## 4.4 DB (PostgreSql)

> 지표 설명

[[Database (DB) 모니터링 대시보드 가이드 (1)](https://www.notion.so/Database-DB-1-313b5ab3a8c28064bd65d4ffffdd4f34?pvs=21)](https://www.notion.so/Database-DB-1-313b5ab3a8c28064bd65d4ffffdd4f34?pvs=21)

### 4.4.1 지표

![image.png](attachment:352984fc-eee0-4c5b-bc48-0d271d101208:image.png)

# 5. 모니터링 시스템 구현 상세

## 5.1 모니터링 서버 Docker Compose

모니터링 서버(10.0.3.54)에서 Prometheus, Grafana, Loki, PostgreSQL Exporter를 Docker Compose로 실행합니다.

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
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=mineadmin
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
      - DATA_SOURCE_NAME=postgresql://USER:PASS@mine-mvp1-db.xxx.rds.amazonaws.com:5432/DB?sslmode=require
    restart: unless-stopped

  postgres-exporter-prod:
    image: prometheuscommunity/postgres-exporter:latest
    container_name: postgres-exporter-prod
    ports:
      - "9188:9187"
    environment:
      - DATA_SOURCE_NAME=postgresql://USER:PASS@mine-mvp1-db-prod.xxx.rds.amazonaws.com:5432/DB?sslmode=require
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

ASG 인스턴스를 자동으로 감지하여 메트릭을 수집합니다. ec2_sd_configs를 사용해 인스턴스 추가/제거 시 자동 반영됩니다.

```yaml
# /opt/prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # PostgreSQL Exporter
  - job_name: 'postgres_exporter_release'
    static_configs:
      - targets: ['postgres-exporter-release:9187']
        labels: {env: release, service: db}

  - job_name: 'postgres_exporter_prod'
    static_configs:
      - targets: ['postgres-exporter-prod:9187']
        labels: {env: prod, service: db}

  # Node Exporter (EC2 Auto Discovery)
  - job_name: 'node_exporter'
    ec2_sd_configs:
      - region: ap-northeast-2
        port: 9100
    relabel_configs:
      - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
        regex: mine_mvp1_.+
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
  - job_name: 'app_backend'
    metrics_path: /actuator/prometheus
    ec2_sd_configs:
      - region: ap-northeast-2
        port: 8080
    relabel_configs:
      - source_labels: [__meta_ec2_tag_aws_autoscaling_groupName]
        regex: mine_mvp1_be_.+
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

FastAPI의 커스텀 /metrics 엔드포인트가 JSON 형식이므로, json-exporter를 통해 Prometheus 형식으로 변환합니다.

```yaml
# /opt/json_exporter/config.yml
modules:
  ai_metrics:
    headers:
      X-Internal-Secret: YOUR_SECRET_KEY
    metrics:
      - name: ai_latency_avg_ms
        help: Average latency in ms
        path: '{ .latency.avg_ms }'
      - name: ai_latency_p95_ms
        help: P95 latency in ms
        path: '{ .latency.p95_ms }'
      - name: ai_requests_total
        help: Total requests
        path: '{ .throughput.requests_total }'
      - name: ai_rps_60s_avg
        help: Average RPS over 60s
        path: '{ .throughput.rps_60s_avg }'
      - name: ai_cpu_percent
        help: Process CPU percent
        path: '{ .resource_utilization.cpu_percent_process }'
      - name: ai_memory_rss_bytes
        help: Memory RSS bytes
        path: '{ .resource_utilization.memory_rss_bytes }'
```

## 5.4 Grafana Alloy 설정 (로그 수집)

각 애플리케이션 서버에서 Grafana Alloy(Promtail 후속)를 실행하여 Docker 컨테이너 로그를 Loki로 전송합니다.

### Alloy 컨테이너 실행

```bash
# 각 애플리케이션 서버에서 실행
docker run -d \
  --name alloy \
  -v /home/ubuntu/alloy/config.alloy:/etc/alloy/config.alloy \
  -v /var/run/docker.sock:/var/run/docker.sock \
  grafana/alloy:latest \
  run --server.http.listen-addr=0.0.0.0:12345 /etc/alloy/config.alloy
```

### Alloy 설정 파일 (BE Prod 예시)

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
    url = "http://10.0.3.54:3100/loki/api/v1/push"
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

<aside>
💡 핵심 포인트:

• ec2_sd_configs: ASG 인스턴스 자동 감지로 스케일 아웃 시 수동 설정 불필요
• relabel_configs: ASG 이름에서 env(prod/release), service(be/fe/ai) 자동 추출
• Grafana Alloy: Docker 소켓 마운트로 컨테이너 로그 자동 수집
• JSON Exporter: FastAPI 커스텀 메트릭을 Prometheus 형식으로 변환

</aside>

# 6. 개선 효과

## 6.1 장애 대응 시간 단축

| 항목 | 도입 전 | 도입 후 |
| --- | --- | --- |
| 장애 인지 | 사용자 제보 (수분~수십분) | 실시간 대시보드 (수초) |
| 원인 파악 | 각 인스턴스 SSH 접속 (30분~) | 통합 로그 검색 (5분 이내) |
| 환경별 비교 | 수동 확인 필요 | Prod/Release 대시보드 전환 |

## 6.2 AI 파이프라인 병목 식별

- AI 서버의 http_request_duration_seconds로 외부 AI 호출 시간 추적
- Backend API별 응답 시간으로 presigned URL 발급 지연 확인
- 데이터 기반으로 병목 구간 분석 가능

## 6.3 멀티 인스턴스 통합 관리

- 12대 인스턴스 상태를 단일 대시보드에서 확인
- ASG 스케일 아웃 시 새 인스턴스 자동 메트릭 수집
- 인스턴스별 또는 평균 지표 선택 조회 가능

# 7. 결론

MINE은 음성 기반 AI 학습 플랫폼으로, "즉각적인 피드백"이 서비스의 핵심 가치입니다. ALB, ASG, 멀티 AZ 구성으로 확장성과 가용성을 확보했으며, 이 인프라를 효과적으로 운영하기 위해 모니터링 시스템을 구축했습니다.

<aside>
🎯 핵심 성과:

1️⃣ 비용 효율: SaaS 대비 월 $140~260 절감, 인스턴스 추가 시 비용 증가 없음

2️⃣ 통합 가시성: BE/FE/AI/DB 전 영역을 환경별(Prod/Release)로 분리 조회

3️⃣ 빠른 장애 대응: SSH 없이 대시보드에서 즉시 원인 파악, MTTR 단축

4️⃣ 데이터 기반 최적화: AI 파이프라인 병목 구간 식별

</aside>

## 7.1 향후 계획

- 알림 규칙 고도화: CPU 80%+, 5xx 에러 발생 시 Slack/Discord 알림
- V2 PvP 모드 대응: 동시 접속자 급증 시나리오 대시보드 추가
- AI 호출 추적: Gemini/RunPod 외부 API 응답 시간 별도 메트릭화