---
title: "createElement를 매번 쓸 순 없다: React 엘리먼트, 가상 DOM, 그리고 JSX"
category: Learned
description: "12_React 실습 1편. CDN으로 React를 불러와 React.createElement로 첫 엘리먼트를 그리고, 같은 화면을 JSX와 Babel로 다시 쓴 뒤 Fragment로 여러 요소를 묶는 규칙까지 정리했다."
date: 2026-11-24
---

## 들어가며 (Situation)

11_JavaScript를 끝내고 12_React 강의에 들어왔다. 첫 두 폴더를 두 편으로 나눴다.

| 편 | 다룬 것 |
|----|---------|
| **1편 (이 글)** | `01_intro/01_createElement.html`, `02_component.html`, `02_component/01 JSX/01_jsx-intro.html`, `02_fragment.html` |
| 2편 | `02_component/02_component/` 함수형 컴포넌트·조합 |
| 3편 | `component-app` (Vite 프로젝트, 모듈 분리, React Router) |

이번 글은 빌드 도구 없이 HTML 파일 하나에 `<script>`로 React를 불러와서, 화면에 글자 하나를 띄우는 것부터 시작했다.

## 문제 상황 (Task)

지금까지는 DOM을 직접 만졌다. `document.getElementById`로 요소를 잡고 `innerHTML`이나 이벤트 핸들러를 붙였다. React는 이 일을 대신 해 주는 라이브러리인데, 그러려면 먼저 "화면에 그릴 것"을 React가 알아듣는 형태로 넘겨줘야 한다.

그 형태가 **엘리먼트**다. 그런데 엘리먼트를 만드는 기본 API인 `React.createElement`는 요소 하나 만드는 데 인자가 세 개씩 들어간다. 요소가 수십 개인 화면을 이걸로 짤 수 있을까, 가 이번 실습의 질문이었다.

## 해결 과정 (Action)

### 1. React를 불러오는 두 가지 방법

실습 파일 머리에 남긴 주석이다.

```html
<!--
    React 를 사용하는 방법은 크게 2가지가 있다.
    1. React 앱 생성
    2. 아래 script 태그처럼 사용할 라이브러리 임포트
-->
<script crossorigin src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>
```

이번 글은 2번, CDN 방식이다. 파일 두 개를 불러오는 이유는 역할이 다르기 때문이다.

| 라이브러리 | 전역 객체 | 하는 일 |
|-----------|-----------|---------|
| `react` | `React` | 엘리먼트·컴포넌트를 **만든다** (`createElement`) |
| `react-dom` | `ReactDOM` | 만든 것을 실제 브라우저 DOM에 **그린다** (`createRoot().render()`) |

여기서 버전을 `18.3.1`로 고정한 데는 이유가 있다. 이 `umd/...js` 파일은 React 18까지만 제공되고, React 19부터는 UMD 빌드가 제거됐다([React 19 업그레이드 가이드](https://react.dev/blog/2024/04/25/react-19-upgrade-guide#umd-builds-removed)). 3편의 Vite 프로젝트가 React 19인 것과 대조된다.

### 2. createElement로 첫 엘리먼트 만들기

```js
/*
    1번째 인자 : 만들려는 요소의 타입(ex) h1 , div , pre)
    2번쨰 인자 : 요소의 프로퍼티를 표현
    3번째 인자 : 자식 요소 표현
*/
const hiElement = React.createElement('h1' , {className: 'hi'} , 'helloworld!!');

ReactDOM.createRoot(document.getElementById('root')).render(hiElement);
```

HTML로 치면 `<h1 class="hi">helloworld!!</h1>` 한 줄이다. 두 번째 인자에서 `class`가 아니라 `className`인 게 눈에 띄었다. `class`는 JS 예약어라 DOM 프로퍼티 이름도 원래 `className`이고, React도 그걸 따른다.

`createElement`가 돌려주는 건 실제 DOM 노드가 아니다. 실습 주석에 이렇게 적었다.

> React 는 가상 돔(Virtual DOM) 이라는 개념을 가지고 있다. 메모리 상에 존재하는 DOM (코드 상으로 구현)

즉 `hiElement`는 "h1을, 이 속성으로, 이 자식을 넣어서 그려 달라"는 설명이 담긴 평범한 JS 객체다. 실제 `<h1>` 태그는 `ReactDOM`이 `render`할 때 `#root` 안에 만들어진다.

```mermaid
flowchart LR
    A["React.createElement('h1', ...)"] --> B["엘리먼트 객체<br/>(메모리 속 설명서)"]
    B --> C["ReactDOM.createRoot(#root).render()"]
    C --> D["실제 DOM에 &lt;h1&gt; 생성"]
```

### 3. 엘리먼트를 돌려주는 함수 = 컴포넌트

두 번째 파일에서는 같은 엘리먼트를 함수 안에 넣었다. 먼저 용어를 정리했다.

> 1. 엘리먼트 - 요소 노드, 어트리뷰트 노드, 텍스트 노드로 구성된다. `<h1 class='test'>안녕!!</h1>`
> 2. 컴포넌트 - 엘리먼트를 반환하는 개념을 가진 화면의 구성 조각 단위, 엘리먼트들의 집합

```js
// 함수형 컴포넌트
// -> 함수 이름 앞글자 대문자 (암묵적 규칙)
function Helloworld() {
    return React.createElement('h1' , {className: 'hi'} , 'helloworld!!');
}

// render(엘리먼트);
ReactDOM.createRoot(document.getElementById('root'))
.render(React.createElement(Helloworld));
```

`render`에는 엘리먼트를 넘겨야 하니, 컴포넌트도 `createElement`의 첫 번째 인자로 넣어서 엘리먼트로 만들었다. 첫 인자가 `'h1'` 같은 **문자열이면 HTML 태그**, **함수면 컴포넌트**로 처리된다.

이름을 대문자로 시작하는 이유를 주석에 "일반 함수와 구분하기 위한 규칙"이라고 적었는데, 2편에서 JSX를 쓰면 이게 단순한 관례가 아니라 실제로 동작을 가르는 규칙이 된다.

그리고 이 파일에서 문제를 느꼈다.

```js
/*
    요소를 만들때마다 createElement 로
    만들게 되면 굉장히 복잡하고 힘들다.
    JSX 문법
*/
```

`h1` 하나도 인자 세 개다. 자식이 여럿이면 세 번째 인자 자리에 `createElement`를 또 넣어야 하고, 중첩이 깊어질수록 괄호만 남는다. 아래는 `div` 안에 `h1`, `h3`를 넣는 경우다. (**예시 코드**)

```js
// 예시 코드: createElement로 중첩 구조 만들기
React.createElement('div', null,
    React.createElement('h1', null, user.name),
    React.createElement('h3', null, user.phone)
);
```

HTML로 세 줄이면 되는 걸 이렇게 써야 한다.

### 4. JSX: HTML처럼 쓰고 Babel이 바꿔 준다

`02_component/01 JSX/01_jsx-intro.html`에서 JSX를 처음 썼다.

```html
<!--
    JSX (javaScript XML) 자바스크립트 문법을 XML 방식으로 작성할 수 있게
    지원하는 문법 babel 은 jsx 를 js 로 변환해주는 트랜스파일링 툴이라고 보면 된다.
-->
<script crossorigin src="https://unpkg.com/@babel/standalone@8.1.3/babel.min.js"></script>
```

브라우저는 JSX를 모른다. `<h1>`을 JS 코드 한가운데 쓰면 문법 에러다. 그래서 중간에 **Babel**이 JSX를 `React.createElement(...)` 호출로 바꿔 준다. 쓰는 방법은 두 단계였다.

> 1. 바벨 관련 script 를 head 영역에 추가
> 2. script 태그에 type 속성에 text/babel 값 추가

`type="text/babel"`이면 브라우저는 이 스크립트를 직접 실행하지 않고 건너뛴다. 그걸 Babel standalone이 찾아서 변환한 뒤 실행한다.

```mermaid
flowchart LR
    A["&lt;script type='text/babel'&gt;<br/>JSX 코드"] --> B["Babel standalone<br/>(브라우저에서 변환)"]
    B --> C["React.createElement(...)<br/>순수 JS"]
    C --> D["ReactDOM.render → 실제 DOM"]
```

```jsx
function formatName(user) {
    return `${user.lastName} ${user.firstName}` ;
}

const user = {
    firstName : '평훈',
    lastName : '조'
}

//        const element = React.createElement('h1' , {class:'test'} , "안녕!");
// jsx 내에서 중괄호를 활용하여 모든 js 표현식을 사용할 수 있다.
const element = <h1 class='test'>안녕!! {formatName(user)}</h1>
```

주석 처리한 `createElement` 줄과 그 아래 JSX 줄이 같은 일을 한다. 비교하면 이렇다.

| | createElement | JSX |
|---|---|---|
| 형태 | `React.createElement('h1', {class:'test'}, "안녕!")` | `<h1 class='test'>안녕!!</h1>` |
| 자식 중첩 | 세 번째 인자에 `createElement` 재귀 | 태그 안에 태그 |
| JS 값 넣기 | 인자로 그대로 전달 | `{ }` 안에 표현식 |
| 브라우저 직접 실행 | 가능 | 불가 (Babel 변환 필요) |

`{formatName(user)}`처럼 중괄호 안에는 **표현식**이면 뭐든 들어간다. 함수 호출, 객체 프로퍼티, 템플릿 리터럴, 삼항 연산자 모두 된다. 반대로 `if`문이나 `for`문 같은 **문(statement)**은 값이 아니라서 들어갈 수 없다.

한 가지 짚고 갈 것이 있다. 이 파일에서는 JSX에 `class='test'`를 썼는데, React 공식 문서는 JSX 속성에 `className`을 쓰도록 안내한다([React - Common components](https://react.dev/reference/react-dom/components/common)). 개발 모드에서는 콘솔에 `Invalid DOM property 'class'. Did you mean 'className'?` 경고가 뜬다. 3번의 `createElement` 실습에서는 `className`을 썼으니, JSX에서도 맞춰 쓰는 게 맞다.

<!-- TODO: 실습 때 콘솔에서 class 경고를 직접 봤는지? 봤다면 한 줄 추가 -->

### 5. 최상위 요소는 하나: Fragment

`02_fragment.html`은 JSX 규칙을 시행착오 순서대로 남겨 둔 파일이다. 이름과 전화번호를 `h1`, `h3`로 나란히 띄우려 했다.

**첫 시도 — 문법 에러**

```jsx
// 1. 최상위 엘리먼트가 두 개 이상 (== 같은 레벨) 이면 문법 에러
const element = (
    <h1>{user.name}</h1>
    <h3>{user.phone}</h3>
);
```

4번의 변환 규칙을 떠올리면 이유가 보인다. JSX 한 덩어리는 `createElement` 호출 **하나**로 바뀐다. `h1`과 `h3`가 나란히 있으면 `createElement(...) createElement(...)`처럼 값 두 개가 연산자 없이 붙어 있는 꼴이 되고, JS 문법상 말이 안 된다. 함수가 값을 두 개 `return`할 수 없는 것과 같다.

**두 번째 시도 — div로 감싸기**

```jsx
// 2. 최상위 엘리먼트 내부에 넣어서 하나의 돔 트리를 생성
const element = (
    <div>
    <h1>{user.name}</h1>
    <h3>{user.phone}</h3>
    </div>
);
```

에러는 사라졌다. 하지만 주석에 남긴 대로,

> 2번의 경우 div 를 최상위 요소로 하게 되면 불필요하게 div 라는 영역이 생기게 된다.

감싸기 위해서만 존재하는 `div`가 실제 DOM에 남는다. CSS 레이아웃(flex, grid)에서 부모-자식 관계가 하나 더 끼어들어 스타일이 어긋날 수 있다.

**최종 — Fragment `<></>`**

```jsx
// 3. <></> (React.Fragment)
const element = (
    <>
    <h1>{user.name}</h1>
    <h3>{user.phone}</h3>
    </>
);
```

`<></>`는 `React.Fragment`의 축약 문법이다. JSX 문법상으로는 하나로 묶어 주지만 **실제 DOM에는 아무것도 만들지 않는다**([React - Fragment](https://react.dev/reference/react/Fragment)).

| 방식 | JSX 문법 | 실제 DOM 결과 |
|------|----------|---------------|
| 나란히 쓰기 | 에러 | - |
| `<div>`로 감싸기 | 통과 | `div > h1 + h3` (div가 남음) |
| `<></>` Fragment | 통과 | `h1 + h3` (감싼 흔적 없음) |

## 결과 (Result)

| 비교 | createElement | JSX |
|------|---------------|-----|
| `h1` 하나 | `React.createElement('h1' , {className: 'hi'} , 'helloworld!!')` | `<h1 className="hi">helloworld!!</h1>` |
| 자식 2개 묶기 | `createElement` 3번 호출 | 태그 4줄 (`<>`, `h1`, `h3`, `</>`) |
| 준비물 | `react`, `react-dom` 스크립트 2개 | + `@babel/standalone` 1개, `type="text/babel"` |

- `createElement`가 React의 실제 API이고, JSX는 그걸 HTML처럼 쓰게 해 주는 문법일 뿐이라는 걸 주석 처리한 코드와 나란히 놓고 확인했다.
- JSX 최상위 요소가 하나여야 하는 이유를 "결국 함수 호출 하나로 바뀌기 때문"으로 이해했다. 규칙을 외우는 것보다 변환 결과를 떠올리는 쪽이 오래 남는다.
- 불필요한 `div` 대신 Fragment를 쓰면 DOM 구조를 깔끔하게 유지할 수 있다.

남은 한계도 있다. Babel standalone은 페이지를 열 때마다 **브라우저에서** JSX를 변환한다. 그래서 학습용으로만 쓰고 실제 서비스에는 쓰지 않는다([Babel - @babel/standalone](https://babeljs.io/docs/babel-standalone)). 3편에서는 이걸 Vite 프로젝트로 옮긴다.

<!-- TODO: JSX로 바꾸고 나서 체감한 점이나, 처음 JSX 볼 때 헷갈렸던 부분이 있으면 한두 줄 -->

## 더 학습하면 좋은 개념

- **새 JSX 변환 (automatic runtime)** — React 17부터 JSX가 `React.createElement` 대신 `react/jsx-runtime`의 `jsx()` 함수로 변환된다. 파일마다 `import React`를 안 써도 되는 이유다.
- **재조정 (Reconciliation)** — 가상 DOM의 진짜 목적. 이전 엘리먼트 트리와 새 트리를 비교해 바뀐 부분만 실제 DOM에 반영하는 과정이다.
- **JSX의 key와 리스트 렌더링** — 배열을 `map`으로 엘리먼트 여러 개로 바꿀 때 필요하다. 11_JavaScript에서 다룬 `map`이 그대로 이어진다.
- **표현식(expression)과 문(statement)의 차이** — JSX 중괄호 안에 `if` 대신 삼항 연산자나 `&&`를 쓰는 이유가 여기 있다.

## 참고 자료

- [React 공식 문서 - createElement](https://react.dev/reference/react/createElement)
- [React 공식 문서 - JSX로 마크업 작성하기](https://ko.react.dev/learn/writing-markup-with-jsx)
- [React 공식 문서 - 중괄호가 있는 JSX 안에서 자바스크립트 사용하기](https://ko.react.dev/learn/javascript-in-jsx-with-curly-braces)
- [React 공식 문서 - Fragment](https://react.dev/reference/react/Fragment)
- [React 공식 문서 - createRoot](https://react.dev/reference/react-dom/client/createRoot)
- [React 공식 문서 - Common components (className)](https://react.dev/reference/react-dom/components/common)
- [React 19 업그레이드 가이드 - UMD builds removed](https://react.dev/blog/2024/04/25/react-19-upgrade-guide#umd-builds-removed)
- [Babel 공식 문서 - @babel/standalone](https://babeljs.io/docs/babel-standalone)
