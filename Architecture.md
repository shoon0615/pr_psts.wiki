프로젝트를 유지보수 가능하게 만드는 구조 설계 가이드

---

## 목적 / 문제 해결

- 코드 위치를 빠르게 찾는다.
- 책임을 분리한다.
- 변경 영향을 최소화한다.
- 테스트 가능한 구조를 만든다.

---

## 핵심 개념

| 개념                   | 설명             |
| ---------------------- | ---------------- |
| Layer                  | 역할별 분리      |
| Feature                | 기능 단위 분리   |
| Dependency Rule        | 상위 → 하위 의존 |
| Separation of Concerns | 책임 분리        |
| Composition            | 조립과 구현 분리 |

---

## 실무 구조

```txt
app
 └─ page.tsx

features
 └─ snack
     ├─ api
     ├─ hooks
     ├─ components
     ├─ schemas
     └─ tests

shared
 ├─ components
 ├─ lib
 ├─ constants
 └─ utils
```

---

## 레이어 역할

| 레이어   | 역할          |
| -------- | ------------- |
| app      | 라우팅        |
| features | 비즈니스 기능 |
| shared   | 공통 코드     |
| server   | API/DB        |
| tests    | 테스트        |

---

## Next.js 실무 패턴

### Page 최소화

```tsx
export default async function Page() {
  await prefetchQuery(...)

  return (
    <HydrationBoundary>
      <SnackList />
    </HydrationBoundary>
  )
}
```

Page는 조립만 담당한다.

---

### Feature 중심

```txt
features/snack
 ├─ api
 ├─ hooks
 ├─ schemas
 ├─ components
 └─ tests
```

관련 코드를 한 곳에 모은다.

---

### 의존 방향

```txt
app
 ↓
features
 ↓
shared
```

역방향 의존 금지.

---

## 자주 하는 실수

| 나쁜 예                   | 이유            |
| ------------------------- | --------------- |
| app에 모든 코드 작성      | 유지보수 어려움 |
| shared에서 feature 참조   | 순환 의존       |
| page에 비즈니스 로직 작성 | 재사용 불가     |
| 거대한 component 생성     | 변경 비용 증가  |

---

## 추천 구조

```txt
app
features
shared
tests
```

복잡해지면 추가한다.

```txt
app
features
entities
shared
```

---

## 이것만 기억하기

```txt
Page는 조립

Feature는 기능

Shared는 공통

의존성은 위에서 아래로
```
