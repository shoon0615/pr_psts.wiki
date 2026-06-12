코드를 안전하게 수정하기 위한 검증 방법

---

## 목적 / 문제 해결

- 리팩토링 안전성 확보
- 버그 조기 발견
- 요구사항 검증
- 배포 안정성 향상

---

## 테스트 종류

| 종류             | 목적             |
| ---------------- | ---------------- |
| Unit Test        | 함수 검증        |
| Integration Test | 기능 검증        |
| E2E Test         | 사용자 흐름 검증 |

---

## 실무 기준

### Unit Test

대상

- util
- helper
- formatter
- validator

예시

```ts
expect(formatPrice(1000)).toBe("1,000원");
```

---

### Integration Test

대상

- Form
- React Query
- Page Component

예시

```ts
render(<SnackForm />)

await user.type(
  screen.getByLabelText('제목'),
  '테스트'
)

await user.click(
  screen.getByRole('button')
)
```

---

### E2E Test

대상

- 로그인
- CRUD
- 결제
- 예약

예시

```ts
await page.goto('/signin')

await page.fill(...)
await page.click(...)

await expect(...)
```

---

## 실무 비율

```txt
Unit         60%
Integration  30%
E2E          10%
```

---

## 테스트 우선순위

1. 비즈니스 로직
2. Form Validation
3. API 통신
4. 사용자 시나리오

---

## 자주 하는 실수

| 나쁜 예              | 이유          |
| -------------------- | ------------- |
| 구현 세부사항 테스트 | 리팩토링 취약 |
| CSS 테스트           | 가치 낮음     |
| 모든 컴포넌트 테스트 | 비용 증가     |
| E2E 남발             | 실행 느림     |

---

## 추천 스택

| 영역      | 도구       |
| --------- | ---------- |
| Unit      | Vitest     |
| Component | RTL        |
| Mock      | MSW        |
| E2E       | Playwright |

---

## 이것만 기억하기

```txt
Unit 많이

E2E 적게

사용자 행동 중심 테스트
```
