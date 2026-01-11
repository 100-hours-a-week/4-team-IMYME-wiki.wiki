# 체크리스트

- [ ]  정적 파일 → 코드 컨벤션, 이런거
- [x]  브랜치별로 ci
- [ ]  ci 실패했을 때, 어떻게 할건지

# CI 필요성

- 빅뱅 배포 관점에서 필요성 ✅
1. 왜 빅뱅배포시에 CI 파이프라인 구축이 필요한가
- 빅뱅배포란
    - 빅뱅배포는 한번에 서비스를 배포하기 때문에 배포시 실수가 많을시 문제가 크다
        - 그래서 코드의 실수를 줄일 수 있는 CI 자동화를 도입해서 해당 문제를 완화시킨다.
            - 그러면 어떤 지점에서 문제들이 생길고 어떤 목적을 위해 구체적인 CI 자동화 목적이 필요한 것일까? 아래에서 자세히 알아보도록 하자

- 구체적인 필요성 ✅
1. 코드를 통합하는 과정에서 문제가 생긴다
    1. 어떤 코드?
        1. 협업에 사용중인 코드
            1. 어떤 문제가 생기는데 아래와 같은 문제가 생기는거야

1. 빌드 실패 ✅ 
    1. 코드를 통합할때 로컬에서 빌드가 성공해도 배포 환경에서 실패할 수도 있다
        1. 로컬과 배포환경이 차이가 나기 때문에
            1. 로컬과 배포환경을 동일하게 맞추면 되지 않나?
                1. 로컬과 배포환경을 동일하게 맞추는데 드는 프로세스보다 CI를 사용하여 배포환경에서 빌드 테스트를 할 수 있는게 더 할일이 작다.
                    1. 로컬환경=배포환경을 맞추려면
                        1. 모든 개발자들 pc의 os,버전 및 다양한 설정들을 동일하게 맞춰야한다
                        2. 배포 환경이 바뀔때마다 모두 업데이트 해야한다.
                        3. 누군가 배포환경을 세팅을 잘 못하면 다시 변경할 때, 모든 개발자의 환경을 다시 업데이트 해야한다.
                        4. 결과적으로 배포서버는 하난데 모든 개발자 pc를 관리해야한다.
                    2. 하지만 CI를 사용하면
                        1. 한번 CI를 세팅하면 개발자는 해당 세팅한 부분 즉, CI 파이프라인만 수정하면 된다.
                
2. 의존성 충돌 ✅ 
    1. 의존성 충돌이 뭔데?
        1. 해당 코드에 의존되어있는 라이브러리들의 버전이 개발자들끼리 서로 다른 경우에 발생한다.
            1. 예를들어 아래 사진처럼 express 4.x에서는 삭제 요청을 `app.del`을 쓰는데 express 5.x 이후부터는 이걸 삭제하고 `app.delete`를 써야한다. 
                
                ![image.png](attachment:01ce8947-4260-4a4a-bed5-be028f34d54c:image.png)
                
                1. 만약 A와 B의 익스프레스 버전이 다르고 각자 다른 함수이름이 들어간 코드를 배포했을 때, 문제가 발생할 수 있다. 
                    1. 이런 경우때문에 통일된 환경에서의 빌드가 필요하다
    
3. 병합 오류 ✅ 
    1. 사실 병합오류는 충분히 로컬에서 Pull을 받고 해결 할 수 있지만, 사람은 기계가 아니기 때문에 git pull을 까먹는 경우가 있다
        1. 이런경우를 CI가 대비하여 코드 병합에 대한 문제를 해결해준다.
            1. 서로 다른 사람이 같은 파일의 같은 줄을 수정하여 충돌이 나는 물리적 충돌은 Git 선에서 충돌을 해결할 수 있지만
                1. 다른 사람이 함수선언을 삭제한 함수를 또 다른 사람이 호출하는 논리적 충돌은 Git pull과 빌드를 까먹고 바로 병합해버리면 병합이 적용되어 버린다.
                    1. 이런 경우는 CI가 “방지”해주는 측면에서 도움이 될 수 있고
                        1. 이런 문제를 방지해 주는 행위는 개발 속도 향상으로 이어진다.

1. 테스트 자동화 ✅ 
    1. 테스트 이유
        1. 코드가 의도대로 동작하는지
            1. 하지만 로컬에서도 할 수 있잖아
                1. 실제 코드가 병합되기 전에 한번 더 해준다
                    1. 사람이 테스트를 못돌렸을 때의 한번 방지해주는 역할
                2. 그리고 로컬과 배포 서버의 환경이 다를 수도 있기 때문에 테스트가 로컬에서는 성공했는데 배포 환경에서는 실패할 수가 있다.
2. 품질 관리 ✅ 
    1. 품질관리란?
        1. 배포 환경에서 버그 및 문제 없이 동작한다
        2. 통합 전, 코드 스타일이 맞는지 확인해준다.
        3. 하드코딩 체킹
        4. 중복 코드 체킹
            1. 이걸 코드 통합하기 전에 위에걸 CI가 자동으로 해준다.
                1. 물론 이런부분은 로컬에서도 충분히 가능하지만
                    1. 이걸 CI가 항상 해줌으로서 인간의 실수를 방지해주는 역할을 한다.

1. CI 도구 선택 ✅ 
    1. 깃허브 액션, 젠킨스 중 선택
        1. 선택 비교 표
            
            
            | 항목 | GitHub Actions | Jenkins | GitLab CI |
            | --- | --- | --- | --- |
            | 별도 서버 설치 | x | o | x |
            | GitHub 연동 | o | △  | x |
            | 비용 | 2,000분/월 무료 | 무료 | 400분/월 |
            | 설정 난이도 | 하 | 상 | 중 |
            | 추가 인프라 부담 | 없음 | 있음 | 없음 |
            | 단일 인스턴스 환경 | o | x | △ 보통 |
        
        - **선택: GitHub Actions**
        
        - **선택 이유:**
            - GitHub 연동: 별도 설정 0개
            - 서버 관리: 0개 (Jenkins는 1개 필요)
            - 비용: 월 0원 (4명, 2,000분 내)
            - 설정: yml 파일 1개만 작성
        

- 깃허브 환경에서 빠르게 개발 목적을 위해서는 익숙하고 public 레포지토리 기준 무료고 서버도 대여해주는 GitHub Actions 결정

1. CI 파이프라인 설계 
    
    > 1. CI 파이프라인 다이어그램
    `Push → 정적 분석 (Lint → Code Quality) → 빌드 → 테스트 (단위 → 통합) → 저장`
    > 

- 빠른 구축 및 낮은 가격
    1. 정적 분석 단계
        1. Lint(문법 스타일 오류)
        - **Spring Boot (Java) Lint 비교**
            
            
            | 항목 | Checkstyle | PMD | SpotBugs |
            | --- | --- | --- | --- |
            | 비용 | $0 | $0 | $0 |
            | 실행 속도 | 빠름 (몇 초) | 보통 (10~30초) | 느림 (1분+) |
            | 설정 시간 | 5분 | 10분 | 15분 |
        - **선택: Checkstyle** (가장 빠름)
        
        ---
        
        **Next.js (JavaScript/TypeScript) Lint 비교**
        
        | 항목 | ESLint | JSHint | StandardJS |
        | --- | --- | --- | --- |
        | 비용 | $0 | $0 | $0 |
        | 실행 속도 | 빠름 (몇 초) | 빠름 (몇 초) | 빠름 (몇 초) |
        | 설정 시간 | 5분 | 5분 | 3분 |
        | Next.js 공식 지원 | O | X | X |
        
        **선택: ESLint** (Next.js 기본 내장)
        
        ---
        
        **FastAPI (Python) Lint 비교**
        
        | 항목 | Ruff | Flake8 | Pylint |
        | --- | --- | --- | --- |
        | 비용 | $0 | $0 | $0 |
        | 실행 속도 | 가장 빠름 (10~100배) | 보통 | 느림 |
        | 설정 시간 | 3분 | 5분 | 10분 |
        
        **선택: Ruff** (Flake8보다 10~100배 빠름)
        
        ---
        
        **최종 선택**
        
        | 서비스 | 선택 | 비용 | 속도 | 설정 시간 |
        | --- | --- | --- | --- | --- |
        | Spring Boot | Checkstyle | $0 | 빠름 | 5분 |
        | Next.js | ESLint | $0 | 빠름 | 5분 |
        | FastAPI | Ruff | $0 | 가장 빠름 | 3분 |
        | **총합** |  | **$0** |  | **13분** |
        1. 함수 긴거, 중복코드 및 복잡도 → `Code Quality` 
        
        **선택: SonarCloud ($10+/월)**
        
        **선택 이유:**
        
        | 항목 | SonarQube (Self-hosted) | SonarCloud |
        | --- | --- | --- |
        | 비용 | $0 | $10+/월 |
        | 추가 서버 | O | X |
        | 메모리 | 2GB+ | 0 |
        | 설정 시간 | 30분+ | 10분 |
        | 함수 길이 | O | O |
        | 복잡도 | O | O |
        | 중복 코드 | O | O |
        
        **SonarQube 불가 이유:**
        
        | 항목 | 수치 |
        | --- | --- |
        | 전체 메모리 | 4GB |
        | 앱 사용량 | 2.1GB |
        | 여유 | 1.9GB |
        | SonarQube 필요 | 2GB+ |
        | 결과 | ❌ 설치 불가 |
        
        **SonarCloud 선택 근거:**
        
        - 단일 인스턴스 → 메모리 여유 없음 → Self-hosted 불가
        - 추가 서버 비용: 월 $5~20 vs SonarCloud $10 → 비슷하거나 저렴
        - 설정 시간: 10분 (SonarQube 대비 20분 절약)
        - 서버 관리: 필요 없음
        
        **결론:**
        
        - 비용: $10/월
        - 추가 메모리: 0
        - 설정: 10분
        - 커버리지: 함수 길이 O, 복잡도 O, 중복 코드 O
    
    1. 빌드 (코드 컴파일 및 패키징) → `.jar`
    
    **서비스별 빌드 도구 비교**
    
    **Backend (Spring Boot)**
    
    | 항목 | Gradle | Maven |
    | --- | --- | --- |
    | 비용 | $0 | $0 |
    | 첫 빌드 | 30~60초 | 30~60초 |
    | 재빌드 | 5~10초 | 30~60초 |
    | 캐싱 | O | X |
    
    **선택: Gradle** (현재 사용 중인 걸로 채택)
    
    ---
    
    **Frontend (Next.js)**
    
    | 항목 | npm | yarn | pnpm |
    | --- | --- | --- | --- |
    | 비용 | $0 | $0 | $0 |
    | 설치 속도 | 60초 | 40초 | 30초 |
    | 디스크 사용 | 200MB+ | 200MB+ | 100MB |
    | 설정 시간 | 0분 | 1분 | 3분 |
    
    **선택: npm** (Next.js 기본 내장, 설정 0분)
    
    ---
    
    **AI (FastAPI)**
    
    | 항목 | pip | poetry |
    | --- | --- | --- |
    | 비용 | $0 | $0 |
    | 설치 속도 | 10~20초 | 20~30초 |
    | 설정 시간 | 0분 | 5분 |
    | 빌드 | 없음 (인터프리터) | 없음 |
    
    **선택: pip** (Python 기본 내장, 설정 0분)
    
    ---
    
    **최종 선택**
    
    | 서비스 | 선택 | 비용 | 설정 시간 |
    | --- | --- | --- | --- |
    | Backend | Gradle | $0 | 0분 (기존 유지) |
    | Frontend | npm | $0 | 0분 (기본 내장) |
    | AI | pip | $0 | 0분 (기본 내장) |
    | **총합** |  | **$0** | **0분** |
    1. 테스트 
    
    **테스트 도구 비교**
    
    **Backend (Spring Boot)**
    
    | 항목 | JUnit 5 | TestNG |
    | --- | --- | --- |
    | 비용 | $0 | $0 |
    | Spring Boot 기본 내장 | O | X |
    | 설정 시간 | 0분 | 10분 |
    | 단위 테스트 | O | O |
    | 통합 테스트 | O | O |
    | 커뮤니티/자료 | 많음 | 적음 |
    
    **선택: JUnit 5** (Spring Boot 기본 내장, 설정 0분)
    
    ---
    
    **Frontend (Next.js)**
    
    | 항목 | Jest | Vitest | Mocha |
    | --- | --- | --- | --- |
    | 비용 | $0 | $0 | $0 |
    | 실행 속도 | 보통 | 빠름 | 보통 |
    | 설정 시간 | 5분 | 5분 | 10분 |
    | Next.js 호환 | O | O | △ |
    | 단위 테스트 | O | O | O |
    | 통합 테스트 | O | O | O |
    
    **선택: Jest** (Next.js 공식 지원, 자료 많음)
    
    ---
    
    **AI (FastAPI)**
    
    | 항목 | pytest | unittest |
    | --- | --- | --- |
    | 비용 | $0 | $0 |
    | 설정 시간 | 3분 | 0분 |
    | 문법 | 간단 | 복잡 |
    | FastAPI 공식 추천 | O | X |
    | 단위 테스트 | O | O |
    | 통합 테스트 | O | O |
    
    **선택: pytest** (FastAPI 공식 추천, 문법 간단)
    
    ---
    
    **최종 선택**
    
    | 서비스 | 선택 | 비용 | 설정 시간 |
    | --- | --- | --- | --- |
    | Backend | JUnit 5 | $0 | 0분 (기본 내장) |
    | Frontend | Jest | $0 | 5분 |
    | AI | pytest | $0 | 3분 |
    | **총합** |  | **$0** | **8분** |
    1. 산출물 저장 (빌드 결과물 저장)
        
        **산출물 저장소 비교**
        
        | 항목 | GitHub Artifact | S3 | Nexus |
        | --- | --- | --- | --- |
        | 비용 | $0 (500MB 무료) | $0.023/GB/월 | $0 (Self-hosted) |
        | 보관 기간 | 90일 (기본) | 무제한 | 무제한 |
        | 설정 시간 | 0분 (GitHub 내장) | 10분 | 30분+ |
        | 추가 서버 | X | X | O (메모리 1GB+) |
        | GitHub Actions 연동 | O (기본) | O (설정 필요) | O (설정 필요) |
        | 롤백 용이성 | △ (90일 내) | O | O |
        
        ---
        
        **단일 인스턴스 상황:**
        
        | 항목 | 수치 |
        | --- | --- |
        | 전체 메모리 | 4GB |
        | 앱 사용량 | 2.1GB |
        | 여유 | 1.9GB |
        | Nexus 필요 | 1GB+ |
        | 결과 | △ 가능하지만 빠듯 |
        
        ---
        
        **비용 계산 (월 기준):**
        
        | 저장소 | .jar 10개 (500MB) | .jar 50개 (2.5GB) |
        | --- | --- | --- |
        | GitHub Artifact | $0 | ❌ 용량 초과 |
        | S3 | $0.01 | $0.06 |
        | Nexus | $0 (서버 비용 별도) | $0 (서버 비용 별도) |
        
        ---
        
        **선택: GitHub Artifact**
        
        | 선택 근거 | 내용 |
        | --- | --- |
        | MVP 단계 | 90일 보관 충분 |
        | 비용 | $0 |
        | 설정 시간 | 0분 |
        | 용량 | 500MB 무료 (MVP 충분) |
        | 추가 서버 | 불필요 |
        
        ---
        
        **결론:**
        
        | 항목 | 선택 |
        | --- | --- |
        | 저장소 | GitHub Artifact |
        | 비용 | $0 |
        | 설정 시간 | 0분 |
        | 보관 기간 | 90일 |
        | 용량 | 500MB |
        
        **MVP 이후 확장 시:** S3로 전환 (월 $0.06 수준)
        
    2. CI 브랜치 전략 ✅
        1. 흐름
            
            ```bash
            backend: feature/* ──┐
            frontend: features ──┼→ develop (테스트 서버) → main (운영 서버)
            ai: features ────────┘
            ```
            
        2. 전략 비교 
            1. 깃 플로우, 깃허브 플로우
            
            | 항목 | Git Flow | GitHub Flow |
            | --- | --- | --- |
            | 브랜치 구조 | main, develop, feature, hotfix | main, feature |
            | 배포 방식 | develop → main | feature → main 바로 |
            | 테스트 환경 | develop을 테스트 서버에 배포 | PR별 임시 환경 필요 |
            | 단일 인스턴스 | 적합 (develop = 테스트 서버) | 부적합 (PR별 환경 못 띄움) |
            | 복잡도 | 높음 | 낮음 |
            
            ---
            
            **우리 프로젝트 선택: Git Flow**
            
            - 다른 서비스 환경과 동일한 단일 인스턴스에 테스트 서버 따로 구축
            - develop 브랜치로 백/프론트/AI 통합 테스트
            - 백엔드 2명 → feature 브랜치로 작업 분리
        3. 인스턴스 2개
            1. 테스트 및 개발 서버
                1. 실제 실행환경과 동일한 단일 인스턴스 테스트 서버
                    1. 목적
                        1. 프론트와 백엔드의 연결을 확인한다
                        2. mvp 배포전 실제와 같은 환경에서 테스트를 진행하기 위해 존재
                    - 브랜치
                        - `develop`
            2. 서비스 서버
                1. 실제 사용자들이 사용할 서비스 서버
                2. 브랜치 
                    1. `main`
        4. 서비스별 인원 수 상황에 따른 브랜치 전략
            1. 백엔드 2명
                
                
                | 브랜치 | 용도 | 배포 환경 |
                | --- | --- | --- |
                | `main` | 운영 코드 | 운영 서버 |
                | `develop` | 개발 통합 | 테스트 서버 |
                | `feature/*` | 기능 개발 | - |
                | `hotfix/*` | 긴급 버그 수정 | - |
                
            2. 프론트 1명
                
                
                | 브랜치 | 용도 | 배포 환경 |
                | --- | --- | --- |
                | `main` | 운영 코드 | 운영 서버 |
                | `develop` | 개발 통합 | 테스트 서버 |
                | `features` | 기능 개발 | - |
                | `hotfix/*` | 긴급 버그 수정 | - |
            3. AI 1명
                
                
                | 브랜치 | 용도 | 배포 환경 |
                | --- | --- | --- |
                | `main` | 운영 코드 | 운영 서버 |
                | `develop` | 개발 통합 | 테스트 서버 |
                | `ai` | 기능 개발 | - |
                | `hotfix/*` | 긴급 버그 수정 | - |
        

1. 파이프라인 구성 명세
    1. CI 설정파일 (yml)
        
        **1. 파이프라인 구성 명세**
        
        ## 1.1 CI 설정파일 (yml) 구조
        
        **Backend (Spring Boot)**
        
        ```yaml
        name: Backend CI
        
        on:
          push:
            branches: [develop, main]
          pull_request:
            branches: [develop, main]
        
        jobs:
          ci:
            runs-on: ubuntu-latest
        
            steps:
              # 1. 코드 체크아웃
              - uses: actions/checkout@v4
        
              # 2. JDK 설정
              - name: Set up JDK 17
                uses: actions/setup-java@v4
                with:
                  java-version: '17'
                  distribution: 'temurin'
        
              # 3. 정적 분석 (Lint)
              - name: Checkstyle
                run: ./gradlew checkstyleMain
        
              # 4. 빌드
              - name: Build
                run: ./gradlew build -x test
        
              # 5. 테스트
              - name: Unit Test
                run: ./gradlew test
        
              # 6. Code Quality
              - name: SonarCloud
                run: ./gradlew sonarqube
                env:
                  SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        
              # 7. 산출물 저장
              - name: Upload Artifact
                uses: actions/upload-artifact@v4
                with:
                  name: backend-jar
                  path: build/libs/*.jar
                  retention-days: 90
        
        ```
        
        ---
        
        **Frontend (Next.js)**
        
        ```yaml
        name: Frontend CI
        
        on:
          push:
            branches: [develop, main]
          pull_request:
            branches: [develop, main]
        
        jobs:
          ci:
            runs-on: ubuntu-latest
        
            steps:
              # 1. 코드 체크아웃
              - uses: actions/checkout@v4
        
              # 2. Node.js 설정
              - name: Set up Node.js
                uses: actions/setup-node@v4
                with:
                  node-version: '18'
        
              # 3. 의존성 설치
              - name: Install Dependencies
                run: npm ci
        
              # 4. 정적 분석 (Lint)
              - name: ESLint
                run: npm run lint
        
              # 5. 빌드
              - name: Build
                run: npm run build
        
              # 6. 테스트
              - name: Test
                run: npm run test
        
              # 7. 산출물 저장
              - name: Upload Artifact
                uses: actions/upload-artifact@v4
                with:
                  name: frontend-build
                  path: .next/
                  retention-days: 90
        
        ```
        
        ---
        
        **AI (FastAPI)**
        
        ```yaml
        name: AI CI
        
        on:
          push:
            branches: [develop, main]
          pull_request:
            branches: [develop, main]
        
        jobs:
          ci:
            runs-on: ubuntu-latest
        
            steps:
              # 1. 코드 체크아웃
              - uses: actions/checkout@v4
        
              # 2. Python 설정
              - name: Set up Python
                uses: actions/setup-python@v5
                with:
                  python-version: '3.11'
        
              # 3. 의존성 설치
              - name: Install Dependencies
                run: pip install -r requirements.txt
        
              # 4. 정적 분석 (Lint)
              - name: Ruff
                run: ruff check .
        
              # 5. 테스트
              - name: Test
                run: pytest
        
        ```
        
        ---
        
        ## 1.2 파이프라인 단계 요약
        
        | 순서 | 단계 | Backend | Frontend | AI |
        | --- | --- | --- | --- | --- |
        | 1 | 코드 체크아웃 | O | O | O |
        | 2 | 환경 설정 | JDK 17 | Node.js 18 | Python 3.11 |
        | 3 | 의존성 설치 | Gradle | npm | pip |
        | 4 | 정적 분석 | Checkstyle | ESLint | Ruff |
        | 5 | 빌드 | Gradle | npm | X (인터프리터) |
        | 6 | 테스트 | JUnit 5 | Jest | pytest |
        | 7 | Code Quality | SonarCloud | SonarCloud | SonarCloud |
        | 8 | 산출물 저장 | .jar | .next/ | X |
        
        ---
        
        ## 1.3 예상 소요 시간
        
        | 서비스 | 예상 시간 |
        | --- | --- |
        | Backend | 2~3분 |
        | Frontend | 2~3분 |
        | AI | 1~2분 |
        | **총합** | **5~8분** |
    
    1. 테스트 커버리지 목표
    
    ## 1.2 테스트 커버리지 목표
    
    **MVP1 단계 기준:**
    
    - 목표: 빠른 배포 → 시장성 검증
    - 테스트: 핵심 기능만 최소한으로
    
    ---
    
    **서비스별 목표:**
    
    | 서비스 | 목표 | 근거 |
    | --- | --- | --- |
    | Backend | 40% | 핵심 API만 테스트 |
    | Frontend | 30% | UI 테스트 비용 높음, 수동 테스트로 대체 |
    | AI | 30% | 외부 API 의존, 수동 테스트로 대체 |
    
    ---
    
    **MVP1에서 테스트할 것:**
    
    | 서비스 | 테스트 대상 | 테스트 안 함 |
    | --- | --- | --- |
    | Backend | 로그인, 핵심 API | 관리자 기능, 예외 케이스 |
    | Frontend | 주요 페이지 렌더링 | 모든 UI 인터랙션 |
    | AI | 응답 정상 여부 | 엣지 케이스 |
    
    ---
    
    **Backend 커버리지 도구 비교:**
    
    | 항목 | JaCoCo | Cobertura | Clover |
    | --- | --- | --- | --- |
    | 비용 | $0 | $0 | 유료 |
    | Gradle 연동 | O (기본) | △ | O |
    | 설정 시간 | 5분 | 10분 | 15분 |
    | 리포트 형식 | HTML, XML | HTML, XML | HTML |
    
    **선택: JaCoCo** (무료, Gradle 기본 지원, 설정 5분)
    
    ---
    
    **Frontend 커버리지 도구 비교:**
    
    | 항목 | Jest Coverage | Istanbul | c8 |
    | --- | --- | --- | --- |
    | 비용 | $0 | $0 | $0 |
    | Jest 연동 | O (내장) | O | △ |
    | 설정 시간 | 0분 | 5분 | 5분 |
    | 리포트 형식 | HTML, JSON | HTML, JSON | HTML |
    
    **선택: Jest Coverage** (무료, Jest 내장, 설정 0분)
    
    ---
    
    **AI 커버리지 도구 비교:**
    
    | 항목 | pytest-cov | coverage.py |
    | --- | --- | --- |
    | 비용 | $0 | $0 |
    | pytest 연동 | O (바로 사용) | △ (설정 필요) |
    | 설정 시간 | 3분 | 10분 |
    | 리포트 형식 | HTML, XML | HTML, XML |
    
    **선택: pytest-cov** (무료, pytest와 바로 연동, 설정 3분)
    
    ---
    
    **최종 선택:**
    
    | 서비스 | 도구 | 비용 | 설정 시간 |
    | --- | --- | --- | --- |
    | Backend | JaCoCo | $0 | 5분 |
    | Frontend | Jest Coverage | $0 | 0분 |
    | AI | pytest-cov | $0 | 3분 |
    | **총합** |  | **$0** | **8분** |
    
    ---
    
    **결론:**
    
    | 항목 | 내용 |
    | --- | --- |
    | Backend | 40% (JaCoCo) |
    | Frontend | 30% (Jest Coverage) |
    | AI | 30% (pytest-cov) |
    | 총 비용 | $0 |
    | MVP 이후 | 60~70%로 상향 |
    1. 
    
    ## 1.3 빌드 성공/실패 조건
    
    **CI 파이프라인 통과 기준:**
    
    | 단계 | 성공 조건 | 실패 시 |
    | --- | --- | --- |
    | 정적 분석 (Lint) | 에러 0개 | 병합 차단 |
    | 빌드 | 컴파일 성공 | 병합 차단 |
    | 단위 테스트 | 전체 통과 | 병합 차단 |
    | 테스트 커버리지 | 목표 이상 | 병합 차단 |
    | Code Quality | Critical 이슈 0개 | 병합 차단 |
    
    ---
    
    **서비스별 성공 조건:**
    
    **Backend (Spring Boot)**
    
    | 항목 | 조건 |
    | --- | --- |
    | Checkstyle 에러 | 0개 |
    | Gradle 빌드 | 성공 |
    | JUnit 테스트 | 100% 통과 |
    | 커버리지 | 40% 이상 |
    | SonarCloud Critical | 0개 |
    
    **Frontend (Next.js)**
    
    | 항목 | 조건 |
    | --- | --- |
    | ESLint 에러 | 0개 |
    | npm build | 성공 |
    | Jest 테스트 | 100% 통과 |
    | 커버리지 | 30% 이상 |
    | SonarCloud Critical | 0개 |
    
    **AI (FastAPI)**
    
    | 항목 | 조건 |
    | --- | --- |
    | Ruff 에러 | 0개 |
    | pytest | 100% 통과 |
    | 커버리지 | 30% 이상 |
    | SonarCloud Critical | 0개 |
    
    ---
    
    **Warning 허용 기준 (MVP1):**
    
    | 항목 | 허용 | 근거 |
    | --- | --- | --- |
    | Lint Warning | O (최대 10개) | MVP 속도 우선 |
    | Code Quality Minor | O | 치명적 아님 |
    | Code Quality Major | O (최대 5개) | MVP 이후 수정 |
    | Code Quality Critical | X (0개) | 서비스 영향 |
    
    ---
    
    **실패 기준:**
    
    | 단계 | 실패 조건 |
    | --- | --- |
    | 정적 분석 | 에러 1개 이상 |
    | 빌드 | 컴파일 실패 |
    | 테스트 | 1개 이상 실패 |
    | 커버리지 | Backend < 40%, Frontend < 30%, AI < 30% |
    | Code Quality | Critical 1개 이상 |
    
    ---
    
    **실패 시 조치 방법:**
    
    | 실패 단계 | 원인 | 조치 방법 | 담당 |
    | --- | --- | --- | --- |
    | Lint 실패 | 코드 스타일 위반 | 에러 위치 확인 → 코드 수정 → 재Push | 개발자 |
    | 빌드 실패 | 컴파일 에러, 의존성 문제 | 로그 확인 → 코드/의존성 수정 → 재Push | 개발자 |
    | 테스트 실패 | 로직 오류 | 실패 테스트 확인 → 코드 수정 → 재Push | 개발자 |
    | 커버리지 미달 | 테스트 부족 | 테스트 코드 추가 → 재Push | 개발자 |
    | Code Quality 실패 | Critical 이슈 발생 | SonarCloud 리포트 확인 → 코드 수정 → 재Push | 개발자 |
    
    ---
    
    **실패 알림:**
    
    **실패 알림 방법 비교:**
    
    | 항목 | Discord | Slack | 이메일 |
    | --- | --- | --- | --- |
    | 비용 | $0 | $0 | $0 |
    | 설정 시간 | 10분 | 10분 | 0분 (기본) |
    | 실시간 알림 | O | O | △ (확인 지연) |
    | 모바일 알림 | O | O | O |
    | 팀 공유 | O | O | X (개인) |
    | GitHub Action 연동 | O | O | O |
    | 팀 현재 사용 | O | X | O |
    
    ---
    
    **선택: Discord**
    
    | 선택 근거 | 내용 |
    | --- | --- |
    | 비용 | $0 |
    | 팀 현재 사용 | Discord 사용 중 |
    | 실시간 알림 | O (이메일 대비 빠름) |
    | 팀 공유 | O (이메일은 개인만) |
    | 설정 시간 | 10분 |
    
    ---
    
    **결론:**
    
    | 항목 | 내용 |
    | --- | --- |
    | 알림 방법 | Discord Webhook |
    | 비용 | $0 |
    | 설정 시간 | 10분 |
    | 알림 조건 | CI 실패 시 |
    
    ---
    
    **실패 대응 프로세스:**
    
    ```
    CI 실패
       ↓
    GitHub PR에 실패 표시
       ↓
    Discord 알림
       ↓
    개발자 로그 확인
       ↓
    코드 수정
       ↓
    재Push
       ↓
    CI 재실행
       ↓
    성공 시 → 병합 가능
    
    ```
    
    ---
    
    **결론:**
    
    | 구분 | 필수 통과 | 허용 |
    | --- | --- | --- |
    | 에러 | 0개 | - |
    | Critical 이슈 | 0개 | - |
    | Warning | - | 최대 10개 |
    | Major 이슈 | - | 최대 5개 |
    | 커버리지 | 목표 이상 | - |
    | 실패 시 | 코드 수정 → 재Push | - |
    | 알림 비용 | $0 | - |
    1. 

1. 추가 자료
    1. CI 도입 전후의 변화
        1. 빌드 시간 단축
        2. ㄹ버그 발견 개선 사례