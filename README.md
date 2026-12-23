<a href="https://ashcircle.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" width="100%" alt="김재원. 제약 조건을 이해하고, 합리적인 기술 선택으로 문제를 해결하는 백엔드 개발자">
  </picture>
</a>

성능, 비용, 운영 복잡도를 함께 따져 문제에 맞는 해결책을 고릅니다.  
기술 도입 자체보다, 그 기술이 지금 문제에 왜 맞는지 설명할 수 있는 설계를 지향합니다.

[포트폴리오](https://ashcircle.github.io) · [이력서](https://ashcircle.github.io/resume/) · [블로그](https://eshcircle.tistory.com) · eshcirc1e@gmail.com

## 프로젝트

### [Pulsemetry](https://ashcircle.github.io/projects/pulsemetry/)

AI 개발 도구의 사용 데이터를 OpenTelemetry로 수집해 조직·팀·구성원별 사용량과 비용을 보여 주는 대시보드  
`2026.06 ~ 2026.11` · AI·SW마에스트로 17기 3인 팀 · 백엔드

- 접수와 처리를 나누고 그 사이 한 곳에만 Kafka를 두는 수집 구조. Gateway는 JWT만 검증해 DB·S3·ClickHouse에 의존하지 않음
- 관측 ID를 원본의 불변값만으로 만들고 같은 관측은 최신 행으로 교체해, 재처리해도 중복되지 않는 ClickHouse 저장 구조
- k6 계단 부하 시험으로 병목을 하나씩 찾아 Kafka 배치 소비와 묶음 INSERT로 전환
- 백엔드 API·인증·집계·정규화·관측성을 맡았고 데이터 처리 파이프라인은 팀원과 함께 설계

[저장소](https://github.com/soma-376/pulsemetry-backend)

### [HI-ARC Platform](https://ashcircle.github.io/projects/hiarc/)

홍익대학교 알고리즘 학회 HI-ARC의 학회원·스터디 운영과, 문제 풀이 기록 기반 랭킹을 통합 관리하는 웹 플랫폼  
`2025.05 ~ 현재` · 백엔드 리드 · 실사용자 약 50명

- 메모리 1GB 서버에 올릴 수 없던 ChromeDriver 스크래핑을 AWS Lambda로 옮기자고 제안하고 비동기 호출로 바꿔, 약 20초의 클라이언트 대기를 제거
- 외부 API의 IP 차단에 대응해 갱신 대상을 스레드 안전 큐에 넣고 5초에 1회씩 Lambda를 거쳐 호출
- Spring Modulith 이벤트 레지스트리로 외부 동기화 실패를 기록하고 재시도

[서비스](https://intra.hiarc-official.com/) · [저장소](https://github.com/HIARC-Developers/HIARC-Platform-BE)

### [HongGwart · Overlayable](https://ashcircle.github.io/projects/honggwart/)

홍익대학교 캠퍼스의 실내외 길찾기 앱 "홍그와트"의 백엔드와, 지도 데이터를 입력하는 Chrome 확장 Overlayable  
`2026.03 ~ 2026.11` · 2026 홍익대학교 컴퓨터공학과 졸업프로젝트 · 백엔드 단독 개발

- 출발·도착 건물의 모든 출입구를 가상의 시작·종료 노드에 연결해, Dijkstra 한 번으로 최적 출입구 쌍까지 찾는 그래프 모델
- 검색의 단위인 장소와 길찾기의 단위인 노드를 분리하고 Elasticsearch 접두 일치 자동완성을 구성
- geojson.io 지도 위에 층 도면을 겹치는 Chrome 확장 Overlayable을 만들고 AI 에이전트가 입력하도록 도구와 검증 절차를 설계

[Google Play](https://play.google.com/store/apps/details?id=com.honggwart) · [App Store](https://apps.apple.com/kr/app/id6826262538) · [백엔드 저장소](https://github.com/HongGwart/Backend) · [Overlayable 저장소](https://github.com/AshCircle/Overlayable)

### [WowDevelopers Platform](https://ashcircle.github.io/projects/wowdevelopers/)

교내 개발 학회 GDGoC Hongik의 회원 관리, 스터디 운영, 행사 신청을 통합 지원하는 학회 운영 플랫폼. 2024년 1월부터 운영 중인 서비스에 2026년 1월 합류  
`2026.01 ~ 현재` · GDGoC Hongik 개발팀 · 백엔드 팀원 · develop 병합 PR 11건

- 개발·운영 서버를 인스턴스 1대로 통합하고 Cloudflare Origin Rule로 도메인별 포트를 나눠 추가 비용을 사전에 차단
- 디스코드 재연동 기능을 2주간 네 차례의 코드 리뷰를 반영해 병합하며 팀의 구조와 컨벤션을 익힘
- Sentry 알림과 트레이스로 운영 버그의 원인을 좁혀 수정

[저장소](https://github.com/gdg-hongik-univ/gdsc-server)

## 발표와 글

- `2026.04` GDGoC Hongik 26-1 스프링 시큐리티 스터디. 6주간 매회 30분 발표 · [영상](https://youtube.com/playlist?list=PLzhT5SKRqp2PMj5NOSZUlnoDRZzaX9bsZ)
- `2026.04` GDG 세미나 「Cloudflare로 개발/운영 요청 분리하기」 · [영상](https://youtu.be/zI9A1aPvI5w)
- `2025.11` GDG 세미나 「AWS Lambda로 가볍게 웹 스크래핑」 · [영상](https://youtu.be/iH53ElrWV6U)
- 글 「[내 손으로 데이터베이스를 날린, 그 후 5일간의 이야기](https://eshcircle.tistory.com/3)」. HI-ARC Platform에서 운영 DB가 삭제된 뒤 5일간의 복구 기록

## 활동과 교육

- **GDGoC Hongik** 홍익대학교 개발 학회 · 학회원 `2024.03 ~ 현재`
  - 코어팀 백엔드 파트 리드 `2026.03 ~ 2026.08`
  - 개발팀 백엔드 `2026.01 ~ 현재`
  - 프로젝트 트랙 2기 백엔드 `2024.05 ~ 2024.08`
- **HI-ARC** 홍익대학교 알고리즘 학회 · 학회원 `2024.09 ~ 현재`
  - 개발팀 백엔드 `2025.05 ~ 현재`
- **ACC Hongik** 홍익대학교 AWS 학회 · 학회원 `2025.03 ~ 2025.08`
- **Software Maestro** AI·SW마에스트로 17기 연수생 `2026.04 ~ 2026.11`
  - AWS 공식 교육 Cloud Architecture 트랙 수료 `2026.07`
  - Upstage AI 기술 교육 수료 `2026.05`. 프로젝트 "커널을 좋아하는 옆자리의 그녀"의 백엔드를 개발해 1위 프로젝트 수상
  - SAP 디자인씽킹 기획 교육 수료 `2026.04`

## 학력과 자격

- 홍익대학교 컴퓨터공학 전공 재학 `2021.03 ~ 2027.02 졸업 예정`
- AWS Certified Solutions Architect - Associate `2026.11`
- TOPCIT Level 3 `2026.10`
- PCCP Level 2 `2025.06`

## 기술

<!-- badges:start -->
**Language & Framework**  
<img src="assets/badges/java.svg" height="28" alt="Java"> <img src="assets/badges/kotlin.svg" height="28" alt="Kotlin"> <img src="assets/badges/springboot.svg" height="28" alt="Spring Boot"> <img src="assets/badges/springdatajpa.svg" height="28" alt="Spring Data JPA">

**Data**  
<img src="assets/badges/postgresql.svg" height="28" alt="PostgreSQL"> <img src="assets/badges/mysql.svg" height="28" alt="MySQL"> <img src="assets/badges/redis.svg" height="28" alt="Redis"> <img src="assets/badges/clickhouse.svg" height="28" alt="ClickHouse"> <img src="assets/badges/elasticsearch.svg" height="28" alt="Elasticsearch">

**Messaging**  
<img src="assets/badges/kafka.svg" height="28" alt="Kafka"> <img src="assets/badges/strimzi.svg" height="28" alt="Strimzi">

**AWS**  
<img src="assets/badges/aws.svg" height="28" alt="AWS"> <img src="assets/badges/ec2.svg" height="28" alt="EC2"> <img src="assets/badges/eks.svg" height="28" alt="EKS"> <img src="assets/badges/rds.svg" height="28" alt="RDS"> <img src="assets/badges/s3.svg" height="28" alt="S3"> <img src="assets/badges/lambda.svg" height="28" alt="Lambda">

**Container & CI/CD**  
<img src="assets/badges/docker.svg" height="28" alt="Docker"> <img src="assets/badges/githubactions.svg" height="28" alt="GitHub Actions">

**Cloudflare**  
<img src="assets/badges/cloudflare.svg" height="28" alt="Cloudflare"> <img src="assets/badges/r2.svg" height="28" alt="R2"> <img src="assets/badges/originrules.svg" height="28" alt="Origin Rules">

**Observability**  
<img src="assets/badges/opentelemetry.svg" height="28" alt="OpenTelemetry"> <img src="assets/badges/prometheus.svg" height="28" alt="Prometheus"> <img src="assets/badges/grafana.svg" height="28" alt="Grafana"> <img src="assets/badges/loki.svg" height="28" alt="Loki"> <img src="assets/badges/tempo.svg" height="28" alt="Tempo"> <img src="assets/badges/cloudwatch.svg" height="28" alt="CloudWatch"> <img src="assets/badges/sentry.svg" height="28" alt="Sentry">

**Test**  
<img src="assets/badges/k6.svg" height="28" alt="k6">

**Collaboration**  
<img src="assets/badges/github.svg" height="28" alt="GitHub"> <img src="assets/badges/jira.svg" height="28" alt="Jira">
<!-- badges:end -->

## 알고리즘

[![Solved.ac 프로필](http://mazassumnida.wtf/api/v2/generate_badge?boj=ashcircle)](https://solved.ac/ashcircle)
