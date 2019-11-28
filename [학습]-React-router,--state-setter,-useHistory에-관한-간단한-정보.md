## React-router
1. react-router도 컨텍스트이다.
2. `<Router>`가 Provider의 역할을 하는듯!
3. 따라서 Routes.js에서 history를 불러와서 사용할 수 없다.
    - <Router>를 리턴하는 컴포넌트 파일에서는 history를 사용할 수 없다.
    - 아직 React-router context가 정의되어있지 않은 영역이기 때문

## useHistory 사용법
- useState를 통해 setter를 뽑았을 때, setter를 호출한다고 해서 상태가 즉시 바뀌는 건 아니다.
- 히스토리 이벤트리스너 설정
```javascript
import { useHistory } from 'react-router-dom';

const history = useHistory();
history.listen((newLocation, action) => {
  // history에 이벤트리스너를 부착하여, 히스토리 변경에 특정 로직이 작동하도록 구현할 수 있다.
  // action -> PUSH(새로운 페이지로 이동할 때) / POP(이전 페이지로 이동할 때) 2가지로 구성된다. 스택 생각할 것!
  // newLocation -> history 변경으로 이동하는 위치
});
```
- 히스토리 메소드
- go, goBack, goForward, push 등의 다양한 메소드를 사용할 수 있다.
```javascript
const handleHistoryBack = () => {
  history.goBack(); // POP action과 동일함
};
```

## state 설정함수는 동기가 아니다
- class component에서의 setState / function component에서의 useState를 통한 setter function은 비동기적으로 작동한다.
- 특히 `이벤트 핸들러 내에서 작동할 때 비동기적`이라고 한다.
- 리액트 성능상 이렇게 작동한다. 모아서 한꺼번에 처리하는 것임!
- 따라서 state가 바로 변경될 것을 생각하고 state를 사용하는 실수를 저지를 수 있다.