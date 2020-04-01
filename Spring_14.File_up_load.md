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

## 3. view단 form태그에 enctype="multipart/form-data" 삽입
!! method는 post로 보내야한다.

## 4. service 클래스에 어노테이션(@service)삽입
<pre>
중요!! servlet-context에 base-package 확인!! (뒤에 controller이나 service가 있으면 안된다.)
ex) &lt;context:component-scan base-package="com.tj.ch15" /&gt;
</pre>

## 5. 원하는 controller의 class에 @Autowired추가
<pre>
@Controller
public class FileController {
	@Autowired
	private FileUploadService upload; //이러면 FileUploadService 클래스가 자동으로 붙는다.
	@RequestMapping(value="fileInput")
	public String fileInput(...){
		upload.execute(...);
		return "fineInput";
	}

</pre>