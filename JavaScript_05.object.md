200128 JavaScript_05
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.객체생성
<pre>
var student={
    name:'~~',
    grade:5
};
key : value 값으로 입력한다 
여러개의 속성을 입력할 때는 ,를 써준다.
</pre>
## 2.객체속성 추가 및 삭제
<pre>
배열은 .push로 추가한다면 객체속성은 그냥 추가하고싶은것을 뒤에 
.찍고 student.key=value 로 추가한다.
지울때는 delete(객체이름.key)로 삭제한다.
</pre>
## 3.객체출력
<pre>
보통 for in문으로 출력하고 toString를 오버라이딩해서 
원하는 내용을 쉽게 출력할수도 있다.
ex) for(var key in student){//student라는 객체일 시
    document.write(key+student[key]);
}
</pre>
## 4.생성자함수
[[참조] 생성자함수 설명](https://www.zerocho.com/category/JavaScript/post/573c2acf91575c17008ad2fc)
<pre>
//생성자함수 이름은 대문자로 시작한다.
java에서와 마찬가지로 var obj = new 생성자(인자1,인자2,...); 로 만들면 된다.
</pre>
## 5.prototype
<pre>
같은 특성을 가진 객체를 여러개 만든다고 할 때
생성자함수만 이용하여 만들면 함수의 경우 여러개가 겹칠 수 있다. 
이 때 효율적인 메모리관리를 위해 공통인 부분을 prototype에 넣어놓는게 효율적이다.
**보통 메소드의 경우에는 대부분 prototype에 넣는다.
ex)객체명.prototype.공통이름=function(){실행할내용};
</pre>