## Base URL
`http://localhost:8080/api`

## DropDown Box API

### Request

* url

  `/skills`

* method

  `GET`

### Response

* success response
  * status: 200
  * request body
    ```
    {
      "message": "skill 조회 성공",
      "data": [
        {
          "id": 1,
          "name": "Java"
        },
        ...
      ]
    }
    ```
    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |message|String|skill 목록 성공 메세지|"skill 조회 성공"|O|
    |data||||O|
    |data.id|Long|skill ID||O|
    |data.name|String|skill명||O|


* fail response
  * status: 500
    ```
    {
      "message": {{String}}
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |message|String|오류 실패 메세지|"서버 내부 오류"|O|


- - -

### Request

* url

  `/organizations`

* method

  `GET`

### Response

* success response
  * status: 200
  * request body
    ```
    {
      "message": "organization 조회 성공",
      "data": [
        {
          "id": 1,
          "name": "SOPT"
        },
        ...
      ]
    }
    ```
    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |message|String|organization 목록 성공 메세지|"organization 조회 성공"|O|
    |data||||O|
    |data.id|Long|organization ID||O|
    |data.name|String|organization명||O|


* fail response
  * status: 500
    ```
    {
      "message": {{String}}
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |message|String|오류 실패 메세지|"서버 내부 오류"|O|

