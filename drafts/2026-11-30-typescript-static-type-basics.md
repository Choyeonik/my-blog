---
title: "10 + '20'이 1020이 되지 않게: TypeScript 정적 타입, 타입 추론, any와 unknown"
category: Learned
description: "13_Next 실습 1편. JS의 동적 타입이 만드는 실행 시점 버그를 TypeScript로 컴파일 시점에 잡아내는 과정을 정리했다. tsconfig 설정, 타입 주석과 추론, 배열·튜플·객체 타입, 함수 타입, any와 unknown의 차이까지."
date: 2026-11-30
---

## 들어가며 (Situation)

12_React를 마치고 13_Next 강의에 들어왔다. Next.js를 TypeScript로 쓰기 때문에, 첫 폴더 `01_typescript`에서 TS 문법부터 실습했다. 강의 폴더가 크게 두 개라 세 편으로 나눴다.

| 편 | 다룬 것 |
|----|---------|
| **1편 (이 글)** | `00_intro/hello.ts`, `01_type/01_basic-type.ts`, `02_function-type.ts`, `tsconfig.json` |
| 2편 | `02_alias`, `03_union-intersection`, `04_generic` |
| 3편 | `02_Next` — Next.js 프로젝트 생성, App Router 파일 기반 라우팅 |

11_JavaScript 1편 "자바스크립트 변수엔 왜 타입이 없을까"에서 JS가 동적 타입이라는 걸 정리했었다. 이번에는 그 동적 타입이 왜 문제가 되는지, TS가 그걸 어떻게 막는지를 코드로 확인했다.

## 문제 상황 (Task)

`hello.ts`의 첫 코드다. 매개변수 타입을 `any`로 두면 JS와 똑같이 동작한다.

```ts
function js(a: any , b: any) {
    return a + b
}

console.log('js 방식의 문제 :' , js(10 , '20'));
```

출력은 `30`이 아니라 `1020`이다. `+`의 한쪽이 문자열이면 숫자를 문자열로 바꿔 이어 붙이기 때문이다. 에러도 안 나고 경고도 없다. 덧셈 함수에 문자열이 들어간 걸 **실행 결과를 눈으로 보고 나서야** 알 수 있다.

실습 주석에 이렇게 정리했다.

> JS 는 "동적타입" 언어이다. (변수에 어떤 자료형이던 들어갈 수 있다.)
> TS 는 "정적타입" 언어이다. (변수에 지정한 자료형만 들어갈 수 있다.)

Java를 배울 때는 `int a`에 문자열을 넣으면 컴파일이 안 됐다. JS에서도 그런 검사를 실행 전에 받고 싶었다.

## 해결 과정 (Action)

### 1. TS는 실행되지 않는다: tsc와 tsconfig

먼저 알아야 했던 건 TS 파일은 그대로 실행되지 않는다는 점이다.

> 브라우저와 node.js는 해당 언어를 이해하지 못하기 때문에 tsc (typescript compiler) 를 통해서 TS -> JS 로 번역 후 사용하게 된다.

```mermaid
flowchart LR
    A["hello.ts<br/>(타입 문법 포함)"] --> B{"tsc 타입 검사"}
    B -->|"타입 오류"| C["컴파일 에러<br/>실행 전에 멈춤"]
    B -->|"통과"| D["hello.js<br/>(타입이 지워진 JS)"]
    D --> E["node / 브라우저에서 실행"]
```

중요한 건 **타입은 변환 과정에서 전부 지워진다**는 점이다. 실행되는 건 결국 JS이고, 타입은 실행 전 검사에만 쓰인다.

컴파일러 설정은 `tsconfig.json`에 한다. `npx tsc --init`으로 만들면 옵션이 수십 개 나오는데, 실습에서는 필요한 것만 남겼다.

| 옵션 | 값 | 의미 |
|------|----|------|
| `target` | `es2022` | 변환 결과 JS의 문법 버전 |
| `module` | `nodenext` | import/export 방식을 Node.js 기준으로 |
| `moduleDetection` | `force` | 모든 파일을 독립 모듈로 취급 → 파일끼리 변수 이름이 겹쳐도 에러 X |
| `rootDir` / `outDir` | `./` / `./dist` | `.ts` 원본 위치 / 변환된 `.js` 위치 |
| `strict` | `true` | 엄격한 검사 (null 체크, 암묵적 any 금지 등) |
| `types` | `["node"]` | `@types/node`의 타입(`console`, `process` 등) 사용 |
| `skipLibCheck` | `true` | `node_modules` 안의 타입 파일 검사 생략 |

`moduleDetection: force`가 실습에서 특히 필요했다. 챕터마다 `user`, `User` 같은 이름을 계속 다시 쓰는데, import/export가 없는 `.ts` 파일은 기본적으로 전역 스크립트로 취급돼서 다른 파일의 같은 이름과 충돌한다. 이 옵션으로 파일마다 스코프를 분리했다([TSConfig - moduleDetection](https://www.typescriptlang.org/tsconfig/#moduleDetection)).

`package.json`의 devDependencies에는 `typescript`와 함께 `tsx`가 있다. `tsx`는 `.ts` 파일을 따로 컴파일하지 않고 바로 실행해 주는 도구다.

<!-- TODO: 실습 파일을 실행한 명령어 확인 (npx tsx 00_intro/hello.ts 인지, npx tsc 후 node dist/... 인지) -->

### 2. 같은 함수를 타입을 붙여서

```ts
// 변수 : 자료형
// func 함수명() : 반환타입 {}
function ts(a: number , b: number ) : number {
    return a + b;
}

//typescript 는 컴파일 시점에 자료형 검사를 실행하여 오류를 발생시킨다. 
// console.log('ts 의 장점 : ', ts(10 , '20') );
console.log('ts 의 장점 : ', ts(10 , 20) );
```

주석 처리한 `ts(10 , '20')`이 시행착오의 흔적이다. 이 줄을 살리면 에디터에 바로 빨간 줄이 생긴다.

```text
Argument of type 'string' is not assignable to parameter of type 'number'.
```

`js(10, '20')`은 실행해야 `1020`인 걸 알았는데, `ts(10, '20')`은 **실행하기 전에** 막혔다. 이게 TS를 쓰는 이유의 전부라고 봐도 된다.

| | `js(a: any, b: any)` | `ts(a: number, b: number)` |
|---|---|---|
| `(10, '20')` 호출 | 실행됨, 결과 `1020` | 컴파일 에러 |
| 버그를 아는 시점 | 실행 후 결과를 보고 | 코드 작성 중 (에디터) |
| 함수만 보고 알 수 있는 것 | 아무거나 받음 | 숫자 두 개 받아서 숫자 반환 |

마지막 줄도 실습 주석에 적은 장점이다.

> 협업 시 다른 사람이 작성 한 코드의 문맥을 이해하기 쉬워진다.

### 3. 타입 주석과 타입 추론

`01_basic-type.ts`는 타입을 붙이는 두 방식으로 시작한다.

```ts
let name : string = 'raccoon';
// age 뒤에 : number 작성하진 않았지만, ts 가 알아서
// 타입을 대입 연산자 뒤에 있는 값을 통해 타입을 추론한다.
let age = 20;
```

`age`에는 타입을 안 썼지만 TS는 `number`로 정한다. 이후 `age = '스무 살'`을 넣으면 에러다. 초기값이 있으면 굳이 타입을 쓰지 않아도 된다는 것이고, 공식 핸드북도 추론이 되는 곳에는 타입 주석을 생략하는 걸 권한다([TS Handbook - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-annotations-on-variables)).

### 4. 배열, 튜플, 객체 타입

```ts
// 배열
// - 타입[]
// - Array<타입>    : 제네릭 형태로 작성할 수 있다
let scores : number[] = [10 , 20 , 30];
let scores2 : Array<number> = [10 , 20 , 30];

// 튜플
// 길이와 각 위치의 타입이 고정이 된 배열이다.
let person : [string , number] = ['raccoon' , 20];
```

`number[]`와 `Array<number>`는 같은 타입이다. 꺾쇠 `<>` 문법이 2편의 제네릭으로 이어진다.

튜플은 Java에 없는 개념이라 표로 정리했다.

| | 배열 `number[]` | 튜플 `[string, number]` |
|---|---|---|
| 길이 | 자유 | 고정 (2개) |
| 각 위치 타입 | 전부 같음 | 위치마다 정해짐 (0번 string, 1번 number) |
| 쓰는 곳 | 같은 종류 값 목록 | 짝으로 다니는 값 (예: React `useState`의 `[값, setter]`) |

객체 타입에서는 속성 수식어 두 개를 썼다.

```ts
// 속성명? : 선택 속성(있어도 되고, 없어도 된다.)
// readonly : 읽기 전용 속성
let menu : {
    // 읽기 전용 -> 즉 함부로 값을 수정할 수 없다.
    readonly id : number,
    name : string
    // 입력을 할 수도 있고, 안할 수도 있다.
    email? : string
} = {id : 1 , name : 'raccoon'};

// menu.id = 2; 수정 불가
// menu.price = 2000; 정의하지 않은 속성은 추가할 수 없다.
```

`email`이 없어도 통과하고, `id`를 바꾸거나 정의에 없는 `price`를 추가하면 에러다. JS 객체는 아무 때나 속성을 넣고 바꿀 수 있었는데, TS에서는 **객체의 모양이 타입으로 고정**된다.

### 5. 함수 타입: 매개변수와 반환 타입

```ts
function add(a : number , b : number) : string {
    return "a + b 의 결과 : " + (a + b);
}

const multiply = (a : number , b : number) : void => console.log(a * b);
```

`add`는 숫자를 받아 **문자열**을 반환한다. 반환 타입을 `string`으로 적었으니, 실수로 `return a + b`만 쓰면 에러가 난다. 함수 선언부만 보고 무엇을 돌려받는지 알 수 있다.

`multiply`는 출력만 하고 돌려주는 값이 없어서 `void`다. 화살표 함수에서는 매개변수 괄호 뒤, `=>` 앞에 반환 타입을 쓴다.

### 6. any와 unknown: 둘 다 아무거나 받는데

마지막으로 "어떤 값이든 들어갈 수 있는" 타입 두 개를 비교했다.

```ts
let test : any = 'hi';
test = 20; // any 는 어떠한 자료형이 와도 된다.
console.log(test.toUpperCase()); // 대문자 변환 메서드
// 위 출력 구문을 실행하면 컴파일 시점에는 에러가 발생하지 않지만
// 실행 시점(런타임 시점)에 에러가 발생하게 된다.
```

`test`에는 지금 숫자 `20`이 들어 있는데 문자열 메서드 `toUpperCase()`를 호출했다. `any`는 검사를 포기하는 타입이라 컴파일은 통과하고, 실행하면 `TypeError: test.toUpperCase is not a function`이 난다. 1번의 `js(10, '20')`과 같은 상황으로 돌아간 것이다.

```ts
let test2 : unknown = 'hi';

//unknown 변수를 사용할 때 타입을 확인하지 않으면 컴파일 에러 발생
if(typeof test2 === 'string') {
    // 해당 구역은 test2 가 string 이라는 것이 확실하다.
    console.log(test2.toUpperCase()); // 대문자 변환 메서드
}
```

`unknown`도 아무 값이나 받는다. 대신 **쓰기 전에 무슨 타입인지 확인**해야 한다. `if (typeof test2 === 'string')` 블록 안에서는 TS가 `test2`를 `string`으로 좁혀 준다. 이걸 **타입 좁히기(narrowing)**라고 한다([TS Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)).

| | `any` | `unknown` |
|---|---|---|
| 아무 값 대입 | 가능 | 가능 |
| 바로 메서드 호출 | 가능 (검사 안 함) | 컴파일 에러 |
| 사용 조건 | 없음 | `typeof` 등으로 타입 확인 후 |
| 버그를 아는 시점 | 실행 시 | 컴파일 시 |
| 쓰는 곳 | 되도록 쓰지 않음 | 외부 API 응답, `JSON.parse` 결과처럼 타입을 미리 알 수 없는 값 |

실습 주석에 `unknown`을 "안전한 any"라고 적었다. 3편 Next.js 코드에서도 `fetch` 응답처럼 바깥에서 오는 값을 다룰 때 이 구분이 다시 나온다.

## 결과 (Result)

| 같은 실수 | JS / `any` | TS 타입 지정 / `unknown` |
|-----------|-----------|--------------------------|
| 덧셈 함수에 문자열 전달 | `1020` 출력 (조용히 틀림) | 컴파일 에러 |
| 숫자에 `toUpperCase()` | 실행 중 `TypeError` | 컴파일 에러 (타입 확인 강제) |
| 객체에 없는 속성 추가 | 그냥 추가됨 | 컴파일 에러 |
| `readonly` 값 수정 | - | 컴파일 에러 |

- 실습에서 확인한 버그 4종류가 모두 **실행 전**으로 앞당겨졌다. 결과를 눈으로 보고 찾던 버그를 에디터의 빨간 줄로 찾게 됐다.
- 타입은 실행 결과에 아무 영향이 없고, 변환하면 지워진다. TS는 새로운 언어라기보다 JS 위에 얹은 검사기에 가깝다.
- `any`를 쓰는 순간 TS의 장점이 사라진다. 타입을 모를 때는 `any` 대신 `unknown` + 타입 확인으로 쓴다.

<!-- TODO: 실습하면서 실제로 빨간 줄(컴파일 에러)을 보고 고친 경험이나, Java 타입과 비교해서 헷갈렸던 점이 있으면 한두 줄 -->

## 더 학습하면 좋은 개념

- **구조적 타이핑 (Structural Typing)** — TS는 Java처럼 클래스 이름이 아니라 **객체의 모양**이 같으면 같은 타입으로 본다. Java에서 넘어오면 가장 먼저 부딪히는 차이다.
- **strict 모드의 세부 옵션** — `strictNullChecks`, `noImplicitAny` 등. `strict: true` 하나가 무엇을 켜는지 알면 에러 메시지가 이해된다.
- **타입 가드와 사용자 정의 타입 가드** — `typeof` 외에 `instanceof`, `in`, `value is Type` 반환 함수로 `unknown`을 좁히는 방법.
- **`never` 타입** — 절대 값이 나올 수 없는 타입. 3편의 Next.js `notFound()`가 이 타입을 반환해서 타입 좁히기가 된다.

## 참고 자료

- [TypeScript 공식 문서 - The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
- [TypeScript 공식 문서 - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript 공식 문서 - Object Types (readonly, optional)](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [TypeScript 공식 문서 - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript 공식 문서 - TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [MDN - 덧셈 연산자 (+)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Addition)
