200405 Spring_12
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. Validator
java단에 Validator를 implement받는다.
supports와 validate를 override 해서 사용한다.
<pre>
@Override
public boolean supports(Class<?> clazz) {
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
ValidationUtils.rejectIfEmptyOrWhitespace(errors, "name", "no");
</pre>

## 2. @Validated, @InitBinder 사용


## 3. @Valid 사용
pom.xml에 dependency를 추가한다.
<pre>
<dependency>
		<groupId>org.hibernate</groupId>
		<artifactId>hibernate-validator</artifactId>
		<version>4.2.0.Final</version>
</dependency>      
</pre>
@InitBinder 는 위와 마찬가지로 밑에 추가해야한다. <br>