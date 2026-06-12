PostgreSQL 기반의 Backend as a Service(BaaS) 플랫폼이다.

---

## 주요 기능

- Database
- Authentication
- Storage
- Realtime
- Edge Function

---

## 핵심 개념

| 개념     | 설명               |
| -------- | ------------------ |
| Database | PostgreSQL         |
| Auth     | 인증               |
| Storage  | 파일 저장          |
| Realtime | 실시간 이벤트      |
| RLS      | Row Level Security |

---

## 동작 흐름

```txt
Client
↓
Supabase SDK
↓
Auth
↓
Supabase
↓
PostgreSQL
```

---

## 이것만 기억하기

```txt
PostgreSQL
+
Auth
+
Storage
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능          | 용도        | 설명        |
| ------------- | ----------- | ----------- |
| Database      | 데이터 저장 | PostgreSQL  |
| Auth          | 로그인      | OAuth 지원  |
| Storage       | 파일 업로드 | 이미지 저장 |
| Realtime      | 실시간 채팅 | 이벤트 구독 |
| Edge Function | 서버 로직   | Deno 기반   |

---

## 주의사항

### 1. RLS 설정 필수

❌

```txt
모든 사용자 접근 가능
```

⭕

```txt
사용자별 접근 제한
```

---

### 2. Service Role Key 노출 금지

```txt
Server Only
```

---

### 3. 복잡한 비즈니스 로직은 한계

```txt
간단한 서비스 ⭕

대규모 서비스 △
```

> 서비스 규모가 커지면 NestJS, Spring 등을 고려한다.

### 4. Storage를 DB처럼 사용 금지

```txt
파일 저장 용도로만 사용한다.
```

---

## 실무 패턴

### 인증

```txt
Email

Google

Github
```

---

### Storage

```txt
Profile Image

Post Image
```

---

### Realtime

```txt
Chat

Notification
```

---

## 자주 하는 질문

### Q. Firebase와 차이는?

Firebase

```txt
NoSQL
```

Supabase

```txt
PostgreSQL
```

---

### Q. Prisma와 같이 사용하는가?

가능하다.

실무에서는 둘 중 하나를 선택하는 경우가 많다.

---

## 관련 기술

- PostgreSQL
- Auth.js
- Prisma
- Next.js
- Storage

---

## 심화 주제

- Row Level Security
- Edge Functions
- Realtime Channel
- Database Trigger
- Multi Tenant
