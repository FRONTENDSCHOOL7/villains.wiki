## Recoil 이용해서 검색어 저장하기
### 상황
- 검색바는 헤더에 있고, 리스트박스는 메인에 있다.
- PageTemplate을 사용하여 헤더는 한 곳에서 관리한다. 즉, 헤더가 메인의 상태를 모른다.
- 검색에 change 이벤트가 일어나면 실시간으로 데이터 필터링을 해줘야 한다.

### 개념
1. Recoil에 저장하기 위해 아톰을 만들자!
📂src/store/queryAtom.js
```js
import { atom } from "recoil";

const queryAtom = atom({
    key: 'query',
    default: "",
});

export default queryAtom;
```
2. 입력하는 검색어를 아톰에 저장하자!
📂src/components/layout/Header.jsx
```jsx
import React, { useState } from "react";
import SearchBar from "../searchbar/searchbar";
import { useLocation } from "react-router";
import queryAtom from "../../store/queryAtom";
import { useRecoilState } from "recoil";

const Header = () => {
    const [query, setQuery] = useState("");
   //👇 useState와 사용법이 비슷한 이것이 바로 아톰에 값을 저장하게 해줌!
    const [queries, setQueries] = useRecoilState(queryAtom);
    
    const handleChangeQuery = (event) => {
        setQuery(event.target.value)
        setQueries(query);
    }

    //메인의 상태를 모르기 때문에 url을 사용하여 placeholder를 바꿔줌
    const { pathname } = useLocation();
    let placeholder;
    switch(pathname.split('/')[1]){
        case 'main':
            placeholder = `지하철역을 검색해주세요!`;
            break;
        case 'feed':
            placeholder = `유저를 검색해주세요`;
            break;
        default:
            placeholder = `검색어를 입력해주세요!`
    }

    return (
        <header>
        <SearchBar placeholder={placeholder} onChange={handleChangeQuery} value={query}/>
        </header>
    )
}

export default Header;
```
3. 저장한 검색어를 사용하자!
📂src/views/Home.view.jsx
```jsx
import React, {useState, useEffect}  from "react";
import PageTemplate from "../components/PageTemplate";
import { useRecoilValue } from "recoil";
import queryAtom from "../store/queryAtom";

const HomePage = () => {
  //전역에 저장한 검색어 꺼내오기
  const query = useRecoilValue(queryAtom);
  console.log(query);

  //생략

  useEffect(()=>{
    setPosts(data?.data.post);
  }, [!isLoading])

  return(
    <PageTemplate>
      //생략
    </PageTemplate>
  )
}

export default HomePage;
```
### 결론
`atom` 만들고 해당 아톰을 키로 하여 상태를 저장하고 꺼내올 수 있다.

`useRecoilState(atom)` 저장할 상태가 있는 곳에 선언해주고 `useState`처럼 사용하기

`useRecoilValue(atom)` 상태를 사용할 곳에 선언하여 사용가능~
