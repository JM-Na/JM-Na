# 나종명

Java와 Spring을 주로 사용하는 백엔드 개발자입니다.

데이터를 어떻게 저장할지, 동시에 들어온 요청을 어떤 순서로 처리할지 고민하다 보면 자연스럽게 공부할 거리가 생깁니다. 저는 그렇게 배운 내용을 직접 코드에 적용해 보고, 생각한 대로 동작하는지 확인하는 과정이 즐겁습니다.

## 주요 프로젝트

### [NewsToon](https://github.com/JM-Na/newstoon) · 뉴스를 네 컷 만화로 읽는 서비스

기사를 순서대로 만화로 만드는 배치 작업에서 예외 처리를 맡았습니다. AI가 정해진 형식과 다른 응답을 보내면 작업이 중단됐습니다. 문제는 배치를 다시 실행해도 같은 기사가 먼저 선택돼 다음 기사로 넘어가지 못한다는 점이었습니다.

배치가 기사를 선택하기 전에 이전 실행 기록을 조회하고, 응답 형식 때문에 실패한 기사는 건너뛰도록 수정했습니다. 테스트에서는 같은 오류를 재현한 뒤 배치를 다시 실행해 다음 기사의 네 컷이 모두 생성되고 게시되는지 확인했습니다.

팀 개발 환경에는 PostgreSQL을 연동했습니다. GitLab CI에서 `main` 브랜치 검증을 마치면 컨테이너 이미지를 빌드해 ECR에 올리고 EC2에 배포하도록 구성했습니다.

[배치 수정](https://github.com/ssafy-16th-song-na/newstoon/commit/98b4aa3) · [재실행 테스트](https://github.com/JM-Na/newstoon/blob/ecada4eef60b6a52b880f324a237d03193af56ee/backend/src/test/java/io/newstoon/batch/NewsToonCreateJobTest.java#L442-L456) · [PostgreSQL 연동](https://github.com/ssafy-16th-song-na/newstoon/commit/50d9997) · [배포 자동화](https://github.com/ssafy-16th-song-na/newstoon/commit/a2db0cc)

### [RPG Auction](https://github.com/JM-Na/rpg-auction-portfolio) · 게임 아이템 경매장

입찰 기능을 구현하면서 한 회원이 서로 다른 두 경매에 동시에 입찰하는 경우를 생각해 봤습니다. 각각의 입찰 금액은 잔액보다 적어도 두 금액을 합하면 잔액을 넘을 수 있습니다. 경매는 서로 달라도 입찰에 쓰는 지갑은 하나이기 때문에 경매별로 잠금을 걸어도 두 요청이 같은 잔액을 읽을 수 있습니다.

그래서 PostgreSQL에서 경매 행과 회원의 지갑 행을 차례로 잠근 뒤 잔액을 확인하도록 했습니다. 한쪽에서 입찰 금액을 예약하면 다른 쪽에서는 남은 잔액을 기준으로 입찰 가능 여부를 판단합니다. 두 입찰 금액의 합이 잔액을 넘는 조건에서 동시에 입찰했고, 한 건만 승인되는 것을 확인했습니다.

[입찰 처리 과정](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/bid-request-flow.md) · [동시 입찰 테스트](https://github.com/JM-Na/rpg-auction-portfolio/blob/b06e692f2a58a0612c7f13b16afea4769c1539d5/src/test/java/com/example/rpgauction/bidding/BidServiceIntegrationTest.java#L213-L232) · [시연 화면](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/portfolio/auction-demo.md)

### [CREWS](https://github.com/JM-Na/crews_springserver) · 응원하는 팀과 선수의 소식을 모아 보는 앱

프론트엔드 3명과 백엔드 2명이 함께 만든 앱에서 Spring 서버 전반을 맡았습니다. Google과 Kakao 소셜 로그인, JWT 기반 인증을 구현했습니다.

리그와 시즌, 팀, 선수, 경기 간의 관계를 바탕으로 테이블을 설계하고 외부 스포츠 API에서 받아 온 데이터를 저장했습니다. 다른 팀원이 개발한 분석 서버를 OpenFeign으로 연동해 회원이 응원하는 팀의 뉴스와 커뮤니티 반응을 앱에서 볼 수 있도록 했습니다. 서버는 AWS에 배포해 팀에서 테스트했습니다.

[팀 성적 저장과 조회](https://github.com/JM-Na/crews_springserver/commit/727731f) · [분석 서버 연동](https://github.com/JM-Na/crews_springserver/blob/master/src/main/java/com/team1/finalproject/feign/TestFeignClient.java) · [앱 화면](https://github.com/JM-Na/crews_react_native)

## 그 밖의 작업

- **SWEAT** · GitHub 활동을 바탕으로 포트폴리오와 면접 질문을 만드는 서비스입니다. 팀장과 인프라 담당을 겸하며 Jenkins로 컨테이너 이미지 빌드와 업로드를 자동화했습니다. 카카오클라우드에 배포해 팀원들과 테스트했습니다.
- **[spring-auth](https://github.com/JM-Na/spring-auth)** · 로그인 이름을 바꾼 뒤에도 같은 계정을 식별할 수 있도록 [JWT에 내부 회원 ID를 사용했습니다](https://github.com/JM-Na/spring-auth/pull/7).
- **[LoaCalc](https://github.com/JM-Na/LoaCalc)** · 로스트아크에서 어느 장비부터 강화할지 결정하기 위해 [단계별 예상 비용을 합산하고](https://github.com/JM-Na/LoaCalc/commit/2ab88a5) 1만 골드당 공격력 상승률을 비교했습니다.
