
## webpack
- 하나의 웹 어플리케이션은 여러 종류의 다양한 파일을의 관계에 의해서 이루어 집니다.(modules with dependencies) 어플리케이션의 크기가 커 질 수록 파일의 관계는 복잡해지고 무거워 집니다.따라서 다양한 파일들이 의존하는 그 관계(의존성 그래프)들을 정리하고, 최적화 하는 역할입니다.
 
- 어플리케이션의 의존성 그래프들을 해석해 묶어줍니다(번들링). 묶은 파일은 최적화, 압축 등을 통해 더 가볍게 작동할 수 있도록 도와줍니다.

- 클라이언트 서버에 적용한 webpack 설정 (webpack.config.js)
    ```javascript 
    const webpack = require('webpack');

    module.exports = {
        entry: [
          'react-hot-loader/patch',   // 역할 - 새로고침 없이 수정된 부분만 렌더링
          './src/index.js'            // React 파일의 시작점 (entry point)
        ],
        module: {
            rules: [
              {
                test: /\.(js|jsx)$/,    // babel 이 컴파일할 파일들 (js, jsx로 끝나는 파일들)
                exclude: /node_modules/,    // node_modules 에 있는 파일들은 제외
                use: ['babel-loader']
              }
            ]
          },
          resolve: {
            extensions: ['*', '.js', '.jsx']
          },
        plugins: [
            new webpack.HotModuleReplacementPlugin()
        ],
        output: {
          path: __dirname + '/dist', //__dirname : 현재 디렉토리, dist 폴더에 모든 컴파일된 하나의 번들파일 생성하여 번들링
          publicPath: '/',
          filename: 'bundle.js'
        },
        devServer: {
          contentBase: './dist',
          hot: true
        }
      };
    ```

## babel
- react의 컴포넌트들은 대부분 ES6의 문법에 따라 작성 됩니다. 하지만 브라우저에 따라 ES6의 문법을 이해하지 못할 수 있습니다. 따라서 이런 문제를 해결하기 위해 babel을 사용합니다.
#### `transpiling` 
- Webpack만으로는 ES6 자바스크립트 문법을 ES5로 변환하지 못합니다. 이를 가능하게 하기 위해 loader를 사용합니다. loader에 무언가를 입력하면 다른 무언가로 바꾸어 줍니다.
#### `babel-loader `
- ES6 문법을 브라우저가 이해할 수 있도록 해주는 웹팩 로더 
- `babel preset`
    - `env` : ES6문법을 ES5문법으로 컴파일
    - `react` : JSX 등 리액트의 문법을 ES5로 컴파일

- 참조
    - https://pro-self-studier.tistory.com/19
    - https://velog.io/@jeff0720/React-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%9D%84-%EA%B5%AC%EC%B6%95%ED%95%98%EB%A9%B4%EC%84%9C-%EB%B0%B0%EC%9A%B0%EB%8A%94-Webpack-%EA%B8%B0%EC%B4%88
