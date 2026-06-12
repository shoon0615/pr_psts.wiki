여러 프로젝트를 하나의 저장소에서 관리하는 개발 방식이다.

---

## 주요 기능

- 코드 공유
- 공통 설정 관리
- 버전 통합
- 의존성 관리
- 빌드 최적화

---

## 핵심 개념

| 개념        | 설명          |
| ----------- | ------------- |
| Monorepo    | 하나의 저장소 |
| Workspace   | 패키지 연결   |
| Package     | 재사용 모듈   |
| Shared      | 공통 코드     |
| Task Runner | 빌드 관리     |

---

## 동작 흐름

```txt
Repository

├─ frontend
├─ backend
└─ packages

↓

공통 코드 공유

↓

통합 관리
```

---

## 이것만 기억하기

```txt
코드 공유

설정 공유

버전 통합
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능          | 용도        | 설명           |
| ------------- | ----------- | -------------- |
| Workspace     | 패키지 연결 | pnpm workspace |
| Shared Types  | 타입 공유   | FE ↔ BE        |
| Shared UI     | UI 공유     | Design System  |
| Shared Config | 설정 공유   | ESLint, TS     |
| Task Cache    | 빌드 최적화 | Turborepo      |

---

## 주의사항

### 1. 공유 코드가 없다면 필요 없음

❌

```txt
frontend

backend
```

독립 프로젝트

⭕

```txt
frontend

backend

shared-types
```

공유 자산 존재

---

### 2. 모든 코드를 packages로 이동하지 말 것

```txt
공통 코드만
```

분리한다.

---

### 3. Nx부터 시작하지 말 것

처음에는

```txt
pnpm workspace
```

만으로 충분하다.

---

### 4. 의존성 방향 주의

```txt
frontend
 ↓
shared

backend
 ↓
shared
```

공유 패키지가 애플리케이션을 참조하면 안 된다.

---

## 실무 패턴

### Workspace

```txt
repo

├─ frontend
├─ backend
└─ packages
```

---

### Shared Types

```ts
export interface User {
  id: string;
  name: string;
}
```

---

### Shared UI

```txt
packages/ui
```

```tsx
<Button />
<Input />
```

---

### Shared Config

```txt
packages/eslint
packages/typescript
```

---

## 자주 하는 질문

### Q. Monorepo가 무조건 좋은가?

아니다.

공유 코드가 없는 경우 Multi Repo가 더 단순하다.

---

### Q. Turborepo가 필수인가?

아니다.

초기에는 pnpm workspace만 사용해도 충분하다.

---

### Q. 언제 도입하는가?

다음이 생길 때 고려한다.

- 공통 타입
- 공통 UI
- 공통 설정

---

## 관련 기술

- pnpm Workspace
- Turborepo
- Nx
- TypeScript
- GitHub Actions

---

## 심화 주제

- Distributed Cache
- Remote Cache
- Build Graph
- Incremental Build
- Affected Build
