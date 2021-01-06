### 0. graphQL-yoga 설치
#### 설치
```
$ npm i graphql-yoga
```

### 1. nodemon 
#### 파일이 수정될때마다 자동으로 서버를 재시작해줌

#### 설치
``` 
$ npm i nodemon -D
```
#### 적용
``` 
package.json에서..script 추가
"scripts": {
  "start": "nodemon"
},
```
### 2. babel
#### 코드를 해석해서 (이전스타일의 코드 등으로) 변환해줌
#### 설치
```
npm i @babel/cli -D
npm i @babel/core -D
npm i @babel/node -D
npm i @babel/preset-env -D
```
#### 적용
```
package.json에서..script 추가
"scripts": {
  "start": "nodemon --exec babel-node index.js"
},

.babelrc에서 환경설정 추가
{
    "presets": ["@babel/preset-env"]
}
```