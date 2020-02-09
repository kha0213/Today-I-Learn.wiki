200208 JSP_09
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.session이란?
<pre>
(1)쿠키와 마찬가지로 PC와 웹브라우저와의 관계를 유지하기 위한 수단이다.
(2)쿠키와 달리 웹 브라우저에 정보를 보관하는 것이 아니라, 웹 컨테이너에 정보를 보관할 때 사용한다.
(3)서버에서 생성된다.
(4)하나의 웹 브라우저에 하나의 세션을 생성한다.(java 내장객체이다.)
(5)쿠키는 txt파일이라 보안아 안좋고 세션은 보안에 앞서고 저장 데이터에 한계가 없다.
</pre>
## 2.session기본 사용법
<pre>
1.jsp에서
session.setAttribute("sessionName", "sessionValue");
session.setAttribute("myNum", 123); // 이런 식으로 속성추가한다.
데이터를 가져올때 명시적 형변환이 필요하다.
(String)session.getAttribute("sessionName");
Enumeration<String> sAttNames = session.getAttributeNames();
//lterator 처럼 쓴다.
while(sAttNames.hasMoreElements()){
		String sname = sAttNames.nextElement();   //세션(속성)이름
		String svalue = session.getAttribute(sname).toString();//세션(속성)값
		out.println(sname+"(세션이름) : "+svalue +"(세션값)<br>");
		cnt++;
	}
2.servlet에서
</pre>
## 3.session method
<pre>
(1)setAttribute() : 세션에 데이터를 저장 ★
(2)getAttribute() : 세션에서 데이터를 얻는다. ★
(3)getAttributeNames() : 세션에 저장되어 있는 모든 데이터의 이름(유니크한 키값)을 얻는다.
(4)getId() : 자동 생성된 세션의 유니크한 아이디를 얻는다.
(5)isNew() : 세션이 최초 생성되었는지, 이전에 생성된 세션인지를 구분
(6)getMaxInactiveInterval() : 세션의 유효시간을 얻는다. 가장 최근 요청시점을 기준으로 카운트 된다.
(C:\gov\apache-tomcat-8.0.33\conf\web.xml 참조 디폴트 유효기간은 30분으로 설정됨. 
이것을 수정하면 유효시간이 수정될 수 있다)
(7)removeAttribute() : 세션에서 특정 데이터 하나 제거 ★
(8)Invalidate() : 세션의 모든 데이터를 삭제 ★
</pre>