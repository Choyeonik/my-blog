---
title: "for문 대신 map과 filter로: 배열 고차 함수, 스프레드, 구조 분해 할당"
category: Learned
description: "11_JavaScript 01_Core 실습 2편. forEach·map·filter로 메뉴 배열을 다루고, ==와 ===를 비교하고, 스프레드로 배열·객체를 복사하고, 구조 분해 할당으로 값을 꺼냈다. 실습 주석에 '깊은 복사'라고 잘못 적은 부분도 바로잡았다."
date: 2026-11-17
---

## 들어가며 (Situation)

11_JavaScript 강의 `01_Core` 실습 2편이다. 1편에서 변수·객체·함수·화살표 함수를 봤고, 이번에는 그걸 엮어서 **배열과 객체를 다루는 문법** 세 가지(`06_higher-order-method.js`, `07_spread-syntax.js`, `08_destructuring.js`)를 실습했다.

| 편 | 다룬 것 |
|----|---------|
| 1편 | 변수, 객체, 함수, 화살표 함수, 배열 |
| **2편 (이 글)** | 고차 함수, 스프레드, 구조 분해 할당 |
| 3~4편 | DOM, 이벤트 |
| 5~6편 | 비동기 |

## 문제 상황 (Task)

1편 마지막 실습(`05_array.js`)에서는 배열을 `for(let i = 0; i < menus.length; i++)`로 돌았다. Java에서 하던 방식 그대로다. 이 방식에는 불편한 점이 세 가지 있었다.

- "분식만 골라서 이름만 뽑기"처럼 조건이 붙으면 `for` + `if` + 새 배열 `push`가 매번 반복된다.
- 배열·객체를 다른 변수에 넘기면 **원본까지 같이 바뀌는** 문제가 있다.
- 객체에서 `name`, `price`, `category`를 꺼내려면 `menu.name`, `menu.price`, `menu.category`를 한 줄씩 써야 한다.

## 해결 과정 (Action)

### 1. 고차 함수: forEach, map, filter

주석에 정의를 먼저 적었다.

> 고차함수란? 함수를 인자로 전달 받거나, 함수를 반환하는 함수. 배열의 고차 함수는 콜백 함수를 인자로 받아 배열의 요소를 순회하며 처리하게 된다.

실습 데이터는 메뉴 다섯 개다.

```js
const menus = [
    { name: '치즈 떡볶이' , category : '분식' , price : 14000},
    { name: '돌솥비빔밥' , category : '한식' , price : 14000},
    { name: '오마카세' , category : '일식' , price : 14000},
    { name: '돼지고기' , category : '한식' , price : 14000},
    { name: '학식' , category : '괴식' , price : 14000}
];

menus.forEach( menu => console.log(menu));

const names = menus.map( menu => menu.name);

const snacks = menus.filter( menu => menu.category === '분식');
```

| 메서드 | 콜백이 반환하는 것 | 결과 | 이번 실습 |
|--------|-------------------|------|-----------|
| `forEach` | 무시됨 | `undefined` (반환값 없음) | 메뉴 하나씩 출력 |
| `map` | 새 요소 | 같은 길이의 **새 배열** | 이름만 모은 배열 |
| `filter` | `true`/`false` | `true`인 요소만 모은 **새 배열** | 분식만 모은 배열 |

`map`과 `filter`는 원본 `menus`를 건드리지 않고 새 배열을 돌려준다는 점이 `for` + `push`와 가장 다르다.

### 2. == 와 ===

`filter` 조건을 쓰다가 비교 연산자 두 개를 확인했다.

```js
// == : 동등 비교 (암묵적으로 타입을 변환을 통해 같은 값인지 비교)
// === : 일치 비교 (타입과 값니 모두 일치)
console.log(` 1 == '1' : ${1 == '1'}`);    //  1 == '1' : true
console.log(` 1 == '1' : ${1 === '1'}`);   //  1 == '1' : false
```

두 번째 줄 라벨을 복사해 붙이면서 `===`로 안 바꿔서 출력은 둘 다 `1 == '1'`로 나오지만, 값은 `true`, `false`로 다르다. 숫자 `1`과 문자열 `'1'`을 `==`는 같다고 하고 `===`는 다르다고 한다. 그래서 `filter` 조건에는 전부 `===`를 썼다.

### 3. filter와 map 체이닝, 그리고 빈 배열

"분식 중에서 1만 원 미만인 메뉴 이름"을 메서드를 이어 붙여 구했다.

```js
const result = menus
                    .filter(menu => menu.category === '분식')
                    .filter(menu => menu.price < 10000)
                    .map(menu => menu.name)
console.log((result));
```

```mermaid
flowchart LR
    A["menus (5개)"] -->|"filter: 분식"| B["[치즈 떡볶이] (1개)"]
    B -->|"filter: 10000원 미만"| C["[] (0개)"]
    C -->|"map: 이름만"| D["[]"]
```

결과는 빈 배열 `[]`이었다. 코드가 틀린 게 아니라 **데이터 때문**이었다. 메뉴 다섯 개의 가격이 전부 `14000`이라 1만 원 미만 조건을 통과하는 메뉴가 없다. 바로 위의 `menus.filter(menu => menu.price < 10000)`도 같은 이유로 `[]`가 나온다.

빈 배열에 `filter`나 `map`을 이어 불러도 에러 없이 빈 배열이 나온다. 그래서 체인 중간에 결과가 비어도 코드는 끝까지 돌고, 마지막에 `[]`만 남는다.


### 4. 스프레드로 배열·객체 복사하기

```js
const cart = ['치킨', '피자'];
const cartRef = cart;   // 깊은 복사 (주소값을 복사)
const cartCopy = [...cart]; // 얕은 복사 (값만 복사해서 새로운 배열 생성)

cartRef.push('파스타');
console.log(cart , cartRef);    // ['치킨','피자','파스타'] ['치킨','피자','파스타']

cartCopy.push('빠네파스타');
console.log(cart , cartCopy);   // ['치킨','피자','파스타'] ['치킨','피자','파스타','빠네파스타']
```

`cartRef`에 `push`했더니 원본 `cart`도 바뀌었고, `cartCopy`에 `push`한 건 원본에 영향이 없었다. 주석에 적은 문제 그대로다.

> 메뉴 데이터를 이곳 저곳에서 사용한다고 했을 때, 한 군데에서 수정하면 다른 곳에서는 영문도 모른 채 값이 변경된다.

**용어는 바로잡아야 한다.** 실습 주석에는 `cartRef = cart`를 "깊은 복사", `[...cart]`를 "얕은 복사"라고 적었는데, MDN 용어 기준으로는 이렇다.

| 코드 | 실습 주석 | 정확한 용어 | 새 배열이 생기나 | 안쪽 객체 |
|------|-----------|-------------|------------------|-----------|
| `cartRef = cart` | 깊은 복사 | **참조 복사** (복사가 아님) | 아니오, 같은 배열 | 같은 것 |
| `[...cart]` | 얕은 복사 | **얕은 복사** | 예 | 공유 |
| `structuredClone(cart)` | (실습 없음) | **깊은 복사** | 예 | 새로 만듦 |

`cartRef = cart`는 주소만 하나 더 생긴 것이라 복사라고 부르지 않는다. 스프레드는 "한 겹만" 새로 만드는 얕은 복사다. 이번 실습 배열에는 문자열만 들어 있어서 차이가 안 보였는데, 안에 객체가 있으면 차이가 난다.

```js
// 예시 코드 (실습에 없음): 얕은 복사의 한계
const orders = [{ menuName: '치킨', qty: 1 }];
const copy = [...orders];
copy[0].qty = 5;
console.log(orders[0].qty); // 5 — 안쪽 객체는 공유된다
```

객체도 같은 방식으로 복사했다.

```js
const order = {
    menuName : '뿌링클',
    qty : 2
}

const orderRef = order;
const orderCopy = {...order};

console.log((order === orderRef))   // true
console.log((order === orderCopy))  // false
```

`===`는 객체끼리 비교할 때 **같은 객체인지**(주소)를 본다. 내용이 같아도 `orderCopy`는 새 객체라서 `false`다.

### 5. 구조 분해 할당

배열에서 값 두 개를 꺼내는 걸 두 방식으로 써봤다.

```js
const menuArr =['치틴' , '피자'];
// 구조 분해 할당 적용
const [chi1, piz1] = menuArr;

// 요구사항 : 치킨과 피자를 각각 출력하라!
const chi = menuArr[0];
const piz = menuArr[1];
```

객체는 세 줄이 한 줄이 된다. 실습에서는 둘 다 주석으로 남겨두었다.

```js
// const name = menu.name;
// const price = menu.price;
// const category = menu.category;

// 객체 구조 분해 할당 시에는 프로퍼티 key 와
// 사용할 변수명이 일치해야 된다.
// const {name , price, category} = menu;
```

배열은 **순서**로, 객체는 **key 이름**으로 꺼낸다. 객체 쪽 변수 이름을 `name1`처럼 바꾸면 그 key가 없어서 `undefined`가 된다. 맨 아래 `console.log(name1, price1, category1)`을 주석으로 남긴 게 그 확인 흔적이다.

마지막으로 스프레드와 구조 분해를 합쳤다. `{...rest}`가 왼쪽에도 오른쪽에도 올 수 있어서 주석을 길게 남겼다.

```js
// = 왼쪽의 { } 안에 있으면 구조 분해 패턴이고, ...이름은 나머지를 새 객체로 모읍니다.
// = 오른쪽의 { } 안에 있으면 객체 리터럴이고, ...값은 그 객체를 펼칩니다.
// const {name, ...others} = menu; // others = name을 뺀 나머지
const {...rest} = menu;
// const rest = {...menu};
console.log(rest);
```

| 위치 | 문법 이름 | 하는 일 | 예 |
|------|-----------|---------|----|
| `=` 오른쪽 | 스프레드 (spread) | 펼친다 | `const rest = {...menu}` |
| `=` 왼쪽 | 나머지 (rest) | 모은다 | `const {...rest} = menu` |

`...`는 같은데 위치에 따라 반대 일을 한다. 위 두 줄은 결과가 같다(둘 다 `menu`의 얕은 복사). 실제로 쓸모 있는 건 `const {name, ...others} = menu`처럼 일부만 빼고 나머지를 모을 때다.

## 결과 (Result)

| 작업 | Before | After |
|------|--------|-------|
| 조건 필터 + 이름 추출 | `for` + `if` + `push` | `filter().filter().map()` 체인 3줄 |
| 배열 복사 | `cartRef = cart` (원본도 바뀜) | `[...cart]` (원본 유지) |
| 객체 값 3개 꺼내기 | 3줄 | `const {name, price, category} = menu` 1줄 |

- `forEach`/`map`/`filter`의 반환값 차이를 표로 정리했다.
- 체인 결과가 `[]`로 나온 원인이 코드가 아니라 데이터(가격이 전부 14000)였다는 걸 찾았다.
- 실습 주석의 "깊은 복사" 표기를 참조 복사 / 얕은 복사 / 깊은 복사로 다시 나눴다.
- `...`가 `=` 왼쪽이면 rest(모으기), 오른쪽이면 spread(펼치기)라는 규칙을 세웠다.

## 더 학습하면 좋은 개념

- **reduce** — `map`, `filter`로 안 되는 "합계·그룹핑" 같은 작업을 한다. 장바구니 총액 계산이 대표 예다.
- **structuredClone과 깊은 복사** — 얕은 복사의 한계를 넘는 표준 방법. 중첩 객체를 안전하게 복사해야 할 때 필요하다.
- **불변성(Immutability)** — 원본을 바꾸지 않고 새 배열·객체를 만드는 습관. React 같은 프레임워크의 상태 관리가 이 전제 위에 있다.
- **Java Stream API** — `filter().map()` 체인은 Java의 `stream().filter().map().toList()`와 거의 같은 모양이다. 둘을 나란히 보면 양쪽 다 빨리 익는다.

## 참고 자료

- [MDN - Array.prototype.forEach()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [MDN - Array.prototype.map()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN - Array.prototype.filter()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN - 동등 비교 및 동일성](https://developer.mozilla.org/ko/docs/Web/JavaScript/Equality_comparisons_and_sameness)
- [MDN - 전개 구문 (Spread syntax)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [MDN - 구조 분해 할당](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN - Shallow copy](https://developer.mozilla.org/en-US/docs/Glossary/Shallow_copy)
- [MDN - Deep copy](https://developer.mozilla.org/en-US/docs/Glossary/Deep_copy)
- [MDN - structuredClone()](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)
