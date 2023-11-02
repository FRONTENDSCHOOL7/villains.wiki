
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

