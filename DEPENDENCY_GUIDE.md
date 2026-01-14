# Cursor 프로젝트에서 외부 라이브러리 디펜던시 추가하는 법

Cursor는 VS Code 기반의 AI 코드 에디터로, 기존 개발 환경과 동일한 방식으로 디펜던시를 관리합니다. 프로젝트 유형에 따라 아래 방법을 따르세요.

---

## 📦 JavaScript / TypeScript (Node.js)

### npm 사용
```bash
# 프로덕션 디펜던시 추가
npm install <패키지명>

# 개발 디펜던시 추가
npm install --save-dev <패키지명>

# 특정 버전 설치
npm install <패키지명>@<버전>
```

### yarn 사용
```bash
# 프로덕션 디펜던시 추가
yarn add <패키지명>

# 개발 디펜던시 추가
yarn add --dev <패키지명>
```

### pnpm 사용
```bash
# 프로덕션 디펜던시 추가
pnpm add <패키지명>

# 개발 디펜던시 추가
pnpm add -D <패키지명>
```

**예시:**
```bash
npm install axios
npm install --save-dev typescript @types/node
```

---

## 🐍 Python

### pip 사용
```bash
# 패키지 설치
pip install <패키지명>

# 특정 버전 설치
pip install <패키지명>==<버전>

# requirements.txt에서 설치
pip install -r requirements.txt
```

### requirements.txt 작성
```txt
requests==2.31.0
flask>=2.0.0
numpy
```

### Poetry 사용 (권장)
```bash
# 프로덕션 디펜던시 추가
poetry add <패키지명>

# 개발 디펜던시 추가
poetry add --group dev <패키지명>
```

### pipenv 사용
```bash
pipenv install <패키지명>
pipenv install --dev <패키지명>
```

---

## ☕ Java

### Maven (pom.xml)
`pom.xml` 파일에 디펜던시 추가:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>3.2.0</version>
    </dependency>
</dependencies>
```

디펜던시 다운로드:
```bash
mvn dependency:resolve
# 또는
mvn install
```

### Gradle (build.gradle)
```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web:3.2.0'
    testImplementation 'junit:junit:4.13.2'
}
```

Kotlin DSL (build.gradle.kts):
```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web:3.2.0")
    testImplementation("junit:junit:4.13.2")
}
```

디펜던시 다운로드:
```bash
./gradlew build
# 또는
gradle dependencies
```

---

## 🦀 Rust

### Cargo.toml
```toml
[dependencies]
serde = "1.0"
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
criterion = "0.5"
```

```bash
cargo build
```

---

## 🐹 Go

```bash
# 모듈 초기화 (처음 한 번)
go mod init <모듈명>

# 디펜던시 추가
go get <패키지경로>

# 예시
go get github.com/gin-gonic/gin
```

---

## 💎 Ruby

### Gemfile
```ruby
source 'https://rubygems.org'

gem 'rails', '~> 7.0'
gem 'rspec', group: :development
```

```bash
bundle install
```

---

## 🔧 Cursor에서 터미널 사용하기

1. **터미널 열기**: `Ctrl+`` (백틱) 또는 `Cmd+`` (Mac)
2. **명령 팔레트**: `Ctrl+Shift+P` → "Terminal: Create New Terminal"
3. 위의 명령어들을 터미널에서 실행

---

## 💡 Cursor AI 활용 팁

Cursor의 AI 기능을 활용하면 디펜던시 관리가 더 쉬워집니다:

1. **Cmd+K (또는 Ctrl+K)**: 코드 에디터에서 AI에게 "axios 라이브러리 설치해줘" 요청
2. **Composer (Cmd+I)**: 프로젝트 전체 맥락에서 필요한 라이브러리 추천 받기
3. **Chat (Cmd+L)**: 특정 기능 구현에 필요한 라이브러리 추천 요청

### AI에게 요청하는 예시:
- "이 프로젝트에 HTTP 요청을 위한 라이브러리를 추가해줘"
- "테스트 프레임워크 설정해줘"
- "TypeScript 타입 정의 패키지를 추가해줘"

---

## ⚠️ 주의사항

1. **버전 관리**: 가능하면 특정 버전을 명시하여 재현 가능한 빌드를 유지하세요.
2. **보안**: 최신 버전을 사용하여 보안 취약점을 방지하세요.
3. **라이선스**: 외부 라이브러리의 라이선스를 확인하세요.
4. **lock 파일**: `package-lock.json`, `yarn.lock`, `poetry.lock` 등의 lock 파일을 버전 관리에 포함하세요.

---

## 📚 추가 리소스

- [npm 공식 문서](https://docs.npmjs.com/)
- [PyPI (Python Package Index)](https://pypi.org/)
- [Maven Central Repository](https://search.maven.org/)
- [crates.io (Rust)](https://crates.io/)
- [pkg.go.dev (Go)](https://pkg.go.dev/)
