Node.js 기반의 백엔드 프레임워크이다.

Spring Boot와 유사한 구조를 제공하며 대규모 서비스 개발에 적합하다.

---

## 주요 기능

- REST API
- Dependency Injection
- Validation
- Authentication
- Authorization
- WebSocket
- Microservice

---

## 핵심 개념

NestJS를 이해하기 위한 핵심 개념

| 개념      | 설명                  |
| --------- | --------------------- |
| DI        | 의존성 주입           |
| Module    | 기능 단위             |
| Provider  | DI 대상               |
| Decorator | 메타데이터 정의       |
| Metadata  | NestJS 동작 기반      |
| Lifecycle | 애플리케이션 생명주기 |

---

## 동작 흐름

```txt
Request
↓
Middleware
↓
Guard
↓
Pipe
↓
Controller
↓
Service
↓
Repository
↓
Database
```

---

## 이것만 기억하기

```txt
@Module
@Controller
@Injectable
DTO
Guard
```

---

## 실무에서 가장 많이 사용하는 기능

| 기능             | 용도          | 설명            |
| ---------------- | ------------- | --------------- |
| Controller       | API 작성      | @Get, @Post     |
| Service          | 비즈니스 로직 | 핵심 로직       |
| DTO              | 요청 검증     | class-validator |
| Pipe             | Validation    | ValidationPipe  |
| Guard            | 인증          | JWT             |
| Interceptor      | 공통 처리     | Logging         |
| Exception Filter | 예외 처리     | 공통 응답       |

---

## 실무 프로젝트 구조

```txt
src

├─ auth
├─ users
├─ posts
├─ common
├─ config
└─ main.ts
```

---

## 실무 패턴

### 계층 분리

| 계층       | 역할          |
| ---------- | ------------- |
| Controller | 요청/응답     |
| Service    | 비즈니스 로직 |
| Repository | 데이터 접근   |
| DTO        | 검증          |
| Guard      | 인증/인가     |

```txt
Controller
↓
Service
↓
Repository
```

### JWT 인증

```txt
Login
↓
JWT 발급
↓
Guard 검증
↓
Controller 접근
```

### Prisma 조합

```txt
NestJS
↓
Prisma
↓
PostgreSQL
```

최근 가장 많이 사용하는 조합 중 하나이다.

---

## 주의사항

### 1. Controller 비대화 금지

비즈니스 로직은 Service에 위임한다.

### 2. DTO 없이 Request 사용 금지

ValidationPipe와 DTO를 함께 사용한다.

### 3. Guard 대신 Controller 분기 금지

인증/인가는 Guard에서 처리한다.

### 4. Module 단위 유지

Auth, User, Post 단위로 분리한다.

---

## 자주 하는 질문

### Q. Express 대신 NestJS를 사용하는 이유는?

구조, DI, 테스트, 유지보수에 강점이 있다.

### Q. Spring 개발자가 적응하기 쉬운가?

매우 쉽다.

### Q. TypeORM과 Prisma 중 무엇을 사용하는가?

최근에는 Prisma 사용 비율이 높다.

---

## 관련 기술

- TypeScript
- Prisma
- PostgreSQL
- JWT
- Swagger
- Docker

---

## 심화 주제

- Dynamic Module
- Custom Decorator
- CQRS
- Event Driven Architecture
- Microservice
