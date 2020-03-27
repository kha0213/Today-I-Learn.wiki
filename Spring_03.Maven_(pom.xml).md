200326 Spring_03
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[POM Reference](http://maven.apache.org/pom.html)<br>
[Maven이란?](https://jeong-pro.tistory.com/168)<br>
[[Maven] pom.xml 파일 기본](https://araikuma.tistory.com/447)<br>
## 1. Maven_project 란?
Maven은 자바 프로젝트의 빌드(build)를 자동화 해주는 빌드 툴(build tool)이다.<br>
즉, 자바 소스를 compile하고 package해서 deploy하는 일을 자동화 해주는 것이다.<br>

## 2.pom.xml
pom.xml은 POM(Project Object Model)을 설정하는 부분으로 프로젝트 내 빌드 옵션을 설정하는 부분이다.<br>
대표적으로 dependencies 태그로 그 안의 dependency모듈들을 불러올 수 있다.
<pre>
&lt;build&gt;
메이븐의 기본 디렉터리 구조가 정의 되어 있다. 이정의 내용을 변경하여 메이븐의 기본 구조를 변경할 수 있다.
&lt;version&gt;
메이븐에서 버전에 대한 명명 규칙을 SNAPSHOT 과 RELEASE로 구분한다. 
SNAPSHOT은 완성되지 않은 버전, RELEASE는 완성되어서 공식 배포된 버전이다.
&lt;properties&gt;
pom.xml 파일 내부에서 사용할 속성을 정의한다. 주로 버전 정보 같이 공통적으로 많이 사용하는 내용을 속성으로 정의한다.
&lt;scm&gt;
버전 관리 시스템과 연계하기 위한 정보를 기술
&lt;repositories&gt;
메이븐 저장소 정보를 기술. 주로 사내 사설 저장소를 사용할 때 사용
&lt;distributionManagement&gt;
빌드의 결과물을 배포할 위치를 지정. 주로 사내 사설 저장소의 정보를 사용
&lt;profiles&gt;
특정 항목 혹은 특정 속성에 따라 빌드를 다르게 수행할 수 있다. 주로 하나의 pom.xml 파일로 개발, 
테스트, 운영환경에서 모두 실행 가능하도록 할 때 유용하게 사용한다.
</pre>

## 3. dependency 추가 (라이브러리 추가)
1. 오른쪽 클릭 Maven -> Add Dependency 클릭 <br>
groupId, artifactId version 등을 추가하자 <br>
2. pom.xml에 &lt;dependency&gt;에 추가 하면 된다