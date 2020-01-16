200117 CSS_04
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.background
<pre>
0. background-(명령어) 가 온다. 명령어를 생략하고 작성
1. -color:red; 가장 기본적인 명령어. 배경 색을 지정한다.
2. -image:url(); 배경 이미지 지정한다. ()안에 ''로 파일경로+이름
3. -repeat: 반복 설정한다. x축만, y축만 or 반복없이 지정가능.
3-2. -position:right center; no-repeat일때만 가능. 배경 이미지 위치를 지정한다.
4. -attachment:fixed; 배경을 고정한다.(default값은 scroll)
5. -size:500px 100px; (width와 height)
5-2. -size:cover; 화면에 이미지를 꽉차게 한다(이미지가 짤릴 수 있음)
5-3. -size:contain; 화면에 모든 이미지가 들어간다(박스안에 여유공간 생김)
</pre>

## 2.background 축약형
<pre>
위의 메소드를 일일히 하는것이 아니라 한 번에 지정할 수 있다
(border:1px solid red; 처럼)
background: red url('1.png') no-repeat fixed center;
</pre>