200219 JSP_17
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[EL, JSTL 설명](https://victorydntmd.tistory.com/156)<br>
[JSTL 설명과 예제!!](https://programmingsummaries.tistory.com/84)<br>
## 0. JSTL이란?
<pre>
JSP의 경우 HTML 태그와 같이 사용되어 전체적인 코드의 가독성이 떨어집니다. 
(서블릿은 순수자바코드라 일관적이고 가독성도 높지만, JSP의 경우 JSP태그와 HTML태그가 반복되고 믹스되어 번잡해 보이고 
가독성도 떨어진다) 그래서 이러한 단점을 보완하고자 만들어진 대표적인 태그 라이브러리가 JSTL입니다. 
(개발자로 하여금 효율적이고 유지보수측면에서도 좋습니다)
</pre>

## 1. JSTL 실행 준비
<pre>
①http://jakarta.apache.org/ 이나 http://tomcat.apache.org/ 접속 한 후, 좌측의 Taglibs 클릭
②Apache Standard Taglib 클릭
③Standard 1.1 download 클릭(https://tomcat.apache.org/taglibs/standard 접속 후 클릭해도 됨)
④binaries/ 클릭
⑤jakarta-taglibs-standard-1.1.2.zip 다운
⑥압축해제
⑦lib폴더의 jstl.jar와 standard.jar파일을 C:\gov\apache-tomcat-9.0\lib에 넣는다
</pre>

### 가장 먼저 해야 할 일은 페이지 지시자에 태그라이브러리를 사용한다고 명시해 준다.
* <%@ taglib prefix=“c” uri=”http://java.sun.com/jsp/jstl/core” %>
             접두어   라이브러리를 식별하는 라이브러리
* <%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
* <%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
* <%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>
* <%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions" %>

## 2. JSTL