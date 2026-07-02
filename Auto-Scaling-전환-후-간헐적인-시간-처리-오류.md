# Auto Scaling 전환 후 간헐적인 시간 처리 오류 

## 문제 상황

기존 단일 EC2 환경에서 서비스를 운영하다가 Auto Scaling Group(ASG)을 적용한 이후 배포 환경에서만 시간 처리 기능이 간헐적으로 정상 동작하지 않는 문제가 발생하였다.

### 발생한 증상

- 로컬 환경에서는 항상 정상 동작
- 배포 환경에서는 시간이 정상적으로 표시될 때도 있고 9시간 차이가 발생할 때도 있음
- 동일한 API를 반복 호출해도 결과가 일정하지 않음
- 개발자 도구(Network)에서 응답을 확인하면 새로고침할 때마다 이전 버전과 최신 버전의 응답이 번갈아 반환됨

---

## 원인 분석

### 1. EC2 TimeZone 확인

먼저 EC2의 시스템 시간을 확인하였다.

```bash
date
timedatectl
```

확인 결과 EC2의 TimeZone은 `Asia/Seoul`로 정상 설정되어 있었다.

### 2. Docker Container 확인

컨테이너 내부 시간도 확인하였다.

```bash
docker exec assetieum-be date
docker exec assetieum-be printenv TZ
docker exec assetieum-be printenv JAVA_TOOL_OPTIONS
```

결과

```text
TZ=Asia/Seoul
JAVA_TOOL_OPTIONS=-Duser.timezone=Asia/Seoul
```

Docker 컨테이너 역시 한국 시간으로 정상 설정되어 있었다.

### 3. Spring Boot 확인

애플리케이션에서 사용하는 TimeZone을 확인하기 위해 로그를 추가하였다.

```java
TimeZone.getDefault();
ZoneId.systemDefault();
LocalDateTime.now();
ZonedDateTime.now();
Instant.now();
```

로그 결과 JVM과 Spring Boot 모두 한국 시간으로 정상 동작하는 것을 확인하였다.

### 4. MariaDB 확인

데이터베이스 시간도 확인하였다.

```sql
SELECT NOW(),
       UTC_TIMESTAMP(),
       @@global.time_zone,
       @@session.time_zone;
```

또한 시간 컬럼 타입도 확인하였다.

```sql
SHOW COLUMNS FROM notifications;
```

모든 컬럼이 `DATETIME` 타입으로 생성되어 있었으며 시간 변환 문제는 없었다.

### 5. Docker 이미지 확인

실행 중인 컨테이너와 ECR의 최신 이미지를 비교하였다.

```bash
docker inspect assetieum-be --format='{{.Image}}'
aws ecr describe-images ...
```

두 이미지의 Digest가 동일하여 최신 버전이 정상적으로 배포된 것을 확인하였다.

### 6. API 응답 확인

브라우저 개발자 도구(Network)에서 응답을 반복 확인하던 중 새로고침할 때마다 응답 내용이 변경되는 현상을 발견하였다.

- 어떤 요청은 최신 버전
- 어떤 요청은 이전 버전

동일한 API 요청인데 응답이 번갈아 변경되는 것을 통해 애플리케이션 내부 문제가 아니라 서로 다른 서버에서 응답하고 있을 가능성을 의심하였다.

---

## 원인

Auto Scaling 적용 이전에 사용하던 기존 EC2 인스턴스가 종료되지 않은 상태로 남아 있었으며 ALB가 기존 EC2와 Auto Scaling Group에서 생성된 EC2 모두에게 트래픽을 분산하고 있었다.

따라서

- 기존 EC2 → 이전 버전 애플리케이션
- ASG EC2 → 최신 버전 애플리케이션

이 동시에 서비스되면서 요청이 어느 서버로 전달되느냐에 따라 응답이 달라지고 시간 처리 기능도 정상 동작과 이전 버전 동작이 번갈아 나타났다.

---

## 해결 방법

- 기존 단일 EC2 인스턴스를 종료
- ALB가 Auto Scaling Group의 EC2만 대상으로 트래픽을 분산하도록 수정

---

## 결과

- 시간 처리 기능 정상 동작
- 새로고침 시 응답 변경 현상 해결
- 모든 요청이 최신 버전에서 처리
- 로컬과 배포 환경의 결과 일치

---

## 회고

처음에는 TimeZone 설정 문제를 의심하여 EC2, Docker, Spring Boot, MariaDB, Docker 이미지까지 모두 점검하였다.

그러나 실제 원인은 Auto Scaling 전환 과정에서 기존 EC2가 함께 서비스되고 있었던 인프라 구성 문제였다.

이번 경험을 통해 배포 환경의 문제를 분석할 때는 애플리케이션뿐 아니라 ALB, Target Group, Auto Scaling Group 등 인프라 구성도 함께 점검하는 것이 중요하다는 점을 배울 수 있었다.