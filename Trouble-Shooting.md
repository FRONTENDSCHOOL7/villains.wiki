
작성 형식
```
## 제목
- 관련 이슈 링크
- 날짜

### 문제
 한줄로 요약해서 적기

### 해결방법
 해결 방법 검색해서 찾은 블로그 링크들
```

## npm, 패키지 이슈
- 관련 이슈 링크
- 2023-11-01

### 문제
 윈도우와 맥 환경을 같이 사용하면서 패키지 충돌이 일어남!

 맥에서 npm run dev가 안되는 문제 발생: 패키지락에서 esbuild의 맥 환경에 대한 설정이 지워짐
 
 esbuild를 다시 까는 것으로 1차 문제 해결 `npm i -D esbuild`

 그 후 맥에서 빌드는 되지만, vite에서 bindings not found error가 발생

 아래 vitejs 공식 깃허브 이슈에서 해결 방법을 찾아봄 -> `npm i -D @swc/cli @swc/core`

![image](https://github.com/FRONTENDSCHOOL7/VILLAINS/assets/111721483/7cf8ed63-784a-44ed-a252-c4d8caf3b0b1)


### 해결방법
[ vitejs #74](https://github.com/vitejs/vite-plugin-react-swc/issues/74)

npm install의 경우 패키지락파일도 수정해버리기 때문에 머지 과정에서 수정되어버림! 따라서 `npm ci`로 하여 패키지락을 건들지 않고 설치할 수 있도록 함!

