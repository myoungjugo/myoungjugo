<h1 align="center">Myoungju KO</h1>

<p align="center">
  경희대학교 컴퓨터공학<br>
  <sub>좋아하는 걸 만드는 마음엔 끝이 없으니까, 제가 필요했던 것들을 직접 만들어 왔습니다.</sub>
</p>

<p align="center">
  <a href="mailto:ddingjuko@gmail.com"><img src="https://img.shields.io/badge/Mail-ddingjuko@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/myoungjugo"><img src="https://img.shields.io/badge/GitHub-myoungjugo-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<br>

## 🚀 Projects

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="./assets/miroyiro.png" width="72" alt="MIROYIRO" /><br>
      <h3>MIROYIRO</h3>
      <sub>J-POP·애니 일정 알림 플랫폼<br>개발팀장 · 2026</sub><br><br>
      <code>FastAPI</code> <code>Spring Boot</code><br><code>PostgreSQL</code> <code>Docker</code><br><br>
      <a href="https://miroyiro-sc.tail0f3609.ts.net/status"><b>현황 화면 ▶</b></a><br>
      <a href="#miroyiro">상세 보기</a>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./assets/gelgo.png" width="72" alt="걸고" /><br>
      <h3>걸고 (Gelgo)</h3>
      <sub>앱 사용 시간 토큰 관리 Android 앱<br>팀장 · 소프트웨어공학 1조</sub><br><br>
      <code>Kotlin</code> <code>Jetpack Compose</code><br><code>Firebase</code><br><br>
      <a href="https://github.com/geolgo/geolgo_android"><b>저장소 ▶</b></a><br>
      <a href="#걸고-gelgo">상세 보기</a>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="./assets/zeus-on.png" width="72" alt="zeus-on" /><br>
      <h3>zeus-on</h3>
      <sub>그룹 벼락치기 타이머<br>6명 PR 협업 · 2025</sub><br><br>
      <code>Express</code> <code>Prisma</code><br><code>Flutter</code> <code>GCP</code><br><br>
      <a href="https://zeus-on.web.app"><b>배포 링크 ▶</b></a><br>
      <a href="#zeus-on">상세 보기</a>
    </td>
  </tr>
</table>

<br>

## 🛠 Tech Stack

<p>
  <img src="https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" />
  <br>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
</p>

<br>

<a id="miroyiro"></a>
## MIROYIRO

<img src="https://img.shields.io/badge/tests-212%20passed-2ea44f?style=flat-square" /> <img src="https://img.shields.io/badge/deployed-mini%20PC%20%C2%B7%20Docker%20Compose-2496ED?style=flat-square" /> <img src="https://img.shields.io/badge/X%20API-budget%20guard-orange?style=flat-square" />

| 구분 | 내용 |
|---|---|
| **역할** | 타 학교 연합 팀(개발 2명) 개발팀장 · Claude Code로 구현, 무엇을 만들지와 검증은 직접 |
| **배포** | 미니 PC 가동 중(2026-11-30 00:19 첫 수집) · 4개 소스 실수집 확인: 애니시아 방영 일정 139건(작품 70개) · TMDB 4건 · KOPIS 내한 공연 9건 · X 게시글 10건 *(애니메이트·애니플러스·라프텔 수집기는 구현만, 미가동)* |
| **검증** | 실패 케이스 먼저 정의 → 일부러 버그 주입 → 테스트가 깨지는지 확인 · TMDB 키가 로그에 남는 문제 발견·수정 |
| **비용 방어** | X API는 월 예산이 없으면 요청 차단 |
| **링크** | [현황 화면](https://miroyiro-sc.tail0f3609.ts.net/status) *(읽기 전용, 선발기간 한정 공개)* · [수집 서버](https://github.com/miroyiro/mryr_sc) · [BE](https://github.com/miroyiro/mryr_be) · [FE](https://github.com/miroyiro/mryr_fe) |

<br>

<a id="걸고-gelgo"></a>
## 걸고 (Gelgo)

<img src="https://img.shields.io/badge/business%20rules-13%20unit%20tests-2ea44f?style=flat-square" /> <img src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84?style=flat-square&logo=android&logoColor=white" /> <img src="https://img.shields.io/badge/storage-local%20%E2%86%94%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black" />

| 구분 | 내용 |
|---|---|
| **구현** | UsageStatsManager로 실행 앱 감지 → 약속에 있는 앱이면 토큰 차감 · 잔액 0이면 잠금 화면 오버레이 · 포그라운드 서비스 |
| **정합성** | 사용 기록을 묶음 ID로 저장해 중복 차감 방지(오프라인 큐) · 중복 차감 0건·음수 잔액 0건 규칙을 단위 시험으로 검증 |
| **설계** | domain(순수 함수, Android 의존 없음) / infra / device / ui 계층 분리 · 브리지·어댑터·싱글톤·추상 팩토리·전략 패턴 |
| **동기화** | 기기 내 저장 ↔ Firestore 자동 전환 · 6자리 초대 코드로 보호자·자녀 폰 연결 |
| **범위** | 결제·AI 판독은 가짜 어댑터, 일반 설치 앱은 OS 수준 정지가 불가해 잠금 화면 오버레이 방식 |
| **링크** | [geolgo_android](https://github.com/geolgo/geolgo_android) |

<br>

<a id="zeus-on"></a>
## zeus-on

<img src="https://img.shields.io/badge/GDG%20GCP%20study-3rd%20place-CD7F32?style=flat-square" /> <img src="https://img.shields.io/badge/GCP%20%E2%86%92%20AWS%20Lambda-redeploying-blue?style=flat-square" />

| 구분 | 내용 |
|---|---|
| **한 일** | 타이머·포인트·인증 서버 + Flutter 타이머 화면 · 배포 (디자인대 포함 6명 PR 협업) |
| **검증** | 앱 완성 전 시나리오(2명 그룹 생성~완료)를 Postman으로 검증, 라우트·로직 오류 수정 |
| **링크** | [배포 링크](https://zeus-on.web.app) · [backend](https://github.com/sopetherock/backend) · [frontend](https://github.com/sopetherock/frontend) |

<br>

<details>
<summary><b>📂 그 외 프로젝트 · 수상 · 교육</b></summary>

<br>

| 프로젝트 | 키워드 | 링크 |
|---|---|---|
| **수강신청 교환마켓** (네이버클라우드 Literacy 3조, 2026) | `Spring Boot` `MySQL` `Flyway` `Testcontainers` `k6` `NCP` · 좌석 낙관적 락 + UNIQUE, 세션 매칭 비관적 락(ID 오름차순 잠금) · 동시 20건 성공 **3 → 20건**, p95 **약 2.5배** · 셀프호스티드 러너로 **SSH 22번 인바운드 없이** NCP LB + Auto Scaling 배포 | [BE](https://github.com/ncp-03/sugang_exchange_be) · [FE](https://github.com/ncp-03/front-khu-mock-sugang-v4) |
| **haruman** (ACC 팀6) | `Node.js` `AWS Bedrock` · 채팅·인증·알림·AI 추천(5초 타임아웃 폴백), k6·Prometheus·Grafana | [team6](https://github.com/aws-cloud-clubs/2026-khu-project-team6) |
| **Goodz** (ACC Spring 스터디) | `Spring Boot` `JPA` · N+1 해결(`JOIN FETCH`, 쿼리 21 → 1번, 테스트 검증), `X-Request-Id` MDC 로깅 | [repo](https://github.com/jdk829355/2026-spring-team2) |
| **JANDI** (GDG 🥇 1위, 2025) | `FastAPI` `RabbitMQ` `GKE` · 인증·메일 서버 | [jandi-be](https://github.com/JandiProject/jandi-be) |
| **kitPass** | `Python` · 유니폼 최저가 크롤링 서버 | [repo](https://github.com/myoungjugo/kitPass_crawling) |
| **쉐어잇** (1학년, A+) | `HTML` `CSS` · 식재료 공동구매 사이트 프론트 | [repo](https://github.com/sangyeong01/share_eat_project) |
| **스터디** | 알고리즘 · FastAPI · Node.js · 크롤링 | [algorithm_study](https://github.com/myoungjugo/algorithm_study) · [fast-api-study](https://github.com/myoungjugo/fast-api-study) · [node.js_study](https://github.com/myoungjugo/node.js_study) · [crawling](https://github.com/myoungjugo/crawling) |

| 구분 | 내용 |
|---|---|
| 🏆 수상 | GDG on Campus 경희대 프로젝트 발표 1위(JANDI) · GCP 스터디 대회 3위(zeus-on) |
| 🎓 교육·동아리 | SK AI Data Academy 1기 수료 · 네이버클라우드 Literacy(수강 중) · GDG on Campus · AWS Cloud Clubs |
| 🧰 도구 | `JUnit5` `pytest` `k6` `Prometheus` `Grafana` `GitHub Actions` `Kubernetes(GKE)` |

</details>

<br>

<p align="center"><sub>This product uses the TMDB API but is not endorsed or certified by TMDB.</sub></p>
