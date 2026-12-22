### 미션 B. 코드 읽기

1. 구조
화면 모양을 정하는 부분(HTML·CSS)과 동작을 정하는 부분(JavaScript)은 각각 어디인가?

CSS는 <head> 속 <style>에 있고, JavaScript는 <script>와 </script> 사이에 있다.


2. 함수
버튼을 누르면 실행되는 함수의 이름은?

첫 화면에서 "한복" 버튼을 누르면 
kind(e) {
  S.kinds = Object.keys(KN).filter(k =>
    k === e.value
      ? e.checked
      : S.kinds.includes(k)
  );
  S.open = null;
  draw();
}
이 함수가 실행된다.


3. 변수
변수 하나를 골라 무엇을 담는지 적기

PLACES
인제, 철원, 평창 등의 지역들이 저장되어있다.



### 미션 C. 기능 하나 추가

'일정표 인쇄' 기능을 만들어 첫 화면에서 추천받은 일정표를 PDF로 저장하거나 인쇄할 수 있다.
