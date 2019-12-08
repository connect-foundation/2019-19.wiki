# `Client-Server`에서 `KKambi`가 구현한 부분
## Global Style 적용 (Styled Component 이용)
- `Root.js`에 구현
- reset css처럼 전역으로 적용하고 싶은 스타일이 있을 때! (폰트, body, focus요소 등)

## ThemeProvider 적용 (Styled Component 이용)
- `Root.js`를 보면 Stlye계의 Context임을 알 수 있습니다.
- 사용하는 값들을 `styles/theme.js`에 구현
- 자주 사용하는 스타일 요소(메인컬러 값이라던지, 특정 쉐도우박스라던지)를 Context처럼 어느 곳에서든 쓸 수 있어요.
- 현재 넷플릭스메인컬러 / 슬라이더컬러 2개 적용중

## Custom Player 구현
### 구현한 곳
    - `styles/css/PlayerButton.css`
    - `src/components/Player/`
    - `src/components/BackButton.js`
    - `src/Pages/Player.js`
- PlayerButton.css는 styled-component로 해결하기 어려운 부분을 구현했습니다.
- Player Page에서 엄청나게 많은 컴포넌트를 불러와 적용하는 방식입니다.
- [라이브러리 깃헙 링크](https://github.com/CookPete/react-player/blob/master/src/demo/App.js)

### 현재 문제사항
    1. chorme에서의 일부 스타일 미적용 문제 (파이어폭스만 꾸밈)
    2. 버튼이 아닌, 화면을 클릭해서 재생/일시정지할 때 키보드 액션이 먹지 않는 문제
- 1번 문제는 금방 해결하니까 제가 일요일, 월요일 간 고쳐보겠습니다.
- 2번 문제는 시도하지 않는 게 좋을 것 같습니다. 저도 여러가지 실험해봤는데 안되었고, 긴급한 문제가 아니라고 생각합니다.

### 앞으로 추가하셔야 할 기능
1. chrome 스타일링 문제 (`이건 월요일까지 제가 해결해보겠습니다`)
2. 파라미터로 video id를 받을 텐데, 그에 대한 axios 요청
3. axios 응답을 받아, 타이틀 / 비디오URL을 불러와 적용시키는 기능
    - Title: <TitleSpan> 컴포넌트 사이에 넣으면 됩니다.
    - Video URL: <ReactPlayer />의 `url` props로 전달해주면 됩니다.