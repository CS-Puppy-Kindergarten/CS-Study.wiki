# JDBC(Java DataBase Connectivity)
- Java 기반 애플리케이션의 데이터를 DB에 저장 및 업데이트하거나, DB에 저장된 데이터를 Java에서 사용할 수 있도록 하는 자바 API이다.

1. java.sql.Connection -> 연결
2. java.sql.Statement -> SQL을 담은 내용
3. java.sql.ResultSet -> SQL 요청의 응답

- 우리가 알고 있는 ORM(Object Relational Mapping)의 대표적인 예시 중 하나인 JPA와 Mybatis같은 기술들도 결국에는 내부적으로 JDBC api를 상속 받아 사용을 하고 있다.

## JDBC 동작 흐름
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/11ac0d0d-6c4b-4c28-9c00-e7b454e56464)

- 전체적인 구조를 보면 JDBC는 Java 애플리케이션 내에서 JDBC 드라이버를 통해 DB에 접근하는 방식이다.

![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/0cf0d7b5-042a-42f0-b196-cf594f648c31)


### JDBC 드라이버
- DB와의 통신을 담당하는 인터페이스
- Oracle, MySQL등과 같은 DB에 맞는 JDBC 드라이버를 구현하여 제공
- JDBC 드라이버의 구현체를 이용해 특정 벤더의 DB에 접근할 수 있음

### JDBC 특징
- DBMS 종류에 독립적인 자바 프로그래밍이 가능하다
- DB가 달라지더라도 동일한 API를 사용하게 해준다.
- 자바가 가지는 플랫폼 독립적이라는 특성과 DBMS에 독립적인 특성을 가진다.

## Statement VS Prepared Statement

### Statement(Interface)

- SQL문장을 실행하고 그것에 대한 결과 값을 가져오기 위해 사용한다.
- public boolean **execute**(String sql) throws SQLException
    - 특별히 SQL문을 구분하지 않고 DML, Query, DDL등을 수행할 수 있다.
    - 결과가 ResultSet이면 true이고 결과가 DML이거나 특별한 결과가 없으면 false를 return한다.
- public ResultSet executeQuery(String sql) throws SQLException
    - Select를 처리할 때 사용한다.
- public int executeUpdate(String sql) throws SQLException
    - 주로 DML(delete, update, insert)등의 SQL을 수행할 때 사용한다.

### PreparedStatement(Interface)

- 동일한 SQL 문장이 여러 번 반복적으로 수행될 때 사용하는 객체
- 대용량의 문자나 바이너리 타입의 데이터(이미지, 사운드)를 저장하기 위해서도 사용될 수 있다.
- SQL문장이 미리 컴파일 되어 PreparedStatement 객체에 저장된다.
- 여러번 반복 수행시 clearParameters() 메소드를 이용해 Statememt에 남겨진 값을 초기화
- public ResultSet executeQuery() throws SQLException
    - select를 처리할 때 사용
- public int executeUpdate() throws SQLException
    - 주로 DML(delete, update, insert)등의 SQL을 수행할 때 사용한다.


### ❓ 그래서 뭐를 사용해야 할까?
- 속도 면에서 PreparedStatement가 빠르다고 알려져 있다. 이유는 쿼리를 수행하기 전에 이미 쿼리가 컴파일 되어 있으며 반복 수행의 경우 컴파일된 쿼리를 통해 수행이 이루어 지기 때문이다.

#### 컴파일?? <GPT>
"컴파일 됐다"는 SQL 쿼리가 데이터베이스 시스템 내부에서 실행할 수 있는 형식으로 변환되었다는 것을 의미합니다. SQL 쿼리를 실행하기 위해서는 데이터베이스 시스템이 이를 이해하고 처리할 수 있는 형태로 변환되어야 합니다. 이 변환 과정을 컴파일(compile)이라고 합니다.
- 한마디로 Statement는 쿼리를 실행할 때마다 매번 SQL 문장을 DB로 보내 컴파일하는데 PreparedStatement는 쿼리는 한번만 보내고 준비상태에서 ?로 되어있는 부분의 데이터만 받아 실행하는 것

> static sql : Statement는 보통 변수를 통해 바인딩   
> dynamic sql: Prepared statement는 쿼리 자체에 조건이 들어가 바인딩   

### 속도 차이
- 일반적으로 생각하면 dynamic sql은 어차피 파싱 타임은 줄여주지만 하나하나 값을 넣어주는데에서 퍼포먼스가 저하되어 똑같을 것 같다는 생각이 들 수 있다.
- 하지만 전체적인 성능을 고려하면 시간에서 가장 큰 비중을 차지하는 것은 비즈니스 로직이 아닌 테이블에서 row를 조회하는 과정이고 실제로 SQL문을 파싱하는 시간은 이 시간의 1/10에 불과하다 한다.

### 보안
- PreparedStatement는 미리 사전에 컴파일이 되어있고 이후 값을 넣을 때는 데이터를 이스케이핑시켜 SQL 쿼리를 오용할 수 있는 문자를 특수문자로 치환해준다.
``` 
SELECT * FROM users WHERE username = 'user' AND password = 'password'
```

- 위와 같이 쿼리가 생성된 상황에서 사용자가 <password' OR '1'='1> 와 같은 입력을 넣는다면 statement는 그 값 그대로 실행을 하지만 Prepared Statement는 이 값을 아래와 같이 매핑시킴
```
SELECT * FROM users WHERE password = 'password'' OR ''1''=''1'
```


<br />
<br />
<br />   
[JDBC란 무엇인가](https://ittrue.tistory.com/250)