[text](url)# MINE Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](여기에_프론트엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)


<br />

## 1단계: 기술 스택 선정 
[FE - 기술 스택 Wiki](https://github.com/100-hours-a-week/4-team-IMYME-fe/wiki/%5BFE%5D-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D-%EC%84%A0%EC%A0%95)
<br />
[FE - notion Wiki](https://www.notion.so/FE-2df1734cf3f1805a9addee1d4d4ce7aa?source=copy_link)

## 2단계: 유저 플로우 차트 작성
[FE - User Flow Chart Wiki](https://github.com/100-hours-a-week/4-team-IMYME-fe/wiki/%5BS2%E2%80%90FE%5D-%EC%84%A4%EA%B3%84-2%EB%8B%A8%EA%B3%84-:-%EC%9C%A0%EC%A0%80-%ED%94%8C%EB%A1%9C%EC%9A%B0-%EC%B0%A8%ED%8A%B8-%EC%9E%91%EC%84%B1)
<br />
[Notion - User Flow Chart](https://www.figma.com/design/2Oza5im7wq6F43xRuX7rvl/MINE---User-Flow-Chart?node-id=11-1056&t=bRVnKkp3cjqMQKWv-1)
<br />
[Figma - User Flow Chart](https://www.figma.com/design/2Oza5im7wq6F43xRuX7rvl/MINE---User-Flow-Chart?node-id=11-1056&t=bRVnKkp3cjqMQKWv-1)

## 3단계: 테크스펙 작성
[FE - 테크스펙 Wiki](https://github.com/100-hours-a-week/4-team-IMYME-fe/wiki/%5BS2%E2%80%90FE%5D-%EC%84%A4%EA%B3%84-3%EB%8B%A8%EA%B3%84-:-FE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99-%EC%9E%91%EC%84%B1)
<br />
[FE - 테크스펙 Notion](https://www.notion.so/2e31734cf3f1802d89dee06da4fa2c84)
## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 |

<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목 | 케이스 규칙 |
|-----|----------|
| 폴더명, 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase |
| 컴포넌트명 | PascalCase |

**Prettier**
| 옵션 | 값 | 설명 |
|-----|---|-----|
| trailingComma |  |  |
| tabWidth |  |  |
| semi |  |  |
| singleQuote |	 |  |
| bracketSpacing |  |  |
| jsxBracketSameLine |  |  |
| printWidth |  |  |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 |  |
| TypeScript 설정 |  |
| 글로벌 환경 |  |
| 무시 폴더 |  |
| 플러그인 |  |
| 커스텀 룰 |  |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main |  |
| dev |  |

**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 기능 추가 | feature/#이슈번호 |
| 버그 수정 | bug/#이슈번호 |
| 리팩토링 | refactor/#이슈번호 |

### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat |  |
| fix |  |
| docs |  |
| style |  |
| refactor |  |
| test |  |
| chore |  |
| design |  |
| comment |  |
| rename |  |
| remove |  |
| BREAKING CHANGE |  |
| HOTFIX |  |

### PR 컨벤션
예시: Feature - 메인 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 코드 구조 개선 | |  |
| 성능 개선 | |  |
| 코드/파일 제거 | |  |
| 버그 수정 | |  |
| 긴급 수정 | |  |
| 기능 추가 | |  |
| UI/스타일 수정 | |  |
| 변경 사항 되돌리기 | |  |
| 브랜치 병합 | |  |
| 주석 추가/수정 | |  |
| DB 관련 변경 | |  |

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| 예시 라이브러리명 | 설명 작성 |
|  |  |
|  |  |

<br />

## 디자인 시스템
- [1. 컬러 시스템](링크)
- [2. 폰트 시스템](링크)
- [3. 컴포넌트 구조](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 구성 내용 작성

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |