---
title: "콜백 지옥에서 async/await까지: 포인트 적립과 fetch로 비교한 비동기 순서 맞추기"
category: Learned
description: "11_JavaScript 03_Async 실습 6편. 1초마다 10P씩 쌓는 포인트 적립을 콜백 지옥, Promise 체이닝, async/await 세 방식으로 같은 결과가 나오게 바꿔보고, fetch로 외부 API를 불러 Response 객체를 JS 객체로 바꿨다."
date: 2026-11-20
---

## 들어가며 (Situation)

11_JavaScript 강의 마지막 편이다. 5편에서 `setTimeout`으로 비동기가 무엇인지 봤고, 이번에는 비동기 작업 **여러 개의 순서를 맞추는** 방법을 실습했다.

| 편 | 다룬 것 |
|----|---------|
| 1~4편 | JS 문법, DOM, 이벤트 |
| 5편 | 타이머, 동기/비동기, 이벤트 루프 |
| **6편 (이 글)** | `03_promise-async-await.html`, `04_fetch.html` |

`03_promise-async-await.html`은 버튼 세 개(콜백 지옥 / Promise / async/await)로 같은 요구사항을 세 방식으로 실행하는 구조다. 3편에서 배운 `addEventListener`로 각 버튼에 함수를 연결했다.

## 문제 상황 (Task)

요구사항은 화면 상단에 적어두었다.

> 주문할 때마다 1초 뒤에 포인트가 10P씩 적립된다. (적립 한도는 50P)

0 → 10 → 20 → 30 → 40 → 50. 다음 적립은 **이전 적립 결과**를 받아야 시작할 수 있다. 그런데 5편에서 봤듯 `setTimeout`은 결과를 기다려주지 않고 바로 다음 줄로 넘어간다. 그래서 `return`으로 결과를 받을 수 없다.

> 비동기 함수이더라도 호출의 순서가 중요하다.

순서가 중요한 비동기 작업을 어떻게 이어 붙이느냐가 과제다.

## 해결 과정 (Action)

### 1. 콜백 지옥

첫 번째 방법은 "끝나면 이걸 불러줘"라고 함수를 같이 넘기는 것이다.

```js
// 해당 함수는 현재 포인트와 함수를 전달 받아
// 누적 적립할 수 있는 함수
function pointCallback(point , func) {
    setTimeout( () => {
        const result = point + 10;

        if(func) {
            func(result);
        }
    } , 1000 );
}
```

결과를 `return`하는 대신 1초 뒤에 `func(result)`로 넘긴다. 다음 적립은 그 `func` 안에서 시작해야 하므로 호출이 안쪽으로 계속 들어간다.

```js
function runCallback() {
    pointCallback(0 , point => {
        console.log(`${point}P`); // 10P
        pointCallback(point, point => {
            console.log(`${point}P`); // 20P
            pointCallback(point , point => {
                console.log(`${point}P`); // 30P
                pointCallback(point , point => {
                    console.log(`${point}P`); // 40P
                    pointCallback(point , point => {
                        console.log(`${point}P`); // 50P
                    })
                });
            });
        });
    });
}
```

동작은 한다. 1초마다 10P, 20P ... 50P가 찍힌다. 하지만 들여쓰기가 다섯 단계까지 들어갔다. 이걸 **콜백 지옥**이라고 부르고, 주석에 "작성하면 안 되는 코드 중 하나의 예시"라고 적었다.

문제는 모양만이 아니다. `pointCallback`에는 실패를 알릴 방법이 없다. 50P 한도를 넘었을 때 에러를 처리하려면 콜백마다 에러 인자를 하나 더 받고, 다섯 단계 모두에서 따로 검사해야 한다.

### 2. Promise로 바꾸기

> Promise 란? 비동기 처리 함수 실행 시 성공/실패에 대한 처리를 용이하게 resolve / reject 를 제공한다.

`setTimeout`을 `Promise`로 감쌌다. 이번에는 한도 초과도 넣었다.

```js
function earnPoint(point) {
    const promise = new Promise((resolve , reject) => {
        setTimeout( () => {
            const result = point + 10;

            if(result > 50) {
                return reject(new Error("적립 한도 초과"));
            }

            // 성공 시 사용하는 resolve
            return resolve(result)
        } , 1000 );
    });

    return promise;
}
```

`pointCallback`과 가장 큰 차이는 함수가 **즉시 무언가를 `return`한다**는 것이다. 결과값은 아직 없지만, "1초 뒤에 결과(또는 실패)가 담길 상자"인 Promise 객체를 바로 돌려준다. 다음 작업은 `.then()`으로 이어 붙인다.

```js
function runPromise() {
    earnPoint(0)    // 프로미스 객체가 리턴
        .then(point => {
            console.log(`${point}P`);
            return earnPoint(point);
        })
        .then(point => {
            console.log(`${point}P`);
            return earnPoint(point);
        })
        // ... 같은 then이 총 5번
        .then(point => {
            console.log(`${point}P`);
            return earnPoint(point);
        })
        .catch(e => console.log(e, '발생~!!!!'))
        .finally(() => console.log("포인트 적립 종료"));
};
```

`.then` 안에서 Promise를 `return`하면, 다음 `.then`은 그 Promise가 끝날 때까지 기다린다. 덕분에 중첩 없이 **아래로 평평하게** 이어진다.

실제로 버튼을 누르면 어디까지 가는지 따라가봤다.

| 단계 | 받은 `point` | 출력 | 다음 호출 | 결과 |
|------|-------------|------|-----------|------|
| `earnPoint(0)` | | | | resolve(10) |
| then 1 | 10 | `10P` | `earnPoint(10)` | resolve(20) |
| then 2 | 20 | `20P` | `earnPoint(20)` | resolve(30) |
| then 3 | 30 | `30P` | `earnPoint(30)` | resolve(40) |
| then 4 | 40 | `40P` | `earnPoint(40)` | resolve(50) |
| then 5 | 50 | `50P` | `earnPoint(50)` | **reject** (60 > 50) |
| catch | | `Error: 적립 한도 초과 발생~!!!!` | | |
| finally | | `포인트 적립 종료` | | |

마지막 `then`이 부른 `earnPoint(50)`이 60을 만들어 한도를 넘으니 `reject`되고, 바로 `.catch`로 떨어진다. 콜백 버전에선 없던 **에러 처리가 체인 끝 한 곳**에서 끝난다. `.finally`는 성공이든 실패든 마지막에 한 번 실행된다.

```mermaid
flowchart LR
    A["earnPoint(0)"] -->|resolve 10| B[then 1]
    B -->|resolve 20| C[then 2]
    C -->|resolve 30| D[then 3]
    D -->|resolve 40| E[then 4]
    E -->|resolve 50| F[then 5]
    F -->|"reject: 60 > 50"| G[catch]
    G --> H[finally]
```

### 3. async/await로 바꾸기

> await 란? async 함수의 결과인 promise에 담긴 결과를 반환하게 된다. == then() 을 대신하는 방법

```js
// async 키워드는 await 를 사용하기 위해서
// await 를 사용하는 함수 앞에 붙이게 된다.
async function runAsync() {
    try {
        let point = await earnPoint(0);
        console.log(`${point}P`);
        point = await earnPoint(point);
        console.log(`${point}P`);
        point = await earnPoint(point);
        console.log(`${point}P`);
        point = await earnPoint(point);
        console.log(`${point}P`);
        point = await earnPoint(point);
        console.log(`${point}P`);
        point = await earnPoint(point);   // 60 → reject
        console.log(`${point}P`);
        point = await earnPoint(point);
        console.log(`${point}P`);
        point = await earnPoint(point);
    } catch(e) {
        console.log(e , '발생!!!!')
    }
}
```

`earnPoint`는 그대로 두고 **부르는 쪽만** 바꿨다. `await`가 Promise가 끝날 때까지 기다렸다가 `resolve`된 값을 꺼내준다. 그래서 `let point = await earnPoint(0)`처럼 일반 함수의 `return`값을 받는 것과 똑같이 쓸 수 있다.

`await earnPoint(point)`를 Promise 버전보다 많은 8번 썼는데, 결과는 같다. 10P~50P까지 찍히고 여섯 번째 `await`에서 `reject`되면, 그 아래 줄은 실행되지 않고 바로 `catch`로 넘어간다.

> async / await 방식은 메서드 체이닝 방식이 아니기 때문에 예외처리를 위해서는 try-catch 구문으로 감싸야한다.

Java에서 쓰던 `try-catch`가 그대로 돌아왔다.

실습 주석에는 async/await를 "비동기 처리를 동기 방식으로 동작하게 만드는 문법"이라고 적었다. 정확히는 **동기처럼 보이게 쓰는** 문법이다. `await`에서 기다리는 동안에도 5편의 `sleep`처럼 콜 스택을 막지 않는다. `runAsync` 함수만 거기서 멈추고, 그 사이 브라우저는 다른 클릭이나 화면 갱신을 처리한다.

세 방식을 비교하면 이렇다.

| 항목 | 콜백 | Promise | async/await |
|------|------|---------|-------------|
| 최대 들여쓰기 | 5단계 | 1단계 (체인) | 1단계 (try 블록) |
| 결과 받는 법 | 콜백 인자 | `.then(point => ...)` | `let point = await ...` |
| 에러 처리 | 없음 (단계마다 직접 구현 필요) | `.catch()` 한 곳 | `try-catch` 한 곳 |
| 한도 초과 처리 | 실습에 없음 | 있음 | 있음 |
| `earnPoint` 수정 필요 | (함수 자체가 다름) | Promise 반환 함수 | Promise 버전 **그대로 재사용** |

### 4. fetch: 진짜 비동기 작업

> 가장 대표적인 비동기 처리는 외부 서버의 API 호출하는 것이다. fetch / ajax / axios

`earnPoint`는 `setTimeout`으로 흉내 낸 비동기였다. `04_fetch.html`에서는 진짜 서버를 불렀다. 테스트용 가짜 API인 JSONPlaceholder에서 게시글 5개를 리뷰 목록 삼아 받았다.

```js
async function getReviews() {
    // 외부 API를 호출
    const data = fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
    console.log(data);   // Promise {<pending>}

    // // 2. async - await
    const res = await data; // 문자열 json
    const reviews = await res.json(); // js 객체 변환

    console.log(reviews);
    console.log(reviews[0].title);
}
```

`fetch`도 `earnPoint`처럼 Promise를 돌려준다. `await` 없이 찍으면 `Promise {<pending>}`, 아직 응답이 안 온 상태가 나온다.

`await`가 **두 번** 필요한 이유는 단계를 나눠 보면 보인다. 실습 주석에 `res`를 "문자열 json"이라고 적었는데, 정확히는 `Response` 객체다.

```mermaid
sequenceDiagram
    participant JS as getReviews()
    participant B as 브라우저
    participant S as jsonplaceholder 서버
    JS->>B: fetch(url) → Promise 즉시 반환
    B->>S: GET /posts?_limit=5
    S-->>B: 상태코드 + 헤더 도착
    B-->>JS: await data → Response 객체 (본문은 아직 스트림)
    JS->>B: res.json() → Promise
    S-->>B: 본문 전부 도착
    B-->>JS: await → JS 배열 [ {...}, ... ] (5개)
    JS->>JS: reviews[0].title 출력
```

| 단계 | 값 | 타입 |
|------|----|------|
| `fetch(url)` | `data` | `Promise<Response>` |
| `await data` | `res` | `Response` (상태코드, 헤더, 아직 안 읽은 본문) |
| `res.json()` | | `Promise<any>` |
| `await res.json()` | `reviews` | JS 배열 (본문 JSON을 파싱한 결과) |

헤더가 먼저 도착하고 본문은 나중에 다 읽히므로, 본문을 읽고 JSON으로 파싱하는 `res.json()`도 비동기다. 그래서 `await`가 두 번이다.

`.then()` 버전도 써봤다가 주석으로 남겼다.

```js
// 1. promise - then()
// data
//     .then(reponse => {
//         return response.json();
//     })
//     .then(json => console.log(json));
```

매개변수 이름을 `reponse`로 쓰고 본문에서는 `response`를 불러서, 주석을 풀고 실행하면 `ReferenceError: response is not defined`가 난다. 1편의 `menupprice`와 같은 종류의 오타다. 바르게 고치면 이렇다.

```js
data
    .then(response => response.json())
    .then(json => console.log(json));
```

실습 코드에서 하나 더 보완할 점이 있다. MDN에 따르면 **`fetch`는 404나 500 응답이어도 reject하지 않는다.** 네트워크 자체가 실패했을 때만 reject한다. 그래서 서버 에러를 잡으려면 `res.ok`를 직접 확인해야 한다.

```js
// 예시 코드 (실습에 없음): 응답 상태 확인 + 에러 처리
async function getReviews() {
    try {
        const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
        if (!res.ok) {
            throw new Error(`HTTP ${res.status}`);
        }
        const reviews = await res.json();
        console.log(reviews[0].title);
    } catch (e) {
        console.log(e, '발생!!!!');
    }
}
```

`earnPoint`에서 연습한 `async` + `try-catch` 구조를 그대로 가져왔다.


## 결과 (Result)

| 지표 | 콜백 | Promise | async/await |
|------|------|---------|-------------|
| 최대 들여쓰기 | 5단계 | 1단계 | 1단계 |
| 에러 처리 위치 | 없음 | 1곳 (`.catch`) | 1곳 (`catch`) |
| 출력 | 10P~50P | 10P~50P + 한도 초과 + 종료 | 10P~50P + 한도 초과 |

- 같은 요구사항(1초마다 10P, 50P 한도)을 세 방식으로 바꿔서, 중첩 5단계가 평평한 체인 하나로 줄어드는 걸 확인했다.
- Promise 체인을 단계별로 따라가서 마지막 `then`의 `earnPoint(50)`이 reject되어 `catch`로 떨어지는 지점을 찾았다.
- `fetch`에 `await`가 두 번 필요한 이유를 `Response` 객체 → 본문 파싱 두 단계로 정리했고, 실습 주석의 "문자열 json"을 `Response` 객체로 바로잡았다.
- 주석 속 `reponse` 오타와, `fetch`가 HTTP 에러에서 reject하지 않는 점을 보완할 부분으로 남겼다.

여섯 편을 이어 보면 1편의 함수·화살표 함수 → 2편의 배열 메서드 → 3~4편의 이벤트 핸들러 → 5편의 비동기 → 6편의 Promise/fetch로, 앞에서 배운 문법이 뒤에서 계속 다시 쓰였다.

## 더 학습하면 좋은 개념

- **Promise.all / Promise.allSettled** — 포인트 적립은 순서가 중요했지만, 서로 상관없는 API 여러 개는 동시에 부르는 게 빠르다. 순차 `await`과 병렬 호출의 차이를 알아야 한다.
- **마이크로태스크 큐** — `.then` 콜백은 5편의 태스크 큐가 아니라 마이크로태스크 큐에서 먼저 처리된다. `setTimeout`과 Promise가 섞였을 때 실행 순서를 설명할 수 있다.
- **CORS** — 이번엔 jsonplaceholder가 허용해줘서 바로 됐지만, 다른 도메인 API를 브라우저에서 부르면 막히는 경우가 많다. Spring 백엔드와 붙일 때 반드시 만난다.
- **AbortController** — 응답이 너무 늦을 때 `fetch`를 취소하는 표준 방법. 5편에서 걱정한 "화면이 멈추는 경험"의 다음 단계다.
- **axios** — 실습 주석에 같이 적은 라이브러리. HTTP 에러 상태에서 자동으로 reject하고 JSON 변환을 해준다는 점이 `fetch`와 다르다.

## 참고 자료

- [MDN - Promise](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN - 프로미스 사용하기](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Using_promises)
- [MDN - async function](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN - await](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/await)
- [MDN - Fetch 사용하기](https://developer.mozilla.org/ko/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN - Response](https://developer.mozilla.org/ko/docs/Web/API/Response)
- [MDN - Response.json()](https://developer.mozilla.org/ko/docs/Web/API/Response/json)
- [MDN - Response.ok](https://developer.mozilla.org/ko/docs/Web/API/Response/ok)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
