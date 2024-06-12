(Input의 유효성 검사)
Input의 유효성 검사를 작동시키기 위해서는 Input이 Form 안에 존재해야 함.

(HTML의 기본 규칙)
Form이 submit되며 웹사이트를 재시작한다. 
※브라우저는 엔터를 누를 때 새로고침을 하고 Form을 Submit하게 프로그래밍되어있음. (기본동작)

(Input과 Button)
<input type="submit" value="Log In"/>과 <Button value="Log In"></Button>이 같은 의미.

(EventListener에 대하여)
handleLoginSubmit(information form events : arguments) => Run Function
//추가적인 정보를 가진 채 함수 호출 (사용자가 제공한 공간에 JS가 event에 대한 정보를 지닌 argument를 넣음)

=> 모든 EventListener Function의 첫 번째 argument는 항상 지금 막 벌어진 일들에 대한 정보를 제공 (JS)

event.**preventDefault();**
//어떤 event의 '기본행동'이든 발생되지 않도록 막는 기능 수행 

요약 : 아무것도 안 하더라도/안 함으로써 JS가 event object를 담은 정보를 담은 채로 Function을 호출하면 브라우저가 기본동작 (새로고침)을 수행하는 것을 막을 수 있음.







