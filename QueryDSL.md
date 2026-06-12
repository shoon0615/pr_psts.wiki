타입 안전하게 SQL을 작성하기 위한 조회 전용 라이브러리이다.

---

## 주요 기능

- 동적 검색
- 타입 안전성
- 복잡한 조회
- 페이징
- 정렬

---

## 핵심 개념

| 개념       | 설명               |
| ---------- | ------------------ |
| QClass     | QueryDSL 메타 모델 |
| Predicate  | 조건식             |
| Projection | DTO 조회           |
| Fetch Join | 조회 최적화        |
| Pageable   | 페이징 처리        |

---

## 동작 흐름

```txt
Request

↓

Condition

↓

QueryDSL

↓

JPA

↓

Database
```

---

## 이것만 기억하기

```txt
동적 검색

DTO 조회

Fetch Join

페이징
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능       | 용도      | 설명        |
| ---------- | --------- | ----------- |
| where      | 조건 검색 | 동적 검색   |
| orderBy    | 정렬      | ASC / DESC  |
| offset     | 시작 위치 | 페이징      |
| limit      | 조회 개수 | 페이징      |
| fetchJoin  | N+1 해결  | 성능 최적화 |
| Projection | DTO 조회  | 실무 필수   |

---

## 주의사항

### 1. Entity 전체 조회 남용 금지

❌

```java
selectFrom(user)
```

⭕

```java
select(
  Projections.constructor(...)
)
```

필요한 데이터만 조회

---

### 2. Fetch Join 남용 금지

모든 조회에 사용하지 않는다.

필요한 경우만 사용한다.

---

### 3. countQuery 분리 고려

페이징 시

```txt
조회 쿼리

↓

Count 쿼리
```

분리 검토

---

### 4. Repository에 비즈니스 로직 작성 금지

❌

```java
if (...)
```

Repository

↓

조회만 담당

---

## 실무 패턴

### 동적 검색

```java
.where(
  titleEq(title),
  categoryEq(category)
)
```

---

### 조건 무시

```java
private BooleanExpression titleEq(
  String title
) {
  return hasText(title)
    ? snack.title.eq(title)
    : null;
}
```

---

### DTO 조회

```java
select(
  Projections.constructor(
    SnackResponse.class
  )
)
```

---

### 정렬

```java
.orderBy(
  snack.createdAt.desc()
)
```

---

### 페이징

```java
.offset(pageable.getOffset())
.limit(pageable.getPageSize())
```

---

## 자주 하는 질문

### Q. JPA만 사용하면 안 되는가?

가능하다.

하지만 검색 조건이 많아질수록 QueryDSL이 유리하다.

---

### Q. QueryDSL은 SQL인가?

아니다.

Java 코드로 SQL을 생성한다.

---

### Q. QueryDSL은 필수인가?

아니다.

복잡한 조회가 많을 때 사용한다.

---

## 실무에서 자주 만나는 문제

### 검색 조건 증가

```txt
제목

카테고리

작성자

상태

정렬
```

Repository 메서드 폭증

---

해결

```java
QueryDSL
```

---

### N+1 문제

```txt
User

↓

Post

↓

Comment
```

추가 조회 반복

---

해결

```java
fetchJoin()
```

---

### DTO 변환 비용

❌

```txt
Entity 조회

↓

DTO 변환
```

⭕

```txt
DTO 직접 조회
```

---

## 관련 기술

- Spring Data JPA
- Hibernate
- PostgreSQL
- MySQL
- Pageable

---

## 심화 주제

- Query Projection
- QuerydslRepositorySupport
- SubQuery
- GroupBy
- Bulk Update
