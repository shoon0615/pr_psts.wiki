Spring 애플리케이션의 인증(Authentication)과 인가(Authorization)를 처리하는 보안 프레임워크

---

## 주요 기능

- 인증
- 인가
- Filter 기반 보안
- Session 관리
- JWT 연동
- OAuth 연동

---

## 핵심 개념

| 개념                | 설명             |
| ------------------- | ---------------- |
| Authentication      | 로그인 여부 확인 |
| Authorization       | 권한 확인        |
| Filter              | 요청 가로채기    |
| SecurityFilterChain | 보안 설정        |
| Principal           | 현재 사용자      |
| UserDetails         | 사용자 정보      |
| SecurityContext     | 인증 정보 저장소 |
| PasswordEncoder     | 비밀번호 암호화  |

---

## 이것만 기억하기

```txt id="4hphiq"
인증 = 누구인가

인가 = 무엇을 할 수 있는가

Filter = 요청 검사

SecurityFilterChain = 보안 규칙
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능                  | 언제 사용하는가  |
| --------------------- | ---------------- |
| SecurityFilterChain   | 보안 설정        |
| PasswordEncoder       | 비밀번호 암호화  |
| Authentication        | 로그인           |
| Authorization         | 권한 확인        |
| UserDetailsService    | 사용자 조회      |
| OncePerRequestFilter  | JWT              |
| SecurityContextHolder | 현재 사용자 조회 |

---

## 동작 흐름

### 로그인

```txt id="vhm88c"
Request
↓
Authentication
↓
User 조회
↓
Password 검증
↓
인증 성공
```

---

### 인증된 요청

```txt id="lyyr9d"
Request
↓
Filter
↓
인증 확인
↓
Controller
```

---

## 인증과 인가

### Authentication

```txt id="h8mlh4"
로그인 여부
```

예)

```txt id="4n6v3o"
로그인 했는가?
```

---

### Authorization

```txt id="mzhjjw"
권한 확인
```

예)

```txt id="q3d8y6"
관리자인가?
```

---

## SecurityFilterChain 패턴

### 공개 API

```txt id="n24t3j"
/login

/signup

/health
```

---

### 인증 필요

```txt id="58iw0d"
/mypage

/orders

/settings
```

---

### 관리자 권한

```txt id="o9sk3n"
/admin/**
```

---

## PasswordEncoder 패턴

### 저장

```java id="x6ghcb"
encoder.encode(password)
```

---

### 검증

```java id="39j4yl"
encoder.matches(
  rawPassword,
  encodedPassword
)
```

---

## OncePerRequestFilter

사용 예

```txt id="y3p75m"
JWT

API Key

Custom 인증
```

---

동작

```txt id="b0ltvw"
Request
↓
Filter
↓
Token 확인
↓
SecurityContext 저장
```

---

## SecurityContext

현재 사용자 조회

```java id="5i5m90"
SecurityContextHolder
```

---

사용 예

```txt id="9z4wyo"
현재 로그인 사용자

현재 사용자 ID

현재 사용자 권한
```

---

## 주의사항

### Password 평문 저장 금지

❌

```txt id="l8ktxq"
password
```

DB 저장

---

⭕

```txt id="g4v4w0"
BCrypt
```

사용

---

### Controller에서 권한 처리 금지

❌

```java id="s9lzmb"
if (role.equals("ADMIN"))
```

---

⭕

Security 사용

---

### Filter 순서 중요

JWT Filter는

```txt id="9q2u5k"
UsernamePasswordAuthenticationFilter
```

이전 위치에 등록

---

### SecurityContext 직접 조작 주의

가능하면 Framework 흐름 사용

---

## 자주 하는 실수

| 실수                 | 해결             |
| -------------------- | ---------------- |
| 인증과 인가 혼동     | 개념 구분        |
| Password 평문 저장   | PasswordEncoder  |
| Controller 권한 검사 | Security 사용    |
| Filter 순서 오류     | FilterChain 확인 |

---

## 인증 구조

```txt id="d0wpfd"
Request
↓
Filter
↓
Authentication
↓
Authorization
↓
Controller
```

---

## 관련 기술

- Spring
- JWT
- OAuth2
- Auth.js

---

## 심화 주제

| 기능            | 설명           |
| --------------- | -------------- |
| OAuth2          | 소셜 로그인    |
| JWT Filter      | 토큰 인증      |
| Method Security | 메서드 권한    |
| RBAC            | 역할 기반 권한 |
| SecurityContext | 인증 정보 저장 |
