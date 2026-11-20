---
title: "id가 두 개면 누가 잡힐까: DOM 요소 취득과 이벤트 핸들러 등록 3가지"
category: Learned
description: "11_JavaScript 02_Web 실습 3편. getElementById부터 querySelector까지 요소를 가져오는 방법과 반환 타입을 비교하고, 어트리뷰트·프로퍼티·addEventListener 세 가지 이벤트 핸들러 등록 방식과 제거 방법을 정리했다."
date: 2026-11-18
---

## 들어가며 (Situation)

11_JavaScript 강의의 두 번째 실습 폴더 `02_Web`이다. 1~2편(`01_Core`)은 `.js` 파일을 그냥 실행하는 문법 실습이었고, 여기서부터는 `.html` 안에 `<script>`를 넣고 **브라우저에서** 돌렸다.

| 편 | 다룬 것 |
|----|---------|
| 1~2편 | JS 문법 (변수, 함수, 배열, 스프레드...) |
| **3편 (이 글)** | `01_DOM/01_get-element.html`, `02_EVENT/01_event-handler.html` |
| 4편 | 이벤트 객체, this, 폼 이벤트 |
| 5~6편 | 비동기 |

DOM 실습 파일은 처음에 `01_Core/01_DOM/`에 만들었다가 `02_Web/01_DOM/`으로 옮겼다. 두 파일을 비교하면 주석의 오타 하나(`COM 요소` → `DOM 요소`)만 다르고, `01_Core/02_EVENT/01_event-handler.html`은 빈 파일로 남아 있다. 그래서 이 글은 `02_Web` 쪽 파일을 기준으로 한다.

## 문제 상황 (Task)

실습 주석 첫 줄이 이번 과제다.

> JS 는 html + css 로 구성되어있는 Document 에 접근할 수 있는 프로그래밍 언어이다.

1~2편에서는 콘솔에 값을 찍기만 했다. 화면을 바꾸려면 두 가지가 필요하다.

1. HTML 태그를 JS 변수로 **가져오기** (요소 노드 취득)
2. 사용자가 클릭하거나 마우스를 올렸을 때 **함수를 실행시키기** (이벤트 핸들러 등록)

방법이 각각 여러 가지라서, 어떤 걸 언제 써야 하는지 정하는 게 과제였다.

## 해결 과정 (Action)

### 1. id로 가져오기, 그런데 id가 두 개라면

HTML에 일부러 같은 id를 두 번 넣었다.

```html
<div id="store" class="area">
    냠냠분식 본점
    <p id="notice">오늘의 공지 : 떡볶이 1+1</p>
</div>
<div id="store" class="area">
    냠냠분식 2호점 (id 중복!)
</div>
```

```js
const $store = document.getElementById('store');
console.log($store);
$store.style.background = 'yellow';
```

노란색이 된 건 **본점 하나뿐**이었다. `getElementById`는 요소 하나만 반환하고, 같은 id가 여러 개면 문서에서 첫 번째 것을 준다. HTML 명세상 id는 문서 안에서 유일해야 하므로 중복 id 자체가 잘못된 HTML이다. 브라우저가 에러를 내주지 않을 뿐이다.

변수 이름 앞의 `$`는 문법이 아니라 관례다. 주석에 "해당 변수가 DOM 요소를 저장하는 변수임을 나타내기 위함"이라고 적었다. 이후 모든 실습에서 이 규칙을 따랐다.

### 2. 태그 이름으로 가져오기: HTMLCollection과 Array.from

```js
const $li = document.getElementsByTagName('li');   // 문서 전체 li

const $snack = document.getElementById('snack');
// id 가 snack 인 ul 태그 하위에 li 태그를 가져오고 싶음.
const $snackLiList = $snack.getElementsByTagName('li');
console.log($snackLiList);   // HTMLCollection
```

`document`가 아니라 `$snack`에서 메서드를 부르면 **그 요소 안에서만** 찾는다. 떡볶이·순대·튀김 세 개만 나온다.

반환 타입이 배열이 아니라 `HTMLCollection`이다. 주석에 "배열 전용 메서드를 사용하기 위해서 타입 변환을 신경써야 한다"고 적은 이유가 이것이다. `HTMLCollection`에는 2편에서 쓴 `forEach`, `map`, `filter`가 없다. 그래서 배열로 바꿨다.

```js
// Array.from() 메서드는 유사 배열(이터러블)을 배열로 변환하는
// 역할을 하게 된다.
const liList = Array.from($snackLiList)
liList.forEach( li => li.style.color = 'red' );
```

분식 메뉴 세 개만 빨간 글씨가 됐다. 2편에서 배운 고차 함수를 DOM에 처음 써본 부분이다.

### 3. class로 가져오기

```js
const $menus = document.getElementsByClassName('menu');
console.log($menus);
```

`class="menu coffee"`처럼 class가 여러 개여도 `menu`가 들어 있으면 잡힌다. 판매 중 3개 + 품절 3개, 총 6개짜리 `HTMLCollection`이 나왔다.

### 4. CSS 선택자로 가져오기 (권장)

```js
// querySelector : box 라는 class 속성을 가진 요소 중 1번째 하나만 반환한다.
// querySelectorAll : box 라는 class 속성을 가진 요소들을 반환한다.
const $box = document.querySelector(".box")
$box.style.backgroundColor = 'green';
```

`.box`가 두 개인데 초록색은 "오늘의 추천 메뉴" 하나만 됐다. `getElementById`처럼 첫 번째 하나만 준다.

네 가지를 비교하면 이렇다.

| 메서드 | 인자 | 반환 | 개수 |
|--------|------|------|------|
| `getElementById` | id | `Element` 또는 `null` | 1개 (첫 번째) |
| `getElementsByTagName` | 태그 이름 | `HTMLCollection` (live) | 여러 개 |
| `getElementsByClassName` | class 이름 | `HTMLCollection` (live) | 여러 개 |
| `querySelector` | CSS 선택자 | `Element` 또는 `null` | 1개 (첫 번째) |
| `querySelectorAll` | CSS 선택자 | `NodeList` (static) | 여러 개 |

강의에서 `querySelector` 계열을 권장한 이유는 CSS에서 쓰던 선택자(`#id`, `.class`, `ul > li`, `input[name=query]`)를 그대로 쓸 수 있어서 하나로 앞의 세 가지를 다 대신할 수 있기 때문이다. 또 `querySelectorAll`이 반환하는 `NodeList`에는 `forEach`가 있어서 `Array.from` 없이 바로 순회할 수 있다. (`map`, `filter`는 여전히 없다.)

HTML의 `#list` 안 `.drink`, `.food` 요소는 마크업만 있고 스크립트에서는 쓰지 않았다.


### 5. 이벤트 핸들러 등록 1: 어트리뷰트 방식

여기서부터 `01_event-handler.html`이다. 실습 상단에 정의를 적었다.

> 이벤트 핸들러: 이벤트가 발생했을 때 브라우저에 호출을 위임한 함수. 등록 방법은 3가지가 있다.

```html
<button onclick="alert('주문 완료!'); console.log('주문 완료!');">주문하기</button>
<button onmouseover="recommend('김자바');">오늘의 추천 메뉴 (마우스를 올려보세요!)</button>
```

```js
function recommend(name) {
    alert(`${name} 님 , 오늘은 제육을 먹어봐요!`);
}
```

HTML 속성 중 `on`으로 시작하는 것들이 이벤트다. 주의할 점은 속성 값이 함수 **참조**(`recommend`)가 아니라 함수 **호출문**(`recommend('김자바')`)이라는 것. 브라우저가 이 문자열을 함수 본문으로 감싸서 실행한다. HTML과 JS가 섞이기 때문에 실습에서도 이 방식은 비교용으로만 썼다.

### 6. 이벤트 핸들러 등록 2: 프로퍼티 방식

```js
const $btnProp = document.getElementById('btn-prop');

$btnProp.onclick = function() {
    alert("프로퍼티 방식으로 이벤트 핸들러 등록!!");
}

// 프로퍼티 방식은 하나의 이벤트에 1개의 이벤트 핸들러만 등록 가능
// 덮어씌워지게 된다.
$btnProp.onclick = () => alert("두번째 방식으로 이벤트 핸들러 등록!!");
```

버튼을 누르면 **두 번째 알림만** 떴다. `onclick`은 그냥 객체 프로퍼티라서, 1편에서 `order.sauce`를 덮어썼던 것처럼 두 번째 할당이 첫 번째를 지운다.

### 7. 이벤트 핸들러 등록 3: addEventListener (권장)

```js
const $btnListener = document.getElementById('btn-listener');
// 1번째 인자 : 이벤트 종류 (클릭, 더블클릭, 호버)
// 2번째 인자 : 이벤트 발생 시 동작시킬 함수
$btnListener.addEventListener('click', function() {
    alert('결제 완료!')
});

$btnListener.addEventListener('click', function() {
    alert('2번째 addEvent 동작!')
});
```

이번에는 알림이 **두 번** 떴다. 등록한 순서대로 둘 다 실행된다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant B as 브라우저
    participant H1 as 핸들러 1
    participant H2 as 핸들러 2
    Note over B: addEventListener로 click 핸들러 2개 등록
    U->>B: 결제하기 버튼 클릭
    B->>H1: 호출 (등록 순서 1)
    H1-->>U: alert('결제 완료!')
    B->>H2: 호출 (등록 순서 2)
    H2-->>U: alert('2번째 addEvent 동작!')
```

### 8. 이벤트 핸들러 제거

```js
const $btnRemove = document.getElementById('btn-remove');

const handleMouseOver = () => alert('결제 버튼에 마우스 호버!');

// 외부에 정의한 함수를 참조
$btnRemove.addEventListener('mouseover' , handleMouseOver);
// 조건에 따라서 이벤트를 제거해야 할 때 사용이 된다.
$btnRemove.removeEventListener('mouseover' , handleMouseOver);
```

등록하자마자 제거했으니 "쿠폰 받기"에 마우스를 올려도 아무 일도 안 일어난다. 실습 의도는 제거 문법 확인이고, 실제로는 주석처럼 `if`문 안에서 조건부로 쓴다.

핵심은 함수를 **변수에 담아 외부에 정의했다**는 점이다. `removeEventListener`는 등록할 때와 **같은 함수 참조**를 넘겨야 지워진다. 7번처럼 `addEventListener('click', function() {...})`로 익명 함수를 바로 넘기면 그 함수를 다시 가리킬 방법이 없어서 제거할 수 없다.

세 방식을 정리하면 이렇다.

| 항목 | 어트리뷰트 `onclick="..."` | 프로퍼티 `el.onclick = fn` | `addEventListener` |
|------|---------------------------|---------------------------|--------------------|
| 작성 위치 | HTML | JS | JS |
| 값 | 함수 호출문 (문자열) | 함수 참조 | 함수 참조 |
| 같은 이벤트에 여러 개 | 불가 | 불가 (덮어씀) | **가능 (순서대로 실행)** |
| 제거 | 속성 삭제 | `null` 할당 | `removeEventListener` (같은 참조 필요) |
| 실습 결과 | 알림 1번 | 두 번째 알림만 | 알림 2번 |

## 결과 (Result)

| 확인한 것 | 결과 |
|-----------|------|
| 중복 id에 `getElementById` | 첫 번째 `div`(본점)만 노란색 |
| `$snack` 안의 `li` + `Array.from` + `forEach` | 분식 3개만 빨간색 |
| `getElementsByClassName('menu')` | 6개 |
| `querySelector('.box')` | 2개 중 첫 번째만 초록색 |
| 프로퍼티 방식으로 2번 등록 | 알림 1번 (덮어쓰기) |
| `addEventListener`로 2번 등록 | 알림 2번 |

- 요소 취득 메서드 5개의 반환 타입(`Element` / `HTMLCollection` / `NodeList`)을 표로 나눴고, 배열 메서드를 쓰려면 `Array.from`이 필요한 이유를 알게 됐다.
- 이벤트 핸들러 등록 3가지 중 `addEventListener`가 권장되는 이유를 "여러 개 등록 가능 + 제거 가능" 두 가지로 정리했다.

## 더 학습하면 좋은 개념

- **이벤트 버블링과 캡처링** — 자식에서 난 이벤트가 부모로 전파되는 흐름. 4편의 `focusin`/`focusout`이 왜 폼에 한 번만 등록해도 되는지가 여기서 나온다.
- **이벤트 위임 (Event Delegation)** — 버블링을 이용해 `li` 여러 개 대신 부모 `ul` 하나에 핸들러를 다는 패턴. 메뉴 목록처럼 요소가 많을 때 쓴다.
- **live / static 컬렉션** — `HTMLCollection`은 DOM이 바뀌면 자동으로 갱신되고 `querySelectorAll`의 `NodeList`는 그렇지 않다. 반복문 안에서 요소를 지울 때 버그가 나는 원인이다.
- **script 위치와 `defer`, `DOMContentLoaded`** — 이번 실습은 `<script>`를 `body` 맨 끝에 둬서 요소가 이미 있었다. `head`에 두면 `null`이 나오는데, 이를 해결하는 방법들이다.
- **addEventListener의 옵션 (`once`, `passive`)** — 한 번만 실행되는 핸들러는 `removeEventListener` 없이 `{ once: true }`로 처리할 수 있다.

## 참고 자료

- [MDN - Document.getElementById()](https://developer.mozilla.org/ko/docs/Web/API/Document/getElementById)
- [MDN - Element.getElementsByTagName()](https://developer.mozilla.org/ko/docs/Web/API/Element/getElementsByTagName)
- [MDN - Document.getElementsByClassName()](https://developer.mozilla.org/ko/docs/Web/API/Document/getElementsByClassName)
- [MDN - Document.querySelector()](https://developer.mozilla.org/ko/docs/Web/API/Document/querySelector)
- [MDN - HTMLCollection](https://developer.mozilla.org/ko/docs/Web/API/HTMLCollection)
- [MDN - NodeList](https://developer.mozilla.org/ko/docs/Web/API/NodeList)
- [MDN - Array.from()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/from)
- [MDN - EventTarget.addEventListener()](https://developer.mozilla.org/ko/docs/Web/API/EventTarget/addEventListener)
- [MDN - EventTarget.removeEventListener()](https://developer.mozilla.org/ko/docs/Web/API/EventTarget/removeEventListener)
- [MDN - 이벤트 입문](https://developer.mozilla.org/ko/docs/Learn/JavaScript/Building_blocks/Events)
