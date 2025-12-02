# Hibernate Core 5.6.15 Final → 6.6.13 Final 업그레이드 가이드

## 1. 주요 변경사항

### 1.1 Java 버전 요구사항
- **5.6.15**: Java 8 이상
- **6.6.13**: **Java 11 이상** 필수
  - Java 8 지원 중단
  - Java 17 이상 권장

### 1.2 Jakarta EE 마이그레이션
- **5.6.15**: `javax.persistence.*` 패키지 사용
- **6.6.13**: **`jakarta.persistence.*` 패키지로 완전 전환**
  - 모든 JPA 어노테이션이 `javax.*` → `jakarta.*`로 변경
  - 예: `javax.persistence.Entity` → `jakarta.persistence.Entity`
  - `javax.persistence.*` import를 모두 `jakarta.persistence.*`로 변경 필요

### 1.3 Dialect 클래스 구조 변경
- **5.6.15**: `org.hibernate.dialect.Dialect`는 추상 클래스
- **6.6.13**: `org.hibernate.dialect.Dialect`는 **인터페이스**로 변경
  - 기존 Dialect 구현체들이 대부분 변경됨
  - 커스텀 Dialect 구현 시 인터페이스 구현 방식으로 변경 필요

### 1.4 SQL 생성 및 실행 방식 변경
- **SQL 표준 준수 강화**
  - 더 엄격한 SQL 표준 준수
  - 일부 데이터베이스별 특화 기능 사용 방식 변경
- **쿼리 실행 최적화**
  - 배치 처리 방식 개선
  - 연결 풀 관리 개선

### 1.5 API 변경사항

#### SessionFactory API
```java
// 5.6.15
SessionFactory sessionFactory = configuration.buildSessionFactory();

// 6.6.13
SessionFactory sessionFactory = configuration.buildSessionFactory(
    new StandardServiceRegistryBuilder().build()
);
```

#### EntityManagerFactory API
- Jakarta Persistence API 사용으로 인한 변경
- `javax.persistence.*` → `jakarta.persistence.*`

#### Criteria API
- Jakarta Criteria API로 전환
- 일부 메서드 시그니처 변경

### 1.6 설정 파일 변경사항

#### persistence.xml
```xml
<!-- 5.6.15 -->
<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
             http://xmlns.jcp.org/xml/ns/persistence/persistence_2_2.xsd"
             version="2.2">

<!-- 6.6.13 -->
<persistence xmlns="https://jakarta.ee/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="https://jakarta.ee/xml/ns/persistence
             https://jakarta.ee/xml/ns/persistence/persistence_3_0.xsd"
             version="3.0">
```

#### hibernate.cfg.xml
- 네임스페이스 변경 (Jakarta EE)
- 일부 설정 속성명 변경

### 1.7 의존성 변경사항

#### Maven
```xml
<!-- 5.6.15 -->
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>5.6.15.Final</version>
</dependency>

<!-- 6.6.13 -->
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>6.6.13.Final</version>
</dependency>
```

#### Gradle
```gradle
// 5.6.15
implementation 'org.hibernate:hibernate-core:5.6.15.Final'

// 6.6.13
implementation 'org.hibernate.orm:hibernate-core:6.6.13.Final'
```

### 1.8 제거된 기능
- `org.hibernate.id.UUIDGenerator`의 일부 메서드 제거
- 일부 deprecated API 완전 제거
- 레거시 호환성 모드 제거

### 1.9 성능 개선사항
- 쿼리 실행 성능 향상
- 메모리 사용량 최적화
- 연결 풀 관리 개선
- 배치 처리 성능 향상

---

## 2. Dialect 변경사항 및 마이그레이션 가이드

### 2.1 Dialect 클래스 구조 변경

#### 5.6.15 구조
```java
public abstract class Dialect {
    // 추상 클래스
    // 여러 추상 메서드와 구현 메서드 혼합
}
```

#### 6.6.13 구조
```java
public interface Dialect {
    // 인터페이스로 변경
    // 기본 구현은 AbstractDialect에서 제공
}
```

### 2.2 주요 Dialect 클래스 변경사항

#### MySQL Dialect
- **5.6.15**: `org.hibernate.dialect.MySQLDialect`
- **6.6.13**: `org.hibernate.dialect.MySQLDialect` (유지)
  - 버전별 Dialect 클래스:
    - `MySQLDialect` (기본)
    - `MySQL8Dialect`
    - `MySQL57Dialect`
    - `MySQL55Dialect` (deprecated)

#### PostgreSQL Dialect
- **5.6.15**: `org.hibernate.dialect.PostgreSQLDialect`
- **6.6.13**: `org.hibernate.dialect.PostgreSQLDialect` (유지)
  - 버전별 Dialect 클래스:
    - `PostgreSQLDialect` (기본)
    - `PostgreSQL10Dialect`
    - `PostgreSQL9Dialect` (deprecated)

#### Oracle Dialect
- **5.6.15**: `org.hibernate.dialect.OracleDialect`
- **6.6.13**: `org.hibernate.dialect.OracleDialect` (유지)
  - 버전별 Dialect 클래스:
    - `OracleDialect` (기본)
    - `Oracle12cDialect`
    - `Oracle10gDialect` (deprecated)

#### SQL Server Dialect
- **5.6.15**: `org.hibernate.dialect.SQLServerDialect`
- **6.6.13**: `org.hibernate.dialect.SQLServerDialect` (유지)
  - 버전별 Dialect 클래스:
    - `SQLServerDialect` (기본)
    - `SQLServer2012Dialect`
    - `SQLServer2008Dialect` (deprecated)

### 2.3 커스텀 Dialect 마이그레이션 방법

#### 5.6.15 커스텀 Dialect 예제
```java
public class CustomDialect extends MySQLDialect {
    @Override
    public String getLimitString(String sql, int offset, int limit) {
        // 구현
    }
    
    @Override
    public boolean supportsLimit() {
        return true;
    }
}
```

#### 6.6.13 커스텀 Dialect 예제
```java
public class CustomDialect extends MySQLDialect {
    // Dialect가 인터페이스이지만, 
    // AbstractDialect를 상속받아 구현하는 방식은 유지
    
    @Override
    public String getLimitString(String sql, int offset, int limit) {
        // 구현 방식은 유사하지만 일부 메서드 시그니처 변경 가능
    }
    
    // supportsLimit() 같은 메서드는 제거되거나 변경됨
    // 대신 다른 방식으로 처리
}
```

### 2.4 Dialect 등록 방법 변경

#### persistence.xml
```xml
<!-- 5.6.15 -->
<property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect"/>

<!-- 6.6.13 -->
<property name="jakarta.persistence.jdbc.url" value="jdbc:mysql://..."/>
<property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect"/>
<!-- 또는 자동 감지 사용 -->
```

#### hibernate.cfg.xml
```xml
<!-- 5.6.15 -->
<property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>

<!-- 6.6.13 -->
<property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
<!-- 속성명은 동일하지만 내부 처리 방식 변경 -->
```

### 2.5 Dialect별 주요 변경사항

#### MySQL
- **변경사항**:
  - `LIMIT` 절 처리 방식 개선
  - `OFFSET` 처리 최적화
  - JSON 타입 지원 강화
- **마이그레이션 작업**:
  - 기존 Dialect 클래스명 유지 (대부분 호환)
  - 특정 MySQL 버전 사용 시 버전별 Dialect 사용 권장

#### PostgreSQL
- **변경사항**:
  - `ARRAY` 타입 처리 개선
  - `JSONB` 타입 지원 강화
  - `UUID` 타입 처리 개선
- **마이그레이션 작업**:
  - PostgreSQL 10 이상 사용 시 `PostgreSQL10Dialect` 권장
  - 기존 `PostgreSQLDialect`도 동작하지만 일부 기능 제한

#### Oracle
- **변경사항**:
  - `SEQUENCE` 처리 방식 개선
  - `ROWID` 처리 개선
  - 12c 이상 기능 활용 강화
- **마이그레이션 작업**:
  - Oracle 12c 이상 사용 시 `Oracle12cDialect` 권장
  - `OracleDialect`는 레거시 지원용

#### SQL Server
- **변경사항**:
  - `OFFSET/FETCH` 절 처리 개선
  - `IDENTITY` 컬럼 처리 개선
  - SQL Server 2012 이상 기능 활용
- **마이그레이션 작업**:
  - SQL Server 2012 이상 사용 시 `SQLServer2012Dialect` 권장

### 2.6 Dialect 자동 감지 개선

#### 6.6.13에서의 자동 감지
```java
// JDBC URL을 기반으로 자동으로 적절한 Dialect 선택
// 명시적으로 지정하지 않아도 대부분의 경우 자동 감지됨
```

### 2.7 마이그레이션 체크리스트

#### Dialect 관련 마이그레이션 작업

1. **Dialect 클래스 확인**
   - [ ] 사용 중인 Dialect 클래스가 6.6.13에서도 지원되는지 확인
   - [ ] 커스텀 Dialect 사용 시 인터페이스 기반으로 재구현

2. **설정 파일 업데이트**
   - [ ] `persistence.xml`의 네임스페이스 변경 (Jakarta EE)
   - [ ] `hibernate.dialect` 속성 확인
   - [ ] 데이터베이스 버전에 맞는 Dialect 선택

3. **코드 변경**
   - [ ] `javax.persistence.*` → `jakarta.persistence.*` 변경
   - [ ] Dialect 관련 코드 검토 및 수정

4. **테스트**
   - [ ] 각 Dialect별 쿼리 실행 테스트
   - [ ] 커스텀 SQL 쿼리 검증
   - [ ] 데이터베이스별 특화 기능 테스트

5. **성능 검증**
   - [ ] 쿼리 실행 성능 비교
   - [ ] 연결 풀 사용량 확인
   - [ ] 배치 처리 성능 확인

### 2.8 주의사항

1. **하위 호환성**
   - 일부 Dialect의 특정 기능이 변경되거나 제거될 수 있음
   - 커스텀 SQL 쿼리 사용 시 검증 필수

2. **데이터베이스 버전**
   - 최신 데이터베이스 버전 사용 시 버전별 Dialect 사용 권장
   - 레거시 Dialect는 deprecated 될 수 있음

3. **커스텀 Dialect**
   - 커스텀 Dialect 사용 시 인터페이스 기반으로 재구현 필요
   - `AbstractDialect`를 상속받아 구현하는 방식 권장

---

## 3. 마이그레이션 단계별 가이드

### 3.1 사전 준비
1. Java 11 이상 설치 확인
2. 프로젝트 백업
3. 현재 사용 중인 Hibernate 기능 목록 작성

### 3.2 의존성 업데이트
1. Maven/Gradle 의존성 업데이트
2. 관련 라이브러리 버전 확인 (Spring 등)

### 3.3 코드 변경
1. `javax.*` → `jakarta.*` 패키지 변경
2. API 변경사항 적용
3. Dialect 설정 확인

### 3.4 테스트
1. 단위 테스트 실행
2. 통합 테스트 실행
3. 성능 테스트

### 3.5 배포
1. 스테이징 환경 배포
2. 프로덕션 배포

---

## 4. 참고 자료

- [Hibernate 6.0 Migration Guide](https://github.com/hibernate/hibernate-orm/blob/6.0/migration-guide.adoc)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Hibernate 6.6 Documentation](https://docs.jboss.org/hibernate/orm/6.6/)

---

## 5. 요약

### 주요 변경사항
- ✅ Java 11 이상 필수
- ✅ Jakarta EE 9+ 마이그레이션 (`javax.*` → `jakarta.*`)
- ✅ Dialect가 인터페이스로 변경
- ✅ SQL 표준 준수 강화
- ✅ 성능 개선

### Dialect 마이그레이션
- ✅ 대부분의 표준 Dialect는 클래스명 유지
- ✅ 데이터베이스 버전에 맞는 Dialect 선택 권장
- ✅ 커스텀 Dialect는 인터페이스 기반으로 재구현 필요
- ✅ 자동 감지 기능 개선
