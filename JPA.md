Java 객체와 데이터베이스를 매핑하기 위한 ORM 기술이다.

---

## 주요 기능

- 객체와 테이블 매핑
- CRUD 처리
- 관계 매핑
- 트랜잭션 관리
- 쿼리 생성

---

## 핵심 개념

| 개념                | 설명                   |
| ------------------- | ---------------------- |
| Entity              | 테이블과 매핑되는 객체 |
| Repository          | 데이터 접근            |
| Persistence Context | 엔티티 관리 영역       |
| Transaction         | 작업 단위              |
| Fetch               | 연관 데이터 조회       |

---

## 동작 흐름

```txt
Entity

↓

Repository

↓

JPA

↓

Database
```

---

## 이것만 기억하기

```txt
Entity

Repository

Transaction

N+1
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능        | 용도        | 설명        |
| ----------- | ----------- | ----------- |
| Entity      | 테이블 매핑 | 기본 객체   |
| Repository  | CRUD        | 데이터 접근 |
| Transaction | 데이터 변경 | 작업 단위   |
| Fetch Join  | 조회 최적화 | N+1 해결    |
| Paging      | 목록 조회   | 페이지 처리 |

---

## 주의사항

### 1. EAGER 사용 지양

❌

```java
fetch = FetchType.EAGER
```

⭕

```java
fetch = FetchType.LAZY
```

기본은 LAZY 사용

---

### 2. Entity를 API 응답으로 직접 반환 금지

❌

```java
return userEntity;
```

⭕

```java
return UserResponse.from(entity);
```

DTO 사용

---

### 3. 양방향 관계 남용 금지

```txt
User

↓

Post
```

단방향 우선

---

### 4. Transaction 범위 최소화

```java
@Transactional
```

필요한 Service 에만 적용

---

## 실무 패턴

### Entity

```java
@Entity
public class User {
}
```

---

### Repository

```java
public interface UserRepository
  extends JpaRepository<User, Long> {
}
```

---

### Service

```java
@Transactional
public void createUser() {
}
```

---

### DTO 변환

```java
UserResponse.from(user)
```

---

## 자주 하는 질문

### Q. JPA가 SQL을 대체하는가?

아니다.

결국 SQL을 생성해서 실행한다.

---

### Q. Repository만 사용하면 되는가?

간단한 CRUD는 가능하다.

복잡한 조회는 QueryDSL 사용을 고려한다.

---

### Q. Entity와 DTO를 분리해야 하는가?

실무에서는 대부분 분리한다.

---

## 실무에서 자주 만나는 문제

### N+1 문제

```txt
User 조회

↓

Post 조회

↓

추가 조회 반복
```

해결

```txt
Fetch Join

Entity Graph
```

---

### LazyInitializationException

```txt
Session 종료

↓

LAZY 접근
```

해결

```txt
Service 내부 처리

DTO 변환
```

---

## 관련 기술

- Spring Data JPA
- QueryDSL
- Hibernate
- PostgreSQL
- MySQL

---

## 심화 주제

- Persistence Context
- Dirty Checking
- Entity Graph
- Batch Insert
- Optimistic Lock
