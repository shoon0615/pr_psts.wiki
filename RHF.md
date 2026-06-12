React Hook Form(RHF)은 React에서 Form 상태를 관리하기 위한 라이브러리이다.

---

## 주요 기능

- Form 상태 관리
- Validation 연동
- 성능 최적화
- 에러 처리
- 동적 Form 구성

---

## 핵심 개념

| 개념          | 설명               |
| ------------- | ------------------ |
| register      | 입력 요소 등록     |
| handleSubmit  | 제출 처리          |
| formState     | Form 상태          |
| errors        | 검증 오류          |
| defaultValues | 초기값             |
| Controller    | 외부 컴포넌트 연동 |
| reset         | 값 초기화          |
| watch         | 값 구독            |
| FormProvider  | Form 공유          |
| useFieldArray | 동적 Form          |

---

## 이것만 기억하기

```txt
입력 = register

제출 = handleSubmit

검증 = zodResolver

오류 = errors

초기화 = reset

동적 Form = useFieldArray
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능             | 용도               | 설명      |
| ---------------- | ------------------ | --------- |
| useForm          | Form 생성          | 기본      |
| register         | Input 연결         | 기본      |
| handleSubmit     | 제출               | 기본      |
| formState.errors | 오류               | 기본      |
| reset            | 초기화             | 자주 사용 |
| setValue         | 값 변경            | 자주 사용 |
| watch            | 값 조회            | 자주 사용 |
| Controller       | 외부 UI 라이브러리 | 선택      |
| FormProvider     | 큰 Form            | 선택      |
| useFormContext   | 하위 Form          | 선택      |
| useFieldArray    | 옵션 추가/삭제     | 선택      |

---

## 기본 패턴

### Form 생성

```tsx
const form = useForm();
```

---

### Input 등록

```tsx
<input {...form.register("title")} />
```

---

### 제출

```tsx
<form
  onSubmit={form.handleSubmit(
    onSubmit
  )}
>
```

---

### 오류 출력

```tsx
{
  form.formState.errors.title?.message;
}
```

---

## Zod 연동

### Schema

```ts
const schema = z.object({
  title: z.string().min(1),
});
```

---

### Resolver

```ts
const form = useForm({
  resolver: zodResolver(schema),
});
```

---

## 주의사항

### 1. useState로 Form 상태 관리 금지

❌

```tsx
const [title, setTitle] = useState("");
```

---

⭕

```tsx
register("title");
```

---

### 2. 검증 로직을 컴포넌트에 작성 금지

❌

```tsx
if (title.length < 2)
```

---

⭕

```tsx
zod;
```

---

### 3. defaultValues 누락 주의

❌

```tsx
useForm();
```

---

⭕

```tsx
useForm({
  defaultValues: {
    title: "",
  },
});
```

---

### 4. Controller 남발 금지

가능하면

```tsx
register();
```

우선 사용

---

Controller는

```txt
Select
DatePicker
Editor
```

같은 외부 컴포넌트용

---

## 실무 패턴

### 등록

```tsx
const form = useForm({
  resolver: zodResolver(schema),
});

const mutation = useCreatePost();
```

---

```tsx
<form
  onSubmit={form.handleSubmit(
    mutation.mutate
  )}
>
```

---

### 수정

```tsx
const form = useForm({
  defaultValues: post,
});
```

---

### 상세 → 수정

```tsx
reset(post);
```

---

### Select

```tsx
<Controller control={form.control} name="category" />
```

---

## RHF + Zod 패턴

```txt
Input
↓
RHF
↓
Zod
↓
Submit
↓
Mutation
↓
API
```

---

## RHF + React Query 패턴

```txt
조회
↓
React Query

수정
↓
RHF

저장
↓
Mutation
```

---

## 자주 하는 질문

### Q. register와 Controller 중 무엇을 사용해야 하는가?

가능하면 register

필요한 경우만 Controller

---

### Q. Validation은 어디서 하는가?

Zod

---

### Q. 수정 화면은 어떻게 구현하는가?

```txt
조회
↓
defaultValues
또는
reset()
```

---

### Q. RHF만 사용해도 되는가?

가능

하지만 실무에서는

```txt
RHF
+
Zod
```

조합이 일반적

---

## 관련 기술

- React
- TypeScript
- React Query
- Zod

---

## 심화 주제

- useFieldArray
- Controller
- FormProvider
- Dynamic Form
- Nested Form
