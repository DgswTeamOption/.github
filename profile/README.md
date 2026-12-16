
<p align="center">
  <img src="https://github.com/user-attachments/assets/24cdcb07-69cb-4eae-b673-499df0d18fdb" alt="Refit" width="100%">
</p>
<h1 align="center">Refit</h1>
 
<p align="center">
  <b>학원 수업의 결석부터 보강까지, 한 곳에서 관리하는 서비스 </b>
</p>

> Refit은 학생과 선생님이 수업·출결·결석·보강 일정을 함께 관리할 수 있도록 돕는 서비스입니다.
> 학생은 결석과 보강을 신청하고, 선생님은 이를 승인하며 NFC 출석으로 출석 체크합니다. 모든 일정은 캘린더 하나에서 확인할 수 있습니다.

## 문제 정의

학원이나 소규모 수업에서는 결석이 생기면 보강 일정을 메신저나 직접 만나서 조율하는 경우가 많습니다.
이 과정에서 선생님은 학생별 결석·보강 현황을 한눈에 파악하기 어렵고, 학생은 자신의 보강이 확정되었는지 확인하기 번거롭습니다.

## Refit이 해결하는 것

- **학생** — NFC로 간편하게 출석하고, 결석 신청부터 보강 신청까지 앱 안에서 끝냅니다.
- **선생님** — 수업을 만들고, 결석·보강 요청을 승인하며, 보강 가능 시간과 학생별 시간표를 관리합니다.
- **모두** — 수업일, 보강일, 결석일, 보강 대기 중인 날짜를 캘린더에서 한눈에 확인합니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 수업 | 수업 생성·참여·나가기, 수업별 홈에서 캘린더와 출결 요약 확인 |
| 출결 | NFC 태그 기반 출석 체크, 출결 내역 조회 |
| 결석 | 학생의 결석 신청 및 취소, 선생님의 승인·거절 |
| 보강 | 보강 신청·승인, 선생님의 보강 가능 시간 설정 |
| 캘린더 | 수업일·보강일·결석일·대기 중인 일정을 한 화면에서 관리 |
| 공지 | 수업별 공지 작성·조회·수정·삭제 |
| 알림 | 신청·승인 등 주요 변경 사항 알림 |
| 계정 | 이메일 인증코드 로그인, Google 소셜 로그인, 프로필 관리 |

## 서비스 흐름

```mermaid
flowchart LR
    A[학생: 결석 신청] --> B{선생님: 결석 승인}
    B -- 수락 --> C[학생: 보강 신청<br/>날짜 선택 + 사유]
    B -- 거절 --> X[결석 신청 종료]
    C --> D{선생님: 보강 승인}
    D -- 수락 --> E[캘린더에 보강 일정 반영]
    D -- 거절 --> Y[보강 신청 종료]
    E --> F[선생님: 출석 체크]
```

## 레포지토리

| 레포지토리 | 설명 | 기술 |
| --- | --- | --- |
| [Refit_Server](https://github.com/DgswTeamOption/Refit_Server) | API 서버 | Java 21, Spring Boot |
| [Refit_Web](https://github.com/DgswTeamOption/Refit_Web) | 웹 클라이언트 | React, Vite |
| [Refit_App](https://github.com/DgswTeamOption/Refit_App) | 모바일 앱 | React Native, Expo |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 21 · Spring Boot · Spring MVC · Spring Security · JWT · Spring Data JPA · MySQL · Redis · Gradle |
| Web | React · Vite · JavaScript |
| App | React Native · TypeScript · Expo Router |
| Infra | AWS EC2 · GitHub Actions |
