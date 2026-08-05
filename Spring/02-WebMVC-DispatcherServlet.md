# 02. Spring Web MVC — DispatcherServlet / 프론트 컨트롤러 / Filter·Interceptor / CORS

> 질문은행 **E8~E11, E14, E15, E16**.
> `Spring/00-커리큘럼.md` Stage 6에 대응.
> 채점 포인트: **① `doDispatch` 흐름을 순서대로 말하는가 ② Controller 1개로 되는 이유(무상태)
> ③ Filter 예외를 `@ControllerAdvice`가 못 잡는 이유**

---

## 1. Spring은 Servlet을 어떻게 구성했나 (E15) + 프론트 컨트롤러 (E9)

### 두괄식 (40초)

> "순수 서블릿 시대에는 **URL마다 서블릿을 만들고 `web.xml`에 등록**했습니다.
> 그러면 인증·로깅·인코딩·파라미터 바인딩 같은 **공통 관심사가 모든 서블릿에 중복**됩니다.
>
> Spring은 이걸 **프론트 컨트롤러 패턴**으로 풀었습니다.
> **`DispatcherServlet`이라는 서블릿 하나가 모든 요청을 받고,
> 내부에서 `HandlerMapping`으로 어느 컨트롤러가 처리할지 찾아 위임**합니다.
>
> 그래서 얻는 게 세 가지입니다.
> ① **공통 처리를 한 곳에** (인터셉터·예외 처리·바인딩)
> ② **컨트롤러가 서블릿 API에서 자유로워짐** — POJO로 작성 가능
> ③ **확장 지점이 인터페이스로 열림** (`HandlerMapping`·`HandlerAdapter`·`ViewResolver`·`ArgumentResolver`)"

### 프론트 컨트롤러 패턴 (E9)

```
❌ 서블릿 시대                    ✅ 프론트 컨트롤러
/order  → OrderServlet           모든 요청 → DispatcherServlet
/member → MemberServlet                        │
/pay    → PayServlet                    HandlerMapping으로 분기
(각각 인증·로깅·인코딩 중복)            → OrderController.method()
```

---

## 2. DispatcherServlet 동작 원리 (E8) ★

```
① 요청 수신 (DispatcherServlet#doDispatch)
② HandlerMapping 조회        → 어떤 핸들러(컨트롤러 메서드)가 처리할지 + 인터셉터 체인
③ HandlerAdapter 조회        → 그 핸들러를 실행할 방법 (@RequestMapping / HttpRequestHandler …)
④ Interceptor.preHandle      → false면 여기서 중단
⑤ ArgumentResolver           → @RequestParam/@RequestBody/@PathVariable 바인딩 + 검증
⑥ 핸들러(컨트롤러) 실행       → ModelAndView 또는 반환값
⑦ ReturnValueHandler         → @ResponseBody면 HttpMessageConverter로 JSON 직렬화
⑧ Interceptor.postHandle
⑨ ViewResolver → View 렌더링 (JSON API면 생략)
⑩ Interceptor.afterCompletion (예외 발생해도 실행)
   ※ 예외 시 → HandlerExceptionResolver → @ExceptionHandler / @ControllerAdvice
```

> ★ **`DispatcherServlet#doDispatch()` 메서드 하나가 Spring MVC의 전부**다. 한 번은 정독할 것.

| 핵심 전략 인터페이스 | 역할 |
|---|---|
| **HandlerMapping** | URL → 핸들러 (`RequestMappingHandlerMapping`) |
| **HandlerAdapter** | 핸들러 실행 방법 (`RequestMappingHandlerAdapter`) |
| **ArgumentResolver** | 파라미터 바인딩 — **커스텀 확장 지점**(`@LoginUser` 등) |
| **HttpMessageConverter** | 본문 ↔ 객체 (Jackson) |
| **ViewResolver** | 논리 뷰명 → View |
| **HandlerExceptionResolver** | 예외 → 응답 |

---

## 3. ★ 요청마다 Thread인데 Controller가 1개인 이유 (E14)

> **컨트롤러가 무상태(stateless)이기 때문이다.**

```java
@RestController
public class OrderController {
    private final OrderService service;    // ✅ final 의존성 — 읽기만, 안전

    @GetMapping("/orders")
    public List<Order> list(@RequestParam Long userId) {
        List<Order> result = service.find(userId);   // ✅ 지역 변수 = 스레드별 스택
        return result;
    }
}
```

- **지역 변수와 메서드 파라미터는 각 스레드의 스택에 따로 존재**한다 (→ `JVM-Java/11 §4`)
- 그래서 여러 스레드가 같은 인스턴스의 메서드를 동시에 호출해도 **서로 간섭하지 않는다**
- **이점**: 요청마다 컨트롤러를 생성하지 않아 **GC 압력·객체 생성 비용이 없다**

### ★ 역으로 — 이렇게 하면 즉시 버그

```java
@RestController
public class BadController {
    private Long currentUserId;              // ❌ 모든 요청이 공유
    private List<Item> items = new ArrayList<>();  // ❌ 스레드 안전하지 않음

    @GetMapping("/x")
    public void x(@RequestParam Long userId) {
        this.currentUserId = userId;         // ❌ 다른 요청이 덮어씀 → 데이터 유출
    }
}
```
> **재현이 어려운 간헐 버그**가 되고, 심하면 **다른 사용자의 데이터가 응답에 섞인다.**
> 요청 범위 상태가 필요하면 `ThreadLocal`(→ **`remove()` 필수**, `JVM-Java/02`)
> 또는 `@Scope("request")` 빈.

---

## 4. Servlet Filter vs Spring Interceptor (E10) ★

```
클라이언트
   ↓
[ Servlet Container ]
   ↓
Filter chain              ← ★ 서블릿 스펙 (Spring 밖)
   ↓
DispatcherServlet
   ↓
Interceptor.preHandle     ← ★ Spring MVC 스펙 (Spring 안)
   ↓
Controller
   ↓
Interceptor.postHandle → afterCompletion
   ↓
Filter chain (역순)
```

| | **Filter** | **Interceptor** |
|---|---|---|
| 스펙 | **Servlet (javax/jakarta)** | **Spring MVC** |
| 위치 | DispatcherServlet **밖** | **안** |
| 다루는 객체 | `ServletRequest/Response` | + **핸들러 정보(`HandlerMethod`)**, ModelAndView |
| 요청/응답 **교체** | **가능**(Wrapper) | 불가 |
| Spring 빈 사용 | 가능하나 설정 필요 | 자연스러움 |
| 예외 처리 | **`@ControllerAdvice` 도달 X** | 도달 가능 |
| 적합 용도 | **인코딩, CORS, 로깅, 요청 본문 캐싱, 보안 필터체인(Spring Security)** | **인증/인가 확인, 핸들러 기반 로깅, 공통 모델 추가** |

> ★ 판단 기준: **"핸들러 정보(어떤 컨트롤러·어떤 애노테이션인지)가 필요하면 Interceptor,
> 요청/응답 자체를 조작해야 하면 Filter."**

---

## 5. ★ Filter / Interceptor의 예외 처리 (E16)

### 문제

```java
public class AuthFilter implements Filter {
    public void doFilter(...) {
        if (invalid) throw new UnauthorizedException();   // ❌ @ControllerAdvice가 못 잡는다
    }
}
```
**이유**: `@ControllerAdvice`(`HandlerExceptionResolver`)는 **DispatcherServlet 안에서 동작**한다.
Filter는 그 **바깥**이라 예외가 **서블릿 컨테이너까지 올라가** 기본 에러 페이지가 나간다.

### 해결 (3가지)

| 방법 | 내용 |
|---|---|
| **① Filter 안에서 직접 응답 작성** ★ 가장 단순 | `response.setStatus(401)` + `ObjectMapper`로 JSON 본문 직접 write |
| **② `HandlerExceptionResolver` 주입해 위임** | Spring의 예외 처리 로직을 재사용 |
| **③ `/error` 로 포워딩** | `BasicErrorController` 사용 (Spring Boot) |

```java
// ① 권장 형태 — 응답 포맷을 컨트롤러 예외와 통일할 것
response.setStatus(HttpStatus.UNAUTHORIZED.value());
response.setContentType("application/json;charset=UTF-8");
objectMapper.writeValue(response.getWriter(), ErrorResponse.of("UNAUTHORIZED", ...));
```

> ★ 실무 포인트: **에러 응답 포맷이 Filter와 `@ControllerAdvice`에서 달라지는 게 흔한 사고**다.
> 클라이언트가 파싱을 못 한다 → **공통 `ErrorResponse` 클래스를 양쪽에서 쓰도록** 통일.

**Interceptor**: `preHandle`에서 던진 예외는 **`@ControllerAdvice`가 잡는다** (DispatcherServlet 안).
단 `afterCompletion`은 예외 후에도 실행되므로 **리소스 정리(ThreadLocal `remove` 등)** 를 여기에 둔다.

---

## 6. CORS 에러 해결 (E11)

### 먼저 원리

> CORS 에러는 **서버가 막은 게 아니라 브라우저가 막은 것**이다.
> 브라우저의 **동일 출처 정책(Same-Origin Policy)** 때문에,
> 다른 출처(scheme+host+port)로의 요청 응답에 **`Access-Control-Allow-Origin` 헤더가 없으면**
> 브라우저가 JS에게 응답을 넘기지 않는다.
> **서버는 요청을 이미 처리했다** — 이 점을 아는 게 중요하다(그래서 `curl`로는 잘 된다).

### Preflight

- 단순 요청이 아니면(커스텀 헤더, `PUT/DELETE`, `application/json` 등)
  브라우저가 먼저 **`OPTIONS` 요청**을 보낸다 → 서버가 허용 여부를 응답해야 본 요청이 나간다

### 해결 방법

| 방법 | 코드 |
|---|---|
| **메서드/클래스 단위** | `@CrossOrigin(origins = "https://app.example.com")` |
| **전역 설정** ★ | `WebMvcConfigurer#addCorsMappings` |
| **필터** | `CorsFilter` + `CorsConfigurationSource` |
| **Spring Security 사용 시** ★ | **`http.cors()`를 반드시 활성화** — 안 하면 시큐리티 필터가 먼저 막아 MVC 설정이 무의미 |
| 프록시 | 프론트 개발 서버 proxy, 또는 리버스 프록시로 **같은 출처로 만들기**(→ `아키텍처/02`) |

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("https://app.example.com")   // ★ 와일드카드 지양
                .allowedMethods("GET","POST","PUT","DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)                       // 쿠키 전송 허용
                .maxAge(3600);                                // preflight 캐시
    }
}
```

### ★ 함정

| 함정 | 내용 |
|---|---|
| **`allowCredentials(true)` + `allowedOrigins("*")`** | **스펙상 금지 조합** → 에러. `allowedOriginPatterns` 사용 |
| Spring Security와 순서 | 시큐리티 필터가 먼저 → `http.cors()` 필요 |
| **와일드카드 남용** | `*`는 사실상 CORS 보호 포기 — 운영에서는 명시적 도메인 |
| **CORS는 보안이 아니다** | 브라우저 정책일 뿐. **서버 인가는 별도로** 해야 한다 |
| 서버 사고 시 응답에 헤더 누락 | 500 에러 응답에 CORS 헤더가 없어 **원인이 CORS로 오인**됨 |

---

## 7. 꼬리질문

1. **"DispatcherServlet 흐름을 설명해보세요"** → §2 10단계
2. **"프론트 컨트롤러의 이점은?"** → 공통 처리 집중 + 컨트롤러의 POJO화 + 확장 지점
3. **"컨트롤러가 싱글톤인데 동시 요청이 안전한 이유는?"** → **무상태 + 지역변수는 스레드 스택** (§3)
4. **"Filter와 Interceptor 중 인증은 어디에?"** → **인증은 보통 Filter(Spring Security), 인가 세부는 Interceptor/메서드 시큐리티**
5. **"Filter에서 던진 예외가 `@ControllerAdvice`에 안 잡힙니다"** → 위치 문제 (§5)
6. **"CORS 에러를 서버에서 고쳐달라는데 맞나요?"** → 맞다. **브라우저가 막지만 허용 헤더는 서버가 준다**
7. **"OPTIONS 요청이 왜 오나요?"** → preflight
8. **"`@ControllerAdvice`와 `HandlerExceptionResolver` 관계는?"** → 전자는 후자의 구현 위에서 동작

---

## 8. 셀프 체크

- [ ] `doDispatch` 흐름을 10단계로 말할 수 있나?
- [ ] 컨트롤러가 1개여도 되는 이유를 **메모리 관점**으로 설명할 수 있나?
- [ ] 우리 컨트롤러/서비스에 가변 인스턴스 필드가 있진 않나?
- [ ] Filter와 Interceptor의 위치 차이를 그릴 수 있나?
- [ ] Filter 예외의 에러 응답 포맷이 `@ControllerAdvice`와 통일돼 있나?
- [ ] CORS 설정에 와일드카드 + credentials 조합이 있진 않나?
- [ ] Spring Security를 쓰면서 `http.cors()`를 켰나?
