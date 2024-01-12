- **파일 이름**
    
    - 페이지 - ex) 로그인 페이지 → `Login.view.jsx`
    - 컴포넌트 - ex) 로그인 컴포넌트 → `Login.jsx`
    - CSS - ex) 인풋 컴포넌트 → `Input.style.js`
    
- **함수**
    
    - 화살표 함수 사용

    - `export` 방법
        ```jsx
        // 페이지 파일
        const LoginPage = () => {
        
        	return(
        		~~
        	)
        }
        
        export default LoginPage
        ```
        
        ```jsx
        // 컴포넌트 파일
        const Login = () => {
        
        	return(
        		~~
        	)
        }
        
        export default Login;
        ```
        
- **라이브러리**
    
    - 상태관리 라이브러리
        - 클라이언트 데이터 : `Recoil`
        - 서버 데이터 : `React-Query`
    - 통신: `axios` (단축 메서드 사용)
    - 라우터: `react-router-dom`
    - 스타일 : `styled-components`

- **디자인 패턴**
    - `Presentation Component - Container Component` ( 필요시 커스텀 훅 )
    [나는 리액트를 어떻게 설계할 것인가?](https://doiler.tistory.com/38)
    
- **GitHub**
    
    - 커밋 키워드

    | keyword  | description                                                                                                   |
    | -------- | ------------------------------------------------------------------------------------------------------------- |
    | `ADD`    | 기존에 없던 새로운 기능이 추가될 때                                                                           |
    | `UPDATE` | 기존에 있는 기능이 완전히 새롭게 바뀌었을 때                                                                  |
    | `DELETE` | 기능이 삭제될 때                                                                                              |
    | `MODIFY` | 일부 코드만 수정할 때, 변수명 등 매우 작은 부분. 즉, 전체 로직에 영향을 주지 않는 부분에 변경사항이 생겼을 때 |
    | `STYLE`  | ui, 스타일을 바꾸었을 때                                                                                      |
    | `FIX`    | 버그에 대한 이슈 해결 완료                                                                                    |
    | `BUG`    | 이슈를 생성할 버그가 있을 때                                                                                  |
    | `CORS`   | 설정과 관련한 파일 등을 수정할 때                                                                             |
    | `DOCS`   | 문서 작성, 마크다운 파일에 변경사항이 생겼을 때                                                               |
    | `REFACTOR`   | 기존 코드를 리팩토링 할 때                                                               |

    - 커밋 메시지
        - **[키워드] 한글로 메세지 작성 (** 키워드: **대문자로만 작성 )**
    - 브랜치 전략
        - **git flow :** main - dev(test) -feat/기능이름(영어로)

