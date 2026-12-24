<p align="center">
  <img src="https://github.com/user-attachments/assets/24cdcb07-69cb-4eae-b673-499df0d18fdb" alt="Refit" width="100%">
</p>
<h1 align="center">Refit</h1>

<p align="center">
  <b>학원 수업의 결석부터 보강까지, 한 곳에서 관리하는 서비스</b>
</p>

> Refit은 학생과 선생님이 수업·출결·결석·보강 일정을 함께 관리할 수 있도록 돕는 서비스입니다.
> 학생은 NFC로 출석하고 결석과 보강을 신청합니다. 선생님은 신청을 승인하고 출결과 시간표를 관리합니다.
> 모든 일정은 캘린더 하나에서 확인할 수 있습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/DgswTeamOption/Refit_Web/main/public/introduce/calendar.webp" alt="학생 홈" width="23%">
  <img src="https://raw.githubusercontent.com/DgswTeamOption/Refit_Web/main/public/introduce/nfc.webp" alt="학생 수업 화면" width="23%">
  <img src="https://raw.githubusercontent.com/DgswTeamOption/Refit_Web/main/public/introduce/mobileClasses.webp" alt="선생님 홈" width="23%">
  <img src="https://raw.githubusercontent.com/DgswTeamOption/Refit_Web/main/public/introduce/mobileSchedule.webp" alt="선생님 시간표 관리" width="23%">
</p>
<p align="center">
  <sub>왼쪽부터 학생 홈 · 학생 수업 · 선생님 홈 · 선생님 시간표 관리</sub>
</p>

## 문제 정의

학원이나 소규모 수업에서는 결석이 생기면 보강 일정을 메신저나 직접 만나서 조율하는 경우가 많습니다.

- **선생님**은 학생별 결석·보강 현황을 한눈에 파악하기 어렵습니다.
- **학생**은 자신의 보강이 확정되었는지 확인하기 번거롭습니다.

## Refit이 해결하는 것

- **학생** — NFC로 간편하게 출석하고, 결석 신청부터 보강 신청까지 한 곳에서 끝냅니다.
- **선생님** — 수업을 만들고, 결석·보강 요청을 승인하며, 보강 가능 시간과 학생별 시간표를 관리합니다.
- **모두** — 수업일, 보강일, 결석일, 보강 대기 중인 날짜를 캘린더에서 한눈에 확인합니다.

## 주요 기능

| 기능 | 학생 | 선생님 |
| --- | --- | --- |
| 수업 | 수업 코드로 참여, 나가기 | 만들기, 삭제, 수업 코드 공유 |
| 캘린더 | 출석·결석·보강·대기 중인 일정 확인 | 수업별 일정 확인 |
| 시간표 | | 학생별 요일 시간표 등록, 수정, 삭제 |
| 출결 | NFC 태그로 출석(앱), 출결 내역 확인 | 날짜별 출결 관리, 월별 현황 확인, NFC 태그 관리(앱) |
| 결석 | 신청, 취소 | 승인, 거절 |
| 보강 | 가능 시간에 신청, 취소 | 가능 시간과 정원 설정, 승인, 거절 |
| 공지 | 확인 | 작성, 수정, 삭제 |
| Refit AI | | 출결·보강 정보를 물어보는 챗봇 |

이메일 인증코드 로그인(비밀번호 없음), Google 로그인, 프로필 관리, 알림은 학생과 선생님 모두 사용할 수 있습니다.

### NFC 출석

선생님이 앱으로 NFC 태그를 수업에 등록하면, 학생은 휴대폰을 태그에 대서 출석합니다.
기본 설정에서는 수업 시작 1시간 전부터 1시간 후까지 출석할 수 있고, 시작 10분이 지나면 지각으로 처리됩니다.

### 보강 관리

선생님이 보강 가능 시간과 정원을 열어두면 학생이 원하는 시간을 골라 신청합니다. 정원이 차면 더 신청할 수 없습니다.
웹에서는 학생이 원하는 시간을 직접 제안할 수도 있습니다. 승인된 보강은 캘린더에 바로 반영됩니다.

### 알림

- 결석·보강의 신청, 취소, 승인, 거절
- 새 공지와 수업 일정 변경, 학생의 수업 참여와 나가기
- 보강 시작 1시간 전 안내와 미출석 안내

### Refit AI

선생님이 채팅으로 물어보면 다음 정보를 알려줍니다.

- 학생 정보
- 이번 달 결석·보강 현황
- 보강 시간을 제안하지 않은 학생
- 신청이 많은 보강 시간 추천

## 서비스 흐름

```mermaid
flowchart LR
    A[학생: 결석 신청] --> B{선생님: 결석 승인}
    B -- 수락 --> C[학생: 보강 신청<br/>가능 시간 선택 또는 시간 제안]
    B -- 거절 --> X[결석 신청 종료]
    C --> D{선생님: 보강 승인}
    D -- 수락 --> E[캘린더에 보강 일정 반영]
    D -- 거절 --> Y[보강 신청 종료]
    E --> F[학생: 보강 수업 NFC 출석]
```

## 시스템 구성

```mermaid
flowchart LR
    W[Refit_Web<br/>React] --> S[Refit_Server<br/>Spring Boot]
    P[Refit_App<br/>React Native] --> S
    T[NFC 태그] -. 태그 인식 .-> P
    S --> DB[(MySQL)]
    S --> R[(Redis)]
    S --> G[Gemini API]
    S --> M[메일 서버]
```

- **MySQL**: 수업, 출결, 결석, 보강 등 서비스 데이터
- **Redis**: 리프레시 토큰, 이메일 인증코드
- **Gemini API**: Refit AI 챗봇 답변
- **메일 서버**: 이메일 인증코드 발송

## 레포지토리

| 레포지토리 | 설명 | 기술 |
| --- | --- | --- |
| [Refit_Server](https://github.com/DgswTeamOption/Refit_Server) | API 서버 | Java 21, Spring Boot |
| [Refit_Web](https://github.com/DgswTeamOption/Refit_Web) | 웹 클라이언트 | React, Vite |
| [Refit_App](https://github.com/DgswTeamOption/Refit_App) | 모바일 앱 (iOS, Android) | React Native, Expo |

설치와 실행 방법은 각 레포지토리의 README에 있습니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 21 · Spring Boot 4 · Spring MVC · Spring Security · JWT · Spring Data JPA · Gradle |
| Database | MySQL · Redis |
| AI | Gemini API |
| Web | JavaScript · React 19 · Vite 8 · React Router · styled-components · GSAP |
| App | TypeScript · React Native · Expo 58 · Expo Router · NFC |
| Infra | AWS EC2 · Nginx · GitHub Actions (서버 테스트) |
| API Docs | Swagger (SpringDoc OpenAPI) |
