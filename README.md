# 나종명 · Java / Spring 백엔드 개발자

게임 장비의 강화 비용을 계산하는 웹 도구와 축구팀의 성적을 조회하는 API를 만들었습니다. 외부 API의 응답이 계산이나 조회에 어떻게 쓰이는지 두 프로젝트의 코드에서 볼 수 있습니다.

## LoaCalc · 다음에 강화할 장비 고르기

로스트아크 캐릭터를 검색하면 강화 후보별 예상 공격력 상승률과 비용을 한 표에서 비교할 수 있는 개인 프로젝트입니다. Spring Cloud OpenFeign으로 캐릭터 정보를 묶어 받고, 거래소에서 가져온 재료 가격을 비용 계산에 사용합니다. 상급 재련 10단계에서 30단계를 고를 때 마지막 구간 비용만 표시되던 계산을 고쳐 10→20과 20→30 구간의 예상 비용을 더했습니다. [저장소](https://github.com/JM-Na/LoaCalc) · [계산 수정 전후](https://github.com/JM-Na/LoaCalc/commit/2ab88a5)

## CREWS · 팀 ID로 축구 성적 조회하기

졸업작품에서 스포츠 데이터 적재와 Spring 조회 API를 맡았습니다. 팀 기본 정보와 시즌 참가 관계를 나눠 저장하고, 외부 순위표에서 읽은 경기 수·승무패·승점을 팀 ID로 조회해 반환했습니다. [서버 저장소](https://github.com/JM-Na/crews_springserver) · [적재부터 응답까지의 변경](https://github.com/JM-Na/crews_springserver/commit/727731f)

## 팀 개발과 배포

SWEAT에서 PM과 인프라를 맡아 Jira로 작업을 배정하고 PR을 검토했습니다. 팀원이 개발한 FastAPI 서비스를 컨테이너로 실행할 수 있도록 Dockerfile을 작성하고, Jenkinsfile에 이미지 빌드·푸시와 Kubernetes 배포 단계를 구성했습니다.
