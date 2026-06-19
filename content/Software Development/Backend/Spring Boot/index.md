---
title: Spring Boot
tags:
  - Backend
  - Java
  - Enterprise
  - Framework
  - Microservice
draft: false
---

# Spring Boot

> Java 엔터프라이즈의 표준 — 복잡한 설정을 자동화해 "그냥 실행되는" 백엔드를 만든다.

관련 개념: [[REST API]] · [[GraphQL]] · [[PostgreSQL]] · [[MySQL]] · [[Redis]] · [[Microservice]] · [[Clean Architecture]] · [[Design Pattern]]

---

## 1. 정의

Spring Boot는 Spring Framework 위에 만들어진 **자동 설정(Auto-configuration)** 레이어다. 기존 Spring의 방대한 XML 설정·빈(Bean) 선언을 대부분 자동화해, 개발자가 비즈니스 로직에 집중할 수 있게 한다.

2014년 첫 출시 이후 Java/Kotlin 백엔드의 사실상 표준이 됐다. 금융·공공·대기업 시스템에서 특히 강세다.

---

## 2. 핵심 개념

### 2.1 IoC(제어의 역전)와 DI(의존성 주입)

```java
// 인터페이스로 결합도를 낮춤 → [[Clean Architecture]]
public interface UserRepository {
    Optional<User> findById(Long id);
    User save(User user);
}

// Spring이 구현체를 자동으로 주입
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository; // 생성자 주입 (권장)

    public UserResponse getUser(Long id) {
        return userRepository.findById(id)
            .map(UserResponse::from)
            .orElseThrow(() -> new UserNotFoundException(id));
    }
}
```

### 2.2 AOP(관점 지향 프로그래밍)

로깅, 트랜잭션, 보안 등 횡단 관심사를 분리한다.

```java
// 메서드 실행 시간 자동 로깅
@Aspect
@Component
public class LoggingAspect {
    @Around("@annotation(Loggable)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long elapsed = System.currentTimeMillis() - start;
        log.info("{} 실행 시간: {}ms", joinPoint.getSignature().getName(), elapsed);
        return result;
    }
}
```

---

## 3. REST API 개발

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.getUser(id));
    }

    @PostMapping
    public ResponseEntity<UserResponse> createUser(@Valid @RequestBody UserCreateRequest request) {
        UserResponse response = userService.createUser(request);
        URI location = URI.create("/api/users/" + response.getId());
        return ResponseEntity.created(location).body(response);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
    }
}
```

→ [[REST API]]

---

## 4. Spring Data JPA — 데이터 접근

```java
// Repository 인터페이스만 선언하면 구현체 자동 생성
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    // 메서드 이름으로 쿼리 자동 생성
    List<User> findByActiveTrue();
    Optional<User> findByEmail(String email);

    // JPQL 커스텀 쿼리
    @Query("SELECT u FROM User u WHERE u.createdAt > :date AND u.active = true")
    List<User> findActiveUsersAfter(@Param("date") LocalDateTime date);
}

// 엔티티
@Entity
@Table(name = "users")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String email;

    private boolean active = true;

    @CreationTimestamp
    private LocalDateTime createdAt;
}
```

→ [[PostgreSQL]] · [[MySQL]]

---

## 5. 트랜잭션 관리

```java
@Service
@Transactional(readOnly = true) // 기본: 읽기 전용 트랜잭션
public class OrderService {

    @Transactional // 쓰기 작업은 명시적 선언
    public OrderResponse createOrder(OrderRequest request) {
        // 이 메서드 전체가 하나의 트랜잭션
        // 예외 발생 시 자동 롤백
        User user = userRepository.findById(request.getUserId())
            .orElseThrow();
        Product product = productRepository.findById(request.getProductId())
            .orElseThrow();
        product.decreaseStock(request.getQuantity()); // 재고 차감
        Order order = Order.create(user, product, request.getQuantity());
        return OrderResponse.from(orderRepository.save(order));
    }
}
```

---

## 6. Spring Security — 인증·인가

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

## 7. 캐싱 — Redis 연동

```java
@Configuration
@EnableCaching
public class CacheConfig {
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory factory) {
        return RedisCacheManager.builder(factory)
            .cacheDefaults(RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofHours(1)))
            .build();
    }
}

// 서비스에서 캐시 적용
@Cacheable(value = "users", key = "#id")
public UserResponse getUser(Long id) { ... }

@CacheEvict(value = "users", key = "#id")
public void deleteUser(Long id) { ... }
```

→ [[Redis]]

---

## 8. 마이크로서비스 전환

Spring Boot는 [[Microservice]] 아키텍처의 각 서비스 단위로도 사용된다.

- **Spring Cloud**: 서비스 디스커버리(Eureka), API 게이트웨이(Gateway), 설정 서버
- **Spring Cloud OpenFeign**: 선언형 HTTP 클라이언트로 서비스 간 통신
- **Actuator**: `/health`, `/metrics`, `/info` 엔드포인트 자동 제공 — 모니터링

```java
// Feign 클라이언트 — 다른 서비스 호출을 인터페이스로 선언
@FeignClient(name = "payment-service", url = "${services.payment.url}")
public interface PaymentClient {
    @PostMapping("/payments")
    PaymentResponse pay(@RequestBody PaymentRequest request);
}
```

→ [[Microservice]] · [[System Design]]

---

## 9. 테스트 전략

```java
// 슬라이스 테스트 — 필요한 레이어만 로드해 속도 향상
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean UserService userService;

    @Test
    void 사용자_조회_성공() throws Exception {
        given(userService.getUser(1L)).willReturn(new UserResponse(1L, "서연", "seoyeon@example.com"));

        mockMvc.perform(get("/api/users/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("서연"));
    }
}

// 통합 테스트 — Testcontainers로 실제 DB 사용
@SpringBootTest
@Testcontainers
class UserServiceIntegrationTest {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");
    ...
}
```

---

## 10. Spring Boot vs 다른 프레임워크

| 항목 | Spring Boot | [[FastAPI]] | [[Node.js]] Express |
|------|------------|----------|----------------|
| 언어 | Java/Kotlin | Python | JavaScript/TypeScript |
| 성숙도 | 매우 높음 | 중간 | 높음 |
| 엔터프라이즈 지원 | 최강 | 보통 | 보통 |
| 처리 성능 | 높음 | 높음 | 높음 |
| 학습 곡선 | 높음 | 낮음 | 낮음 |
| AI/ML 연동 | 간접적 | 직접적(Python) | 간접적 |

---

## 11. 참고 링크

- [Spring Boot 공식 문서](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Initializr](https://start.spring.io) — 프로젝트 생성기
- [Baeldung](https://www.baeldung.com) — Spring 실전 튜토리얼
