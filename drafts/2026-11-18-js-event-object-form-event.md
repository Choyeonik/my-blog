---
title: "클릭한 위치와 입력한 글자 수는 어디서 올까: 이벤트 객체, this, 폼 이벤트"
category: Learned
description: "11_JavaScript 02_Web 실습 4편. 이벤트 객체로 클릭 좌표를 읽고, 이벤트 핸들러 안의 this를 확인하고, 주문서 폼에서 focus/blur와 focusin/focusout, change와 input의 차이, submit 검증까지 실습했다."
date: 2026-11-18
---

## 들어가며 (Situation)

11_JavaScript 강의 `02_Web` 실습 4편이다. 3편에서 요소를 가져오고 핸들러를 등록하는 방법을 봤고, 이번에는 핸들러 **안에서** 쓸 수 있는 정보와 폼 전용 이벤트를 실습했다.

| 편 | 다룬 것 |
|----|---------|
| 1~2편 | JS 문법 |
| 3편 | DOM 요소 취득, 이벤트 핸들러 등록 3가지 |
| **4편 (이 글)** | `02_event-object.html`, `03_form-event.html` |
| 5~6편 | 비동기 |

예제는 배달 위치를 찍는 지도와, 분식집 주문서·맛집 검색 폼이다.

## 문제 상황 (Task)

3편의 핸들러는 "버튼이 눌렸다"는 사실만 알았다. 실제 화면을 만들려면 더 많은 정보가 필요하다.

- 사용자가 **어디를** 클릭했는가? (좌표)
- **어떤 요소에서** 이벤트가 났는가? (같은 핸들러를 여러 버튼이 공유할 때)
- 입력칸에 **무엇을** 썼는가, 언제 다 썼는가?
- 폼을 서버로 보내기 **전에** 막을 수 있는가?

## 해결 과정 (Action)

### 1. 이벤트 객체로 클릭 좌표 읽기

> 이벤트를 등록하게 되면 내부적으로 이벤트 객체가 생기게 된다. 이벤트 객체는 매개변수로 전달 받을 수 있으며, 해당 값을 참조하거나 변경하거나 제거할 수 있게 된다.

```js
const $msg = document.querySelector('.message');

function showCoords(e) {
    console.log(e);
    $msg.textContent = `배달 위치 : ${e.clientX} , ${e.clientY}`;
}

// html 전역에 onClick 이벤트 등록
document.onclick = showCoords;
```

`showCoords`를 직접 부른 적이 없는데 `e`에 값이 들어온다. 브라우저가 클릭 정보를 담은 `PointerEvent`(마우스 클릭은 `MouseEvent` 계열) 객체를 만들어 첫 번째 인자로 넘겨주기 때문이다. `clientX`, `clientY`는 브라우저 화면(뷰포트) 왼쪽 위 기준 좌표다. `document` 전체에 걸었으니 페이지 어디를 눌러도 메시지가 바뀐다.

지도 영역에는 어트리뷰트 방식으로 걸었다.

```html
<div class="map" onmouseover="showMapCoords(event)">
    지도 영역 내부를 클릭해 보세요!
</div>
```

```js
const $map = document.querySelector('.map');

function showMapCoords(e) {
    $map.textContent = `지도 : ${e.clientX} , ${e.clientY}`;
}
```

어트리뷰트 방식에서는 `event`라는 이름으로 이벤트 객체를 넘겨야 한다. 이 이름은 브라우저가 정해둔 것이라 다른 이름으로 바꾸면 안 된다.

안내 문구는 "클릭해 보세요"인데 실제로는 `onmouseover`로 등록했다. 그래서 지도 위에 마우스가 **들어올 때마다** 좌표가 바뀌고, 클릭하면 `document.onclick`이 받아서 위쪽 메시지가 바뀐다.


### 2. 이벤트 핸들러 안의 this

```html
<button onclick="handleClick1()">떡볶이</button>
<button onclick="handleClick2(this)">순대</button>
```

```js
function handleClick1() {
    // 일반 함수 내부에서 this 를 출력하게 되면
    // 전역 객체인 window 객체를 반환한다.
    console.log(this);
}

function handleClick2(btn) {
    // 함수 호출 시 this 를 전달해주게 되면
    // 이벤트를 가지고 있는 DOM 요소를 반환한다.
    console.log('click2' , btn);
}
```

| 버튼 | 콘솔 출력 | 이유 |
|------|-----------|------|
| 떡볶이 | `window` | `handleClick1()`은 그냥 일반 함수 호출이라 `this`가 전역 객체 |
| 순대 | `<button>순대</button>` | 어트리뷰트 안의 `this`는 그 버튼. 그걸 인자로 넘겼다 |

어트리뷰트 값(`handleClick2(this)`)은 버튼에 붙은 핸들러 함수 안에서 실행되므로 거기서의 `this`는 버튼이다. 하지만 그 안에서 다시 부른 `handleClick1()`은 별개의 일반 함수 호출이라 `this`가 버튼을 따라가지 않는다.

> 이벤트 함수에서 this 는 이벤트 대상 DOM 요소의 정보를 가지게 된다. 따라서 이벤트 발생 시 해당 DOM 을 없애거나 추가적인 동작을 더 추가하고자 하면 this 를 활용해서 작업을 할 수 있게 된다.

HTML에는 "이벤트 핸들러 프로퍼티, addEventListener"(김밥·라면)와 "화살표 함수"(튀김·어묵) 버튼 네 개도 있는데, 스크립트에는 이 버튼들의 핸들러가 없다. MDN 기준으로 결과만 정리하면 이렇다.

| 등록 방식 | 핸들러 안의 `this` |
|-----------|-------------------|
| `el.onclick = function() {}` | `el` (이벤트를 등록한 요소) |
| `el.addEventListener('click', function() {})` | `el` |
| `el.addEventListener('click', () => {})` | 바깥 스코프의 `this` (여기선 `window`) |

화살표 함수는 자기만의 `this`가 없어서 버튼을 가리키지 않는다. 그래서 화살표 함수 핸들러에서는 `this` 대신 `e.currentTarget`을 쓴다.


### 3. 폼 요소 값 읽고 바꾸기

`03_form-event.html`의 주문서는 텍스트, 라디오, 셀렉트, 텍스트에어리어로 구성된다.

```js
// 문서 내 모든 form들을 HTMLCollection 타입으로 반환
console.log(document.forms);
console.log(document.forms.orderForm); // name 속성 값
console.log(document.forms[0]); // 인덱스 값

const $form = document.forms.orderForm;
console.log($form.elements);   // HTMLFormControlsCollection
```

3편처럼 `querySelector`를 쓰지 않고, 폼은 `name` 속성으로 바로 접근했다. `document.forms.orderForm`, `$form.username`처럼 쓴다.

```js
const $username = $form.username;
$username.value = '김코틀린';

const $payment = $form.payment;
console.log(`$form.payment[1].checked : ${$payment[1].checked}`);  // false
$payment[1].checked = true;   // 현금 선택

const $menu = $form.menu;
$menu.options[2].selected = true;   // 튀김
$menu.selectedIndex = 3;            // 김밥
$menu.value = 'ramen';              // 라면

const $request = $form.request;
$request.value = '단무지 많이 주세요!';
```

| 요소 | 읽기/쓰기 속성 | 실습 결과 |
|------|----------------|-----------|
| `input[type=text]`, `textarea` | `.value` | 김자바 → 김코틀린, 요청사항 변경 |
| `input[type=radio]` | `.checked` | 같은 `name`이라 `$payment[1]`처럼 인덱스로 접근. 카드 → 현금 |
| `select` | `.options[i].selected`, `.selectedIndex`, `.value` | 튀김 → 김밥 → 라면. 마지막 줄이 이겨서 **라면**이 선택됨 |

`select`를 세 가지 방법으로 연달아 바꿨는데 화면에는 마지막 값(라면)만 남는다. 세 방법이 같은 상태를 바꾼다는 걸 확인한 셈이다.

### 4. focus/blur vs focusin/focusout

```js
// focus, blur : 주문자 입력칸에만
$username.onfocus = (e) => {
    e.target.classList.toggle('lightgray');
};
$username.onblur = (e) => {
    e.target.classList.toggle('lightgray');
};

// focusin, focusout : form 하나에만 등록
$form.addEventListener('focusin', (e) => e.target.classList.add('focused'));
$form.addEventListener('focusout', (e) => e.target.classList.remove('focused'));
```

`focus`는 주문자 칸에 직접 걸었고, `focusin`은 **폼**에 한 번만 걸었다. 그런데 결제 수단, 메뉴, 요청사항 어느 칸을 눌러도 노란 점선 테두리가 생긴다.

```mermaid
flowchart BT
    A["textarea#request에서 focusin 발생"] -->|버블링| B["form#orderForm"]
    B --> C["폼에 등록한 핸들러 실행"]
    C --> D["e.target = textarea → 테두리 추가"]
    E["input#username에서 focus 발생"] -.->|버블링 안 됨| B
```

| 이벤트 | 버블링 | 등록 위치 | 실습 |
|--------|--------|-----------|------|
| `focus` / `blur` | X | 입력 요소 자신 | 주문자 칸 회색 배경 |
| `focusin` / `focusout` | O | 부모(폼)에 한 번 | 모든 칸 노란 점선 |

버블링되니까 이벤트는 폼의 핸들러에서 처리되지만, `e.target`은 실제로 포커스를 받은 칸을 가리킨다. 그래서 `e.target.classList`로 그 칸에만 스타일을 줄 수 있다. 핸들러를 화살표 함수로 썼기 때문에 2번에서 본 것처럼 `this` 대신 `e.target`을 써야 했다.

### 5. change vs input: 요청사항 글자 수 세기

```js
$menu.addEventListener('change', () => alert('메뉴 변경!'));
$request.addEventListener('change', () => alert('요청사항 변경!'));

$request.addEventListener('input', (e) => {
    let len = e.target.value.trim().length;
    $form.querySelector('span').textContent = len;
});
```

| 이벤트 | 발생 시점 | 실습 |
|--------|-----------|------|
| `change` (select) | 선택을 바꾼 직후 | 메뉴 고르자마자 알림 |
| `change` (textarea) | 내용을 바꾸고 **포커스를 잃을 때** | 다 쓰고 다른 곳을 눌러야 알림 |
| `input` | 값이 바뀔 **때마다** (키보드, 붙여넣기, 음성 입력 모두) | 한 글자마다 `0/200자`의 숫자가 바뀜 |

글자 수처럼 실시간으로 보여줄 건 `input`, "다 입력했을 때" 한 번 검사할 건 `change`가 맞다. `trim()`을 붙여서 앞뒤 공백은 글자 수에 넣지 않았다.

처음 로드할 때는 `0`으로 보이다가 한 글자라도 입력해야 실제 글자 수가 나온다. 스크립트가 `textarea`의 기본값을 바꿔도 `input` 이벤트는 사용자 입력에만 반응하기 때문이다.

### 6. submit: 빈 검색어 막기

```html
<form method="GET" action="https://search.naver.com/search.naver" name="search">
    <input type="text" name="query" placeholder="검색할 메뉴를 입력하세요 (예: 강남 떡볶이)">
    <button type="submit">네이버에서 맛집 검색하기</button>
</form>
```

```js
const $searchForm = document.forms.search;

$searchForm.onsubmit = function() {
    let keyword = this.querySelector('input[name=query]').value;

    if(!keyword) {
        alert('검색할 메뉴를 입력하지 않았습니다!');
        return false;   // 폼 전송 취소 (addEventListener 방식에서는 e.preventDefault() 사용)
    }
};
```

```mermaid
flowchart LR
    A[검색 버튼 클릭 / Enter] --> B[submit 이벤트]
    B --> C{keyword 비었나?}
    C -->|Yes| D[alert + return false]
    D --> E[전송 취소, 페이지 그대로]
    C -->|No| F[네이버 검색으로 GET 이동]
```

여기서는 `function()`으로 썼기 때문에 `this`가 폼이다. `this.querySelector`로 폼 안의 입력칸을 찾았다. 3편의 `querySelector`를 `document`가 아닌 폼에서 부른 것이다.

`return false`로 막는 건 **프로퍼티 방식(`onsubmit`)에서만** 통한다. `addEventListener`로 등록한 핸들러는 반환값을 무시하므로 `e.preventDefault()`를 불러야 한다. 주석에 이 차이를 같이 적어두었다.

## 결과 (Result)

| 과제 | 사용한 것 | 결과 |
|------|-----------|------|
| 클릭 좌표 | 이벤트 객체 `e.clientX/Y` | 클릭할 때마다 배달 위치 표시 |
| 어떤 요소인지 | `this`, `e.target` | 일반 함수 `this` = window, 어트리뷰트 `this` = 버튼 |
| 모든 입력칸 강조 | `focusin` 핸들러 **1개** | 입력 요소 4종 전부 적용 |
| 실시간 글자 수 | `input` 이벤트 | 한 글자마다 갱신 |
| 빈 검색 막기 | `onsubmit` + `return false` | 빈 값이면 전송 안 됨 |

- 버블링되는 `focusin` 덕분에 입력칸마다 핸들러를 다는 대신 폼에 하나만 달았다.
- `change`와 `input`의 차이를 발생 시점으로 표에 정리했다.
- 폼 전송 취소 방법이 등록 방식에 따라 다르다는 걸(`return false` vs `preventDefault`) 기록했다.

## 더 학습하면 좋은 개념

- **e.target vs e.currentTarget** — `target`은 실제로 이벤트가 난 요소, `currentTarget`은 핸들러를 등록한 요소다. `focusin`을 폼에 걸었을 때 둘이 달라진다.
- **이벤트 위임 (Event Delegation)** — `focusin`을 폼에 한 번 건 것이 바로 이 패턴이다. 목록이 동적으로 늘어나는 화면에서 특히 유용하다.
- **HTML 폼 검증 (`required`, `pattern`)과 Constraint Validation API** — 빈 값 검사 정도는 JS 없이 HTML 속성만으로도 된다. JS 검증과 언제 나눠 쓸지 알아두면 좋다.
- **FormData** — 폼 값을 하나씩 `.value`로 읽지 않고 한 번에 모은다. 6편의 `fetch`로 서버에 보낼 때 같이 쓴다.
- **디바운스(Debounce)** — `input` 이벤트는 한 글자마다 발생한다. 검색 자동완성처럼 서버를 부를 때는 호출 횟수를 줄이는 기법이 필요하다.

## 참고 자료

- [MDN - Event](https://developer.mozilla.org/ko/docs/Web/API/Event)
- [MDN - MouseEvent.clientX](https://developer.mozilla.org/ko/docs/Web/API/MouseEvent/clientX)
- [MDN - this](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/this)
- [MDN - Event.currentTarget](https://developer.mozilla.org/ko/docs/Web/API/Event/currentTarget)
- [MDN - Document.forms](https://developer.mozilla.org/ko/docs/Web/API/Document/forms)
- [MDN - HTMLFormElement.elements](https://developer.mozilla.org/ko/docs/Web/API/HTMLFormElement/elements)
- [MDN - focusin 이벤트](https://developer.mozilla.org/en-US/docs/Web/API/Element/focusin_event)
- [MDN - change 이벤트](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/change_event)
- [MDN - input 이벤트](https://developer.mozilla.org/en-US/docs/Web/API/Element/input_event)
- [MDN - submit 이벤트](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event)
- [MDN - Event.preventDefault()](https://developer.mozilla.org/ko/docs/Web/API/Event/preventDefault)
