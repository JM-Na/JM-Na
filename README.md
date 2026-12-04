# 나종명 · Java / Spring 백엔드 개발자

RPG 장비를 거래하는 웹 경매장, 게임 장비의 강화 비용을 계산하는 도구, 축구팀의 성적을 조회하는 API를 만들었습니다.

## RPG Auction · 동시 입찰에서 Gold 이중 사용 막기

Spring WebFlux, R2DBC, PostgreSQL로 만든 RPG 장비 경매장입니다. 가용 700 Gold로 두 경매에 500 Gold와 400 Gold를 동시에 입찰하는 테스트를 만들었습니다. 경매 행을 먼저 잠그고 지갑 행은 회원 ID 순서로 잠근 뒤 잔액을 확인하자 한 건만 승인됐습니다. 승인 응답을 가로챈 뒤 같은 요청을 다시 보냈을 때는 같은 응답을 받았고, 입찰 기록과 Gold 예약도 한 번만 반영됐습니다.

정산의 마지막 경매 갱신을 실패시켜 대금 지급과 아이템 이전이 함께 롤백되는지 확인했습니다. 원본 DB에 연결할 수 없는 환경에서도 새 볼륨에 백업을 복원해 거래 기록, Gold 잔액, 아이템 소유권을 대조했습니다. [저장소](https://github.com/JM-Na/rpg-auction-portfolio) · [시연 영상 (1분 7초)](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/portfolio/media/auction-demo.webm?raw=true) · [입찰 트랜잭션 설계](https://github.com/JM-Na/rpg-auction-portfolio/blob/main/docs/bid-request-flow.md)

## LoaCalc · 다음에 강화할 장비 고르기

로스트아크 캐릭터를 검색하면 강화 후보별 예상 공격력 상승률과 비용을 한 표에서 비교할 수 있는 개인 프로젝트입니다. Spring Cloud OpenFeign으로 캐릭터 정보를 묶어 받고, 거래소에서 가져온 재료 가격을 비용 계산에 사용합니다. 상급 재련 10단계에서 30단계를 고를 때 마지막 구간 비용만 표시되던 계산을 고쳐 10→20과 20→30 구간의 예상 비용을 더했습니다. [저장소](https://github.com/JM-Na/LoaCalc) · [계산 수정 전후](https://github.com/JM-Na/LoaCalc/commit/2ab88a5)

## CREWS · 팀 ID로 축구 성적 조회하기

졸업작품에서 스포츠 데이터 적재와 Spring 조회 API를 맡았습니다. 팀 기본 정보와 시즌 참가 관계를 나눠 저장하고, 외부 순위표에서 읽은 경기 수·승무패·승점을 팀 ID로 조회해 반환했습니다. [서버 저장소](https://github.com/JM-Na/crews_springserver) · [적재부터 응답까지의 변경](https://github.com/JM-Na/crews_springserver/commit/727731f)

## 팀 개발과 배포

SWEAT에서 PM과 인프라를 맡아 Jira로 작업을 배정하고 PR을 검토했습니다. 팀원이 개발한 FastAPI 서비스를 컨테이너로 실행할 수 있도록 Dockerfile을 작성하고, Jenkinsfile에 이미지 빌드·푸시와 Kubernetes 배포 단계를 구성했습니다.
