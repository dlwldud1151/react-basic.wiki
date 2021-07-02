### 메인페이지 작동 원리
App.js ----index.js------> public/index.html    

***

### JSX 완전 기초     
#### 1. 태그에 class를 주고싶으면?       
    <div className = "클래스명"> 
    JS에 이미 class 예약어가 있기 때문
    

#### 2. 중괄호를 이용하여 데이터 바인딩을 하자    
    { 변수명 }    
    { 함수() }     
    src, id, href 등의 속성에도 {변수명, 함수()} 이용


#### 3. JSX에서 style 속성 집어넣을 때 오브젝트 자료형 이용 
    style = {object 자료형으로 만든 스타일}  
    속성명에 대쉬(-) 기호 사용 불가 

***
### 코드로 개념 정리 
```javascript
function App() {

  let posts = '오늘의 날씨 맑음'

  function 함수(){
    return 100
  }

  return (
    <div className="App">
      <div className = "black-nav"> //class 대신 className 사용
        <div style = {{color:'skyblue', fontSize : '30px'}}>일기 blog</div>  // style 속성 넣는 법 - 오브젝트 자료형 이용
      </div>
      <h4> {posts} </h4> // 변수 데이터 바인딩
      <h4> {함수()} </h4> // 함수 데이터 바인딩
    </div>
  );
}
