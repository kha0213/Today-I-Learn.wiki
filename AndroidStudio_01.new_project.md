200130 AndroidStudio_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0. 인강으로 공부 중
[https://www.edwith.org/boostcourse-android/joinLectures/13164](https://www.edwith.org/boostcourse-android/joinLectures/13164)<br>
여기서 인강으로 공부중이다.<br>
## 1. new project
<pre>
Android studio를 설치 후 새로운 프로젝트를 만들면 기본적으로 설치되는 파일이 많다.
activity_main.xml과 MainActivity.java 가 실행된다.

(1)activity_main.xml : 
   어플의 외관을 결정하는 요소라 할 수 있다.
   Design과 Text로 나뉘어져 있는데 실제로 컴퓨터가 인식하는건 Text이고 Design은 사용자가
   편하게 입력 할 수 있게 되어있다.

(2)MainActivity.java : 
   이벤트 처리할 java소스 파일이다. 
   java속성에 대해 계속적으로 공부해야 한다.
</pre>
## 2. 하나씩 따라해보자
<pre>
Design에서 버튼을 만들고 text로 버튼에 쓰일 글자를 만들었다. onClick에 onButton1Clicked
이란 메소드를 만들고 java소스파일에서 메소드를 만들었다.
Toast는 잠깐 떳다가 사라지는 메세지
Intent로 인터넷에 연결하는것을 배웠다.
public void onButton1Clicked(View v){
        Toast.makeText(getApplicationContext(), "버튼이 눌렸어요.",Toast.LENGTH_LONG).show();
}
public void onButton2Clicked(View v){
        Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://m.naver.com"));
        startActivity(intent);
}
</pre>