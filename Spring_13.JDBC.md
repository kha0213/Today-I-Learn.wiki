200406 Spring_13
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. Spring & JDBC 연결
### 1-1 pom.xml에 dependency추가
<pre>
<!-- JDBC Template -->
&lt;dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-jdbc</artifactId>
	<version>4.1.4.RELEASE</version>
</dependency>  
</pre>
### 1-2 root-context.xml에 bean추가(순서중요)
<pre>
<context:property-placeholder location="classpath:META-INF/properties/db.properties"/>
<bean name="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
	<property name="driverClassName" value="${db.driverClassName}"/>
	<property name="url" value="${db.url}"/>
	<property name="username" value="${db.username}"/>
	<property name="password" value="${db.password}"/>
</bean>
<bean name="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
	<property name="dataSource" ref="dataSource"/>
</bean>
</pre>