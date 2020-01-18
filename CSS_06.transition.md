200118 CSS_06
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.transition
<pre>
효과가 변경되었을 때 부드럽게 처리해주는 CSS의 기능이다.
transition-duration : 변경시간
transition-property : transition을 적 property
transition-delay : 몇 초 후에 transition이 작하는가
이걸 한번에 축약하여 쓸 수 있다.
transition:(property) (duration)으로 쓴다. 효과가 여러개 일 때 , 를 쓴다
ex) transtion:all 0.1s  (모든 효과를 0.1초동안 변경되도록함)
</pre>

## 2.transition-timing-funtion
<pre>
transtion에서 화면이 전화되는것이 일정한 방법이 아니라 조금 더 다른 여러가지 효과를 주고 싶을 때
ease: 자연스럽게 이동(default값)
linear: 전환되는 속도가 일정함
easeInOutBack : 원래 크기보다 작아졌다 커졌다 하며 탄성있게 전환됨.
</pre>
[https://matthewlein.com/tools/ceaser](https://matthewlein.com/tools/ceaser) 여기서 확인가능 <br>