# Auth.js

Next.js 환경에서 인증(Authentication)을 구현하기 위한 라이브러리

---

## 주요 기능

- 로그인
- 로그아웃
- 세션 관리
- OAuth
- Credentials 인증
- 권한 관리

---

## 핵심 개념

| 개념              | 설명             |
| ----------------- | ---------------- |
| Provider          | 로그인 방식      |
| Session           | 로그인 상태      |
| JWT               | 인증 토큰        |
| Callback          | 인증 데이터 제어 |
| Middleware(Proxy) | 접근 제어        |
| signIn            | 로그인           |
| signOut           | 로그아웃         |
| auth              | 세션 조회        |

---

## 이것만 기억하기

```txt id="0u3m1q"
로그인 = signIn

로그아웃 = signOut

세션 조회 = auth

접근 제어 = middleware(proxy)
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능              | 언제 사용하는가      |
| ----------------- | -------------------- |
| signIn            | 로그인               |
| signOut           | 로그아웃             |
| auth              | 서버 세션 조회       |
| useSession        | 클라이언트 세션 조회 |
| jwt callback      | JWT 확장             |
| session callback  | Session 확장         |
| middleware(proxy) | 인증 페이지 보호     |

---

## 인증 방식

### Credentials

```txt id="g31p0n"
이메일
비밀번호
```

---

### OAuth

```txt id="fc0c7w"
Google

GitHub

Kakao
```

---

## 기본 흐름

### 로그인

```txt id="3ysmdj"
Form
↓
signIn
↓
Provider
↓
Session 생성
```

---

### 인증 확인

```txt id="0dhm41"
Request
↓
auth()
↓
Session 확인
↓
페이지 접근
```

---

## 실무 패턴

### 로그인

```ts id="ngk6na"
await signIn("credentials", formData);
```

---

### 로그아웃

```ts id="8i5l0l"
await signOut();
```

---

### 서버 세션

```ts id="lz5vcr"
const session = await auth();
```

---

### 클라이언트 세션

```ts id="v6hl26"
const { data } = useSession();
```

---

### 보호 페이지

```ts id="6rq8ng"
if (!session) {
  redirect("/signin");
}
```

---

## JWT 패턴

### jwt callback

```ts id="8jlwmx"
jwt({
  token,
  user,
});
```

---

사용 예

```txt id="9p1x5k"
id

role

provider
```

추가

---

### session callback

```ts id="e57n2q"
session({
  session,
  token,
});
```

---

사용 예

```txt id="6i4o8h"
session.user.id

session.user.role
```

추가

---

## Middleware 패턴

### 인증 필요

```txt id="4jlwmk"
/admin

/mypage

/settings
```

---

### 인증 불필요

```txt id="8h7j9d"
/signin

/signup

/about
```

---

## 주의사항

### Session에 민감 정보 저장 금지

❌

```txt id="hyj4v3"
password

accessToken
```

---

### JWT와 Session 구분

```txt id="9hgn1m"
JWT

서버 저장 데이터
```

---

```txt id="qq9qyk"
Session

클라이언트 사용 데이터
```

---

### Middleware 과용 금지

권한 확인이 필요한 경우에만 사용

---

### auth() 우선

Server Component에서는

```ts id="sovrmb"
auth();
```

사용

---

## 자주 하는 실수

| 실수                     | 해결               |
| ------------------------ | ------------------ |
| Session에 모든 정보 저장 | 필요한 정보만 저장 |
| Middleware 남발          | 보호 페이지만 적용 |
| 클라이언트에서 인증 확인 | auth() 우선        |
| Provider 로직 중복       | callback 활용      |

---

## 인증 구조

```txt id="b0lt8n"
Login
↓
Provider
↓
JWT
↓
Session
↓
Middleware
↓
Page
```

---

## 관련 기술

- Next.js
- React Hook Form
- Zod
- Middleware

---

## 심화 주제

| 기능             | 설명        |
| ---------------- | ----------- |
| OAuth            | 소셜 로그인 |
| JWT Strategy     | JWT 세션    |
| Database Session | DB 세션     |
| RBAC             | 권한 관리   |
| Multi Provider   | 다중 로그인 |
