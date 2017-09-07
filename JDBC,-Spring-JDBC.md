# The Java Database Connectivity (JDBC) API

Java 와 다양한 DB 들의 (데이터베이스 독립적인) 연결을 위한 산업 표준.   
따라서 JDBC에는 구현클래스가 거의 없고 대부분이 인터페이스이다.   
   
![](https://www.tutorialspoint.com/jdbc/images/jdbc-architecture.jpg)

### 기본 구성
* **DriverManager:** DB 드라이버들을 관리한다.  자바 어플리케이션의 커넥션 요청과 각 DB 드라이버를 연결시킴 (클래스)
* **Driver:** DB서버와 통신을 관리한다. 직점 조작할 필요 거의 없음. (인터페이스)
* **Connection:** DB와 통신하는 메소드들로 구성됨. (인터페이스)
* **Statement:** DB에 sql문을 입력하기 위해 상속해서 객체를 만들어 사용. (인터페이스)
* **ResultSet:** 쿼리 수행결과가 iterator 형태로 바퀸 객체. (인터페이스)
* **SQLException:** DB 관련 에러

## 사용법
### Connection:
1. 드라이버 로드 (try-catch문 필요)하기   
         ` Class.forName("oracle.jdbc.driver.OracleDriver").newInstance(); `
2. 또는 직접 지정할수도있다.   
         ` Driver myDriver = new oracle.jdbc.driver.OracleDriver();`
3. 이후 사용법   
         ` DriverManager.registerDriver( myDriver );   
          Connection conn = DriverManager.getConnection(URL, USER, PASS);   
          conn.close(); `

### Statement

* **Statement** : 일반적인 SQL문 실행목적. 파라미터를 받지 않아 정적인 SQL문만 실행 가능하다.
* **PreparedStatement** : SQL문을 여러번 반복적으로 사용할 목적. 런타임에 파라미터를 받는다.
* **CallableStatement** : DB에 축적절차(?)(stored procedures)로 접근할때 사용. 마찬가지로 런타임에 파라미터를 받는다.


### ResultSet 
- 3가지 종류의 메서드를 갖고있다.    
   > Navigational methods: getRow(), next() 등   
   > Get methods:   getInt() 등   
   > Update methods:   updateString() 등      

- 요구하는 ResultSet 에 따라 Statement 를 생성하는 함수.   
   > createStatement(int RSType, int RSConcurrency);   
   > prepareStatement(String SQL, int RSType, int RSConcurrency);   
   > prepareCall(String sql, int RSType, int RSConcurrency);     

- 이밖에   
>   JDBC - Data Types   
>   JDBC - Transactions   
>   JDBC - Exceptions   
>   JDBC - Batch Processing   
>   JDBC - Stored Procedure   
>   JDBC - Streaming Data      

제공.

https://www.tutorialspoint.com/jdbc/


## 스프링 JDBC

- [스프링 JDBC 소개](https://blog.outsider.ne.kr/882)
![](https://raw.githubusercontent.com/boostcamp2-BPStudy/Interview/master/img/springjdbc1.png)

* JdbcTemplate   
전형적인 스프링 JDBC 접근방법이고 가장 인기가 좋다. 이 "최저수준"의 접근방법과 다른 접근방법들은 보이지 않게 JdbcTemplate를 사용하고 모든 접근방법은 제너릭과 가변인자같은 Java 5의 지원으로 업데이트되었다.
* NamedParameterJdbcTemplate   
전통적인 JDBC의 "?" 플레이스홀더 대신에 이름있는(named) 파라미터를 제공하기 위해서 JdbcTemplate를 감싼다. 이 접근방법은 더 좋은 문서화를 제공하고 SQL 문에 다중 파라미터가 있을 때 사용하기가 쉽다.
* SimpleJdbcTemplate   
JdbcTemplate와 NamedParameterJdbcTemplate에서 가장 빈번하게 사용하는 작업을 합쳐놨다.
* SimpleJdbcInsert와 SimpleJdbcCall  
필요한 설정의 양을 제한하려고 데이터베이스의 메타데이터를 최적화한다. 이 접근방법은 코딩을 간소화해서 테이블이나 프로시저의 이름을 제공하고 컬럼명과 일치하는 파라미터들의 맵을 제공하기만 하면 된다. 이는 데이터베이스가 충분한 메타데이터를 제공할 때만 동작한다. 데이터베이스가 이러한 메타데이터를 제공하지 않는다면 파라미터의 명시적인 설정을 제공해야 할 것이다.
* MappingSqlQuery, SqlUpdate, StoredProcedure   
를 포함하는 RDBMS 객체들은 데이터 접근 계층을 초기화하는 동안 재사용가능하고 쓰레드세이프한 객체의 생성을 필요로 한다. 이 접근방법은 쿼리스프링을 정의하고, 파라미터를 선언하고 쿼리를 컴파일하는 JDO Query 이후에 만들어진다. 일단 만들고 나면 실행 메서드는 전달하는 다양한 파라미터 값들로 여러번 호출할 수 있다.

(번역기체... ㅠㅠ)


* JdbcTemplate:   
가장 핵심적인 객체로 전체 JDBC workflow를 실행한다. (SQL문 실행, 결과 추출, 예외처리 등등)
* ResultSetExtractor:   
반환된 ResultSet에서 결과를 추출하는 인터페이스
* RowMapper:   
ResultSet을  per-row(?) 기반으로 각 열별로 매핑시킨다. JdbcTemplate이 실행시키는 객체
* NamedParameterJdbcTemplate:   
전통적인 JDBC의 "?" 플레이스홀더 대신에 이름있는(named) 파라미터를 사용할수 있게 해준다. 런타임에 '?' 스타일로 바꿔주는듯?  JdbcTemplate 상속하진 않고 별도로 만들어서 사용한다.
* SimpleJdbcInsert:   
테이블에 쉽게 insert할수 있는 기능 제공. 멀티스레드 지원, 재사용 가능. 간단한 코드를 실제 insert 문으로 바꿔주는 메타데이터를 제공한다. 실제 insert는 JdbcTemplate이 실행.

https://www.tutorialspoint.com/springjdbc/springjdbc_overview.htm







