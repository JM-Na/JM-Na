# 나종명

Java와 Spring을 주로 사용하는 백엔드 개발자입니다.

데이터를 어떻게 저장할지, 동시에 들어온 요청을 어떤 순서로 처리할지 고민하다 보면 자연스럽게 공부할 거리가 생깁니다. 저는 그렇게 배운 내용을 직접 코드에 적용해 보고, 생각한 대로 동작하는지 확인하는 과정이 즐겁습니다.

## 주요 프로젝트

### [NewsToon](https://github.com/JM-Na/newstoon) · 뉴스를 네 컷 만화로 읽는 서비스

SSAFY 1학기 최종 관통 프로젝트로 팀원 한 명과 함께 만들었습니다. 저는 Spring Batch를 이용해 기사를 수집하고 네 컷 만화로 만들어 게시하는 과정을 구현했습니다.

그림은 한 컷씩 요청합니다. 응답이 오지 않더라도 외부 AI 서비스에서는 이미 그림을 만들고 있을 수 있어, 같은 컷을 바로 다시 요청하지 않도록 했습니다. 모의 서버에서 세 번째 컷의 응답을 늦춰 보니 배치를 새로 실행해도 추가 요청이 나가지 않았습니다. 관리자가 요청이 전달되지 않았다고 확인한 뒤 기존 작업을 재실행하자, 저장해 둔 앞의 두 컷은 그대로 쓰고 세 번째와 네 번째 컷만 요청했습니다.

독자가 만화를 보다가 질문하면 해당 기사와 관련 자료에서 문단을 찾아 답변에 인용하는 기능도 구현했습니다. 기사가 수정돼 답의 근거가 되는 구절이 사라지면 해당 질문은 추천 목록에서 빠지도록 했습니다.

[배치 재실행](https://github.com/JM-Na/newstoon/commit/ab2175e98313620eaf3269bc721fd830bd4c710e) · [모의 서버 테스트](https://github.com/JM-Na/newstoon/blob/main/backend/src/test/java/io/newstoon/batch/NewsToonCreateJobTest.java#L595-L632) · [문단 검색](https://github.com/JM-Na/newstoon/blob/main/backend/src/main/java/io/newstoon/rag/PassageMapper.java#L40-L67) · [질문 추천 기준](https://github.com/JM-Na/newstoon/blob/main/backend/src/main/java/io/newstoon/rag/ChatSuggestions.java#L38-L54) · [배포 자동화](https://github.com/JM-Na/newstoon/commit/a2db0cc148e3ff0761f090d8f18a30a983db10aa)

### [RPG Auction](https://github.com/JM-Na/rpg-auction-portfolio) · 게임 아이템 경매장

개인 프로젝트로 장비 검색과 입찰, 낙찰 후 정산까지 구현했습니다. 입찰이 승인되면 그 금액을 지갑에 예약해 두고, 다른 사람이 더 높은 금액을 제시하면 예약을 풀어 줍니다.

한 사람이 두 경매에 동시에 입찰하면 어떻게 될지 생각해 봤습니다. 경매는 두 건이지만 지갑은 하나라서 경매별로만 잠금을 걸면 두 요청이 같은 잔액을 읽을 수 있습니다. 그래서 지갑 행도 잠근 뒤 잔액 확인과 입찰 금액 예약을 한 트랜잭션에서 처리했습니다. 두 금액을 합하면 잔액을 넘는 경우에는 한 건만 승인되는 것을 테스트로 확인했습니다.

‘내 입찰 내역’은 여러 경매에 흩어진 한 회원의 입찰을 최신순으로 보여 줍니다. 그래서 회원 ID, 입찰 승인 시각, 입찰 ID 순으로 복합 인덱스를 추가했습니다. 로컬 PostgreSQL에 입찰 5만 건을 넣고 인덱스 적용 전후로 첫 페이지를 100회씩 조회해 보니 SQL 실행 시간의 중앙값이 1.354ms에서 0.031ms로 줄었습니다.

[시연 화면](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/portfolio/auction-demo.md) · [입찰 처리 과정](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/bid-request-flow.md) · [동시 입찰 테스트](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/src/test/java/com/example/rpgauction/bidding/BidServiceIntegrationTest.java#L213-L232) · [내 입찰 내역 SQL](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/src/main/java/com/example/rpgauction/bidding/query/MyBidsQueryStore.java#L37-L56) · [조회 성능 검증](https://github.com/JM-Na/rpg-auction-portfolio#조회-성능)

### [CREWS](https://github.com/JM-Na/crews_springserver) · 응원하는 팀과 선수의 소식을 모아 보는 앱

프론트엔드 3명과 백엔드 2명이 함께 만든 앱에서 Spring 서버 전반을 맡았습니다. Google과 Kakao 소셜 로그인, JWT 기반 인증을 구현했습니다.

리그와 시즌, 팀, 선수, 경기 간의 관계를 바탕으로 테이블을 설계하고 외부 스포츠 API에서 받아 온 데이터를 저장했습니다. 다른 팀원이 개발한 분석 서버를 OpenFeign으로 연동해 회원이 응원하는 팀의 뉴스와 커뮤니티 반응을 앱에서 볼 수 있도록 했습니다. 서버는 AWS에 배포해 팀에서 테스트했습니다.

[팀 성적 저장과 조회](https://github.com/JM-Na/crews_springserver/commit/727731f) · [분석 서버 연동](https://github.com/JM-Na/crews_springserver/blob/master/src/main/java/com/team1/finalproject/feign/TestFeignClient.java) · [앱 화면](https://github.com/JM-Na/crews_react_native)

## 그 밖의 작업

- **SWEAT** · GitHub 활동을 바탕으로 포트폴리오와 면접 질문을 만드는 서비스입니다. 팀장과 인프라 담당을 겸하며 Jenkins로 컨테이너 이미지 빌드와 업로드를 자동화했습니다. 카카오클라우드에 배포해 팀원들과 테스트했습니다.
- **[spring-auth](https://github.com/JM-Na/spring-auth)** · 로그인 이름을 바꾼 뒤에도 같은 계정을 식별할 수 있도록 [JWT에 내부 회원 ID를 사용했습니다](https://github.com/JM-Na/spring-auth/pull/7).
- **[LoaCalc](https://github.com/JM-Na/LoaCalc)** · 로스트아크에서 어느 장비부터 강화할지 결정하기 위해 [단계별 예상 비용을 합산하고](https://github.com/JM-Na/LoaCalc/commit/2ab88a5) 1만 골드당 공격력 상승률을 비교했습니다.
