# 15. 예외 처리 (Checked/Unchecked) · Spring 롤백 대상 · try-with-resources · null

> 질문은행 **F17, F19, F24** (+ Spring **E19**).
> 채점 포인트: **① Spring 기본 롤백 대상이 unchecked뿐임을 아는가 ← 최다 실무 사고
> ② try-with-resources의 suppressed exception ③ Optional 오용을 아는가**

---

## 1. 두괄식 (40초)

> "자바 예외는 **`Error`** 와 **`Exception`** 으로 나뉘고, `Exception`은 다시
> **`RuntimeException` 계열(unchecked)** 과 **그 외(checked)** 로 갈립니다.
> checked는 **컴파일러가 처리를 강제**하고, unchecked는 강제하지 않습니다.
> 설계 의도는 *'checked = 호출자가 복구할 수 있는 상황, unchecked = 프로그래밍 오류'* 였습니다.
>
> 실무에서 이 구분이 가장 크게 걸리는 지점이 **Spring 트랜잭션**입니다.
> **`@Transactional`의 기본 롤백 대상은 `RuntimeException`과 `Error`뿐이고,
> checked 예외는 롤백하지 않습니다.** `rollbackFor`를 지정해야 합니다.
> 이걸 모르면 '예외가 났는데 데이터가 반쯤 저장돼 있는' 사고가 납니다.
>
> 개인적으로는 **대부분의 예외를 unchecked로 두는 쪽**을 선호합니다.
> checked는 호출 체인 전체에 `throws`가 전파되면서 결합을 만들고,
> 실제로는 대부분 그 자리에서 복구할 수 없기 때문입니다."

---

## 2. 예외 계층

```
Throwable
├── Error                  ← JVM 수준 치명적 (OutOfMemoryError, StackOverflowError)
│                            ★ 잡지 않는다 (복구 불가)
└── Exception
    ├── RuntimeException   ← unchecked (NPE, IllegalArgument, IllegalState…)
    └── 그 외              ← checked (IOException, SQLException…)
```

| | **Checked** | **Unchecked** |
|---|---|---|
| 컴파일러 강제 | ✅ (`try` 또는 `throws`) | ❌ |
| 의도 | 복구 가능한 예외 상황 | 프로그래밍 오류 |
| **Spring 트랜잭션 롤백** | **❌ 안 함** | **✅ 함** |
| 예 | `IOException`, `SQLException` | `NullPointerException`, `IllegalArgumentException` |

---

## 3. ★ Spring 트랜잭션 롤백 대상 (F17 / E19) — 최다 사고

```java
@Transactional
public void order() {
    repo.save(order);
    throw new IOException("전송 실패");   // ← checked!
}
// 결과: 예외는 던져지지만 ★ 롤백되지 않고 커밋된다
```

```java
@Transactional(rollbackFor = Exception.class)   // ✅ 명시적으로 지정
```

### 왜 이런 기본값인가

- **EJB 관례를 계승**한 설계다. *"checked는 호출자가 처리하고 복구할 수 있는 비즈니스 상황이므로
  트랜잭션을 되돌릴 만한 일이 아니다"* 는 가정.
- 오늘날엔 직관에 어긋나는 경우가 많아, 팀 차원에서
  **"비즈니스 예외는 `RuntimeException` 상속"** 규칙을 두는 경우가 흔하다.

### 함께 나오는 함정 3가지

| 함정 | 내용 |
|---|---|
| **예외를 잡아 삼키면 롤백도 안 된다** | `try { ... } catch (Exception e) { log.error(...); }` → 프록시가 예외를 못 봄 → **커밋** |
| **중첩 `REQUIRED`에서 안쪽 예외** | 안쪽에서 잡아도 트랜잭션이 **rollback-only** 로 마킹됨 → 바깥에서 **`UnexpectedRollbackException`** |
| **self-invocation** | 같은 클래스 내부 호출은 프록시를 안 거쳐 **`@Transactional`이 아예 안 걸림** (→ `Spring/00` Stage 5) |

---

## 4. try-with-resources (F19)

```java
// ❌ 예전 방식 — close()가 예외를 던지면 원래 예외가 사라진다
InputStream in = null;
try { in = new FileInputStream(f); ... }
finally { if (in != null) in.close(); }   // 여기서 예외 나면 원인 유실

// ✅
try (InputStream in = new FileInputStream(f);
     OutputStream out = new FileOutputStream(g)) {
    ...
}   // 선언의 역순으로 자동 close
```

| 특징 | 내용 |
|---|---|
| 조건 | **`AutoCloseable`** 구현 (`Closeable`은 그 하위) |
| 종료 순서 | **선언의 역순** |
| **suppressed exception** | ★ 본문 예외가 우선 전파되고, `close()` 예외는 **억제되어 붙는다** → `e.getSuppressed()` |
| Java 9+ | 이미 `final`(사실상 final)인 변수는 괄호 안에 이름만 써도 됨 |

> ★ 핵심 가치: **원래 원인 예외가 close 예외에 덮이지 않는다.**
> 예전 방식의 가장 큰 문제가 "진짜 원인이 사라지는 것"이었다.

---

## 5. 예외 처리 안티패턴

| 안티패턴 | 왜 나쁜가 |
|---|---|
| **`catch (Exception e) {}`** ★ | 조용히 삼킴 → **장애가 났는데 아무도 모른다.** 게다가 롤백도 안 됨 |
| `catch (Exception e)` 로 통째로 | `NPE`·`Error`까지 잡혀 진짜 버그를 숨김 |
| **예외를 흐름 제어로** | `fillInStackTrace()` 비용 + 가독성 (→ `JVM-Java/02 §3-4`) |
| 예외 정보 손실 | `throw new MyException()` — **원인(cause)을 안 넘김** → `new MyException(msg, e)` |
| `e.printStackTrace()` | 로그 체계 밖으로 나감 → 수집 안 됨 (→ `컨테이너/03`) |
| 너무 넓은 `throws Exception` | 호출자가 무엇을 처리해야 할지 모름 |

### 좋은 예외 설계

- **도메인 예외를 정의**한다 (`InsufficientBalanceException`) — 호출자가 의미로 분기 가능
- **`@ControllerAdvice`(`@RestControllerAdvice`)** 로 예외 → HTTP 응답 매핑을 한 곳에
- ⚠️ 단 **`Filter`에서 던진 예외는 `@ControllerAdvice`가 못 잡는다** (DispatcherServlet 밖)
  → `Filter` 안에서 직접 응답을 쓰거나 `HandlerExceptionResolver`에 위임 (→ 질문은행 E16)

---

## 6. null 안전하게 다루기 (F24)

### 원칙 순서

1. **애초에 null을 만들지 않는다** — 빈 컬렉션은 `null`이 아니라 `List.of()` 반환
2. **입력 검증** — `Objects.requireNonNull(x, "x must not be null")` (생성자에서 즉시 실패)
3. **`Optional`은 반환 타입에만**
4. 정적 분석 — `@Nullable`/`@NonNull` + IDE·컴파일러 경고

### ★ Optional 오용 (자주 지적됨)

```java
// ❌ 필드에 Optional (직렬화 불가, 메모리 낭비)
private Optional<String> name;

// ❌ 파라미터에 Optional (호출자가 Optional.of()로 감싸야 함 — 더 번거로움)
void f(Optional<String> s)

// ❌ isPresent + get (그냥 null 체크와 다를 게 없음)
if (opt.isPresent()) return opt.get();

// ✅ 반환 타입 + 함수형 체이닝
return repo.findById(id)
           .map(User::getName)
           .orElseThrow(() -> new UserNotFoundException(id));
```

> `Optional`의 설계 의도는 **"이 메서드는 값이 없을 수 있다"를 시그니처로 알리는 것**이다.
> 만능 null 래퍼가 아니다.

### 기타

- **`Objects.equals(a, b)`** — 양쪽 null 안전
- **Yoda 조건** `"CONST".equals(var)` — var가 null이어도 안전
- **오토박싱 언박싱 NPE**: `Integer` → `int` 변환 시 null이면 NPE (§`JVM-Java/14 §3`)
- Java 14+ **Helpful NullPointerException** — 어떤 변수가 null인지 메시지에 나온다

---

## 7. 꼬리질문

1. **"Checked와 Unchecked 차이는?"** → 컴파일러 강제 + **Spring 롤백 대상** (§3)
2. **"@Transactional인데 롤백이 안 됩니다"** → checked 예외 / 예외 삼킴 / self-invocation 3종 (§3)
3. **"Error는 잡아야 하나요?"** → **아니다.** `OutOfMemoryError`를 잡아 계속 돌리면 더 나쁜 상태
4. **"try-with-resources의 장점은?"** → 자동 close + **원인 예외 보존(suppressed)**
5. **"어떤 예외를 checked로 만드시겠어요?"** → 대부분 unchecked. 호출자가 **실제로 복구 가능한** 경우만 checked
6. **"Optional을 필드에 쓰면?"** → 직렬화 문제 + 설계 의도 위반. **반환 타입에만**
7. **"예외를 로그로 남길 때 주의점은?"** → **cause 포함**, 스택트레이스 보존, `printStackTrace` 금지

---

## 8. 셀프 체크

- [ ] Spring 기본 롤백 대상이 **unchecked + Error뿐**임을 아나?
- [ ] `try { } catch (Exception e) { log; }` 가 롤백을 막는다는 걸 아나?
- [ ] suppressed exception이 무엇인지 설명할 수 있나?
- [ ] 코드에 `catch (Exception e) {}` 빈 블록이 있진 않나?
- [ ] 예외를 감쌀 때 cause를 넘기고 있나?
- [ ] `Optional`을 필드나 파라미터에 쓰고 있진 않나?
- [ ] 컬렉션 반환 시 `null` 대신 빈 컬렉션을 주고 있나?
