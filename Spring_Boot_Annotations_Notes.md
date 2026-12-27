# Spring Boot Annotations Notes

## Contents

- [Core & Configuration](#core--configuration)
- [REST API & Validation](#rest-api--validation)
- [Data JPA & Transactions](#data-jpa--transactions)
- [Security, Caching, Async & AOP](#security-caching-async--aop)
- [Microservices & Testing](#microservices--testing)

## Core &amp; Configuration

### 1. @SpringBootApplication

Put it on the main class. It combines three annotations:

- `@SpringBootConfiguration` (a specialised `@Configuration`): the class can declare beans.
- `@EnableAutoConfiguration`: Spring Boot configures beans automatically from the jars on the classpath.
- `@ComponentScan`: scans the package of this class and all sub-packages for components.

```java
@SpringBootApplication
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
// Useful attributes
@SpringBootApplication(
    exclude = { DataSourceAutoConfiguration.class },     // turn off one auto-configuration
    scanBasePackages = { "com.devllabs.orders", "com.devllabs.common" })
```

> Interview tip: Keep the main class in the root package (e.g. `com.devllabs.orders`). Classes in packages outside it are not scanned, a very common "bean not found" cause.

### 2. @EnableAutoConfiguration

Tells Spring Boot to configure beans based on the classpath, existing beans and properties.

- Spring Boot reads the candidate classes from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (older versions: `spring.factories`).
- Each auto-configuration is guarded by **conditions**: `@ConditionalOnClass` (a library is on the classpath), `@ConditionalOnMissingBean` (you have not defined your own), `@ConditionalOnProperty`.
- Example: add `spring-boot-starter-data-jpa` and a database driver, and Boot creates a DataSource, EntityManagerFactory and TransactionManager.
- **Your own bean always wins**: define a `DataSource` bean and the auto-configured one backs off.

```java
@EnableAutoConfiguration(exclude = SecurityAutoConfiguration.class)
// or in application.properties:
// spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
```

- See what was applied and why with `debug=true` (the condition evaluation report).

### 3. @ComponentScan

Tells Spring where to look for classes annotated with `@Component` (and `@Service`, `@Repository`, `@Controller`, `@Configuration`).

```java
@Configuration
@ComponentScan(basePackages = "com.devllabs.payments",
               excludeFilters = @ComponentScan.Filter(type = FilterType.ANNOTATION, classes = Deprecated.class))
public class PaymentConfig {}
```

- Without attributes, it scans the package of the annotated class and its sub-packages.
- `@SpringBootApplication` already includes it, so you add it yourself only for packages outside the main package.

### 4. @Configuration

Marks a class as a source of bean definitions (methods annotated with `@Bean`).

```java
@Configuration
public class AppConfig {
    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper().findAndRegisterModules();
    }
    @Bean
    public OrderService orderService() {
        return new OrderService(objectMapper());   // returns the SAME singleton bean
    }
}
```

- **Full mode** (default, `proxyBeanMethods = true`): Spring creates a CGLIB subclass of the class, so calling one `@Bean` method from another returns the existing singleton instead of creating a new object.
- `@Configuration(proxyBeanMethods = false)` ("lite mode") skips the proxy for faster startup; then never call @Bean methods directly, inject them as parameters instead.

> Interview tip: "What happens if you use @Component instead of @Configuration on a class with @Bean methods?" The beans still register, but inter-bean method calls create new objects each time because there is no proxy.

### 5. @Bean

Declares that a method's return value is a Spring bean. Use it for **third-party classes** you cannot annotate, or when creation needs logic.

```java
@Configuration
public class HttpConfig {
    @Bean(name = "paymentClient", initMethod = "start", destroyMethod = "close")
    public RestClient paymentClient(@Value("${payment.url}") String url) {   // dependencies as parameters
        return RestClient.builder().baseUrl(url).build();
    }
}
```

#### @Bean vs @Component

| Point | @Component | @Bean |
|---|---|---|
| Placed on | A class | A method inside a @Configuration class |
| Detected by | Component scanning | The configuration class being processed |
| Used for | Your own classes | Third-party classes, conditional or complex creation |
| Control over creation | Spring calls the constructor | You write the creation code |

### 6. @Component

The generic stereotype: marks a class as a Spring-managed bean found by component scanning.

```java
@Component
public class SlugGenerator {
    public String slug(String title) {
        return title.toLowerCase().replaceAll("[^a-z0-9]+", "-");
    }
}
```

- The default bean name is the class name with a lowercase first letter (`slugGenerator`); change it with `@Component("mySlug")`.
- `@Service`, `@Repository`, `@Controller` and `@Configuration` are all meta-annotated with `@Component`.

### 7. @Service

A `@Component` for the **business logic layer**. It adds no extra behaviour today; it documents intent and can be targeted by AOP pointcuts.

```java
@Service
public class OrderService {
    private final OrderRepository repo;
    private final PaymentClient paymentClient;
    public OrderService(OrderRepository repo, PaymentClient paymentClient) {
        this.repo = repo;
        this.paymentClient = paymentClient;
    }
}
```

### 8. @Repository

A `@Component` for the **data access layer**, with one real extra feature: **exception translation**. Database-specific exceptions (e.g. SQLException, Hibernate exceptions) are translated into Spring's unchecked `DataAccessException` hierarchy.

```java
@Repository
public class ReportDao {
    private final JdbcTemplate jdbc;
    public ReportDao(JdbcTemplate jdbc) { this.jdbc = jdbc; }
}
```

- Spring Data JPA interfaces (`extends JpaRepository`) do not need `@Repository`; Spring creates their implementation automatically.

> Interview tip: @Component vs @Service vs @Repository: technically all are components; @Repository adds exception translation, @Service is a semantic marker, and @Controller is required for request mapping.

### 9. @Autowired

Asks Spring to inject a dependency. It can be used on constructors, setters and fields.

```java
@Service
public class CheckoutService {
    private final CartService cart;
    private NotificationService notifier;
    public CheckoutService(CartService cart) {     // @Autowired optional: only one constructor
        this.cart = cart;
    }
    @Autowired(required = false)                   // optional dependency
    public void setNotifier(NotificationService notifier) { this.notifier = notifier; }
}
```

| Injection type | Recommendation |
|---|---|
| Constructor | Best: dependencies are final, explicit, easy to unit test, fails fast at startup |
| Setter | For optional dependencies |
| Field (@Autowired on a field) | Avoid: hidden dependencies, cannot be final, hard to test without Spring |

- Since Spring 4.3, a class with a **single constructor** does not need `@Autowired`.
- Injecting `List<PaymentGateway>` gives all beans of that type; `Map<String, PaymentGateway>` gives them by bean name.

### 10. @Qualifier

When several beans of the same type exist, Spring cannot choose and fails with `NoUniqueBeanDefinitionException`. `@Qualifier` names the exact bean to inject.

```java
@Service("upi")  public class UpiGateway  implements PaymentGateway {}
@Service("card") public class CardGateway implements PaymentGateway {}
@Service
public class PaymentService {
    private final PaymentGateway gateway;
    public PaymentService(@Qualifier("upi") PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

### 11. @Primary

Marks one bean as the **default** choice when several candidates of the same type exist.

```java
@Service
@Primary
public class CardGateway implements PaymentGateway {}   // injected when no qualifier is given
```

#### @Primary vs @Qualifier

- `@Primary` sets a default on the bean side.
- `@Qualifier` picks a specific bean on the injection side.
- If both are present, **@Qualifier wins**.

### 12. @Value

Injects a single value from properties, environment variables or a SpEL expression.

```java
@Service
public class MailService {
    @Value("${mail.sender}")                 private String sender;
    @Value("${mail.timeout-ms:5000}")        private int timeout;        // default 5000
    @Value("${app.admins}")                  private List<String> admins; // comma-separated
    @Value("#{${app.retry.count} * 2}")      private int maxRetries;     // SpEL expression
}
```

- `${...}` reads a property; `#{...}` evaluates a Spring Expression Language expression.
- If the property is missing and no default is given, startup fails.
- For many related values, prefer `@ConfigurationProperties`.

### 13. @ConfigurationProperties

Binds a **group of properties** with a common prefix into a type-safe object. Preferred over many `@Value` fields.

```yaml
app:
  payment:
    url: https://api.pay.com
    timeout: 3s
    retries: 3
```

```java
@ConfigurationProperties(prefix = "app.payment")
@Validated
public record PaymentProperties(@NotBlank String url, Duration timeout, int retries) {}
@SpringBootApplication
@ConfigurationPropertiesScan          // or @EnableConfigurationProperties(PaymentProperties.class)
public class App {}
```

- **Relaxed binding**: `retry-count`, `retryCount` and `RETRY_COUNT` (environment variable) all map to the same field.
- Supports nested objects, lists, maps, `Duration` and `DataSize` conversion, and validation with `@Validated`.

| Point | @Value | @ConfigurationProperties |
|---|---|---|
| Values | One at a time | A group with a prefix |
| Type safety | Weak | Strong (typed object) |
| Relaxed binding | Limited | Yes |
| SpEL | Yes | No |
| Validation | No | Yes (@Validated) |

### 14. @Profile

Registers a bean only when a given profile is active.

```java
@Configuration
@Profile("dev")
public class DevDataConfig {
    @Bean CommandLineRunner seedData(UserRepository repo) {
        return args -> repo.save(new User("test@devllabs.com"));
    }
}
@Service
@Profile("!prod")                            // every profile except prod
public class FakeSmsSender implements SmsSender {}
```

- Activate with `spring.profiles.active=dev`, the environment variable `SPRING_PROFILES_ACTIVE=prod`, or `--spring.profiles.active=prod`.
- Profile-specific files: `application-dev.yml`, `application-prod.yml`.
- Expressions are supported: `@Profile("dev & local")`, `@Profile("qa | uat")`.

### 15. @Scope

Defines a bean's scope (how many instances exist).

| Scope | Instances |
|---|---|
| singleton (default) | One per Spring container |
| prototype | A new instance every time it is requested |
| request | One per HTTP request |
| session | One per HTTP session |
| application | One per ServletContext |

```java
@Component
@Scope("prototype")
public class ReportBuilder {}
@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext {}               // proxy lets it be injected into singletons
```

> Interview tip: Spring does not manage the full lifecycle of prototype beans: `@PreDestroy` is never called for them. Injecting a prototype into a singleton gives one instance only; use `ObjectProvider<T>` or a scoped proxy to get a fresh one.

### 16. @Lazy

Delays creating a bean until it is first used, instead of at startup.

```java
@Service
@Lazy
public class HeavyReportService {}           // created on first use
@Service
public class OrderService {
    public OrderService(@Lazy AuditService audit) { ... }   // injects a lazy proxy
}
```

- Speeds up startup for rarely used, expensive beans. The downside: configuration errors appear later, at first use.
- `@Lazy` on an injection point is a common way to break a **circular dependency**, although redesigning is better.
- Global setting: `spring.main.lazy-initialization=true`.

### 17. @PostConstruct

Marks a method to run **once, after dependency injection is complete**, before the bean is used.

```java
import jakarta.annotation.PostConstruct;     // Spring Boot 3 (javax.* in Boot 2)
@Component
public class CurrencyCache {
    private final RateClient client;
    private Map<String, BigDecimal> rates;
    public CurrencyCache(RateClient client) { this.client = client; }
    @PostConstruct
    void load() {                            // dependencies are available here, not in the constructor's caller
        rates = client.fetchAllRates();
    }
}
```

- Use it for initialization that needs injected dependencies: warming caches, validating config.
- Alternatives: implement `InitializingBean.afterPropertiesSet()` or `@Bean(initMethod = "...")`.

### 18. @PreDestroy

Marks a method to run **before the bean is destroyed**, when the application context shuts down.

```java
@Component
public class KafkaPublisher {
    private final Producer<String, String> producer = createProducer();
    @PreDestroy
    void shutdown() {
        producer.flush();                    // send buffered messages
        producer.close();                    // release connections
    }
}
```

- Used to close connections, flush buffers and stop threads.
- Not called for prototype-scoped beans.

**Bean lifecycle order**: constructor, dependency injection, Aware callbacks, `BeanPostProcessor` (before), `@PostConstruct`, `afterPropertiesSet()`, init-method, `BeanPostProcessor` (after, where AOP proxies are created), bean in use, `@PreDestroy`, `destroy()`, destroy-method.

### 19. @ConditionalOnProperty (and other conditions)

Registers a bean only when a property has a certain value. Ideal for **feature flags** and switching implementations.

```java
@Service
@ConditionalOnProperty(name = "feature.new-pricing.enabled", havingValue = "true")
public class NewPricingEngine implements PricingEngine {}
@Service
@ConditionalOnProperty(name = "feature.new-pricing.enabled", havingValue = "false", matchIfMissing = true)
public class OldPricingEngine implements PricingEngine {}
```

#### Other common conditions

| Annotation | Bean is created when |
|---|---|
| @ConditionalOnMissingBean | No bean of that type exists yet (lets users override) |
| @ConditionalOnBean | A certain bean exists |
| @ConditionalOnClass | A class is on the classpath |
| @ConditionalOnMissingClass | A class is not on the classpath |
| @ConditionalOnWebApplication | The app is a web application |
| @Conditional(MyCondition.class) | Your custom Condition returns true |

These are exactly what Spring Boot's own auto-configuration uses.

### 20. @Import

Imports other configuration classes (or `ImportSelector` / `ImportBeanDefinitionRegistrar` implementations) into the current one, even if they are not found by component scanning.

```java
@Configuration
@Import({ SecurityConfig.class, KafkaConfig.class })
public class AppConfig {}
```

- Used to build modular configurations, shared libraries and custom `@EnableXxx` annotations. For example, `@EnableScheduling` is itself `@Import(SchedulingConfiguration.class)`.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Import(AuditConfig.class)
public @interface EnableAudit {}             // your own "enable" annotation
```

## REST API &amp; Validation

### 1. @RestController

Marks a class as a REST controller. It is `@Controller` + `@ResponseBody`: every method's return value is written directly to the HTTP response body as JSON (via Jackson), not resolved as a view name.

```java
@RestController
@RequestMapping("/api/v1/products")
public class ProductController {
    private final ProductService service;
    public ProductController(ProductService service) { this.service = service; }
    @GetMapping("/{id}")
    public ProductDto get(@PathVariable Long id) {
        return service.findById(id);          // serialized to JSON automatically
    }
}
```

### 2. @Controller

Marks a Spring MVC controller that returns **view names** (Thymeleaf, JSP), resolved by a ViewResolver.

```java
@Controller
public class HomeController {
    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("name", "devllabs");
        return "home";                        // renders templates/home.html
    }
    @GetMapping("/api/ping")
    @ResponseBody                             // this one method returns data, not a view
    public String ping() { return "pong"; }
}
```

#### @Controller vs @RestController

| Point | @Controller | @RestController |
|---|---|---|
| Returns | View name (HTML page) | Data (JSON/XML) |
| @ResponseBody needed | Yes, for data responses | No, it is included |
| Typical use | Server-rendered web pages | REST APIs, microservices |

### 3. @RequestMapping

Maps HTTP requests to a class or method. On the class it sets a common base path; on methods it can restrict the HTTP method, content types, parameters and headers.

```java
@RestController
@RequestMapping(path = "/api/v1/orders", produces = MediaType.APPLICATION_JSON_VALUE)
public class OrderController {
    @RequestMapping(method = RequestMethod.GET, path = "/{id}")    // same as @GetMapping("/{id}")
    public OrderDto get(@PathVariable Long id) { ... }
    @RequestMapping(method = RequestMethod.POST,
                    consumes = MediaType.APPLICATION_JSON_VALUE,
                    headers = "X-API-VERSION=1")
    public OrderDto create(@RequestBody CreateOrderRequest req) { ... }
}
```

- `produces` checks the client's `Accept` header; `consumes` checks the `Content-Type` header (mismatch returns 415 Unsupported Media Type).

### 4. @GetMapping

Shortcut for `@RequestMapping(method = GET)`. Used to **read** resources. GET must be safe (no changes) and idempotent.

```java
@GetMapping
public Page<OrderDto> list(@RequestParam(defaultValue = "0") int page,
                           @RequestParam(defaultValue = "20") int size) { ... }
@GetMapping("/{id}")
public ResponseEntity<OrderDto> get(@PathVariable Long id) {
    return service.find(id)
                  .map(ResponseEntity::ok)
                  .orElse(ResponseEntity.notFound().build());   // 404
}
```

### 5. @PostMapping

Shortcut for `@RequestMapping(method = POST)`. Used to **create** resources. POST is **not idempotent**: sending it twice creates two resources.

```java
@PostMapping
public ResponseEntity<OrderDto> create(@Valid @RequestBody CreateOrderRequest req) {
    OrderDto saved = service.create(req);
    URI location = URI.create("/api/v1/orders/" + saved.id());
    return ResponseEntity.created(location).body(saved);        // 201 Created + Location header
}
```

> Interview tip: For payments and orders, make POST safe to retry with an `Idempotency-Key` header stored on the server.

### 6. @PutMapping

Shortcut for `@RequestMapping(method = PUT)`. **Replaces** the whole resource. PUT is idempotent: sending the same request twice gives the same result.

```java
@PutMapping("/{id}")
public OrderDto replace(@PathVariable Long id, @Valid @RequestBody UpdateOrderRequest req) {
    return service.replace(id, req);          // all fields are overwritten
}
```

### 7. @PatchMapping

Shortcut for `@RequestMapping(method = PATCH)`. **Partially updates** a resource: only the fields sent are changed.

```java
@PatchMapping("/{id}/status")
public OrderDto updateStatus(@PathVariable Long id, @RequestBody StatusUpdate req) {
    return service.updateStatus(id, req.status());
}
```

#### PUT vs PATCH vs POST

| Method | Purpose | Idempotent |
|---|---|---|
| POST | Create a new resource | No |
| PUT | Replace the whole resource | Yes |
| PATCH | Update some fields | Not guaranteed (depends on implementation) |

### 8. @DeleteMapping

Shortcut for `@RequestMapping(method = DELETE)`. Removes a resource; idempotent (deleting twice leaves the same state).

```java
@DeleteMapping("/{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)       // 204
public void delete(@PathVariable Long id) {
    service.delete(id);
}
```

### 9. @PathVariable

Reads a value from the **URL path**. Used to identify a specific resource.

```java
@GetMapping("/users/{userId}/orders/{orderId}")
public OrderDto get(@PathVariable Long userId,
                    @PathVariable("orderId") Long id) {      // explicit name when they differ
    return service.find(userId, id);
}
@GetMapping({"/files", "/files/{name}"})
public String file(@PathVariable(required = false) String name) { ... }
```

- Type conversion is automatic; `/orders/abc` for a `Long` returns 400 Bad Request.

### 10. @RequestParam

Reads a **query parameter** (`?status=PAID&page=2`) or a form field. Used for filtering, sorting, searching and paging.

```java
@GetMapping("/orders")
public List<OrderDto> search(
        @RequestParam String status,                         // required by default
        @RequestParam(defaultValue = "0") int page,          // defaultValue makes it optional
        @RequestParam(required = false) String city,         // null when missing
        @RequestParam List<String> tags) {                   // ?tags=a&tags=b or ?tags=a,b
    ...
}
```

#### @PathVariable vs @RequestParam

| Point | @PathVariable | @RequestParam |
|---|---|---|
| Source | URL path: /orders/10 | Query string: /orders?status=PAID |
| Typical use | Identify a resource | Filter, sort, search, page |
| Required by default | Yes | Yes (unless defaultValue or required=false) |
| Missing value | 404 or 500 depending on mapping | 400 Bad Request |

### 11. @RequestBody

Converts the **HTTP request body** (JSON) into a Java object using an HttpMessageConverter (Jackson).

```java
public record CreateUserRequest(@NotBlank String name, @Email String email) {}
@PostMapping("/users")
public UserDto create(@Valid @RequestBody CreateUserRequest req) { ... }
```

- Only one `@RequestBody` per method (the body can be read once).
- Invalid JSON returns 400 (`HttpMessageNotReadableException`); a wrong Content-Type returns 415.
- GET requests should not have a body.

### 12. @RequestHeader

Reads an HTTP **request header**.

```java
@GetMapping("/profile")
public ProfileDto profile(@RequestHeader("Authorization") String auth,
                          @RequestHeader(value = "X-Request-Id", required = false) String requestId,
                          @RequestHeader HttpHeaders allHeaders) { ... }
```

- Common uses: API versioning headers, correlation IDs, client info, idempotency keys.
- Related: `@CookieValue("session")` reads a cookie.

### 13. @ResponseBody

Writes a method's return value directly into the response body instead of treating it as a view name.

```java
@Controller
public class StatusController {
    @GetMapping("/health-check")
    @ResponseBody
    public Map<String, String> health() { return Map.of("status", "UP"); }
}
```

- Already included in `@RestController`, so you only need it on individual methods of a `@Controller`.
- For full control of status and headers, return `ResponseEntity<T>` instead.

### 14. @ResponseStatus

Sets the HTTP status code of a response. It can be placed on a **controller method** or on a **custom exception class**.

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)           // 201 instead of 200
public OrderDto create(@RequestBody CreateOrderRequest req) { ... }
@ResponseStatus(HttpStatus.NOT_FOUND)         // thrown anywhere -> 404
public class OrderNotFoundException extends RuntimeException {
    public OrderNotFoundException(Long id) { super("Order " + id + " not found"); }
}
```

**Status codes to know**: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 409 Conflict, 415 Unsupported Media Type, 422 Unprocessable Entity, 429 Too Many Requests, 500 Internal Server Error, 503 Service Unavailable.

### 15. @CrossOrigin

Enables **CORS** (Cross-Origin Resource Sharing) so a browser app on another origin (e.g. a React app on localhost:3000) can call your API.

```java
@RestController
@CrossOrigin(origins = "https://app.devllabs.com", maxAge = 3600)
public class ProductController { ... }
```

- Browsers block cross-origin calls unless the server returns the right `Access-Control-Allow-*` headers. Postman and server-to-server calls are not affected.
- For many controllers, configure CORS globally (`WebMvcConfigurer.addCorsMappings` or in the Spring Security config) instead.
- Never use `origins = "*"` together with credentials (cookies) in production.

### 16. @RestControllerAdvice

A global handler that applies to all controllers. It is `@ControllerAdvice` + `@ResponseBody`. Combine it with `@ExceptionHandler` methods for **centralized exception handling**.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse notFound(OrderNotFoundException ex) {
        return new ErrorResponse("NOT_FOUND", ex.getMessage(), Instant.now());
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> invalid(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> fallback(Exception ex) {
        log.error("Unexpected error", ex);
        return ResponseEntity.internalServerError()
                .body(new ErrorResponse("INTERNAL_ERROR", "Something went wrong", Instant.now()));
    }
}
```

- Limit its scope with `@RestControllerAdvice(basePackages = "com.devllabs.orders")`.
- Spring Boot 3 also supports the standard **ProblemDetail** (RFC 7807) error body.

### 17. @ExceptionHandler

Marks a method that handles specific exceptions thrown by controller methods.

```java
@RestController
public class PaymentController {
    @ExceptionHandler(PaymentDeclinedException.class)            // only for this controller
    public ResponseEntity<String> declined(PaymentDeclinedException ex) {
        return ResponseEntity.status(HttpStatus.PAYMENT_REQUIRED).body(ex.getMessage());
    }
}
```

- Inside a controller it handles that controller only; inside `@RestControllerAdvice` it handles all controllers.
- When several handlers match, the **most specific exception type** wins, and a local handler wins over a global one.
- One method can handle several types: `@ExceptionHandler({A.class, B.class})`.

### 18. @Valid

Triggers **Bean Validation** (Jakarta Validation, Hibernate Validator) on a parameter or nested object. Needs `spring-boot-starter-validation`.

```java
public record AddressRequest(@NotBlank String city, @Pattern(regexp = "\\d{6}") String pincode) {}
public record CreateUserRequest(
    @NotBlank String name,
    @Email @NotBlank String email,
    @Valid @NotNull AddressRequest address) {}   // @Valid cascades into the nested object
@PostMapping("/users")
public UserDto create(@Valid @RequestBody CreateUserRequest req) { ... }
```

- If validation fails on a `@RequestBody`, Spring throws `MethodArgumentNotValidException` (400 by default), which you handle globally.

### 19. @Validated

Spring's variant of `@Valid` with two extra capabilities:

- **Validation groups**: validate different rules for create vs update.
- **Method-level validation** when put on a class: constraints on method parameters and return values of any Spring bean.

```java
public interface OnCreate {}
public interface OnUpdate {}
public record UserRequest(
    @Null(groups = OnCreate.class) @NotNull(groups = OnUpdate.class) Long id,
    @NotBlank(groups = {OnCreate.class, OnUpdate.class}) String name) {}
@PostMapping
public UserDto create(@Validated(OnCreate.class) @RequestBody UserRequest req) { ... }
@Service
@Validated                                          // validate method parameters of this bean
public class TransferService {
    public void transfer(@NotNull Long from, @Positive BigDecimal amount) { ... }
}
```

#### @Valid vs @Validated

| Point | @Valid | @Validated |
|---|---|---|
| From | Jakarta Validation (standard) | Spring |
| Validation groups | No | Yes |
| Cascade into nested fields | Yes | No (use @Valid on the field) |
| Method validation on a bean | No | Yes, on the class |

- Since Spring Framework 6.1, constraints directly on controller parameters (e.g. `@RequestParam @Min(1)` `int page`) are validated natively and raise `HandlerMethodValidationException`; older versions needed `@Validated` on the controller and raised `ConstraintViolationException`.

### 20. Constraint annotations: @NotNull, @NotBlank, @Size and more

| Annotation | Rule |
|---|---|
| @NotNull | Not null (empty string is fine) |
| @NotEmpty | Not null and not empty (String, Collection, Map, array) |
| @NotBlank | Not null and at least one non-whitespace character (Strings only) |
| @Size(min, max) | Length of String or size of a collection |
| @Min / @Max | Number range |
| @Positive / @PositiveOrZero / @Negative | Sign of a number |
| @Email | Valid email format |
| @Pattern(regexp) | Matches a regular expression |
| @Past / @Future / @PastOrPresent | Date checks |
| @Digits(integer, fraction) | Number format, e.g. money |
| @AssertTrue | Boolean must be true (e.g. accepted terms) |
| @Null | Must be null (e.g. id on create) |

```java
public record RegisterRequest(
    @NotBlank(message = "Name is required") @Size(max = 50) String name,
    @NotBlank @Email String email,
    @NotBlank @Size(min = 8, message = "Password must be at least 8 characters") String password,
    @NotNull @Past LocalDate dateOfBirth,
    @Pattern(regexp = "^[6-9]\\d{9}$", message = "Invalid mobile number") String mobile,
    @AssertTrue(message = "Accept the terms") boolean termsAccepted) {}
```

#### Custom constraint

```java
@Target(ElementType.FIELD) @Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PanValidator.class)
public @interface ValidPan {
    String message() default "Invalid PAN";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
public class PanValidator implements ConstraintValidator<ValidPan, String> {
    public boolean isValid(String v, ConstraintValidatorContext ctx) {
        return v != null && v.matches("[A-Z]{5}[0-9]{4}[A-Z]");
    }
}
```

> Interview tip: "@NotNull vs @NotEmpty vs @NotBlank" is one of the most asked questions. For the value " " (spaces): @NotNull passes, @NotEmpty passes, @NotBlank fails.

## Data JPA &amp; Transactions

### 1. @Entity

Marks a class as a JPA entity: a Java object mapped to a database table and managed by the persistence context (Hibernate).

```java
import jakarta.persistence.*;              // Spring Boot 3 (javax.persistence in Boot 2)
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String status;
    private BigDecimal total;
    protected Order() {}                    // JPA needs a no-arg constructor (can be protected)
    public Order(String status, BigDecimal total) { this.status = status; this.total = total; }
}
```

#### Rules for entities

- Must have a no-argument constructor (public or protected) and an `@Id`.
- The class must not be `final` (Hibernate creates proxy subclasses for lazy loading).
- Records cannot be entities; use records for DTOs instead.
- Entity name defaults to the class name; it is used in JPQL (`SELECT o FROM Order o`).

### 2. @Table

Customizes the table an entity is mapped to: name, schema, unique constraints and indexes.

```java
@Entity
@Table(name = "users",
       schema = "app",
       uniqueConstraints = @UniqueConstraint(columnNames = {"email"}),
       indexes = @Index(name = "idx_user_city", columnList = "city, created_at"))
public class User { ... }
```

- Without it, the table name comes from the entity name (with Spring Boot's naming strategy: `OrderItem` becomes `order_item`).
- Indexes and constraints here are used only when Hibernate generates the schema; in production manage the schema with Flyway or Liquibase.

### 3. @Id

Marks the **primary key** field. Every entity must have one.

```java
@Id
private Long id;                            // assigned manually if there is no @GeneratedValue
@Id
private UUID id = UUID.randomUUID();
```

- Prefer wrapper types (`Long`) over primitives (`long`): `null` clearly means "not yet saved".
- Composite keys use `@EmbeddedId` (an `@Embeddable` key class) or `@IdClass`.

### 4. @GeneratedValue

Tells JPA how to generate primary key values.

| Strategy | How it works | Notes |
|---|---|---|
| IDENTITY | Database auto-increment column | Simple (MySQL); disables JDBC batch inserts in Hibernate |
| SEQUENCE | A database sequence | Best performance with batching (PostgreSQL, Oracle) |
| TABLE | A separate table holds counters | Portable but slow; avoid |
| AUTO (default) | Provider chooses | Hibernate usually picks SEQUENCE |
| UUID | Generates a UUID | Good for distributed systems (JPA 3.1) |

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
@SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
private Long id;
```

- `allocationSize = 50` lets Hibernate reserve 50 ids per database call, which greatly speeds up bulk inserts.

### 5. @Column

Customizes how a field maps to a column.

```java
@Column(name = "email_address", nullable = false, unique = true, length = 150)
private String email;
@Column(precision = 12, scale = 2)          // DECIMAL(12,2) for money
private BigDecimal amount;
@Column(updatable = false)                  // never changed by UPDATE statements
private LocalDateTime createdAt;
@Column(columnDefinition = "TEXT")
private String description;
```

- Fields without `@Column` are still mapped (by default every non-static, non-transient field is persistent).
- `nullable`, `unique` and `length` affect schema generation; they are **not runtime validation**. Use `@NotNull` / `@Size` to validate.

### 6. @Transient

Marks a field that should **not** be stored in the database.

```java
@Entity
public class Product {
    private BigDecimal price;
    private int discountPercent;
    @Transient
    private BigDecimal finalPrice;          // calculated, not a column
    public BigDecimal getFinalPrice() {
        return price.multiply(BigDecimal.valueOf(100 - discountPercent)).divide(BigDecimal.valueOf(100));
    }
}
```

- `@Transient` (jakarta.persistence) excludes a field from **persistence**.
- The Java keyword `transient` excludes a field from **Java serialization** (and JPA also ignores it).
- Jackson's `@JsonIgnore` excludes a field from **JSON**. Three different things, often confused.

### 7. @Enumerated

Controls how an enum is stored.

```java
public enum OrderStatus { PENDING, PAID, SHIPPED, CANCELLED }
@Enumerated(EnumType.STRING)                // stores "PAID"
private OrderStatus status;
```

- **ORDINAL (the default)** stores the position (0, 1, 2...). If someone adds a new constant in the middle or reorders the enum, all existing data silently gets the wrong meaning.
- **Always use** `EnumType.STRING`. For custom codes, use an `AttributeConverter` with `@Converter`.

### 8. @Embeddable and @Embedded

Group several columns into a reusable **value object** stored in the owning entity's table (no separate table, no id).

```java
@Embeddable
public class Address {
    private String street;
    private String city;
    private String pincode;
}
@Entity
public class Customer {
    @Id @GeneratedValue private Long id;
    @Embedded
    private Address homeAddress;            // columns: street, city, pincode
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street",  column = @Column(name = "office_street")),
        @AttributeOverride(name = "city",    column = @Column(name = "office_city")),
        @AttributeOverride(name = "pincode", column = @Column(name = "office_pincode"))})
    private Address officeAddress;          // same type used twice: rename the columns
}
```

- Also used for composite primary keys with `@EmbeddedId`.

### 9. @OneToOne

One row relates to exactly one row of another entity (user and profile).

```java
@Entity
public class User {
    @Id @GeneratedValue private Long id;
    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    @JoinColumn(name = "profile_id")        // the users table has the foreign key
    private Profile profile;
}
@Entity
public class Profile {
    @Id @GeneratedValue private Long id;
    @OneToOne(mappedBy = "profile")         // inverse side, no foreign key here
    private User user;
}
```

- Default fetch is **EAGER**; set LAZY explicitly (note: lazy loading on the inverse side of a one-to-one often does not work without extra configuration).
- `@MapsId` lets the child share the parent's primary key, a clean option for one-to-one.

### 10. @OneToMany

One parent has many children (an order has many items).

```java
@Entity
public class Order {
    @Id @GeneratedValue private Long id;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
    public void addItem(OrderItem item) {   // helper keeps both sides in sync
        items.add(item);
        item.setOrder(this);
    }
}
```

- Default fetch is **LAZY**.
- `mappedBy = "order"` means the child (OrderItem) owns the relationship (it has the foreign key).
- `cascade = ALL` saves and deletes items together with the order; `orphanRemoval = true` deletes an item removed from the list.
- Without `mappedBy`, Hibernate creates an extra join table, which is usually not what you want.

### 11. @ManyToOne

Many children point to one parent. This side holds the **foreign key** and is the **owning side**.

```java
@Entity
public class OrderItem {
    @Id @GeneratedValue private Long id;
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id")
    private Order order;
}
```

- Default fetch is **EAGER**, which often causes extra queries. Set `fetch = FetchType.LAZY`.

#### Default fetch types

| Relationship | Default |
|---|---|
| @OneToOne | EAGER |
| @ManyToOne | EAGER |
| @OneToMany | LAZY |
| @ManyToMany | LAZY |

> Interview tip: Rule of thumb: make every relationship LAZY and load what each use case needs with JOIN FETCH or @EntityGraph. This avoids both the N+1 problem and loading too much data.

### 12. @ManyToMany

Many rows on each side relate to many on the other (students and courses). JPA uses a **join table**.

```java
@Entity
public class Student {
    @Id @GeneratedValue private Long id;
    @ManyToMany
    @JoinTable(name = "student_course",
               joinColumns = @JoinColumn(name = "student_id"),
               inverseJoinColumns = @JoinColumn(name = "course_id"))
    private Set<Course> courses = new HashSet<>();
}
@Entity
public class Course {
    @Id @GeneratedValue private Long id;
    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();
}
```

- Use `Set` instead of `List` (Hibernate handles Set more efficiently for many-to-many).
- Avoid `CascadeType.REMOVE` on many-to-many (deleting a student could delete shared courses).
- If the link needs extra columns (enrolled date, grade), model it as its own entity with two `@ManyToOne` relationships.

### 13. @JoinColumn

Defines the **foreign key column** of a relationship.

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "customer_id",                   // FK column in this table
            referencedColumnName = "id",            // column in the target table (default: its PK)
            nullable = false,
            foreignKey = @ForeignKey(name = "fk_order_customer"))
private Customer customer;
```

- Placed on the owning side. Without it, the default name is `<field>_<referenced id>` (e.g. `customer_id`).

### 14. @JoinTable

Defines the **join table** for `@ManyToMany` (or a unidirectional `@OneToMany` that uses a link table).

```java
@ManyToMany
@JoinTable(name = "user_roles",
           joinColumns = @JoinColumn(name = "user_id"),          // FK to this entity
           inverseJoinColumns = @JoinColumn(name = "role_id"))   // FK to the other entity
private Set<Role> roles = new HashSet<>();
```

### 15. @MappedSuperclass

A parent class whose fields are inherited by entities, but which is **not an entity itself** (no table, cannot be queried). Perfect for common columns.

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @CreatedDate @Column(updatable = false)
    private LocalDateTime createdAt;
    @LastModifiedDate
    private LocalDateTime updatedAt;
    @Version
    private Long version;
}
@Entity
public class Product extends BaseEntity { private String name; }   // gets all four columns
```

- Enable auditing with `@EnableJpaAuditing` on a configuration class.
- **@MappedSuperclass vs @Inheritance**: @MappedSuperclass only shares fields (no polymorphic queries). `@Inheritance(strategy = SINGLE_TABLE | JOINED | TABLE_PER_CLASS)` creates a real entity hierarchy you can query polymorphically.

### 16. @Version

Enables **optimistic locking**. Hibernate adds the version to every UPDATE's WHERE clause and increments it.

```java
@Entity
public class Product {
    @Id private Long id;
    private int stock;
    @Version
    private Long version;
}
// UPDATE product SET stock = ?, version = 4 WHERE id = ? AND version = 3
```

- If another transaction updated the row first, 0 rows match and Hibernate throws `OptimisticLockException` (Spring: `ObjectOptimisticLockingFailureException`). Catch it and retry or show a "data changed" message.
- Prevents **lost updates** without holding database locks. Best when conflicts are rare.
- Pessimistic alternative: `@Lock(LockModeType.PESSIMISTIC_WRITE)` on a repository method (`SELECT ...FOR UPDATE`).

### 17. @Query and @Param

Defines a custom query on a Spring Data repository method, in JPQL (default) or native SQL.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("SELECT o FROM Order o WHERE o.customer.id = :customerId AND o.status = :status")
    List<Order> findByCustomerAndStatus(@Param("customerId") Long customerId,
                                        @Param("status") OrderStatus status);
    @Query(value = "SELECT * FROM orders WHERE total > :min ORDER BY total DESC LIMIT 10",
           nativeQuery = true)
    List<Order> topOrders(@Param("min") BigDecimal min);
    @Query("SELECT new com.devllabs.dto.OrderSummary(o.id, o.total) FROM Order o")
    List<OrderSummary> summaries();                         // DTO projection
    @Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
    Optional<Order> findWithItems(@Param("id") Long id);    // fixes N+1
}
```

- JPQL uses **entity and field names**; native SQL uses **table and column names**.
- `@Param` binds named parameters (`:status`). It is optional when compiling with `-parameters` (Spring Boot's default), but interviewers expect you to know it.
- Simple queries do not need `@Query`: derived methods like `findByStatusAndTotalGreaterThan` are generated from the method name.

### 18. @Modifying

Required on `@Query` methods that **change data** (UPDATE, DELETE, INSERT).

```java
@Modifying(clearAutomatically = true)
@Transactional
@Query("UPDATE Order o SET o.status = :status WHERE o.createdAt < :cutoff")
int cancelOldOrders(@Param("status") OrderStatus status, @Param("cutoff") LocalDateTime cutoff);
```

- Returns the number of affected rows.
- Needs a transaction (`@Transactional` on the method or the calling service).
- Bulk updates **bypass the persistence context**: already loaded entities keep old values. `clearAutomatically = true` clears the context afterwards; `flushAutomatically = true` flushes pending changes first.
- Bulk updates also skip entity callbacks and `@Version` increments.

### 19. @EntityGraph

Tells Spring Data which relationships to **fetch together** in one query, without writing JPQL. A clean fix for the N+1 problem.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = {"items", "customer"})
    List<Order> findByStatus(OrderStatus status);           // orders + items + customer in one query
    @EntityGraph(attributePaths = "items")
    Optional<Order> findById(Long id);
}
```

**The N+1 problem**: loading 100 orders runs 1 query, then touching each order's lazy `items` runs 100 more. Fixes: `JOIN FETCH`, `@EntityGraph`, `@BatchSize` / `hibernate.default_batch_fetch_size`, or DTO projections.

- Fetching several collections at once can cause a Cartesian product or `MultipleBagFetchException`; fetch one collection per query or use `Set`.

### 20. @Transactional

Runs a method inside a database transaction: commit on success, rollback on failure. Spring implements it with an **AOP proxy** around the bean.

```java
@Service
public class TransferService {
    @Transactional
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        Account from = repo.findById(fromId).orElseThrow();
        Account to = repo.findById(toId).orElseThrow();
        from.debit(amount);                 // no save() needed: dirty checking flushes changes
        to.credit(amount);                  // an exception here rolls back the debit too
    }
    @Transactional(readOnly = true)         // optimizes read-only work
    public List<Account> statement(Long id) { ... }
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class,
                   isolation = Isolation.READ_COMMITTED, timeout = 5)
    public void audit(String msg) { ... }
}
```

**Rollback rules**: by default only on **unchecked exceptions** (RuntimeException and Error). Checked exceptions commit unless you set `rollbackFor`.

#### Propagation

| Type | Behaviour |
|---|---|
| REQUIRED (default) | Join the existing transaction, or start one |
| REQUIRES_NEW | Suspend the current one and start a new, independent one |
| NESTED | Savepoint inside the current transaction |
| SUPPORTS | Use a transaction if one exists, otherwise none |
| MANDATORY | Must run inside an existing transaction, else exception |
| NOT_SUPPORTED | Suspend any transaction and run without |
| NEVER | Throw if a transaction exists |

#### When @Transactional silently does nothing

- **Self-invocation**: calling a @Transactional method from another method in the same class bypasses the proxy.
- The method is private (never proxied). Before Spring 6, protected and package-private methods were ignored too.
- The exception is caught inside the method and not rethrown.
- A checked exception is thrown without `rollbackFor`.
- The class is not a Spring bean (created with `new`).

> Interview tip: Put @Transactional on the **service layer**, not on controllers or repositories. Keep transactions short: never call slow external APIs inside them.

## Security, Caching, Async &amp; AOP

### 1. @EnableWebSecurity

Marks the class that configures Spring Security for web requests. In Spring Security 6 you define a **SecurityFilterChain bean** (WebSecurityConfigurerAdapter was removed).

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http, JwtAuthFilter jwtFilter) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                                   // stateless REST API
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**", "/actuator/health").permitAll()
                .requestMatchers(HttpMethod.DELETE, "/api/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

- Spring Security is a chain of servlet filters that runs **before** your controllers.
- With Spring Boot, security is auto-configured as soon as the starter is added (every endpoint needs login, with a generated password). Your own SecurityFilterChain bean replaces that default.

### 2. @EnableMethodSecurity

Turns on security annotations on methods (`@PreAuthorize`, `@PostAuthorize`, and optionally `@Secured` and `@RolesAllowed`).

```java
@Configuration
@EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true)
public class MethodSecurityConfig {}
```

- `prePostEnabled` is true by default, so `@PreAuthorize` and `@PostAuthorize` work immediately.
- `securedEnabled = true` is needed for `@Secured`; `jsr250Enabled = true` for `@RolesAllowed`.
- It replaced the older `@EnableGlobalMethodSecurity` (deprecated in Spring Security 5.6+).
- URL rules (in the filter chain) protect endpoints; method security protects the **service layer** too, wherever it is called from.

### 3. @PreAuthorize

Checks a **SpEL expression before** the method runs. If it is false, the call is denied with `AccessDeniedException` (403).

```java
@Service
public class AccountService {
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteAccount(Long id) { ... }
    @PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
    public Report salaryReport() { ... }
    @PreAuthorize("hasAuthority('ACCOUNT_READ') and #username == authentication.name")
    public Account myAccount(String username) { ... }     // users can only read their own account
    @PreAuthorize("@accessChecker.canEdit(#orderId, authentication)")
    public void editOrder(Long orderId) { ... }           // call a bean for complex rules
}
```

- `hasRole('ADMIN')` checks the authority `ROLE_ADMIN` (the prefix is added automatically); `hasAuthority('ADMIN')` checks the exact string.
- Method parameters are available as `#name`.

### 4. @PostAuthorize

Checks a SpEL expression **after** the method runs, with access to the return value as `returnObject`.

```java
@PostAuthorize("returnObject.ownerUsername == authentication.name or hasRole('ADMIN')")
public Document getDocument(Long id) {
    return repo.findById(id).orElseThrow();
}
```

- Useful when the access decision depends on the loaded data (who owns this record).
- The method still runs (and its side effects happen) even if access is then denied, so use it only for reads.
- Related: `@PreFilter` and `@PostFilter` filter collections (e.g. remove items the user may not see).

### 5. @Secured

An older, simpler annotation that checks **roles only** (no SpEL expressions). Needs `@EnableMethodSecurity(securedEnabled = true)`.

```java
@Secured("ROLE_ADMIN")                      // the ROLE_ prefix must be written
public void resetPasswords() { ... }
@Secured({"ROLE_ADMIN", "ROLE_SUPPORT"})    // any of these roles
public void viewTickets() { ... }
```

### 6. @RolesAllowed

The standard Jakarta (JSR-250) equivalent of @Secured. Needs `@EnableMethodSecurity(jsr250Enabled =` `true)`.

```java
import jakarta.annotation.security.RolesAllowed;
@RolesAllowed({"ADMIN", "MANAGER"})        // ROLE_ prefix is added automatically
public void approveLeave(Long id) { ... }
```

#### Method security annotations compared

| Annotation | Expressions (SpEL) | Standard | Enable with |
|---|---|---|---|
| @PreAuthorize / @PostAuthorize | Yes | Spring | Default (prePostEnabled) |
| @Secured | No, roles only | Spring | securedEnabled = true |
| @RolesAllowed | No, roles only | Jakarta (JSR-250) | jsr250Enabled = true |

> Interview tip: Prefer @PreAuthorize in new code: it supports roles, authorities, parameters and custom bean checks.

### 7. @AuthenticationPrincipal

Injects the currently logged-in user (the principal) into a controller method.

```java
@GetMapping("/me")
public UserDto me(@AuthenticationPrincipal UserDetails user) {
    return userService.findByUsername(user.getUsername());
}
// With a JWT resource server
@GetMapping("/me")
public String me(@AuthenticationPrincipal Jwt jwt) {
    return jwt.getSubject() + " " + jwt.getClaimAsString("email");
}
```

- Cleaner than calling `SecurityContextHolder.getContext().getAuthentication().getPrincipal()`.
- The principal comes from the `SecurityContext`, filled by the authentication filter (e.g. your JWT filter).

### 8. @EnableCaching

Turns on Spring's caching abstraction so `@Cacheable`, `@CachePut` and `@CacheEvict` work.

```java
@Configuration
@EnableCaching
public class CacheConfig {}
```

```yaml
spring:
  cache:
    type: redis                 # or caffeine, simple (ConcurrentHashMap)
  data:
    redis:
      host: localhost
      port: 6379
```

- The annotations stay the same whichever provider you use (ConcurrentHashMap, Caffeine, Redis, Ehcache).
- Like @Transactional, caching works through **proxies**, so self-invocation skips the cache.

### 9. @Cacheable

Caches a method's result. On the next call with the same key, the cached value is returned and the method does **not run**.

```java
@Cacheable(value = "products", key = "#id")
public ProductDto getProduct(Long id) {
    return repo.findById(id).map(mapper::toDto).orElseThrow();   // runs only on a cache miss
}
@Cacheable(value = "prices", key = "#sku + ':' + #city",
           condition = "#city != null",          // cache only when true (checked before the call)
           unless = "#result == null")           // do not cache empty results (checked after)
public Price getPrice(String sku, String city) { ... }
```

- Default key: the method parameters. Set TTLs in the cache provider (e.g. Redis `spring.cache.redis.time-to-live=10m`), because annotations have no TTL setting.
- Cache only data that is read often and changes rarely; cache DTOs, not JPA entities.

### 10. @CachePut

**Always runs** the method and stores its result in the cache. Used to keep the cache updated after a change.

```java
@CachePut(value = "products", key = "#result.id")
public ProductDto update(ProductUpdateRequest req) {
    return mapper.toDto(repo.save(mapper.toEntity(req)));
}
```

**@Cacheable vs @CachePut**: @Cacheable skips the method on a cache hit; @CachePut never skips it and refreshes the cache. Do not put both on the same method.

### 11. @CacheEvict

Removes entries from a cache, so the next read loads fresh data.

```java
@CacheEvict(value = "products", key = "#id")
public void delete(Long id) { repo.deleteById(id); }
@CacheEvict(value = "products", allEntries = true)     // clear the whole cache
@Scheduled(fixedRate = 3_600_000)
public void clearProductsHourly() {}
@Caching(evict = {
    @CacheEvict(value = "products", key = "#p.id"),
    @CacheEvict(value = "productList", allEntries = true)})
public void update(Product p) { ... }                  // several cache operations at once
```

- `beforeInvocation = true` evicts even if the method throws.

> Interview tip: Evicting on update (and re-reading later) is usually safer than @CachePut, because it avoids writing stale data into the cache in concurrent updates.

### 12. @EnableAsync

Turns on support for `@Async` methods.

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean(name = "emailExecutor")
    public ThreadPoolTaskExecutor emailExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(4);
        ex.setMaxPoolSize(10);
        ex.setQueueCapacity(500);
        ex.setThreadNamePrefix("email-");
        ex.initialize();
        return ex;
    }
}
```

- Spring Boot auto-configures a default `ThreadPoolTaskExecutor` (`spring.task.execution.pool.*` properties). With `spring.threads.virtual.enabled=true` (Java 21), async tasks run on virtual threads.

### 13. @Async

Runs a method in a **separate thread**, so the caller does not wait.

```java
@Service
public class NotificationService {
    @Async("emailExecutor")                      // use a named executor
    public void sendWelcomeEmail(String to) {     // fire-and-forget
        mailClient.send(to, "Welcome!");
    }
    @Async
    public CompletableFuture<Report> buildReport(Long id) {   // async with a result
        return CompletableFuture.completedFuture(reportService.generate(id));
    }
}
```

#### Rules and pitfalls

- Return `void` or `CompletableFuture<T>`.
- Works through a **proxy**: calling an @Async method from the same class runs it synchronously.
- Make the method public on a Spring bean; private methods are never proxied.
- Exceptions from `void` methods are lost unless you configure an `AsyncUncaughtExceptionHandler`.
- The `@Transactional` context and the security context are **not** passed to the new thread automatically.

### 14. @EnableScheduling

Turns on support for `@Scheduled` methods.

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {}
```

- By default all scheduled tasks share **one thread**, so a slow task delays the others. Increase it with `spring.task.scheduling.pool.size=5`.

### 15. @Scheduled

Runs a method automatically on a schedule.

```java
@Component
public class Jobs {
    @Scheduled(fixedRate = 60_000)               // every 60 s, measured from each START
    public void syncPrices() { ... }
    @Scheduled(fixedDelay = 30_000, initialDelay = 10_000)   // 30 s after the previous run ENDS
    public void processQueue() { ... }
    @Scheduled(cron = "0 0 9 * * MON-FRI", zone = "Asia/Kolkata")   // 9 AM on weekdays
    public void dailyReport() { ... }
    @Scheduled(cron = "${jobs.cleanup.cron}")    // from properties
    public void cleanup() { ... }
}
```

- Spring cron has **6 fields**: second, minute, hour, day of month, month, day of week.
- `fixedRate` vs `fixedDelay`: fixedRate keeps a steady rhythm; fixedDelay always waits the full gap after the previous run finishes.
- Methods must return void and take no parameters.

> Interview tip: "What if the app runs on 3 instances?" The job runs 3 times. Use a distributed lock such as **ShedLock** (or a single scheduler service) so only one instance runs it.

### 16. @EventListener

Handles **application events** inside the same application. It decouples the code that publishes an event from the code that reacts to it (Observer pattern).

```java
public record OrderPlacedEvent(Long orderId, String email) {}
@Service
public class OrderService {
    private final ApplicationEventPublisher publisher;
    public OrderService(ApplicationEventPublisher publisher) { this.publisher = publisher; }
    public void place(Order o) {
        repo.save(o);
        publisher.publishEvent(new OrderPlacedEvent(o.getId(), o.getEmail()));
    }
}
@Component
public class OrderListeners {
    @EventListener
    public void sendEmail(OrderPlacedEvent e) { mail.sendConfirmation(e.email()); }
    @EventListener(condition = "#e.orderId > 1000")
    public void vipCheck(OrderPlacedEvent e) { ... }
    @EventListener(ApplicationReadyEvent.class)       // runs once the app has fully started
    public void onStartup() { log.info("Ready"); }
}
```

- Listeners run **synchronously in the same thread** by default; add `@Async` to run them in the background.
- These are in-memory events in one JVM. For other services use Kafka or RabbitMQ.

### 17. @TransactionalEventListener

An event listener that runs at a specific **transaction phase**, by default **after the transaction commits**.

```java
@Component
public class OrderNotifications {
    @TransactionalEventListener                       // phase = AFTER_COMMIT by default
    public void notifyCustomer(OrderPlacedEvent e) {
        sms.send(e.orderId() + " confirmed");         // only if the order was really saved
    }
    @TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
    public void onFailure(OrderPlacedEvent e) { log.warn("Order {} rolled back", e.orderId()); }
}
```

- Phases: `BEFORE_COMMIT`, `AFTER_COMMIT`, `AFTER_ROLLBACK`, `AFTER_COMPLETION`.
- Solves a real bug: with a plain @EventListener, the email could be sent even if the transaction later rolls back.
- If no transaction is active, the event is ignored unless `fallbackExecution = true`.

### 18. @Aspect

Declares a class as an **aspect** in Spring AOP: code for a cross-cutting concern (logging, timing, auditing, security) that applies to many methods without changing them.

```java
@Aspect
@Component                                       // the aspect must also be a bean
public class LoggingAspect {
    @Pointcut("execution(* com.devllabs..service.*.*(..))")
    public void serviceMethods() {}              // reusable pointcut: every service method
    @Pointcut("@annotation(com.devllabs.audit.Audited)")
    public void audited() {}                     // methods marked with a custom annotation
}
```

#### AOP terms

| Term | Meaning |
|---|---|
| Aspect | The class holding the cross-cutting logic |
| Advice | The action taken (@Before, @After, @Around...) |
| Pointcut | Expression selecting which methods to apply it to |
| Join point | A point in execution (in Spring AOP, a method call) |
| Weaving | Linking aspects to targets (Spring does it at runtime with proxies) |

- Spring AOP uses JDK dynamic proxies (for interfaces) or CGLIB (for classes). This is how @Transactional, @Cacheable and @Async work.
- Limitation: only public method calls that go through the proxy are intercepted (self-invocation is not).

### 19. @Around

The most powerful advice: it **wraps** the method call. You decide whether and when to call the real method with `proceed()`, and can change arguments, the return value or exceptions.

```java
@Aspect
@Component
public class TimingAspect {
    @Around("@annotation(com.devllabs.perf.Timed)")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();                // call the real method
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            log.info("{} took {} ms", pjp.getSignature().toShortString(), ms);
        }
    }
}
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME)
public @interface Timed {}
@Timed
public Report generate() { ... }                 // now timed automatically
```

- Forgetting to call `proceed()` means the real method never runs.
- Typical uses: timing, retries, caching, transactions, rate limiting.

### 20. @Before, @After and related advice

```java
@Aspect
@Component
public class AuditAspect {
    @Before("execution(* com.devllabs..controller.*.*(..))")
    public void logRequest(JoinPoint jp) {                  // runs before; cannot stop the call
        log.info("Calling {} with {}", jp.getSignature().getName(), Arrays.toString(jp.getArgs()));
    }
    @AfterReturning(pointcut = "execution(* com.devllabs..service.PaymentService.pay(..))",
                    returning = "result")
    public void onSuccess(Object result) {                  // only after a normal return
        audit.record("PAYMENT_OK", result);
    }
    @AfterThrowing(pointcut = "execution(* com.devllabs..service.*.*(..))", throwing = "ex")
    public void onError(JoinPoint jp, Exception ex) {       // only when an exception is thrown
        log.error("{} failed: {}", jp.getSignature().getName(), ex.getMessage());
    }
    @After("execution(* com.devllabs..service.*.*(..))")
    public void always(JoinPoint jp) { }                    // like finally: success or failure
}
```

| Advice | Runs |
|---|---|
| @Before | Before the method |
| @AfterReturning | After a successful return (can read the result) |
| @AfterThrowing | After an exception (can read it) |
| @After | After the method, always (like finally) |
| @Around | Wraps the call; controls everything |

## Microservices &amp; Testing

### 1. @EnableFeignClients

Turns on OpenFeign: Spring scans for interfaces annotated with `@FeignClient` and creates HTTP client implementations for them.

```java
@SpringBootApplication
@EnableFeignClients(basePackages = "com.devllabs.orders.client")
public class OrderServiceApplication {}
```

- Needs the `spring-cloud-starter-openfeign` dependency.

### 2. @FeignClient

A **declarative HTTP client**: you write an interface with Spring MVC annotations, and Feign generates the code that calls the other service.

```java
@FeignClient(name = "payment-service",                  // service name in discovery (load-balanced)
             path = "/api/payments",
             fallbackFactory = PaymentClientFallbackFactory.class)
public interface PaymentClient {
    @PostMapping
    PaymentResponse pay(@RequestBody PaymentRequest request);
    @GetMapping("/{id}")
    PaymentResponse get(@PathVariable("id") Long id);
}
@Component
public class PaymentClientFallbackFactory implements FallbackFactory<PaymentClient> {
    public PaymentClient create(Throwable cause) {
        return new PaymentClient() {
            public PaymentResponse pay(PaymentRequest r) { return PaymentResponse.pending(r.orderId());
    }
            public PaymentResponse get(Long id) { throw new ServiceUnavailableException("payment-service down"); }
        };
    }
}
```

- Use `url = "https://api.partner.com"` for external APIs that are not in service discovery.
- Fallbacks need the circuit breaker integration: `spring.cloud.openfeign.circuitbreaker.enabled=true`.
- Always configure timeouts: `spring.cloud.openfeign.client.config.default.connect-timeout` and `read-timeout`.
- Error responses become `FeignException`; translate them with a custom `ErrorDecoder`.

### 3. @LoadBalanced

Marks a `RestTemplate`, `RestClient.Builder` or `WebClient.Builder` bean so that it resolves **service names** through service discovery and spreads calls across instances (Spring Cloud LoadBalancer).

```java
@Configuration
public class ClientConfig {
    @Bean
    @LoadBalanced
    public RestClient.Builder restClientBuilder() { return RestClient.builder(); }
}
// "inventory-service" is a service name, not a hostname
String stock = restClientBuilder.build()
    .get().uri("http://inventory-service/api/stock/{sku}", sku)
    .retrieve().body(String.class);
```

- The default algorithm is round robin. Feign clients are load-balanced automatically.

### 4. @EnableDiscoveryClient

Registers the application with a **service registry** (Eureka, Consul, Zookeeper) and lets it look up other services.

```java
@SpringBootApplication
@EnableDiscoveryClient
public class InventoryServiceApplication {}
```

```yaml
spring:
  application:
    name: inventory-service            # the name other services use to find it
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka
```

- With a discovery starter on the classpath, registration happens automatically, so the annotation is **optional** in current Spring Cloud. Interviewers still ask about it.
- The Eureka server itself uses `@EnableEurekaServer`.
- On Kubernetes, Services and DNS usually replace Eureka.

### 5. @CircuitBreaker (Resilience4j)

Wraps a call in a **circuit breaker**: when a downstream service keeps failing, calls fail fast and go to a fallback instead of waiting and exhausting threads.

```java
@Service
public class OrderService {
    @CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
    public PaymentResponse pay(PaymentRequest req) {
        return paymentClient.pay(req);
    }
    // Same return type and parameters, plus the exception as the last parameter
    private PaymentResponse paymentFallback(PaymentRequest req, Throwable ex) {
        log.warn("Payment service unavailable: {}", ex.getMessage());
        return PaymentResponse.pending(req.orderId());
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        sliding-window-size: 10
        failure-rate-threshold: 50          # open when 50% of the last 10 calls failed
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
```

**States**: CLOSED (calls pass, failures counted), OPEN (calls fail fast to the fallback), HALF_OPEN (a few trial calls; success closes, failure opens again).

### 6. @Retry

Retries a failed call automatically, for **temporary** failures such as a network blip or a 503.

```java
@Retry(name = "inventoryService", fallbackMethod = "stockFallback")
public StockResponse checkStock(String sku) {
    return inventoryClient.stock(sku);
}
```

```yaml
resilience4j:
  retry:
    instances:
      inventoryService:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true    # 500ms, 1s, 2s...
        retry-exceptions:
          - java.io.IOException
          - feign.RetryableException
        ignore-exceptions:
          - com.devllabs.BadRequestException   # never retry client errors
```

- Retry only **idempotent** operations, or use idempotency keys; otherwise a retried payment could charge twice.
- Combine with backoff and jitter so retries do not overload a struggling service.
- Default Resilience4j aspect order: **Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( method ) ) ) ) )**, so each retry attempt passes through the circuit breaker.

### 7. @RateLimiter

Limits how many calls are allowed in a time period. Extra calls wait briefly or fail with `RequestNotPermitted`.

```java
@RateLimiter(name = "smsProvider", fallbackMethod = "smsLimited")
public void sendOtp(String mobile) { smsClient.send(mobile); }
private void smsLimited(String mobile, RequestNotPermitted ex) {
    throw new TooManyRequestsException("Try again in a few seconds");   // map to HTTP 429
}
```

```yaml
resilience4j:
  ratelimiter:
    instances:
      smsProvider:
        limit-for-period: 10                # 10 calls
        limit-refresh-period: 1s            # per second
        timeout-duration: 0                 # do not wait for a permit
```

- Protects your own service or respects a third-party API's limits. This limit is per instance; for a limit shared by all instances, use Redis or the API gateway.

### 8. @Bulkhead

Limits the number of **concurrent** calls to a dependency, so one slow service cannot use up every thread (like watertight compartments in a ship).

```java
@Bulkhead(name = "reportService", type = Bulkhead.Type.SEMAPHORE, fallbackMethod = "busy")
public Report generate(Long id) { return reportClient.generate(id); }
```

```yaml
resilience4j:
  bulkhead:
    instances:
      reportService:
        max-concurrent-calls: 20
        max-wait-duration: 100ms
```

- Types: **SEMAPHORE** (limits concurrent calls in the caller's thread) and **THREADPOOL** (runs calls in a separate bounded pool; the method must return CompletableFuture).

#### Resilience4j annotations compared

| Annotation | Protects against |
|---|---|
| @CircuitBreaker | A dependency that keeps failing |
| @Retry | Temporary failures |
| @RateLimiter | Too many calls per time period |
| @Bulkhead | Too many calls at the same time |
| @TimeLimiter | Calls that take too long (async methods) |

### 9. @RefreshScope

Beans with `@RefreshScope` are **re-created with new configuration values** at runtime, without restarting the application.

```java
@RestController
@RefreshScope
public class FeatureController {
    @Value("${feature.discount-percent}")
    private int discount;
    @GetMapping("/discount")
    public int discount() { return discount; }
}
```

- Typical flow: change the value in the **Spring Cloud Config** Git repo, call `POST /actuator/refresh` (or broadcast with Spring Cloud Bus), and refresh-scoped beans pick up the new value on their next use.
- `@ConfigurationProperties` beans are rebound on refresh automatically, without this annotation.

### 10. @KafkaListener

Marks a method that consumes messages from Kafka topics.

```java
@Component
public class InventoryConsumer {
    @KafkaListener(topics = "order-created", groupId = "inventory-service", concurrency = "3")
    public void onOrderCreated(OrderCreatedEvent event,
                               @Header(KafkaHeaders.RECEIVED_PARTITION) int partition) {
        inventoryService.reserve(event);
    }
}
// Producer side
kafkaTemplate.send("order-created", event.orderId().toString(), event);   // key keeps per-order ordering
```

- `groupId`: consumers in the same group share the topic's partitions; `concurrency` runs several consumer threads (useful up to the number of partitions).
- Failed messages: configure a `DefaultErrorHandler` with retries and a **Dead Letter Topic**, or use `@RetryableTopic`.
- Delivery is usually **at-least-once**, so make the consumer idempotent.
- Spring Boot auto-configures Kafka; `@EnableKafka` is only needed without Boot's auto-configuration.

### 11. @SpringBootTest

Starts the **full application context** for integration tests.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class OrderApiIntegrationTest {
    @Autowired TestRestTemplate rest;
    @Test
    void createsOrder() {
        ResponseEntity<OrderDto> res = rest.postForEntity("/api/v1/orders",
                new CreateOrderRequest("SKU-1", 2), OrderDto.class);
        assertThat(res.getStatusCode()).isEqualTo(HttpStatus.CREATED);
    }
}
```

- `webEnvironment`: `MOCK` (default, no real server), `RANDOM_PORT` (real server on a random port), `DEFINED_PORT`, `NONE`.
- Slowest test type because it loads every bean. Spring caches the context between test classes with the same configuration.
- Combine with **Testcontainers** to test against a real database or Kafka in Docker.

### 12. @WebMvcTest

A **slice test** that loads only the web layer: controllers, `@ControllerAdvice`, filters, converters and validation. Services and repositories are not loaded, so you mock them.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mockMvc;
    @MockitoBean OrderService orderService;          // replaces the real bean with a mock
    @Test
    void returnsOrder() throws Exception {
        when(orderService.findById(1L)).thenReturn(new OrderDto(1L, "PAID"));
        mockMvc.perform(get("/api/v1/orders/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.status").value("PAID"));
    }
    @Test
    void rejectsInvalidBody() throws Exception {
        mockMvc.perform(post("/api/v1/orders").contentType(MediaType.APPLICATION_JSON).content("{}"))
               .andExpect(status().isBadRequest());
    }
}
```

- Fast, and tests URL mapping, JSON, status codes, validation and exception handling.

### 13. @DataJpaTest

A **slice test** for the persistence layer: loads entities, repositories, `EntityManager` and Flyway/Liquibase migrations only.

```java
@DataJpaTest
class OrderRepositoryTest {
    @Autowired OrderRepository repo;
    @Autowired TestEntityManager em;
    @Test
    void findsPaidOrders() {
        em.persist(new Order("PAID", new BigDecimal("500")));
        em.persist(new Order("PENDING", new BigDecimal("200")));
        assertThat(repo.findByStatus("PAID")).hasSize(1);
    }
}
```

- Each test runs in a transaction that is **rolled back** afterwards, so tests do not affect each other.
- By default it replaces your DataSource with an embedded database (H2). To test against the real database type, use `@AutoConfigureTestDatabase(replace = Replace.NONE)` with Testcontainers.
- Other slices: `@WebFluxTest`, `@JsonTest`, `@RestClientTest`, `@DataMongoTest`, `@DataRedisTest`.

### 14. @MockitoBean (replaces @MockBean)

Adds a **Mockito mock** to the Spring application context, replacing any existing bean of that type. Used in Spring tests to isolate the code under test.

```java
import org.springframework.test.context.bean.override.mockito.MockitoBean;
@WebMvcTest(PaymentController.class)
class PaymentControllerTest {
    @MockitoBean PaymentService paymentService;       // Spring Framework 6.2 / Boot 3.4+
    @MockitoSpyBean AuditService auditService;        // replaces @SpyBean: wraps the real bean
}
```

- `@MockBean` and `@SpyBean` (Spring Boot) are **deprecated since Spring Boot 3.4** and replaced by `@MockitoBean` and `@MockitoSpyBean` (Spring Framework).

#### @Mock vs @MockitoBean

| Point | @Mock (Mockito) | @MockitoBean / @MockBean (Spring) |
|---|---|---|
| Needs Spring context | No | Yes |
| Speed | Very fast | Slower (context startup) |
| Use in | Plain unit tests | @WebMvcTest, @SpringBootTest |
| Effect | Creates a mock object | Replaces the bean inside the context |

### 15. @AutoConfigureMockMvc

Configures a `MockMvc` instance in a `@SpringBootTest`, so you can call your endpoints without starting a real server while the full context is loaded.

```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityIntegrationTest {
    @Autowired MockMvc mockMvc;
    @Test
    void adminEndpointNeedsAuth() throws Exception {
        mockMvc.perform(get("/admin/users")).andExpect(status().isUnauthorized());
    }
    @Test
    @WithMockUser(roles = "ADMIN")                     // spring-security-test
    void adminCanAccess() throws Exception {
        mockMvc.perform(get("/admin/users")).andExpect(status().isOk());
    }
}
```

- `@WebMvcTest` already configures MockMvc; you need this annotation only with `@SpringBootTest`.

### 16. @TestConfiguration

Defines **extra or replacement beans for tests only**. Unlike `@Configuration`, it is not picked up by component scanning in your main application.

```java
@TestConfiguration
public class TestClockConfig {
    @Bean
    @Primary
    public Clock fixedClock() {                       // make time-based logic predictable
        return Clock.fixed(Instant.parse("2026-12-21T10:00:00Z"), ZoneOffset.UTC);
    }
}
@SpringBootTest
@Import(TestClockConfig.class)
class InvoiceServiceTest { ... }
```

- Can also be a static nested class inside the test, where it is picked up automatically.

### 17. @ActiveProfiles

Activates Spring profiles for a test class, so `application-test.yml` and `@Profile("test")` beans are used.

```java
@SpringBootTest
@ActiveProfiles("test")
class PaymentFlowTest { ... }
```

```yaml
# src/test/resources/application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
payment:
  url: http://localhost:9999                    # a WireMock stub instead of the real provider
```

### 18. @ExtendWith

A JUnit 5 annotation that registers **extensions**, which add behaviour to tests (dependency injection, mocks, lifecycle hooks).

```java
@ExtendWith(MockitoExtension.class)               // plain Mockito unit test, no Spring
class PriceCalculatorTest { ... }
@ExtendWith(SpringExtension.class)                // integrates the Spring TestContext
class SomeSpringTest { ... }
```

- `@SpringBootTest`, `@WebMvcTest` and `@DataJpaTest` already include `@ExtendWith(SpringExtension.class)`, so do not add it again.
- In JUnit 4 the equivalent was `@RunWith(SpringRunner.class)` / `@RunWith(MockitoJUnitRunner.class)`.

### 19. @Mock and @InjectMocks

Mockito annotations for **fast unit tests without Spring**.

- `@Mock` creates a mock object whose methods return defaults until you stub them.
- `@InjectMocks` creates the real class under test and injects the mocks into it (constructor, then setter, then field injection).

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock OrderRepository repo;
    @Mock PaymentClient paymentClient;
    @InjectMocks OrderService orderService;           // real object with the two mocks injected
    @Test
    void placesOrderWhenPaymentSucceeds() {
        when(paymentClient.pay(any())).thenReturn(PaymentResponse.success("TXN-1"));
        when(repo.save(any(Order.class))).thenAnswer(inv -> inv.getArgument(0));
        Order order = orderService.place(new CreateOrderRequest("SKU-1", 1));
        assertThat(order.getStatus()).isEqualTo("PAID");
        verify(repo, times(1)).save(any(Order.class));
        verify(paymentClient).pay(argThat(r -> r.amount().signum() > 0));
    }
    @Test
    void throwsWhenPaymentFails() {
        when(paymentClient.pay(any())).thenThrow(new PaymentDeclinedException("Card declined"));
        assertThrows(PaymentDeclinedException.class,
                     () -> orderService.place(new CreateOrderRequest("SKU-1", 1)));
        verify(repo, never()).save(any());
    }
}
```

- Related: `@Spy` (real object with selected methods stubbed), `@Captor` (captures arguments with `ArgumentCaptor`).
- **Mock vs spy**: a mock is fully fake; a spy calls the real methods unless stubbed.

### 20. @ParameterizedTest

Runs the same test with **different inputs** (JUnit 5), avoiding copy-pasted tests.

```java
@ParameterizedTest
@ValueSource(strings = {"", "  ", "abc", "12345678901"})
void rejectsInvalidMobile(String mobile) {
    assertFalse(validator.isValidMobile(mobile));
}
@ParameterizedTest(name = "{0} items of {1} -> {2}")
@CsvSource({
    "1, 100, 100",
    "3, 100, 300",
    "10, 100, 900"          // 10% bulk discount
})
void calculatesTotal(int qty, int price, int expected) {
    assertEquals(expected, calculator.total(qty, price));
}
@ParameterizedTest
@EnumSource(OrderStatus.class)
void everyStatusHasALabel(OrderStatus status) { assertNotNull(status.label()); }
@ParameterizedTest
@MethodSource("invalidRequests")
void rejectsBadRequests(CreateOrderRequest req) { ... }
static Stream<CreateOrderRequest> invalidRequests() { return Stream.of(...); }
```

**Sources**: `@ValueSource`, `@CsvSource`, `@CsvFileSource`, `@EnumSource`, `@MethodSource`, `@NullAndEmptySource`.

### Most asked comparisons (quick revision)

| Question | Short answer |
|---|---|
| @Component vs @Bean | Class-level, found by scanning vs method-level in @Configuration, for third-party classes |
| @Component vs @Service vs @Repository | All beans; @Repository adds DB exception translation; @Service is a marker |
| @Controller vs @RestController | Views vs JSON; @RestController = @Controller + @ResponseBody |
| @PathVariable vs @RequestParam | URL path segment vs query parameter |
| @Valid vs @Validated | Standard, cascades vs Spring, supports groups and method validation |
| @NotNull vs @NotEmpty vs @NotBlank | Not null / not null and not empty / has non-space characters |
| @Primary vs @Qualifier | Default bean vs explicit choice; @Qualifier wins |
| @Value vs @ConfigurationProperties | One value vs typed group with validation |
| @Cacheable vs @CachePut | Skip method on hit vs always run and update cache |
| @Mock vs @MockitoBean | Plain Mockito vs mock inside the Spring context |
| @SpringBootTest vs @WebMvcTest vs @DataJpaTest | Full context vs web slice vs JPA slice |
| @Transactional not working | Self-invocation, private method, caught exception, checked exception |
