컨테이너를 자동으로 운영하기 위한 오케스트레이션 플랫폼

---

## 목적 / 문제 해결

- 컨테이너 관리
- 자동 배포
- 자동 복구
- 스케일링

---

## 왜 필요한가

Docker만 사용

```txt
서버 장애

↓

직접 재시작
```

---

Kubernetes 사용

```txt
서버 장애

↓

자동 복구
```

---

## 핵심 개념

| 개념       | 설명               |
| ---------- | ------------------ |
| Pod        | 컨테이너 실행 단위 |
| Deployment | Pod 관리           |
| Service    | 네트워크 연결      |
| Ingress    | 외부 접근          |
| ConfigMap  | 설정               |
| Secret     | 민감 정보          |

---

## 구조

```txt
User

↓

Ingress

↓

Service

↓

Pod
```

---

## Deployment

```txt
애플리케이션 관리
```

---

## Service

```txt
로드 밸런싱
```

---

## Ingress

```txt
도메인 연결
```

---

## 실무 배포 흐름

```txt
GitHub

↓

CI

↓

Docker Build

↓

Image Push

↓

Kubernetes Deploy
```

---

## Auto Healing

```txt
Pod 종료

↓

자동 재생성
```

---

## Auto Scaling

```txt
트래픽 증가

↓

Pod 증가
```

---

## 실무에서 자주 보는 것

```txt
Deployment

Service

Ingress

Secret
```

대부분 여기서 끝

---

## 언제 필요한가

### 필요

```txt
MSA

다중 서버

대규모 서비스
```

---

### 불필요

```txt
개인 프로젝트

소규모 서비스
```

---

## Docker 와 관계

```txt
Docker
  ↓
Kubernetes
```

Docker 위에서 동작

---

## 자주 하는 실수

| 나쁜 예           | 이유        |
| ----------------- | ----------- |
| Docker 없이 학습  | 이해 어려움 |
| YAML 암기         | 의미 없음   |
| 모든 기능 학습    | 범위 과도   |
| 로컬부터 K8s 사용 | 과한 복잡도 |

---

## 학습 순서

```txt
Docker

↓

Docker Compose

↓

CI/CD

↓

Kubernetes
```

---

## 이것만 기억하기

```txt
Pod

Deployment

Service

Ingress

이 4개가 핵심
```
