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

## 2. 프로퍼티 파일을 이용한 설정
xml
&lt;context:property-placeholder location="파일1, 파일2" /&gt;



