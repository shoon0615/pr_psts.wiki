`JSON Web Token` 서버가 사용자 인증 정보를 저장하지 않고 인증 상태를 확인하기 위한 토큰 방식

---

## 주요 기능

- Stateless 인증
- 사용자 식별
- 권한 정보 전달
- Access Token
- Refresh Token

---

## 핵심 개념

| 개념          | 설명             |
| ------------- | ---------------- |
| JWT           | 인증 토큰        |
| Access Token  | API 호출용 토큰  |
| Refresh Token | Access 재발급    |
| Claims        | 사용자 정보      |
| Signature     | 위변조 검증      |
| Expiration    | 만료 시간        |
| Stateless     | 서버 상태 미보관 |

---

## 동작 흐름

```txt
Login
↓
JWT 발급
↓
API 요청
↓
JWT 검증
↓
응답
```

---

## 이것만 기억하기

```txt
로그인
↓
Access Token 발급

만료
↓
Refresh Token

재발급
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능          | 언제 사용하는가 |
| ------------- | --------------- |
| Access Token  | API 인증        |
| Refresh Token | 토큰 재발급     |
| Claims        | 사용자 정보     |
| Expiration    | 만료 처리       |
| JWT Filter    | 인증 처리       |

---

## JWT 구조

```txt
Header
.
Payload
.
Signature
```

---

### Payload

사용 예시:

```txt
userId
email
role
```

---

### 저장 금지

```txt
password
socialNumber
secret
```

---

## 인증 흐름

### 로그인

```txt
ID/PW
↓
인증 성공
↓
Access Token
+
Refresh Token
발급
```

---

### API 요청

```txt
Request
↓
Access Token
↓
JWT Filter
↓
Controller
```

---

### 만료

```txt
Access Token 만료
↓
Refresh Token
↓
재발급
```

---

## Spring Security + JWT

```txt
Request
↓
JWT Filter
↓
Token 검증
↓
SecurityContext 저장
↓
Controller
```

---

## 주의사항

### 1. Payload에 민감 정보 저장 금지

JWT는 암호화가 아니다.

> Payload는 누구나 읽을 수 있음

### 2. Access Token을 길게 설정 금지

❌ 30일
⭕ 15분 ~ 1시간

### 3. Refresh Token 없이 운영 주의

```txt
만료
↓
재로그인
```

반복 발생

### 4. LocalStorage 저장 지양

XSS 위험

---

## Session vs JWT

| 구분        | Session  | JWT        |
| ----------- | -------- | ---------- |
| 저장 위치   | 서버     | 클라이언트 |
| 상태 관리   | Stateful | Stateless  |
| 확장성      | 낮음     | 높음       |
| 구현 난이도 | 쉬움     | 보통       |

---

## 실무 패턴

### 로그인

```txt
Login
↓
Access
+
Refresh
```

---

### 인증

```txt
Request
↓
JWT Filter
↓
Authentication
```

---

### 재발급

```txt
Refresh Token
↓
Access 재발급
```

---

## 관련 기술

- Spring Security
- OAuth2
- Auth.js

---

## 심화 주제

| 기능             | 설명         |
| ---------------- | ------------ |
| Refresh Rotation | Refresh 교체 |
| Black List       | 토큰 무효화  |
| OAuth2 + JWT     | 소셜 로그인  |
| RBAC             | 권한 관리    |
| OpenID Connect   | 사용자 인증  |
