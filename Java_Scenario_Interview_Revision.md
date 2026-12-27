# Java Backend Scenario Interview Questions

**Answer pattern:** Symptom → Cause → Verify → Fix → Prevention

## Sections

- [Java Concurrency and Collections](#java-concurrency-and-collections)
- [JVM, Memory and Performance](#jvm-memory-and-performance)
- [Spring Boot](#spring-boot)
- [Database and JPA](#database-and-jpa)
- [Microservices and System Design](#microservices-and-system-design)
- [Deployment and Production Debugging](#deployment-and-production-debugging)

## Java Concurrency and Collections

### Q1. HashMap with 1 million entries is slow

**Scenario:** A HashMap holds 1M entries and performance keeps degrading. Why, and what do you do?

> **In simple words:** Too many keys land in the same drawer, so Java has to search inside the drawer.

- **Bad hashCode():** many keys share a bucket. Lookup goes from O(1) to O(n), or O(log n) once Java 8+ turns a long chain into a tree (8+ nodes and table size 64+).
- **Repeated resizing:** the map was not pre-sized, so it rehashes again and again while filling.
- **Mutable key:** a field used in hashCode() changes after put(), so the entry can no longer be found.
- **Fix:** correct hashCode()/equals(), use immutable keys (String, record), pre-size with capacity = expected / 0.75 + 1 (or HashMap.newHashMap(n) in Java 19+).

**Say in interview:** First I check the key's hashCode and equals, because poor distribution creates long chains. Then I check whether the map was pre-sized and whether keys are immutable. I confirm with a profiler before changing anything.

### Q2. HashMap cache returns wrong values under load

**Scenario:** A HashMap used as a cache occasionally returns incorrect or missing values when traffic is high.

> **In simple words:** HashMap is not built for many threads writing at once.

- **Race on writes:** two threads update together and one update is lost.
- **Resize race:** concurrent rehashing corrupts buckets (Java 7 could even loop forever at 100% CPU).
- **Visibility:** without synchronization, one thread may not see another thread's latest write.
- **Also check:** is the cache key complete? A key missing tenantId or locale returns another user's data.
- **Fix:** ConcurrentHashMap, or Caffeine if you need eviction and TTL.

**Say in interview:** HashMap is not thread-safe, so concurrent put and resize can lose or corrupt data. I would move to ConcurrentHashMap, or Caffeine when I need expiry and size limits.

### Q3. ConcurrentHashMap still gives wrong business results

**Scenario:** We already use ConcurrentHashMap, but two profiles get created for the same user.

> **In simple words:** Each single call is safe. Two calls together are not.

- **Problem:** check-then-act. Another thread can run between containsKey() and put().
- **Fix:** use the atomic methods computeIfAbsent(), putIfAbsent(), compute(), merge().
- Keep the function inside computeIfAbsent short, and do not modify the same map inside it.
- A value object stored in the map (for example a mutable list) still needs its own thread safety.
- It only protects one JVM. Across many pods you need a database constraint.

```java
// Broken
if (!map.containsKey(id)) map.put(id, createProfile());

// Correct
map.computeIfAbsent(id, k -> createProfile());
```

**Say in interview:** ConcurrentHashMap protects its own structure, not my business sequence. I make the whole check-and-act atomic with computeIfAbsent or merge.

### Q4. synchronized everywhere and the app is slow

**Scenario:** The code has synchronized on almost every method. Response time is poor.

> **In simple words:** Everyone is waiting in one line, even people who do not need the same counter.

- **Cause:** lock contention. Threads queue on the same monitor, even for read-only work.
- **Find it:** thread dumps (many BLOCKED threads on one monitor) or a JFR / async-profiler lock profile.
- **Fix:** lock only the critical lines, use different locks for different data, use AtomicInteger, LongAdder, ConcurrentHashMap, or ReadWriteLock for read-heavy data.
- Never hold a lock while calling a database or remote API.

**Say in interview:** I would profile to find the contended lock, shrink the critical section, and replace shared mutable state with concurrent classes where possible.

### Q5. synchronized vs ReentrantLock vs ReadWriteLock

**Scenario:** Interviewer: when would you choose each one?

> **In simple words:** Simple lock, lock with extra features, and a lock that lets many readers in together.

- **synchronized:** simple cases. Released automatically, even on exception. No timeout, no fairness.
- **ReentrantLock:** when you need tryLock with timeout, lockInterruptibly, fairness, or multiple Conditions. You must unlock in finally.
- **ReentrantReadWriteLock:** many reads, few writes, and reads that take noticeable time. Many readers run together; a writer is exclusive.
- For very short reads, a ReadWriteLock can be slower than a plain lock. Measure first.

```java
lock.lock();
try { update(); }
finally { lock.unlock(); }
```

**Say in interview:** By default I use synchronized. I move to ReentrantLock for timeouts or interruptibility, and to ReadWriteLock only for read-heavy data where measurement shows a benefit.

### Q6. Double-checked locking: why volatile?

**Scenario:** Explain the double-checked Singleton. What breaks without volatile?

> **In simple words:** Without volatile, another thread may receive a house whose furniture is not yet placed.

- First check avoids locking on every call. Second check, inside the lock, stops two instances.
- **Without volatile:** the reference can become visible before the constructor's writes. Another thread sees a non-null but half-built object.
- volatile creates a happens-before relation that prevents this.
- Simpler alternatives: enum singleton, static holder class, or a Spring bean.

```java
private static volatile Singleton instance;
public static Singleton getInstance() {
    if (instance == null) {
        synchronized (Singleton.class) {
            if (instance == null) instance = new Singleton();
        }
    }
    return instance;
}
```

**Say in interview:** volatile guarantees that once a thread sees the reference, it also sees a fully constructed object.

### Q7. wait() vs sleep() and deadlock

**Scenario:** What is the difference, and how can each one make the application hang?

> **In simple words:** sleep() naps while holding the key. wait() hands the key back and waits to be called.

- **sleep():** Thread class, pauses for a time, does **not** release locks.
- **wait():** Object class, must be called inside synchronized, releases that object's monitor, resumes on notify()/notifyAll(), timeout, or spurious wakeup.
- **sleep risk:** sleeping inside a lock blocks everyone. It becomes a true deadlock only if there is a circular dependency.
- **wait risk:** missed signal (notify happens before wait) means waiting forever.
- Always call wait() inside a while loop that checks the condition.

**Say in interview:** sleep keeps the lock and wait releases it. With wait I always re-check the condition in a loop to handle missed signals and spurious wakeups.

### Q8. Thread pool: core 20, max 100, queue 500

**Scenario:** Traffic spikes suddenly. How are tasks allocated?

> **In simple words:** Fill the regular staff, then the waiting room, then hire temporary staff, then turn people away.

- Tasks 1 to 20: a new core thread is created for each.
- Tasks 21 to 520: go into the queue. No new threads yet.
- Tasks 521 to 600: queue is full, so extra threads are created up to 100. The new thread runs the new task first.
- Beyond 600 (all busy and queue full): RejectedExecutionHandler runs. Default is AbortPolicy (exception). CallerRunsPolicy gives back-pressure.
- These numbers assume no task finishes during the spike.
- Trap: with an unbounded queue, max pool size is never used.

**Say in interview:** Core threads first, then the queue, then up to max threads, then rejection. I size these from measured task time and downstream limits.

### Q9. CompletableFuture chain hangs randomly

**Scenario:** An async chain sometimes never completes. How do you debug it?

> **In simple words:** Either a worker is stuck, or nobody ever delivers the result.

- Take several thread dumps. Look at ForkJoinPool.commonPool and custom executor threads stuck on I/O, DB, join() or get().
- **Common pool starvation:** async methods without an executor use the shared commonPool. Blocking calls there freeze unrelated work.
- **Nested join:** a task waits for another task in the same small pool, which has no free thread.
- **Lost errors:** add whenComplete / exceptionally and log. An unobserved exception fails silently.
- **Fix:** timeouts and a dedicated bounded executor. Note orTimeout() fails the future but does not stop the running task, so set client timeouts too.

```java
CompletableFuture.supplyAsync(this::callService, ioExecutor)
    .orTimeout(2, TimeUnit.SECONDS)
    .whenComplete((r, ex) -> { if (ex != null) log.error("failed", ex); });
```

**Say in interview:** I check thread dumps for blocked pool threads, make sure every stage has error handling, add timeouts, and move blocking work to its own executor.

### Q10. parallelStream is fast locally, slow in production

**Scenario:** 10 million records: parallelStream helps on your laptop but hurts production. Why?

> **In simple words:** Your laptop has free cooks. In production, everyone shares one small kitchen.

- It uses the JVM-wide ForkJoinPool.commonPool(), shared with other code.
- A pod with cpu: 2 has very little parallelism, so splitting adds overhead.
- Blocking calls (DB, HTTP) inside the stream occupy pool threads.
- Loading 10M records at once also creates GC pressure.
- **Fix:** process in chunks (Spring Batch, or a dedicated bounded ExecutorService), page or stream from the database, and measure.

**Say in interview:** Parallel streams share the common pool and depend on available cores. For large production jobs I use chunked processing on an isolated executor or Spring Batch.

### Q11. Design a thread-safe LRU cache

**Scenario:** Implement an LRU cache that several threads can use.

> **In simple words:** A small shelf: when full, remove the item you have not touched for the longest time.

- LinkedHashMap with accessOrder = true keeps entries in usage order.
- removeEldestEntry() evicts when size exceeds capacity.
- get() also changes the order, so reads need an exclusive lock. A ReadWriteLock does not help here.
- In production use Caffeine (Window TinyLFU eviction, high concurrency).

```java
class LruCache<K, V> {
    private final Map<K, V> map;
    LruCache(int cap) {
        map = new LinkedHashMap<>(16, 0.75f, true) {
            protected boolean removeEldestEntry(Map.Entry<K, V> e) {
                return size() > cap;
            }
        };
    }
    synchronized V get(K k) { return map.get(k); }
    synchronized void put(K k, V v) { map.put(k, v); }
}
```

**Say in interview:** I would use LinkedHashMap in access order with a lock around get and put, and use Caffeine in real projects.

### Q12. Wallet balance goes negative / one update overwrites another

**Scenario:** Many threads update the same balance. Some balances become negative or updates get lost.

> **In simple words:** Two people read Rs.100, both spend Rs.60, and both think it was fine.

- **Cause:** read, check, write is not atomic (lost update).
- **Best for a simple debit:** one conditional UPDATE. 0 rows updated means insufficient balance.
- **Optimistic lock (@Version):** good when conflicts are rare. Catch the failure and retry in a new transaction.
- **Pessimistic lock (SELECT ... FOR UPDATE):** good for hot rows. Keep the transaction short.
- Add a CHECK (balance >= 0) constraint as a safety net (MySQL 8.0.16+).
- Java locks and AtomicLong protect only one JVM. A Redis lock alone is not enough for money, so keep the database guard.

```sql
UPDATE wallet
SET balance = balance - :amount
WHERE user_id = :userId AND balance >= :amount;
```

**Say in interview:** I put the rule in the database: an atomic conditional update or row locking, plus a constraint. In-memory locks do not work across pods.


## JVM, Memory and Performance

### Q13. CPU is 100% after deployment, heap looks normal

**Scenario:** How would you investigate?

> **In simple words:** Find the busy thread, then find what line it is running.

- top or ps to get the Java PID, then top -H -p PID to list the hottest threads.
- Take 3 thread dumps a few seconds apart (jcmd PID Thread.print).
- Match the thread ID with nid in the dump (hex in older JDKs, may be decimal in newer ones). Same stack each time is your suspect.
- If hot threads are GC threads, check jstat -gcutil PID 1000 and GC logs.
- Use async-profiler or JFR for a flame graph.
- Common causes: infinite loop, busy-wait, bad regex, retry loop without delay, heavy allocation. Roll back first if users are affected.

```bash
top -H -p <PID>
printf '%x\n' <TID>          # 3164 -> c5c
jcmd <PID> Thread.print > dump1.txt
```

**Say in interview:** I stabilise first, then map the hot OS thread to the Java stack using thread dumps, and confirm with a profiler.

### Q14. Memory leak: ran fine for 30 days, then OutOfMemoryError

**Scenario:** No code change, but the app crashes with OOM. How do you find the leak?

> **In simple words:** Something keeps collecting objects and never throws them away.

- **Confirm:** memory used after each GC keeps rising over days.
- **Capture:** -XX:+HeapDumpOnOutOfMemoryError, or jcmd PID GC.heap_dump /tmp/heap.hprof (pauses the app and contains sensitive data).
- **Analyse:** Eclipse MAT: Leak Suspects and Dominator Tree, then Path to GC Roots.
- **Usual culprits:** unbounded map or static collection, ThreadLocal not removed, listeners never deregistered, unclosed resources.
- Check the OOM message: Java heap space, Metaspace, or unable to create native thread need different fixes.
- Also consider data growth: no code change does not mean no data change.

**Say in interview:** A slow failure suggests accumulation. I check the post-GC trend, take a heap dump, and follow the reference chain to whatever is holding the objects.

### Q15. ThreadLocal causing a memory leak

**Scenario:** How does it happen and how do you prevent it?

> **In simple words:** Threads are reused, so what you leave in a thread's pocket stays there.

- Tomcat and executors reuse threads.
- Without remove(), the value stays attached to the live thread.
- It can also leak one user's data into the next request.
- Always remove() in a finally block (a filter is a good place).

```java
try {
    context.set(value);
    chain.doFilter(req, res);
} finally {
    context.remove();
}
```

**Say in interview:** Pool threads live long, so I always clear ThreadLocal in finally, both for memory and for data safety.

### Q16. GC runs every 30 seconds and pauses for 2 seconds

**Scenario:** How do you fix it?

> **In simple words:** The cleaner is called too often and takes too long, so find out why the room fills up.

- Turn on GC logs: -Xlog:gc*:file=gc.log. Check whether these are Full GCs and why (allocation failure, System.gc(), metaspace).
- Old generation staying full after GC means a leak or too small a heap.
- Reduce allocation: paging, streaming, smaller payloads, bounded caches.
- Then tune: increase heap, move to G1 (if on Parallel GC) or ZGC.
- Do not change many flags at once. Change one, measure.

**Say in interview:** I read the GC log first. The fix depends on whether it is a leak, an undersized heap, high allocation, or the wrong collector.

### Q17. G1GC vs ZGC

**Scenario:** When would you choose each?

> **In simple words:** G1 is the balanced all-rounder. ZGC is for very short pauses.

- **G1:** default collector, balances throughput and pause time, pause target 200 ms by default. Good for most services.
- **ZGC:** pauses usually under 1 ms and they do not grow with heap size. Needs extra CPU and memory headroom.
- Choose ZGC for strict latency targets or very large heaps.
- Java 21 has generational ZGC via -XX:+UseZGC -XX:+ZGenerational; it is the default ZGC mode from Java 23.

**Say in interview:** I start with G1 and move to ZGC only if pause times break the latency SLA, after load testing both.

### Q18. 50,000 requests/sec: reduce object creation and GC pressure

**Scenario:** What would you change?

> **In simple words:** Create less rubbish, so there is less to clean.

- Profile allocations first (JFR, async-profiler alloc mode).
- Avoid boxing in hot paths, avoid string concatenation in loops, avoid building log messages that are not printed.
- Return only needed fields, paginate, stream large responses.
- Reuse expensive thread-safe objects such as ObjectMapper.
- Pool only truly expensive things (connections, network buffers). Pooling small objects usually makes GC worse.
- Consider ZGC and right-size the heap.

**Say in interview:** I measure allocation hot spots first, remove unnecessary objects, then tune the collector.

### Q19. Works with 100 users, crashes with 20,000

**Scenario:** Which metrics do you check first?

> **In simple words:** Find which resource runs out.

- **GC:** pause time and frequency.
- **Heap:** used after GC, and the OOM type.
- **Threads:** Tomcat busy threads (default max 200), BLOCKED / WAITING counts.
- **DB pool:** HikariCP active, pending, timeouts.
- **OS:** file descriptors (Too many open files), CPU throttling, container OOMKilled.

**Say in interview:** I check saturation in order: CPU, memory and GC, request threads, DB connections, file descriptors, then downstream latency.


## Spring Boot

### Q20. @Transactional on a private method does nothing

**Scenario:** Why does it silently fail?

> **In simple words:** Spring puts a guard at the front door. Calls made inside the house never pass the guard.

- Spring applies @Transactional through a proxy around the bean.
- A private method cannot be intercepted by the proxy.
- Self-invocation (this.method()) also skips the proxy, even for public methods.
- Spring 6+ can intercept protected and package-private methods with class-based proxies, but not private ones.
- **Fix:** move the method to another bean, use TransactionTemplate, or AspectJ weaving.
- Related trap: checked exceptions do not roll back by default; use rollbackFor.

**Say in interview:** It is proxy-based AOP, so only calls that go through the proxy are transactional. I move the logic to a separate bean.

### Q21. Two beans of the same type

**Scenario:** How does Spring decide which one to inject?

> **In simple words:** Spring needs a hint, otherwise it refuses to guess.

- It first finds all candidates by type.
- @Qualifier at the injection point narrows the choice.
- Otherwise @Primary wins.
- Otherwise Spring may match the field or parameter name to a bean name.
- If still unclear: NoUniqueBeanDefinitionException at startup.
- You can also inject List&lt;PaymentService&gt; or Map&lt;String, PaymentService&gt; to use all (Strategy pattern).

**Say in interview:** Type first, then qualifier, primary, and name fallback. I prefer an explicit @Qualifier for clarity.

### Q22. @Async method throws and nobody catches it

**Scenario:** What happens to the exception?

> **In simple words:** It happens in another thread, so the caller never hears about it.

- **void method:** goes to AsyncUncaughtExceptionHandler; the default only logs it.
- **CompletableFuture method:** the future completes exceptionally; handle with exceptionally / whenComplete, or join().
- Implement AsyncConfigurer to plug in your own handler and alerting.
- Calling an @Async method from the same class runs it synchronously (proxy again).

**Say in interview:** I return CompletableFuture when the caller cares about the result, and configure an uncaught exception handler for void methods.

### Q23. Startup time went from 20 sec to 4 min

**Scenario:** How do you investigate? (Also: startup takes 45 seconds.)

> **In simple words:** Time each step of the startup and find the slow one.

- Compare what changed: dependencies, config, migrations.
- Read startup logs for long gaps in timestamps.
- Use BufferingApplicationStartup with the /actuator/startup endpoint to see slow beans.
- Take thread dumps while it is stuck: often a network or DB timeout, or work in @PostConstruct.
- Check Flyway / Liquibase scripts, wide @ComponentScan, JPA entity and repository scanning.
- --debug shows which auto-configurations were applied. Lazy initialization can help but delays errors to runtime.

**Say in interview:** I find where the time goes using startup metrics and thread dumps, then fix that specific step.

### Q24. Singleton bean stores request-specific data

**Scenario:** How do Spring beans behave under concurrency, and what can go wrong?

> **In simple words:** One shared notebook for all users: they overwrite each other.

- Beans are singletons by default: one instance used by all request threads.
- Singleton does **not** mean thread-safe.
- A field like currentUserId can be overwritten by another request, causing wrong data and a security leak.
- Local variables are safe because each thread has its own stack.
- **Fix:** keep beans stateless and pass data as parameters; use @RequestScope, or ThreadLocal with remove().

```java
private String currentUserId;          // wrong in a singleton

public void process(String userId) {   // right
    repository.load(userId);
}
```

**Say in interview:** I keep singleton beans stateless. Request data travels through method parameters or a request-scoped bean.

### Q25. Change settings or features without deployment

**Scenario:** How would you update properties or toggle a feature at runtime?

> **In simple words:** Keep the switch outside the application.

- **Spring Cloud Config + @RefreshScope:** change in Git, call POST /actuator/refresh; beans are rebuilt on next use.
- refresh affects one instance. Use Spring Cloud Bus to reach all, and secure the endpoint.
- **Feature flag tools:** Unleash, LaunchDarkly: instant toggles, gradual rollout.
- **DB or Redis + short TTL local cache:** simple; changes apply within the TTL.
- Always keep a safe default and audit who changed what.

**Say in interview:** For business toggles I use feature flags; for configuration I use a config server with refresh. Both need access control and a fallback value.

### Q26. How would you implement graceful shutdown?

**Scenario:** During a rolling update, requests must not be cut off.

> **In simple words:** Stop taking new customers, finish serving the current ones, then close.

- server.shutdown=graceful (default from Spring Boot 3.4).
- spring.lifecycle.timeout-per-shutdown-phase=30s
- Kubernetes sends SIGTERM while also removing the pod from endpoints. A short preStop sleep covers the gap.
- terminationGracePeriodSeconds must be longer than preStop + shutdown timeout, or Kubernetes sends SIGKILL.
- Also stop Kafka consumers, shut down executors, and close pools.

**Say in interview:** On SIGTERM the server stops new requests, completes in-flight ones within a timeout, and releases resources.

### Q27. API versioning in Spring Boot

**Scenario:** How would you version an API?

> **In simple words:** Let old customers keep the old menu while new ones get the new one.

- **URL path:** /api/v1/users. Simple, visible, most common.
- **Query parameter:** /api/users?version=2
- **Header:** X-API-Version: 2
- **Media type:** Accept: application/vnd.company.v2+json
- Spring Boot 4 (Spring Framework 7) also has built-in API versioning support.
- Prefer backward-compatible changes (add fields, do not rename) and give a deprecation timeline.

**Say in interview:** I usually choose path versioning for clarity, and create a new version only for breaking changes.

### Q28. API returns 500 for invalid input

**Scenario:** How would you fix it?

> **In simple words:** A customer's mistake should be reported as their mistake (400), not as a server crash.

- Validate with @Valid and annotations such as @NotNull, @Email, @Positive.
- Handle MethodArgumentNotValidException and HttpMessageNotReadableException in @RestControllerAdvice.
- Return 400 with clear field errors (ProblemDetail). Never expose stack traces.
- Keep a catch-all handler that logs and returns 500 for real server errors.

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
ProblemDetail invalid(MethodArgumentNotValidException ex) {
    var pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
    pd.setProperty("errors", ex.getFieldErrors().stream()
        .map(f -> f.getField() + ": " + f.getDefaultMessage()).toList());
    return pd;
}
```

**Say in interview:** I validate at the boundary and map client errors to 4xx through a global exception handler.

### Q29. Occasional 500 but nothing unusual in logs

**Scenario:** How would you trace it?

> **In simple words:** First find who actually produced the 500.

- Check load balancer / gateway logs: did the request even reach the app?
- Look for catch-all handlers that return 500 without log.error(..., e).
- Errors in servlet filters do not reach @ControllerAdvice.
- Add a correlation / trace ID and use distributed tracing.
- Check log level, async threads, and response serialization errors.

**Say in interview:** I locate the source of the 500, correlate by trace ID, and fix any place that swallows the exception.

### Q30. Monitor performance of 200 APIs

**Scenario:** How would you track each one?

> **In simple words:** Put a meter on every API and watch one dashboard.

- Actuator + Micrometer record http.server.requests automatically.
- Prometheus scrapes /actuator/prometheus; Grafana shows per URI.
- Track request rate, error rate, and p95 / p99 latency (enable histograms).
- Alert on SLO breaches; use APM tracing to drill into slow ones.
- Use URI templates (/users/{id}), not raw IDs, to avoid metric explosion.

**Say in interview:** I collect rate, errors and duration per endpoint with Micrometer and Prometheus, and alert on the ones that matter.


## Database and JPA

### Q31. LazyInitializationException in production, not in dev

**Scenario:** Why does lazy loading fail only in one environment?

> **In simple words:** You tried to open the fridge after the shop had closed.

- The Hibernate session closed before the lazy collection was accessed.
- spring.jpa.open-in-view is true by default and hides this. It may be disabled in production config.
- Profiles may differ in other ways: different code path, caching, or data.
- **Fix:** JOIN FETCH, @EntityGraph, or DTO projection inside the transaction. Do not just switch everything to EAGER.

**Say in interview:** The association is accessed outside the persistence context. I fetch exactly what is needed inside the transaction and map to a DTO.

### Q32. JPA query: fine with 100 rows, 45 sec with 1M rows

**Scenario:** What is wrong?

> **In simple words:** Either too many trips to the database, or searching every row.

- **N+1:** 1 query for parents, then more queries for associations. Turn on SQL logging to see it.
- **Missing index:** run EXPLAIN and look for full table scans.
- **Loading too much:** use pagination and DTO projections.
- JOIN FETCH or @EntityGraph fixes N+1; @BatchSize also helps.
- Avoid JOIN FETCH of a collection with Pageable (Hibernate paginates in memory). Fetch IDs first, then details.

**Say in interview:** I check the generated SQL and the execution plan, then fix N+1, indexes and the amount of data fetched.

### Q33. How do you optimise a slow SQL query?

**Scenario:** A query is slow in production.

> **In simple words:** Ask the database how it plans to run the query, then give it a shortcut.

- Find it with the slow query log or APM.
- EXPLAIN / EXPLAIN ANALYZE: check type, key, rows.
- Add a composite index matching WHERE, JOIN, ORDER BY (leftmost prefix rule).
- Avoid SELECT *, functions on indexed columns, and leading % in LIKE.
- Use keyset pagination instead of large OFFSET.
- Indexes cost write speed and storage, so add only what is used.

**Say in interview:** I measure, read the execution plan, fix index or query shape, and verify with production-like data.


## Microservices and System Design

### Q34. Payment API gets the same request twice

**Scenario:** A network retry sends the payment again. How do you stop double charging? (Idempotent API)

> **In simple words:** Give each payment a ticket number. The same ticket is served only once.

- Client sends an Idempotency-Key header, the same key on every retry.
- Server claims the key atomically: unique constraint in DB, or Redis SET key value NX EX ttl.
- IN_PROGRESS: return 409. COMPLETED: return the saved response.
- Same key with a different body: reject (422).
- A unique constraint in the database is the final safety net.
- Also pass an idempotency key to the payment gateway. On timeout, check status before retrying.

```text
Client -> POST /payments  (Idempotency-Key: abc)
  new key?      -> mark IN_PROGRESS -> pay -> save response
  in progress?  -> 409
  completed?    -> return saved response
```

**Say in interview:** I store the key with status and response, claim it atomically, and replay the stored response for duplicates.

### Q35. Service B is down and A keeps retrying

**Scenario:** B never recovers. Which pattern helps? How do you handle service failures?

> **In simple words:** A fuse: stop calling for a while so B can breathe.

- **Circuit breaker (Resilience4j):** CLOSED, then OPEN after failures, then HALF-OPEN to test.
- **Timeouts** on every remote call.
- **Retries:** limited, exponential backoff with jitter, only for safe or idempotent calls.
- **Bulkhead:** separate pools so one slow dependency does not use all threads.
- **Fallback:** cached or default response, or queue for later.
- Hystrix is in maintenance mode; prefer Resilience4j.

**Say in interview:** Timeouts, limited retries with backoff, a circuit breaker and bulkheads together stop one failure from cascading.

### Q36. Redis works but database load is still 100%

**Scenario:** What could be wrong?

> **In simple words:** Having a cache is not the same as using it well.

- Check the hit ratio and which queries actually load the DB.
- **Stampede:** a hot key expires and thousands hit the DB. Use a lock / single-flight, add TTL jitter.
- **Penetration:** requests for keys that do not exist. Cache nulls briefly, use a Bloom filter.
- **Avalanche:** many keys expire together.
- TTL too short, poor key design, or some code paths bypass the cache.
- The load may be from writes or one heavy query that a cache cannot solve.

**Say in interview:** I measure hit ratio and top queries first, then fix stampede, penetration, TTL or the query itself.

### Q37. Rate limiting without Redis

**Scenario:** How would you design it?

> **In simple words:** Give each user a bucket of tokens that refills slowly.

- Token bucket per user or IP using Bucket4j; keep buckets in Caffeine with expiry.
- Guava RateLimiter or Resilience4j RateLimiter for limiting a single service or outbound calls.
- Return HTTP 429 with Retry-After.
- Limitation: it is per instance. With 10 pods, 100/min can become about 1,000/min.
- For a global limit, apply it at the API gateway.

**Say in interview:** In one instance I use a token bucket. With many instances I prefer gateway limiting or divide the quota, accepting approximation.

### Q38. Deadlock in a microservice

**Scenario:** How can it happen and how would you identify it?

> **In simple words:** Two people each hold one key and wait for the other's key.

- **Threads:** A holds lock 1 and wants 2; B holds 2 and wants 1. jstack shows 'Found one Java-level deadlock'.
- **Database:** two transactions update the same rows in opposite order. In MySQL check SHOW ENGINE INNODB STATUS and retry the victim.
- **Distributed:** A waits for B while B calls A, and both thread pools fill up. Traces show A to B to A, then timeouts.
- **Prevent:** consistent lock order, tryLock with timeout, short transactions, no circular synchronous calls.

**Say in interview:** I check thread dumps for Java locks, InnoDB status for database locks, and traces for circular service calls.

### Q39. Secure internal microservice APIs

**Scenario:** Traffic is inside a private network. Is that enough?

> **In simple words:** No. Check ID at every door, not just at the gate.

- mTLS between services (service mesh such as Istio or Linkerd).
- OAuth2 client credentials or token exchange; each service validates the JWT signature, expiry, audience and scopes.
- Secrets in Vault or AWS Secrets Manager, rotated regularly.
- Kubernetes NetworkPolicies and least privilege.

**Say in interview:** I follow zero trust: authenticate the caller with mTLS, authorise with scoped tokens, and restrict network paths.

### Q40. Implement distributed tracing

**Scenario:** How do you follow one request across services?

> **In simple words:** Put the same tracking number on the parcel at every stop.

- A trace ID identifies the request; each step is a span.
- W3C traceparent header carries context over HTTP and messages.
- Spring Boot 3: Micrometer Tracing with the OpenTelemetry bridge (Sleuth does not support Boot 3).
- Export to an OpenTelemetry Collector, then Jaeger, Zipkin or Datadog.
- Put traceId in logs and choose a sampling rate. Use auto-configured client builders so headers propagate.

**Say in interview:** I use Micrometer Tracing with OpenTelemetry, propagate W3C context, and link logs to traces.

### Q41. Leaderboard for millions of sports users

**Scenario:** Design an in-memory leaderboard with fast updates and ranks.

> **In simple words:** A sorted list that can also say 'you are number 5,000' quickly.

- **Redis Sorted Set:** ZADD to update, ZREVRANGE (or ZRANGE ... REV) for top N, ZREVRANK for rank. O(log N) updates and rank.
- **Pure Java:** ConcurrentHashMap (user to score) plus ConcurrentSkipListSet gives fast updates and top N.
- Careful: ConcurrentSkipListSet cannot find a rank quickly (it must count). For exact rank use an order-statistic tree, or a Fenwick tree over score ranges.
- Break ties consistently (score, then time, then userId).
- Persist scores in a database so the board can be rebuilt.

**Say in interview:** I would use Redis sorted sets. If it must be in-process, I need a structure that supports rank queries, not only ordering.

### Q42. Design Order and Payment services (Saga)

**Scenario:** Order and payment have separate databases. How do you keep them consistent?

> **In simple words:** No single big transaction. Do small steps, and undo them if a later step fails.

- Order created as PENDING, then payment requested, then CONFIRMED or CANCELLED.
- **Saga:** local transactions with compensating actions (refund, cancel).
- **Orchestration:** a coordinator directs steps. **Choreography:** services react to events.
- Outbox pattern: save data and event in one DB transaction, publish to Kafka afterwards.
- Consumers must be idempotent; use retries and a dead-letter topic.
- Synchronous REST for immediate answers; Kafka for decoupled work.

**Say in interview:** I use a saga with an outbox and idempotent consumers. Consistency is eventual, so order status must be visible to the user.

### Q43. Traffic suddenly increases 10x

**Scenario:** What changes would you make?

> **In simple words:** Protect first, then add capacity, then reduce work.

- **Protect:** rate limiting, timeouts, circuit breakers, switch off non-critical features.
- **Scale:** HPA for pods, node autoscaling for capacity. Pre-scale if the spike is expected.
- **Offload:** CDN and Redis caching.
- **Database:** read replicas (watch lag). More pods means more connections, so budget pool sizes.
- **Async:** Kafka or SQS to absorb bursts.
- Watch p99, errors, consumer lag, and load test beforehand.

**Say in interview:** I find the bottleneck first. Adding pods does not help if the database is the limit.


## Deployment and Production Debugging

### Q44. How did you deploy your application?

**Scenario:** Explain your deployment process.

> **In simple words:** Code, test, package, ship, watch.

- Push / merge triggers Jenkins, GitHub Actions or GitLab CI.
- Unit tests and SonarQube, then a Docker image tagged with the commit SHA, pushed to ECR or Artifactory.
- Deploy to Kubernetes (EKS) with resource limits and probes; GitOps with Argo CD if used.
- Rolling update for zero downtime; canary for risky releases; rollback by previous version.
- **Important:** describe only the tools you really used. Interviewers ask follow-ups.

**Say in interview:** Our pipeline builds and tests, creates an image, deploys with a rolling update, and we monitor and roll back if needed.

### Q45. All pods keep restarting after deployment

**Scenario:** How do you debug CrashLoopBackOff?

> **In simple words:** Ask the pod why it died.

- kubectl describe pod NAME: events, last state, exit code.
- kubectl logs NAME --previous: logs of the crashed container.
- Exit 1: app error (config, bean, DB). Exit 137: killed with SIGKILL, often OOMKilled (check the reason).
- Failing liveness or startup probes restart pods. A failing readiness probe only stops traffic.
- Slow start: add a startupProbe. Do not put DB checks in liveness.
- Roll back with kubectl rollout undo while investigating.

```bash
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl rollout undo deployment/<name>
```

**Say in interview:** I check events and previous logs, identify crash vs OOM vs probe failure, roll back if needed, and fix the cause.

### Q46. 20 ms normally, 8 sec under load, no errors

**Scenario:** Where do you start? (Also: heap is healthy but users see slowness.)

> **In simple words:** Requests are probably standing in a queue somewhere.

- HikariCP: pending connections and acquire time.
- Tomcat: busy threads equal to max.
- Downstream latency and missing client timeouts.
- CPU throttling: container_cpu_cfs_throttled_seconds_total.
- GC pauses, lock contention (thread dumps), slow queries.
- Use traces to see where the 8 seconds is spent.

**Say in interview:** No errors plus high latency usually means queueing. I check the pools first, then traces for the slow span.

### Q47. 100 ms locally, 3 sec in production

**Scenario:** What are the possible causes? How do you optimise a slow API?

> **In simple words:** Production has more data, more distance and more users.

- Large data and missing indexes.
- N+1 queries that are invisible with 5 local rows.
- Network hops, cross-zone or cross-region calls, TLS setup.
- Contention for CPU, DB connections and locks.
- Different config: pool size, log level, resource limits.
- Fix by measuring with traces, then query tuning, caching, pagination, parallel independent calls, async for slow non-critical work.

**Say in interview:** I trace one slow request, split the time by component, and fix the biggest part first.

### Q48. Deployed Friday, slow by Monday

**Scenario:** Nobody touched code over the weekend. What happened?

> **In simple words:** A small problem piled up slowly until it hurt.

- Connection or memory leak introduced on Friday.
- Weekend batch job: locks, heavy load, lots of new data.
- Kafka consumer lag or a growing queue.
- Disk filling with logs; cache growing without limit.
- Expired certificate or credential, or a dependency change.
- Compare graphs from Friday onwards; roll back if the release is suspect.

**Say in interview:** Friday's release is the first suspect. I compare metric trends from deploy time and check pools, memory, disk, jobs and queues.

### Q49. The application crashes in production

**Scenario:** What steps would you take?

> **In simple words:** Restore service first, then find the root cause.

- Assess impact and tell the team.
- Mitigate: roll back, restart, scale, or disable the feature.
- Collect evidence before it is lost: logs, metrics, heap and thread dumps, recent changes.
- Find the root cause and reproduce it.
- Fix, test, deploy, and monitor.
- Blameless post-mortem: add alerts and tests.

**Say in interview:** Mitigate, preserve evidence, find the root cause, fix it, and prevent it from happening again.
