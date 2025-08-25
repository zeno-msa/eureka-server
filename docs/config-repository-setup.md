# Config Repository 설정 가이드

Eureka Server를 위한 Config Repository 설정 방법을 설명합니다.

---

## 📂 Repository 구조

```
config-repo/
├── eureka-server/
│   ├── eureka-server.yml           # 기본 설정
│   ├── eureka-server-local.yml     # 로컬 환경
│   ├── eureka-server-dev.yml       # 개발 환경
│   └── eureka-server-prod.yml      # 운영 환경
└── application.yml                 # 공통 설정 (선택사항)
```

---

## 📋 설정 파일 예시

### 1. eureka-server.yml (기본 설정)

```yaml
# Eureka Server 기본 설정
server:
  port: 8761

spring:
  application:
    name: eureka-server

# Actuator 설정
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,refresh
  endpoint:
    health:
      show-details: always

# 기본 로깅 설정  
logging:
  level:
    com.netflix.eureka: INFO
    com.netflix.discovery: INFO
    root: INFO

# Eureka 서버 설정
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
  server:
    enable-self-preservation: true
    renewal-percent-threshold: 0.85
    eviction-interval-timer-in-ms: 60000

# 애플리케이션 정보
info:
  app:
    name: "Eureka Server"
    description: "Service Discovery & Registry Server" 
    version: "1.0.0"
```

### 2. eureka-server-local.yml (로컬 개발)

```yaml
# 로컬 개발 환경 - 빠른 피드백 중심
logging:
  level:
    com.netflix.eureka: DEBUG
    com.netflix.discovery: DEBUG

management:
  endpoints:
    web:
      exposure:
        include: "*"  # 모든 엔드포인트 접근

eureka:
  server:
    enable-self-preservation: false      # 빠른 테스트
    eviction-interval-timer-in-ms: 5000  # 5초마다 정리
  instance:
    lease-renewal-interval-in-seconds: 5      # 5초 갱신
    lease-expiration-duration-in-seconds: 10  # 10초 만료

info:
  environment: "local"
  config-source: "Config Server - Local Profile"
```

### 3. eureka-server-prod.yml (운영 환경)  

```yaml
# 운영 환경 - 안정성 & 성능 중심
logging:
  level:
    com.netflix.eureka: WARN
    com.netflix.discovery: WARN
    root: INFO
  file:
    name: "/var/log/eureka-server/eureka-server.log"
  logback:
    rollingpolicy:
      max-file-size: 100MB
      max-history: 30
      total-size-cap: 3GB

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics  # 필수만 노출
  endpoint:
    health:
      show-details: when-authorized

eureka:
  server:
    enable-self-preservation: true       # 안정성 우선
    renewal-percent-threshold: 0.85      # 표준 임계값
    eviction-interval-timer-in-ms: 60000 # 표준 정리 주기
    response-cache-update-interval-ms: 30000
    response-cache-auto-expiration-in-seconds: 180
  instance:
    lease-renewal-interval-in-seconds: 30     # 표준 갱신
    lease-expiration-duration-in-seconds: 90  # 표준 만료

info:
  environment: "production"
  config-source: "Config Server - Production Profile"
  sla: "99.9% uptime"

# JVM 최적화 설정
server:
  tomcat:
    threads:
      max: 200
      min-spare: 10
    max-connections: 8192
```

---

## 🔧 Config Server 연결 설정

### bootstrap.yml (Eureka Server 프로젝트)

```yaml
spring:
  application:
    name: eureka-server    # Config Repository 폴더명과 일치
  cloud:
    config:
      uri: http://localhost:8888  # Config Server URL
      fail-fast: false            # Config Server 장애 시에도 시작
      retry:
        initial-interval: 1000
        max-attempts: 6
        max-interval: 2000
```

---

## 📊 설정 검증

### Config Server에서 설정 확인

```bash
# 기본 설정 조회
curl http://localhost:8888/eureka-server/default

# 환경별 설정 조회
curl http://localhost:8888/eureka-server/local
curl http://localhost:8888/eureka-server/dev
curl http://localhost:8888/eureka-server/prod

# JSON 포맷으로 확인
curl http://localhost:8888/eureka-server/prod | jq .
```

### 설정 적용 확인

```bash
# Eureka Server에서 현재 설정 확인
curl http://localhost:8761/actuator/env | jq '.propertySources[] | select(.name | contains("config"))'

# 특정 속성 확인
curl http://localhost:8761/actuator/env/eureka.server.enable-self-preservation

# 활성 프로파일 확인  
curl http://localhost:8761/actuator/env | jq '.activeProfiles'
```

### 런타임 설정 리프레시

```bash
# 1. Config Repository 변경 후 commit/push

# 2. Config Server 리프레시
curl -X POST http://localhost:8888/actuator/refresh

# 3. Eureka Server 리프레시
curl -X POST http://localhost:8761/actuator/refresh

# 4. 변경 확인
curl http://localhost:8761/actuator/env/logging.level.com.netflix.eureka
```

---

## 🛡️ 보안 고려사항

### 환경변수 활용

```yaml
# 민감한 정보는 환경변수로 처리
management:
  security:
    user:
      name: "${ACTUATOR_USERNAME:admin}"
      password: "${ACTUATOR_PASSWORD:secret}"

logging:
  file:
    name: "${LOG_FILE_PATH:/var/log/eureka-server/eureka-server.log}"
```

### Git Repository 보안

```yaml
# Config Server에서 private repository 접근
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/your-org/config-repo
          username: "${GITHUB_USERNAME}"
          password: "${GITHUB_TOKEN}"  # Personal Access Token 사용
```

---

## 🔍 문제 해결

### 자주 발생하는 이슈

#### Config Server 연결 실패
```bash
# 증상: Could not resolve placeholder 오류

# 해결: bootstrap.yml 확인
spring:
  cloud:
    config:
      fail-fast: false  # 임시로 false 설정
```

#### 프로파일 불일치
```bash
# 실행 시 프로파일 명시적 지정
./gradlew bootRun --args='--spring.profiles.active=dev'

# Config Server에서 프로파일별 설정 존재 확인
curl http://localhost:8888/eureka-server/dev
```

#### 설정 변경 미반영
```bash
# 캐시 클리어 후 리프레시
curl -X POST http://localhost:8888/actuator/refresh
curl -X POST http://localhost:8761/actuator/refresh
```

이 가이드를 통해 중앙 집중식 Eureka Server 설정 관리를 효과적으로 구축할 수 있습니다.