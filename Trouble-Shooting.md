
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


## 리액트 쿼리와 라우터
- 관련 이슈 링크
- 2023-11-02

### 문제
 로그인하지 않은 사용자는 다시 로그인 페이지로 리다이렉트 시키기 위해 설정하던 중, 일부 페이지는 컴포넌트가 마운트 되기 전에 리액트 쿼리가 먼저 실행된다는 점을 발견했다. 그로 인해 리다이렉트가 안된다는 것도..

현재 코드: 컴포넌트가 마운트가 되면 토큰이 있는지 없는지 확인한다.
```jsx
import { Outlet, redirect, redirectDocument, useLoaderData, useLocation, useNavigate } from "react-router"
import { Wrap } from "../PageTemplate.style";
import NavMenu from "./NavMenu";
import { useEffect } from "react";

const PrivateLayout = () => {
    const navigate = useNavigate();
    const { pathname } = useLocation();
    const user = localStorage.getItem('user');
    let pass;
    useEffect(()=>{
        if(!user){
            navigate('/welcome', {state:pathname});
        } else{
            pass = JSON.parse(user);
        }
    }, []);

    return (
    <Wrap>
        <Outlet user={pass}/>
        <NavMenu/>
    </Wrap>
    )
}

export default PrivateLayout;
```

문제: 컴포넌트가 마운트 되기 전에 리액트 쿼리가 실행된다.
즉, 리액트 쿼리가 실행돼서 오류가 나면 컴포넌트가 마운트되지 않아서 리다이렉트 코드도 실행이 되지 않는다..!
### 해결방법
1. 첫번째 시도
라우터에서 errorElement를 도입하여 에러 메세지를 표시해준다.
에러 메세지만 표시해줄 뿐.. 리다이렉트를 시킬 순 없다.
```
error: 페이지를 찾을 수 없습니다.
Cannot read properties of undefined (reading 'accountname')
```

2. 두번째 시도
쿼리의 옵션에 enabled를 넣어서 쿼리가 실행할 조건을 설정해준다.
```jsx
 const { data, isError, isLoading, isFetching } = useQuery(...contactQuery(user),{enabled: !!user});
```
user가 없다면 작동하지 않게 하려고 했는데, 잘못 쓴 것인지 작동하지 않는다...

3. 세번째 시도
인자에 기본 값 넣어주기
```jsx
 const { data, isError, isLoading, isFetching } = useQuery(
    contactQuery(user ?? {accountname: "", token: ""})
  );
```
user가 없다면 기본값으로 객체를 넣어준다. accountname과 token의 값은 빈문자열로 false인 경우를 대비한다.
-> 실행이 잘 되긴 하지만, 다른 곳에서도 이와 같이 넣어줘야 한다는 문제점이 있어서 좀 더 간편한 방법을 알아보려고 한다.

## VITE GITHUB PAGE 배포하기!
- [관련 이슈 링크](https://github.com/FRONTENDSCHOOL7/villains/issues/76)
- 2023-11-03

### 문제
 깃허브 organization에서 세부 레포의 깃허브 페이지이기 때문에 base url 설정을 잘 맞추어야 한다. 또한 여러 빌드 관련 설정들을 추가하는데, 이 부분에서 많이 헤매서 결국 지인에게 여쭤봤다!

### 해결방법
 추가한 파일: 
 📂 ./jsconfig.json
 ```json
 {
    "compilerOptions": {
      "jsx": "react",
      "baseUrl": ".",
      "paths": {
        "@lib/*": ["src/lib/*"],
         },
      "module": "ESNext",
      "moduleResolution": "node"
    },
    "include": ["src", "**/*.js", "**/*.jsx"],
    "exclude": ["node_modules"]
  }
```
-  js 프로젝트라는 것을 명시해준다.
- 모듈들이 같은 프로젝트를 참조할 수 있도록 한다.
- 포함할 파일과 포함하지 않을 파일을 명시하여 성능을 높일 수 있다.
- `compilerOptions` 여러 옵션을 지정할 수 있다.
	- `jsx`
	- `baseUrl` 프로젝트 기본 경로 지정. 특정 경로를 지정하여 상대 경로를 편하게 쓸 수 있다.
	- `paths` baseUrl을 기준으로 파일을 불러올 기준점 설정
	- `module` 모듈 명
	- `moduleResolution`
- `exclude` 컴파일에 포함하지 않을 폴더
- `include` 컴파일에 포함할 폴더. 기본값으로 모든 폴더를 포함한다.

수정한 파일
📂./vite.config.js
```js
import { defineConfig, loadEnv } from 'vite';
import react from '@vitejs/plugin-react-swc';

// https://vitejs.dev/config/
export default defineConfig(({ command, mode }) => {
  const env = loadEnv(mode, process.cwd(), '');
  return {
    // Vite 설정
    base: env.NODE_ENV === 'production' ? '/villains/' : '/',
    plugins: [react()],
    define: {
      __APP_ENV__: JSON.stringify(env.APP_ENV),
    },
    resolve: {
      alias: [
        { find: '@lib', replacement: './lib' },
        { find: '@data', replacement: './data' },
        { find: '@components', replacement: './components' },
      ],
    },
    build: {
      rollupOptions: {
        output: {
          entryFileNames: '[name].js',
          assetFileNames: '[name].[ext]',
        },
      },
    },
  };
});
```
- 다른 옵션은 상황에 따라 설정해주면 되고, 이 프로젝트에서는 굳이 중요한 옵션들은 아니다.
- 가장 애먹었던 옵션이 `base`인데, 문제에서 말했듯이 이 부분을 교체해주어야 하며, 이를 교체하면서 라우트 설정도 손봐야 했다.
- 간단하게 `.env`의 모드가 `production`일 경우, 즉 `GitHub Actions`를 사용하여 배포한 경우 모든 라우트는 `/villains/`로 시작한다. 로컬에서는 간단하게 `/`로 시작하도록 지정. 빈문자열이어도 `/`로 지정된다.
- 이에 따라 라우터 설정도 바꿔줘야 한다.

📂src/config/route.config.js
결과적으로 이 파일은 처음과 비슷하다. 바뀐 부분이 있다면 부모의 `path`를 빈문자열로 지정하여 `base URL`이 적용될 때 이상하게 추가되는 일이 없도록 하였다.

📂src/config/pageUrlConfig.js
```js
const baseUrl = import.meta.env.BASE_URL;

class pageUlrConfig {
  homePage = `${baseUrl}main`;
  splashPage = `${baseUrl}`;
  signInPage = `${baseUrl}signIn`;
  signUpPage = `${baseUrl}signUp`;
  resultPage = `${baseUrl}main/:id`;
  feedPage = `${baseUrl}feed`;
  feedWritePage = `${baseUrl}feed/write`;
  feedDetailPage = `${baseUrl}feed/:id`;
  profilePage = `${baseUrl}user`;
  profileEdit = `${baseUrl}user/edit`;
  goodsPage = `${baseUrl}goods`;
  chatPage = `${baseUrl}chat`;
  goodsWritePage = `${baseUrl}goods/write`;
  goodsDetailPage = `${baseUrl}goods/:id`;

}

export default new pageUlrConfig();
```
- 이 파일과 설정 파일때문에 1시간동안 메인 브랜치에 머지를 5번 이상했다...
- VITE에서 환경 변수를 불러올 때는 `import.meta.env`라는 걸 사용한다.
- 여기에서 불러오고 있는 `BASE_URL`은 `vite.config.js`에서 설정한 `base`이다.
- `base`가 모드에 따라 바뀌며, 바뀌는 `base`로 시작해야 하기 때문에 템플릿 리터럴을 써서 위와 같이 적용했다. 이제 다른 라우트를 추가할 때는 위와 같이 ${baseUrl}로 시작해야 한다. 또한 ${baseUrl}바로 뒤에는 `/`가 붙으면 안된다!!

처음부터 pageUrlConfig를 사용해서 Link 등등에 사용하길 잘한 듯... 아니었으면 페이지마다 다 돌아가면서 다시 바꿔줘야 한다...



