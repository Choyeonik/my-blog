---
title: "컴포넌트가 한 화면에 다 뜬다: Vite 모듈 분리와 React Router로 페이지 나누기"
category: Learned
description: "12_React 실습 3편. Vite로 만든 React 프로젝트에서 컴포넌트를 파일 단위로 나눠 import/export로 조립하고, react-router-dom의 Route, Outlet, NavLink로 메뉴를 누르면 본문만 바뀌는 레이아웃을 만들었다."
date: 2026-11-24
---

## 들어가며 (Situation)

12_React 강의 `02_component/component-app` 실습이다.

| 편 | 다룬 것 |
|----|---------|
| 1편 | `createElement`, 가상 DOM, JSX, Fragment (CDN 방식) |
| 2편 | 함수형 컴포넌트, 컴포넌트 조합 (CDN 방식) |
| **3편 (이 글)** | `component-app` — Vite 프로젝트, 모듈 분리, React Router, CSS Module |

2편 마지막에 CDN 방식의 한계 두 가지를 적었다. 컴포넌트를 파일로 나눌 수 없고, 주소에 따라 화면을 바꾸는 "페이지"가 없다. 이번 실습은 Vite로 React 프로젝트를 만들어 이 둘을 하나씩 해결했다.

최종 폴더 구조는 이렇다.

```text
component-app/
├─ index.html
├─ package.json
└─ src/
   ├─ main.jsx
   ├─ App.jsx
   ├─ components/  Navbar.jsx, Navbar.module.css
   ├─ layouts/     Layout.jsx, Layout.module.css
   ├─ pages/       Main.jsx
   └─ module/
      ├─ 01_intro/   01_intro.jsx
      └─ 02_module/  user.js, NameCard.jsx, AgeCard.jsx, EmailCard.jsx, UserInfo.jsx
```

## 문제 상황 (Task)

프로젝트를 만든 직후 `App.jsx`는 Vite 템플릿(카운터 버튼, 로고)이었다. 여기에 실습 컴포넌트를 하나씩 붙여 나가야 했는데, 두 단계에서 문제가 생겼다.

1. **파일 분리**: 2편처럼 한 파일에 컴포넌트를 다 쓰면 금방 길어진다. 파일을 나누면 서로를 어떻게 불러오는가?
2. **페이지 분리**: 나눈 컴포넌트를 `App`에 넣으면 전부 한 화면에 동시에 뜬다. 실습 주석에 이렇게 적었다.

> 현재 02_ module 폴더까지 진행했을 때, 사용자 화면에 우리가 만든 컴포넌트를 보여주기 위해서는 App 컴포넌트에 집어 넣어야 한다. 페이지 별로 보여야 하는 컴포넌트, 보이면 안되는 컴포넌트가 존재한다.

## 해결 과정 (Action)

### 1. CDN에서 Vite 프로젝트로

먼저 무엇이 바뀌었는지 정리했다. `index.html`에는 `#root`와 모듈 스크립트 하나만 남는다.

```html
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
```

1편의 `ReactDOM.createRoot(...).render(...)`는 `main.jsx`로 옮겨 갔다. 전역 `ReactDOM` 대신 `import`로 가져온다.

```jsx
import { createRoot } from 'react-dom/client'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
    <App />
)
```

| 항목 | CDN + Babel standalone (1~2편) | Vite 프로젝트 (3편) |
|------|------------------------|---------------|
| React 버전 | 18.3.1 (UMD 파일은 18까지) | 19.x (`package.json`의 `^19.3.1`) |
| 불러오기 | 전역 `React`, `ReactDOM` | `import { createRoot } from 'react-dom/client'` |
| JSX 변환 시점 | 페이지 열 때마다 브라우저에서 | 개발 서버·빌드 시점에 미리 (`@vitejs/plugin-react`) |
| 컴포넌트 위치 | `<script type="text/babel">` 한 블록 | 파일별 `export` / `import` |
| 실행 | HTML 파일 열기 | `npm run dev` |

템플릿의 `main.jsx`에는 `<StrictMode>`로 `<App />`을 감싸는 코드와 `index.css` import가 있었는데, 실습 중에 지우고 `<App />`만 남겼다. `App.css`, `index.css`, `src/assets` 폴더도 같이 정리했다.

<!-- TODO: StrictMode를 뺀 이유를 강의에서 설명했는지? (예: 개발 모드 이중 렌더링으로 콘솔 로그가 두 번 찍히는 게 헷갈려서 등) -->
<!-- TODO: 프로젝트 생성 명령어 (npm create vite@latest component-app 등) 와 템플릿 선택(React / JavaScript)을 확인해 주세요 -->

### 2. 컴포넌트 하나 = 파일 하나

첫 모듈은 `module/01_intro/01_intro.jsx`다.

```jsx
/*
    .jsx 는 js xml 의 약자로서
    단순 js 파일이 아닌 jsx 문법을 사용해서
    컴포넌트들을 작성하는 파일임을 확실하게 나타낸다.
*/

function Hello() {
    return <h3>HelloWorld~~~~~~~</h3>
}

export default Hello;
```

2편의 컴포넌트와 다른 점은 마지막 줄 `export default Hello;` 하나다. 파일 바깥에서 쓰게 하려면 내보내야 한다. ES 모듈에서 파일은 각자 자기만의 스코프를 가지기 때문에, 내보내지 않은 함수는 다른 파일에서 보이지 않는다.

### 3. 데이터와 화면 쪼개기: named export와 default export

`module/02_module`에서는 한 사람의 정보를 이름·나이·이메일 카드 세 개로 나눴다. 데이터는 `user.js`로 따로 뺐다. JSX가 없으니 확장자도 `.js`다.

```js
export const user = {
    name: '홍길동',
    age: 20,
    email: 'hong@example.com',
};
```

카드 컴포넌트들은 이 `user`를 불러다 쓴다.

```jsx
// NameCard.jsx
import { user } from "./user";

export default function NameCard() {
    return <h1 style={{color : 'red'}}>{user.name}</h1>
}
```

```jsx
// AgeCard.jsx
/*
    export default 는 {} 없이 이름으로
    import 를 받을 수 있지만, 파일 당 1개로 제한이 된다.
    export 는 {} 를 통해서 import 받을 수 있으며, 여러 개를 하나의 파일에서 내보낼 수 있다.
*/

import { user } from "./user";

export default function AgeCard() {
    return <h2 style={{color : 'orange'}}>{user.age}</h2>
}
```

`user.js`는 `export const user`(named), 카드들은 `export default function`(default)으로 내보냈다. 그래서 불러오는 쪽 문법도 다르다.

| | named export | default export |
|---|---|---|
| 내보내기 | `export const user = {...}` | `export default function NameCard() {...}` |
| 불러오기 | `import { user } from "./user"` | `import NameCard from "./NameCard"` |
| 중괄호 | 필요 | 없음 |
| 이름 | 내보낸 이름 그대로 (`as`로 바꿀 수 있음) | 불러올 때 아무 이름이나 가능 |
| 파일당 개수 | 여러 개 | 1개 |

이 실습에서는 "파일 하나에 컴포넌트 하나는 default, 여러 곳에서 공유하는 값은 named"로 썼다. React 공식 문서도 두 방식을 섞어 쓰는 것을 예시로 보여 준다([React - 컴포넌트 import 및 export 하기](https://ko.react.dev/learn/importing-and-exporting-components)).

세 카드는 `UserInfo`가 하나로 묶는다. 2편의 `MainLayout`과 같은 조합인데, 이번에는 조각들이 **다른 파일**에 있다.

```jsx
/*
    Age , Name , Email 컴포넌트를 하나로
    묶기 위한 상위 컴포넌트
*/

import NameCard from "./NameCard";
import AgeCard from "./AgeCard";
import EmailCard from "./EmailCard";

function UserInfo() {
    return (
        <div style={ { width : 300 , border : '1px solid black'} }>
            <NameCard/>
            <AgeCard/>
            <EmailCard/>
        </div>
    );
}

export default UserInfo;
```

`style`의 `width : 300`처럼 숫자만 쓰면 React가 `px` 단위를 붙여 준다([React - Common components의 style](https://react.dev/reference/react-dom/components/common#applying-css-styles)).

```mermaid
flowchart LR
    U["user.js<br/>export const user"] -->|"import { user }"| N["NameCard.jsx"]
    U -->|"import { user }"| A["AgeCard.jsx"]
    U -->|"import { user }"| E["EmailCard.jsx"]
    N -->|"import NameCard"| I["UserInfo.jsx"]
    A -->|"import AgeCard"| I
    E -->|"import EmailCard"| I
```

### 4. 첫 시도: App에 다 넣기

만든 컴포넌트를 화면에 띄우려고 `App`에 둘 다 넣었다. 지금은 주석으로 남아 있는 코드다.

```jsx
import Hello from "./module/01_intro/01_intro"
import UserInfo from "./module/02_module/UserInfo"

function App() {
  return (
    // <>
    //   <Hello/>
    //   <UserInfo/>
    // </>
    ...
  )
}
```

화면에는 `Hello`와 `UserInfo`가 위아래로 같이 뜬다. 실습이 쌓일수록 `App` 안의 컴포넌트가 늘어나고, 전부 한 화면에 쌓인다. "프로젝트 생성" 실습을 보고 싶을 때는 `Hello`만, "모듈" 실습을 볼 때는 `UserInfo`만 보이게 하고 싶었다.

`App.jsx` 위에 남긴 주석도 이 단계에서 쓴 것이다.

> React 에서는 import/export 가 굉장히 중요하다. 만약 import 를 했는데 실제로 사용하지 않으면 오류가 발생할수 있기 때문에 오류 발생 시 첫 번째로 확인하면 좋은 것은 import 구문이다.

import 구문부터 확인하라는 건 맞는 말인데, 한 군데는 바로잡아 둔다. 불러놓고 **안 쓰는** import는 실행 오류가 아니다. 이 프로젝트에 설정된 oxlint(`npm run lint`) 같은 린터가 경고를 띄울 뿐이다. 화면이 하얗게 나오는 실제 오류는 주로 이런 경우에 난다.

| 실수 | 결과 |
|------|------|
| 경로 오타 `import Hello from "./module/01_intro/intro"` | Vite가 파일을 못 찾아 에러 화면 |
| default를 named로 불러옴 `import { NameCard } from "./NameCard"` | 해당 이름의 export가 없다는 에러 |
| named를 default로 불러옴 `import user from "./user"` | default export가 없다는 에러 |
| 불러놓고 안 씀 | 실행은 정상, 린트 경고 |

<!-- TODO: 실제로 import 때문에 오류를 겪었는지? 겪었다면 어떤 에러 메시지였는지 -->

### 5. React Router: 주소마다 다른 컴포넌트

해결책은 **라우팅**이었다. 실습 주석의 정의다.

> 라우팅 : 요청한 URL 주소에 따라 보여줄 컴포넌트를 정의하는 것이다.

`react-router-dom`을 설치했다 (`package.json` 의존성에 `"react-router-dom": "^7.18.6"`이 추가됐다). 그리고 `App`을 이렇게 바꿨다.

```jsx
import { BrowserRouter, Routes , Route} from 'react-router-dom'
import Layout from "./layouts/Layout";
import Main from "./pages/Main";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout/>}>
          <Route index element = {<Main/>}/>
          <Route path = "vite/intro" element = {<Hello/>}/>
          <Route path = "vite/module" element = {<UserInfo/>}/>
        </Route>
      </Routes>
    </BrowserRouter>
  )
}
```

| 컴포넌트 | 역할 |
|----------|------|
| `BrowserRouter` | 라우팅을 쓸 영역 전체를 감싸는 최상위. 브라우저 주소창(History API)과 연결한다 |
| `Routes` | `Route`들을 묶고, 현재 주소와 가장 잘 맞는 하나를 고른다 |
| `Route` | `path`(주소)와 `element`(보여줄 컴포넌트)를 연결한다 |

여기서 `Route`가 `Route`를 품고 있는 게 핵심이다. 바깥 `Route path="/"`의 `element`는 `Layout`이고, 안쪽 세 `Route`는 그 **자식 라우트**다.

- 자식의 `path`는 `"vite/intro"`처럼 앞에 `/`가 없다. 부모 경로 `/` 뒤에 이어 붙는 상대 경로라 실제 주소는 `/vite/intro`가 된다.
- `index`는 `path` 대신 쓰는 속성이다. 부모 주소(`/`) 그 자체로 들어왔을 때 보여 줄 기본 자식이다([React Router - Routing](https://reactrouter.com/start/declarative/routing)).

| 주소 | 바깥 (항상) | 안쪽 (Outlet 자리) |
|------|-------------|---------------------|
| `/` | `Layout` | `Main` (index) |
| `/vite/intro` | `Layout` | `Hello` |
| `/vite/module` | `Layout` | `UserInfo` |

### 6. Layout과 Outlet: 메뉴는 그대로, 본문만 교체

자식 라우트의 컴포넌트가 어디에 그려질지는 부모 `Layout`이 정한다.

```jsx
import { Outlet } from 'react-router-dom';
import Navbar from '../components/Navbar';
import styles from './Layout.module.css';

/*
    Outlet
    현재 주소와 일치하는 하위 Route의 컴포넌트가 이 위치에 렌더링 된다.
    메뉴를 클릭하면 Navbar는 그대로 있고 Outlet 부분만 바뀐다.
*/
function Layout() {
    return (
        <div className={styles.layout}>
            <Navbar/>
            <main className={styles.content}>
                {/* 
                JSX 내부의 주석
                Outlet 엘리먼트는 경로(Path) 에 따라서
                다른 컴포넌트로 대체되는 엘리먼트이다. 
                */}                
                <Outlet/>
            </main>
        </div>
    );
}
```

2편의 `MainLayout`은 `<Header/><NavBar/><Main/><Footer/>`가 고정이었다. 여기서는 `Navbar` 자리는 고정이고, `<Outlet/>` 자리에 들어갈 컴포넌트를 주소가 정한다. 페이지마다 메뉴를 복붙할 필요가 없다.

JSX 안에서 주석을 다는 방법도 여기서 처음 썼다. `//`나 `<!-- -->`는 JSX 태그 사이에서 텍스트로 취급되거나 문법 에러가 나므로, 1편에서 배운 중괄호 표현식 안에 JS 주석을 넣는 `{/* */}` 형태를 쓴다.

### 7. NavLink: 새로고침 없이 주소 바꾸기

메뉴는 `Navbar`가 그린다.

```jsx
import { NavLink } from 'react-router-dom';
import styles from './Navbar.module.css';

/*
    Link / NavLink
    <a href>는 페이지 전체를 새로 불러오지만, Link는 새로고침 없이 주소만 바꿔 컴포넌트를 교체한다.
        <Link to="/props">props</Link>

    NavLink는 Link와 같고, 현재 주소와 일치하면 isActive가 true가 되어 스타일을 바꿀 수 있다.
*/
const activeStyle = ({isActive}) => isActive ? {backgroundColor: 'orangered', color: 'white'} : undefined;

function Navbar() {
    return (
        <nav className={styles.nav}>
            <h2><NavLink to="/">React 챕터</NavLink></h2>

            <h4>01. Vite</h4>
            <NavLink to="/vite/intro" style={activeStyle}>프로젝트 생성</NavLink>
            <NavLink to="/vite/module" style={activeStyle}>모듈</NavLink>
        </nav>
    );
}
```

| | `<a href>` | `<Link to>` | `<NavLink to>` |
|---|---|---|---|
| 클릭 시 | 서버에 새로 요청, 페이지 전체 새로고침 | 주소만 바꾸고 해당 컴포넌트만 교체 | `Link`와 동일 |
| 상태 유지 | 초기화됨 | 유지됨 | 유지됨 |
| 현재 메뉴 표시 | 직접 구현 | 직접 구현 | `isActive`로 바로 가능 |

`style`에 객체가 아니라 **함수**를 넘긴 게 2편과 다른 점이다. `NavLink`는 `style`·`className`에 함수를 받으면 `{ isActive }`를 인자로 호출해 준다([React Router - NavLink](https://reactrouter.com/api/components/NavLink)). 그래서 현재 주소의 메뉴만 주황 배경에 흰 글씨가 된다. 아닐 때 `undefined`를 돌려주면 스타일을 안 붙인다.

메뉴 클릭부터 화면이 바뀌기까지의 흐름을 정리하면 이렇다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant N as NavLink
    participant R as BrowserRouter / Routes
    participant L as Layout
    U->>N: "모듈" 클릭
    N->>R: 주소를 /vite/module 로 변경 (새로고침 없음)
    R->>R: 자식 Route 중 path="vite/module" 매칭
    R->>L: Layout 유지, Outlet에 UserInfo 전달
    L-->>U: Navbar 그대로, 본문만 UserInfo로 교체
    N-->>U: "모듈" 메뉴 isActive → 주황 배경
```

### 8. CSS Module: 클래스 이름 충돌 막기

`Navbar`와 `Layout`은 CSS를 `styles`라는 객체로 불러와 `className={styles.nav}`처럼 썼다.

```jsx
/*
    CSS Module
    파일명을 '이름.module.css'로 작성하고 객체로 import 해서 className에 넣는다.
    클래스명이 고유한 이름으로 바뀌어(Navbar-module__nav__xxxxx) 다른 컴포넌트와 충돌하지 않는다.
    (일반 CSS는 import './style.css'; 처럼 가져오며 페이지 전체에 적용된다.)
*/
import styles from './Navbar.module.css';
```

일반 CSS는 어느 파일에서 import해도 페이지 전체에 적용된다. `Navbar`에서 `.nav`를 정의하고 다른 컴포넌트에서도 `.nav`를 정의하면 서로 덮어쓴다. 파일 이름이 `.module.css`로 끝나면 Vite가 CSS Module로 처리해 클래스 이름을 파일마다 고유하게 바꿔 준다([Vite - CSS Modules](https://vite.dev/guide/features#css-modules)).

다만 지금 `Navbar.module.css`, `Layout.module.css`는 **빈 파일**이다. `styles.nav`, `styles.layout`, `styles.content`에 해당하는 클래스가 정의되지 않았으니 `className`에는 `undefined`가 들어가고, 화면에 적용되는 스타일은 없다. 지금 보이는 스타일은 `NavLink`의 인라인 `activeStyle`뿐이다.

<!-- TODO: module.css에 스타일을 채우는 건 다음 실습에서 하는지? 채웠다면 코드를 받아서 이 절을 보강 -->

## 결과 (Result)

| 비교 | 처음 (템플릿 + `<Hello/><UserInfo/>`) | 최종 (라우터) |
|------|------|------|
| 화면 구성 | 모든 실습 컴포넌트가 한 화면에 쌓임 | 주소 3개(`/`, `/vite/intro`, `/vite/module`)마다 본문 1개씩 |
| 메뉴 | 없음 | `Navbar`에 `NavLink` 3개, 현재 메뉴 강조 |
| 공통 영역 | - | `Layout` 1개를 모든 페이지가 공유 (`Outlet`) |
| 컴포넌트 파일 | `App.jsx` 1개 | 9개 (`App`, `Layout`, `Navbar`, `Main`, `Hello`, `UserInfo`, 카드 3개) + `user.js` |
| 실습 추가 방법 | `App` 안에 태그 추가 | 컴포넌트 파일 1개 + `Route` 1줄 + `NavLink` 1줄 |

- `user.js` 하나를 카드 세 개가 import해서 쓰니, 이름을 바꾸려면 `user.js` 한 군데만 고치면 된다.
- 2편의 "조각을 조립한다"를 파일 단위로 확장했고, 거기에 "주소에 따라 조각을 바꿔 끼운다"를 더했다.
- 다음 실습이 늘어나도 `module/` 아래에 폴더를 만들고 `Route`와 `NavLink`를 한 줄씩 추가하면 되는 구조가 됐다.

<!-- TODO: npm run dev로 띄워서 메뉴 클릭 시 새로고침 없이 바뀌는 것을 확인했는지? 확인했다면 한 줄 추가 -->

## 더 학습하면 좋은 개념

- **Props** — 지금 카드들은 `user.js`의 같은 `user`만 보여 줄 수 있다. 부모가 값을 넘기는 props를 쓰면 `<NameCard name="..."/>`처럼 다른 사람 정보도 같은 컴포넌트로 그릴 수 있다. `Navbar` 주석의 `<Link to="/props">`가 이 다음 실습으로 보인다.
- **SPA와 History API** — `Link`가 새로고침 없이 주소를 바꾸는 원리는 브라우저의 `history.pushState`다. 배포할 때 새로고침하면 404가 나는 문제(서버 fallback 설정)도 여기서 나온다.
- **`useParams`, `useNavigate`** — `/user/3`처럼 주소에 값을 담거나, 버튼 클릭 후 코드로 페이지를 옮길 때 쓰는 React Router 훅.
- **react-router v7과 `react-router-dom`** — v7부터는 `react-router` 패키지 하나로 합쳐졌고, `react-router-dom`은 호환용으로 같은 내용을 다시 내보낸다. 새 프로젝트에서는 `react-router`에서 import하는 쪽을 권장한다.
- **번들러와 HMR** — Vite가 개발 중에는 번들 없이 ES 모듈을 그대로 주고, 저장하면 바뀐 모듈만 교체하는 방식. CDN 방식보다 빠른 이유다.

## 참고 자료

- [Vite 공식 문서 - 시작하기](https://vite.dev/guide/)
- [Vite 공식 문서 - CSS Modules](https://vite.dev/guide/features#css-modules)
- [React 공식 문서 - 컴포넌트 import 및 export 하기](https://ko.react.dev/learn/importing-and-exporting-components)
- [React 공식 문서 - Common components (style)](https://react.dev/reference/react-dom/components/common#applying-css-styles)
- [React 공식 문서 - createRoot](https://react.dev/reference/react-dom/client/createRoot)
- [React Router 공식 문서 - Routing (Declarative)](https://reactrouter.com/start/declarative/routing)
- [React Router 공식 문서 - NavLink](https://reactrouter.com/api/components/NavLink)
- [React Router 공식 문서 - Outlet](https://reactrouter.com/api/components/Outlet)
- [React Router 공식 문서 - Upgrading from v6](https://reactrouter.com/upgrading/v6)
- [MDN - JavaScript 모듈](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Modules)
