테스트를 먼저 작성하고 구현하는 개발 방식

---

## 목적 / 문제 해결

- 요구사항 명확화
- 리팩토링 안전성 확보
- 구현보다 동작에 집중
- 회귀 버그 방지

---

## 핵심 개념

| 개념     | 설명                        |
| -------- | --------------------------- |
| Red      | 실패하는 테스트 작성        |
| Green    | 테스트 통과                 |
| Refactor | 코드 개선                   |
| Cycle    | Red → Green → Refactor 반복 |

---

## TDD 사이클

```txt
1. 테스트 작성

2. 실패 확인

3. 최소 구현

4. 성공 확인

5. 리팩토링
```

---

## 실무 예제

요구사항

```txt
가격을 원화 형식으로 표시한다.
```

### Red

```ts
describe("formatPrice", () => {
  it("가격을 원화 형식으로 반환한다", () => {
    expect(formatPrice(1000)).toBe("1,000원");
  });
});
```

실패

---

### Green

```ts
export function formatPrice(value: number) {
  return `${value.toLocaleString()}원`;
}
```

성공

---

### Refactor

```ts
const formatter = new Intl.NumberFormat("ko-KR");

export function formatPrice(value: number) {
  return `${formatter.format(value)}원`;
}
```

---

## Next.js 실무 적용

### 1. Util

```txt
가장 먼저 적용
```

대상

- format
- parser
- validator
- mapper

---

### 2. Schema

```ts
describe("signinSchema", () => {
  it("이메일 형식을 검증한다");
});
```

---

### 3. Hook

```ts
describe("usePagination", () => {
  it("페이지 범위를 반환한다");
});
```

---

### 4. Component

```ts
describe("SnackForm", () => {
  it("제출 시 API 호출");
});
```

---

### 5. E2E

```ts
test("snack 생성");
```

---

## 현재 프로젝트 추천 순서

```txt
Util

↓

Zod

↓

Hook

↓

Component

↓

Page

↓

E2E
```

---

## TDD가 잘 맞는 영역

| 영역       | 추천  |
| ---------- | ----- |
| Util       | ★★★★★ |
| Schema     | ★★★★★ |
| Hook       | ★★★★☆ |
| Service    | ★★★★☆ |
| Component  | ★★★☆☆ |
| UI Styling | ★☆☆☆☆ |

---

## 자주 하는 실수

| 나쁜 예        | 이유        |
| -------------- | ----------- |
| 모든 것에 TDD  | 비용 증가   |
| 구현 먼저 작성 | TDD 아님    |
| CSS 테스트     | 가치 낮음   |
| Mock 남발      | 신뢰도 감소 |

---

## 실무 패턴

### Arrange

```ts
const data = ...
```

### Act

```ts
const result = ...
```

### Assert

```ts
expect(result);
```

---

### Given

```ts
로그인 사용자
```

### When

```ts
상품 생성
```

### Then

```ts
목록에 표시
```

---

## 이것만 기억하기

```txt
Red

↓

Green

↓

Refactor

구현보다
동작을 먼저 작성한다
```
