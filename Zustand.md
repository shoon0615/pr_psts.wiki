React에서 Client State를 관리하기 위한 상태 관리 라이브러리

---

## 주요 기능

- 전역 상태 관리
- 상태 변경
- 상태 구독
- Persist 저장
- Devtools 지원

---

## 핵심 개념

| 개념       | 설명              |
| ---------- | ----------------- |
| Store      | 상태 저장소       |
| State      | 저장 데이터       |
| Action     | 상태 변경 함수    |
| Selector   | 특정 상태 구독    |
| Persist    | LocalStorage 저장 |
| Middleware | 기능 확장         |

---

## 이것만 기억하기

```txt id="iv1xk4"
Store = 상태 저장

State = 데이터

Action = 변경

Selector = 조회
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능     | 언제 사용하는가 |
| -------- | --------------- |
| create   | Store 생성      |
| set      | 상태 변경       |
| get      | 상태 조회       |
| Selector | 특정 상태 조회  |
| persist  | 로그인 유지     |
| devtools | 디버깅          |

---

## 언제 사용하는가

### 사용

```txt id="qzg8i5"
Theme

Sidebar

Modal

Toast

Filter

검색 조건
```

---

### 사용하지 않음

```txt id="d97ifz"
API 데이터

게시글 목록

상세 조회

페이지네이션
```

↓

React Query 사용

---

## React Query와 차이

| 구분   | Zustand      | React Query  |
| ------ | ------------ | ------------ |
| 역할   | Client State | Server State |
| 데이터 | UI 상태      | API 데이터   |
| 캐시   | 없음         | 있음         |
| 동기화 | 없음         | 있음         |

---

## 기본 패턴

### Store

```ts id="42ml7g"
type ThemeStore = {
  theme: string;

  setTheme: (theme: string) => void;
};
```

---

```ts id="2ybdqf"
export const useThemeStore = create<ThemeStore>((set) => ({
  theme: "light",

  setTheme: (theme) => set({ theme }),
}));
```

---

### 조회

```ts id="u8cnyn"
const theme = useThemeStore((state) => state.theme);
```

---

### 변경

```ts id="gdkjgm"
const setTheme = useThemeStore((state) => state.setTheme);
```

---

## Persist 패턴

### LocalStorage 저장

```ts id="xuh03p"
persist(
  (...)
)
```

---

사용 예

```txt id="gxy7kr"
Theme

Language

최근 검색어
```

---

## 주의사항

### React Query 대체 금지

❌

```txt id="nq56l3"
게시글 목록

상품 목록

회원 정보
```

저장

---

⭕

```txt id="thl8iy"
React Query
```

사용

---

### Store 과도한 분리 금지

❌

```txt id="gxh65f"
UserStore

ThemeStore

ModalStore

ToastStore

SearchStore

...
```

무분별하게 생성

---

### Selector 사용

❌

```ts id="sdu8qj"
const store = useStore();
```

---

⭕

```ts id="x6c5n4"
const theme = useStore((state) => state.theme);
```

---

## 실무 패턴

### Theme

```txt id="bt3jgi"
theme

setTheme
```

---

### Sidebar

```txt id="2mjlwm"
isOpen

toggle
```

---

### Modal

```txt id="g5n4me"
isOpen

open

close
```

---

### Filter

```txt id="x2vc1u"
keyword

category

sort
```

---

## 자주 하는 실수

| 실수                  | 해결             |
| --------------------- | ---------------- |
| React Query 대신 사용 | 역할 분리        |
| 상태 과도하게 저장    | 필요한 것만 저장 |
| Store 남발            | 도메인 기준 관리 |
| Selector 미사용       | 필요한 값만 구독 |

---

## 관련 기술

- React
- React Query
- Next.js

---

## 심화 주제

| 기능      | 설명        |
| --------- | ----------- |
| persist   | 상태 저장   |
| devtools  | 디버깅      |
| subscribe | 상태 감시   |
| immer     | 불변성 관리 |
