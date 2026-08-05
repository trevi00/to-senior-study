# 16. 제네릭 · 애노테이션 · Java 8 추가 기능

> 질문은행 **F4, F5, F18**.
> 채점 포인트: **① 타입 소거(erasure)와 그 결과를 아는가 ② `@Retention(RUNTIME)`이 왜 Spring의 전제인가
> ③ 병렬 스트림의 공용 풀 함정**

---

## 1. 제네릭 (F4)

### 두괄식

> "제네릭은 **타입을 파라미터로 받아 컴파일 타임에 타입 안전성을 보장**하는 기능입니다.
> 도입 전에는 `List`에서 꺼낼 때마다 캐스팅해야 했고 `ClassCastException`이 런타임에 터졌는데,
> 제네릭은 그걸 **컴파일 시점으로 앞당깁니다.**
>
> 다만 자바 제네릭의 핵심 특성은 **타입 소거(type erasure)** 입니다.
> **컴파일 후에는 타입 정보가 지워지고 `Object`(또는 상한 타입)로 바뀝니다.**
> 하위 호환을 위한 선택이었는데, 그래서 `new T[]`도 못 만들고
> `List<String>`과 `List<Integer>`가 런타임엔 같은 타입이라 오버로딩도 안 됩니다."

### 타입 소거의 결과 (면접 단골)

| 불가능한 것 | 이유 |
|---|---|
| `new T()` / `new T[10]` | 런타임에 T를 모름 |
| `if (x instanceof List<String>)` | `List<?>` 까지만 가능 |
| `void f(List<String>)` / `void f(List<Integer>)` 오버로딩 | 소거 후 **시그니처가 동일** |
| `catch (MyException<T> e)` | 예외는 제네릭 불가 |
| static 필드에 T 사용 | 인스턴스마다 다른 T |

### 와일드카드 — PECS

> **P**roducer **E**xtends, **C**onsumer **S**uper

```java
// 읽기만 (생산자) → ? extends
double sum(List<? extends Number> list) { ... }   // Integer/Double 리스트 다 받음. add 불가

// 쓰기만 (소비자) → ? super
void addAll(List<? super Integer> list) { list.add(1); }   // Integer/Number/Object 리스트
```

- **제네릭은 불공변(invariant)**: `List<String>`은 `List<Object>`의 하위 타입이 **아니다**
  (배열은 공변이라 런타임에 `ArrayStoreException`이 났다 — 제네릭이 이를 컴파일 타임으로 옮긴 것)
- 런타임 타입이 꼭 필요하면 **`Class<T>` 토큰**을 넘기거나 **super type token**(`TypeReference`) 사용
  — Jackson의 `new TypeReference<List<User>>(){}` 가 그 예

---

## 2. 애노테이션 (F5)

### 두괄식

> "애노테이션은 **코드에 붙이는 메타데이터**입니다. 그 자체로는 아무 동작도 하지 않고,
> **컴파일러나 프레임워크가 읽어서 해석할 때** 의미가 생깁니다.
>
> 실무에서 중요한 건 **`@Retention`** 입니다.
> **`RUNTIME`으로 지정해야 리플렉션으로 읽을 수 있고,
> Spring의 `@Component`·`@Transactional`이 전부 이 위에서 동작**합니다."

### 메타 애노테이션

| | 값 | 의미 |
|---|---|---|
| **`@Retention`** | `SOURCE` | 컴파일 후 사라짐 (`@Override`, Lombok) |
| | `CLASS` | .class에 남지만 **런타임에 못 읽음** (기본값) |
| | **`RUNTIME`** | **리플렉션으로 읽힘** ← 프레임워크가 쓰는 것 |
| **`@Target`** | `TYPE`, `METHOD`, `FIELD`, `PARAMETER`… | 붙일 수 있는 위치 |
| `@Inherited` | | 하위 클래스가 상속 |
| `@Documented` | | javadoc 포함 |

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Audited { String value() default ""; }

// 프레임워크 쪽
if (method.isAnnotationPresent(Audited.class)) { ... }   // 리플렉션
```

> ★ **애노테이션은 "선언"일 뿐 "동작"이 아니다.**
> `@Transactional`이 동작하는 건 애노테이션 때문이 아니라
> **그걸 읽어 프록시를 만드는 `BeanPostProcessor`가 있기 때문**이다 (→ `Spring/00` Stage 4·5).
> 그래서 **프록시를 안 거치면(self-invocation) 애노테이션은 그냥 주석과 같다.**

---

## 3. Java 8 추가 기능 (F18)

> "Java 8은 **함수형 프로그래밍 요소를 도입해 자바의 코딩 스타일 자체를 바꾼 버전**입니다."

| 기능 | 핵심 | 주의 |
|---|---|---|
| **람다 / 함수형 인터페이스** | 익명 구현을 식으로 | 캡처한 변수는 **사실상 final** |
| **Stream API** | 선언적 데이터 처리 (`filter`/`map`/`collect`) | **한 번만 소비 가능**, 지연 평가 |
| **Optional** | "값이 없을 수 있음"을 시그니처로 | 반환 타입에만 (→ `JVM-Java/15 §6`) |
| **인터페이스 `default`/`static`** | 기존 구현체를 안 깨고 확장 | `Collection.stream()`이 이걸 위해 도입 |
| **`java.time`** | `LocalDate`/`LocalDateTime`/`ZonedDateTime` | **불변 + 스레드 안전**. `Date`/`SimpleDateFormat`은 **가변·비스레드안전** |
| **`CompletableFuture`** | 비동기 조합 | 기본 실행자가 **공용 풀** ← §아래 |
| **Metaspace** | PermGen 제거 → **네이티브 메모리** | (→ `JVM-Java/11 §4`) |
| `@FunctionalInterface` | 단일 추상 메서드 강제 | |
| 메서드 참조 | `User::getName` | |

### ★ 병렬 스트림 / CompletableFuture의 공용 풀 함정

```java
list.parallelStream().forEach(this::callExternalApi);   // ❌ 위험
```
- **`ForkJoinPool.commonPool()`을 애플리케이션 전체가 공유**한다
- 여기서 **블로킹 I/O(HTTP·DB)를 하면 풀이 고갈되어 무관한 다른 작업까지 멈춘다**
- 병렬 스트림은 **CPU 바운드 + 큰 데이터 + 독립 연산**에만. I/O는 **전용 Executor**를 넘긴다
  → `JVM-Java/11`의 컨테이너 CPU 인식 문제와도 연결(commonPool 크기 = `availableProcessors - 1`)

### 스트림 실무 주의

- **가독성이 나빠지면 for문이 낫다** (→ `아키텍처/03` Clean Code 트레이드오프)
- `forEach` 안에서 외부 상태를 변경하면 **부수효과** → `collect` 사용
- 대량 컬렉션에 스트림 체인을 겹치면 **중간 객체 할당**이 늘어난다 (→ `JVM-Java/02` churn)

### 이후 버전 (물어보면 좋은 보너스)

| 버전 | 주요 |
|---|---|
| 9 | 모듈 시스템(JPMS), `List.of()`, `jlink` |
| 10 | `var` (지역 변수 타입 추론) |
| **11 (LTS)** | `HttpClient` 표준, `String.strip()`, 단일 파일 실행 |
| 14~16 | switch 표현식, **record**, 패턴 매칭 `instanceof`, 텍스트 블록 |
| **17 (LTS)** | **sealed class**, 패턴 매칭 강화 ← **현재 스택** |
| **21 (LTS)** | **가상 스레드(Loom)**, 패턴 매칭 for switch, Generational ZGC |

---

## 4. 꼬리질문

1. **"제네릭이 런타임에 사라진다는 게 무슨 뜻인가요?"** → 타입 소거. 그 결과 4가지 (§1)
2. **"`List<String>`과 `List<Object>`는 상속 관계인가요?"** → **아니다(불공변)**. 배열과 대조
3. **"PECS가 뭔가요?"** → 생산자는 extends, 소비자는 super
4. **"애노테이션만 붙이면 동작하나요?"** → **아니다.** 읽어서 처리하는 주체가 있어야. `RUNTIME` 필수
5. **"`@Transactional`이 안 먹습니다"** → self-invocation / private / checked 예외 (→ `JVM-Java/15 §3`)
6. **"Java 8에서 가장 큰 변화는?"** → 람다·스트림보다 **`java.time`이 실무 사고를 가장 많이 줄였다**고 답해도 좋다 (`SimpleDateFormat`은 스레드 안전하지 않아 공유 시 데이터 오염)
7. **"병렬 스트림을 언제 쓰나요?"** → CPU 바운드 + 대량 + 독립. **I/O에는 절대 금지** (§3)

---

## 5. 셀프 체크

- [ ] 타입 소거로 불가능해지는 것 4가지를 말할 수 있나?
- [ ] PECS를 예제로 설명할 수 있나?
- [ ] `@Retention(RUNTIME)`이 왜 필요한지 아나?
- [ ] "애노테이션은 선언일 뿐"이라는 말의 의미를 아나?
- [ ] 코드에 `parallelStream()` + I/O 조합이 있진 않나?
- [ ] `SimpleDateFormat`을 static 필드로 공유하는 코드가 있진 않나?
