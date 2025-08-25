# Eureka Server

Spring Cloud Netflix Eureka Server를 기반으로 한 **서비스 디스커버리 & 레지스트리 서버**입니다.
마이크로서비스 아키텍처에서 각 서비스들이 서로를 찾고 통신할 수 있도록 중앙 집중식 서비스 레지스트리 기능을 제공합니다.

## 📦 기술 스택

- **Java**: OpenJDK 17
- **Spring Boot**: 3.5.4  
- **Spring Cloud**: 2025.0.0
- **Build Tool**: Gradle 8.14.3

## 🚀 핵심 기능

- **서비스 디스커버리**: 마이크로서비스 위치 정보 관리 & 조회
- **헬스 체크**: 하트비트 기반 서비스 상태 모니터링  
- **자가 보호 모드**: 네트워크 장애 시 서비스 안정성 보장
- **웹 대시보드**: 등록된 서비스 시각적 모니터링

## ⚙️ 빠른 시작

### 사전 요구사항
- Java 17+
- Config Server 실행 중 (http://localhost:8888)

### 빌드 & 실행
```bash
# 빌드
./gradlew build

# 로컬 실행
./gradlew bootRun

# 환경별 실행
./gradlew bootRun --args='--spring.profiles.active=dev'
java -jar build/libs/eureka-server-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

## 📊 접속 & 모니터링

### 주요 URL
- **웹 대시보드**: http://localhost:8761
- **헬스체크**: http://localhost:8761/actuator/health  
- **메트릭**: http://localhost:8761/actuator/metrics
- **앱 정보**: http://localhost:8761/actuator/info

## 🔗 클라이언트 연동

마이크로서비스에서 Eureka에 등록:

```yaml
# 클라이언트 서비스의 application.yml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

## 📋 추가 문서

상세 정보는 `docs/` 폴더 참고:
- [`advancement-plan.md`](docs/advancement-plan.md) - 고도화 계획
- [`config-repository-setup.md`](docs/config-repository-setup.md) - Config Repository 설정