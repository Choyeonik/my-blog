---
title: "5초 뒤 로그가 왜 먼저 안 찍힐까: setTimeout, 동기와 비동기, 이벤트 루프"
category: Learned
description: "11_JavaScript 03_Async 실습 5편. setTimeout과 setInterval로 피자 조리와 배달 카운트다운을 만들고, 바쁜 대기(sleep)로 만든 동기 코드와 setTimeout 비동기 코드를 비교하며 태스크 큐와 이벤트 루프를 정리했다."
date: 2026-11-20
---

## 들어가며 (Situation)

11_JavaScript 강의의 마지막 실습 폴더 `03_Async`다. 파일이 네 개라 두 편으로 나눴다.

| 편 | 다룬 것 |
|----|---------|
| 1~2편 | JS 문법 |
| 3~4편 | DOM, 이벤트 |
| **5편 (이 글)** | `01_timer.html`, `02_asynchronous.html` |
| 6편 | `03_promise-async-await.html`, `04_fetch.html` |

이번 글은 비동기의 출발점이다. 분식집 주방에서 음식을 조리하는 동안 다음 손님 주문을 받을 수 있는가, 라는 예제로 실습했다.

## 문제 상황 (Task)

지금까지 쓴 코드는 전부 위에서 아래로 한 줄씩 실행됐다. 이걸 **동기**라고 한다. 실습 주석에 이 방식의 한계를 적었다.

> 떡볶이 조리 (3초)가 끝날 때까지 다음 손님 주문을 받을 수 없게 된다.

그리고 이게 왜 웹에서 문제인지도 적었다.

> 프론트 서버에서는 백엔드 서버에게 데이터를 달라고 요청을 보내게 되는데, 만약 백엔드 서버에서 응답이 느리게 된다면 사용자는 영문도 모른 채 화면이 멈추는 경험을 하게 된다.

JS는 한 번에 한 줄만 실행하는 **싱글 스레드** 언어다. Java처럼 스레드를 하나 더 만들 수도 없는데, 오래 걸리는 작업을 기다리면서 화면은 멈추지 않게 해야 했다.

## 해결 과정 (Action)

### 1. setTimeout: 실행 순서가 뒤집혔다

```js
// 피자를 조리하는 데 걸리는 시간 (5초)
setTimeout( () => console.log('5초 경과! 피자 조리 완료~~') , 5000 )
// 프로그래밍 개념으로는 5초 경과 메세지 후에
// 아래 주문 메세지가 나와야 한다.
console.log("주문 하실 사람~~~!")
```

코드 순서대로라면 피자 완료가 먼저 찍혀야 하는데, 실제로는 `주문 하실 사람~~~!`이 먼저 찍히고 5초 뒤에 피자 완료가 찍혔다.

> 비동기 작업은 코드가 끝나기만을 기다리며 대기하는 것이 아닌 별도의 작업 공간에서 오래 걸리는 작업을 별도로 수행하고 메인 코드의 흐름을 이어나가는 것이다.

`setTimeout(함수, 지연 시간, ...인자)`처럼 세 번째 인자부터는 콜백 함수에 넘길 값이다. 치킨 조리에서 이걸 썼다.

```js
setTimeout( (menuName) => console.log('3초 경과! ${menuName} 치킨 조리 완료~~') , 3000 , "치킨" )
```

여기서 실수가 있었다. 3초 뒤 출력이 `3초 경과! 치킨 치킨 조리 완료~~`가 아니라 **`3초 경과! ${menuName} 치킨 조리 완료~~`** 그대로 나온다. 문자열을 백틱(`` ` ``)이 아니라 작은따옴표(`'`)로 감싸서 `${}`가 치환되지 않았다. 1편에서 본 템플릿 리터럴은 백틱일 때만 동작한다. 바로 아래 `setInterval` 코드는 백틱으로 써서 숫자가 제대로 들어갔다.

```js
// 수정 (실습 파일엔 작은따옴표로 남아 있음)
setTimeout( (menuName) => console.log(`3초 경과! ${menuName} 조리 완료~~`) , 3000 , "치킨" )
```

### 2. setInterval: 배달 카운트다운

```js
let count = 1;

const interval = setInterval(() => {
    console.log(`배달 도착까지 ${5 -count} 초`);
    count++;

    // 1초 간의 간격으로 반복 실행하기 때문에
    // 종료의 조건을 달아주는 것이 중요하다.
    if(count == 5) {
        // 해당 함수는 interval 함수를 제거하는 역할을 한다.
        clearInterval(interval);
        console.log('배달 완료~')
    }
} , 1000);
```

| 경과 | 출력 | `count` (출력 후) |
|------|------|-------------------|
| 1초 | `배달 도착까지 4 초` | 2 |
| 2초 | `배달 도착까지 3 초` | 3 |
| 3초 | `배달 도착까지 2 초` | 4 |
| 4초 | `배달 도착까지 1 초` + `배달 완료~` | 5 → `clearInterval` |

`setInterval`은 `clearInterval`을 부르기 전까지 영원히 반복한다. 그래서 반환값(타이머 ID)을 `interval` 변수에 받아두고, 종료 조건에서 그 ID를 넘겨 멈췄다.

파일 하나에 타이머 세 개가 섞여 있어서 실제 콘솔은 이 순서로 찍힌다.

| 시점 | 출력 |
|------|------|
| 0초 | `주문 하실 사람~~~!` |
| 1초 | `배달 도착까지 4 초` |
| 2초 | `배달 도착까지 3 초` |
| 3초 | `3초 경과! ${menuName} 치킨 조리 완료~~`, `배달 도착까지 2 초` |
| 4초 | `배달 도착까지 1 초`, `배달 완료~` |
| 5초 | `5초 경과! 피자 조리 완료~~` |

3초 시점의 두 줄 순서는 타이머가 등록된 순서와 브라우저 처리에 따라 달라질 수 있다.

### 3. 동기로 3초 기다리기: sleep

`02_asynchronous.html`에서는 비교를 위해 일부러 동기 방식으로 3초를 기다리는 함수를 만들었다.

```js
function sleep(func, delay) {
    const delayUntil = Date.now() + delay;
    while(Date.now() < delayUntil);
    // 전달받은 함수 실행
    func();
}

function cook() {
    console.log("떡볶이 조리 완료!!(3초)");
}

function takeOrder() {
    console.log("다음 손님 주문 하세요~")
}

// sleep 코드가 3초 동안 시간을 점유하는
// 코드이기 때문에 주문은 무조건 3초 뒤에만
// 받을 수 있게 된다.
// 동기 처리의 한계
// sleep(cook , 3000);
// takeOrder();
```

`while(Date.now() < delayUntil);`은 본문이 비어 있는 반복문이다. 3초가 될 때까지 현재 시각을 계속 확인만 한다(바쁜 대기, busy waiting). 이 3초 동안 JS는 다른 일을 아무것도 못 한다. 주문도 못 받고, 버튼 클릭도 처리 못 하고, 화면도 다시 그리지 못한다. 이 두 줄은 비교용으로 주석 처리해 두었다.

### 4. 비동기로 바꾸기

```js
// 비동기 처리
// 코드를 만나는 순간 stack 영역에 올라가는 것이아닌 태스크 큐에 올라감
setTimeout(cook , 3000);
// 해당 함수부터 stack 영역에 올라가서 실행이 된다.
takeOrder();
takeOrder();
takeOrder();
takeOrder();
takeOrder();
takeOrder();
```

`다음 손님 주문 하세요~`가 여섯 번 바로 찍히고, 3초 뒤에 `떡볶이 조리 완료!!(3초)`가 찍혔다.

| | 동기 `sleep(cook, 3000)` | 비동기 `setTimeout(cook, 3000)` |
|---|---|---|
| 3초 동안 메인 흐름 | `while`이 점유 (멈춤) | 다음 줄로 진행 |
| 첫 주문 받는 시점 | 3초 뒤 | 즉시 |
| 출력 순서 | 조리 완료 → 주문 | 주문 ×6 → 조리 완료 |
| 화면 반응 | 3초간 멈춤 | 계속 반응 |

### 5. 이벤트 루프: 누가 cook을 다시 불러주나

JS 엔진은 싱글 스레드인데, 그렇다면 3초는 누가 세고 3초 뒤에 `cook`은 누가 실행할까. 실습 노트에 적은 CS 정리가 이 질문에 답한다.

> **태스크 큐(task queue)** — 비동기 함수의 콜백 함수 or 이벤트 핸들러가 일시적으로 보관되는 영역
> **이벤트 루프(event loop)** — 콜 스택에 현재 실행 중인 실행 컨텍스트가 있는 지, 태스크 큐에 대기 중인 함수가 있는 지를 반복 확인한다. 콜 스택이 비어있고, 태스크 큐에 대기 중인 함수가 있다면 FIFO(선입선출) 방식으로 콜 스택으로 이동시킨다.

시간을 세는 건 JS 엔진이 아니라 **브라우저(Web API)**다. 실습 주석에는 "`setTimeout`을 만나는 순간 태스크 큐에 올라간다"고 적었는데, 순서를 더 정확히 나누면 이렇다. 타이머는 먼저 브라우저에 맡겨지고, 3초가 지난 **뒤에** 콜백이 태스크 큐로 들어간다.

```mermaid
sequenceDiagram
    participant CS as 콜 스택 (JS 엔진)
    participant API as 브라우저 (타이머)
    participant Q as 태스크 큐
    participant EL as 이벤트 루프
    CS->>API: setTimeout(cook, 3000) — 타이머 맡김
    Note over CS: 바로 다음 줄로
    CS->>CS: takeOrder() ×6 실행
    Note over CS: 콜 스택 비어 있음
    API->>Q: 3초 경과 → cook을 큐에 넣음
    EL->>Q: 스택 비었나? 대기 함수 있나? 반복 확인
    Q->>CS: cook을 콜 스택으로 이동
    CS->>CS: cook() 실행 → "떡볶이 조리 완료!!"
```

이걸 보니 3번의 `sleep`이 왜 나쁜지도 설명된다. `while`이 콜 스택을 점유하고 있으면 이벤트 루프가 큐에서 아무것도 꺼낼 수 없다. 버튼을 눌러도 그 핸들러가 큐에서 기다리기만 한다.

같은 이유로 `setTimeout`의 지연 시간은 **"정확히 3초 뒤"가 아니라 "최소 3초 뒤"**다. 3초가 됐을 때 콜 스택이 다른 코드로 바쁘면 그게 끝날 때까지 기다린다.

```js
// 예시 코드 (실습에 없음): 지연 시간이 최소값인 이유
setTimeout(() => console.log('3초 뒤?'), 3000);
sleep(() => {}, 5000);   // 콜 스택을 5초간 점유
// → '3초 뒤?'는 약 5초 뒤에 찍힌다
```

## 결과 (Result)

| 비교 | 동기 (`sleep`) | 비동기 (`setTimeout`) |
|------|----------------|----------------------|
| `takeOrder()` 6번 완료 시점 | 3초 이후 | 즉시 (0초) |
| 3초 동안 다른 작업 | 불가 | 가능 |

- `setTimeout` 하나로 코드 순서와 출력 순서가 뒤집히는 걸 확인했다. 피자 5초, 치킨 3초, 카운트다운 4초가 섞인 출력 순서를 표로 다시 그려봤다.
- 작은따옴표 안의 `${menuName}`이 치환되지 않는 실수를 찾았다.
- "타이머는 브라우저가 세고, 콜백은 태스크 큐 → 이벤트 루프 → 콜 스택 순으로 돌아온다"는 흐름을 다이어그램으로 정리했다.

순서를 맞춰야 하는 비동기 작업이 여러 개 이어지면 어떻게 되는지는 6편에서 다룬다.

## 더 학습하면 좋은 개념

- **마이크로태스크 큐 (Microtask Queue)** — 6편의 Promise 콜백은 `setTimeout`의 태스크 큐와 다른 큐에 들어가고 더 먼저 실행된다. `setTimeout(0)`과 `Promise.resolve().then()`의 실행 순서가 다른 이유다.
- **콜 스택과 실행 컨텍스트** — 이벤트 루프가 "스택이 비었는지" 보는 그 스택이다. 1편의 호이스팅도 같은 개념에서 출발한다.
- **Web Worker** — JS에서 진짜 별도 스레드를 쓰는 방법. 계산이 무거워서 비동기로도 해결 안 되는 작업(이미지 처리 등)에 쓴다.
- **requestAnimationFrame** — 화면 애니메이션에는 `setInterval` 대신 이걸 쓴다. 브라우저 렌더링 주기에 맞춰 실행된다.

## 참고 자료

- [MDN - setTimeout()](https://developer.mozilla.org/ko/docs/Web/API/Window/setTimeout)
- [MDN - setInterval()](https://developer.mozilla.org/ko/docs/Web/API/Window/setInterval)
- [MDN - clearInterval()](https://developer.mozilla.org/ko/docs/Web/API/Window/clearInterval)
- [MDN - JavaScript 실행 모델 (Event loop)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
- [MDN - 비동기 JavaScript 소개](https://developer.mozilla.org/ko/docs/Learn/JavaScript/Asynchronous/Introducing)
- [MDN - 템플릿 리터럴](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Template_literals)
