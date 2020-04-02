200411 Spring_16
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. mybatis 사용 이유
MyBatis는 DB접근을 자바가 아닌 xml로 대체하도록 하는 라이브러리이다. SQL 코드를 자바코드와 분리시키는데 목적이 있다.

## 2. mybatis 진행 순서
#### 2-1. pom.xml에 라이브러리 추가 
<pre>
&lt;!-- JDBC template --&gt;
&lt;dependency&gt;
	&lt;groupId&gt;org.springframework&lt;/groupId&gt;
	&lt;artifactId&gt;spring-jdbc&lt;/artifactId&gt;
	&lt;version&gt;4.1.4.RELEASE&lt;/version&gt;
&lt;/dependency&gt;
&lt;!-- myBatis --&gt;
&lt;dependency&gt;
	&lt;groupId&gt;org.mybatis&lt;/groupId&gt;
	&lt;artifactId&gt;mybatis&lt;/artifactId&gt;
	&lt;version&gt;3.2.8&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
	&lt;groupId&gt;org.mybatis&lt;/groupId&gt;
	&lt;artifactId&gt;mybatis-spring&lt;/artifactId&gt;
	&lt;version&gt;1.2.2&lt;/version&gt;
&lt;/dependency&gt;
</pre>
#### 2-2. web.xml 처리
<pre>
1. 한글처리
2. uri-pattern(*.do)
</pre>
#### 2-3. db.properties생성 (db 환경설정)
<pre>
db.driverClassName=oracle.jdbc.driver.OracleDriver
db.url=jdbc:oracle:thin:@localhost:1521:xe
db.username=scott
db.password=tiger
</pre>
#### 2-4. root-context.xml에 dataSource 빈생성
<pre>
&lt;context:property-placeholder location="classpath:META-INF/property/db.properties"/&gt;
&lt;bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"&gt;
	&lt;property name="driverClassName" value="${db.driverClassName}"/&gt;
	&lt;property name="url" value="${db.url}"/&gt;		
	&lt;property name="username" value="${db.username}"/&gt;		
	&lt;property name="password" value="${db.password}"/&gt;		
&lt;/bean&gt;
</pre>
#### 2-5. DTO 만들기
사용할 dto만들자 여기선 dept와 emp dto를 만들었다.<br>
** 꼭 getter , setter, 매개변수 없는 생성자 만들자

#### 2-6. mybatis-config.xml만들기
&lt;!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd"&gt;
#### 2-7. mapper(emp.xml, dept.xml)만들기