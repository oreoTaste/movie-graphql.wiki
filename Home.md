### 0. graphQL-yoga 설치
#### 설치
```
$ npm i graphql-yoga
```

### 1. nodemon 
#### 파일이 수정될때마다 자동으로 서버를 재시작해줌

#### 설치
``` 
$ npm i nodemon -g
```
#### 적용
``` 
package.json에서..script 추가
"scripts": {
  "start": "nodemon"
},
```