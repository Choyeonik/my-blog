---
title: "화면을 조각으로 나눠 조립하기: 함수형 컴포넌트와 컴포넌트 조합"
category: Learned
description: "12_React 실습 2편. JSX로 함수형 컴포넌트를 만들고 Header, NavBar, Main, Footer를 MainLayout 하나로 조합하며, 화면을 조각으로 나누는 방법과 CDN 방식의 한계를 정리했다."
date: 2026-11-24
---

## 들어가며 (Situation)

12_React 강의 `02_component` 폴더의 나머지 실습이다.

| 편 | 다룬 것 |
|----|---------|
| 1편 | `createElement`, 가상 DOM, JSX, Fragment |
| **2편 (이 글)** | `02_component/01_function-component.html`, `02_composition.html` |
| 3편 | `component-app` (Vite 프로젝트, 모듈 분리, React Router) |

1편에서 JSX로 엘리먼트를 편하게 만드는 법을 익혔다. 이번에는 그 엘리먼트를 **함수 단위로 묶고, 묶은 것끼리 조립해서** 한 페이지를 만들었다.

## 문제 상황 (Task)

1편 마지막 코드는 `const element = (<>...</>)`처럼 변수 하나에 화면 전체를 담았다. 페이지가 헤더, 내비게이션, 본문, 푸터로 커지면 이 변수 하나가 끝없이 길어진다. 헤더만 고치고 싶어도 전체를 뒤져야 하고, 같은 헤더를 다른 페이지에서 쓰려면 복사해야 한다.

## 해결 과정 (Action)

### 1. JSX로 함수형 컴포넌트 만들기

1편의 `Helloworld` 컴포넌트는 `createElement`를 반환했다. 이제 JSX를 반환한다.

```jsx
// 함수형 컴포넌트의 특징
// 1. 앞글자 대문자!
// 2. retuen 엘리먼트!
function Header() {
    return (
        <>
            <h1>헤더입니다!!</h1>
            <h3>사이트 이름~~~</h3>
        </>
    );
}

ReactDOM.createRoot(document.getElementById('root'))
        // .render(React.createElement(Header));
        // 함수형 컴포넌트를 쉽게 엘리먼트로 변환하는 문법
        // 컴포넌트의 앞글자가 소문자면 컴포넌트로 인식하는 것이
        // 아닌 단순 html 요소로 인식하게 된다.
        .render(<Header/>);
```

주석 처리한 `React.createElement(Header)`와 `<Header/>`가 같은 코드다. 1편에서 본 것처럼 Babel이 `<Header/>`를 `createElement(Header)`로 바꿔 준다.

1편에서는 대문자를 "일반 함수와 구분하는 관례"라고 적었는데, JSX에서는 실제 동작이 갈린다. Babel이 태그 이름의 첫 글자를 보고 변환 방식을 정하기 때문이다.

```mermaid
flowchart TD
    A["JSX 태그"] --> B{"첫 글자?"}
    B -->|"소문자 &lt;header/&gt;"| C["createElement('header')<br/>문자열 → HTML 태그"]
    B -->|"대문자 &lt;Header/&gt;"| D["createElement(Header)<br/>함수 참조 → 컴포넌트 호출"]
```

`<header/>`로 쓰면 우리가 만든 함수는 호출되지도 않고 빈 HTML `<header>` 태그가 생긴다. React 공식 문서도 "컴포넌트 이름은 항상 대문자로 시작해야 한다"고 명시한다([React - 첫 번째 컴포넌트](https://ko.react.dev/learn/your-first-component)).

### 2. 화면을 조각으로 나누고 조립하기 (Composition)

`02_composition.html`에서는 페이지를 네 조각으로 나눴다.

```jsx
function Header() {
    return (
        <>
            <h1>헤더입니다!!</h1>
            <h3>사이트 이름~~~</h3>
        </>
    );
}

function NavBar() {
    return (
        <>
            <h3>네비게이션 바 입니다!!!!!</h3>
        </>
    );
}

function Footer() {
    return (
        <>
            <h3>푸터 입니다!!</h3>
        </>
    );
}
```

본문 `Main`은 `user` 객체를 받아 1편에서 배운 중괄호 표현식으로 출력했다.

```jsx
const user = {
    name : "조평훈",
    phone : "010-1234-5678",   // 블로그용으로 번호 가림
    age : 20,
    gender : '남'
};

function Main() {
    return (
        <>
            <h3>이름 : {user.name}</h3>
            <h3>전화번호 : {user.phone}</h3>
            <h3>나이 : {user.age}</h3>
            <h3>성별 : {user.gender}</h3>
        </>
    );
}
```

그리고 이 넷을 `MainLayout` 하나로 조립했다.

```jsx
function MainLayout() {
    return(
        <div style={{border : '1px solid black', backgroundColor : 'red'}}>
                <Header/>
                <NavBar/>
                <Main/>
                <Footer/>
        </div>
    );
}

ReactDOM.createRoot(document.getElementById('root'))
        .render(<MainLayout/>);
```

`render`에는 `<MainLayout/>` 하나만 넘긴다. 나머지는 `MainLayout`이 알아서 그린다. 컴포넌트가 컴포넌트를 품는 트리 구조가 된다.

```mermaid
flowchart TD
    R["#root"] --> L["MainLayout<br/>(div, 테두리·배경)"]
    L --> H["Header"]
    L --> N["NavBar"]
    L --> M["Main<br/>(user 출력)"]
    L --> F["Footer"]
```

여기서 두 가지를 확인했다.

**Fragment와 div의 쓰임 구분.** 1편에서는 "불필요한 div 대신 Fragment"라고 정리했다. 이번에 조각 컴포넌트들은 전부 `<></>`로 감쌌지만, `MainLayout`만 `<div>`를 썼다. 여기서는 테두리와 배경색을 칠할 **실제 영역이 필요**했기 때문이다. 감싸는 목적이 문법뿐이면 Fragment, 스타일이나 레이아웃용 영역이 필요하면 `div`다.

**`style={{ }}` 이중 중괄호.** 바깥 `{ }`는 1편의 "JSX 안에 JS 표현식 넣기"이고, 안쪽 `{ }`는 JS 객체 리터럴이다. React에서 `style` 속성은 문자열이 아니라 객체를 받는다. 그래서 CSS의 `background-color`도 JS 프로퍼티 이름 규칙에 맞춰 `backgroundColor`(camelCase)로 썼다([React - Common components의 style](https://react.dev/reference/react-dom/components/common#applying-css-styles)).

| | HTML | JSX |
|---|---|---|
| 클래스 | `class="hi"` | `className="hi"` |
| 인라인 스타일 | `style="background-color: red"` | `style={{backgroundColor: 'red'}}` |

<!-- TODO: Main이 바깥 전역 user를 직접 읽는 구조인데, 강의에서 props로 넘기는 방식도 다음 시간에 다룬다고 했는지? 다뤘다면 다음 편 예고로 한 줄 -->

### 3. 사소한 차이: script를 #root 밖으로

`02_fragment.html`과 `01_function-component.html`에서는 `<script type="text/babel">`을 `<div id="root">` **안에** 넣어 두었다.

```html
<div id="root">
    <script type="text/babel">
        ...
    </script>
</div>
```

`02_composition.html`에서는 `#root`를 비워 두고 script를 밖으로 뺐다.

```html
<div id="root">
</div>

    <script type="text/babel">
        ...
    </script>
```

둘 다 화면은 나온다. 하지만 `render`는 `#root`의 내용을 React가 관리하는 내용으로 채우는 함수다([React - createRoot](https://react.dev/reference/react-dom/client/createRoot)). `#root` 안에 다른 요소를 넣어 두면 그 요소는 React 관리 대상이 아닌데 같은 자리에 섞인다. 공식 문서 예시처럼 `#root`는 비워 두는 쪽이 맞다.

### 4. 한계: 한 파일, 한 화면

`02_composition.html`까지 오니 두 가지가 걸렸다.

- 컴포넌트 다섯 개가 전부 `<script type="text/babel">` 한 블록 안에 있다. `Header`만 다른 페이지에서 쓰고 싶어도 파일로 떼어 낼 방법이 없다.
- `render`에 넘긴 `MainLayout`이 항상 통째로 그려진다. 주소에 따라 본문만 바꾸는 식의 "페이지" 개념이 없다.

1편 주석에 적어 둔 "React 를 사용하는 방법 1. React 앱 생성"이 이 둘을 해결하는 방법이었다. Vite로 만든 `component-app` 프로젝트에서 컴포넌트를 파일로 나누고 라우터로 페이지를 나눈 과정은 3편에 이어서 정리했다.

## 결과 (Result)

| 단계 | 파일 | 구조 |
|------|------|------|
| 1 | `01_function-component.html` | 컴포넌트 1개 (`Header`), `<Header/>`로 렌더링 |
| 2 | `02_composition.html` | 컴포넌트 5개 (`Header`, `NavBar`, `Main`, `Footer` → `MainLayout`), `render`에는 1개만 |

- `render`에 넘기는 것은 `<MainLayout/>` 하나로 줄고, 화면 구성은 `MainLayout` 안의 네 줄(`<Header/>`, `<NavBar/>`, `<Main/>`, `<Footer/>`)만 보면 파악된다. 헤더를 고치려면 `Header` 함수만 열면 된다.
- 컴포넌트 이름의 대문자가 관례가 아니라 Babel 변환 규칙이라는 걸 `createElement(Header)` 주석과 나란히 놓고 확인했다.
- Fragment(문법상 묶기)와 div(실제 영역 필요)를 언제 쓰는지 구분이 생겼다.
- 반대로 한 파일·한 화면이라는 CDN 방식의 한계도 분명해졌다. 3편의 출발점이다.

## 더 학습하면 좋은 개념

- **Props** — 지금 `Main`은 바깥의 전역 `user`를 직접 읽는다. 부모가 자식에게 값을 넘기는 props를 쓰면 같은 `Main`에 다른 사용자를 넣어 재사용할 수 있다.
- **children prop** — `MainLayout`처럼 감싸는 컴포넌트를 `<Layout><Main/></Layout>` 형태로 만들 때 쓴다. 조합(composition)의 다음 단계다.
- **ES Modules (`import` / `export`)** — 컴포넌트를 파일로 나누는 기반. 3편에서 바로 쓴다.
- **컴포넌트 순수성** — 같은 입력이면 같은 JSX를 돌려줘야 한다는 React의 전제. 지금처럼 전역 `user`를 읽는 구조가 왜 위험해질 수 있는지와 연결된다.

## 참고 자료

- [React 공식 문서 - 첫 번째 컴포넌트](https://ko.react.dev/learn/your-first-component)
- [React 공식 문서 - Common components (className, style)](https://react.dev/reference/react-dom/components/common)
- [React 공식 문서 - createRoot](https://react.dev/reference/react-dom/client/createRoot)
- [React 공식 문서 - Fragment](https://react.dev/reference/react/Fragment)
