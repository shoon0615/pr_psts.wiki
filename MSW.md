API를 Mock하여 테스트와 개발 환경을 분리하는 도구

---

## 목적 / 문제 해결

- 백엔드 의존성 제거
- 테스트 안정성 확보
- 네트워크 요청 제어
- 다양한 응답 시뮬레이션

---

## 핵심 개념

| 개념           | 설명           |
| -------------- | -------------- |
| Mock           | 가짜 응답      |
| Handler        | 요청 처리 규칙 |
| Intercept      | 요청 가로채기  |
| Test Isolation | 테스트 독립성  |

---

## 왜 사용하는가

백엔드가 없을 때

```txt
Frontend
 ↓
Mock API
```

---

백엔드가 있어도

```txt
Frontend
 ↓
MSW
 ↓
실제 API
```

테스트를 안정적으로 만들 수 있다.

---

## 실무 사용 위치

### Unit Test

```txt
Vitest
+
MSW
```

---

### Integration Test

```txt
RTL
+
MSW
```

---

### E2E

```txt
Playwright
+
MSW
```

상황에 따라 사용

---

## Handler 구조

```txt
test
 ├─ handlers.ts
 ├─ server.ts
 └─ setup.ts
```

---

## Handler 예제

```ts
export const handlers = [
  http.get("/api/snacks", () => {
    return HttpResponse.json([
      {
        id: "1",
        title: "새우깡",
      },
    ]);
  }),
];
```

---

## Server 설정

```ts
export const server = setupServer(...handlers);
```

---

## Setup

```ts
beforeAll(() => server.listen());

afterEach(() => {
  server.resetHandlers();
});

afterAll(() => server.close());
```

---

## 응답 변경

성공

```ts
server.use(
  http.get("/api/snacks", () => {
    return HttpResponse.json([]);
  }),
);
```

---

실패

```ts
server.use(
  http.get("/api/snacks", () => {
    return HttpResponse.json({ message: "error" }, { status: 500 });
  }),
);
```

---

## json-server 와의 관계

### 개발

```txt
Frontend
 ↓
json-server
```

실제 API 느낌으로 개발

---

### 테스트

```txt
Component
 ↓
MSW
```

테스트 독립성 확보

---

## 현재 프로젝트 추천

```txt
개발
  json-server

단위 테스트
  MSW

통합 테스트
  MSW

E2E
  json-server
```

---

## 언제 json-server 만 써도 되는가

프로토타입

```txt
CRUD 확인
```

정도면 충분

---

## 언제 MSW가 필요한가

```txt
에러 응답

권한 없음

응답 지연

특정 데이터

네트워크 장애
```

---

## 자주 하는 실수

| 나쁜 예            | 이유             |
| ------------------ | ---------------- |
| 실제 API 호출      | 테스트 불안정    |
| Handler 중복       | 유지보수 어려움  |
| 모든 응답 Mock     | 실제 환경 차이   |
| json-server만 사용 | 테스트 제어 한계 |

---

## 실무 패턴

### 기본 응답

```ts
handlers;
```

---

### 테스트별 Override

```ts
server.use(...)
```

---

### 테스트 종료

```ts
resetHandlers();
```

---

## 이것만 기억하기

```txt
개발은 json-server

테스트는 MSW

Handler는 재사용

server.use 로 Override
```
