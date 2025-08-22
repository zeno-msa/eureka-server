# Eureka Server

## 📋 프로젝트 개요

이 프로젝트는 **Spring Cloud Netflix Eureka Server**를 기반으로 한 **서비스 디스커버리 및 레지스트리 서버**입니다. 마이크로서비스 아키텍처에서 각 서비스들이 서로를 찾고 통신할 수 있도록 중앙 집중식 서비스 레지스트리 기능을 제공합니다.

### 🎯 주요 목적
- **서비스 디스커버리**: 마이크로서비스들의 위치 정보 관리
- **부하 분산**: 클라이언트 측 로드 밸런싱 지원  
- **장애 감지**: 서비스 상태 모니터링 및 자동 제거
- **고가용성**: 네트워크 장애 시 서비스 보호

## 🏗️ 아키텍처

```
┌─────────────────┐    register    ┌─────────────────┐
│   Service A     │ ──────────────▶│  Eureka Server  │
│   (8080)        │                │    (8761)       │
└─────────────────┘                └─────────────────┘
                                           ▲
┌─────────────────┐    discover            │
│   Service B     │ ──────────────────────┘
│   (8081)        │                         
└─────────────────┘                         
```

## 📦 기술 스택

- **Java**: OpenJDK 17
- **Spring Boot**: 3.5.4
- **Spring Cloud**: 2025.0.0  
- **Build Tool**: Gradle 8.14.3
- **Configuration**: Spring Cloud Config Client
- **Monitoring**: Spring Boot Actuator

## 🚀 주요 기능

### 1. 서비스 레지스트리
- 마이크로서비스 등록/해제
- 서비스 인스턴스 상태 관리
- 메타데이터 저장 및 조회

### 2. 헬스 체크
- 하트비트 기반 서비스 상태 확인
- 자동 장애 감지 및 인스턴스 제거
- 자가 보호 모드를 통한 안정성 보장

### 3. 모니터링 및 관리
- Spring Boot Actuator 통한 메트릭 수집
- 웹 대시보드를 통한 시각적 모니터링
- 환경별 설정 관리

## ⚙️ 설정 구성

### Config Client 설정

이 서버는 **Spring Cloud Config Client**로 구성되어 중앙 집중식 설정 관리를 사용합니다.

#### 설정 파일 구조
- **`bootstrap.yml`**: Config Server 연결 설정 (가장 먼저 로드)
- **`application.yml`**: 로컬 기본 설정 (Config Server 설정으로 오버라이드)
- **환경별 프로파일**: Config Repository에서 관리

#### `bootstrap.yml` (Config Server 연결)
```yaml
spring:
  application:
    name: eureka-server  # Config Repository 폴더명과 일치
  cloud:
    config:
      uri: http://localhost:8888  # Config Server 주소
      fail-fast: false  # Config Server 장애 시에도 시작
```

### 환경별 프로파일

#### `application.yml` (기본 설정)
```yaml
server:
  port: 8761
spring:
  profiles:
    active: local
eureka:
  server:
    enable-self-preservation: true  # 운영 안정성 확보
```

**설정 이유:**
- 표준 Eureka 포트 8761 사용으로 규칙 준수
- 자가 보호 모드 활성화로 네트워크 장애 시 안정성 확보
- 기본 프로파일을 local로 설정하여 개발 편의성 제공

#### `application-local.yml` (로컬 개발)
```yaml
eureka:
  server:
    enable-self-preservation: false  # 빠른 테스트
  instance:
    lease-renewal-interval-in-seconds: 5  # 빠른 갱신
```

**설정 이유:**
- 자가 보호 모드 비활성화: 개발 중 서비스 재시작이 잦아 죽은 인스턴스 즉시 제거 필요
- 짧은 갱신 주기: 로컬 환경에서 빠른 피드백을 위해

#### `application-dev.yml` (개발 환경)
```yaml
logging:
  level:
    com.netflix.eureka: DEBUG  # 상세 로그
management:
  endpoints:
    web:
      exposure:
        include: "*"  # 모든 엔드포인트 노출
```

**설정 이유:**
- DEBUG 로그: 개발 과정에서 상세한 디버깅 정보 필요
- 전체 Actuator 엔드포인트 노출: 개발팀이 모든 메트릭에 접근 가능

#### `application-prod.yml` (운영 환경)
```yaml
logging:
  level:
    com.netflix.eureka: WARN  # 필수 로그만
  file:
    name: logs/eureka-server.log  # 파일 로깅
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics  # 제한적 노출
```

**설정 이유:**
- WARN 레벨 로깅: 운영 환경에서 불필요한 로그 최소화로 성능 확보
- 파일 로깅: 운영 모니터링 및 장애 분석을 위한 로그 보존
- 제한적 엔드포인트 노출: 보안을 위해 필수 모니터링 정보만 제공

### Actuator 설정

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,env
  endpoint:
    health:
      show-details: always
```

**설정 이유:**
- `health`: 서비스 상태 확인용 (로드 밸런서 헬스체크)
- `info`: 애플리케이션 정보 제공
- `metrics`: 성능 모니터링용 메트릭 수집
- `env`: 환경 설정 확인 (문제 해결용)

## 🔧 빌드 및 실행

### 전제 조건
1. **Config Server가 먼저 실행 중**이어야 합니다 (`http://localhost:8888`)
2. Config Repository에 `eureka-server` 설정 파일들이 있어야 합니다

### 빌드
```bash
./gradlew build
```

### 실행
```bash
# Config Server 연결 상태 확인 후 시작
curl http://localhost:8888/eureka-server/default

# 로컬 환경 (Config Server에서 설정 로드)
./gradlew bootRun --args='--spring.profiles.active=local'

# 개발 환경
./gradlew bootRun --args='--spring.profiles.active=dev'

# 운영 환경  
java -jar build/libs/eureka-server-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

### Config Server 장애 시 실행
```bash
# fail-fast=false 이므로 Config Server 없이도 로컬 설정으로 시작 가능
./gradlew bootRun
```

## 📊 모니터링

### 웹 대시보드
- **URL**: http://localhost:8761
- **기능**: 등록된 서비스 목록, 상태 확인

### Actuator 엔드포인트
- **헬스체크**: http://localhost:8761/actuator/health
- **메트릭**: http://localhost:8761/actuator/metrics  
- **애플리케이션 정보**: http://localhost:8761/actuator/info
- **Config 정보**: http://localhost:8761/actuator/env
- **설정 리프레시**: http://localhost:8761/actuator/refresh (POST)

## 🛡️ 자가 보호 모드 (Self Preservation Mode)

### 동작 원리
네트워크 장애 시 정상 서비스 인스턴스를 보호하는 핵심 기능:

1. **정상 상황**: 클라이언트들이 정기적으로 하트비트 전송 (30초 주기)
2. **장애 상황**: 하트비트 수신이 임계값(85%) 이하로 떨어짐
3. **보호 모드 활성화**: 인스턴스 제거 중단, 기존 등록 정보 유지

### 환경별 설정
- **운영**: `enable-self-preservation: true` (안정성 우선)
- **개발**: `enable-self-preservation: false` (빠른 테스트 우선)

## 🔗 클라이언트 연동

서비스에서 Eureka에 등록하려면:

```yaml
# 클라이언트 서비스의 application.yml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true
```

## 📈 성능 특성

### 메모리 사용량
- **기본**: ~200MB (JVM 포함)
- **대규모**: 서비스 100개당 ~50MB 추가

### 응답 시간
- **서비스 등록**: <100ms
- **서비스 조회**: <50ms
- **하트비트 처리**: <10ms

## 🚨 알려진 제약사항

1. **단일 장애점**: 현재 단일 인스턴스 구성 (고가용성 구성 필요 시 클러스터링)
2. **Eventually Consistent**: 서비스 정보 전파에 최대 30초 지연 가능
3. **메모리 기반**: 서버 재시작 시 등록 정보 초기화

## 📋 향후 개발 계획

자세한 확장 계획은 `docs/ADVANCED-FEATURES.md` 참고:

### Phase 1 (단기)
- [ ] 모니터링 대시보드 구축
- [ ] 로그 수집 시스템 연동

### Phase 2 (중기)  
- [ ] 클러스터링 구성 (3대 서버)
- [ ] 성능 모니터링 및 튜닝

### Phase 3 (장기)
- [ ] 다중 리전 지원
- [ ] 고급 보안 기능

## 📚 추가 문서

더 자세한 정보는 다음 문서들을 참고하세요:
- **설정 가이드**: [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) - 설정 파일별 상세 설명
- **기능 설명**: [`docs/FEATURES.md`](docs/FEATURES.md) - 각 기능의 작동 원리
- **운영 가이드**: [`docs/OPERATIONS.md`](docs/OPERATIONS.md) - 일상 운영 및 장애 대응
- **고급 기능**: [`docs/ADVANCED-FEATURES.md`](docs/ADVANCED-FEATURES.md) - 향후 확장 계획
- **Config Repository**: [`docs/CONFIG-REPOSITORY-GUIDE.md`](docs/CONFIG-REPOSITORY-GUIDE.md) - Config Server용 설정 파일 가이드

## 📞 문의

프로젝트 관련 문의나 이슈는 다음을 참고해 주세요:
- 설정 변경: `application-{profile}.yml` 파일 수정
- 고급 기능: `docs/ADVANCED-FEATURES.md` 문서 참고
- 문제 해결: `/actuator/health` 엔드포인트로 상태 확인