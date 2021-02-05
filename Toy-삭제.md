## Base URL
`http://49.50.175.141:8080/api`

### Request

* url

  `/toys/{id}`

* method

  `DELETE`

* request body
  ```
  {
      "password": "password486"
  }
  ```

  |Field|Type|Description|Required|
  |-----|----|-----------|--------|
  |password|String|글을 작성한 사람이 쓴 비밀번호가 삭제할 때 다시 쓰인다|O|

### Response

* success response
  * status: 204
  * body
      ```
      {
          "message": "toy 삭제 성공!"
      }
      ```

      |Field|Type|Description|Required|
      |-----|----|-----------|--------|
      |message|String|toy 삭제 성공 메세지|O|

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
  |400|"Bad Request"|요청을 잘못한 경우|
  |401|"Entity Not Found exception"|삭제하려는 글이 없는 경우|
  |402|"패스워드 오류"|삭제하려는 글의 패스워드가 틀린 경우|