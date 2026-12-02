---
title: "Route 설정 코드가 사라졌다: Next.js App Router의 폴더 기반 라우팅, 동적 라우트, searchParams"
category: Learned
description: "13_Next 실습 3편. React 수업에서 App.jsx에 Route를 직접 등록하던 라우팅을 Next.js App Router의 폴더 구조로 옮겼다. 중첩 레이아웃, [id] 동적 라우트와 notFound, searchParams와 next/form 검색까지 TypeScript로 작성했다."
date: 2026-12-01
---

## 들어가며 (Situation)

13_Next 강의의 두 번째 폴더 `02_Next`다. TS 문법(1~2편)을 끝내고 드디어 Next.js 프로젝트를 만들었다.

| 편 | 다룬 것 |
|----|---------|
| 1편 | TS 정적 타입, any와 unknown |
| 2편 | 타입 별칭, 유니온·인터섹션, 제네릭 |
| **3편 (이 글)** | `test-app/my-app` (프로젝트 생성), `next-app-skeleton`의 `app/layout.tsx`, `app/(01_routing)/routing/` 전체 |

수업은 두 단계였다. 먼저 `create-next-app`으로 빈 프로젝트(`test-app/my-app`)를 만들어 구조를 봤고, 그 다음 강의용 스켈레톤 프로젝트(`next-app-skeleton`)에서 챕터별 `TODO`를 채워 나갔다. 스켈레톤의 첫 페이지 주석이 Next.js를 이렇게 소개한다.

> React : 화면(UI)을 컴포넌트로 만드는 "라이브러리" 이다. 라우팅(react-router-dom), 데이터 요청(useEffect + fetch) 등은 직접 골라서 조합해야 했다.
> Next.js : React 로 웹 서비스를 만들 때 필요한 기능을 모두 갖춘 "프레임워크" 이다.

이번 글은 그 첫 번째 기능, **파일 기반 라우팅** 챕터다.

## 문제 상황 (Task)

12_React 3편에서 라우팅을 이렇게 만들었다.

```jsx
// 12_React component-app/src/App.jsx
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Layout/>}>
      <Route index element = {<Main/>}/>
      <Route path = "vite/intro" element = {<Hello/>}/>
      <Route path = "vite/module" element = {<UserInfo/>}/>
    </Route>
  </Routes>
</BrowserRouter>
```

페이지를 하나 추가할 때마다 세 군데를 손대야 했다. 컴포넌트 파일을 만들고, `App.jsx`에 `Route`를 등록하고, `Navbar`에 `NavLink`를 추가한다. 페이지가 수십 개가 되면 `App.jsx`의 `Route` 목록이 그만큼 길어지고, 파일 위치와 URL이 따로 놀게 된다.

그리고 React 수업에서는 다루지 않은 경우가 남아 있었다.

- `/posts/1`, `/posts/2`처럼 **주소의 일부가 값**인 페이지
- `/search?keyword=Next`처럼 **쿼리 스트링**으로 검색 조건을 받는 페이지
- 없는 게시글 번호로 들어왔을 때의 **404 처리**

## 해결 과정 (Action)

### 1. create-next-app으로 본 프로젝트 구조

`test-app/my-app`은 `create-next-app` 기본 템플릿 그대로다. `package.json`을 보면 Next 16에 React 19 조합이다.

```json
"dependencies": {
  "next": "16.4.6",
  "react": "19.3.0",
  "react-dom": "19.3.0"
}
```

<!-- TODO: 프로젝트 생성 명령어와 선택한 옵션 (npx create-next-app@latest my-app, TypeScript / ESLint / Tailwind / src 폴더 / App Router 여부) -->

Vite React 프로젝트와 가장 달랐던 건 **`index.html`과 `main.jsx`가 없다**는 점이다. 스켈레톤의 `app/layout.tsx` 주석에 대응 관계를 정리해 두었다.

| React (Vite) | Next.js (App Router) |
|--------------|----------------------|
| `index.html`의 `<div id="root">` | `app/layout.tsx`가 `<html>`, `<body>`를 직접 작성 |
| `main.jsx`의 `createRoot().render()` | Next.js가 알아서 처리 |
| `App.jsx`의 `BrowserRouter`, `Routes`, `Route` | **폴더 구조가 곧 라우팅** |
| `Layout.jsx`의 `<Outlet/>` | `layout.tsx`의 `{children}` |
| `<Route path="*">` 404 | `app/not-found.tsx` |
| `<Link to="/about">` | `<Link href="/about">` (`next/link`) |

스켈레톤의 루트 레이아웃이다.

```tsx
import type { Metadata } from 'next';
import type { ReactNode } from 'react';
import Navbar from './_components/Navbar';
import './globals.css';

export const metadata: Metadata = {
    title: 'Next.js 챕터',
    description: 'TypeScript + Next.js 수업 예제',
};

// children 의 타입 : 화면에 그릴 수 있는 모든 것(JSX, 문자열, 숫자, null 등) = ReactNode
export default function RootLayout({ children }: { children: ReactNode }) {
    return (
        <html lang="ko">
            <body>
                <div className="layout">
                    <Navbar />
                    <main className="content">{children}</main>
                </div>
            </body>
        </html>
    );
}
```

12_React의 `Layout.jsx`와 모양이 거의 같다. `<Outlet/>` 자리가 `{children}`으로 바뀌었을 뿐이다. 여기서 2편까지 배운 TS가 바로 쓰였다. props 객체에 `{ children: ReactNode }`로 **객체 타입**을 붙였고, `metadata`에는 Next가 제공하는 `Metadata` 타입을 붙였다.

`create-next-app` 템플릿의 레이아웃은 같은 자리에 `LayoutProps<"/">`를 썼다.

```tsx
// test-app/my-app/app/layout.tsx (템플릿)
export default function RootLayout({ children }: LayoutProps<"/">) {
```

`LayoutProps`, `PageProps`는 Next.js가 폴더 구조를 읽어서 `next dev`/`next build` 때 자동으로 만들어 주는 전역 타입이라 import 없이 쓴다([Next.js - Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)). 2편의 제네릭 `<T>` 자리에 **경로 문자열**이 들어가는 형태다. 스켈레톤은 직접 타입을 쓰는 쪽을 택했다.

### 2. 폴더 = URL: about 페이지 추가

라우팅 챕터의 `TODO 1`은 `/routing/about` 페이지를 만드는 것이었다. `App.jsx` 같은 등록 파일은 없다. 폴더를 만들고 `page.tsx`를 넣으면 끝이다.

```tsx
// app/(01_routing)/routing/about/page.tsx
/*
    중첩 라우트
    - Next 는 폴더 기반의 라우팅 시스템이다.
    - /     routing / about => /routing/about

    /about 폴더는 routing 의 자식이자, app의 자식이기 때문에
    각각의 layout.tsx 파일이 적용되어 있는 것도 확인할 수 있다.
*/

export default function AboutPage() {
    return (
        <>
            <h2>About 페이지!</h2>
            <p>해당 페이지는 app/routing/about.page.tsx 파일이다!</p>
        </>
    )
}
```

실습 코드 안내 문구의 경로는 정확히는 `app/(01_routing)/routing/about/page.tsx`다. 괄호로 감싼 `(01_routing)`은 **라우트 그룹**이라 URL에 포함되지 않는다. 스켈레톤은 챕터 순서대로 폴더를 정렬하려고 이걸 썼다.

폴더 이름의 기호별 역할을 정리했다.

| 폴더 형태 | 이름 | URL 영향 | 실습 예 |
|-----------|------|----------|---------|
| `routing` | 일반 폴더 | 경로가 됨 | `/routing` |
| `(01_routing)` | 라우트 그룹 | **포함 안 됨** (정리용) | `app/(01_routing)/routing` → `/routing` |
| `_components` | 프라이빗 폴더 | **라우팅 제외** | `app/_components/Navbar.tsx` |
| `[id]` | 동적 라우트 | 아무 값이나 매칭 | `/routing/posts/1`, `/routing/posts/abc` |

그리고 폴더가 있어도 `page.tsx`가 없으면 그 주소로는 접속할 수 없다. 그래서 컴포넌트 파일을 페이지 옆에 같이 둬도 안전하다([Next.js - Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)).

주석에 적은 대로, about 페이지에는 레이아웃이 **두 겹** 적용된다.

```mermaid
flowchart TD
    A["app/layout.tsx<br/>Navbar + main{children}"] --> B["app/(01_routing)/routing/layout.tsx<br/>'01. 라우팅 시스템' 제목 + 탭 + {children}"]
    B --> C["routing/page.tsx<br/>/routing"]
    B --> D["routing/about/page.tsx<br/>/routing/about"]
    B --> E["routing/posts/page.tsx<br/>/routing/posts"]
    E -.-> F["routing/posts/[id]/page.tsx<br/>/routing/posts/1"]
    B --> G["routing/search/page.tsx<br/>/routing/search"]
```

12_React에서는 `<Route path="/" element={<Layout/>}>` 안에 자식 `Route`를 넣어서 중첩을 표현했는데, Next.js는 **폴더 안에 `layout.tsx`를 두는 것만으로** 같은 효과가 난다. 페이지를 이동해도 레이아웃은 다시 렌더링되지 않고 `{children}`만 바뀐다.

<!-- TODO: routing/layout.tsx 의 TODO 4 (탭 메뉴 Link)는 아직 비어 있는데, 수업에서 작성했는지? 작성했다면 코드를 받아 이 절에 추가 -->

### 3. 게시글 목록: map + Link

`/routing/posts`에서는 `lib/posts.ts`의 더미 데이터를 목록으로 뿌렸다. 데이터 파일은 `app` 밖의 `lib` 폴더에 있어서 라우팅과 무관하다.

```ts
// lib/posts.ts
export type Post = {
    id: number;
    title: string;
    content: string;
    author: string;
};

export const posts: Post[] = [ /* 5개 */ ];

export function getPost(id: number): Post | undefined {
    return posts.find((post) => post.id === id);
}
```

2편의 **타입 별칭**(`type Post`)과 **유니온**(`Post | undefined`)이 그대로 나온다. `find`는 못 찾으면 `undefined`를 돌려주니, 반환 타입에 그 가능성까지 적혀 있다.

```tsx
// app/(01_routing)/routing/posts/page.tsx
import Link from 'next/link';
import { posts } from '@/lib/posts';

export default function PostListPage() {
    return (
        <>
            <h2>게시글 목록</h2>
            <ul>
                {/* TODO 1: posts.map 으로 게시글 제목을 출력하고, Link 로 /routing/posts/{id} 에 연결하자. */}
                {posts.map( post => (
                    <li key={post.id}>
                        <Link href={`/routing/posts/${post.id}`}>
                            {post.id}번. {post.title} , {post.author}
                        </Link>
                    </li>
                ) )}
            </ul>
        </>
    );
}
```

`'@/lib/posts'`의 `@`는 `tsconfig.json`의 `paths` 설정(`"@/*": ["./*"]`)으로 프로젝트 최상위를 가리킨다. `../../../lib/posts`처럼 상대 경로를 세지 않아도 된다.

`posts`가 `Post[]` 타입이라 `map` 안의 `post`는 자동으로 `Post`다. `post.tilte`처럼 오타를 내면 바로 에러가 난다. 11_JavaScript 때 `map`을 쓸 때는 없던 안전장치다.

### 4. 동적 라우트 [id]: params는 Promise다

제목을 클릭하면 `/routing/posts/1`로 간다. 이 페이지는 `posts/[id]/page.tsx` **하나**가 모든 번호를 처리한다.

| | react-router-dom | Next.js |
|---|---|---|
| 경로 정의 | `<Route path="posts/:id"/>` | `posts/[id]` 폴더 |
| 값 꺼내기 | `const { id } = useParams();` | `const { id } = await params;` |

TODO 순서대로 채운 코드다.

```tsx
import Link from 'next/link';
import { notFound } from 'next/navigation';
import { getPost } from '@/lib/posts';

// TODO 1: params 의 타입을 지정하자. [id] 폴더이므로 { id: string } 을 담은 Promise 이다.
type Props = {
    params : Promise < {id : string} >
}

export default async function PostDetailPage({params} : Props) {

    // 구조분해 할당으로 params 내부에 id 값을 변수이자 값으로 사용
    const {id} = await params;

    // url 로 타고 오는 값은 사용자가 조작이 가능하다. ex) posts/asdsadadsad
    // 따라서 우리가 가지고 있지 않는 데이터를 요청 시에 404 페이지를 라우팅하는 설정이 중요!

    // 현재 id 는 url 에서 꺼낸 값이기 때문에 string
    // 따라서 정수 자료형으로 변환
    const post = getPost(Number(id));
    // 일치하는 게시글이 없으면
    if(!post) notFound();

    return (
        <>
            <h2>{post.title}</h2>
            <p>작성자 : {post.author}</p>
            <p className="box">{post.content}</p>
            <Link href="/routing/posts">목록으로</Link>
        </>
    );
}
```

여기서 TS 1~2편 내용이 한꺼번에 쓰였다.

**`Promise<{ id: string }>` — 제네릭.** Next.js 15부터 `params`는 객체가 아니라 Promise다([Next.js - Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)). 그래서 컴포넌트를 `async`로 만들고 `await`로 꺼낸다. `Promise<T>`의 `T` 자리에 "다 기다리면 나오는 값"의 타입을 넣었다. 11_JavaScript의 async/await가 컴포넌트 선언에서 바로 쓰인다.

**`id: string` — URL에서 온 값은 항상 문자열.** `/routing/posts/1`이어도 `id`는 `'1'`이다. `getPost`는 `number`를 받으니 `getPost(id)`라고 쓰면 1편에서 본 `Argument of type 'string' is not assignable to parameter of type 'number'` 에러가 난다. 그래서 `Number(id)`로 바꿨다. 덕분에 JS였다면 `post.id === '1'` 비교가 항상 `false`가 됐을 버그를 컴파일 단계에서 막았다.

**`if (!post) notFound()` — never와 타입 좁히기.** `getPost`의 반환 타입은 `Post | undefined`다. 그런데 `notFound()` 다음 줄부터 `post.title`을 검사 없이 쓸 수 있다. `notFound()`의 반환 타입이 `never`, 즉 "절대 정상적으로 돌아오지 않는다"이기 때문이다. TS는 그 아래 코드에 도달했다면 `post`가 `undefined`가 아니라고 판단해 `Post`로 좁힌다. 2편 `printUserName`의 `if (user === null) return;`과 같은 원리다.

사용자가 주소를 조작했을 때의 흐름이다.

```mermaid
flowchart TD
    A["/routing/posts/:id 접속"] --> B["const { id } = await params<br/>id : string"]
    B --> C["getPost(Number(id))"]
    C --> D{"post 있음?"}
    D -->|"'3' → 3 → 게시글 3"| E["post : Post<br/>제목·작성자·내용 출력"]
    D -->|"'100' → 100 → undefined"| F["notFound()"]
    D -->|"'abc' → NaN → undefined"| F
    F --> G["app/not-found.tsx<br/>404 NOT FOUND"]
```

`/routing/posts/abc`는 `Number('abc')`가 `NaN`이 되고, `NaN`은 어떤 `id`와도 같지 않으니 역시 404로 간다. 주석에 적은 "URL로 오는 값은 사용자가 조작할 수 있다"는 점을 별도 검증 코드 없이 처리한 셈이다.

### 5. searchParams와 next/form: URL이 곧 상태

마지막은 검색 페이지다. 동적 라우트가 `/posts/1`의 경로 값이었다면, 이번에는 `?keyword=Next`처럼 `?` 뒤의 값이다.

```tsx
import Form from 'next/form';
import Link from 'next/link';
import { posts } from '@/lib/posts';

type Props = {
    // ?keyword= 가 없을 수도 있으므로 선택적 속성
    searchParams: Promise<{ keyword?: string }>;
};

export default async function SearchPage({ searchParams }: Props) {
    // TODO 1: searchParams 에서 keyword 를 꺼내자. 없으면 빈 문자열을 기본값으로 사용한다.
    const {keyword = ''} = await searchParams;

    // TODO 2: 제목에 keyword 가 포함된 게시글만 걸러내자.
    // includes(전달인자.) 해당 값이 전달인자를 포함하는 지를 확인한다.
    const result = posts.filter(post => post.title.includes(keyword));

    return (
        <>
            <h2>게시글 검색</h2>

            <Form action="/routing/search">
                {/* 
                    input 태그의 name 속성은 입력한 값의 key 값을 지정한다. 
                    /routing/search?keyword=사용자입력값
                    */}
                <input name="keyword" defaultValue={keyword} placeholder="제목 검색" />
                <button type="submit">검색</button>
            </Form>

            <p>
                검색어 : <b>{keyword || '(전체)'}</b> / 결과 {result.length}건
            </p>
            {/* ... result.map 으로 Link 출력 */}
        </>
    );
}
```

`keyword?: string`은 1편의 **선택 속성**이다. 주소에 `?keyword=`가 없으면 `undefined`이므로, 구조 분해 할당의 기본값 `= ''`로 빈 문자열을 넣었다. 그러면 `'Next.js 시작하기'.includes('')`는 `true`라서 검색어가 없을 때 **전체 목록**이 나온다. 별도 분기 없이 "(전체)" 동작이 된 이유다.

`next/form`의 `Form`은 GET 방식 폼을 제출하면 입력값을 쿼리 스트링으로 붙여 이동하는데, `Link`처럼 **새로고침 없이** 이동한다([Next.js - Form](https://nextjs.org/docs/app/api-reference/components/form)). 검색어를 `useState`로 관리하지 않았는데도 검색이 된다.

| | React 방식 (예시) | 이번 실습 |
|---|---|---|
| 검색어 저장 위치 | `useState` | URL (`?keyword=`) |
| 입력값 반영 | `onChange`로 state 갱신 | 제출하면 URL 변경 → 페이지가 `searchParams`로 다시 읽음 |
| 결과 공유 | 주소만으로는 불가 | 주소 복사하면 같은 결과 |
| 새로고침 시 | 검색어 초기화 | 유지 |

`input`에 `value`가 아니라 `defaultValue={keyword}`를 쓴 것도 같은 이유다. 입력창을 state로 제어하지 않고, 이동 후 현재 검색어를 초기값으로만 채워 둔다.

한 가지 짚어 둔다. 실습에서는 `keyword?: string`으로 타입을 좁혀 썼지만, Next.js 문서의 `searchParams` 타입은 `{ [key: string]: string | string[] | undefined }`다. `?keyword=a&keyword=b`처럼 같은 이름이 두 번 오면 **배열**이 들어온다. 이 경우 `includes`는 배열을 문자열 `'a,b'`로 바꿔서 검색하니 에러는 안 나지만 의도와 다르게 동작한다. 2편의 유니온으로 `string | string[]`까지 받아 처리하는 게 정확하다([Next.js - page.js searchParams](https://nextjs.org/docs/app/api-reference/file-conventions/page#searchparams-optional)).

## 결과 (Result)

| 비교 | 12_React (react-router-dom) | 13_Next (App Router) |
|------|------------------------------|----------------------|
| 라우터 설정 코드 | `App.jsx`에 `BrowserRouter` + `Routes` + `Route` | 없음 (0줄) |
| 페이지 추가 | 컴포넌트 파일 + `Route` 등록 | 폴더 + `page.tsx` 1개 |
| 중첩 레이아웃 | 부모 `Route` + `<Outlet/>` | 폴더에 `layout.tsx` + `{children}` |
| 동적 경로 | `path="posts/:id"` + `useParams()` | `[id]` 폴더 + `await params` |
| 404 | `<Route path="*">` | `not-found.tsx` + `notFound()` |
| 검색 조건 | (다루지 않음) | `searchParams` + `next/form` |

- 이번 챕터에서 만든 페이지 5개(`/routing`, `/routing/about`, `/routing/posts`, `/routing/posts/[id]`, `/routing/search`)는 어디에도 등록하지 않았다. 폴더 구조만 보면 URL을 알 수 있다.
- 게시글 상세 페이지 하나로 5개 게시글을 처리하고, 없는 번호(`100`)와 숫자가 아닌 값(`abc`)은 `notFound()` 한 줄로 404 처리했다.
- TS 1~2편의 `string → number` 변환, `Post | undefined` 유니온, `Promise<T>` 제네릭, 선택 속성이 전부 실제 라우팅 코드에서 쓰였다. 따로 배운 문법이 왜 필요한지 여기서 연결됐다.

<!-- TODO: npm run dev로 띄워서 /routing/posts/100, /routing/abc 404 화면이나 a 태그 vs Link 새로고침 차이(TODO 2)를 직접 확인했는지? 확인했다면 한 줄 추가 -->

## 더 학습하면 좋은 개념

- **서버 컴포넌트 (React Server Components)** — 이번 글의 `page.tsx`들은 `async` 함수인데 `useEffect` 없이 `await`를 썼다. App Router의 컴포넌트가 기본적으로 **서버에서 실행**되기 때문이다. 스켈레톤 02 챕터의 주제다.
- **`generateStaticParams`** — `[id]` 같은 동적 라우트를 빌드 시점에 미리 HTML로 만들어 두는 방법. 게시글처럼 개수가 정해진 페이지에 쓴다.
- **Link의 prefetch** — 배포 환경에서 `Link`는 화면에 보이는 링크의 페이지를 미리 불러온다. 스켈레톤이 없는 주소 링크에 `prefetch={false}`를 붙인 이유다.
- **typed routes와 `PageProps` / `LayoutProps`** — 경로 문자열로 `params` 타입을 자동 추론하는 Next.js의 타입 도우미. 직접 `Promise<{ id: string }>`를 쓰지 않아도 된다.
- **`URLSearchParams`** — `searchParams`의 바탕이 되는 웹 표준 API. 같은 키가 여러 번 오는 경우(`getAll`)를 이해하면 `string | string[]` 타입이 왜 그런지 보인다.

## 참고 자료

- [Next.js 공식 문서 - Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Next.js 공식 문서 - Project Structure (Route groups, Private folders)](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js 공식 문서 - Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Next.js 공식 문서 - page.js (params, searchParams)](https://nextjs.org/docs/app/api-reference/file-conventions/page)
- [Next.js 공식 문서 - notFound](https://nextjs.org/docs/app/api-reference/functions/not-found)
- [Next.js 공식 문서 - Link](https://nextjs.org/docs/app/api-reference/components/link)
- [Next.js 공식 문서 - Form](https://nextjs.org/docs/app/api-reference/components/form)
- [MDN - URLSearchParams](https://developer.mozilla.org/ko/docs/Web/API/URLSearchParams)
