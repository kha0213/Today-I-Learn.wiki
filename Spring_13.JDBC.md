200406 Spring_13
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[JDBC_template 설명](https://gmlwjd9405.github.io/2018/12/19/jdbctemplate-usage.html)<br>
## 1. Spring & JDBC 연결
### 1-1 pom.xml에 dependency추가
<pre>
&lt;!-- JDBC Template --&gt;
&lt;dependency&gt;
	&lt;groupId&gt;org.springframework&lt;/groupId&gt;
	&lt;artifactId&gt;spring-jdbc&lt;/artifactId&gt;
	&lt;version&gt;4.1.4.RELEASE&lt;/version&gt;
&lt;/dependency&gt;
</pre>
### 1-2 src/main/resources/META-INF에 properties를 만든다.
db.properties에 4가지 정보를 넣어놓는다.
<pre>
db.driverClassName=oracle.jdbc.driver.OracleDriver
db.url=jdbc:oracle:thin:@127.0.0.1:1521:xe
db.username=scott
db.password=tiger
</pre>

### 1-3 root-context.xml에 context:property-placeholder 추가(servlet-context에 추가면 beans:bean에 넣어야 한다.)
<pre>
&lt;context:property-placeholder location="classpath:META-INF/properties/db.properties"/&gt;
</pre>
### 1-4 root-context.xml에 bean추가(servlet-context에 추가면 beans:bean에 넣어야 한다.)
<pre>

&lt;bean name="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"&gt;
	&lt;property name="driverClassName" value="${db.driverClassName}"/&gt;
	&lt;property name="url" value="${db.url}"/&gt;
	&lt;property name="username" value="${db.username}"/&gt;
	&lt;property name="password" value="${db.password}"/&gt;
&lt;/bean&gt;
&lt;bean name="template" class="org.springframework.jdbc.core.JdbcTemplate"&gt;
	&lt;property name="dataSource" ref="dataSource"/&gt;
&lt;/bean&gt;
</pre>