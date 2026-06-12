TypeScript 기반 ORM

데이터베이스를 TypeScript 객체처럼 다룰 수 있게 해준다.

---

## 주요 기능

- ORM
- Schema 관리
- Migration
- Type Safety
- Query Builder

---

## 핵심 개념

| 개념          | 설명         |
| ------------- | ------------ |
| schema.prisma | Prisma 설정  |
| model         | 테이블 정의  |
| migrate       | DB 변경 반영 |
| generate      | Client 생성  |
| Prisma Client | DB 접근 객체 |
| relation      | 테이블 관계  |
| seed          | 초기 데이터  |

---

## 이것만 기억하기

```txt id="vf6ctz"
Model 작성

↓

Migration

↓

Generate

↓

Prisma Client 사용
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능        | 언제 사용하는가 |
| ----------- | --------------- |
| model       | 테이블 정의     |
| migrate dev | DB 변경         |
| generate    | 타입 생성       |
| findMany    | 목록 조회       |
| findUnique  | 단건 조회       |
| create      | 등록            |
| update      | 수정            |
| delete      | 삭제            |
| include     | 관계 조회       |
| transaction | 트랜잭션        |

---

## 기본 흐름

```txt id="1i8h2h"
schema.prisma
↓
migrate
↓
generate
↓
Prisma Client
↓
Query
```

---

## Model 패턴

### User

```prisma id="z1o2fh"
model User {
  id    String @id
  name  String
  email String @unique
}
```

---

### Relation

```prisma id="v22z2g"
User
↓
Post
```

1:N

---

```prisma id="w0sn4r"
model User {
  posts Post[]
}
```

---

## CRUD 패턴

### 목록

```ts id="0l5c22"
await prisma.user.findMany();
```

---

### 단건

```ts id="4u2nru"
await prisma.user.findUnique({
  where: {
    id,
  },
});
```

---

### 등록

```ts id="93hzrf"
await prisma.user.create({
  data,
});
```

---

### 수정

```ts id="cx3lnu"
await prisma.user.update({
  where: { id },
  data,
});
```

---

### 삭제

```ts id="1t9zyw"
await prisma.user.delete({
  where: { id },
});
```

---

## include 패턴

### 관계 조회

```ts id="h9k3fy"
await prisma.user.findUnique({
  where: { id },

  include: {
    posts: true,
  },
});
```

---

사용 예

```txt id="hxxfru"
User
+
Posts
```

한 번에 조회

---

## Pagination 패턴

### Offset

```ts id="wvv6z7"
skip;
take;
```

---

```ts id="4hqkgp"
await prisma.user.findMany({
  skip: 20,
  take: 10,
});
```

---

### Count

```ts id="j31nbu"
await prisma.user.count();
```

---

## Transaction 패턴

### 다중 작업

```ts id="j6p5oe"
await prisma.$transaction([
  ...
])
```

---

사용 예

```txt id="o7n8me"
주문 생성

재고 차감
```

동시 처리

---

## 주의사항

### select 우선

❌

```ts id="s65h1o"
findMany();
```

전체 조회

---

⭕

```ts id="q9e2qv"
select: {
  id: true,
  name: true
}
```

---

### N+1 주의

❌

```txt id="htjlwm"
User 조회

↓

Post 반복 조회
```

---

⭕

```txt id="egjlwm"
include
```

사용

---

### Prisma Client 중복 생성 금지

❌

```ts id="hjlwm6"
new PrismaClient();
```

매 요청 생성

---

⭕

Singleton

---

### Migration 직접 수정 주의

가능하면

```bash id="jjlwm5"
prisma migrate
```

사용

---

## 실무 패턴

### Repository

```ts id="jlwm2x"
repository
↓
prisma
↓
database
```

---

### Next.js

```txt id="fjlwm8"
Route Handler
↓
Service
↓
Prisma
```

---

### Auth

```txt id="hjlwm3"
Auth.js
↓
Prisma
↓
User
```

---

## 자주 하는 실수

| 실수                   | 해결           |
| ---------------------- | -------------- |
| PrismaClient 반복 생성 | Singleton      |
| include 누락           | 관계 조회 확인 |
| 전체 컬럼 조회         | select 사용    |
| Migration 직접 수정    | migrate 사용   |

---

## 관련 기술

- PostgreSQL
- MySQL
- SQLite
- Auth.js
- Next.js

---

## 심화 주제

| 기능      | 설명          |
| --------- | ------------- |
| select    | 컬럼 선택     |
| include   | 관계 조회     |
| aggregate | 집계          |
| groupBy   | 그룹화        |
| raw query | SQL 직접 실행 |
