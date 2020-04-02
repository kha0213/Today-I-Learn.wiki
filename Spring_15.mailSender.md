200409 Spring_15
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[mailSender설명](https://offbyone.tistory.com/167)<br>
## 1. pom.xml 에 dependency 추가
<pre>
<!-- mailSender -->
&lt;dependency&gt;
	&lt;groupId&gt;javax.mail&lt;/groupId&gt;
	&lt;artifactId&gt;mail&lt;/artifactId&gt;
	&lt;version&gt;1.4&lt;/version&gt;
&lt;/dependency&gt;
</pre>

## 2. bean추가
<pre>
servlet-context에 bean을 추가한다.
<beans:bean id="mailSender"
	class="org.springframework.mail.javamail.JavaMailSenderImpl">
	<beans:property name="host" value="smtp.gmail.com"/>
	<beans:property name="port" value="587"/>
	<beans:property name="username" value="hybrid0506@gmail.com"/>
	<beans:property name="password" value="0506hybrid"/>
	<beans:property name="javaMailProperties">
		<beans:props>
			<beans:prop key="mail.smtp.auth">true</beans:prop>
			<beans:prop key="mail.smtp.starttls.enable">true</beans:prop>
			<beans:prop key="mail.debug">true</beans:prop>
		</beans:props>
	</beans:property>
</beans:bean>
</pre>
## 3. text 메일 보내기

## 4. html 메일 보내기