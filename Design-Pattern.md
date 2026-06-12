반복적으로 발생하는 문제를 검증된 방식으로 해결하기 위한 설계 패턴이다.

---

## 주요 기능

- 책임 분리
- 코드 재사용
- 변경 영향 최소화
- 유지보수성 향상
- 테스트 용이성 확보

---

## 핵심 개념

| 개념        | 설명             |
| ----------- | ---------------- |
| Pattern     | 검증된 해결 방식 |
| Abstraction | 구현 숨기기      |
| Composition | 조합을 통한 확장 |
| Dependency  | 의존성 관리      |
| Separation  | 책임 분리        |

---

## 동작 흐름

```txt
문제 발생

↓

패턴 적용

↓

구조 표준화

↓

유지보수 향상
```

---

## 이것만 기억하기

```txt
패턴은 목적이 아니다

문제를 해결하기 위한 수단이다
```

---

## 실무에서 가장 많이 사용하는 패턴

| 패턴       | 용도             | 예시        |
| ---------- | ---------------- | ----------- |
| Repository | 데이터 접근 분리 | Prisma, JPA |
| Factory    | 객체 생성        | QueryClient |
| Strategy   | 동작 변경        | 정렬, 인증  |
| Adapter    | 인터페이스 변환  | API 응답    |

---

## 주의사항

### 1. 패턴을 위한 패턴 금지

❌

```txt
일단 Factory 만들기
```

⭕

```txt
필요할 때만 적용
```

---

### 2. 작은 프로젝트 과설계 금지

```txt
CRUD

↓

Repository 정도면 충분
```

---

### 3. 추상화 남용 금지

```txt
추상화

↓

복잡도 증가
```

필요한 만큼만 사용한다.

---

### 4. 패턴 이름 암기보다 목적 이해

중요한 것은

```txt
왜 사용하는가
```

이다.

---

## 실무 패턴

### Repository Pattern

목적

```txt
데이터 접근 분리
```

구조

```txt
Service

↓

Repository

↓

Database
```

예시

```ts
await userRepository.findById(id);
```

---

### Factory Pattern

목적

```txt
객체 생성 분리
```

예시

```ts
createQueryClient();
```

```ts
createApiClient();
```

---

### Strategy Pattern

목적

```txt
조건 분기 제거
```

예시

```txt
정렬

결제

인증
```

```ts
strategy.execute();
```

---

### Adapter Pattern

목적

```txt
외부 데이터 변환
```

예시

```txt
API Response

↓

Adapter

↓

Domain Model
```

```ts
adaptUser(response);
```

---

## 자주 하는 질문

### Q. Repository는 언제 사용하는가?

DB 또는 API 접근을 분리할 때 사용한다.

---

### Q. Service와 Repository 차이는?

Service

```txt
비즈니스 로직
```

Repository

```txt
데이터 접근
```

---

### Q. 모든 프로젝트에 패턴이 필요한가?

아니다.

규모가 작으면 단순한 구조가 더 좋다.

---

## 관련 기술

- Prisma
- JPA
- QueryDSL
- React Query
- Spring

---

## 심화 주제

- Dependency Injection
- Domain Driven Design
- Hexagonal Architecture
- Clean Architecture
- CQRS
