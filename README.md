# 나종명

Java와 Spring으로 백엔드를 개발합니다. 스포츠 기록을 수집해 팀별로 제공하는 API와 게임 아이템 거래를 처리하는 서버를 만들었습니다. 그중에서도 여러 요청이 같은 데이터를 바꾸거나 실패한 작업을 다시 실행할 때 생기는 문제를 다뤘습니다.

## 주요 프로젝트

### [NewsToon](https://github.com/JM-Na/newstoon) · 뉴스를 네 컷 만화로 읽는 서비스

여러 기사를 순서대로 만화로 만드는 과정에서 AI 응답 형식이 맞지 않아 작업이 실패했습니다. 배치를 다시 실행해도 같은 기사에서 막혔습니다. 그래서 이전 실행 기록을 확인해 응답 형식 때문에 실패한 기사는 건너뛰도록 바꿨습니다. 다음 기사가 네 컷 만화로 만들어져 게시되는지 확인하는 테스트도 추가했습니다.

[팀 개발 환경에 PostgreSQL을 연동](https://github.com/ssafy-16th-song-na/newstoon/commit/50d9997)했습니다. GitLab에서 `main` 브랜치 검증을 마치면 컨테이너 이미지를 ECR에 올리고 EC2에 배포하도록 구성했습니다.

[배치 수정](https://github.com/ssafy-16th-song-na/newstoon/commit/98b4aa3) · [재실행 테스트](https://github.com/JM-Na/newstoon/blob/ecada4eef60b6a52b880f324a237d03193af56ee/backend/src/test/java/io/newstoon/batch/NewsToonCreateJobTest.java#L442-L456) · [배포 자동화](https://github.com/ssafy-16th-song-na/newstoon/commit/a2db0cc)

### [RPG Auction](https://github.com/JM-Na/rpg-auction-portfolio) · 게임 아이템 경매장

한 계정으로 두 경매에 동시에 입찰하면 두 요청이 같은 잔액을 보고 각각 승인될 수 있습니다. 그래서 입찰자의 지갑 행을 잠근 뒤 사용 가능한 잔액을 확인하고 입찰 금액을 예약했습니다. PostgreSQL에서 두 입찰 금액의 합이 잔액을 넘는 조건으로 테스트해 한 건만 승인되는 것을 확인했습니다.

[입찰 처리 과정](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/bid-request-flow.md) · [통합 테스트](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/src/test/java/com/example/rpgauction/bidding/BidServiceIntegrationTest.java) · [시연 화면](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/portfolio/auction-demo.md)

### [CREWS](https://github.com/JM-Na/crews_springserver) · 응원하는 팀과 선수의 소식을 모아 보는 앱

다섯 명이 함께 만든 서비스에서 Spring 서버 전반을 맡았습니다. 외부 API에서 축구 순위표를 받아 팀별 경기 수와 승점 등을 저장하고, 팀 ID로 성적을 조회할 수 있게 만들었습니다. 다른 팀원이 개발한 분석 서버를 연동해 응원하는 팀의 뉴스와 여론을 앱에서 볼 수 있도록 했습니다. AWS에 배포한 뒤 팀에서 테스트했습니다.

[팀 성적 저장과 조회](https://github.com/JM-Na/crews_springserver/commit/727731f) · [분석 서버 연동](https://github.com/JM-Na/crews_springserver/blob/master/src/main/java/com/team1/finalproject/feign/TestFeignClient.java) · [앱 화면](https://github.com/JM-Na/crews_react_native)

## 그 밖의 작업

- **SWEAT** · GitHub 활동을 바탕으로 포트폴리오와 면접 질문을 만드는 서비스입니다. 네 명으로 구성된 팀에서 팀장과 인프라를 맡았습니다. Jenkins에서 컨테이너 이미지를 빌드해 저장소에 올리도록 구성하고, 카카오클라우드에 배포해 팀에서 테스트했습니다.
- **[spring-auth](https://github.com/JM-Na/spring-auth)** · 로그인 이름을 바꾼 뒤에도 같은 계정을 식별할 수 있도록 [JWT에 내부 회원 ID를 사용했습니다](https://github.com/JM-Na/spring-auth/pull/7).
- **[LoaCalc](https://github.com/JM-Na/LoaCalc)** · 로스트아크에서 어느 장비부터 강화할지 결정하기 위해 [단계별 예상 비용을 합산하고](https://github.com/JM-Na/LoaCalc/commit/2ab88a5) 1만 골드당 공격력 상승률을 비교했습니다.
