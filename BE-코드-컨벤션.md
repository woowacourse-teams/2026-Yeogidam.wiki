<p>이 문서는 새로운 팀원이 프로젝트의 코드 작성 규칙을 빠르게 이해하고 동일한 기준으로 개발할 수 있도록 작성되었습니다.<br>
규칙 변경이 필요한 경우 개인 판단으로 변경하지 않고 팀 논의를 거쳐 문서를 함께 수정합니다.</p>
<h2><strong>1. IntelliJ 코드 스타일 설정</strong></h2>
<ul>
<li>IntelliJ <code>Code Style - Java - Schema</code>에서 <strong>WootecoStyle</strong>을 적용해 코드 스타일을 일괄 통일한다.
<ul>
<li>🔗 <a href="https://github.com/woowacourse/woowacourse-docs/blob/main/styleguide/java/intellij-java-wooteco-style.xml">intellij-java-wooteco-style.xml</a></li>
</ul>
</li>
</ul>
<hr>
<h2>2. 패키지 구조</h2>
<h3>2.1 기본 구조</h3>
<p>최상위 패키지를 도메인으로 나누고, 각 도메인 내부를 계층별로 구분합니다.</p>
<p>특정 도메인에 종속되지 않는 공통 코드는 <code>global</code>에 배치합니다.</p>
<pre><code>com.yeogidam
├── member
│   ├── controller
│   ├── service
│   ├── domain
│   ├── repository
│   ├── dto
│   │   ├── request
│   │   └── response
│   └── exception
└── global
    ├── config
    ├── exception
    ├── interceptor
    ├── resolver
    └── common
</code></pre>
<blockquote>
<p>여기담은 도메인 우선 패키지 구조를 사용합니다.</p>
<p>관련 기능을 하나의 도메인 아래에서 확인할 수 있어 코드의 위치와 책임을 파악하기 쉽습니다.</p>
</blockquote>
<h3>2.2 계층별 책임</h3>

계층 | 책임
-- | --
controller | HTTP 요청 수신, 입력값 검증 및 응답 반환
service | 유스케이스 흐름과 트랜잭션 관리
domain | 핵심 비즈니스 규칙과 상태 관리
repository | 데이터 저장 및 조회
dto | API 요청 및 응답 형식 정의
exception | 도메인별 예외 정의
global | 설정, 전역 예외 처리 등 도메인 비종속 코드


<p>Service 테스트에서는 mocking을 지양하고 외부 API와 같은 외부 의존성만 mock 처리합니다.</p>
<p>프레임워크나 라이브러리가 보장하는 기본 동작을 중복해서 테스트하지 않습니다.</p>
<blockquote>
<p>MySQL 전용 문법이나 동작을 사용하는 경우 H2 테스트만으로 차이를 발견하지 못할 수 있습니다. 데이터베이스에 종속된 기능은 별도의 통합 테스트 필요 여부를 검토합니다.</p>
</blockquote>
<h3>8.2 테스트 메서드명</h3>
<p>테스트 메서드명은 한글로 작성합니다. 추가 설명이 필요한 경우 <code>@DisplayName</code>을 사용합니다.</p>
<p>예외 검증 테스트는 <code>~_예외가_발생한다</code> 형식으로 작성합니다.</p>
<pre><code>@Test
void 사용자를_생성한다() {
    // given

    // when

    // then
}

@Test
void 존재하지_않는_상품이면_예외가_발생한다() {
    // when &amp; then
}
</code></pre>
<h3>8.3 테스트 작성 규칙</h3>
<ul>
<li><code>given</code>, <code>when</code>, <code>then</code> 주석으로 테스트 문맥을 구분합니다.</li>
<li><code>when</code>과 <code>then</code>이 하나의 구문이면 <code>// when &amp; then</code>을 사용합니다.</li>
<li>여러 값을 함께 검증할 때는 <code>assertAll</code>을 사용합니다.</li>
<li>반복해서 사용하는 테스트 데이터는 <code>XXXFixture</code> 클래스로 관리합니다.</li>
</ul>
<hr>
<h2>9. 프로젝트 설정</h2>
<h3>9.1 설정 파일</h3>
<ul>
<li>설정 파일은 <code>application.yml</code>을 사용합니다.</li>
<li><code>application.properties</code>는 사용하지 않습니다.</li>
<li>민감 정보는 코드나 설정 파일에 직접 작성하지 않습니다.</li>
<li>민감 정보는 환경변수로 주입합니다.</li>
<li>로컬 환경에서 <code>.env</code>를 사용한다면 Git에 커밋하지 않습니다.</li>
<li>필요한 환경변수 목록은 실제 값이 제거된 <code>.env.example</code>로 공유합니다.</li>
</ul>
<!-- notionvc: 586b3d09-a510-4a5f-9e56-469467170013 -->이 문서는 새로운 팀원이 프로젝트의 코드 작성 규칙을 빠르게 이해하고 동일한 기준으로 개발할 수 있도록 작성되었습니다.
규칙 변경이 필요한 경우 개인 판단으로 변경하지 않고 팀 논의를 거쳐 문서를 함께 수정합니다.

## **1. IntelliJ 코드 스타일 설정**

- IntelliJ `Code Style - Java - Schema`에서 **WootecoStyle**을 적용해 코드 스타일을 일괄 통일한다.
    - 🔗 [intellij-java-wooteco-style.xml](https://github.com/woowacourse/woowacourse-docs/blob/main/styleguide/java/intellij-java-wooteco-style.xml)

---

## 2. 패키지 구조

### 2.1 기본 구조

최상위 패키지를 도메인으로 나누고, 각 도메인 내부를 계층별로 구분합니다.

특정 도메인에 종속되지 않는 공통 코드는 `global`에 배치합니다.

```
com.yeogidam
├── member
│   ├── controller
│   ├── service
│   ├── domain
│   ├── repository
│   ├── dto
│   │   ├── request
│   │   └── response
│   └── exception
└── global
    ├── config
    ├── exception
    ├── interceptor
    ├── resolver
    └── common
```

> 
> 
> 
> 여기담은 도메인 우선 패키지 구조를 사용합니다.
> 
> 관련 기능을 하나의 도메인 아래에서 확인할 수 있어 코드의 위치와 책임을 파악하기 쉽습니다.
> 

### 2.2 계층별 책임

| 계층 | 책임 |
| --- | --- |
| `controller` | HTTP 요청 수신, 입력값 검증 및 응답 반환 |
| `service` | 유스케이스 흐름과 트랜잭션 관리 |
| `domain` | 핵심 비즈니스 규칙과 상태 관리 |
| `repository` | 데이터 저장 및 조회 |
| `dto` | API 요청 및 응답 형식 정의 |
| `exception` | 도메인별 예외 정의 |
| `global` | 설정, 전역 예외 처리 등 도메인 비종속 코드 |

특정 도메인에서만 사용하는 코드는 해당 도메인 안에 배치합니다. 여러 곳에서 사용된다는 이유만으로 성급하게 `global`로 이동하지 않습니다.

---

## 3. 네이밍 규칙

### 3.1 기본 표기법

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 클래스·인터페이스·레코드 | 명사·UpperCamelCase | `UserEmail` |
| 메서드 | 동사로 시작·camelCase | `getLength()` |
| 변수 | camelCase | `userEmail` |
| 상수·Enum 상수 | UPPER_SNAKE_CASE | `NORMAL_STATUS` |
| 패키지 | 전체 소문자 | `useremail` |
| URL | kebab-case | `/user-email-page` |
| 컬렉션 | 복수형, 타입명 생략 | `List<Member> members` |

객체 이름을 메서드명에 반복하지 않습니다.

```
line.getLength();     // 권장
line.getLineLength(); // 지양
```

Boolean을 반환하는 메서드는 긍정문으로 작성하고 `is`, `has`, `can` 접두어를 사용합니다.

```
member.isActive();
member.hasPermission();
member.canParticipate();
```

### 3.2 조회 메서드

| 접두어 | 사용 기준 | 반환 방식 |
| --- | --- | --- |
| `get` | 존재가 보장되는 값 조회 | 값 반환, 없으면 예외 |
| `find` | 존재 여부가 불확실한 값 탐색 | `Optional` 또는 `null` |
| `read` | Controller·Service의 조회 유스케이스 또는 외부 리소스 읽기 | 상황에 맞게 반환 |

### 3.3 Controller와 Service 메서드

| 작업 | Controller | Service |
| --- | --- | --- |
| 조회 | `readXXX` | `readXXX` |
| 등록 | `createXXX` | `createXXX` |
| 수정 | `updateXXX` | `updateXXX` |
| 삭제 | `deleteXXX` | `deleteXXX` |

### 3.4 DTO 이름

- 요청 DTO: `XXXRequest`
- 응답 DTO: `XXXResponse`
- 컬렉션 응답을 별도 객체로 감싸는 경우: `XXXResponses`
- `Dto` 접미사는 사용하지 않습니다.

---

## 4. 코드 포맷

### 4.1 개행

- 클래스, 인터페이스, 레코드 및 Enum 선언부 다음에 빈 줄을 추가합니다.
- 마지막 멤버와 닫는 중괄호 사이에는 불필요한 빈 줄을 추가하지 않습니다.
- static 필드와 인스턴스 필드는 빈 줄로 구분합니다.
- 인터페이스의 메서드 선언 사이는 빈 줄로 구분합니다.
- 스트림 체이닝은 점마다 개행합니다.

```
return reservations.stream()
        .map(this::toResponse)
        .toList();
```

### 4.2 파라미터 개행

Controller 메서드, DTO 및 도메인 객체 생성자는 각 파라미터를 한 줄씩 작성합니다.

그 외 메서드는 파라미터가 3개 이상이거나 한 줄이 120자를 초과하면 개행합니다.

```
public Example createExample(
        String arg1,
        String arg2,
        String arg3
) {
    // ...
}
```

### 4.3 import

- 와일드카드 import를 사용하지 않습니다.
- IntelliJ의 import count를 `99` 이상으로 설정합니다.
- static import 사용이 필요한 경우 팀과 논의합니다.

설정 위치는 `Settings → Editor → Code Style → Java → Imports`입니다.

### 4.4 메서드 배치 순서

메서드는 다음 순서로 배치합니다.

1. static 메서드
2. public 메서드
3. public 메서드에서 사용하는 private 메서드
4. 여러 public 메서드에서 공유하는 private 메서드
5. getter, `equals`, `hashCode`, `toString`

하나의 public 메서드에서만 사용하는 private 메서드는 해당 public 메서드 바로 아래에 배치합니다.

### 4.5 어노테이션 순서

여러 어노테이션을 함께 사용할 때는 길이가 짧은 어노테이션부터 배치합니다.

```
@Valid
@RequestBody
ProductCreateRequest request
```

---

## 5. 공통 작성 원칙

### 5.1 객체지향 작성 원칙

- 메서드의 들여쓰기는 한 단계를 원칙으로 하며 최대 두 단계를 넘기지 않습니다.
- `else` 사용을 지양하고 빠른 반환을 활용합니다.
- 의미를 알기 어려운 축약어를 사용하지 않습니다.
- 클래스와 메서드의 책임을 작게 유지합니다.
- 의미가 있는 숫자는 상수로 분리합니다.
- getter와 setter를 남용하지 않고 행위 메서드로 의도를 표현합니다.

```
if (!member.isActive()) {
    return;
}

member.participate();
```

### 5.2 final

불변인 인스턴스 필드에만 `final`을 사용합니다.

매개변수와 지역변수에는 기본적으로 생략합니다. 생명주기에 따라 상태가 변경되는 도메인 객체의 필드는 예외로 처리할 수 있습니다.

### 5.3 객체 생성

팀에서 작성한 도메인 객체와 DTO는 기본적으로 `new` 연산자로 생성합니다.

정적 팩토리 메서드는 기본적으로 사용하지 않으며, 필요하다면 팀 논의를 거쳐 도입합니다.

### 5.4 Lombok

다음 Lombok 어노테이션은 사용하지 않습니다.

- `@Setter`
- `@Data`
- `@EqualsAndHashCode`

값이 변경되는 지점과 객체 비교 기준을 명확하게 드러내기 위해 자동 생성을 지양합니다.

---

## 6. 계층별 작성 규칙

### 6.1 Controller

Controller는 다음 책임만 가집니다.

- HTTP 요청 수신
- 요청 DTO 검증
- Service 호출
- HTTP 상태 코드와 응답 반환

비즈니스 규칙은 Controller에서 처리하지 않습니다.

Controller는 응답 상태를 명확하게 드러내기 위해 `ResponseEntity<T>`를 반환합니다.

```
@PostMapping("/products")
public ResponseEntity<ProductResponse> createProduct(
        @Valid @RequestBody ProductCreateRequest request
) {
    ProductResponse response = productService.createProduct(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(response);
}
```

REST URI는 복수형 자원명을 사용합니다.

```
GET    /users/{id}
POST   /users
PATCH  /users/{id}
DELETE /users/{id}
```

입력값 검증은 `@Valid`와 Bean Validation을 사용합니다.

### 6.2 DTO

DTO는 `record`로 작성하고 각 컴포넌트를 한 줄씩 작성합니다.

```
public record ProductCreateRequest(
        @NotBlank
        String name,

        @NotNull
        Integer price
) {
}
```

다음 원칙을 따릅니다.

- 요청과 응답의 필드가 같더라도 하나의 DTO를 공용하지 않습니다.
- null, 빈 문자열 및 형식 검증은 DTO에서 처리합니다.
- 비즈니스 규칙은 도메인에서 검증합니다.
- DTO에 비즈니스 로직을 작성하지 않습니다.

### 6.3 API 문서화

Swagger 관련 어노테이션은 Controller와 DTO에만 작성합니다.

도메인과 Service가 API 문서화 도구에 의존하지 않도록 합니다.

### 6.4 Service와 트랜잭션

Service는 유스케이스의 실행 흐름을 조정하고 트랜잭션 경계를 관리합니다.

클래스에는 `@Transactional(readOnly = true)`를 기본으로 적용하고, 데이터를 생성·수정·삭제하는 메서드에는 별도의 `@Transactional`을 선언합니다.

```
@Service
@Transactional(readOnly = true)
public class ProductService {

    @Transactional
    public ProductResponse createProduct(
            ProductCreateRequest request
    ) {
        // ...
    }
}
```

핵심 비즈니스 규칙은 Service가 아닌 도메인 객체에 작성합니다.

### 6.5 Domain과 Entity

- 식별자 타입은 null 상태를 표현할 수 있도록 `Long`을 사용합니다.
- `createdAt`과 같은 공통 필드는 `BaseEntity`로 분리합니다.
- `equals`, `hashCode`, `toString`은 기본적으로 정의하지 않습니다.
- 객체 비교가 필요해지면 팀 논의를 거쳐 직접 구현합니다.
- `equals`와 `hashCode`를 재정의할 때는 식별자와 `instanceof`를 기준으로 구현합니다.

> [!CAUTION]
> 
> 
> 식별자가 할당되지 않은 객체를 비교하면 예상하지 못한 결과가 발생할 수 있습니다. 구현 전에 비교 대상과 객체의 생명주기를 함께 검토합니다.
> 

---

## 7. 예외 처리와 로깅

### 7.1 예외 구조

- 최상위 커스텀 예외를 정의합니다.
- HTTP 상태 코드에 따라 예외를 계층화합니다.
- `@RestControllerAdvice`에서 예외 응답을 일괄 처리합니다.
- 에러 코드와 메시지는 `ErrorCode` Enum으로 관리합니다.

`ErrorCode`는 다음 정보를 가집니다.

- `code`
- `message`
- `httpStatus`

표준 예외로 충분한 상황에서는 커스텀 예외를 추가하지 않습니다. 외부 API 오류처럼 별도의 문맥과 처리가 필요한 경우에만 도입을 검토합니다.

### 7.2 로그 레벨

`@Slf4j`를 사용하며 상황에 따라 로그 레벨을 구분합니다.

| 상황 | 레벨 |
| --- | --- |
| 일반적인 4xx 클라이언트 오류 | `INFO` |
| 401·403 인증 및 인가 오류 | `WARN` |
| 5xx 서버 오류 및 외부 API 장애 | `ERROR` |

인증 토큰, 비밀번호 및 개인정보와 같은 민감 정보는 로그에 남기지 않습니다.

---

## 8. 테스트

### 8.1 계층별 테스트 범위

| 계층 | 테스트 기준 |
| --- | --- |
| Domain | 외부 의존성이 없는 순수 단위 테스트 |
| Service | 실제 Repository와 H2를 사용하는 통합 테스트 |
| Repository | 직접 작성한 쿼리와 복잡한 데이터 접근 로직 검증 |
| E2E·인수 | RestAssured를 이용한 API 시나리오 검증 |

Service 테스트에서는 mocking을 지양하고 외부 API와 같은 외부 의존성만 mock 처리합니다.

프레임워크나 라이브러리가 보장하는 기본 동작을 중복해서 테스트하지 않습니다.

> 
> 
> 
> MySQL 전용 문법이나 동작을 사용하는 경우 H2 테스트만으로 차이를 발견하지 못할 수 있습니다. 데이터베이스에 종속된 기능은 별도의 통합 테스트 필요 여부를 검토합니다.
> 

### 8.2 테스트 메서드명

테스트 메서드명은 한글로 작성합니다. 추가 설명이 필요한 경우 `@DisplayName`을 사용합니다.

예외 검증 테스트는 `~_예외가_발생한다` 형식으로 작성합니다.

```
@Test
void 사용자를_생성한다() {
    // given

    // when

    // then
}

@Test
void 존재하지_않는_상품이면_예외가_발생한다() {
    // when & then
}
```

### 8.3 테스트 작성 규칙

- `given`, `when`, `then` 주석으로 테스트 문맥을 구분합니다.
- `when`과 `then`이 하나의 구문이면 `// when & then`을 사용합니다.
- 여러 값을 함께 검증할 때는 `assertAll`을 사용합니다.
- 반복해서 사용하는 테스트 데이터는 `XXXFixture` 클래스로 관리합니다.

---

## 9. 프로젝트 설정

### 9.1 설정 파일

- 설정 파일은 `application.yml`을 사용합니다.
- `application.properties`는 사용하지 않습니다.
- 민감 정보는 코드나 설정 파일에 직접 작성하지 않습니다.
- 민감 정보는 환경변수로 주입합니다.
- 로컬 환경에서 `.env`를 사용한다면 Git에 커밋하지 않습니다.
- 필요한 환경변수 목록은 실제 값이 제거된 `.env.example`로 공유합니다.