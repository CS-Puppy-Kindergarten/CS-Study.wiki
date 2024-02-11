# JDBC(Java DataBase Connectivity)
- Java 기반 애플리케이션의 데이터를 DB에 저장 및 업데이트하거나, DB에 저장된 데이터를 Java에서 사용할 수 있도록 하는 자바 API이다.

1. java.sql.Connection -> 연결
2. java.sql.Statement -> SQL을 담은 내용
3. java.sql.ResultSet -> SQL 요청의 응답

- 우리가 알고 있는 ORM(Object Relational Mapping)의 대표적인 예시 중 하나인 JPA와 Mybatis같은 기술들도 결국에는 내부적으로 JDBC api를 상속 받아 사용을 하고 있다.

## JDBC 동작 흐름
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/11ac0d0d-6c4b-4c28-9c00-e7b454e56464)

- 전체적인 구조를 보면 JDBC는 Java 애플리케이션 내에서 JDBC 드라이버를 통해 DB에 접근하는 방식이다.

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



[JDBC란 무엇인가? - Java Database Connectivity](https://ittrue.tistory.com/250)   
[1학기 내용 복습]