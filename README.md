# Submate Server

구독 서비스를 한곳에서 관리하는 Submate 앱의 백엔드 서버입니다.
사용자가 등록한 구독 일정에 따라 결제 내역을 자동으로 생성하고, 이를 바탕으로 월별·연별·전체 지출을 집계합니다. 회원 인증과 구독 관리 기능도 제공합니다.

<br>

## 주요 기능

### 회원 인증 및 계정 관리

- 이메일 인증, 회원가입, 로그인, 비밀번호 재설정을 제공합니다.
- 로그인 시 JWT를 발급합니다. 로그인한 사용자는 자신의 회원 정보 조회, 닉네임 변경, 회원 탈퇴를 할 수 있습니다.

### 구독 관리

- 사용자는 자신의 구독 목록을 조회하고 구독을 등록·수정·삭제할 수 있습니다.
- 월간·연간 결제 주기, 결제 금액과 통화, 무료 체험 및 해지 예정 상태를 관리합니다.

### 결제 내역 및 지출 리포트

- 구독 일정에 따라 결제 내역을 자동으로 기록하고, 앱의 캘린더에서 조회할 수 있도록 제공합니다.
- 저장된 결제 내역을 바탕으로 월별·연별·전체 지출을 집계하고, 기간별 총액과 카테고리별 지출을 제공합니다. 전체 리포트에서는 올해 예상 지출도 확인할 수 있습니다.

<br>

## 결제 내역 처리 방식

### 스케줄링 및 자동 처리

Spring Scheduling을 활용해 매일 한국 시간 00:05에 자동으로 작업을 실행합니다. 서버 시작 시에도 동일한 작업을 수행합니다.

- 환율 갱신을 시도하고, 실패하면 기존에 저장된 환율을 사용합니다.
- 해지 예정일에 도달한 구독을 해지 처리합니다.
- 기록되지 않은 결제 내역을 보완합니다.

### 결제 내역 중복 방지

구독 등록·수정·재활성화 시 첫 결제일이 당일이면 결제 내역 기록을 즉시 시도합니다.

DB에서 구독과 결제일의 조합에 고유 제약 조건을 적용하여 동일한 결제 내역이 중복 저장되지 않도록 합니다.

예를 들어 첫 결제일이 오늘인 원화 구독을 등록하면 결제 내역이 즉시 생성되고, 이후 일일 스케줄러가 같은 날짜의 결제를 처리해도 내역은 한 건만 유지됩니다.

### 외화 결제 및 환율 적용

- 기준일이 결제일 당일 또는 그 이전인 환율 중 가장 최근 값을 적용합니다.
- 결제 내역에 적용 환율, 환율 기준일, 원화 환산 금액을 함께 저장합니다.
- 적용 가능한 환율이 없으면 결제 내역 기록을 보류합니다.

<br>

## 기술 스택

| 항목 | 기술 |
|---|---|
| 언어 | Java 17 |
| 프레임워크 | Spring Boot 4.1.2 |
| 데이터베이스 | MySQL 8.0, Spring Data JPA |
| 인증 | Spring Security, JWT, BCrypt (비밀번호 해싱) |
| 이메일 | Spring Mail, Gmail SMTP |
| 외부 API | Frankfurter API (환율) |
| 스케줄링 | Spring Scheduling |
| API 문서 | springdoc-openapi, Swagger UI |
| 빌드 및 실행 | Gradle, Docker, Docker Compose |
| 배포 | GitHub Actions, AWS EC2(ubuntu 24.04) |

`main` 브랜치에 푸시하면 [GitHub Actions 워크플로](.github/workflows/deploy.yml)가 EC2에서 Docker Compose로 서버를 배포합니다.

<br>

## 배포 서버

| 항목 | 주소 |
|---|---|
| API Base URL | http://3.104.172.66:8080/api/ |
| 서버 상태 확인 | http://3.104.172.66:8080/api/health |
| Swagger UI | http://3.104.172.66:8080/swagger-ui/index.html |

<br>

## 로컬 서버 실행(선택)

Submate 앱은 이미 배포된 서버에 연결되어 있으므로 별도로 서버를 실행하지 않아도 사용할 수 있습니다.
로컬 환경에서 서버를 직접 실행하거나 API를 테스트하려면 아래 절차를 따릅니다.

서버와 MySQL을 로컬에서 함께 실행하려면 Docker와 Docker Compose가 필요합니다.

### 환경 변수 설정

프로젝트 루트에서 [`.env.example`](.env.example)을 복사해 `.env`를 만든 뒤 아래 값을 입력합니다.

| 환경 변수 | 용도 |
|---|---|
| DB_PASSWORD | MySQL 비밀번호 |
| MAIL_USERNAME | 인증 메일을 발송할 Gmail 주소 |
| MAIL_PASSWORD | Gmail SMTP 인증에 사용할 앱 비밀번호 |
| JWT_SECRET | JWT 서명에 사용하는 비밀 키 (32바이트 이상의 무작위 키를 Base64로 인코딩한 값) |

### 실행 방법

`docker-compose.prod.yml`에는 Spring 서버와 MySQL을 함께 실행하는 설정이 들어 있습니다. 프로젝트 루트에서 다음 명령을 실행합니다.

```sh
docker compose -f docker-compose.prod.yml up -d --build
```

서버와 MySQL이 함께 시작됩니다. MySQL 데이터 디렉터리(`./mysql-data`)를 처음 초기화할 때 [`db/init`](db/init)의 SQL 스크립트가 테이블을 만들고 기본 데이터와 테스트 데이터를 추가합니다.

| 항목 | 주소 |
|---|---|
| 서버 상태 확인 | http://localhost:8080/api/health |
| Swagger UI | http://localhost:8080/swagger-ui/index.html |

### Swagger UI에서 지출 리포트 확인

MySQL을 처음 초기화하면 [테스트 데이터](db/init/test-data.sql)에 정의된 계정으로 이메일 인증 없이 로그인할 수 있습니다.

1. `POST /api/auth/login`을 열고 테스트 계정의 이메일과 비밀번호를 입력해 실행합니다.
2. 응답에서 `accessToken`을 복사해 Swagger UI 상단의 `Authorize`에 입력합니다.
3. `GET /api/reports/all`을 실행하고, 응답에서 테스트 계정의 연도별 지출과 카테고리별 집계를 확인합니다.

Swagger UI에서 각 API의 요청과 응답 형식을 확인할 수 있고, API 오류 응답은 공통 형식을 따릅니다.

<br>

## 팀 내 컨벤션

### 1. 이슈 생성
```
[Type] 작업 내용
ex) [Feat] 회원가입 화면 구현
```
### 2. 브랜치 생성
```
Type/#IssueNumber-작업 내용
ex) Feat/#1-setting
```
### 3. 커밋 메시지
```
Type/#IssueNumber 작업 내용
ex) Feat/#1 로그인 화면 구현
```
### 4. PR 생성
```
[Type/#IssueNumber] 작업 내용
ex) [Feat/#1] 회원가입 및 로그인 화면 구현
```
### 5. Merge
```
Merge #IssueNumber -> develop
ex) Merge #1 -> develop

❗main 브랜치가 아닌 develop 브랜치로 merge❗
```

### Type
```
- [Feat] : 기능 구현
- [Fix] : 버그 수정
- [Mod] : 코드 및 파일 변경
- [Add] : 파일 추가
- [Delete] : 코드 및 파일 삭제
- [Refactor] : 코드 리팩토링
- [Docs] : 리드미 등의 문서 변경
- [Chore] : 환경 설정 등 기타 작업
```
