Java 기반 애플리케이션 프레임워크

---

## 주요 기능

- Dependency Injection
- MVC
- REST API
- Transaction
- Validation
- Security 연동
- Data Access

---

## 핵심 개념

| 개념        | 설명               |
| ----------- | ------------------ |
| IoC         | 객체 생성 관리     |
| DI          | 의존성 주입        |
| Bean        | Spring 관리 객체   |
| Controller  | 요청 처리          |
| Service     | 비즈니스 로직      |
| Repository  | 데이터 접근        |
| DTO         | 데이터 전달 객체   |
| Transaction | 데이터 일관성 보장 |

---

## 이것만 기억하기

```txt id="qk0ihh"
요청 = Controller

비즈니스 = Service

DB = Repository

객체 생성 = Spring
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능            | 언제 사용하는가 |
| --------------- | --------------- |
| @RestController | API             |
| @Service        | 비즈니스 로직   |
| @Repository     | DB 접근         |
| @Transactional  | 데이터 변경     |
| @Configuration  | 설정            |
| @Bean           | 객체 등록       |
| @Value          | 설정값 주입     |
| @Validated      | 요청 검증       |

---

## 기본 구조

```txt id="r5k8hm"
Controller
↓
Service
↓
Repository
↓
Database
```

---

## 요청 흐름

```txt id="y9sz6u"
Request
↓
Controller
↓
Service
↓
Repository
↓
DB
↓
Response
```

---

## 계층 구조

### Controller

```txt id="jtxkna"
입력

응답
```

---

### Service

```txt id="d58e08"
비즈니스 로직
```

---

### Repository

```txt id="dmyjlwm"
DB 조회

DB 저장
```

---

## 실무 패턴

### Controller

```java id="5q7pmb"
@RestController
@RequestMapping("/posts")
public class PostController {
}
```

---

### Service

```java id="7bjlwm"
@Service
public class PostService {
}
```

---

### Repository

```java id="sm6s7j"
@Repository
public interface PostRepository {
}
```

---

### Transaction

```java id="0u9k1d"
@Transactional
public void create() {
}
```

---

## DTO 패턴

### Request

```java id="4j2gh4"
PostCreateRequest
```

---

### Response

```java id="94w5ll"
PostResponse
```

---

### Entity 직접 반환 금지

❌

```java id="vjlwm9"
return post;
```

---

⭕

```java id="qljlwm"
return PostResponse.from(post);
```

---

## 주의사항

### Controller에 비즈니스 로직 작성 금지

❌

```java id="z0dy2i"
@RestController
public class Controller {

  public void create() {
    // 비즈니스 로직
  }
}
```

---

⭕

```txt id="jlwm4u"
Controller

↓

Service
```

---

### Service에서 EntityManager 직접 사용 지양

가능하면 Repository 사용

---

### Entity를 API 응답으로 사용 금지

DTO 사용

---

### Transaction 범위 최소화

필요한 로직에만 적용

---

## 자주 하는 실수

| 실수                            | 해결             |
| ------------------------------- | ---------------- |
| Controller 비대화               | Service 분리     |
| Entity 반환                     | DTO 사용         |
| Transaction 남발                | 필요한 곳만 적용 |
| Repository에 비즈니스 로직 작성 | Service 이동     |

---

## 프로젝트 구조

```txt id="u0k9w0"
controller
service
repository
dto
entity
config
```

---

## 관련 기술

- Spring Security
- JWT
- JPA
- QueryDSL
- Redis

---

## 심화 주제

| 기능         | 설명        |
| ------------ | ----------- |
| AOP          | 공통 관심사 |
| Event        | 이벤트 처리 |
| Cache        | 캐싱        |
| Scheduler    | 배치 작업   |
| Multi Module | 모듈 분리   |
