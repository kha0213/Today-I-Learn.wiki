200405 Spring_12
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[Validator 설명](https://engkimbs.tistory.com/728)<br>
[Validator 설명2](https://lazymankook.tistory.com/86)<br>
## 1. Validator
java단에 Validator를 implement받는다.
supports와 validate를 override 해서 사용한다.
<pre>
boolean supports(Class claszz) 메서드
어떤 타입의 객체를 검증할 때 이 객체의 클래스가 
이 Validator가 검증할 수 있는 클래스인 지를 판단하는 매서드
</pre>
***
<pre>
void validate(Object target, Errors error)
실제 검증 로직이 이루어지는 메서드, 구현할 때 ValidationUtils를 사용하여 편리하게 작성 가능
</pre>
***
<pre>
@Override
public boolean supports(Class&lt;?&gt; clazz) {
	return Student.class.isAssignableFrom(clazz); //검증할 객체를 명시
}
@Override 
public void validate(Object target, Errors errors) {//검증하는 메소드
	String name = ((Student)target).getName();
	int id = ((Student)target).getId();
	if(name == null || name.trim().isEmpty()) {
		System.out.println("name이 비어서 검증 못 함");
		errors.rejectValue("name", "no");
	}
	if(id<=0) {
		System.out.println("id가 자연수가 아니야");
		errors.rejectValue("id", "no");
	}
}
</pre>

### 1-1 ValidationUtils.rejectIfEmptyOrWhitespace 사용
특정 value값이 null이거나 ""인 것을 쉽게 확인하는 메소드이다 <br>
<pre>
아래 메소드 대신 사용 가능!!
// if(name == null || name.trim().isEmpty()) {
// 	System.out.println("name이 비어서 검증 못 함");
// 	errors.rejectValue("name", "no");
// }
ValidationUtils.rejectIfEmptyOrWhitespace(errors, "name", "no");
</pre>

## 2. @Validated, @InitBinder 사용


## 3. @Valid 사용
pom.xml에 dependency를 추가한다.
<pre>
&lt;dependency&gt;
		&lt;groupId&gt;org.hibernate&lt;/groupId&gt;
		&lt;artifactId>hibernate-validator&lt;/artifactId&gt;
		&lt;version>4.2.0.Final&lt;/version&gt;
&lt;/dependency&gt;     
</pre>
@InitBinder 는 위와 마찬가지로 밑에 추가해야한다. <br>
