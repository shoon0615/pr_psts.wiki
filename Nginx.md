웹 서버와 리버스 프록시 역할을 수행하는 고성능 서버이다.

---

## 주요 기능

- 리버스 프록시
- 정적 파일 제공
- SSL 인증서 적용
- 로드 밸런싱
- 요청 전달

---

## 핵심 개념

| 개념           | 설명             |
| -------------- | ---------------- |
| Reverse Proxy  | 요청 중계        |
| Upstream       | 실제 서버 그룹   |
| SSL            | HTTPS 적용       |
| Load Balancing | 서버 분산        |
| Static File    | 정적 리소스 제공 |

---

## 동작 흐름

```txt
Client

↓

Nginx

↓

Application

↓

Database
```

---

## 이것만 기억하기

```txt
Nginx = 중간 서버

요청 전달

HTTPS 처리

로드 밸런싱
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능           | 용도      | 설명            |
| -------------- | --------- | --------------- |
| Reverse Proxy  | 서버 연결 | Next.js, Spring |
| SSL            | HTTPS     | 인증서 적용     |
| Static         | 파일 제공 | image, css      |
| Load Balancing | 서버 분산 | 트래픽 처리     |
| Redirect       | URL 이동  | www 처리        |

---

## 주의사항

### 1. Application 직접 노출 금지

❌

```txt
Client

↓

Spring
```

⭕

```txt
Client

↓

Nginx

↓

Spring
```

---

### 2. SSL 적용 필수

실서비스는 HTTPS 사용

```txt
80 → 443
```

리다이렉트 권장

---

### 3. 정적 파일은 Nginx 제공

❌

```txt
Spring

↓

Image
```

⭕

```txt
Nginx

↓

Image
```

---

### 4. Proxy Timeout 주의

대용량 요청은

```txt
proxy_read_timeout
```

설정 검토

---

## 실무 패턴

### Reverse Proxy

```txt
Client

↓

Nginx

↓

Spring
```

---

### Frontend + Backend

```txt
example.com

↓

Nginx

├─ /
│  ↓
│ Next.js

└─ /api
   ↓
   Spring
```

---

### SSL

```txt
HTTP

↓

HTTPS
```

---

### Load Balancing

```txt
Nginx

↓

Server 1

↓

Server 2

↓

Server 3
```

---

## 자주 하는 질문

### Q. Nginx는 왜 사용하는가?

애플리케이션 서버를 직접 노출하지 않기 위해 사용한다.

---

### Q. Next.js만 있어도 되는가?

가능하다.

하지만 실무에서는 보통 Nginx를 함께 사용한다.

---

### Q. Nginx와 Kubernetes는 어떤 관계인가?

Nginx

```txt
요청 처리
```

Kubernetes

```txt
컨테이너 관리
```

역할이 다르다.

---

## 관련 기술

- Docker
- Kubernetes
- Let's Encrypt
- Spring Boot
- Next.js

---

## 심화 주제

- Nginx Ingress Controller
- WebSocket Proxy
- Rate Limiting
- Caching
- Blue Green Deploy
