TanStack Query는 서버 상태(Server State)를 관리하는 라이브러리이다.

---

## 주요 기능

- 데이터 조회
- 데이터 변경
- 캐싱
- 데이터 동기화
- Pagination
- Infinite Scroll
- SSR Hydration

---

## 핵심 개념

| 개념         | 설명            |
| ------------ | --------------- |
| Query        | 조회            |
| Mutation     | 변경            |
| Query Key    | 캐시 식별자     |
| Cache        | 조회 결과 저장  |
| Invalidation | 캐시 갱신       |
| Hydration    | SSR 데이터 전달 |
| Stale Time   | 데이터 신선도   |
| GC Time      | 캐시 제거       |

---

## 이것만 기억하기

```txt
조회 = Query

변경 = Mutation

갱신 = Invalidate

SSR = Hydration
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능              | 용도 | 설명           |
| ----------------- | ---- | -------------- |
| useQuery          | 조회 | 기본 조회      |
| useSuspenseQuery  | 조회 | Suspense 기반  |
| useMutation       | 변경 | 등록/수정/삭제 |
| invalidateQueries | 갱신 | 캐시 무효화    |
| prefetchQuery     | SSR  | 서버 선조회    |
| useInfiniteQuery  | 조회 | 무한 스크롤    |
| useQueries        | 조회 | 병렬 조회      |

---

## Query Key 패턴

### 단건

```ts
["post", id];
```

### 목록

```ts
["posts"];
```

### 검색

```ts
["posts", searchParams];
```

### Factory

```ts
export const postKeys = {
  all: ["posts"],

  lists: () => [...postKeys.all],

  detail: (id: string) => [...postKeys.all, id],
};
```

---

## 주의사항

### 1. Query Key 규칙 통일

❌

```ts
["post"]["posts"]["article"];
```

혼용

---

⭕

```ts
postKeys;
```

사용

---

### 2. Mutation 후 invalidate 필요

❌

```ts
onSuccess: () => {};
```

---

⭕

```ts
onSuccess: () => {
  queryClient.invalidateQueries(...)
}
```

---

### 3. React Query를 전역 상태로 사용 금지

❌

```txt
theme
sidebar
modal
```

---

⭕

```txt
Zustand
Context
```

---

### 4. staleTime 없이 남발 금지

```ts
staleTime: 60000;
```

기본 설정 권장

---

## 실무 패턴

### 목록 조회

```ts
const { data } = useSuspenseQuery(postListQueryOptions());
```

---

### 상세 조회

```ts
const { data } = useSuspenseQuery(postDetailQueryOptions(id));
```

---

### 등록

```ts
const mutation = useCreatePost();
```

---

### 수정

```ts
const mutation = useModifyPost();
```

---

### 삭제

```ts
const mutation = useDeletePost();
```

---

## SSR 패턴

### Server

```ts
await queryClient.prefetchQuery(postListQueryOptions());
```

---

### Hydration

```tsx
<HydrationBoundary state={dehydrate(queryClient)}>
  <PostList />
</HydrationBoundary>
```

---

### Client

```ts
const { data } = useSuspenseQuery(postListQueryOptions());
```

---

## Pagination 패턴

```ts
placeholderData: keepPreviousData;
```

---

```ts
prefetchQuery(nextPageQueryOptions());
```

---

## Infinite Scroll 패턴

```ts
useInfiniteQuery();
```

---

```ts
fetchNextPage();
```

---

## 자주 하는 질문

### Q. useQuery와 useSuspenseQuery 차이?

Suspense 사용 여부

---

### Q. 상세 조회도 prefetch 해야 하는가?

가능하면 한다.

---

### Q. invalidateQueries를 꼭 해야 하는가?

Mutation 이후 대부분 필요하다.

---

### Q. React Query와 Zustand를 같이 사용하는가?

실무에서는 매우 흔하다.

```txt
Server State
↓
React Query

Client State
↓
Zustand
```

---

## 관련 기술

- React
- Next.js
- Zustand
- RHF
- Auth.js

---

## 심화 주제

- Optimistic Update
- Placeholder Data
- Dependent Query
- Infinite Query
- Query Cancellation
- Streaming + React Query
