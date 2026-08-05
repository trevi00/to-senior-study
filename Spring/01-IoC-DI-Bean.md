# 01. IoC / DI / Bean / 컨테이너 / Scope / Autowiring / POJO

> 질문은행 **E1~E7, E12, E13, E18**.
> `Spring/00-커리큘럼.md` Stage 1~4에 대응. **구현하면 자동으로 답이 나오는 영역.**
> 채점 포인트: **① 생성자 주입 이유 4가지(특히 4번) ② 순환 참조와 3-level 캐시
> ③ Spring 싱글톤이 GoF와 다른 점 ④ Bean 생명주기에서 BeanPostProcessor의 위치**

---

## 1. IoC와 DI는 어떻게 동작하나 (E1)

### 두괄식 (40초)

> "**IoC는 '제어의 역전'** — 객체의 생성과 생명주기 관리를 **개발자가 아니라 컨테이너가** 가져가는 것이고,
> **DI는 그 IoC를 구현하는 방법 중 하나**로, 필요한 의존성을 외부에서 넣어주는 것입니다.
> IoC가 원칙이고 DI가 수단이라는 관계입니다.
>
> 동작은 두 단계입니다.
> **① 컨테이너가 먼저 모든 `BeanDefinition`(어떤 클래스를, 어떤 스코프로, 어떤 인자로 만들지)을
> 수집해 등록**하고,
> **② 그다음 실제 인스턴스를 만들면서 필요한 의존성을 타입 기준으로 찾아 주입**합니다.
> 정의 수집과 인스턴스화가 **분리돼 있다는 게 핵심**인데, 그래서 순서에 상관없이 서로를 참조할 수 있고
> `BeanFactoryPostProcessor`로 정의 자체를 수정할 여지도 생깁니다."

### 흐름

```
1. 설정 읽기 (@Configuration / 컴포넌트 스캔 / XML)
      ↓
2. BeanDefinition 등록  ← "무엇을 만들지"만 기록 (아직 인스턴스 없음)
      ↓
3. BeanFactoryPostProcessor  ← 정의 자체를 수정할 기회
      ↓
4. 인스턴스화 → 의존성 주입 → 초기화 콜백 → BeanPostProcessor(AOP 프록시가 여기서 씌워짐)
      ↓
5. 싱글톤 레지스트리에 보관 → getBean() 시 반환
```

---

## 2. Bean이란 / IoC 컨테이너의 역할 (E2, E5, E13)

### Bean

> **"Spring IoC 컨테이너가 생성하고 생명주기를 관리하는 객체."**
> 특별한 타입이 아니다 — **평범한 자바 객체(POJO)면 무엇이든 Bean이 될 수 있다.**

### POJO (E13)

- **Plain Old Java Object** — 특정 프레임워크의 클래스를 상속하거나 인터페이스를 구현하도록 **강요받지 않는** 객체
- 등장 배경: **EJB**가 프레임워크 클래스 상속을 강요해 테스트·재사용이 불가능했던 것에 대한 반발
- Spring의 철학: **"비침투적(non-invasive)"** — 우리 코드가 Spring에 의존하지 않게
  → `@Service` 같은 애노테이션은 있지만 **상속 강요가 없어** 컨테이너 없이 `new`로 테스트 가능
- **Spring에서 POJO가 될 수 있는 것**: 서비스·리포지토리·컨트롤러·설정 객체·DTO·도메인 엔티티 — 사실상 전부

### IoC 컨테이너의 역할

| 역할 | 설명 |
|---|---|
| **생성** | BeanDefinition 기반 인스턴스화 |
| **의존성 해결** | 타입/이름으로 후보를 찾아 주입 |
| **생명주기 관리** | 초기화·소멸 콜백 |
| **스코프 관리** | singleton / prototype / request … |
| **확장 지점 제공** | `BeanPostProcessor`, `BeanFactoryPostProcessor`, 이벤트 |
| **설정 외부화** | `@Value`, `@ConfigurationProperties` |
| **AOP 적용** | 프록시로 바꿔치기 (→ `Spring/02`) |

> `BeanFactory`(기본) ⊂ `ApplicationContext`(+ 이벤트·국제화·리소스·AOP 자동화)

---

## 3. Bean 생성 과정 / 생명주기 (E3, E17)

```
1. 인스턴스화 (생성자 호출)
2. 프로퍼티/필드 주입
3. Aware 콜백 (BeanNameAware, ApplicationContextAware…)
4. ★ BeanPostProcessor.postProcessBeforeInitialization
5. 초기화 — @PostConstruct → InitializingBean.afterPropertiesSet → initMethod
6. ★ BeanPostProcessor.postProcessAfterInitialization   ← AOP 프록시가 여기서 생성됨
7. 사용
8. 소멸 — @PreDestroy → DisposableBean.destroy → destroyMethod  (싱글톤만)
```

> ★ **`BeanPostProcessor`가 Spring 확장의 심장**이다.
> `@Transactional`·`@Async`·`@Cacheable` 프록시가 전부 6단계에서 씌워진다.
> → **그래서 5단계(`@PostConstruct`)나 생성자에서는 아직 프록시가 없어 AOP가 안 먹는다.**

### 구동 시 메서드를 실행하는 방법 (E17)

| 방법 | 실행 시점 |
|---|---|
| `@PostConstruct` | **해당 빈** 초기화 직후 |
| `InitializingBean.afterPropertiesSet()` | 동일 (Spring 인터페이스 결합) |
| `@Bean(initMethod = "...")` | 동일 (외부 클래스에 유용) |
| **`ApplicationRunner` / `CommandLineRunner`** | **모든 빈이 준비된 후**, 애플리케이션 시작 시 1회 |
| **`@EventListener(ApplicationReadyEvent.class)`** | **서버가 요청을 받을 준비가 된 후** |

> ★ **차이는 "언제"** 다. DB 접근이나 다른 빈이 필요한 초기화를 `@PostConstruct`에 넣으면
> 초기화 순서 문제가 생긴다 → **Runner나 `ApplicationReadyEvent`가 안전**하다.

---

## 4. Bean Scope (E4)

| 스코프 | 설명 |
|---|---|
| **singleton** (기본) | 컨테이너당 1개 |
| **prototype** | 요청할 때마다 새로 생성. ⚠️ **소멸 콜백을 컨테이너가 관리하지 않는다** |
| request | HTTP 요청당 1개 (웹) |
| session | 세션당 1개 |
| application | ServletContext당 1개 |
| websocket | |

### ★ 싱글톤에 프로토타입을 주입하는 함정

```java
@Service                       // 싱글톤
public class MyService {
    @Autowired private PrototypeBean bean;   // ★ 주입 시점에 한 번만 생성 → 계속 같은 객체
}
```
**해결**: `ObjectProvider<PrototypeBean>` / `@Lookup` / `Provider<T>` 로 **매번 조회**

### ★ Spring 싱글톤 ≠ GoF 싱글톤

| | GoF | Spring |
|---|---|---|
| 범위 | JVM 전역 | **컨테이너 하나당** |
| 강제 | private 생성자 | **컨테이너가 관리**, 클래스는 POJO |
| 테스트 | 교체 불가 | **교체 가능** |

> 그래서 **빈은 무상태(stateless)여야 한다.** 인스턴스 필드에 요청별 상태를 담으면
> 모든 요청이 공유하는 동시성 버그가 된다 (→ `Spring/02` E14, `아키텍처/06 §4`)

---

## 5. DI 종류와 차이 / 왜 생성자 주입인가 (E6, E18) ★

| 방식 | 코드 | 평가 |
|---|---|---|
| **생성자 주입** | `MyService(Repo repo)` | ★ **권장** |
| 세터 주입 | `@Autowired setRepo(...)` | 선택적 의존성에만 |
| 필드 주입 | `@Autowired private Repo repo;` | **지양** |

### ★ 생성자 주입을 써야 하는 이유 4가지

1. **불변(`final`) 보장** — 주입 후 바뀌지 않는다
2. **순환 참조를 기동 시점에 즉시 발견** — 필드 주입은 런타임까지 숨는다
   (Spring Boot 2.6+는 순환 참조를 **기본 금지**)
3. **테스트에서 컨테이너 없이 `new`로 생성 가능** — 프레임워크 비의존
4. ★ **의존성이 많아지면 생성자가 길어져서 SRP 위반이 눈에 보인다**
   → **설계 냄새를 드러내는 장치.** 이 4번을 말하는 사람이 드물다

> Spring 4.3+ 부터 **생성자가 하나면 `@Autowired` 생략 가능**. Lombok `@RequiredArgsConstructor`로 간결하게.

### 순환 참조와 3-level 캐시 (보너스)

- Spring은 **세터/필드 주입의 순환 참조**를 3단계 캐시로 푼다
  (`singletonObjects` / `earlySingletonObjects` / `singletonFactories`)
- **생성자 주입의 순환 참조는 풀 수 없다** — 객체 생성 자체가 서로를 필요로 하므로
- ★ 그래서 순환 참조가 생기면 **캐시 트릭으로 우회할 게 아니라 설계를 고쳐야 한다**
  (공통 로직 추출 / 이벤트로 분리)

---

## 6. Autowiring 과정 (E7)

```
1. 타입(Type)으로 후보 검색
2. 후보가 1개 → 주입
3. 후보가 여러 개 →
     ① @Primary 가 있으면 그것
     ② @Qualifier("name") 로 지정됐으면 그것
     ③ 필드/파라미터 이름과 같은 빈 이름이 있으면 그것
     ④ 그래도 못 정하면 → NoUniqueBeanDefinitionException
4. 후보가 0개 → NoSuchBeanDefinitionException (required=false면 null)
```
- `@Autowired(required = false)` 또는 `Optional<T>`, `ObjectProvider<T>`
- **같은 타입 여러 개를 다 받으려면** `List<Strategy>` / `Map<String, Strategy>` 로 주입
  → **전략 패턴의 실전 구현** (→ `아키텍처/05 §1`)

---

## 7. @Bean vs @Component (E12)

| | **`@Component`** | **`@Bean`** |
|---|---|---|
| 대상 | **내가 만든 클래스** | **외부 라이브러리 클래스** / 생성 로직 필요 |
| 방식 | 컴포넌트 스캔이 자동 등록 | `@Configuration` 안의 **메서드** 반환값 |
| 세밀 제어 | 어려움 | **생성자 인자·조건부 생성 자유** |
| 이름 | 클래스명(첫 글자 소문자) | **메서드명** |

```java
@Configuration
public class AppConfig {
    @Bean public ObjectMapper objectMapper() {      // 외부 라이브러리 → @Bean
        return new ObjectMapper().registerModule(new JavaTimeModule());
    }
}
```

### ★ `@Configuration`의 CGLIB 프록시 (파고드는 지점)

```java
@Configuration
public class Config {
    @Bean public A a() { return new A(b()); }   // b() 를 직접 호출
    @Bean public B b() { return new B(); }      // ★ 그래도 B는 싱글톤 1개
}
```
- `@Configuration` 클래스는 **CGLIB 프록시로 감싸져** `@Bean` 메서드 호출을 가로챈다
  → 이미 만든 빈이 있으면 그것을 반환 (**싱글톤 보장**)
- **`@Configuration(proxyBeanMethods = false)`** 또는 `@Component`에 `@Bean`을 쓰면
  **프록시가 없어 호출할 때마다 새 객체**가 생긴다 (Lite 모드)

> 이걸 말하면 확실히 갈린다.

---

## 8. 꼬리질문

1. **"IoC와 DI 차이는?"** → 원칙 vs 수단
2. **"Bean이 뭔가요?"** → 컨테이너가 생명주기를 관리하는 객체. **POJO면 뭐든**
3. **"왜 생성자 주입인가요?"** → 4가지, **특히 SRP 가시화** (§5)
4. **"순환 참조가 나면?"** → 설계 문제. `@Lazy`로 덮지 말 것 (§5)
5. **"싱글톤 빈은 스레드 안전한가요?"** → **무상태일 때만** (§4)
6. **"`@Bean`과 `@Component` 차이는?"** → 내 클래스 vs 외부 클래스 + `proxyBeanMethods` (§7)
7. **"같은 타입 빈이 2개면?"** → `@Primary`/`@Qualifier`/이름 매칭 (§6)
8. **"프로토타입 빈이 싱글톤에 주입되면?"** → 한 번만 생성됨 → `ObjectProvider` (§4)
9. **"애플리케이션 시작 시 코드를 실행하려면?"** → 5가지, **시점 차이** (§3)

---

## 9. 셀프 체크

- [ ] BeanDefinition 등록과 인스턴스화가 분리된 이유를 아나?
- [ ] Bean 생명주기 8단계에서 **AOP 프록시가 씌워지는 시점**을 아나?
- [ ] 생성자 주입 이유 4가지를 말할 수 있나?
- [ ] 3-level 캐시가 **생성자 주입 순환 참조는 못 푼다**는 걸 아나?
- [ ] `@Configuration`의 CGLIB 프록시 역할을 설명할 수 있나?
- [ ] 우리 빈에 가변 인스턴스 필드가 있진 않나?
