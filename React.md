React는 사용자 인터페이스(UI)를 컴포넌트 단위로 구성하기 위한 라이브러리이다.

---

## 주요 기능

- 컴포넌트 기반 개발
- 상태(State) 관리
- 선언형 UI
- 재사용 가능한 구조
- Virtual DOM 기반 렌더링

---

## 핵심 개념

| 개념      | 설명                    |
| --------- | ----------------------- |
| Component | UI를 구성하는 단위      |
| Props     | 부모 → 자식 데이터 전달 |
| State     | 컴포넌트 내부 상태      |
| Render    | UI 생성 과정            |
| Hook      | React 기능 확장         |
| Effect    | 외부 시스템 동기화      |
| Context   | 전역 데이터 공유        |
| Ref       | DOM 또는 값 참조        |

---

## 동작 흐름

```txt
State 변경
↓
Render 발생
↓
Virtual DOM 생성
↓
변경점 비교(Diff)
↓
실제 DOM 업데이트
```

---

## 이것만 기억하기

```txt
React = UI

Props = 입력

State = 상태

Render = 화면 갱신
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능        | 용도        | 설명               |
| ----------- | ----------- | ------------------ |
| Component   | UI 구성     | React의 기본 단위  |
| Props       | 데이터 전달 | 부모 → 자식        |
| useState    | 상태 관리   | 가장 기본적인 Hook |
| useEffect   | 외부 동기화 | API, 이벤트        |
| useMemo     | 계산 최적화 | 비용이 큰 연산     |
| useCallback | 함수 최적화 | 참조 유지          |
| useRef      | 참조 저장   | DOM 접근           |
| Context     | 전역 데이터 | Theme, Auth        |

---

## 주의사항

### 1. State 직접 변경 금지

❌

```tsx
state.count++;
```

⭕

```tsx
setCount((prev) => prev + 1);
```

---

### 2. useEffect 남용 금지

많은 로직을 `useEffect`에 작성하면 관리가 어려워진다.

React Query, Server Component 등을 우선 고려한다.

---

### 3. Props Drilling 발생 시 구조 검토

```txt
A
↓
B
↓
C
↓
D
```

여러 단계 전달이 반복되면 다음 사용을 고려한다.

- Context
- Zustand

---

### 4. 불필요한 최적화 금지

```tsx
useMemo();
useCallback();
```

성능 문제가 확인된 경우에만 사용한다.

---

## 실무 패턴

### Props

```tsx
type Props = {
  title: string;
};

export function Card({ title }: Props) {
  return <h1>{title}</h1>;
}
```

---

### State

```tsx
const [count, setCount] = useState(0);
```

---

### Effect

```tsx
useEffect(() => {
  document.title = title;
}, [title]);
```

---

### Context

```tsx
const ThemeContext = createContext("light");
```

---

### Ref

```tsx
const inputRef = useRef<HTMLInputElement>(null);
```

---

## 자주 하는 질문

### Q. State와 Props 차이는?

Props는 외부에서 전달받는 값이다.

State는 컴포넌트 내부에서 관리하는 값이다.

---

### Q. useEffect는 언제 사용하는가?

외부 시스템과 동기화할 때 사용한다.

예)

- 브라우저 API
- 이벤트 등록
- WebSocket

---

### Q. 모든 상태를 Context로 관리해야 하는가?

아니다.

Context는 전역 공유가 필요한 경우에만 사용한다.

---

## 관련 기술

- Next.js
- React Query
- Zustand
- RHF

---

## 심화 주제

- Reconciliation
- Concurrent Rendering
- Suspense
- Error Boundary
- React Compiler
