브라우저를 실제 사용자처럼 조작하는 E2E 테스트 도구

---

## 목적 / 문제 해결

- 실제 사용자 흐름 검증
- 배포 전 회귀 버그 방지
- 브라우저 환경 검증
- 핵심 기능 자동화

---

## 핵심 개념

| 개념      | 설명        |
| --------- | ----------- |
| E2E       | End To End  |
| Locator   | 요소 찾기   |
| Action    | 클릭, 입력  |
| Assertion | 결과 검증   |
| Fixture   | 테스트 준비 |

---

## 무엇을 테스트하는가

### 테스트 대상

```txt
로그인

회원가입

목록 조회

상세 조회

등록

수정

삭제

권한 처리
```

---

### 테스트 대상이 아닌 것

```txt
CSS

색상

간격

폰트
```

---

## 실무 예제

### 페이지 이동

```ts
await page.goto("/snack");
```

---

### 입력

```ts
await page.fill("[name=title]", "새우깡");
```

---

### 클릭

```ts
await page.click("button[type=submit]");
```

---

### 검증

```ts
await expect(page.getByText("새우깡")).toBeVisible();
```

---

## CRUD 테스트

### 생성

```ts
test("snack 생성", async ({ page }) => {
  await page.goto("/snack/new");

  await page.fill("[name=title]", "새우깡");

  await page.click("button[type=submit]");

  await expect(page.getByText("새우깡")).toBeVisible();
});
```

---

### 수정

```txt
상세 이동

↓

수정

↓

저장

↓

변경 확인
```

---

### 삭제

```txt
삭제

↓

확인

↓

목록 제거 확인
```

---

## 로그인 테스트

```txt
로그인

↓

대시보드 이동

↓

로그인 상태 확인
```

---

## 권한 테스트

```txt
비로그인

↓

보호 페이지 접근

↓

로그인 페이지 이동
```

---

## Locator 우선순위

### 권장

```ts
getByRole();

getByLabel();

getByText();
```

---

### 비권장

```ts
.locator('.class')

.locator('#id')
```

UI 변경에 취약

---

## Fixture

공통 준비 작업

```ts
test.beforeEach(async ({ page }) => {
  await page.goto("/signin");
});
```

---

## 프로젝트 구조

```txt
e2e
 ├─ auth.spec.ts
 ├─ snack.spec.ts
 ├─ board.spec.ts
 └─ fixtures
```

---

## 현재 프로젝트 추천

### auth.spec.ts

```txt
로그인

로그아웃
```

---

### snack.spec.ts

```txt
목록

등록

수정

삭제
```

---

### board.spec.ts

```txt
목록

등록

상세

수정

삭제
```

---

## MSW와 차이

### MSW

```txt
컴포넌트 검증
```

---

### Playwright

```txt
사용자 시나리오 검증
```

---

## 자주 하는 실수

| 나쁜 예                 | 이유            |
| ----------------------- | --------------- |
| 모든 기능 E2E           | 실행 시간 증가  |
| CSS 검증                | 가치 낮음       |
| Locator 남발            | 유지보수 어려움 |
| Mock 없이 외부 API 호출 | 불안정          |

---

## 추천 비율

```txt
Unit         60%

Integration  30%

E2E          10%
```

---

## 이것만 기억하기

```txt
사용자 입장에서 테스트

핵심 시나리오만 E2E

Locator는 Role 우선
```
