## HTTP 요청 메소드
- **GET**
- PUT
- **POST**
- DELETE
- HEAD
- OPTIONS
- TRACE
- CONNECT
- PATCH
## GET vs POST
### 공통점
- 서버에 무언가를 요청할 때 사용하는 방식
### 차이점
GET : 데이터 요청 => 읽거나, 검색하거나
POST : 서버로 데이터 전송 => 만들거나, 수정하거나
||GET|POST|
|------|:---:|:---:|
|**요청에 본문 존재**|N|Y|
|**성공 응답에 본문 존재**|Y|Y|
|**안전함**|Y|N|
|**멱등성(idempotent)**|Y|N|
|**캐시가능**|Y|신선도 정보 포함시|
|**HTML양식에서 사용 가능**|Y|Y|
|**리소스 전달 방식**|Query String|HTTP Body|
|**데이터 길이 제한**|Y|N|
|**HTTP 응답 코드**|200|201|

- 안전함
    - 서버의 상태를 바꾸지 않는 경우(읽기 작업만 수행)
- 멱등성
    - 동일한 요청을 한 번 보내는 것과 여러 번 연속으로 보내는 것이 같은 효과를 지니고
    - 서버의 상태도 동일하게 남는 경우

***

Get 요청은 전송할 때 URL 주소 끝에 파라미터로 포함(쿼리 스트링, QueryString)되어 전송됨


Post 전송해야될 데이터를 Http 메세지의 body(길이의 제한없이 데이터 전송 ⇒ 대용량 데이터 전송 가능)에 담아서 전송

(요청 확인은 가능하기 때문에 민감한 데이터의 경우 암호화 필요)


⇒ POST는 생성, 수정, 삭제에 사용할 수 있지만, 생성에는 POST, 수정은 PUT/PATCH, 삭제는 DELETE가 더 용도에 적절


***


[MDN - GET](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods/GET)

[MDN - POST](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods/POST)