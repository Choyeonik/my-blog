---
title: "자바스크립트 변수엔 왜 타입이 없을까: 동적 타입, 객체, 함수 호이스팅"
category: Learned
description: "11_JavaScript 01_Core 실습 1편. Java 감각으로 읽으면 헷갈리는 JS의 동적 타입과 typeof, 객체 리터럴, 함수 선언문과 표현식의 호이스팅 차이, 화살표 함수를 정리했다."
date: 2026-11-17
---

## 들어가며 (Situation)

Java와 Spring을 배운 다음 11_JavaScript 강의에 들어왔다. 실습 폴더는 세 개(`01_Core`, `02_Web`, `03_Async`)이고 양이 많아서 여섯 편으로 나눴다.

| 편 | 폴더 | 다룬 것 |
|----|------|---------|
| **1편 (이 글)** | `01_Core` 01~05 | 변수, 객체, 함수, 화살표 함수, 배열 |
| 2편 | `01_Core` 06~08 | 고차 함수, 스프레드, 구조 분해 할당 |
| 3편 | `02_Web` DOM, 이벤트 01 | 요소 노드 취득, 이벤트 핸들러 등록 |
| 4편 | `02_Web` 이벤트 02~03 | 이벤트 객체, this, 폼 이벤트 |
| 5편 | `03_Async` 01~02 | 타이머, 동기/비동기, 이벤트 루프 |
| 6편 | `03_Async` 03~04 | 콜백 지옥, Promise, async/await, fetch |

이번 글은 `01_variable.js`부터 `05_array.js`까지 다섯 파일이다. 예제는 전부 식당·메뉴 이야기라서 코드에 떡볶이가 자주 나온다.

## 문제 상황 (Task)

Java에서는 `String shop = "원티드 식당";`처럼 **선언할 때 타입이 정해지고**, 함수는 반드시 클래스 안에 있었다. JS 코드는 생긴 건 비슷한데 이 두 전제가 둘 다 깨진다.

- 같은 변수에 숫자를 넣었다가 문자열을 넣어도 에러가 안 난다.
- 클래스 없이 `{}`만으로 객체를 만들고, 만든 뒤에 필드를 추가한다.
- 함수를 정의하기 **전에** 호출해도 되는 경우와 안 되는 경우가 있다.

그래서 이번 실습의 과제는 "Java라면 어떻게 했을까"와 비교하면서 JS가 다르게 동작하는 지점을 하나씩 확인하는 것이었다.

## 해결 과정 (Action)

### 1. const와 let, 그리고 동적 타입

```js
// const 변수 표현식은 상수의 의미를 가지고 있다.
// 즉 java 에서의 final 과 같은 의미를 가진다.
const shop = '원티드 식당';
// shop = 1;

let test = 1;
test = '문자열';
```

`shop = 1`은 주석으로 막아뒀다. `const`에 재할당하면 `TypeError`가 나기 때문이다. 반면 `let test`는 숫자를 넣었다가 문자열로 바꿔도 아무 문제가 없다. 실습 주석에 장단점을 이렇게 정리했다.

| | 내용 |
|---|---|
| 장점 | 자료형을 신경쓰지 않고 변수를 선언할 수 있다 |
| 단점 | 값을 확인하기 전에는 변수의 타입을 확신할 수 없다. 특정 타입 전용 문법(`length` 같은)을 썼을 때 끝까지 잘 동작한다는 확신이 없다 |

타입이 **할당 시점**에 정해진다는 걸 확인하려고 `typeof`로 하나씩 찍어봤다.

```js
let test1;
test1 = 1;           console.log(typeof test1);
test1 = "java";      console.log(typeof test1);
test1 = true;        console.log(typeof test1);
test1 = null;        console.log(typeof test1);
test1 = {};          console.log(typeof test1);
test1 = [];          console.log(typeof test1);
test1 = function() {}; console.log(typeof test1);
```

| 값 | `typeof` 결과 | 메모 |
|----|---------------|------|
| `1` | `"number"` | Java처럼 int/double 구분이 없다 |
| `"java"` | `"string"` | |
| `true` | `"boolean"` | |
| `null` | `"object"` | null인데 object가 나온다 |
| `{}` | `"object"` | |
| `[]` | `"object"` | 배열도 object로 나온다 |
| `function() {}` | `"function"` | 함수만 따로 나온다 |

`null`과 `[]`가 `"object"`로 나오는 게 의외였다. MDN에 따르면 `typeof null === "object"`는 JS 첫 구현 때부터 있던 동작이고 호환성 때문에 그대로 남았다. 그래서 배열인지 확인할 때는 `typeof` 말고 `Array.isArray()`를 쓴다.

### 2. 클래스 없이 만드는 객체

Java라면 `Store` 클래스를 만들고 필드와 메서드를 선언했을 것이다. JS는 중괄호 하나로 끝난다.

```js
const store = {
    name : '원티드 식당' ,
    category : '분식' ,
    getInfo : function() {
        return `${this.name}은 ${this.category} 전문점입니다!`
    }
};

console.log(store.getInfo());
```

| Java | JavaScript |
|------|------------|
| `class Store` | 객체 리터럴 `{ }` |
| 필드 `name`, `category` | 프로퍼티 (key-value) |
| 메서드 `getInfo()` | 값이 함수인 프로퍼티 |
| 필드는 컴파일 시점에 고정 | 실행 중에 프로퍼티 추가·수정 가능 |

마지막 줄이 가장 달랐다. 만든 객체에 나중에 프로퍼티를 붙일 수 있다.

```js
const order = { menuName : '치킨' }
// 동적으로 프로퍼티 추가
order.sauce = '뿌링클 시즈닝';
// 프로퍼티 수정
order.sauce = '맛초킹 시즈닝';
```

`order`가 `const`인데도 프로퍼티를 바꿀 수 있다. `const`가 막는 건 **변수 재할당**(`order = {...}`)이지 객체 안의 값을 바꾸는 게 아니기 때문이다. Java의 `final` 참조 변수와 같은 이치다.

`getInfo`에서는 문자열을 백틱으로 감싸고 `${}`로 값을 넣었다. 템플릿 리터럴이라는 문법인데, 5편에서 이걸 작은따옴표로 잘못 쓴 실수가 나온다.

### 3. 함수 선언문 vs 함수 표현식, 그리고 호이스팅

실습 주석에 "Java가 클래스 기반 객체지향이라면 JS는 함수 기반 객체지향"이라고 적었다. 함수를 만드는 방법부터 여러 가지다.

```js
// 함수 선언문
function welcome(name) {
    return `${name}님 , 반갑습니다~~!`;
}

// 함수 표현식
const welcome1 = function welcome1(name) { ... }
const welcome2 = function(name) { ... }
const welcome3 = function hello(name) { ... }

console.log(welcome1('조평훈'));
console.log(welcome2('조평훈'));
// console.log(hello('조평훈'));
```

`hello('조평훈')`은 주석 처리했다. `welcome3`처럼 함수 표현식에 이름(`hello`)을 붙여도 그 이름은 **함수 안에서만** 쓸 수 있고 밖에서 부르면 `ReferenceError`가 난다. 밖에서는 변수 이름 `welcome3`으로 불러야 한다.

다음은 호이스팅이다. 함수를 정의하기 전에 호출해봤다.

```js
console.log(cook('떢볶이'));   // 정상 동작

// 함수 선언
function cook(menuName) {
    return `${menuName} 조리 시~작!`;
}

// console.log(test1('떢볶이'));   // 에러라서 주석 처리

// 함수 표현
const test1 = function(menuName) {
    return `${menuName} 조리 시~작!`;
}

console.log(test1('떢볶이'));
```

선언문 `cook`은 정의보다 위에서 불러도 잘 동작했다. 표현식 `test1`은 위에서 부르면 에러가 나서 주석으로 막았다. 차이는 JS 엔진이 코드를 실행하기 전에 무엇을 먼저 등록하느냐에 있다.

```mermaid
flowchart TD
    A[코드 실행 전: JS 엔진이 선언을 먼저 훑는다] --> B[function cook 선언문]
    A --> C[const test1 변수 선언]
    B --> D[함수 객체까지 미리 만들어둔다]
    C --> E[변수 이름만 등록하고 초기화는 안 한다]
    D --> F[정의 전에 호출해도 OK]
    E --> G[할당 줄 전에 접근하면 ReferenceError]
```

| | 함수 선언문 `function cook()` | 함수 표현식 `const test1 = function()` |
|---|---|---|
| 호이스팅 | 함수 전체가 끌어올려짐 | 변수 선언만 등록됨 |
| 정의 전 호출 | 가능 | `ReferenceError` |
| 이유 | 런타임 이전에 함수 객체 생성 | `const`는 할당 줄까지 TDZ(일시적 사각지대) |

`const`/`let` 변수는 선언 줄에 도달하기 전까지 접근할 수 없는 구간(TDZ)에 있다. 그래서 `test1`은 "정의되지 않음"이 아니라 "초기화 전에 접근할 수 없음" 에러가 난다.

실습 끝에 "Java와 JS의 동작 원리를 비교해서 서로 설명할 수 있는 자료 만들기"라는 미션이 있었다. 호이스팅 기준으로 정리하면 이렇다.

| | Java | JavaScript |
|---|---|---|
| 실행 방식 | 컴파일(바이트코드) 후 JVM이 실행 | 엔진이 소스를 읽어 바로 실행 |
| 메서드 정의 위치 | 클래스 안 어디든, 순서 상관없음 | 선언문은 순서 상관없음, 표현식은 위에서 아래로 |
| 타입 확인 시점 | 컴파일 시점 | 실행 시점 |


### 4. 화살표 함수

같은 함수를 세 단계로 줄여봤다.

```js
message = function() {
    return '주문 접수 OK!'
};

message = () => {
    return '주문 접수 OK!'
};

message = () => '주문 접수 OK!'
```

`function` 키워드, 중괄호, `return`이 차례로 빠졌다. 본문이 식 하나일 때만 중괄호와 `return`을 생략할 수 있다.

매개변수가 있는 버전에서 시행착오가 있었다.

```js
// 매개변수가 있는 화살표 함수
message = (menuName,menuprice) => `${menuName} 의 가격 ${menupprice}`;

// 매개변수가 1개 있을 때는 소괄호를 생략할 수 있다.
message = (menuName) => `${menuName} !!`

console.log(message("신전떡볶이" , 12000));
```

첫 줄에 `menuprice`를 `menupprice`로 잘못 썼다. 그런데 에러가 안 났다. 바로 다음 줄에서 `message`를 매개변수 1개짜리 함수로 덮어써서, 오타가 있는 함수는 **한 번도 호출되지 않았기 때문**이다. 마지막 호출은 `12000`을 넘겼지만 매개변수가 하나뿐이라 무시되고 `신전떡볶이 !!`만 찍힌다.

정리하면 실행 시점에 타입과 이름을 확인하는 언어라서, 오타가 있어도 그 줄이 실행되기 전까지는 아무도 알려주지 않는다. 1번에서 적은 동적 타입의 단점이 여기서 그대로 보였다. 덤으로 JS는 넘긴 인자 개수가 매개변수보다 많아도 에러를 내지 않는다.

주석에는 "이 화살표 함수를 본따서 Java에서는 람다 표현식이 등장하기도 하였다"라고 적었다. 화살표 함수가 실제로 많이 쓰이는 곳은 배열 메서드다.

```js
// 메뉴 가격 10% 할인!
const menuPriceList = [4000, 5000, 140000];
console.log(menuPriceList.map( function(price) {return price * 0.9}));
console.log(menuPriceList.map( price =>  price * 0.9));
```

두 줄은 결과가 같다(`[3600, 4500, 126000]`). `map`은 2편에서 자세히 다룬다.

### 5. 아무 값이나 들어가는 배열

```js
const menus = ['제육', '떡볶이' , '순대' , 1 , {name : 'hi"'} , function() {}];

for(let i = 0; i < menus.length; i++) {
    console.log(menus[i]);
}
```

Java 배열은 같은 자료형만 담지만 JS 배열에는 문자열, 숫자, 객체, 함수까지 섞어 넣을 수 있다. 순회는 Java와 똑같이 `for`문으로 했다.

## 결과 (Result)

| 항목 | Before (Java 감각) | After (이번 실습에서 확인) |
|------|-------------------|---------------------------|
| 타입 결정 | 선언 시점 | 할당 시점 (`typeof`로 7가지 값 확인) |
| 객체 만들기 | 클래스 선언 필요 | `{}` 리터럴, 실행 중 프로퍼티 추가 |
| 함수 정의 방식 | 메서드 1가지 | 선언문, 표현식(익명/기명), 화살표 함수 |
| 할인 함수 | `function(price) {return price * 0.9}` | `price => price * 0.9` |

- `typeof null`, `typeof []`가 `"object"`라는 함정을 직접 찍어서 확인했다.
- 정의 전 호출을 선언문(성공)과 `const` 표현식(실패)으로 나란히 돌려보고, 차이를 TDZ로 설명할 수 있게 됐다.
- `menupprice` 오타가 에러 없이 지나간 걸 보고, 동적 언어에서는 "실행된 줄만 검증된다"는 걸 체감했다.

## 더 학습하면 좋은 개념

- **실행 컨텍스트(Execution Context)** — 호이스팅과 TDZ가 왜 생기는지는 엔진이 코드를 실행하기 전에 만드는 실행 컨텍스트를 알아야 설명된다. 5편의 콜 스택과도 이어진다.
- **this 바인딩** — `getInfo`의 `this`는 호출한 객체를 가리켰다. 일반 함수와 화살표 함수의 `this`가 다르다는 점은 4편 이벤트 핸들러에서 다시 나온다.
- **strict mode (`'use strict'`)** — 선언 안 한 변수 할당 같은 실수를 에러로 바꿔준다. 동적 언어의 단점을 줄이는 첫 번째 장치다.
- **TypeScript** — `menupprice` 같은 오타와 타입 실수를 실행 전에 잡아준다. Java에서 넘어온 입장에서 가장 익숙하게 느껴질 도구다.

## 참고 자료

- [MDN - typeof](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/typeof)
- [MDN - const](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/const)
- [MDN - let (TDZ)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/let)
- [MDN - 호이스팅](https://developer.mozilla.org/ko/docs/Glossary/Hoisting)
- [MDN - 함수 표현식](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/function)
- [MDN - 화살표 함수](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [MDN - 템플릿 리터럴](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Template_literals)
- [MDN - Array.isArray()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
