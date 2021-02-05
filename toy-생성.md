## Base URL
`http://49.50.175.141:8080/api`

## Toy create API

### Request

* url

  `/toys`

* method

  `POST`

* request body
  ```
  {
      "title": {{String}},
      "description": {{String}},
      "logoUrl": {{String}},
      "githubIdentifier": {{Long}},
      "password": {{String}},
      "serviceLink": {{String}},
      "githubLink": {{String}},
      "organizationId": {{Long}},
      "category": {{String}},
      "period": {{String}},
      "contributors": [{{contributor}}, ...],
      "email": {{String}},
      "techStackIds": [{{Long}}, ...],
      "pushedAt": {{LocalDateTime}},
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |title|String|Toy 제목|title: "토이랜드"|O|
  |description|String|Toy 설명|description: "토이프로젝트 큐레이팅 웹 서비스"|O|
  |logoUrl|String|Toy 로고 Url|logoUrl: "https://avatars.githubusercontent.com/u/69037013?v=4"||
  |githubIdentifier|Long|github 고유 레포지토리 식별자|githubIdentifier=123123|O|
  |password|String|Toy 비밀번호|password: "password486"|O|
  |serviceLink|String|토이 프로젝트 서비스 주소|serviceLink: "https://toy-land.co.kr"|O|
  |githubLink|String|토이 프로젝트 깃헙 레포지토리|githubLink: "https://github.com/toy-land/backend"|O|
  |organizationId|Long|소속 id|organizationId: 1|O|
  |category|String|카테고리|category: "AI"|O|
  |period|String|개발 기간|period: "1주 이내"|O|
  |contributors|List contributor|기여자들|contributors:[{githubIdentifier: 123123, username: "toneyparky"}, ...]|O|
  |email|String|이메일|email: "toney@naver.com"||
  |techStackIds|List Long|기술 스택 아이디들|techStackIds: [1, 34, 88]|O|
  |pushedAt|LocalDateTime|최신 푸쉬 시간|"pushedAt": "2021-02-04T16:15:30"|O|

### Response

* success response
  
  * header

      |method|parameter|Description|Required|
      |-----|----------|-----------|--------|
      |Authorization|{{token}}|access token|O|	

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "회원가입을 축하드립니다!\n운동플래닛과 건강한 운동생활을\n시작해보세요!"
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|회원가입 성공 메세지||O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|ResponseType|message|상황|
  |------|-------|------------|-------|---|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 회원 가입을 시도했을 경우|
  |400|false|"SIGN_UP_DUPLICATE"|"동일한 이메일이 있습니다."|이미 같은 이메일을 가지고 있는 사용자가 회원 가입을 시도했을 경우|
  |400|false|"SIGN_UP_DUPLICATE"|"이미 가입한 유저입니다."|이미 같은 카카오 accessToken를 가지고 있는 사용자가 회원 가입을 시도했을 경우|
  |400|false|"SIGN_UP_DUPLICATE"|"동일한 닉네임이 있습니다."|이미 같은 닉네임을 가지고 있는 사용자가 회원 가입을 시도했을 경우|
  |400|false|"SIGN_UP_DUPLICATE"|"이미 가입한 유저입니다."|이미 같은 카카오 oauthId를 사용자가 회원 가입을 시도했을 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|