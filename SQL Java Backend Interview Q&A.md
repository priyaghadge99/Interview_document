# MySQL, InnoDB, Hibernate & Spring Boot: 25 Interview Questions and Answers

**Audience:** Java backend engineers with 5+ years of experience  
**Focus:** Internals, trade-offs, SQL/Java examples, and production troubleshooting.

> Examples assume MySQL 8.x, InnoDB, Spring Boot with Spring Data JPA/Hibernate. Verify execution plans and framework-version behavior in your own environment.

## 1. How does an index work in MySQL?

An InnoDB B+ tree index organizes keys in sorted pages. Internal pages guide traversal; leaf pages contain records (clustered index) or indexed keys plus primary-key values (secondary index). A lookup navigates from root to leaf, usually touching far fewer pages than a full scan. Range predicates can scan adjacent leaf entries efficiently.

```sql
CREATE INDEX idx_users_email ON users(email);
EXPLAIN ANALYZE SELECT id FROM users WHERE email = 'a@example.com';
```

**Trade-off:** Faster selective reads and some sorting/join operations, but more disk, buffer-pool pressure, and index maintenance for writes. Indexes are not always selected when scans are cheaper.

**Follow-up:** Why not index every column? Each extra index adds write amplification and storage, and rarely used indexes may not repay that cost.

## 2. Clustered vs secondary index?

InnoDB stores full row data in clustered-index leaf pages. Normally the primary key defines this order. Secondary-index leaf entries store the indexed columns and the clustered key, enabling a second lookup for missing columns. A covering secondary index can avoid that second lookup.

```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  email VARCHAR(255) NOT NULL,
  name VARCHAR(100),
  INDEX idx_email(email)
) ENGINE=InnoDB;
```

If there is no primary key, InnoDB uses the first suitable UNIQUE NOT NULL index, otherwise a hidden row ID. **Design tip:** A narrow, stable primary key keeps secondary indexes smaller; updating a primary key can be expensive.

## 3. How does a composite index on (a, b, c) work?

Keys are lexicographically ordered by `a`, then `b`, then `c`. Predicates on `a`, `(a,b)`, and `(a,b,c)` commonly benefit. A predicate on `b` alone normally cannot efficiently seek into this index, although optimizations such as skip scan can sometimes help. After a range on `a`, later columns may be usable for filtering but not for narrowing the same contiguous range as effectively.

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders(customer_id, status, created_at);
SELECT id FROM orders
WHERE customer_id = 10 AND status = 'PAID'
ORDER BY created_at DESC LIMIT 20;
```

**Design rule:** Choose order based on actual equality/range predicates and sorting, not only individual-column selectivity. Validate with `EXPLAIN ANALYZE`.

## 4. When might MySQL not use an index?

- The optimizer estimates that a scan is cheaper (large result set, low selectivity, small table).
- A normal index cannot support the predicate efficiently, e.g. `LIKE '%abc'`.
- A function/expression on the indexed column prevents a normal range seek unless an appropriate functional index exists.
- Implicit conversions, incompatible collations, or expressions can inhibit efficient access.
- Stale statistics or unsuitable composite-index order can cause poor plans.

```sql
-- Usually less index-friendly on a plain created_at index:
WHERE DATE(created_at) = '2026-01-01'
-- Sargable range:
WHERE created_at >= '2026-01-01' AND created_at < '2026-01-02'
```

**Nuance:** An index can still be scanned or used for covering even when it cannot perform an efficient seek.

## 5. How do you fix a slow query?

1. Reproduce with realistic parameters and data volumes; capture latency, frequency, and rows returned.
2. Inspect the query and `EXPLAIN ANALYZE` for actual rows, loops, scans, joins, sort/temp work, and misestimates.
3. Check existing indexes and cardinality; add or reorder a composite index if justified.
4. Make predicates sargable; return only needed columns; avoid unnecessary joins and N+1 fetching.
5. Consider pagination, batching, query rewrites, or pre-aggregation.
6. Re-measure p95/p99 latency and write overhead; inspect locking, I/O, CPU, and connection-pool waits.

```sql
EXPLAIN ANALYZE
SELECT id, created_at FROM orders
WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 20;
CREATE INDEX idx_orders_customer_created ON orders(customer_id, created_at);
```

**Interview example:** An index on `(customer_id, created_at)` can serve the filter and ordering, avoiding an expensive scan/sort for many workloads. Never assume improvement without measurement.

## 6. Why is large OFFSET slow? What is keyset pagination?

`LIMIT 20 OFFSET 100000` still requires finding and discarding many earlier ordered rows; deep pages get expensive. Keyset pagination uses the last seen sort key as a cursor.

```sql
-- Stable order with a tie-breaker:
SELECT id, created_at FROM orders
WHERE created_at < :lastCreated
   OR (created_at = :lastCreated AND id < :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
CREATE INDEX idx_orders_created_id ON orders(created_at, id);
```

**Trade-off:** Keyset is fast for next/previous navigation but not arbitrary page-number jumps. Include a unique tie-breaker and handle concurrent inserts/deletes; it does not guarantee a frozen snapshot across requests.

## 7. Explain ACID, isolation levels, and MVCC.

- **Atomicity:** All changes in a transaction commit or roll back together.
- **Consistency:** Transactions must preserve constraints and application invariants.
- **Isolation:** Controls visibility and interference between concurrent transactions.
- **Durability:** Committed data survives failures, subject to durability configuration.

| Isolation | Dirty reads | Non-repeatable reads | Phantom behavior |
|---|---|---|---|
| READ UNCOMMITTED | Allowed | Allowed | Allowed |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented for consistent reads | InnoDB snapshot reads generally see a stable snapshot; locking/current reads differ |
| SERIALIZABLE | Prevented | Prevented | Strongest isolation, more blocking |

InnoDB defaults to **REPEATABLE READ**. Its MVCC uses transaction identifiers, undo records, and read views to reconstruct visible versions. Under REPEATABLE READ, a transaction's consistent reads generally share a snapshot established by its first consistent read; locking reads (`FOR UPDATE`) see current data and acquire locks.

**Follow-up:** Isolation alone does not eliminate every business race. Enforce invariants with constraints, atomic SQL, or locking.

## 8. Optimistic vs pessimistic locking?

**Optimistic:** Read and later update with a version check; if version changed, fail and retry or surface a conflict.

```java
@Entity
class Product {
    @Id Long id;
    int stock;
    @Version long version;
}
```

**Pessimistic:** Lock selected rows for the duration of the transaction.

```sql
START TRANSACTION;
SELECT stock FROM product WHERE id = 5 FOR UPDATE;
UPDATE product SET stock = stock - 1 WHERE id = 5 AND stock > 0;
COMMIT;
```

**When:** Optimistic suits low contention and shorter transactions; pessimistic suits conflicts that are frequent or expensive to resolve, but increases blocking/deadlock risk. Both require a transaction and correct error handling.

**Overselling example:** Prefer a single atomic conditional update when possible:

```sql
UPDATE product SET stock = stock - 1
WHERE id = 5 AND stock > 0;
-- Success iff affected rows = 1.
```

## 9. What causes deadlocks? How do you handle them?

Deadlock: T1 holds row A and waits for B, while T2 holds B and waits for A. InnoDB detects many deadlocks and rolls back a victim transaction.

**Prevention:** Access rows in consistent order, use targeted indexes, keep transactions short, and avoid user/network calls while holding locks. **Recovery:** Retry the **entire transaction** with bounded exponential backoff and jitter, and ensure operations are safe to retry (idempotency where appropriate).

**Diagnostics:** Inspect deadlock reports (`SHOW ENGINE INNODB STATUS`) and database observability; record SQL, lock order, and transaction boundaries. Not every lock wait is a deadlock; timeouts need separate investigation.

## 10. What is the N+1 problem in Hibernate?

Loading N parents in one query then lazily loading one association per parent can execute N+1 queries.

```java
@Query("select distinct d from Department d left join fetch d.employees")
List<Department> findWithEmployees();

@EntityGraph(attributePaths = "employees")
List<Department> findAll();
```

**Alternatives:** Batch fetching (`@BatchSize` or Hibernate default batch fetch size), DTO projections, and explicit multi-query loading. **Pitfall:** Collection fetch joins can multiply result rows and interact badly with pagination; for pages, fetch parent IDs first and then load associations for those IDs. Use SQL logging/metrics to prove query counts.

---

# Advanced Interview Questions (11–25)

## 11. How does MVCC work internally in InnoDB?

Each row version carries transaction-related metadata; older versions can be reconstructed from undo logs. A **read view** determines which transaction versions a consistent read can see. This enables readers to see a consistent snapshot while writers modify newer versions. Purge eventually removes undo history no longer needed by active snapshots.

**Scenario:** A long-running transaction holds an old snapshot and can delay purge, growing undo history. Monitor long transactions and avoid holding read transactions open unnecessarily. **Nuance:** Plain `SELECT` consistent reads and `SELECT ... FOR UPDATE` current reads have different visibility/locking behavior.

## 12. What is a covering index?

An index is **covering for a specific query** when it contains every column that query needs, allowing the engine to avoid fetching the full clustered row.

```sql
CREATE INDEX idx_orders_customer_status ON orders(customer_id, status);
SELECT status FROM orders WHERE customer_id = 42;
```

The secondary index can cover this query (InnoDB also includes the primary key in secondary entries). Look for `Using index` in traditional EXPLAIN, but distinguish it from `Using index condition` (index condition pushdown). **Trade-off:** Wider covering indexes cost more storage and write I/O.

## 13. Index scan vs index seek?

A **seek** (conceptual term) navigates to a narrow key range using selective predicates; a **scan** walks many index entries. MySQL EXPLAIN access types are more precise: `const`, `eq_ref`, `ref`, and `range` often represent targeted access; `index` represents a full index scan; `ALL` a full table scan.

```sql
EXPLAIN SELECT * FROM users WHERE id = 7;       -- likely const
EXPLAIN SELECT email FROM users ORDER BY email; -- may scan index
```

A scan is not automatically bad: scanning a small covering index may be optimal. Compare actual rows examined, total time, and I/O rather than relying on one label.

## 14. How do you identify and resolve connection-pool exhaustion?

**Symptoms:** HikariCP connection acquisition timeouts, rising pending threads, high request latency, or all pool connections active.

**Diagnosis:** Inspect Hikari active/idle/pending metrics, database session count, long-running transactions, slow SQL, lock waits, and whether code holds connections during HTTP calls. Distinguish a real leak from legitimate saturation.

**Fix:** Close JDBC resources with try-with-resources, shorten transaction scope, optimize slow SQL, cap concurrency, and size pool against database capacity. Enable leak detection temporarily for investigation; its warnings can also indicate slow legitimate usage.

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.leak-detection-threshold=60000
```

Pool size 20 is illustrative, **not** a universal recommendation.

## 15. How does `@Transactional` work internally in Spring Boot?

Typically a Spring AOP proxy intercepts a call to a transactional method, asks a transaction manager to begin or join a transaction, binds a connection/session to the current thread, then commits on success or rolls back based on rollback rules. Default propagation is `REQUIRED`; by default, unchecked exceptions and `Error` trigger rollback, checked exceptions do not unless configured.

```java
@Service
class TransferService {
  @Transactional
  public void transfer(long from, long to, BigDecimal amount) {
    // debit, credit, validate; throw on failure
  }
}
```

**Pitfalls:** Self-invocation bypasses proxy advice; transaction context is generally thread-bound and does not automatically propagate to `@Async` threads. Keep remote calls outside long database transactions where practical.

## 16. What if a `@Transactional` method calls another method in the same class?

With standard proxy-based Spring AOP, `this.innerMethod()` does **not** pass through the proxy, so transaction annotations on `innerMethod` are not newly applied. If the outer method already started a transaction, the inner code still runs inside it, but its own propagation/isolation settings are not independently enforced.

```java
@Service
class BillingService {
  public void outer() { inner(); } // bypasses inner's transactional proxy
  @Transactional(propagation = Propagation.REQUIRES_NEW)
  public void inner() { /* work */ }
}
```

**Fix:** Move `inner()` to another injected Spring bean, invoke through an appropriately configured proxy, or use `TransactionTemplate`. AspectJ weaving is another option. Also watch for non-public methods and proxy limitations.

## 17. How do you handle concurrent updates to the same record?

Choose based on invariant and contention:

1. **Atomic SQL:** `UPDATE inventory SET qty=qty-1 WHERE id=? AND qty>0`, check affected rows.
2. **Optimistic versioning:** `@Version`; catch conflicts and retry/reload when appropriate.
3. **Pessimistic lock:** `SELECT ... FOR UPDATE` in a short transaction.
4. **Unique constraints:** Prevent duplicates regardless of application race conditions.

**Scenario:** Two users edit a profile. Version checking prevents silent lost updates; return a conflict or offer a merge. **Scenario:** Two users reserve the last item. Conditional update prevents negative inventory without a read-then-write race.

## 18. `save()`, `saveAndFlush()`, and `flush()` in Spring Data JPA?

- `save(entity)`: Persists or merges via the repository; SQL may be deferred until flush, depending on ID generation and context.
- `flush()`: Synchronizes pending persistence-context changes to the database **within the transaction**; it does not commit.
- `saveAndFlush(entity)`: Calls save and then flush, forcing synchronization earlier.

```java
@Transactional
public void create(Order order) {
    repository.save(order);
    repository.flush(); // DB constraints may surface here, not a commit
}
```

**Trade-off:** Excessive flushing reduces batching efficiency. `flush()` does not make uncommitted data generally visible to other transactions. Entity lifecycle, cascade rules, and ID strategy affect when statements execute.

## 19. How do you optimize a query joining five large tables?

Start with the **actual** plan and business requirement. Verify join keys, predicate selectivity, cardinality estimates, and which join produces explosive intermediate rows. Add indexes on frequently filtered/joined keys (often composite), push selective filters early where semantically safe, avoid `SELECT *`, and aggregate only where needed.

```sql
EXPLAIN ANALYZE
SELECT o.id, c.name
FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'PAID' AND o.created_at >= '2026-01-01'
ORDER BY o.created_at DESC LIMIT 50;
```

Check `EXPLAIN` for temporary tables, sorting, full scans, and large actual-vs-estimated row gaps. Consider splitting complex workloads, pre-aggregation, or materialized reporting tables if necessary. **Caution:** Adding an index to every join column blindly can increase write cost without fixing poor join order or low selectivity.

## 20. How do you handle transactions across multiple microservices?

A single local `@Transactional` does **not** atomically cover separate services/databases. Common pattern: **Saga** with local transactions and compensating actions, plus an **outbox** to reliably publish events after database changes.

**Order example:** Create `PENDING` order and outbox event in one local transaction → reserve inventory → authorize payment → mark `CONFIRMED`; on failure, compensate reservations/payment as applicable.

**Reliability requirements:** Idempotency keys, deduplication, retries, dead-letter handling, correlation IDs, observability, and explicit handling of eventual consistency. Two-phase commit exists but adds coupling and availability/operational trade-offs; it is uncommon for independently deployed microservices.

## 21. Partitioning vs sharding?

**Partitioning:** Divide one logical table into partitions (e.g., by date) managed within a database instance/system. It can help partition pruning and retention operations when queries match the partition key, but does not automatically increase the instance's CPU/RAM capacity.

**Sharding:** Split data across multiple database instances/nodes by a shard key (e.g., customer ID), distributing storage and load. It adds routing, resharding, cross-shard joins/transactions, and operational complexity.

**Design:** Choose a key aligned with access patterns, avoid hot shards, plan for tenant growth, and understand uniqueness/foreign-key limitations. Partitioning is not a substitute for indexing.

## 22. How do you design indexes for 100 million rows?

Design from the **top query workload**, not table size alone. Capture high-frequency and high-cost queries; map filters, joins, sort order, projection, and write rate. Prefer a small set of purposeful composite indexes, with equality keys and range/order considerations. Evaluate selectivity, covering benefits, primary-key width, and storage/write overhead.

```sql
CREATE INDEX idx_events_tenant_time_id
ON events(tenant_id, created_at, id);
SELECT id, created_at FROM events
WHERE tenant_id = 42 AND created_at < :cursor
ORDER BY created_at DESC, id DESC LIMIT 100;
```

**Production rollout:** Test on representative data, monitor index build resource use/locking, use supported online DDL approaches, verify plans and p95/p99 latency, and remove truly redundant indexes cautiously. Consider partitioning for lifecycle management, not as the first response to a slow query.

## 23. What causes database connection leaks?

Typical causes: not closing JDBC `Connection`/`ResultSet`/`Statement`, early-return/exception paths, unmanaged manual connections, or transactions held open across slow operations. Pool exhaustion may also come from **slow queries or high concurrency**, not leaks.

```java
try (Connection c = dataSource.getConnection();
     PreparedStatement ps = c.prepareStatement("SELECT id FROM users WHERE id=?")) {
  ps.setLong(1, userId);
  try (ResultSet rs = ps.executeQuery()) {
    if (rs.next()) return rs.getLong(1);
  }
}
```

Use Hikari metrics and leak detection, thread dumps, and database process lists. In JPA, prefer managed transactions and avoid manually retaining connections. A leak-detection warning is a clue, not proof.

## 24. How do you prevent duplicate payments or orders?

Use an **idempotency key** per logical client request, enforce uniqueness in the database, and make state transitions conditional. Do not rely on a read-before-insert check alone because concurrent requests can race.

```sql
CREATE TABLE payment_requests (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  idempotency_key VARCHAR(100) NOT NULL UNIQUE,
  status VARCHAR(20) NOT NULL,
  provider_reference VARCHAR(100)
);
```

**Flow:** Insert/reserve key atomically → process payment with provider idempotency support → store final result → return the same result for retries. Handle crash windows and ambiguous provider outcomes through reconciliation; a unique key alone does not guarantee exactly-once external charging. For event consumers, use inbox/deduplication and idempotent handlers.

## 25. How do you troubleshoot high database CPU in production?

1. Confirm CPU saturation and timeframe; correlate with deployments, traffic spikes, and batch jobs.
2. Identify top statements by cumulative CPU/latency or execution time, rows examined, call count, and plan changes using database monitoring/Performance Schema.
3. Inspect `EXPLAIN ANALYZE`, scans, sorts, temp tables, expensive functions, and missing/poor indexes.
4. Check connection count, concurrency, lock waits, buffer-pool hit rate, disk I/O, and replication activity; CPU may be a symptom of increased work.
5. Mitigate safely: rate-limit costly requests, stop runaway jobs, roll back regressions, or add a tested index/query fix.
6. Re-measure p95/p99 latency, throughput, CPU, and errors after changes.

**Interview scenario:** CPU spikes after adding a filter to a reporting API. Check whether the new predicate makes an index unusable or changes join cardinality; compare execution plans before and after. Do not simply scale hardware without identifying the cause.

---

## Rapid-fire distinctions

- **Index used ≠ query fast:** Low selectivity, many lookups, or bad join order can still be expensive.
- **Flush ≠ commit:** Flush sends SQL; commit finalizes transaction durability/visibility.
- **Optimistic lock ≠ database lock held while reading:** Version check detects stale writes.
- **REPEATABLE READ ≠ all concurrent anomalies impossible:** Current reads and application invariants need care.
- **Retry ≠ blindly repeat side effects:** Retry whole database transactions safely; use idempotency for external calls.
- **`@Transactional` ≠ distributed transaction:** It normally governs one local transactional resource.

## Practice scenarios

1. **Flash sale:** Design stock decrement with atomic conditional update, unique order key, and retry behavior.
2. **Slow orders endpoint:** Compare `OFFSET` with `(created_at,id)` keyset cursor and verify index coverage.
3. **Hibernate endpoint makes 301 queries:** Capture SQL, locate lazy association loading, choose DTO/batch/fetch strategy, and test pagination.
4. **Deadlock in fund transfers:** Sort account IDs before locking, shorten transaction, and retry entire transaction.
5. **Payment callback delivered twice:** Unique provider event ID, idempotent state transition, and reconciliation.

## Suggested official references

- [MySQL 8.4 Reference Manual: InnoDB Index Types](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [MySQL 8.4 Reference Manual: EXPLAIN](https://dev.mysql.com/doc/refman/8.4/en/explain.html)
- [MySQL 8.4 Reference Manual: InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [Spring Framework: Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html)
- [Spring Data JPA: JpaRepository API](https://docs.spring.io/spring-data/jpa/reference/api/java/org/springframework/data/jpa/repository/JpaRepository.html)
- [Hibernate ORM User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)

**Preparation tip:** For each topic, rehearse a 60-second definition, a concrete SQL/Java example, one trade-off, and a production debugging story.
