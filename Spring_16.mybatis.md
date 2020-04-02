200411 Spring_16
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[mybatis Mapper XML](https://sjh836.tistory.com/128?category=680970)<br>
[mybatis 개념, 구조, api](https://sjh836.tistory.com/127?category=680970)<br>
[mybatis와 spring연동(SqlSessionTemplate)](https://sjh836.tistory.com/130?category=680970)<br>
## 0. mybatis 사용 이유
MyBatis는 DB접근을 자바가 아닌 xml로 대체하도록 하는 라이브러리이다. SQL 코드를 자바코드와 분리시키는데 목적이 있다.

## 1. mybatis Sql문 if
[mybatis dynamic-sql document](https://mybatis.org/mybatis-3/ko/dynamic-sql.html)<br>
[mybatis if문 정리](https://java119.tistory.com/42)<br>
mybatis는 sql문을 동적으로 생성할 수 있다. 가장 많이 쓰이는 것이 if문이고<br>
if문은 sql문에 연결해서 사용할 수 있다.<br>
** #{}를 쓰는 이유는 파라미터가 자동적으로 파라미터 형태가 되어서 쿼리 주입을 예방 할 수 있다. **
<pre>
ex)
&lt;select id="empList" parameterType="Emp" resultMap="EmpResult"&gt;
	SELECT * FROM EMP WHERE 1=1
	&lt;if test="ename!=null and ename!=''"&gt;
	AND ENAME LIKE '%'||#{ename}||'%'
	&lt;/if&gt;
	&lt;if test="job!=null and job!=''"&gt;
		AND JOB LIKE '%'||#{job}||'%'
	&lt;/if&gt;
	&lt;if test="deptno!=0"&gt;
		AND DEPTNO = #{deptno}
	&lt;/if&gt;
&lt;/select&gt;
</pre>
이런식으로 연결해서 사용 할 수 있다.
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

#### 2-6. configuration만들기(mybatis-config.xml으로 만듬)
xml파일 처음에 꼭 입력해야한다.
<pre>
&lt;!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd"&gt;
</pre>
이 다음 &lt;configuration&gt;안에 여러 속성들을 정의한다.<br>
여기선 &lt;typeAliases&gt;와 &lt;mappers&gt;를 하였다.
<pre>
&lt;configuration&gt;
	&lt;typeAliases&gt;
		&lt;typeAlias type="com.tj.ch17.dto.Dept" alias="Dept"/&gt;
		&lt;typeAlias type="com.tj.ch17.dto.Emp" alias="Emp"/&gt;
	&lt;/typeAliases&gt;
	
	&lt;mappers&gt;
		&lt;mapper resource="META-INF/sqlmap/mappers/Dept.xml"/&gt;
		&lt;mapper resource="META-INF/sqlmap/mappers/Emp.xml"/&gt;
	&lt;/mappers&gt;
&lt;/configuration&gt;
</pre>
typeAliases는 dto를 편하게 쓰기위해 alias를 준 것이고
mappers로 쓸 xml을 모두 입력해야한다.
#### 2-7. mapper(emp.xml, dept.xml)만들기
mapper위에 configuration처럼 꼭 입력해야하는 3줄이 있다. 복사하자.
<pre>
&lt;!DOCTYPE mapper
    PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd"&gt;
</pre>
이후에 &lt;mapper&gt;를 만들고 그 안에 return받을 dto들과 sql문을 쓰자
<pre>
ex)
&lt;mapper namespace="Emp"&gt;
	&lt;resultMap type="Emp" id="EmpResult"&gt;
		&lt;result property="empno" column="empno"/&gt;
		&lt;result property="ename" column="ename"/&gt;
		&lt;result property="job" column="job"/&gt;
		&lt;result property="deptno" column="deptno"/&gt;
	&lt;/resultMap&gt;
	
	&lt;select id="empList" parameterType="Emp" resultMap="EmpResult"&gt;
		SELECT * FROM EMP WHERE 1=1
		&lt;if test="ename!=null and ename!=''"&gt;
			AND ENAME LIKE '%'||#{ename}||'%'
		&lt;/if&gt;
		&lt;if test="job!=null and job!=''"&gt;
			AND JOB LIKE '%'||#{job}||'%'
		&lt;/if&gt;
		&lt;if test="deptno!=0"&gt;
			AND DEPTNO = #{deptno}
		&lt;/if&gt;
	&lt;/select&gt;
&lt;/mapper&gt;
</pre>
mapper에 namespace는 2-6 configuration에 만든 alias를 입력하면 된다.<br>
resultMap id는 뒤에 select resultMap에 쓰이기 위해 만든것<br>
resultMap type은 alias하여 간단히 작성하였다.<br>

#### 2-8. root-context.xml에 SqlSessionFactoryBean, SqlSessionTemplate 빈생성
[SqlSessionTemplate 설명](https://mybatis.org/spring/ko/sqlsession.html)<br>
root-context.xml<br>
SqlSessionTemplate 빈을 이용하여 dao에서 사용할 것인데 그 객체가 SqlSessionFactoryBean을 의존한다.<br>
그래서 SqlSessionFactoryBean 빈 만들고 SqlSessionTemplate 빈을 만들자!<br>
<pre>
&lt;bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean"&gt;
	&lt;property name="dataSource" ref="dataSource"/&gt;
	&lt;property name="configLocation" value="classpath:META-INF/sqlmap/config/mybatis-config.xml"/&gt;
&lt;/bean&gt;

&lt;bean id="sessionTemplate" class="org.mybatis.spring.SqlSessionTemplate"&gt;
	&lt;constructor-arg index="0" ref="sqlSessionFactory"/&gt;
&lt;/bean&gt;
</pre>


#### 2-9. dao 인터페이스 만들고 dao만들기
select 메소드는 return타임이 List<E> 이다.<br>
인터페이스 만들기<br>
<pre>
public interface EmpDao {
	public List<Emp> empList(Emp searchEmp);
}
</pre>
dao 만들기<br>
<pre>
@Repository
public class EmpDaoImpl implements EmpDao {
	@Autowired
	private SqlSession sessionTemplate;
	
	@Override
	public List<Emp> empList(Emp searchEmp) {
		return sessionTemplate.selectList("empList", searchEmp);
	}

}
</pre>

#### 2-10. service인터페이스 만들고 service클래스로 사용하기
인터페이스 만들자
<pre>
public interface EmpService {
	public List<Dept> deptList();
	public List<Emp> empList(Emp searchEmp);
}
</pre>
implements 받는 서비스 클래스 만들자
<pre>
@Service
public class EmpServiceImp implements EmpService {
	@Autowired
	private DeptDao dDao;
	
	@Autowired
	private EmpDao eDao;
	
	@Override
	public List<Dept> deptList() {
		return dDao.deptList();
	}

	@Override
	public List<Emp> empList(Emp searchEmp) {
		if(searchEmp.getEname()!=null) {
			searchEmp.setEname(searchEmp.getEname().toUpperCase());
		}
		if(searchEmp.getJob()!=null) {
			searchEmp.setJob(searchEmp.getJob().toUpperCase());
		}
		return eDao.empList(searchEmp);
	}

}

</pre>