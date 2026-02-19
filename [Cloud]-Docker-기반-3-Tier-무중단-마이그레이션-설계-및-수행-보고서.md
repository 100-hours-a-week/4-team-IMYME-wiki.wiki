# Docker 기반 3-Tier 무중단 마이그레이션 설계 및 수행 보고서

기존 단일 **EC2(Big-Bang 구조)** 로 운영 중이던 서비스를<br>
**Docker 기반 3-Tier 다중 인스턴스 아키텍처** 로 전환하기 위한<br>
무중단 마이그레이션 설계, 테스트, 실제 운영 수행 과정을 정리한 문서이다.<br>

본 마이그레이션의 **핵심 목표** 는 다음과 같다.

- 서비스 중단을 최소화한 상태에서 인프라 구조 전환
- 기존 V1 기능은 유지한 채 실행 환경만 변경
- 장애 발생 시 빠른 **fallback(원복)** 이 가능한 구조 확보
- 이후 V2 기능 확장을 위한 기반 마련

# 1. 마이그레이션 전환 전략

## 1.1 전환 방식: Blue/Green Cutover Strategy

여기서의 Blue/Green은 전통적인 “동일 환경 내 버전 배포” 의미의 Blue/Green 배포가 아니라,

- **서로 다른 아키텍처 환경**
  - Blue: 기존 단일 EC2 인스턴스 환경
  - Green: Docker 기반 3-Tier 다중 인스턴스 환경
- 간 트래픽 전환을 의미한다.

즉, **환경 단위로 전환 및 원복이 가능한 Cutover 전략**으로서 Blue/Green 방식을 활용한다.

### 선택 이유

- 단일 인스턴스 → 다중 인스턴스로 **아키텍처 자체가 변경**
- **DB까지 함께 이전 필요**
- 환경 전체가 바뀌는 작업이므로, 문제 발생 시
  - 빠르게 기존 환경(Blue)으로 되돌릴 수 있어야 함

따라서 점진적 교체(Rolling, Canary)보다 **환경 단위로 전환/원복이 가능한 Blue/Green 방식**이 가장 적합하다고 판단하였다.

## 1.2 무중단 허용 범위 정의

이번 마이그레이션에서의 “무중단”은 다음 기준으로 정의한다.

- Read 요청은 최대한 유지
- Write 요청은 cutover 시점에 **짧은 시간(약 30초 내외- Backend 재기동 시간) 동안 일시 중단 허용**
- 데이터 유실 및 충돌은 **절대 허용하지 않음**
- 장애 발생 시 **수 분 이내 기존 환경으로 원복 가능**

현재 상황에서는 “완전 무중단”보다는 **운영 현실성을 고려한 무중단에 준하는 전환**을 의미한다.

## 1.2 용어 및 환경 정의

이후 설명의 명확성을 위해 다음 용어를 사용한다.

아래 용어들은 **DB, 애플리케이션, 트래픽 이전 전반에서 공통적으로 사용된다.**

| 용어          | 의미                                                   |
| ------------- | ------------------------------------------------------ |
| **VPC1**      | 기존 단일 EC2 인스턴스(Blue)가 속한 VPC                |
| **VPC2**      | Docker 기반 3-Tier 다중 인스턴스(Green)가 구성되는 VPC |
| **Source DB** | VPC1 내부 EC2에 설치된 기존 PostgreSQL                 |
| **Target DB** | VPC2 Private Subnet에 구성되는 RDS PostgreSQL          |

## 1.3 전체 마이그레이션 실행 플로우 요약

본 문서는 **DB → 애플리케이션 → 트래픽 라우팅** 순서로 설계를 설명하지만,

이는 **이해를 돕기 위한 문서 구성 순서**이며 **실제 운영 시 실행 순서와는 다르다.**

실제 운영순서는 아래와 같다.

### Phase 0) Green 구축 (트래픽 0)

- VPC2에 docker-compose로 FE/BE/AI 띄움
- ALB Listener Rule 구성
- **중요**: 이때 Green BE의 DB는 아직 RDS가 아니라 **Source(EC2 DB)** 로 붙게 설정 (VPC Peering으로 접근 가능하게)

### Phase 1) DMS 시작 (트래픽 0)

- DMS Full load (data only) + CDC 시작
- 이때까지도 writer는 **Source(EC2 DB)** 하나만 적용되고 있다.

### Phase 2) Reverse Proxy 대상 전환 (nginx → ALB)

- DNS: 그대로 nginx 가리킴
- nginx upstream: **ALB로 변경**
- 사용자 트래픽은 Green으로 들어감
- **하지만 Green BE는 Source DB를 보니까** write는 여전히 Source에만 발생

### Phase 3) DB Cutover (여기서만 write freeze 발생)

1. **write freeze ON** (nginx에서 POST/PUT/PATCH/DELETE 차단)
2. DMS **lag 0** 확인
3. Green BE의 `.env`를 **RDS endpoint로 변경**
4. `docker compose up -d backend` 또는 backend만 재시작
5. 핵심 플로우 검증(로그인→저장→조회)
6. **write freeze OFF**

### Phase 4) 최종 DNS 전환(nginx 제거 단계)

- DB가 RDS로 확정되고 안정화되면(관찰 0.5~1일 정도)
- Route53의 A 레코드를 **기존 EC2 IP → ALB** 로 변경
- nginx는 일정 기간 유지 후 종료

# 2. DB 마이그레이션

## 2.1 DB 마이그레이션 전략 개요

### 2.1.1 현재 상황

| 구분 | DB(PostGreSQL)                                     |
| ---- | -------------------------------------------------- |
| 기존 | 단일 EC2에 설치된 PostgreSQL(public subnet에 위치) |
| 신규 | RDS로 전환(private subnet에 위치)                  |

### 2.1.1 적용 방식

- **AWS DMS + VPC Peering**

### 2.1.2 구조 요약

- Source DB: 기존 단일 EC2 인스턴스 내부 PostgreSQL
- Target DB: 신규 인프라(VPC2 Private Subnet)의 RDS PostgreSQL
- DMS Replication Instance: VPC2 내부에 배치

Source DB를 **유일한 writer**로 유지한 채 Target DB는 **복제 대상(read-only)** 으로 동기화한다.

### 2.1.3 DMS 선택 이유

- 현재 서비스는 **실 사용자 트래픽이 지속적으로 유입 중**이다.
- PostgreSQL 네이티브 도구인 `pg_dump / pg_restore` 방식은
  - 수동 작업 필요
  - 다운타임이 길어짐
  - 마이그레이션 중 데이터 정합성 관리가 어려움
- PostgreSQL Publish/Subscribe
  - 직접 설정 시 복잡도 높음
  - 운영 리스크 큼
  - 직접 설정하는 DMS와 유사
- DMS
  - Full Load + CDC(Change Data Capture) 지원
  - 서비스 운영 중에도 데이터 동기화 가능
  - Source DB를 유지한 채 이전 가능
  - 같은 리전 기준 비용 부담도 매우 낮음
    - 복제 인스턴스 비용만 나가지만, 현재 데이터가 많이 없어서 작은사양으로 가능하며, 이전 끝나고 fallback 대비 1~2일 후에 종료할 예정이라 거의 비용이 안나간다고 판단
- DMS가 실시간성을 유지하며 이전할 수 있는 가장 안정적인 방식이라고 판단했다.

## 2.2 작업순서

### 2.2.0 사전 체크

1. **VPC CIDR 겹치면 Peering 불가**
   - VPC1 CIDR (예: `172.31.0.0/16`)
   - VPC2 CIDR (예: `10.0.0.0/16`)
   - **겹치면 Peering 자체가 안 됨**

### 2.2.1 VPC Peering 구성 (VPC1 ↔ VPC2)

1. Peering 생성

- AWS 콘솔 → VPC → **Peering connections** → Create peering
  - Requester: VPC2 (DMS/RDS가 있는 쪽)
  - Accepter: VPC1 (EC2가 있는 쪽)
- 반대쪽에서 **Accept** 클릭
- DNS 설정 : 요청,수락자 DNS 활성화
  - vector table 수동 이전을 위해 필요함

1. Route Table 설정 (둘 다 해야 함)
   - VPC2 (DMS가 있는 서브넷의 라우트 테이블)
     - Destination: **VPC1 CIDR**
     - Target: **pcx-xxxx (Peering ID)**
   - VPC1 (EC2가 있는 서브넷의 라우트 테이블)
     - Destination: **VPC2 CIDR**
     - Target: **pcx-xxxx**
2. 보안그룹(SG) 열기
   - VPC1의 EC2(Postgres) SG
     - Inbound: TCP **5432**
     - Source:**VPC2 CIDR**
   - VPC2의 RDS SG
     - Inbound: TCP **5432**
     - Source: **DMS Replication Instance의 SG**

### 2.2.2 RDS(Postgres) 준비 (VPC2 Private Subnet)

#### 1. RDS 생성

- Subnet group: VPC2의 **private subnets**만 포함
- Public access: **No**
- Engine Version - 16.11-R1
- Parameter/Option:
  - RDS에 pgvector 설치
    - MINE은 벡터 연산을 위해 pgvector extension사용함
    - `CREATE EXTENSION IF NOT EXISTS vector;`

#### 2. 스키마 전략

- 스키마 생성: Flyway (Backend)
- 데이터 이관: AWS DMS (Data Only)
- DMS DDL 옵션 비활성화 (`Target table preparation mode: DO NOTHING`)

#### 3. `knowledge_base` Vector DB 수동 이관

- 해당 테이블의 수동 이관 결정과정은 [2.4.3 pgvector 테이블 이관 한계 및 수동 처리](#243-pgvector-테이블-이관-한계-및-수동-처리)에서 확인할 수 있다.

```sql
-- 소스  EC2에서 실행
-- knowledge_base 데이터 덤프
pg_dump -h localhost -U <user> -d mine_project_db -t public.knowledge_base --data-only -f kb.sql
aws s3 cp kb.sql s3://<s3_buket_name>/tmp/kb.sql

-- === VPC2의 백엔드 EC2 접속해서 실행 ===
aws s3 cp s3://<s3_buket_name>/tmp/kb.sql kb.sql

# RDS에서 해당 테이블 트리거 잠시 끄기
PGPASSWORD='pw'
psql "host=<rds_endpoint> port=<port> dbname=<db_name> user=<user> sslmode=require" \
  -c "ALTER TABLE public.knowledge_base DISABLE TRIGGER trg_update_kb_search_vector;"

-- 덤프파일 RDS에 실행시키기
psql "host=<rds_endpoint> port=<port> dbname=<db_name> user=<user> sslmode=require" \
  -f kb.sql

-- RDS에서 해당 테이블 트리거 다시 원복
psql "host=<rds_endpoint> port=<port> dbname=<db_name> user=<user> sslmode=require" \
  -c "ALTER TABLE public.knowledge_base ENABLE TRIGGER trg_update_kb_search_vector;"

unset PGPASSWORD

-- === 끝 ===
```

### 2.2.3 Source EC2 Postgres 설정 (DMS CDC용) → VPC1에서 진행

#### 1. DMS 전용 계정 생성

- 최소 권한이 아니라 CDC 위해 필요한 권한이 존재한다. → `REPLICATION` 권한과 해당 스키마의 `SELECT` 권한
- 보안상 DMS 전용 계정을 만들어 필요한 권한만 주는 것이 낫다고 판단했다.

```sql
-- postgres(슈퍼유저)로 실행
-- 1. 유저(롤) 생성
CREATE ROLE dms_user WITH
  LOGIN
  REPLICATION
  PASSWORD 'pw';

-- 2. 읽기 권한 부여
-- (1) DB 접속 권한
GRANT CONNECT ON DATABASE <db_name> TO dms_user;

-- (2) 데이터베이스, 스키마 사용 권한
GRANT ALL ON DATABASE <db_name> TO dms_user;
GRANT ALL ON SCHEMA public TO dms_user;

-- (3) 기존 테이블들 SELECT 권한
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dms_user;

-- (4) 앞으로 생성될 테이블에도 자동으로 SELECT 주기
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO dms_user;

```

#### 2. `postgresql.conf` 수정

- `wal_level = logical` → DB 변경 로그(WAL)에 논리적인 복제 정보를 포함하도록 설정
- `max_replication_slots=10` → DMS가 데이터 변화를 추적하기 위해 생성하는 '슬롯'의 개수
- `max_wal_senders=10` → 동시에 WAL을 받아갈 수 있는 외부 연결 수 제한
- `listen_addresses = '*'` → \*로해야 외부에서 접속 가능
- 설정 바꾸고 **Postgres 재시작**

  ```yaml
  sudo nano /etc/postgresql/16/main/postgresql.conf

  # 재시작전/후에 확인
  sudo -u postgres psql

  SHOW wal_level;
  SHOW max_replication_slots;
  SHOW max_wal_senders;

  # 재시작
  sudo systemctl restart postgresql
  ```

#### 3. `pg_hba.conf` 수정

- DMS 인스턴스(혹은 VPC2 CIDR)의 접속 허용을 추가해야 한다.

  ```yaml
  sudo nano /etc/postgresql/16/main/pg_hba.conf

  # 1. pg_hba.conf에 추가
  # DMS가 DB에 접속(테이블 읽기 등)
  host    mine_project_db   dms_user   <DMS_IP>/32        md5

  # DMS가 replication protocol로 접속(WAL/slot)
  host    replication       dms_user   <DMS_IP>/32        md5

  # 2. 재시작
  sudo systemctl reload postgresql
  ```

### 2.2.4 DMS 설정 (VPC2에 둔다)

#### 1. DMS Replication Subnet Group 생성

- VPC2의 **private subnets**로 구성
- 2개 AZ 이상

#### 2. DMS Replication Instance 생성

- VPC: VPC2
- Subnet group: 위에서 만든 것
- Security group: “DMS SG” 하나 만들어서 관리
  - outbound는 보통 열려 있음(기본)
  - inbound는 필요 없고, 중요한 건 DB 쪽 SG에서 DMS SG를 허용하는 것
- instance class : dms.t3.small

  <img width="534" height="98" alt="Image" src="https://github.com/user-attachments/assets/a704984d-2398-4b5d-8229-4322f01f9a37" />

#### 3. DMS Endpoint 생성 (2개)

- Source endpoint (EC2 Postgres)
  - Server: **EC2의 private IP** (Peering 통해 접근)
  - Port: 5432
  - User/Password: DMS 전용 계정
  - SSL : require
  - 추가 속성 : pluginName=pgoutput
- Target endpoint (RDS)
  - Server: **RDS endpoint**
  - Port: 5432
  - User/Password: RDS 계정
  - SSL : require
  - 추가 속성 :
    - 테스트시에 FK 제약조건으로 인해 적재 순서에 따라 오류가 발생하여 이를 해결하기 위해 Target endpoint의 추가 속성에 아래 스크립트를 설정하였다.
    - `afterConnectScript=SET session_replication_role = 'replica';`
    - **해당 설정은 DMS 세션에서만 제약조건 및 트리거 검사를 비활성화하며, 데이터 적재 완료 후 애플리케이션 연결에서는 정상적으로 제약조건이 적용된다.**
      > 테스트 연결(Test endpoint connection)로 먼저 “붙는지” 확인.

#### 4. DMS Task 생성 (Full load + CDC)

- Migration type: 마이그레이션 및 복제
- CDC : 사용자 지정 CDC 중지 모드 비활성화
- Task settings:
  - 복구 테이블 생성 - X
  - 대상 테이블 준비 모드 - 아무 작업안함
  - 태스크 중지 안함
  - 제한적 LOB 모드
  - DMS가 Source의 DDL 변경 사항(Drop/Truncate/Alter 등)을 Target에 자동 반영하지 않도록 아래와 같이 DDL 이벤트 처리를 비활성화하였다.
  ```json
     "ChangeProcessingDdlHandlingPolicy": {
          "HandleSourceTableDropped": false,
          "HandleSourceTableTruncated": false,
          "HandleSourceTableAltered": false
     },
     "IncludeTransactionalDdlEvents": false,
  ```
- Table mappings:

  - 기본은 전체 스키마/테이블 포함

    | 스키마      | public | public         | public                |
    | ----------- | ------ | -------------- | --------------------- |
    | 테이블 이름 | %      | knowledge_base | flyway_schema_history |
    | 작업        | 포함   | 제외           | 제외                  |

### 2.2.5 Cutover(write freeze + 전환)

**write freeze 방식**

- nginx에서 write 메서드 차단
- 전환 직전 nginx 룰로 POST/PUT/DELETE만 막음

  ```yaml
  sudo nano /etc/nginx/sites-available/default

  # conf파일에 막는코드 추가
  location ^~ /server/  {

      # ✅ write-freeze ON (POST/PUT/DELETE/PATCH 차단)
      limit_except GET HEAD OPTIONS {
          deny all;
      }

      access_log /var/log/nginx/be_access.log json_log;
      error_log  /var/log/nginx/be_error.log;
      proxy_pass http://127.0.0.1:8080/;
  }

  # 적용
  sudo nginx -t
  sudo systemctl reload nginx
  ```

**cutover 절차**

1. **write freeze ON**
2. DMS 지표에서 **CDC lag = 0 근접** 확인

   - 아래 그래프는 실제로 테스트하면서 캡쳐해온건데, 그래프가 0에 가까운 시점이 2~3분정도 지속된다 하면 **CDC lag = 0 근접**한것으로 판단

   <img width="2532" height="280" alt="Image" src="https://github.com/user-attachments/assets/50a1a16e-4d6b-44b5-9932-89ffbe7b8aaf" />

3. Green 환경 전환 확인
   - Green 환경(신규 인프라)의 Backend 애플리케이션이 기존 EC2 Postgres가 아닌 **RDS Endpoint를 바라보도록 설정** → docker 재가동 → 헬스체크(`/health`) 및 기본 API 호출을 통해 정상 연결 여부를 검증
   - **RDS 시퀀스 동기화**
     - DMS는 데이터 이관 시 기존 id 값을 그대로 삽입하므로, RDS의 sequence 값은 자동으로 갱신되지 않는다.
     - 따라서, 현재 테이블의 최대 id 값을 기준으로 sequence를 수동 동기화해야 한다.
     - ex ) `SELECT setval('user_seq', (SELECT MAX(id) FROM public.user));`
4. **트래픽 전환 (Blue → Green)**
   - Route53 변경
5. **write freeze OFF**
   - 트래픽 전환 완료 후 Blue 환경의 nginx write 차단 설정 제거
   - 롤백 대비를 위해 Blue 환경을 정상 동작 상태로 복원
   - nginx 설정 원복 후 reload 수행
6. 핵심 플로우 검증(로그인→저장→조회)

## 2.3 Fallback 계획

- **DB cutover 이후에는 시간이 지날수록 “DB까지 되돌리는 롤백”이 어려워진다.**
- 그래서 아래처럼 fallback이 가능한 시점을 결정했다.

### 1. Cutover 직후

**조건:**

- Green에서 문제가 발견됨
- 그리고 RDS에 새로 쌓인 데이터가 많지 않음(또는 무시 가능)

**절차:**

1. **write freeze ON (즉시)**
2. 트래픽을 **Blue로 되돌림**
3. DB writer를 다시 Source로 사용
4. RDS는 “복제 대상”으로 재설정하거나 폐기/재동기화 계획 수립

### 2. 안정화 이후 (DB fallback 불가, 앱만 롤백)

RDS를 source of truth로 확정한 이후에는:

- DB 롤백 대신
- 앱/인프라만 이전 상태로(버전/배포 롤백)

## 2.4 전략 수정 배경 및 기술적 검증 과정

### 2.4.1 데이터 이관 전략 변경 배경 및 최종 결정

#### 1. 초기 전략

- AWS DMS를 활용한 **Full Load + CDC 방식**
- Source DB의 스키마를 그대로 Target RDS에 생성하도록 구성
- DMS에서 테이블 생성 및 DDL 반영까지 수행하는 구조

#### 2. 문제 상황

- 테이블의 일부 컬럼 타입 및 제약 조건 차이 존재
- 특히 `pgvector` 타입 컬럼을 DMS가 `varchar`로 인식하거나 정상적으로 처리하지 못하는 문제 발생
- 전체적으로 DMS가 생성한 테이블 구조가 의도한 스키마와 다르게 생성되는 문제 발생
- FK, 인덱스, 제약 조건 등이 완전히 동일하게 재현되지 않음

> 💡 DMS는 스키마 정합성 보장보다는 데이터 이관에 초점을 둔 도구이며, <br>
> 복잡한 제약 조건 및 extension 기반 컬럼까지 완벽히 재현하기에는 한계가 있음을 확인하였다.

#### 3. 최종 전략

- 스키마 생성과 데이터 이관의 책임을 분리하는 방식으로 전략을 변경하였다.

- **1) 스키마 생성 책임: Backend (Flyway)**

  - 신규 RDS는 **백엔드 애플리케이션을 먼저 실행하여 Flyway로 스키마를 생성**
  - 모든 테이블, 제약조건, 인덱스는 Flyway migration 스크립트를 기준으로 생성
  - `pgvector` extension은 사전 설치 후 사용
  - **RDS의 상태는 “Flyway 기준으로 테이블이 모두 생성된 상태”여야 한다.**

- **2) 데이터 이관 책임: AWS DMS (Data Only)**

  - DMS는 **데이터만 이관**
  - DDL 수행 비활성화
    - `Target table preparation mode: DO NOTHING`
  - 테이블 생성 및 수정은 절대 DMS가 하지 않도록 설정

### 2.4.2 DMS 테스트 중 FK 제약 조건 이슈

#### 1. 문제 상황

- DMS Full Load 과정에서 FK 제약 조건으로 인해 일부 테이블에서 적재 오류 발생했다.
- 원인 분석 결과:
  - DMS는 기본적으로 병렬 처리(Parallel Load)를 수행
  - 부모 테이블보다 자식 테이블이 먼저 적재될 경우 FK 오류 발생 가능
  - 테이블 간 의존 관계가 복잡할수록 순서 보장이 어려움
- 초기 대응으로:
  - `MaxFullLoadSubTasks = 1` 로 조정하여 병렬 처리 비활성화
  - 그러나 구조적으로 FK 순서를 완벽히 제어하기 어려움

#### 2. 최종 해결 방법

- Target endpoint의 추가 속성에 아래 스크립트를 설정하였다.
  ```yaml
  afterConnectScript=SET session_replication_role = 'replica';
  ```
  - DMS 세션에서만 FK 및 트리거 검사를 비활성화
  - 적재 순서로 인한 FK 오류 방지
  - 데이터 적재 완료 후 일반 세션에서는 정상적으로 제약 조건 적용

### 2.4.3 pgvector 테이블 이관 한계 및 수동 처리

#### 1. 배경

- 초기에는 `knowledge_base` 테이블 또한 AWS DMS를 통해 자동 이관하려 하였으나 다음과 같은 문제가발생하였다.
  - `pgvector` 타입 컬럼을 DMS가 정상적으로 인식하지 못함
  - vector 컬럼이 NULL로 적재되거나 타입 불일치 오류 발생
  - Logical replication 기반 이관에서 vector 타입 처리 한계 확인
- 따라서, 해당 테이블은 **자동 이관(DMS)으로는 안정적인 이전이 어렵다고 판단하였다.**

#### 2. 수동 이관 결정 근거

- knowledge_base 테이블은:
  - 사용자의 음성 분석 결과에 대해 AI가 피드백을 생성할 때 참조하는 **기준 데이터(채점표 역할)** 이며
  - 사용자가 직접 INSERT/UPDATE 하는 테이블이 아님
  - 실시간 변경이 거의 발생하지 않는 정적 데이터 성격
- 즉, **실시간 동기화 대상이 아니므로 수동 이관해도 서비스 정합성에 영향이 없다고 판단**하였다.

#### 3. 결론

- 일반 테이블은 DMS(Data Only + CDC)로 이관
- `knowledge_base` 테이블은 **수동 Dump & Restore 방식으로 이관**하기로 결정하였다.

### 2.4.4 DMS 완료 후 RDS Sequence 불일치 문제

#### 1. 문제 상황

- DMS를 통해 데이터 이관이 완료된 후, Green 환경에서 RDS가 정상적으로 동작하는지 확인하기 위해 테스트 INSERT를 수행하였다.

- 그 결과 아래와 같은 오류가 발생하였다.

<img width="1192" height="228" alt="Image" src="https://github.com/user-attachments/assets/863faea4-9c28-4071-93f8-14ad3d496bde" />

- 이는 기본 키 중복 오류로, 새로운 INSERT가 기존 id 값과 충돌하고 있음을 의미한다.

#### 2. 원인 분석

- DMS는 데이터 이관 시 기존 id 값을 그대로 INSERT한다.
- 그러나 PostgreSQL의 **sequence 값은 자동으로 갱신되지 않는다.**
- 즉, 테이블에는 id가 1~50까지 존재하지만 sequence는 여전히 1 또는 과거 값 유지
- 이후 INSERT 시 sequence가 생성한 id가 이미 존재하는 값과 충돌하는 것이다.

#### 3. 해결 방법

- Cutover 직전, write freeze 이후 **RDS에서 각 테이블의 sequence를 현재 최대 id 기준으로 동기화**하는 작업을 추가하여 해결했다.

# 3. 애플리케이션(서비스) 이전

## 3.1 현재 상황

단일 인스턴스(Blue)에서 Docker 기반 3-Tier 다중 인스턴스(Green)로 전환할 때, **애플리케이션 레벨에서 세션/상태가 어떻게 유지되는지**와 **전환 시 고려사항**을 정리한 표는 아래와 같다.

| 구성요소 | 기술 스택               | 상태(저장 위치)                                                                                                         | 전환 시 영향                                                                                        | 우리 서비스 관점 고려사항(체크포인트)                                                                                    |
| -------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| BE       | Spring Boot             | **• Refresh Token: DB 저장** (세션/기기 관리 포함)                                                                      | 서버가 여러 대여도 DB만 공유하면 일관성 유지 가능                                                   | 1) Green이 **동일 DB(RDS)** 를 보도록 구성 <br> 2) ALB 뒤 프록시 환경에서 **redirect/쿠키 처리** 정상 여부 테스트 해보기 |
| FE       | Next.js (SSR 서버 존재) | **• LocalStorage:** user-store, device_uuid <br> • **Cookie:** refresh token<br> • **In-memory(zustand):** access token | 트래픽 전환 시 서버가 바뀌어도 브라우저 상태는 유지됨. 다만 access token은 메모리라 일시적 401 가능 | 1) **도메인/쿠키 속성(domain/path/secure)** 유지 <br> 2) refresh 기반 재발급 흐름 정상 테스트 해보기                     |
| AI       | FastAPI                 | • 서버에 영속 상태 없음<br> • 백엔드에서만 호출                                                                         | Green에 미리 올려두고 라우팅만 연결하면 됨                                                          | 1) BE→AI 호출 주소가 컨테이너 환경에 맞게 변경됐는지 체크                                                                |

- 우리 서비스는 **서버에 사용자 세션 상태를 저장하지 않는(stateless에 가까운) 구조**이며,
- 인증/기기 식별 정보는 주로 **브라우저(쿠키/스토리지/메모리) + DB**에 존재한다.
- 따라서 Green 환경을 사전에 구축해 테스트한 후, **동일 도메인 유지 + 트래픽 전환**을 하면 애플리케이션 이전이 완료될 것이라 판단된다.

## 3.2 애플리케이션 이전 전략

우리 서비스의 사용자 상태는 아래에 분산되어 있다.

- **브라우저**
  - device_uuid: LocalStorage
  - refresh token: Cookie
  - access token: In-memory(zustand)
- **DB**
  - refresh token/세션 정보(서버에서 검증/관리)

따라서 **서버 인스턴스가 바뀌거나 늘어나도** 동일 도메인과 동일 DB만 유지되면 사용자 입장에서 대부분 자연스럽게 이어진다.

### 3.2.1 이전 방식: Green 사전 구축 → 사전 검증 → 트래픽 전환

애플리케이션 이전은 다음 흐름으로 진행한다.

1. Green 환경에 FE/BE/AI를 **Docker 기반으로 먼저 구축**
2. Green 환경에서 운영과 동일한 조건으로 **사전 테스트**
3. 동일 도메인을 유지한 채 **트래픽을 Green으로 전환**
4. 전환 후 핵심 플로우 검증 및 모니터링
5. 문제 발생 시 즉시 Blue로 fallback 가능하도록 일정 시간 유지

### 3.2.2 마이그레이션 중 오토스케일링 제한

마이그레이션 및 트래픽 전환 구간에서는<br>
예측하지 못한 인스턴스 증가를 방지하기 위해 오토스케일링을 일시적으로 제한하였다.

- Scaling Policy 일시 비활성화
- Desired / Max 인스턴스 수를 1로 고정

제한한 이유는 다음과 같다.

- 트래픽 전환 직후 예상치 못한 요청 급증 시 인스턴스가 자동으로 늘어나면 상태 검증이 어려워진다.
- 신규 인스턴스가 추가되면서 환경 변수, DB 연결, 세션 처리 등의 일관성 검증이 복잡해진다.
- 문제 발생 시 단일 인스턴스 기준으로 원인 파악 및 fallback 판단을 단순화하기 위함이다.

**즉, 안정성 검증을 위해 확장성보다 통제 가능성을 우선하기 위함이었다.**

## 3.3 체크리스트

- 아래 조건을 만족하면 애플리케이션 이전은 완료로 간주한다.
  - Green에서 로그인/토큰 재발급/로그아웃 정상
  - device_uuid 기반 기능(기기 식별/세션관리)이 정상
  - 핵심 기능 플로우(학습/저장/조회/AI 호출)가 정상
  - 전환 후 5xx 급증/지연 급증 없음
  - 필요 시 Blue로 즉시 fallback 가능

# 4. 트래픽 라우팅 아키텍처 전환

## 4.1 전환 전략 개요

### 4.1.1 현재 구조 vs 목표 구조 비교

| 구분                 | 현재(Blue / VPC1)                                  | 목표(Green / VPC2)                | 바뀌는 포인트      | 신경써야 할 것                       |
| -------------------- | -------------------------------------------------- | --------------------------------- | ------------------ | ------------------------------------ |
| DNS(도메인)          | Route53 → EC2 Public IP(nginx)                       | Route 53 → ALB                    | nginx대신 ALB사용  | TTL/롤백 전략, 운영 편의             |
| TLS 종료(SSL)        | EC2 내부 nginx에서 종료                            | ACM + ALB에서 종료                | TLS 종료 지점 변경 | 쿠키 `Secure`, redirect, 프록시 헤더 |
| 리버스 프록시/라우팅 | nginx prefix 라우팅(`/`, `/api`, `/ai`, `/server`) | ALB Listener Rule(path 기반)      | 라우팅 엔진 변경   | 규칙/우선순위/헬스체크               |
| 앱 실행 위치         | 단일 EC2에 FE/BE/AI 공존                           | FE/BE/AI 컨테이너 + 다중 인스턴스 | 스케일 구조 변경   | health check, 무상태성               |

### 4.1.2 단계적 전환 전략 채택(nginx Proxy Bridge 방식)

트래픽 라우팅 전환은 기존 nginx 기반 단일 인스턴스 구조에서 **ALB 기반 다중 인스턴스 구조로의 전환**을 의미한다. **nginx를 프록시 브릿지로 활용하는 단계적 전환 전략**을 채택한다.

즉,

- 1단계에서는 **DNS는 그대로 유지**한 채
- 기존 nginx가 **VPC2의 ALB로 트래픽을 프록시**하도록 구성하여
- 신규 인프라(Green)를 **실제 사용자 트래픽으로 사전 검증**
- 충분한 안정성 확인 후
- 최종적으로 Route53 A 레코드를 EC2 → ALB(ALIAS)로 변경

하는 방식으로 이전을 진행한다.

### 4.1.3 nginx 프록시 브릿지 방식 선택 이유

현재 MINE 서비스는

- 단일 인스턴스 기반에서 **아키텍처 자체가 변경**
- DB 이전(DMS)과 **cutover 타이밍을 맞춰야 함**
- 로그인/토큰/쿠키 등 **사용자 인증 흐름이 중요**

이러한 상황에서 DNS 레코드를 즉시 변경하는 방식은 문제 발생 시 원복 범위가 커지고,

장애 원인 파악이 어려워질 수 있다고 판단하여 **두 단계(브릿지 단계, 최종 전환 단계)로 분리**한다.

## 4.2 트래픽 진입 계층 전환 전략

### 전환 흐름 요약

```yaml
[현재]
Route53 → EC2 (nginx) → Blue 앱

[브릿지 단계]
Route53 → EC2 (nginx) → ALB → Green 앱

[최종]
Route53 → ALB → Green 앱
```

### 1. 브릿지 단계 (nginx → ALB)

- Route53은 기존과 동일하게 **EC2의 A 레코드(IP)** 를 가리킨다.
- nginx는 내부적으로 기존 로컬 포트 대신, **VPC2의 ALB로 요청을 프록시**한다.
- 이 단계에서:

  - 실제 사용자 트래픽이 Green 환경으로 유입됨
  - 쿠키, TLS, 프록시 헤더, 라우팅 규칙을 실사용 기준으로 검증 가능
  - 문제 발생 시 nginx 설정을 되돌리는 것만으로 즉시 원복 가능

  ```bash
   server {
       listen 443 ssl;
       listen [::]:443 ssl;

       # -----------------------------
       # ✅ VPC2 ALB 업스트림 설정
       # -----------------------------
       # proxy_pass에 변수를 쓰려면 resolver 필요
       resolver 169.254.169.253 valid=10s ipv6=off;

       # VPC2 ALB DNS (인터넷-facing ALB)
       set $green_alb "<ALB_DNS>";

       # ALB가 HTTPS(443) 리스너라서 nginx -> ALB는 https로 붙어야 안전
       proxy_ssl_server_name on;
       proxy_ssl_name $green_alb;

       # ✅ 클라이언트->nginx는 https니까, 업스트림에도 https로 전달 (고정)
       proxy_set_header X-Forwarded-Proto https;
       proxy_set_header X-Forwarded-Host  $host;
       proxy_set_header X-Forwarded-Port  443;

       location ^~ /<prefix>/ {
           proxy_pass https://$green_alb;
           proxy_http_version 1.1;
           }
   }

  ```

#### 브릿지 단계 유의사항 (업스트림 프로토콜)

- ALB가 HTTPS(443) 리스너로 구성되어 있는 경우, `nginx → ALB 업스트림 요청`도 반드시 https로 전달해야 한다.
- 테스트 과정에서 http로 proxy_pass를 설정하여 502/SSL 오류가 발생하였다.
- ALB 리스너 프로토콜과 업스트림 프로토콜은 반드시 일치해야 한다.

### 2. 최종 전환 단계 (Route53 → ALB)

- 브릿지 단계에서 충분한 안정성 확인 후
- Route53의 A 레코드를 **기존 EC2 IP → ALB** 로 변경
- 이후 nginx는 트래픽 경로에서 제거되며, ALB가 서비스의 최종 진입점 역할을 수행

## 4.3 DB 마이그레이션과의 연계 전략

브릿지 단계에서는 애플리케이션 트래픽만 Green 환경으로 이동하며, **DB write는 기존 Source DB에서만 발생**하도록 유지한다.

이를 위해:

- Green 백엔드는 브릿지 단계 동안 VPC Peering을 통해 **기존 DB를 바라보도록 구성**
- RDS는 DMS를 통해 지속 동기화되며, **cutover 시점에만 writer 전환**

트래픽 진입 계층 전환과 DB writer 전환을 분리하여 리스크를 단계적으로 줄인다.

### 브릿지 단계의 전체 흐름

```yaml
[User]
   ↓
[Route53]
   ↓
[EC2 nginx / VPC1]

   ↓ (upstream proxy)

[ALB / VPC2]
   ↓
[Backend 컨테이너 / VPC2 private subnet]

   ↓ (DB 연결)

[Postgres / VPC1 EC2]
```

### 동시에 수행되는 DMS CDC 흐름

```yaml
[VPC1 EC2 Postgres]

   ↓ (DMS CDC)

[RDS / VPC2 private subnet]
```

## 4.4 Fallback 전략

전환 단계별로 롤백 가능 범위를 명확히 분리한다.

### 1단계: 브릿지 단계에서 문제 발생 시

- EC2 nginx의 upstream 설정을 기존 로컬 포트로 원복
- Route53 레코드는 변경하지 않으므로 DNS 수정 없이 즉시 복구 가능

### 2단계: Route53 → ALB 전환 이후

- Route53 ALIAS 레코드를 기존 EC2 IP로 재변경 가능
- DNS TTL 범위 내에서 점진적 복구 고려
- 일정 기간 EC2/nginx 환경을 유지하여 긴급 롤백 대비

## 5. 테스트 및 검증 전략

본 마이그레이션은 설계 → 검증 → 운영 적용의 3단계로 진행하였다.

### 5.1 1차 검증: 설계 가능성 확인 (Public 환경)

- DMS, ALB, nginx 프록시, CDC 동작 방식 등은 문서만으로는 한계가 있었다.
- 실제 동작 방식을 이해하기 위해 **퍼블릭 기반 유사 환경을 먼저 구성하여**
- Full Load + CDC 흐름, 네트워크 연결, 권한 문제 등을 직접 검증했다.
- 즉, 해당 과정은 설계 문서의 실현 가능성(Feasibility)을 확인하는 단계이다.

### 5.2 2차 검증: 운영과 동일한 Staging 환경 테스트

- 운영과 동일한 VPC/서브넷/보안 구조로 스테이징 환경 구성했다.
- 실제 마이그레이션 절차를 그대로 수행했다.
- 이 과정에서:
  - pgvector 타입 문제
  - DDL 처리 방식 변경
  - 방화벽/보안그룹 이슈
  - nginx → ALB HTTPS 문제
    등 다수의 트러블슈팅을 경험하고 전략을 보완했다.

→ 최종 전략은 이 스테이징 테스트를 통해 확정되었다.

### 5.3 운영 적용

- 실제 트래픽이 적은 **월요일 오전 시간대(7시 ~ 8시)** 를 선택했다.
- 실시간 모니터링 하에 단계별 진행했다.
- 브릿지 전환 후 핵심 플로우 검증하여
- 일정 시간 Green 안정성 확인 후 최종적으로 마이그레이션을 완료했다.
