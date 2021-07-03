#### 데이터 저장 방법
    (1) 변수에 넣어서 사용
    (2) state에 넣어서 사용  
***
### state 완전 기초
#### 1. state가 뭐야? 
    변수 대신 사용하는 데이터 저장 공간
    문자, 숫자, array, object 다 저장 가능!

#### 2. 왜 변수 대신 사용해? 
    변수는 값이 변경되어도 자동 재렌더링이 일어나지 않음  
    하지만, state는 값이 변경되면 HTML이 새로고침 없이 재렌더링 됨
    웹이 앱처럼 동작하게 해준다! 
    

#### 3. state 만드는 방법
    (1) {useState}를 import 해주기
    (2) useState(데이터) ----> [state 데이터, state 데이터 변경 함수] 리턴

**:star: 결론: 자주 바뀌고 중요한 데이터는 변수 대신에 state에 저장해서 사용하자!**

##### (참고) ES6 destructuring 문법 :  array, object에 있던 자료를 변수에 쉽게 담고 싶을 때 사용  
     var [a,b] = [10, 100]; // a에 10을 넣고 b에 100을 넣어줌
***
### 코드로 개념 정리 
```javascript

import './App.css';
import React, {useState} from 'react';  // useState 임포트 해주기

function App() {

  // [state 데이터, state 데이터 변경 함수] 리턴
  let [글제목, 글제목변경] = useState('우린 서로의 귀 뒤편에'); 
  let [글제목2, 글제목변경2] = useState('씨앗 하나를 묻고');
  let [글제목3, 글제목변경3] = useState('오랫동안 기다렸지');

  return (
    <div className="App">
      <div className = "black-nav">
        <div>도롱뇽</div>
      </div>
      <div className = "list">
        <h3> { 글제목 } </h3>
        <p>7월 2일 발행</p>
        <hr/>
      </div>
      <div className = "list">
        <h3> { 글제목2 } </h3>
        <p>7월 2일 발행</p>
        <hr/>
      </div>
      <div className = "list">
        <h3> { 글제목3 } </h3>
        <p>7월 2일 발행</p>
        <hr/>
      </div>
    </div>
  );
}

export default App;
