TypeScript는 JavaScript에 타입 시스템을 추가한 언어이다.

---

## 주요 기능

- 타입 검사
- 자동 완성
- 리팩토링 지원
- 런타임 오류 예방
- 코드 가독성 향상

---

## 핵심 개념

| 개념           | 설명           |
| -------------- | -------------- |
| Type           | 타입 정의      |
| Interface      | 객체 타입 정의 |
| Type Alias     | 타입 별칭      |
| Generic        | 타입 재사용    |
| Union          | 여러 타입 허용 |
| Literal Type   | 특정 값만 허용 |
| Utility Type   | 기존 타입 가공 |
| Type Inference | 타입 추론      |

---

## 동작 흐름

```txt
코드 작성
↓
타입 검사
↓
컴파일
↓
JavaScript 변환
↓
실행
```

---

## 이것만 기억하기

```txt
Type = 타입 정의

Interface = 객체 구조

Generic = 타입 재사용

TypeScript = 런타임이 아니라
개발 시점 오류 방지
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능      | 용도           | 예제                   |
| --------- | -------------- | ---------------------- |
| type      | 타입 정의      | type User              |
| interface | 객체 타입      | interface User         |
| extends   | 타입 확장      | User extends Base      |
| Generic   | 재사용         | ApiResponse<T>         |
| Record    | Key-Value 타입 | Record<string, string> |
| Pick      | 일부 선택      | Pick<User, 'id'>       |
| Omit      | 일부 제외      | Omit<User, 'password'> |
| keyof     | Key 추출       | keyof User             |
| typeof    | 타입 추론      | typeof user            |

---

## 실무 패턴

### 객체 타입

```ts
type User = {
  id: string;
  name: string;
};
```

---

### API 응답

```ts
type ApiResponse<T> = {
  data: T;
  message: string;
};
```

---

### Omit

```ts
type CreateUser = Omit<User, "id">;
```

---

### Pick

```ts
type UserSummary = Pick<User, "id" | "name">;
```

---

### Record

```ts
const statusMap: Record<string, string> = {
  active: "사용중",
};
```

---

## 주의사항

### 1. any 사용 지양

❌

```ts
const user: any;
```

---

⭕

```ts
const user: User;
```

---

### 2. 타입 중복 정의 금지

❌

```ts
type UserA = {};
type UserB = {};
```

비슷한 타입 반복 생성

---

### 3. Interface vs Type 논쟁에 집착하지 말 것

실무에서는 둘 다 사용한다.

일관성이 더 중요하다.

---

### 4. TypeScript는 런타임 검증을 하지 않는다

❌

```ts
type User = {
  age: number;
};
```

만으로는 안전하지 않다.

---

⭕

```ts
zod;
```

같은 런타임 검증 도구 필요

---

## 자주 하는 질문

### Q. interface 와 type 중 무엇을 사용할까?

둘 다 가능하다.

프로젝트 컨벤션을 우선한다.

---

### Q. TypeScript를 사용하면 API 검증이 필요 없을까?

아니다.

TypeScript는 컴파일 시점만 검사한다.

---

### Q. Generic은 언제 사용하는가?

반복되는 타입 패턴이 있을 때 사용한다.

예)

```ts
ApiResponse<T>;
Pagination<T>;
```

---

## 관련 기술

- React
- Zod
- Next.js
- RHF

---

## 심화 주제

- Conditional Types
- Mapped Types
- Infer
- Template Literal Types
- Declaration Merging
