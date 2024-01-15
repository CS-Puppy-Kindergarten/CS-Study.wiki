# 질문 리스트
1. HTTP 프로토콜에 대해 설명해주세요.

2. Http와 Https 통신 방식의 차이에 대해 설명해주세요.

3. 무상태와 비연결성에 대해 설명해주세요.



# 개념 설명 

## HTTP (HyperText Transfer Protocol)
- 서버-클라이언트 메세지 교환 프로토콜
- WWW(World Wide Web)에서 정보를 주고받기 위한 표준 프로토콜.
- html과 같은 하이퍼미디어 문자 전송을 위해 이용되는 응용프로그램 계층 프로토콜의 하나로, 인터넷 상에서 클라이언트와 서버가 데이터를 주고 받는 일종의 규약이다. 

### 프로토콜??
- 서로 **다른 하드웨어** 기기간 데이터 **통신**규약

### Request (요청)
- 클라이언트가 서버에 자원을 요청하는 행위

### Response (응답)
- 클라이언트의 요청에 따른 서버의 응답

### URI (Uniform Resource Identifier)
- 인터넷에서 특정 자원을 고유하게 식별하고 위치를 지정하는 일반적인 문자열.

### Port
- 컴퓨터 네트워크에서 프로세스간 통신을 위한 논리적인 엔드포인트를 나타낸다.
- 각 포트는 고유한 번호를 가지며 **HTTP는 80포트, HTTPS는 443번 포트**를 사용한다.

## HTTP 프로토콜 특성
### 1. Stateless
- HTTP 통신은 과거의 정보를 남기지 않고 새로운 요청을 보낼 때마다 새로운 응답을 보내게 된다.
- 그렇다면 상태를 저장하고 싶다면 어떻게 하는가??
> 쿠키   
> 세션   
> 스토리지(로컬, 세션)   


### 2. URI를 사용해 리소스 식별
- URI(Uniform Resource Identifier)는 쉽게 생각하면 서버의 리소스를 식별하는 식별자를 뜻하는데 한마디로 서버상에 있는 리소스들을 위치와 상관없이 식별할 수 있게 하는 개념이다.
- 우리가 흔히 아는 URL(Uniform Resource Locator)의 경우 URI의 하위 개념으로써 리소스들의 위치 정보를 뜻한다.
- 주소?? 식별자?? 솔직히 두 용어의 차이점을 크게 모를 것이다.
> URI: 주소에 식별자가 있으면 URI   
> URL: 리소스 위치까지만 나타낸다면 URL   

> - https://hstory0208.tistory.com/category     
> -> 위 경로는 리소스의 **실제 위치**를 나타내므로**URL**이다   

> - https://hstory0208.tistory.com/category/12
> -> 위 경로는 경로 뒤에 12라는 식별자가 붙음으로써 ../category라는 URL을 포함한 URI이다.

> - https://hstory0208.tistory.com/category?page=12   
> -> 위 경로도 마찬가지로 URL의 뒤에 쿼리(?page=12)가 붙어있으므로 URL을 포함한 URI가 된다.

> 이때 URL은 URI의 하위 개념이기 때문에 위 경로가 URI이지만 URL은 될 수 없다.  

### 3. 서버 클라이언트 구조
- 가장 잘 알고 있는 내용으로써 HTTP 통신은 서버-클라이언트 구조를 가지고 있어 클라이언트가 서버로 요청(request)를 보내면 서버는 그에 맞는 응답(response)을 보내준다.


### 4. 지속 연결 (<- 비연결성 : Connectionless)
<img src="https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/bfc33296-80bd-446b-b5f8-46772b1ce9ee" width=60% />

- HTTP 1.0에서는 HTTP가 기본적으로 연결을 유지하지 않는 모델로 사용이 됐다.
- 이때 연결을 유지하지 않는 다는 것은 요청을 보낸 다음 기다리지 않고 그냥 응답이 오면 그런가보다 하는 것
- 하지만 트래픽이 많고 큰 규모의 서비스를 운영할 때 비연결성의 한계가 보이기 때문에 지속연결 모델로 바뀌게 됨
<img src="https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/2fc0fb16-fdf0-44b9-b34f-662becfd192a" width=60% />

- 지속 연결 모델이 되면서 HTTP 통신에서 연결을 기다리는 형태로 변경됨
- 3-way-handshake가 추가됨(TCP/IP연결을 위함)



## HTTPS
- HTTP의 보안 버전으로써 데이터의 안전한 전송을 보장하기 위해 SSL(보안 소켓 계층)또는 TLS(전송 계층 보안) 프로토콜을 사용한다.

## HTTP VS HTTPS
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/b41fd72d-e5db-45b6-842b-c21f04d308b0)
- HTTP의 경우에는 평문으로 암호화되지 않은 중요한 정보를 전달하게 된다.

![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/2a0b4bf8-488e-4c9b-b406-c1169820847e)
- 반면 HTTPS의 경우 암호화된 정보를 전달해 비정상적인 사용자가 정보를 가로채더라도 데이터를 읽을 수 없음.


# HTTPS의 암호화 방식
## SSL(Secure Sockets Layer)/TLS(Transport Layer Security)
- 데이터를 암호화하는 통신 프로토콜
1) 데이터를 암호화하여 제3자가 데이터를 볼 수 없게 보호한다.
2) 데이터 변조 여부를 검증한다.
3) 상호 인증을 지원한다.

SSL(구버전) - TLS(신버전)


# SSL/TLS 이용 방식
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/bb8fed86-020c-44d7-9483-ce80ef0e6582)
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/484729ab-abf0-48ef-b38e-bc2d46efb87d)
- Client - Server의 3-way-handshake한 이후 데이터를 서로에게 보내게 된다.
- 이때 데이터를 단순히 평문으로 보낼 것인가, 암호화해서 보낼 것인가에 따라 계층이 추가가 된다.
- 무조건적으로 암호화를 하는 것이 좋은 것이 아니다. 하나의 계층을 더 거치기 때문에 그만큼 비용이 발생하게 된다.


## HTTPS의 사용 이유
1. 데이터 **기밀성** (어떻게 암호화 할 것인가?)
2. 데이터 **무결성** (조작되지 않았음을 어떻게 알 수 있는가?)
3. 통신 **상대 인증** (상대를 신뢰할 수 있는가?)
- 위 3가지를 모두 사용하고 있어야 HTTPS를 사용하고 있다고 말 할 수 있는 것이다.


## 1. 데이터 기밀성 (대칭키 암호화/ 비대칭키 암호화)

### 대칭키 암호화
- 암호화, 복호화 키가 서로 같음
- 데이터를 인코더를 통해 암호화 하면서 대칭키를 사용해 암호화를 시킨다.
- 다시 받는 사람 입장에서는 똑같은 대칭키를 활용해 암호화된 메세지를 복호화시킨다.

### 비대칭키 암호화
- 암호화, 복호화 키가 서로 다름
- 데이터를 암호화 시킬 때에는 비대칭키(공개키)를 사용해 암호화 시킨다.
- 복호화 할 때에는 자신이 가지고 있는 개인키를 활용해 복호화를 한다.


## 2. 데이터 무결성 (암호화 해시 함수)
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/d7147034-e146-485d-94cb-6b939f13b2a6)

- 해시 함수를 통해 메세지를 암호화 시키고 암호화된 메세지 두개가 같은 값을 가지고 있을 때 같은 메세지로 인식한다. 
- 해싱을 하는 위치는 클라이언트와 서버 각각 이루어짐.

## 3. 통신 상대 인증
- 통신 상대를 확인하지 않는다면 비정상적인 서버를 구별할 수 없다.
- 데이터를 전송할 때 클라이언트가 단순히 암호화된 메세지를 보낸다 하더라도 메세지를 받는 상대가 
비정상적인 서버라면 문제가 발생함.
- 때문에 인증기관(Certificate Authority)을 도입해서 인증 서버가 서버와 클라이언트 간 확인 작업을 할 수 있게 해준다.

### 인증기관 절차
1. 서버가 서버 정보를 인증기관에 전송해서 암호화 된 서버 인증서를 발급 받음
2. 서버가 서버 인증서를 클라이언트에게 전송
3. 클라이언트 측에서는 서버 인증서를 통해 해당 서버가 인증된 서버인지 아닌지를 판별할 수 있음
그런데 그러면 서버 인증서를 가짜로 만들면 되는거 아니야??


### 인증서 체인
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/5548d592-1b66-4467-8927-7189c00a61ef)
- 인증서는 단순히 하나의 인증서로 확인 하는 것이 아니라 중간 인증서 -> Root 인증서를 확인하면서 인증을 확인하게 된다.


## HTTP 통신 흐름

<img src="https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/4329bfe0-99c4-4711-b906-1c7e1f9e3f31" width=40%>   

1. 정상적인 서버가 서버 정보, 서버 공개키를 가지고 인증기관으로 전송
2. 인증 기관은 전달 받은 서버 정보, 서버 공개키를 통해서 CA 개인키로 암호화 -> SSL 인증서(앞서 말한 서버 인증서)를 발급

<img src="https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/0b3d2148-3410-4faf-938f-af4b3ff3a35c" width=40%>    

3. 서버는 SSL 인증서를 저장하고 있는다.
4. 클라이언트는 인증 기관에 CA 공개키를 요청해서 발급 받고 서버에서는 SSL 인증서를 전달 받는다.
5. SSL 인증서를 CA 공개키를 활용해 검증
<img src="https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/6bacdc93-52aa-4235-9e30-b0049129b642" width=50%>

6. 검증된 사이트가 맞다고 생각이 된다면 클라이언트는 클라이언트 대칭키를 생성
7. 서버의 공개키로 클라이언트의 대칭키를 암호화하여 서버에게 전송
8. 서버는 자신의 개인키를 활용해서 클라이언트의 대칭키를 확인
9. 이로써 서로 같은 클라이언트 대칭키를 가지고 있기 때문에 자연스러운 HTTPS 통신이 가능하다.

# 출처
[우아한테크코스 데코톡](https://www.youtube.com/watch?v=KpyzbEFYE_E&list=PLgXGHBqgT2TvpJ_p9L_yZKPifgdBOzdVH&index=54)    
[우테코 헌치, 써머의 HTTP](https://www.youtube.com/watch?v=IjxkKQvn8Bc)    
[백엔드-로드맵-HTTP는-무엇일까요](https://inpa.tistory.com/entry/HTTP-%F0%9F%8C%90-%EB%B0%B1%EC%97%94%EB%93%9C-%EB%A1%9C%EB%93%9C%EB%A7%B5-HTTP%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%BC%EA%B9%8C%EC%9A%94)   