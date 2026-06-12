메모리 기반 Key-Value 저장소

---

## 주요 기능

- Cache
- Session 저장
- Pub/Sub
- Distributed Lock
- Rate Limiting

---

## 핵심 개념

| 개념    | 설명             |
| ------- | ---------------- |
| Key     | 저장 키          |
| Value   | 저장 값          |
| TTL     | 만료 시간        |
| Cache   | 임시 데이터 저장 |
| Session | 사용자 상태 저장 |
| Pub/Sub | 메시지 발행/구독 |
| Lock    | 동시성 제어      |

---

## 이것만 기억하기

```txt id="tjqg93"
Cache

Session

Distributed Lock
```

Redis 사용 이유의 대부분

---

## 실무에서 가장 많이 사용하는 기능

| 기능          | 언제 사용하는가 |
| ------------- | --------------- |
| SET           | 데이터 저장     |
| GET           | 데이터 조회     |
| DEL           | 데이터 삭제     |
| EXPIRE        | 만료 설정       |
| TTL           | 만료 확인       |
| Session Store | 로그인 상태     |
| Pub/Sub       | 이벤트 처리     |
| Lock          | 동시성 제어     |

---

## 기본 흐름

```txt id="1dbm7h"
Application
↓
Redis
↓
Memory
```

---

## Cache 패턴

### 조회

```txt id="uwnf7h"
Request
↓
Redis 조회
↓
있음
↓
반환
```

---

### Cache Miss

```txt id="l2m5zh"
Request
↓
Redis 없음
↓
DB 조회
↓
Redis 저장
↓
반환
```

---

사용 예

```txt id="6d1u6z"
게시글 목록

상품 목록

공통 코드

메인 화면
```

---

## Session 패턴

### 로그인

```txt id="xg4v3q"
Login
↓
Session 생성
↓
Redis 저장
```

---

사용 예

```txt id="rj2s6m"
Spring Session

Auth Server

Gateway
```

---

## TTL 패턴

### 저장

```txt id="3ynz6h"
SET
↓
TTL
↓
자동 삭제
```

---

사용 예

```txt id="4ywzqj"
인증번호

이메일 인증

임시 토큰
```

---

## Distributed Lock 패턴

### 문제

```txt id="xvn9pj"
동시 주문

동시 결제

동시 쿠폰
```

---

### 해결

```txt id="m1p6zh"
Request
↓
Lock 획득
↓
작업
↓
Lock 해제
```

---

사용 예

```txt id="a7r8xp"
재고 차감

쿠폰 발급

포인트 사용
```

---

## Pub/Sub 패턴

### 발행

```txt id="pxm6hg"
Publisher
↓
Channel
```

---

### 구독

```txt id="6dfvjq"
Subscriber
↓
메시지 수신
```

---

사용 예

```txt id="f9d3yx"
채팅

알림

이벤트
```

---

## 주의사항

### Redis는 DB가 아니다

❌

```txt id="b0q4zm"
모든 데이터 저장
```

---

⭕

```txt id="6uvyjp"
Cache

Session

Lock
```

---

### TTL 없는 Cache 주의

❌

```txt id="8uk2qf"
무한 저장
```

---

⭕

```txt id="s9w7dz"
TTL 설정
```

---

### 큰 데이터 저장 금지

❌

```txt id="kq4x6u"
이미지

파일
```

---

메모리 낭비

---

### Lock 해제 누락 주의

❌

```txt id="4hj1wc"
Lock
↓
해제 안 함
```

---

서비스 장애 가능

---

## 자주 하는 실수

| 실수                | 해결               |
| ------------------- | ------------------ |
| Redis를 DB처럼 사용 | Cache 중심 사용    |
| TTL 누락            | 만료 설정          |
| Lock 미해제         | finally 처리       |
| 큰 데이터 저장      | 최소 데이터만 저장 |

---

## Redis + PostgreSQL

```txt id="j5x9qk"
Request
↓
Redis
↓
없음
↓
PostgreSQL
↓
Redis 저장
```

---

## Redis + Spring

```txt id="0a7u5r"
Spring Cache

Spring Session

Redis
```

---

## 관련 기술

- PostgreSQL
- Spring
- JWT
- Docker

---

## 심화 주제

| 기능           | 설명             |
| -------------- | ---------------- |
| Spring Cache   | 캐시 추상화      |
| Spring Session | 세션 저장        |
| Redisson       | Distributed Lock |
| Stream         | 메시지 큐        |
| Cluster        | 분산 환경        |
