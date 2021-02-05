## Base URL
`http://localhost:8080/api`

### Request

* url

  `/toys`

* method

  `GET`

* Query Params
  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |page|Long|페이징 몇번째인지|default: 0||
  |size|Integer|페이징 크기|default: 6||
  |sort|String|정렬 기준|default: created_date||
  |organization|String List|organization 필터링|||
  |category|String List|category 필터링|||
  |skill|Long List|skill 필터링|||
  |period|Long List|period 필터링|||
  |search|String List|검색 조건|||

### Response

* success response
  * status: 200
  * body
    ```
    [
      {
        "id": 1,
        "title": "칵테일픽",
        "description": "칵테일 추천 서비스",
        "logoUrl": "https://github.com/woowacourse-teams/2020-6rinkers/blob/dev/front/public/image/logo/CocktailPick_logo_FullName_white.png",
        "category": "WEB",
        "active": "2021-02-04T16:15:30",
        "skills": [
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 1,
                "name": "java"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 2,
                "name": "javascript"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 3,
                "name": "spring"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 4,
                "name": "spring boot"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 5,
                "name": "react"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 6,
                "name": "vue.js"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 7,
                "name": "android"
            },
            {
                "createdDate": "2021-02-05T21:21:39",
                "updatedDate": "2021-02-05T21:21:39",
                "id": 10,
                "name": "ios"
            }
        ]
      },
      ...
    ]
    ```
    |Field|Type|Description|Required|
    |-----|----|-----------|--------|
    |id|Long|Toy Id|O|
    |title|String|Toy title|O|
    |description|String|Toy description|O|
    |logoUrl|String|레포지토리 이미지|O|
    |category|String|프로젝트 주제|O|
    |active|LocalDateTime|최근 깃에 push된 timestamp|O|
    |skills||프로젝트에 사용한 기술|O|
    |skills.id|Long|skill ID|O|
    |skills.name|String|skill명|O|
    |skills.createdDate|LocalDateTime|toy를 추가한 날짜|O|
    |skills.updatedDate|LocalDateTime|toy의 깃헙 레포에 push한 날짜|O|

* fail response
  ```
  {
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|message|상황|
  |------|-------|---|
  |400|"Bad Request"|요청을 올바른 방법으로 하지 않은 경우|
  |404|"Entity Not Found exception"|카테고리 선택 등을 범위 내에서 하지 않은 경우|
  |500|"서버 내부 오류"|서버 내부에서 오류가 발생했을 경우|