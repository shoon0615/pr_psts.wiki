브라우저 기반 테스트를 위한 E2E 도구

---

## 목적 / 문제 해결

- 사용자 흐름 검증
- 브라우저 동작 테스트
- 컴포넌트 테스트
- 디버깅 편의성 제공

---

## 핵심 개념

| 개념           | 설명                   |
| -------------- | ---------------------- |
| E2E            | 사용자 시나리오 검증   |
| Component Test | 컴포넌트 단위 테스트   |
| Command Chain  | 체이닝 방식 API        |
| Runner         | 브라우저 테스트 실행기 |

---

## Playwright 와 차이

| 항목           | Cypress   | Playwright  |
| -------------- | --------- | ----------- |
| 출시           | 오래됨    | 비교적 최신 |
| 실행 속도      | 보통      | 빠름        |
| 멀티 브라우저  | 가능      | 강력        |
| 병렬 실행      | 제한적    | 강력        |
| 디버깅         | 매우 편함 | 편함        |
| Component Test | 강점      | 지원        |

---

## 실무 사용 예시

### 로그인

```ts
cy.visit("/signin");

cy.get("[name=email]").type("test@test.com");

cy.get("[name=password]").type("1234");

cy.contains("로그인").click();
```

---

### 검증

```ts
cy.contains("마이페이지").should("exist");
```

---

## 언제 사용하는가

```txt
레거시 프로젝트

Component Test

기존 Cypress 환경
```

---

## 언제 Playwright가 유리한가

```txt
신규 프로젝트

Next.js

CI/CD

병렬 실행
```

---

## 현재 프로젝트 추천

```txt
Playwright 사용

Cypress 학습만
```

---

## 이것만 기억하기

```txt
과거 표준

디버깅 강점

신규 프로젝트는
Playwright 우선
```
