# 나종명

**Java · Spring 백엔드 개발자**

스포츠 데이터 조회, 회원 인증, 장비 강화 비용 계산, 게임 아이템 경매를 만들었습니다.

`Java` · `Spring Boot` · `Spring Security` · `JPA` · `PostgreSQL` · `Docker`

---

## 프로젝트

### 01. CREWS
**축구팀 성적을 팀 ID로 조회하는 스포츠 서비스** · 졸업작품

Sofascore API에서 경기 수, 승·무·패, 승점을 가져와 저장했습니다. 팀 ID로 DB에 저장된 성적 한 건을 반환하는 Spring API를 구현했습니다.

[서버 저장소](https://github.com/JM-Na/crews_springserver) · [성적 조회 구현](https://github.com/JM-Na/crews_springserver/commit/727731f)

### 02. spring-auth
**사용자명을 바꿔도 같은 회원으로 인증** · 개인 프로젝트

JWT의 식별자를 사용자명에서 DB 회원 ID로 바꿨습니다. 회원 ID 방식으로 발급한 토큰이 사용자명 변경 후에도 같은 회원으로 인증·갱신되는지 확인했습니다.

[저장소](https://github.com/JM-Na/spring-auth) · [변경 PR 및 테스트](https://github.com/JM-Na/spring-auth/pull/7)

### 03. LoaCalc
**로스트아크 장비의 강화 비용과 예상 공격력 상승률 비교** · 개인 프로젝트

상급 재련 10→30단계 비용에 마지막 구간만 반영되던 문제를 고쳐, 10→20과 20→30 구간의 비용을 합산했습니다.

[저장소](https://github.com/JM-Na/LoaCalc) · [강화 비용 계산 수정](https://github.com/JM-Na/LoaCalc/commit/2ab88a5)

### 04. SWEAT
**팀 개발과 배포 자동화** · 팀 프로젝트

Jira로 작업을 나누고 PR을 검토했습니다. 팀의 FastAPI 서비스용 Dockerfile과 Jenkins 이미지 빌드·푸시 단계를 구성했습니다.

### 05. RPG Auction
**장비 검색, Gold 입찰, 낙찰 정산을 지원하는 웹 경매장**

Spring WebFlux, R2DBC, PostgreSQL을 사용했습니다. 통합 테스트에서 가용 700 Gold로 서로 다른 경매에 500 Gold와 400 Gold를 동시에 입찰했을 때 한 건만 승인·예약되는지 확인했습니다.

[공개 저장소](https://github.com/JM-Na/rpg-auction-portfolio) · [1분 7초 시연과 화면](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/portfolio/auction-demo.md) · [입찰 요청 흐름](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/bid-request-flow.md)
