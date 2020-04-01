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
### 1-2 root-context.xml에 bean추가(servlet-context에 추가면 beans:bean에 넣어야 한다.)
<pre>
&lt;context:property-placeholder location="classpath:META-INF/properties/db.properties"/&gt;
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