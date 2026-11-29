# Myoungju KO · 경희대 컴퓨터공학
<p align="center">좋아하는 걸 만드는 마음엔 끝이 없으니까, 제가 필요했던 것들을 직접 만들어 왔습니다.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
</p>

## 🎤 MIROYIRO · J-POP·애니 일정·소식 알림 (개발팀장, 2026)
- `FastAPI 수집 서버` `Spring Boot` `PostgreSQL` `Docker Compose` · 타 학교 연합 팀(개발 2명)
- **배포**: 미니 PC 가동 중(2026-11-30 00:19 첫 수집) · 확인된 실수집 애니시아 139건 · TMDB 4건 · KOPIS·X 확인 중 *(애니메이트·애니플러스·라프텔 수집기는 구현만, 미가동)*
- **검증**: 실패 케이스 먼저 정의 → 일부러 버그 주입 → 테스트가 깨지는지 확인 · 212개 통과 · TMDB 키가 로그에 남는 문제 발견·수정
- **비용 방어**: X API는 월 예산이 없으면 요청 차단
- 🔗 [현황 화면](https://miroyiro-sc.tail0f3609.ts.net/status) *(읽기 전용, 선발기간 한정 공개)* · [수집 서버](https://github.com/miroyiro/mryr_sc) · [BE](https://github.com/miroyiro/mryr_be) · [FE](https://github.com/miroyiro/mryr_fe)

## 🔒 수강신청 교환마켓 · 동시성 (네이버클라우드 Literacy 3조, 2026)
- `Spring Boot` `MySQL` `Flyway` `Testcontainers` `k6` `NCP`
- **동시성**: 좌석 낙관적 락 + UNIQUE · 세션 매칭 비관적 락(ID 오름차순 잠금으로 순환 대기 제거) · 동시 20건 성공 **3 → 20건**, p95 **약 2.5배**
- **배포**: GitHub Actions 셀프호스티드 러너 · **SSH 22번 인바운드 없이** NCP LB + Auto Scaling
- 🔗 [BE](https://github.com/ncp-03/sugang_exchange_be) · [FE](https://github.com/ncp-03/front-khu-mock-sugang-v4)

## ⚡ zeus-on · 그룹 벼락치기 타이머 (🥉 GCP 스터디 대회 3위, 2025)
- `Express` `Prisma` `PostgreSQL` `Firebase` `Flutter` `GCP` · 디자인대 포함 6명 PR 협업
- 타이머·포인트·인증 서버 + Flutter 타이머 화면 · 앱 완성 전 시나리오(2명 그룹 생성~완료)를 Postman으로 검증, 라우트·로직 오류 수정
- GCP 배포 → AWS Lambda + Neon 재배포 중 · 🔗 [backend](https://github.com/sopetherock/backend) · [frontend](https://github.com/sopetherock/frontend)

<details>
<summary><b>그 외 프로젝트 · 수상 · 교육</b></summary>

- **haruman** (ACC 팀6): `Node.js` `AWS Bedrock` · 채팅·인증·알림·AI 추천(5초 타임아웃 폴백), k6·Prometheus·Grafana · [team6](https://github.com/aws-cloud-clubs/2026-khu-project-team6)
- **Goodz** (ACC Spring 스터디): `Spring Boot` `JPA` · N+1 해결(`JOIN FETCH`, 쿼리 21 → 1번, 테스트 검증), `X-Request-Id` MDC 로깅 · [repo](https://github.com/jdk829355/2026-spring-team2)
- **JANDI** (GDG 🥇 1위, 2025): `FastAPI` `RabbitMQ` `GKE` · 인증·메일 서버 · [jandi-be](https://github.com/JandiProject/jandi-be)
- **kitPass**: 유니폼 최저가 크롤링 서버 · [repo](https://github.com/myoungjugo/kitPass_crawling)
- **쉐어잇** (1학년, A+): 식재료 공동구매 사이트 프론트 · [repo](https://github.com/sangyeong01/share_eat_project)
- 스터디: [algorithm_study](https://github.com/myoungjugo/algorithm_study) · [fast-api-study](https://github.com/myoungjugo/fast-api-study) · [node.js_study](https://github.com/myoungjugo/node.js_study) · [crawling](https://github.com/myoungjugo/crawling)
- 수상: GDG on Campus 경희대 프로젝트 발표 1위(JANDI), GCP 스터디 대회 3위(zeus-on)
- 교육·동아리: SK AI Data Academy 1기 수료 · 네이버클라우드 Literacy(수강 중) · GDG on Campus · AWS Cloud Clubs
- `JUnit5` `pytest` `k6` `Prometheus` `Grafana` `GitHub Actions` `Kubernetes(GKE)`

</details>

📫 ddingjuko@gmail.com

<sub>This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>
