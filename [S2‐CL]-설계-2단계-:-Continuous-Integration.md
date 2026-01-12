# 체크리스트

- [ ]  정적 파일 → 코드 컨벤션, 이런거
- [x]  브랜치별로 ci
- [ ]  ci 실패했을 때, 어떻게 할건지

# 1. CI 필요성
## 1.1 서비스 관점에서 CI의 필요성

| 항목 | 설명 | 사유 |
|------|-------------------------|---------|
| 배포 환경 | 빅뱅 배포 | 빠른 개발 구축 |
| 테스팅 환경 | 배포서버와 동일하거나 비슷한 환경으로 테스팅 인스턴스를 하나 추가한다. | 많은  문제를 찾아서 실제 배포서버에서는 문제가 일어나지 않게 하기 위해 |
| 깃 브랜치 전략 | 스테이징 서버와 배포 서버는 별도의 브랜치 분리 | 빅뱅 배포 특성상, 배포 실패시 서비스 중단이라는 위험이 있기 때문에 배포환경과 동일한 별도의 테스트 서버 할당 |
| 배포 반영 방법 | Github PR | 실제 문제 없는 코드라는 것을 확인하고 반영을 해야하기 때문 |
| 병합 전 확인 항목 | 빌드 실패, 의존성 충돌, 병합 오류, 테스트, 품질 관리 | 1. 문제가 있는 코드는 자체 서비스 뿐만 아니라 다른 서비스에게도 연관이 가고 결국 사용자 경험에 영향이 가기 때문에 배포서버에 반영될 코드는 여러번의 확인이 필요 <br><br> 2. 빅뱅배포 특성상, 한번 배포시 다른 서비스도 재 배포하기 때문에 다른 서비스도 다운이 되고 그 시간동안 트래픽을 받을 수 없는 좋지 않은 상태가 발생할 수도 있기 때문에, 잦은 배포는 지양해야함 -> 코드가 문제가 있을 시, 롤백으로 인한 재배포 -> 서비스 다운 -> 사용자 이탈률 증가 <br><br> 3. 테스팅 서버 특성상, 로컬에서 발견할 수 없는 많은 에러를 찾아야 하기 때문에 로컬에서 확인할 수 없는 버그를 잡기 위한 CI 필요 |

> 아래는 구체적인 PR 수락 전 확인 항목의 구체적인 예시

## 1.2 배포 환경에서의 빌드 실패

### 1.2.1 문제
로컬 빌드 성공 → 배포 환경 실패

### 1.2.2 원인
로컬 ≠ 배포 환경 (OS, 버전, 설정 차이)

### 1.2.3 해결 방안 비교
| 항목 | 로컬 = 배포 환경 동일화 | CI 사용 |
|------|-------------------------|---------|
| 초기 설정 | 개발자 4명 × PC 설정 | CI 파이프라인 1회 |
| 환경 변경 시 | 4명 전원 업데이트 | yml 파일 1개 수정 |
| 세팅 실수 시 | 4명 전원 재설정 | CI 설정만 수정 |
| 관리 대상 | 서버 1개 + PC 4개 | CI 설정 파일 1개 |

### 1.2.4 결론 
| 항목 | 변경 사항 | 상태 |
|------|-------------------------|---------|
| CI 사용 시 관리 포인트 | 5개 → 1개 | 감소 |


## 1.3 의존성 충돌

### 1.3.1 문제
개발자별 라이브러리, 런타임 및 도구 등의 불일치

### 1.3.2 예시
| 버전 | 삭제 요청 함수 |
|------|----------------|
| Express 4.x | `app.del()` |
| Express 5.x | `app.delete()` (del 삭제됨) |

> 출처 ![alt text](image.png)


### 1.3.3 문제 상황

| 개발자 | Express 버전 | 사용 함수 | 로컬 빌드 |
|--------|--------------|-----------|-----------|
| A | 4.x | `app.del()` | 성공 |
| B | 5.x | `app.delete()` | 성공 |
| 병합 후 | ? | 충돌 | 실패 |

### 1.3.4 해결
CI에서 통일된 환경으로 빌드 → 병합 전 충돌 발견
    
## 1.4 병합 오류

### 1.4.1 문제 예시


| 항목 | 설명 | 사유 |
|------|-------------------------|---------|
| 휴먼 에러 | 로컬에서 Pull 받고 빌드하면 해결 가능하지만, Pull을 받았는데 빌드 안 하고 바로 푸시 가능성 존재 | 인간의 실수 |

### 1.4.2 해결
CI가 병합 전 자동으로 빌드 → 1.4.1 과 같은 문제 발견

### 1.4.3 효과
휴먼 에러 방지 → 개발 속도 향상

## 1.5 테스트

### 1.5.1 테스트 이유
코드가 의도대로 동작하는지 확인하기 위해

### 1.5.2 CI에 테스트 적용 필요성
| 필요 이유        | 설명    |
| ------------ |------------------------------------------------------- |
| 로컬에서 테스트를 안돌린 경우 | 테스트를 실행하지 않고도 코드가 병합될 수 있어서, CI에서 자동으로 테스트를 돌려 실행되지 않는 것은 막아야 한다. |
| 로컬과 배포 환경의 차이  | 로컬과 배포 서버의 OS·버전·설정이 달라서 로컬에서는 성공해도 배포에서는 실패할 수 있다.   |



## 1.6 품질 관리 
| 항목 | 설명 | 가능성 | 필요 | 
|------|-------------------------|---------|--|
| 팀원 상황 | 백엔드 개발자가 2명이서 협업을 하는 상황뿐만아니라 서로의 코드에 대한 지식이 어느정도 있는 상황 | 코드 리뷰 및 약간의 협업 가능성 존재  | 별도의 정적 코드 컨벤션 일치 분석 및 최적화 필요 |
| 필요한 품질 관리 항목 | 코드 스타일, 하드코딩 체킹, 중복 코드 체킹 | 로컬에서 해당 품질 관리를 실행하지 않을 가능성 존재  | 해당 품질관리 항목들을 강제하는 상황 필요 -> CI |







# 2. CI Tool 선택

## 2.1 상황
| 항목 | 설명 | 목표 |
|------|-------------------------|---------|
| 금액 | MVP 지원 비용 127만원 (300 크레딧 + KBT AWS 100만원) -> MVP1 할당 비용 20만원   | CI/CD 비용 월간 1만원 이하 목표  |

## 2.2 4주 CI 예상 사용 시간


| 서비스 | 인원 | 하루 PR | 4주 총 PR | CI 1회 소요 | 예상 사용량 |
|--------|------|---------|-----------|-------------|-------------|
| Backend | 2명 | 4개 | 80개 | 5~8분 | 400~640분 |
| Frontend | 1명 | 2개 | 40개 | 5~8분 | 200~320분 |
| AI | 1명 | 2개 | 40개 | 5~8분 | 200~320분 |
| 총합 | 4명 | 8개 | 160개 | | 800~1,280분 |

## 2.3 Github Actions 선정
GitHub Actions 선택 → 무료 + 서버 관리 불필요 + 설정 간단


| 항목 | ✅ GitHub Actions | GitLab CI | Jenkins |
|------|----------------|-----------|---------|
| 무료 한도 | 2,000분/월 | 400분/월 | 무제한 |
| 예상 사용량 | 800~1,280분 | 800~1,280분 | 800~1,280분 |
| 초과 | X | O (400~880분) | X |
| 초과 비용 | $0 | $2~4.4 | $0 |
| 서버 비용 | $0 | $0 | $5~20/월 |
| 총 비용 | $0 | $2~4.4 | $5~20 |
| 추가 서버 필요 | X | X | O |
| 설정 난이도 | 하 | 중 | 상 |
| 커버 가능 | O | X | O (비용 발생) |




# 3. CI 파이프라인 설계 

## 3.1 CI 파이프라인

### 3.1.1 설명

| 항목 | 내용 |
|------|------|
| 원리 | 빠른 단계 → 느린 단계 순서로 실행 |
| 장점 | 앞에서 실패하면 뒤에 안 돌림 → 시간 절약 -> CI 비용 절약 |
| 예시 | Lint 실패 → 빌드/테스트 스킵 → 5~10분 절약 |

### 3.1.2 순서

| 순서 | 단계 | 소요 시간 | 순서 이유 |
|------|------|-----------|-----------|
| 1 | Lint | 몇 초 | 코드 실행 X, 가장 빠름 → 실패 시 바로 중단 |
| 2 | Code Quality | 몇 초~1분 | 코드 실행 X, 빠름 |
| 3 | 빌드 | 1~3분 | 컴파일 필요, 테스트 전 필수 |
| 4 | 단위 테스트 | 1~3분 | 개별 함수 테스트, 통합보다 빠름 |
| 5 | 통합 테스트 | 3~5분 | DB/API 연동, 가장 느림 |
| 6 | 저장 | 몇 초 | 모든 단계 통과 후 산출물 저장 |


    
## 3.2 정적 분석 단계
### 3.2.1 파트별 정적 분석 필요성
백엔드는 전부 필요, 하지만 프론트와 AI는 혼자 개발하기 때문에 Lint와 Code Quaility 불필요 하다고 판단

| 항목 | 백엔드 (2명) | 프론트 (1명) | AI (1명) | 비용 | 이유 |
|------|-------------|--------------|----------|------|------|
| Lint | O | X | X | $0 | 1. 2명 협업 → 스타일 통일 필요 2. 1명 → 본인만 봄 |
| Code Quality | O | X | X | $10/월 | 함수 길이, 중복 코드, 복잡도 체크 |
| 보안 취약점 | O | O | O | $0 | SonarCloud에 포함 / 디스콰이엇 배포 → 외부 노출 |
| 의존성 취약점 | O | O | O | $0 | Dependabot 무료, 자동 설정 |

### 3.2.2 Tool

#### 3.2.2.1 Lint (문법 스타일 오류)

##### 가. Backend (Spring Boot)

###### 1) 선택
비용이 0$이고 설정 시간이 5분이내인 CheckSylte 선택

| 항목 | ✅ Checkstyle  | PMD | SpotBugs |
|------|------------|-----|----------|
| 비용 | $0 | $0 | $0 |
| 실행 속도 | 빠름 (몇 초) | 보통 (10~30초) | 느림 (1분+) |
| 설정 시간 | 5분 | 10분 | 15분 |
| 문법/스타일 | O | O | X |

###### 2) 설정 파일

build.gradle

```groovy
plugins {
    id 'checkstyle'
}

checkstyle {
    toolVersion = '10.12.5'
    configFile = file("${rootDir}/config/checkstyle/checkstyle.xml")
}

checkstyleMain {
    source = 'src/main/java'
}

checkstyleTest {
    source = 'src/test/java'
}
```

config/checkstyle/checkstyle.xml

```xml
<?xml version="1.0"?>
<!DOCTYPE module PUBLIC
    "-//Checkstyle//DTD Checkstyle Configuration 1.3//EN"
    "https://checkstyle.org/dtds/configuration_1_3.dtd">

<module name="Checker">
    <module name="TreeWalker">
        <!-- 들여쓰기 -->
        <module name="Indentation">
            <property name="basicOffset" value="4"/>
        </module>
        
        <!-- 안 쓰는 import -->
        <module name="UnusedImports"/>
        
        <!-- 줄 길이 -->
        <module name="LineLength">
            <property name="max" value="120"/>
        </module>
        
        <!-- 네이밍 규칙 -->
        <module name="MethodName"/>
        <module name="LocalVariableName"/>
        <module name="ConstantName"/>
    </module>
</module>
```

GitHub Actions yml

```yaml
- name: Checkstyle
  run: ./gradlew checkstyleMain checkstyleTest
```



##### 나. Frontend (Next.js)

###### 1) 선택
비용이 $0이고 Next.js 기본 내장인 ESLint 선택

| 항목 | ✅ ESLint | JSHint | StandardJS |
|------|--------|--------|------------|
| 비용 | $0 | $0 | $0 |
| 실행 속도 | 빠름 (몇 초) | 빠름 (몇 초) | 빠름 (몇 초) |
| 설정 시간 | 5분 | 5분 | 3분 |
| Next.js 공식 지원 | O | X | X |

###### 2) 설정 파일

.eslintrc.json

```json
{
  "extends": [
    "next/core-web-vitals",
    "eslint:recommended"
  ],
  "rules": {
    "no-unused-vars": "error",
    "no-console": "warn",
    "semi": ["error", "always"],
    "quotes": ["error", "single"],
    "indent": ["error", 2]
  }
}
```

package.json

```json
{
  "scripts": {
    "lint": "next lint"
  }
}
```

GitHub Actions yml

```yaml
- name: ESLint
  run: npm run lint
```





##### 다. AI (FastAPI)

###### 1) 선택
비용이 $0이고 Flake8보다 10~100배 빠른 Ruff 선택

| 항목 | ✅ Ruff | Flake8 | Pylint |
|------|------|--------|--------|
| 비용 | $0 | $0 | $0 |
| 실행 속도 | 가장 빠름 (10~100배) | 보통 | 느림 |
| 설정 시간 | 3분 | 5분 | 10분 |

###### 2) 설정 파일

pyproject.toml

```toml
[tool.ruff]
line-length = 120
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
]
ignore = [
    "E501",  # line too long (별도 설정)
]

[tool.ruff.per-file-ignores]
"__init__.py" = ["F401"]  # unused import 허용
```

requirements.txt

```
ruff==0.1.9
```

GitHub Actions yml

```yaml
- name: Ruff
  run: ruff check .
```


##### 라. Lint 총합

| 파트 | 선택 | 비용 | 설정 시간 |
|------|------|------|-----------|
| Backend | Checkstyle | $0 | 5분 |
| Frontend | ESLint | $0 | 5분 |
| AI | Ruff | $0 | 3분 |
| 총합 | | $0 | 13분 |


---

#### 3.2.2.2 Code Quality (함수 길이, 중복 코드, 복잡도, 보안 취약점)

Code Quality 도구 비교

| 항목 | SonarQube (Self-hosted) | SonarCloud |
|------|-------------------------|------------|
| 비용 | $0 | $10+/월 |
| 추가 서버 | O | X |
| 메모리 | 2GB+ | 0 |
| 설정 시간 | 30분+ | 10분 |
| 함수 길이 | O | O |
| 복잡도 | O | O |
| 중복 코드 | O | O |
| 보안 취약점 | O | O |

---

SonarQube 불가 이유

| 항목 | 수치 |
|------|------|
| 전체 메모리 | 4GB |
| 앱 사용량 | 2.1GB |
| 여유 | 1.9GB |
| SonarQube 필요 | 2GB+ |
| 결과 | 설치 불가 |

---

선택: SonarCloud

| 항목 | 내용 |
|------|------|
| 메모리 | 단일 인스턴스 여유 없음 → Self-hosted 불가 |
| 비용 비교 | 추가 서버 $5~20/월 vs SonarCloud $10/월 |
| 설정 시간 | 10분 (SonarQube 대비 20분 절약) |
| 서버 관리 | 필요 없음 |
| 비용 | $10/월 |

---

#### 3.2.2.3 의존성 취약점

| 항목 | Dependabot | Snyk |
|------|------------|------|
| 비용 | $0 | $0 (무료 플랜) |
| GitHub 연동 | O (기본 내장) | O |
| 설정 시간 | 0분 (자동) | 10분 |
| 자동 PR 생성 | O | O |

선택: Dependabot

| 항목 | 내용 |
|------|------|
| 선택 이유 | GitHub 기본 내장, 설정 필요 없음 |
| 비용 | $0 |

---

#### 3.2.2.4 정적 분석 총 비용

| 항목 | 도구 | 비용 |
|------|------|------|
| Lint | Checkstyle, ESLint, Ruff | $0 |
| Code Quality | SonarCloud | $10/월 |
| 의존성 취약점 | Dependabot | $0 |
| 총합 | | $10/월 |
3.2.2.1 백엔드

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