200115 Visual Studio
============
#### [VisualStudio메인으로 가기](https://github.com/kha0213/VisualStudio)
## 1.form태그
<pre>
  &lt;form action="주소" method="get"&gt;   //action에 summit한 후 넘어갈 주소 입력
                                      //method="get"은 주소창에 결과입력
                                           (250자 이상이거나 비밀번호는 post로)
color : 색상선택
button : 버튼을 생성
file : 파일 입력 양식을 생성
hidden : 보이지 않게 합니다.
image : 이미지 형태를 생성
password : 비밀번호 입력 양식을 생성
radio : 라디오 버튼을 생성 체크박스와 비슷하나 결혼 유,무처럼 한쪽만 체크 가능하다.
reset : 초기화 버튼을 생성
submit : 제출 버튼을 생성
text : 글자 입력 양식을 생성
checkbox : name을 같게하면 체크박스에 여러가지 체크영역을 담는다 checker="checker"는 default 체크된상태
</pre>    
## 2.form 태그 안의 메소드                              
<pre>
autofocus : 포커스 자동 설정
placeholder : 각 필드에 대한 입력 형식 힌트제공
required : 필수 입력 필드
min, max : 숫자의 범위를 설정
pattern : 조건을 사용한 일반식 표시 --정규표현식 ex(\d{3}-\d{3,4}-\d{4}) 전화번호 예제
</pre>


## 3.여러가지 메소드
<pre>
&lt;select&gt; java swing combobox랑 비슷하다. multiple면 여러개 선택 가능
      &lt;option&gt; ex01 &lt;/option&gt;
      &lt;option&gt; ex02 &lt;/option&gt;
&lt;textarea rows="5" cols="25" name="textarea"&gt; 이름을 항상 모두 써주자
</pre>
## 4.유효성 체크
<pre>
&lt;script&gt; //자바 스크립트
      function chk(){
          if(frm.name.value.length>2){      //frm은 form이름 name은 input이름 나머진 메소드
            alert('경고창')  //경고창 안의 '' 도 ""도 둘다 가능
            return false;
          }
       }
&lt;/script&gt;
&lt;form action="주소" onsubmit="return chk()" name="frm"&gt; //onsubmit는 함수 chk()는 메소드로 이해하자
                                                       //name을 꼭 설정해야 이용가능하다.
//이런식으로 유효성 체크한다
</pre>   