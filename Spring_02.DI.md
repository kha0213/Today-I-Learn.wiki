200325 Spring_02
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. Object Dependencies (객체 의존성)
현재 객체가 다른 객체와 상호작용(참조)하고 있다면 현재 객체는 다른 객체에 의존성을 가진다.
만드는 순서도 의존성을 가지는 객체를 뒤에 만들어야 한다.

## 2. 의존성 주입방법 3가지
<pre>
1. Contructor Injection (생성자를 통한 전달)
&lt;constructor-arg/&gt; 속성값으로 ref, name, value, p:, c: 등을 가진다.

2. Method(Setter) Injection (setter()을 통한 전달)
java Class에 setter 메소드를 설정 한 다음 

&lt;property/&gt;로 설정한다. 속성값으로 ref, name, value, p:, c: 등을 가진다.
3. Field Injection (멤버 변수를 통한 전달)

</pre>

## 3. Injection Collection
collection은 value값을 직접 전달이 아닌 앞에 태그를 쓰고 전달해야한다.
<br>

<pre>
1. &lt;list&gt; : java.util.List&lt;E&gt;
Inner TagName : &lt;value&gt;

2. &lt;map&gt; : java.util.Map&lt;K,V&gt;
Inner TagName : &lt;entry&gt;

3. &lt;set&gt;  java.util.Set&lt;E&gt;
Inner TagName : &lt;value&gt;

4. &lt;props&gt;  java.util.Properties
Inner TagName : &lt;prop&gt;
</pre>
1) List 타입 넣기
<pre>
ex) ArrayList&lt;String&gt; hobby 값을 bean에 넣고 싶으면
&lt;property name="hobby"&gt;
   &lt;list&gt;
      &lt;value&gt;야구&lt;/value&gt;
      &lt;value&gt;농구&lt;/value&gt;
      &lt;value&gt;축구&lt;/value&gt;
   &lt;/list&gt;
&lt;/property&gt;
</pre>
2) Map 타입 넣기
<pre>
&lt;property name="hobby"&gt;
   &lt;map&gt;
      &lt;entry&gt;
            &lt;key&gt;
                   &lt;value&gt;야구&lt;/value&gt; // 키 값이 야구이다.
            &lt;/key&gt;
            &lt;value&gt;야구를 좋아해&lt;/value&gt; // value값이 "야구를 좋아해"이다
      &lt;/entry&gt;
   &lt;/map&gt;
&lt;/property&gt;
</pre>
이렇게 key, value 하나씩 넣어줘야 한다. <br>
value는 ref로 객체를 넣어도 된다.