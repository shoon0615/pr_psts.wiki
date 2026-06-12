TypeScript 기반 Schema Validation 라이브러리

---

## 주요 기능

- 런타임 검증
- 타입 추론
- Form Validation
- API Validation
- 데이터 변환

---

## 핵심 개념

| 개념      | 설명             |
| --------- | ---------------- |
| z.object  | 객체 검증        |
| z.string  | 문자열 검증      |
| z.number  | 숫자 검증        |
| z.array   | 배열 검증        |
| z.enum    | Enum 검증        |
| refine    | 사용자 정의 검증 |
| transform | 데이터 변환      |
| infer     | 타입 추론        |

---

## 이것만 기억하기

```txt
TypeScript = 컴파일 검증

Zod = 런타임 검증

Schema = 단일 진실 공급원(Single Source of Truth)
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능      | 언제 사용하는가 |
| --------- | --------------- |
| z.object  | Form, API       |
| z.string  | 문자열 검증     |
| z.number  | 숫자 검증       |
| z.enum    | Select          |
| z.array   | 목록            |
| refine    | 비밀번호 확인   |
| transform | 값 변환         |
| infer     | 타입 생성       |

---

## 기본 패턴

### Schema

```ts
const schema = z.object({
  title: z.string(),
  price: z.number(),
});
```

---

### Type 생성

```ts
type FormData = z.infer<typeof schema>;
```

---

### 검증

```ts
schema.parse(data);
```

---

### 안전 검증

```ts
schema.safeParse(data);
```

---

## 자주 사용하는 검증

### 문자열

```ts
z.string().min(2).max(20);
```

---

### 숫자

```ts
z.number().min(1);
```

---

### 이메일

```ts
z.email();
```

---

### URL

```ts
z.url();
```

---

### Enum

```ts
z.enum(["admin", "user"]);
```

---

### 배열

```ts
z.array(z.string());
```

---

## 주의사항

### parse와 safeParse 구분

❌

```ts
schema.parse(data);
```

실패 시 예외 발생

---

⭕

```ts
schema.safeParse(data);
```

성공 여부 반환

---

### TypeScript만 믿지 말 것

❌

```ts
type User = {
  age: number;
};
```

---

⭕

```ts
const UserSchema = z.object({
  age: z.number(),
});
```

---

### 중복 타입 정의 금지

❌

```ts
type User
```

```ts
interface User
```

```ts
UserSchema;
```

각각 따로 관리

---

⭕

```ts
const UserSchema;
```

↓

```ts
type User = z.infer<typeof UserSchema>;
```

---

## 실무 패턴

### RHF + Zod

```txt
Input
↓
RHF
↓
Zod
↓
Submit
```

---

### API Validation

```txt
Request
↓
Zod
↓
Service
```

---

### Query Params

```txt
Search Params
↓
Zod
↓
API
```

---

## 대표 예제

### 로그인

```ts
const signinSchema = z.object({
  email: z.email(),
  password: z.string().min(8),
});
```

---

### 회원가입

```ts
const signupSchema = z
  .object({
    password: z.string(),
    passwordConfirm: z.string(),
  })
  .refine((data) => data.password === data.passwordConfirm);
```

---

### Select

```ts
z.enum(["admin", "user"]);
```

---

## 자주 하는 실수

| 실수                    | 해결           |
| ----------------------- | -------------- |
| parse 남발              | safeParse 사용 |
| 타입 중복 관리          | infer 사용     |
| Form에서 검증 직접 작성 | Zod 사용       |
| 문자열 숫자 변환 누락   | coerce 사용    |

---

## 심화 주제

| 기능        | 설명             |
| ----------- | ---------------- |
| refine      | 사용자 정의 검증 |
| superRefine | 복합 검증        |
| transform   | 데이터 변환      |
| coerce      | 타입 변환        |
| preprocess  | 전처리           |

---

## 관련 기술

- TypeScript
- React Hook Form
- React Query
- Auth.js
