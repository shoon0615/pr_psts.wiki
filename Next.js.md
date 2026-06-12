Next.js는 React 기반의 Full Stack Framework이다.

React만으로 구현하기 어려운 SSR, Routing, SEO, API 등을 쉽게 구현할 수 있다.

---

## 주요 기능

- File Based Routing
- SSR
- SSG
- ISR
- Streaming
- Server Component
- Route Handler
- Middleware(Proxy)
- Server Action

---

## 핵심 개념

| 개념             | 설명                   |
| ---------------- | ---------------------- |
| App Router       | 파일 기반 라우팅       |
| Layout           | 공통 레이아웃          |
| Page             | 페이지 진입점          |
| Server Component | 기본 컴포넌트          |
| Client Component | 브라우저 실행 컴포넌트 |
| Route Handler    | API 구현               |
| Middleware       | 요청 전 처리           |
| Server Action    | 서버 함수 호출         |
| Metadata         | SEO 설정               |

---

## 동작 흐름

### SSR

```txt
Browser
↓
Request
↓
Next.js Server
↓
HTML 생성
↓
Browser
↓
Hydration
```

---

### CSR

```txt
Browser
↓
JS 다운로드
↓
React 실행
↓
API 호출
↓
화면 렌더링
```

---

## 이것만 기억하기

```txt
page.tsx = 화면

layout.tsx = 공통 UI

Server Component = 기본

Client Component = 필요한 경우만

App Router = 파일 기반 라우팅
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능          | 용도          | 빈도  |
| ------------- | ------------- | ----- |
| page.tsx      | 페이지        | ★★★★★ |
| layout.tsx    | 공통 레이아웃 | ★★★★★ |
| loading.tsx   | 로딩 UI       | ★★★★☆ |
| error.tsx     | 에러 UI       | ★★★★☆ |
| not-found.tsx | 404 처리      | ★★★☆☆ |
| metadata      | SEO           | ★★★★☆ |
| Route Handler | API           | ★★★☆☆ |
| Middleware    | 인증          | ★★★☆☆ |
| Server Action | Form 처리     | ★★☆☆☆ |

---

## 디렉토리 구조

```txt
app
├─ layout.tsx
├─ loading.tsx
├─ error.tsx
├─ not-found.tsx
│
└─ posts
   ├─ page.tsx
   ├─ new/page.tsx
   └─ [id]/page.tsx
```

---

## 주의사항

### 1. 모든 컴포넌트에 'use client' 사용 금지

❌

```tsx
"use client";
```

무조건 추가

---

⭕

Server Component 우선

필요한 경우만 Client Component

---

### 2. page.tsx에 비즈니스 로직 작성 금지

❌

```tsx
export default function Page() {
  // 300줄
}
```

---

⭕

```tsx
export default function Page() {
  return <PostList />;
}
```

---

### 3. useEffect 데이터 조회 지양

❌

```tsx
useEffect(() => {
  fetch(...)
}, [])
```

---

⭕

```tsx
React Query
Server Component
```

우선 고려

---

### 4. Server Component와 Client Component 구분

Server

```tsx
export default async function Page() {}
```

---

Client

```tsx
"use client";
```

---

## 실무 패턴

### 목록

```tsx
export default function Page() {
  return <PostList />;
}
```

---

### 상세

```tsx
export default function Page({ params }: PageProps<"/posts/[id]">) {
  return <PostDetail />;
}
```

---

### Layout

```tsx
export default function Layout({ children }: LayoutProps<"/">) {
  return children;
}
```

---

### Metadata

```tsx
export const metadata = {
  title: "Posts",
};
```

---

### Route Handler

```ts
export async function GET() {
  return Response.json([]);
}
```

---

## 자주 하는 질문

### Q. Server Component와 Client Component 중 무엇을 기본으로 사용해야 하는가?

Server Component

---

### Q. 언제 use client를 사용하는가?

- useState
- useEffect
- Event Handler
- Browser API

사용 시

---

### Q. Next.js에서 API는 어디에 작성하는가?

Route Handler

```txt
app/api
```

---

### Q. Next.js만으로 상태관리가 가능한가?

가능

다만 실무에서는

- React Query
- Zustand

조합이 일반적

---

## 관련 기술

- React
- TypeScript
- React Query
- Auth.js

---

## 심화 주제

- Streaming
- Parallel Routes
- Intercepting Routes
- Middleware
- Server Actions
- Edge Runtime
