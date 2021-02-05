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
      "githubIdentifier": {{String}},
      "password": {{String}},
      "serviceLink": {{Long}},
      "githubLink": [],
      "organizationId": {{Long}},
      "organizationId": {{Long}},
      "organizationId": {{Long}},
      "organizationId": {{Long}},
      "organizationId": {{Long}},
      "organizationId": {{Long}},
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |userId|String|카카오톡에서 받아오는 유저 oauthId||O|
  |userName|String|카카오톡에서 받아오는 유저 이름||O|
  |email|String|카카오톡에서 받아오는 유저 이메일||O|
  |accessToken|String|로그인 토큰||O|
  |nickName|String|유저 닉네임(중복X)||O|
  |address|Long|위치||O|
  |category|Long List|관심 종목||O|
  |intro|String|자기소개||O|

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