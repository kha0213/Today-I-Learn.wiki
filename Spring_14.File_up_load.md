200408 Spring_14
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. pom.xml에 dependency추가
<pre>
<!-- 파일업로드 -->
&lt;dependency&gt;
	&lt;groupId&gt;commons-fileupload&lt;/groupId&gt;
	&lt;artifactId&gt;commons-fileupload&lt;/artifactId&gt;
	&lt;version&gt;1.3.1&lt;/version&gt;
&lt;/dependency&gt;  
</pre>
## 2. servlet-context에 multipartResolver Bean생성
<pre>
&lt;beans:bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver"&gt;
	&lt;!-- 
		maxUploadSize : 최대 업로드 가능한 바이트 크기
		maxInMemorySize : 디스크에 임시파일을 생성하기 전에 메모리에 보관할 수 있는 최대 바이트 크기
		defaultEncoding : 요청을 파싱할 때 사용할 캐릭터 인코딩. 기본은 ISO-8859-1
	 --&gt;
	&lt;beans:property name="maxUploadSize" value="10485760"/&gt;
&lt;/beans:bean&gt;

</pre>