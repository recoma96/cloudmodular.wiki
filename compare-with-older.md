# 전작과 비교

## List
> _기울임_: 개발 예정
>
> **진한 부분**: 개발중

|Item|Microcloudchip|Microcloudchip-NATURAL|CloudModular|
|---|---|---|---|
|Generation|1.0|1.5|2.0|
|Release Date|2020.12|2021.09|2022.08|
|Backend Framework|DJango(Pure)|DJango(DRF)|FastAPI|
|Frontend(Web) Framework|JQuery|React/Redux|React/Redux|
|Mobile Framework|X|X|_Dart/Flutter_|
|Other Endpoints|X|X|_Linux-CLI(Haskell)_, _Desktop(Javascript/Electron)_|
|Available Database|SQLite3|SQLite3, MySQL, MariaDB|SQLite3, MySQL, _MariaDB_, _PostgreSQL_|
|User Auth|Session|JWT|JWT|
|Password Security|X|X|bycrpt|
|테스트 전략|X|TDD(With using JSON)|TDD|
|Code Coverage|X|![](https://codecov.io/gh/SweetCase-Cobalto/microcloudchip-natural/branch/master/graph/badge.svg?token=F1Vw1qOmiu")|[![codecov](https://codecov.io/gh/SweetCase-Cobalto/cloudmodular/branch/main/graph/badge.svg?token=D7L8SNPUKF)](https://codecov.io/gh/SweetCase-Cobalto/cloudmodular)|
|RESTful|X|O|O|
|External Storage Support|X|O(선택)|O(필수)|

### Framework

그동안 DJango를 사용해왔었지만 이번에는 FastAPI로 구현이 되었습니다. DJango도 해당 프로젝트를 진행하는데 유용하지만, 아래의 이유를 고려해 FastAPI를 선택하게 되었습니다.

1. 확정성, 유연성
    * DJango는 RDB와 상호작용이나 Microservice에 특화되어 있다고 생각합니다. ```Generic View```, ```Serializer```, ```mixin```이 그 예가 됩니다. 그러나 해당 프로젝트는 RDB 뿐만 아니라 스토리지도 관리를 해야 하는 데다, 프로젝트 특성상 Microservice가 아닌 하나의 서버에 모든 기능들을 집어넣어야 합니다. 이때 자유도가 높은 프레임워크일 수록 구현이 유리하게 됩니다.
2. 앱 부팅
    * CloudModular는 앱 부팅 시, 스토리지나 데이터베이스를 검토하게 됩니다. DJango보다는 FastAPI쪽이 부팅 시 로직을 구현하기 편해서 FastAPI를 선택하게 되었습니다.

아키텍쳐를 직접 제공해 주는 DJango와는 다르게 FastAPI는 필수적인 요소들만 제공해 주기 때문에 아키텍처를 직접 설계했습니다.

### Frontend(Web)

동일하게 ReactJS로 구현됩니다.

Vue.JS 사용도 고려해봤지만, 처음부터 다시 공부를 해야 하기 때문에 기존에 사용하던 ReactJS를 사용하기로 했습니다.

### Frontend(Android)

이번 프로젝트에서는 엔드포인트 확장을 목표로 하고 있습니다. 모바일 버전은 정식 버전(v1.0)이 릴리즈 되는 대로 프로젝트를 시작할 예정입니다.

### Available Database

전 작과 일치합니다. 하지만 이번엔 PostgreSQL도 돌아갈 수 있게 작업하고 있습니다.

### User Auth

역시 JWT를 사용합니다. 그러나 전 작에서는 API를 호출할 때마다 성공 코드(2xx)와 함께 token을 업데이트를 해주는 반면, 이번 프로젝트에서는 업데이트를 해 주지 않습니다. token이 발급되는 API를 하나만 구현함으로써 무분별한 토큰 남발을 막기 위합 입니다. 토큰의 만료 기한은 30일 입니다.

### Password Security

이번에는 bycrypt로 패스워드를 암호화 해서 보안 기능을 향상시켰습니다.

### External Resource Support

MicrocloudChip-Natural에서는 내/외부 스토리지가 선택이었지만, 이번 Cloudmodular에서는 내부 스토리지를 지원하지 않습니다. 확실한 공간 확보를 위해서 입니다.

### 테스트 전략

동일하게 TDD를 도입했습니다. 그러나 전작에서는 테스트 케이스를 JSON에다 관리를 했었는데, 코드 컨벤션 이전에 테스트 내용이 가시적이지 않다는 평가를 받아 모든 테스트 정보를 테스트 코드에 작성했습니다.

### 기타 달리진 점
#### HTTP Error Code
이전 Microcloudchip-NATURAL에서는 최악의 상황이 아닌 이상 ```200```을 호출하고 에러 코드는 따로 [정의했습니다.](https://seokbong60.gitbook.io/microcloudchip-natural/v/v0.1.x/wiki-for-developers/error-code-list) 그러니 이 부분도 RestFUL에 맞지 않다는 지적을 받아, 이번 프로젝트에서는 ``401``, ```400```, ```404```등다양한 HTTP Error Code를 사용합니다.
