# 나종명

**Java · Spring 백엔드 개발자**

스포츠 데이터 조회, 회원 인증, 장비 강화 비용 계산, 게임 아이템 경매를 만들었습니다.

`Java` · `Spring Boot` · `Spring Security` · `JPA` · `PostgreSQL` · `Docker`

---

## 프로젝트

### 01. CREWS · 스포츠 팀 정보 서비스

- **주요 기능:** Sofascore API에서 축구 순위 데이터를 가져와 경기 수, 승·무·패, 승점을 저장합니다. 팀 ID로 저장된 성적을 조회할 수 있고, 회원은 응원하는 팀과 선수를 등록할 수 있습니다.
- **기술 스택:** Java 17 · Spring Boot 3.2.0 · Spring Data JPA · MySQL · Spring Security · OAuth2 · JWT

[서버 저장소](https://github.com/JM-Na/crews_springserver) · [팀 성적 조회 구현](https://github.com/JM-Na/crews_springserver/commit/727731f)

### 02. spring-auth · 로그인·토큰 인증 서버

- **주요 기능:** 아이디·비밀번호 로그인과 OAuth2 소셜 로그인, JWT 액세스·리프레시 토큰 발급, 액세스 토큰 갱신, 로그아웃, 사용자명·비밀번호 변경을 지원합니다. JWT는 내부 회원 ID로 계정을 식별합니다.
- **기술 스택:** Java 21 · Spring Boot 3.5.6 · Spring Security · OAuth2 Client · JWT · Spring Data JPA · H2 / MySQL 드라이버

[저장소](https://github.com/JM-Na/spring-auth) · [JWT 식별 방식 변경](https://github.com/JM-Na/spring-auth/pull/7)

### 03. LoaCalc · 로스트아크 장비 강화 비용 계산기

- **주요 기능:** 캐릭터의 장비와 거래소 재료 가격을 조회하고, 강화 후보별 예상 비용과 공격력 상승률을 계산합니다. 결과 화면에서 비용, 상승률, 만 골드당 상승률을 비교할 수 있습니다.
- **기술 스택:** Java 19 · Spring Boot 3.3.4 · Spring Cloud OpenFeign · Spring Data JPA · MySQL · Thymeleaf

[저장소](https://github.com/JM-Na/LoaCalc) · [강화 비용 계산 수정](https://github.com/JM-Na/LoaCalc/commit/2ab88a5)

### 04. SWEAT · 백엔드 서비스 배포 환경

- **담당 범위:** FastAPI 서비스용 Dockerfile과 Jenkins의 이미지 빌드·푸시 단계를 구성했습니다. Kubernetes 매니페스트로 백엔드 서비스의 배포 설정과 서비스 포트를 관리했습니다.
- **기술 스택:** Docker · Jenkins · Kubernetes · Argo CD

### 05. RPG Auction · 게임 아이템 경매장

- **주요 기능:** 장비를 강화 단계와 옵션으로 검색하고, 아이템을 경매에 등록하거나 Gold로 입찰할 수 있습니다. 서버는 입찰 금액을 예약하고, 마감 후 판매자에게 대금을 지급하고 낙찰자에게 아이템을 이전합니다.
- **백엔드:** Java 21 · Spring Boot 4.1.2 · Spring WebFlux · Spring Security · R2DBC · PostgreSQL 17 · Flyway
- **프론트엔드:** React · TypeScript · Vite

[공개 저장소](https://github.com/JM-Na/rpg-auction-portfolio) · [시연 영상과 화면](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/portfolio/auction-demo.md)
