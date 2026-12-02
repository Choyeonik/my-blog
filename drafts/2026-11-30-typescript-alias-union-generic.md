---
title: "같은 객체 타입을 열 번 쓰지 않으려면: TypeScript 타입 별칭, 유니온과 인터섹션, 제네릭"
category: Learned
description: "13_Next 실습 2편. 반복되는 객체 타입을 type 별칭으로 묶고, null일 수도 있는 값을 유니온으로, 여러 타입을 합친 값을 인터섹션으로 표현한 뒤, 어떤 타입이든 받는 함수를 제네릭으로 만들었다."
date: 2026-11-30
---

## 들어가며 (Situation)

13_Next 강의 `01_typescript` 실습의 뒷부분이다.

| 편 | 다룬 것 |
|----|---------|
| 1편 | 정적 타입, tsconfig, 타입 추론, 객체·함수 타입, any와 unknown |
| **2편 (이 글)** | `02_alias/01_type-alias.ts`, `03_union-intersection/01_union.ts`, `02_intersection.ts`, `04_generic/01_generic.ts` |
| 3편 | Next.js 프로젝트 생성, App Router 파일 기반 라우팅 |

1편에서는 변수 하나, 함수 하나에 타입을 붙였다. 이번에는 그 타입을 **재사용하고 조합하는** 방법이다.

## 문제 상황 (Task)

1편의 객체 타입은 변수 선언 자리에 바로 썼다.

```ts
let menu : {
    readonly id : number,
    name : string
    email? : string
} = {id : 1 , name : 'raccoon'};
```

변수 하나면 괜찮은데, 같은 모양의 사용자 객체를 여러 곳에서 쓰면 문제가 된다. `02_alias` 실습 주석에 정리한 문제다.

> - 같은 구조를 여러 곳에서 사용할 때 반복 작성
> - 구조가 변경되면 모든 곳을 찾아서 수정해야 한다.

여기에 실제 화면을 만들 때 자주 나오는 경우가 더 있었다.

- 로그인한 사용자는 **있을 수도, 없을 수도** 있다. 타입 하나로 어떻게 표현하나?
- "사람"이면서 동시에 "학생"인 객체는?
- 배열의 첫 번째 값을 꺼내는 함수를 숫자 배열용, 회원 배열용으로 따로 만들어야 하나?

## 해결 과정 (Action)

### 1. type 별칭: 객체 모양에 이름 붙이기

```ts
type User = {
    id : number,
    name : string,
    age : number
}

/*
    여러 곳에서 사용될 수 있는 구조를 미리 type 으로
    선언을 해둔 뒤, 사용되는 변수에 별칭으로 타입 주석을
    작성한다. == Java 에서의 DTO 같은 역할
*/

const user1 : User = {id : 1 , name : 'raccoon' , age : 20};
const user2 : User = {id : 2 , name : 'tiger' , age : 40};
```

`type 이름 = 타입` 형태로 이름을 붙여 두고, 변수에는 `: User`만 쓴다. 구조가 바뀌면 `type User` 한 곳만 고치면 된다.

주석에 "Java의 DTO 같은 역할"이라고 적었는데, 한 가지 차이가 있다. Java DTO는 클래스라서 실행 중에도 존재하고 `new`로 만든다. TS의 `type`은 1편에서 본 것처럼 **컴파일하면 지워진다**. 데이터를 담는 그릇이 아니라 "이 객체는 이런 모양이어야 한다"는 검사 규칙에 가깝다.

| | Java DTO | TS `type` |
|---|---|---|
| 정체 | 클래스 | 타입 이름 (별칭) |
| 실행 중 존재 | O | X (컴파일 시 제거) |
| 객체 생성 | `new UserDTO(...)` | 객체 리터럴 `{...}`을 바로 대입 |
| 같은 타입 판단 | 클래스 이름 | 속성 모양 (구조적 타이핑) |

### 2. 유니온 `|`: 이거나 저거나

```ts
/*
    union : 합치기 (|)
    A | B : "A 이거나 B" 인 타입을 허용한다
 */

let id : string | number | boolean;
id = 1;
id = 'user01';
id = true;
```

세 타입 중 무엇이든 들어간다. 1편의 `any`와 다른 점은 **나열한 타입만** 허용한다는 것이다. `id = null`이나 `id = {}`는 에러다.

실습에서 강조한 건 `null`과 같이 쓰는 경우였다.

```ts
// 많이 쓰이는 구조 : null 과 union
// 값이 없을 수도 있는 경우에 사용된다.

type User = {id : number , name : string};

// 로그인이 되어있으면 user.name 으로 사용자 이름 출력
// 로그인이 안 되어 있으면 로그인이 필요합니다 출력
function printUserName(user : User | null) : void {

    if(user === null) {
        console.log('로그인 좀 해주세요~');
        return;
    }

    console.log(`${user.name} 님 환영합니다~`);
}

let loginUser : User | null = null;
printUserName(loginUser);
loginUser = {id : 1, name : 'raccoon'};
printUserName(loginUser);
```

`if (user === null)` 검사 없이 바로 `user.name`을 쓰면 `'user' is possibly 'null'` 에러가 난다. 1편 tsconfig의 `strict: true`가 켜는 `strictNullChecks` 때문이다. Java에서 실행 중에 만나던 `NullPointerException`을 컴파일 단계에서 막아 주는 셈이다.

1편 `unknown`에서 본 **타입 좁히기**가 여기서도 동작한다. `null`이면 `return`하고 끝나니, 그 아래 줄에서 TS는 `user`를 `User`로 확정한다.

```mermaid
flowchart TD
    A["user : User | null"] --> B{"user === null ?"}
    B -->|Yes| C["'로그인 좀 해주세요~'<br/>return"]
    B -->|No| D["여기서부터 user : User<br/>user.name 사용 가능"]
```

### 3. 인터섹션 `&`: 이면서 동시에

```ts
/*
    intersection (&)

    A & B : "A 이면서 동시에 B" 인 타입을 의미한다.
    - 여러 타입을 하나로 합쳐서 , 모든 타입의 속성을
    - 전부 가진 새로운 타입을 만들 때 사용된다.
*/

type Person = {
    name : string,
    age : number
}

type Student = {
    school : string,
    salary : number
}

type StudentPerson = Person & Student;

const sp : StudentPerson = 
    {name : "홍길동" , age: 20 , school : "한국대" , salary: 300000};  // 블로그용으로 이름·학교 바꿈
```

`StudentPerson`은 네 속성을 **모두** 가져야 한다. 하나라도 빠지면 에러다.

이름만 보면 헷갈리기 쉽다. 유니온(합집합)인데 바로 쓸 수 있는 속성은 줄어들고, 인터섹션(교집합)인데 필요한 속성은 늘어난다. 속성이 아니라 **값의 집합**으로 생각하면 정리된다.

| | 유니온 `A \| B` | 인터섹션 `A & B` |
|---|---|---|
| 뜻 | A **이거나** B | A **이면서** B |
| 허용되는 값 | A인 값 + B인 값 (범위가 넓어짐) | A 조건과 B 조건을 둘 다 만족하는 값 (범위가 좁아짐) |
| 객체에서 필요한 속성 | 공통 속성만 바로 사용 가능 | 양쪽 속성 전부 필요 |
| 대표 용도 | `User \| null`, `string \| number` | 타입 합치기 `Person & Student` |

### 4. 제네릭 `<T>`: 타입을 매개변수로

마지막은 제네릭이다.

```ts
/*
    기본 문법
    function 함수명<T> (value : T) : T {}
    - 함수 호출 시 전달되는 값에 따라 T가 결정이 된다.
*/

function test<T>(value : T) : T {
    return value;
}

// 타입 주석으로 타입을 명시
const num = test<number>(10);
// 타입 추론으로 전달되는 값을 통해 TS 가 타입을 추론
const str = test('raccoon');
```

`T`는 **타입 자리에 쓰는 매개변수**다. 값 매개변수 `value`가 호출할 때 정해지듯, `T`도 호출할 때 정해진다. `test<number>(10)`처럼 직접 넘길 수도 있고, `test('raccoon')`처럼 생략하면 1편의 타입 추론으로 인자에서 알아낸다.

그럼 왜 `any`를 쓰지 않을까? (**예시 코드**)

```ts
// 예시 코드: any로 만들었을 때
function testAny(value: any): any {
    return value;
}
const a = testAny(10);   // a : any → 숫자인지 잊어버림
a.toUpperCase();         // 컴파일 통과, 실행 시 TypeError

const b = test(10);      // b : number → 넣은 타입이 그대로 유지
// b.toUpperCase();      // 컴파일 에러
```

`any`는 넣은 값의 타입 정보를 잃어버리고, 제네릭은 **넣은 타입과 나오는 타입을 연결**한다. 이게 핵심 차이다.

실습에서는 1번의 타입 별칭과 묶어서 썼다.

```ts
type Member = {
    id : number,
    name : string
}

/*
    Java 에서의 List<MemberDTO> 와 같은 의미
*/
const memberList : Member[] = [
    {id : 1 , name : 'raccoon'},
    {id : 2 , name : 'tiger'}
];

function getFirst<T>(list : T[]) : T {
    return list[0];
}

console.log(getFirst<Member>(memberList));
```

`getFirst` 하나로 `number[]`에서도, `Member[]`에서도 첫 번째 값을 꺼낼 수 있다. 반환 타입이 `T`이므로 `getFirst<Member>(memberList)`의 결과는 `Member`이고, 바로 `.name`을 써도 자동완성이 된다.

여기서 한 가지 짚어 둔다. `getFirst([])`처럼 빈 배열을 넘기면 실제로는 `undefined`가 나오는데, 타입은 여전히 `T`다. TS는 기본 설정에서 배열 인덱스 접근 결과를 항상 요소 타입으로 본다. `noUncheckedIndexedAccess` 옵션을 켜면 `list[0]`의 타입이 `T | undefined`가 되어, 2번의 유니온처럼 확인을 강제한다([TSConfig - noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess)). 이 실습의 tsconfig에는 이 옵션이 없다.

```mermaid
flowchart LR
    A["getFirst&lt;T&gt;(list: T[]): T"] --> B["getFirst&lt;number&gt;([10, 20])<br/>→ number"]
    A --> C["getFirst&lt;Member&gt;(memberList)<br/>→ Member"]
    A --> D["getFirst([])<br/>→ 타입은 T, 실제 값은 undefined"]
```

1편에서 본 `Array<number>`도 사실 제네릭이다. `Array`라는 타입에 `number`를 타입 인자로 넘긴 것이다.

## 결과 (Result)

| 문제 | 해결 | 실습 코드 |
|------|------|-----------|
| 같은 객체 타입 반복 작성 | `type` 별칭 1곳 정의, 사용처는 `: User` | `user1`, `user2`가 `User` 하나 공유 |
| 값이 없을 수도 있음 | `User \| null` + null 체크 | `printUserName`이 두 경우 모두 처리 |
| 두 타입의 속성 모두 필요 | `Person & Student` | 속성 4개짜리 `StudentPerson` |
| 타입마다 같은 함수 반복 | `<T>` 제네릭 | `getFirst` 1개로 모든 배열 처리 |

- 1편이 "타입을 붙이는 법"이었다면, 2편은 "타입을 이름 붙여 재사용하고 조합하는 법"이었다.
- `User | null`과 null 체크 → 타입 좁히기 흐름은 1편 `unknown`과 같은 원리였다. TS 문법이 많아 보여도 "좁히기"가 계속 반복된다.
- 제네릭은 Java의 `List<MemberDTO>`와 쓰는 모양이 같다. 다만 TS의 `type`은 실행 중에 사라진다는 점은 Java와 다르다.

## 더 학습하면 좋은 개념

- **interface와 type의 차이** — 객체 타입은 `interface`로도 정의한다. 확장(`extends`)과 선언 병합 동작이 다르다. Next.js 코드와 라이브러리 타입에서 둘 다 자주 보인다.
- **판별 유니온 (Discriminated Union)** — `{ success: true, data } | { success: false, message }`처럼 공통 속성 하나로 유니온을 좁히는 패턴. 폼 처리 결과나 API 응답 타입에 많이 쓴다.
- **제네릭 제약 (`<T extends ...>`)** — "아무 타입"이 아니라 "id 속성이 있는 타입"처럼 T의 범위를 제한하는 방법.
- **유틸리티 타입 (`Partial`, `Pick`, `Omit`, `Record`)** — 기존 타입에서 새 타입을 만들어 내는 내장 제네릭 타입. 3편 이후 Next.js 코드에서 `Record<string, string>` 같은 형태로 나온다.

## 참고 자료

- [TypeScript 공식 문서 - Everyday Types (Type Aliases, Union Types)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript 공식 문서 - Object Types (Intersection Types)](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types)
- [TypeScript 공식 문서 - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript 공식 문서 - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript 공식 문서 - TSConfig noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess)
