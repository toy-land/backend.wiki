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
    "title": "칵테일픽",
    "description": "칵테일 추천 서비스",
    "logoUrl": "https://github.com/woowacourse-teams/2020-6rinkers/blob/dev/front/public/image/logo/CocktailPick_logo_FullName_white.png",
    "githubIdentifier": 1,
    "password": "password486",
    "serviceLink": "https://cocktailpick.com",
    "githubLink": "https://github.com/sypark9646/springGithubAPITest",
    "organizationId": 1,
    "category": "WEB",
    "period": "LESS_THAN_SIX_MONTHS",
    "contributors": [{"githubIdentifier": 11142, "username": "toneyparky"}, {"githubIdentifier": 2212, "username": "toney123"}],
    "email": "toney@naver.com",
    "techStackIds": [1,2, 3,4,5,6,7, 10],
    "pushedAt": "2021-02-04T16:15:30"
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
      |statusCode|{{201}}|created|O|	


  * body
      ```
      {
          "message": "toy 추가 성공"
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |message|String|toy 생성 성공 메세지||O|

* fail response

  * body
  ```
  {
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |message|String|클라이언트 에러 메세지|"적당한 클라이언트 에러 메세지"|O|

  * header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |statusCode|{{400, 500}}|Bad request, Server error|O|

  |status|message|상황|
  |------|-------|------------|
  |400|"적당한 클라언트 에러 메세지."|클라이언트에서 잘못 요청|
  |500|"적당한 서버 에러 메세지"|서버 내부 오류|