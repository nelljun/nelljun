# Hibernate Core 5.6.15 Final → 6.6.13 Final 업그레이드 가이드

## 1. 주요 변경사항

### 1.1 Java 버전 요구사항 변경
- **Hibernate 5.6.15**: Java 8 이상
- **Hibernate 6.6.13**: Java 11 이상 (필수)
  - Java 8 지원이 완전히 제거됨
  - Java 17 이상 권장

### 1.2 패키지 구조 변경
- **5.6.15**: `org.hibernate.*` 패키지 사용
- **6.6.13**: 패키지 구조는 유지되지만 일부 클래스가 이동됨
  - `org.hibernate.boot.*` 패키지의 일부 클래스 재구성
  - `org.hibernate.cfg.*` 패키지 일부 클래스 변경

### 1.3 API 변경사항

#### 1.3.1 SessionFactory 및 Configuration
```java
// Hibernate 5.6.15
Configuration configuration = new Configuration();
configuration.configure();
SessionFactory sessionFactory = configuration.buildSessionFactory();

// Hibernate 6.6.13 (권장)
StandardServiceRegistry registry = new StandardServiceRegistryBuilder()
    .configure()
    .build();
SessionFactory sessionFactory = new MetadataSources(registry)
    .buildMetadata()
    .buildSessionFactory();
```

#### 1.3.2 Criteria API 변경
- **5.6.15**: `Criteria` API 사용
- **6.6.13**: `Criteria` API가 deprecated되고 `CriteriaBuilder` 및 JPA Criteria API로 전환 권장
  - Hibernate 6에서는 JPA Criteria API를 우선적으로 사용

#### 1.3.3 Query API 변경
- `Query` 인터페이스가 `org.hibernate.query.Query`로 변경
- `setParameter()` 메서드의 동작 방식 변경
- `getResultList()` 및 `getSingleResult()` 메서드 동작 개선

### 1.4 엔티티 매핑 변경사항

#### 1.4.1 @Table 어노테이션
- `@Table`의 `catalog` 및 `schema` 속성 동작 방식 변경
- 테이블 이름 자동 생성 규칙 변경

#### 1.4.2 @Column 어노테이션
- `@Column(name = "...")` 사용 시 따옴표 처리 방식 변경
- 컬럼 이름 자동 생성 규칙 변경

#### 1.4.3 @Id 생성 전략
- `@GeneratedValue` 전략의 기본 동작 변경
- `AUTO` 전략의 동작 방식 개선

### 1.5 네이밍 전략 변경
- **5.6.15**: `PhysicalNamingStrategy` 및 `ImplicitNamingStrategy` 사용
- **6.6.13**: 
  - 기본 네이밍 전략 변경
  - `PhysicalNamingStrategyStandardImpl` 동작 방식 변경
  - 카멜케이스 → 스네이크케이스 변환 규칙 변경

### 1.6 타입 시스템 변경
- **5.6.15**: `Type` 인터페이스 기반 타입 시스템
- **6.6.13**: 
  - 새로운 타입 시스템 도입
  - `BasicType`, `CompositeType` 등 새로운 타입 계층 구조
  - 기존 `Type` 인터페이스는 deprecated

### 1.7 트랜잭션 관리
- 트랜잭션 관리 API 개선
- `Transaction` 인터페이스 메서드 변경
- 예외 처리 방식 개선

### 1.8 성능 개선
- 쿼리 실행 계획 캐싱 개선
- 세션 관리 최적화
- 배치 처리 성능 향상

### 1.9 제거된 기능
- `org.hibernate.Query` (구버전) 완전 제거
- 일부 deprecated 메서드 제거
- 레거시 API 제거

## 2. Dialect 변경사항 및 마이그레이션 작업

### 2.1 Dialect 클래스 변경

#### 2.1.1 Dialect 클래스 계층 구조 변경
- **5.6.15**: `org.hibernate.dialect.Dialect` 직접 상속
- **6.6.13**: 
  - `org.hibernate.dialect.Dialect` 계층 구조 재구성
  - `AbstractDialect` 및 `Database` enum 도입
  - Dialect 등록 방식 변경

#### 2.1.2 Dialect 클래스명 변경
일부 Dialect 클래스명이 변경되었습니다:

| Hibernate 5.6.15 | Hibernate 6.6.13 | 비고 |
|------------------|------------------|------|
| `MySQL5Dialect` | `MySQLDialect` | MySQL 5.7+ 지원 |
| `MySQL55Dialect` | `MySQLDialect` | 통합됨 |
| `MySQL57Dialect` | `MySQLDialect` | 통합됨 |
| `MySQL8Dialect` | `MySQLDialect` | 통합됨 |
| `PostgreSQL9Dialect` | `PostgreSQLDialect` | PostgreSQL 9.5+ 지원 |
| `PostgreSQL95Dialect` | `PostgreSQLDialect` | 통합됨 |
| `Oracle10gDialect` | `OracleDialect` | Oracle 10g+ 지원 |
| `Oracle12cDialect` | `OracleDialect` | 통합됨 |

### 2.2 Dialect 마이그레이션 작업

#### 2.2.1 설정 파일 변경 (hibernate.cfg.xml)
```xml
<!-- Hibernate 5.6.15 -->
<property name="hibernate.dialect">org.hibernate.dialect.MySQL5Dialect</property>

<!-- Hibernate 6.6.13 -->
<property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
```

#### 2.2.2 설정 파일 변경 (application.properties)
```properties
# Hibernate 5.6.15
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect

# Hibernate 6.6.13
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

#### 2.2.3 설정 파일 변경 (application.yml)
```yaml
# Hibernate 5.6.15
spring:
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL5Dialect

# Hibernate 6.6.13
spring:
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
```

### 2.3 커스텀 Dialect 마이그레이션

#### 2.3.1 커스텀 Dialect 클래스 수정 필요사항

**Hibernate 5.6.15 커스텀 Dialect 예시:**
```java
public class CustomDialect extends MySQL5Dialect {
    @Override
    public String getLimitString(String sql, int offset, int limit) {
        // 커스텀 구현
    }
}
```

**Hibernate 6.6.13으로 마이그레이션:**
```java
public class CustomDialect extends MySQLDialect {
    @Override
    public LimitHandler getLimitHandler() {
        return new LimitHandler() {
            @Override
            public String processSql(String sql, RowSelection selection) {
                // 커스텀 구현
            }
        };
    }
}
```

#### 2.3.2 주요 변경 메서드

1. **getLimitString() → getLimitHandler()**
   - LIMIT/OFFSET 처리 방식 변경
   - `LimitHandler` 인터페이스 사용

2. **getSelectClauseNullString() → getSelectClauseNullString()**
   - 메서드 시그니처 변경 가능성

3. **getIdentitySelectString() → getIdentitySelectString()**
   - ID 생성 쿼리 생성 방식 변경

4. **supportsLimit() → supportsLimit()**
   - LIMIT 지원 여부 확인 방식 변경

### 2.4 Dialect별 특정 변경사항

#### 2.4.1 MySQL Dialect
- `MySQL5Dialect`, `MySQL55Dialect`, `MySQL57Dialect`, `MySQL8Dialect` → `MySQLDialect`로 통합
- MySQL 5.7 이상 권장
- JSON 타입 지원 개선
- `ON DUPLICATE KEY UPDATE` 지원 개선

#### 2.4.2 PostgreSQL Dialect
- `PostgreSQL9Dialect`, `PostgreSQL95Dialect` → `PostgreSQLDialect`로 통합
- PostgreSQL 9.5 이상 권장
- JSON/JSONB 타입 지원 개선
- 배열 타입 지원 개선

#### 2.4.3 Oracle Dialect
- `Oracle10gDialect`, `Oracle12cDialect` → `OracleDialect`로 통합
- Oracle 10g 이상 지원
- 시퀀스 생성 방식 변경

#### 2.4.4 SQL Server Dialect
- `SQLServerDialect` → `SQLServerDialect` (클래스명 유지)
- SQL Server 2012 이상 권장
- OFFSET/FETCH 지원 개선

### 2.5 Dialect 자동 감지
- **5.6.15**: 수동으로 Dialect 지정 필요
- **6.6.13**: 
  - 자동 감지 기능 개선
  - `hibernate.dialect` 미지정 시 데이터베이스 메타데이터 기반 자동 선택
  - 하지만 명시적 지정 권장

### 2.6 Dialect 마이그레이션 체크리스트

- [ ] `hibernate.cfg.xml` 또는 설정 파일에서 Dialect 클래스명 변경
- [ ] 커스텀 Dialect 클래스가 있다면 상속 클래스 변경 (`MySQL5Dialect` → `MySQLDialect` 등)
- [ ] 커스텀 Dialect의 deprecated 메서드 교체
- [ ] LIMIT/OFFSET 처리 로직이 있다면 `getLimitHandler()` 방식으로 변경
- [ ] 데이터베이스 버전 확인 (최소 요구사항 충족 여부)
- [ ] 테스트 환경에서 Dialect 동작 확인
- [ ] 프로덕션 환경 배포 전 충분한 테스트 수행

## 3. 추가 고려사항

### 3.1 의존성 관리
- Hibernate 6.6.13은 Jakarta EE 9+ 기반 (Java EE 8 이하 미지원)
- `javax.persistence.*` → `jakarta.persistence.*` 패키지 변경 필요
- Spring Boot 3.x 이상과 함께 사용 권장

### 3.2 호환성
- 기존 Hibernate 5.x 코드와의 호환성 문제 가능
- 점진적 마이그레이션 권장
- 충분한 테스트 필수

### 3.3 성능 모니터링
- 업그레이드 후 쿼리 성능 모니터링
- 세션 관리 최적화 확인
- 캐시 동작 확인

## 4. 참고 자료
- [Hibernate 6 Migration Guide](https://docs.jboss.org/hibernate/orm/6.6/migration-guide/)
- [Hibernate 6 User Guide](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html)
- [Hibernate 6 Dialect Documentation](https://docs.jboss.org/hibernate/orm/6.6/javadocs/org/hibernate/dialect/package-summary.html)
