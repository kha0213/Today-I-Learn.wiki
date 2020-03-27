200328 Spring_05
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[스프링 AOP설명](https://engkimbs.tistory.com/746)<br>
[AOP설명_더 좋다](https://addio3305.tistory.com/86)<br>
## 1. AOP뜻
AOP란? Aspect Oriented Programming 의 약자이다 불린다.
핵심기능과 공통기능으로 나뉘어서 모듈화 시키자.

## 2. AOP와 관련된 용어
1. Aspect : 공통 기능. 예를 들어 로깅이나 보안, 트랜잭션과 같은 기능 자체에 대한 용어
2. Target : Aspect를 적용하는 곳 (클래스, 메서드 .. )
3. Advice : 실제로 공통 기능을  구현한 것.
4. Join Point : 공통 기능을 적용할 수 있는 대상(핵심기능).
5. PointCuts : Join Point의 부분으로 실제 Advice를 적용해야 되는 부분
6. Proxy : Advice가 적용되었을 때 만들어지는 객체
7. Weaving : Advice와 target이 결합되어서 프록시 객체를 만드는 과정(advice를 핵심기능에 적용하는 행위)

## 3.AOP설정하기
1. pom.xml에 dependency추가 
<pre>
&lt;org.aspectj-version&gt;1.7.3&lt;/org.aspectj-version&gt;
&lt;dependency&gt;
	&lt;groupId&gt;org.aspectj&lt;/groupId&gt;
	&lt;artifactId&gt;aspectjweaver&lt;/artifactId&gt;
	&lt;version&gt;1.7.4&lt;/version&gt;
&lt;/dependency&gt;
</pre>
2. 공통 기능 설정할 java Class 위에 @Aspect 어노테이션 설정 <br>
ex) <br>
@Aspect <br>
public class LoggerAspect {} <br>