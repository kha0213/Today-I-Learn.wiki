200326 Spring_04
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[외부파일을 이용한 설정](https://bkjeon1614.tistory.com/483)<br>
## 1. Environment 객체를 이용 (잘 안쓴다)
Context -> ( ctx.getEnvironment() ) -> Environment -> ( env.getPropertySources() ) -> PropertySources
<br>
1. GenericXmlApplicationContext 객체 생성 <br>//ctx로 칭한다
2. ConfigurableEnvironment env = ctx.getEnvironment(); <br>// Environment객체 가져옴
3. MutablePropertySources propertySources = env.getPropertySources(); <br>
  // Enviroment가 데이터를 갖고 있을 때 getPropertySources를 이용하여 properties소스를 다 가져온다.
4. propertySources.addLast(new ResourcePropertySource("classpath:파일이름")); <br>// 컨테이너에 소스 추가 
** env.getProperty("")로 가져올 수 있다.

## 2. 프로퍼티 파일을 이용한 설정 (중요)
xml파일 bean 태그 만들기 전 context체크하고
&lt;context:property-placeholder location="파일1, 파일2..." /&gt; 쓴다.
그 이후 bean태그를 만들고 property value에 ${property.key}를 쓴다. 

## 3. java @Configuration을 이용한 설정
2. 프로퍼티 파일 이용한 설정 xml과 같은 역활을 하는 java파일을 만들 수 있다.
1) 클래스 위에 @Configuration 설정
2) public static PropertySourcesPlaceholderConfigurer aaa(){} 함수 설정

[Spring profile설명](https://jdm.kr/blog/81)<br>
[Spring profile 어노테이션](https://engkimbs.tistory.com/712)<br>
## 4. beans (profile)
동일한 스프링 빈을 여러 개 만들어 놓고 상황(환경)에 따라서 적절한 스프링 빈을 사용할 수 있다 <br>
beans에 프로필을 설정하여 런타임 환경을 설정할 수 있다. <br>
원하는 프로필은 환경설정 할 때 설정한다. ctx.getEnvironment().setActiveProfiles(프로필이름); <br>
이러면 ctx.load 에 같은 id의 빈을 설정하여도 프로필이름이 다르면 바르게 인식한다. <br>






