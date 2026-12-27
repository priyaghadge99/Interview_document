# Java Backend Interview Notes

## Contents

- [Core Java](#core-java)
- [SQL](#sql)
- [Spring Boot](#spring-boot)
- [Microservices](#microservices)
- [System Design](#system-design)

## Core Java

### 1. OOPs: the four pillars

OOP (Object-Oriented Programming) organizes code around objects, each of which holds state (fields) and behaviour (methods). Java has four pillars.

- **Encapsulation**: hide the fields (private) and expose behaviour through methods. The class controls how its own state changes.
- **Inheritance**: a child class reuses and extends a parent class with `extends`. Java allows single inheritance of classes and multiple inheritance of interfaces.
- **Polymorphism**: one reference, many forms. Compile-time polymorphism is method overloading; runtime polymorphism is method overriding, resolved by dynamic method dispatch.
- **Abstraction**: show what an object does, hide how. Achieved with abstract classes and interfaces.

```java
class Account {
    private double balance;              // encapsulation
    public void deposit(double amt) {
        if (amt <= 0) throw new IllegalArgumentException("Invalid amount");
        balance += amt;
    }
    public double getBalance() { return balance; }
}
Animal a = new Dog();   // runtime polymorphism
a.sound();              // calls Dog.sound()
```

#### Overloading vs overriding

| Point | Overloading | Overriding |
|---|---|---|
| Where | Same class | Parent and child class |
| Signature | Different parameters | Same signature |
| Resolved at | Compile time | Runtime |
| Return type | Can differ | Same or covariant (subtype) |
| static / private methods | Can be overloaded | Cannot be overridden (static ones are hidden) |

> Interview tip: You cannot override a method to throw a broader checked exception, or to reduce its access (public cannot become protected).

### 2. Abstract class vs interface

| Point | Abstract class | Interface |
|---|---|---|
| Methods | Abstract and concrete | Abstract; default, static and private (Java 8/9+) |
| Variables | Any type of field | Only public static final constants |
| Constructor | Yes | No |
| Inheritance | A class extends only one | A class implements many |
| Use when | Classes share state and common code (IS-A) | You define a capability or contract (CAN-DO) |

```java
interface Payment {
    void pay(double amount);
    default void printReceipt() { System.out.println("Receipt printed"); }
}
abstract class Vehicle {
    protected String number;
    Vehicle(String number) { this.number = number; }
    abstract int wheels();
}
```

> Interview tip: If two interfaces have the same default method, the implementing class must override it and can call `A.super.method()` to pick one. This is how Java solves the diamond problem.

### 3. String: immutability, String pool, equals and hashCode

- A **String is immutable**: once created, its value can never change. Methods like `concat()` or `toUpperCase()` return a new String.
- Why immutable: the String pool can safely share objects, Strings are thread-safe, hashCode can be cached (great for HashMap keys), and security-sensitive values (URLs, file paths, class names) cannot be changed after checks.
- **String pool**: literals are stored in a special area of the heap. `String a = "java"` reuses the pooled object; `new String("java")` always creates a new heap object.

```java
String s1 = "java";
String s2 = "java";
String s3 = new String("java");
System.out.println(s1 == s2);        // true  (same pooled object)
System.out.println(s1 == s3);        // false (different objects)
System.out.println(s1.equals(s3));   // true  (same content)
System.out.println(s1 == s3.intern()); // true
```

#### String vs StringBuilder vs StringBuffer

| Class | Mutable | Thread-safe | Speed |
|---|---|---|---|
| String | No | Yes (immutable) | Slow for many changes |
| StringBuilder | Yes | No | Fastest |
| StringBuffer | Yes | Yes (synchronized) | Slower than StringBuilder |

#### equals() and hashCode() contract

- `==` compares references; `equals()` compares content (when overridden).
- If two objects are equal by `equals()`, they **must** return the same `hashCode()`.
- Equal hash codes do not mean the objects are equal (that is a collision).
- If you override `equals()` but not `hashCode()`, HashMap and HashSet break: two "equal" keys land in different buckets.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Employee e)) return false;
    return id == e.id && Objects.equals(name, e.name);
}
@Override
public int hashCode() { return Objects.hash(id, name); }
```

### 4. How to make an immutable class

- Declare the class `final` so it cannot be extended.
- Make all fields `private final`.
- No setters.
- Initialize every field in the constructor; make defensive copies of mutable inputs (List, Date).
- Getters return copies (or unmodifiable views) of mutable fields.

```java
public final class Employee {
    private final int id;
    private final List<String> skills;
    public Employee(int id, List<String> skills) {
        this.id = id;
        this.skills = List.copyOf(skills);   // defensive copy
    }
    public int getId() { return id; }
    public List<String> getSkills() { return skills; } // already unmodifiable
}
```

> Interview tip: Java 16+ `record` gives you an immutable data class in one line, but the defensive copy of mutable fields is still your job.

### 5. Exception handling

**Hierarchy**: `Throwable` has two children: `Error` (JVM problems such as OutOfMemoryError and StackOverflowError, which you should not catch) and `Exception`.

- **Checked exceptions** are checked at compile time and must be handled or declared with `throws`: IOException, SQLException, ClassNotFoundException.
- **Unchecked exceptions** extend RuntimeException and come from programming bugs: NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException, IllegalArgumentException.
- `throw` throws one exception object; `throws` declares exceptions in the method signature.
- `finally` always runs (except on `System.exit()` or a JVM crash). A return in finally overrides the try's return, so avoid it.

**try-with-resources** closes any `AutoCloseable` automatically, even on exceptions.

```java
try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
    return br.readLine();
} catch (IOException e) {
    log.error("Read failed", e);
    throw new FileProcessingException("Could not read file", e); // custom, keeps cause
}
```

#### Custom exception

```java
public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String msg) { super(msg); }
}
```

> Interview tip: Use checked exceptions when the caller can recover (file not found, retry), unchecked for programming errors. Spring's `@Transactional` rolls back only on unchecked exceptions by default.

### 6. Collections framework overview

| Interface | Key classes | Order | Duplicates | Null |
|---|---|---|---|---|
| List | ArrayList, LinkedList | Insertion order | Yes | Yes |
| Set | HashSet, LinkedHashSet, TreeSet | None / insertion / sorted | No | One null (not TreeSet) |
| Queue / Deque | PriorityQueue, ArrayDeque | Priority / FIFO-LIFO | Yes | No |
| Map | HashMap, LinkedHashMap, TreeMap | None / insertion / sorted | Unique keys | One null key (not TreeMap) |

#### ArrayList vs LinkedList

- ArrayList is backed by a dynamic array: O(1) access by index, slow inserts in the middle. It grows by 50% when full.
- LinkedList is a doubly linked list: O(n) access, O(1) insert/remove once you hold the node. In practice ArrayList is faster for almost everything.

#### Comparable vs Comparator

- `Comparable` gives one natural order inside the class (`compareTo`).
- `Comparator` gives many custom orders outside the class (`compare`).

```java
employees.sort(Comparator.comparing(Employee::getDept)
                         .thenComparing(Employee::getSalary, Comparator.reverseOrder()));
```

### 7. HashMap internals

HashMap stores key-value pairs in an array of **buckets** (default capacity 16).

- **put(key, value)**: compute `hash(key)` (hashCode with its high bits spread), find the bucket index with `(n -` `1) & hash`, then store a node there.
- **Collision**: when two keys land in the same bucket, nodes are chained as a linked list. If `equals()` finds the same key, the value is replaced.
- **Treeify (Java 8)**: when one bucket has more than 8 nodes and capacity is at least 64, the list becomes a red-black tree. Worst-case lookup improves from O(n) to O(log n).
- **Load factor 0.75**: when size exceeds capacity x 0.75 (12 for 16), the table doubles and entries are rehashed.
- **get(key)**: hash, go to the bucket, compare with `equals()`. Average O(1).
- Allows one null key (always stored in bucket 0) and many null values. Not thread-safe.

```java
Map<String, Integer> freq = new HashMap<>();
for (String w : words) freq.merge(w, 1, Integer::sum);
```

> Interview tip: Use immutable keys. If a key's fields change after insertion, its hashCode changes and you can never get it back.

### 8. HashMap vs ConcurrentHashMap, fail-fast vs fail-safe

| Point | HashMap | Hashtable | ConcurrentHashMap |
|---|---|---|---|
| Thread-safe | No | Yes (whole map locked) | Yes (fine-grained) |
| Null key/value | 1 null key, null values | Not allowed | Not allowed |
| Performance | Fast | Slow | Fast under concurrency |
| Iterator | Fail-fast | Fail-fast | Fail-safe (weakly consistent) |

- **ConcurrentHashMap (Java 8+)** uses CAS for empty buckets and `synchronized` on a single bucket's head node for updates. Reads take no lock. Java 7 used 16 segments instead.
- Use atomic methods: `putIfAbsent`, `computeIfAbsent`, `merge`.
- **Fail-fast iterators** (ArrayList, HashMap) throw `ConcurrentModificationException` if the collection is modified during iteration (they track `modCount`).
- **Fail-safe iterators** (ConcurrentHashMap, CopyOnWriteArrayList) work on a copy or a weakly consistent view and never throw it.

```java
// Wrong: ConcurrentModificationException
for (String s : list) if (s.isEmpty()) list.remove(s);
// Right
list.removeIf(String::isEmpty);
```

### 9. Java 8: lambdas and functional interfaces

- A **functional interface** has exactly one abstract method (annotate with `@FunctionalInterface`).
- A **lambda** is a short implementation of that method: `(params) -> body`.

| Interface | Method | Use |
|---|---|---|
| Predicate&lt;T&gt; | boolean test(T) | Filtering, conditions |
| Function&lt;T,R&gt; | R apply(T) | Transforming |
| Consumer&lt;T&gt; | void accept(T) | Doing something (printing, saving) |
| Supplier&lt;T&gt; | T get() | Creating or lazily providing values |
| BiFunction&lt;T,U,R&gt; | R apply(T,U) | Two inputs |
| UnaryOperator / BinaryOperator | apply | Same input and output type |

```java
Predicate<Employee> highPaid = e -> e.getSalary() > 100000;
Function<String, Integer> length = String::length;   // method reference
Supplier<List<String>> listMaker = ArrayList::new;
```

- **Method references**: static (`Math::max`), instance of a particular object (`System.out::println`), instance of an arbitrary object (`String::toUpperCase`), constructor (`ArrayList::new`).
- Lambdas can use only **effectively final** local variables.

### 10. Stream API

A stream processes a collection as a pipeline: **source, intermediate operations, terminal operation**.

- Intermediate operations are **lazy** and return a stream: `filter, map, flatMap, sorted, distinct,` `limit, skip, peek`.
- Terminal operations trigger execution: `collect, forEach, reduce, count, min, max, anyMatch,` `findFirst`.
- A stream can be used only once. Streams do not change the source.
- `map` gives one output per element; `flatMap` flattens a stream of collections into one stream.

```java
// Department-wise employee count
Map<String, Long> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept, Collectors.counting()));
// Highest paid employee in each department
Map<String, Optional<Employee>> top = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept,
             Collectors.maxBy(Comparator.comparing(Employee::getSalary))));
// Names of employees earning > 50k, sorted
List<String> names = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .map(Employee::getName)
    .sorted()
    .toList();
// Partition into two groups
Map<Boolean, List<Employee>> parts = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getAge() > 30));
```

**Parallel streams** split work across the common ForkJoinPool. Use them only for large, CPU-heavy, stateless work; never for I/O or shared mutable state.

### 11. Stream coding questions (most asked)

```java
// 1. Second highest salary
Optional<Integer> second = salaries.stream()
    .distinct().sorted(Comparator.reverseOrder()).skip(1).findFirst();
// 2. Find duplicate elements
Set<Integer> seen = new HashSet<>();
Set<Integer> dups = nums.stream().filter(n -> !seen.add(n)).collect(Collectors.toSet());
// 3. Character frequency in a string
Map<Character, Long> freq = "programming".chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()));
// 4. First non-repeated character
Character firstUnique = freq.entrySet().stream()
    .filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst().orElse(null);
// 5. Sum of even numbers
int sum = nums.stream().filter(n -> n % 2 == 0).mapToInt(Integer::intValue).sum();
// 6. Join names with commas
String csv = names.stream().collect(Collectors.joining(", "));
// 7. Average salary per department
Map<String, Double> avg = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept, Collectors.averagingDouble(Employee::getSalary)));
```

### 12. Optional

`Optional<T>` is a container that may or may not hold a value. It makes "no result" explicit and avoids NullPointerException.

```java
Optional<User> user = repo.findById(id);
String city = user.map(User::getAddress)
                  .map(Address::getCity)
                  .orElse("Unknown");
User u = repo.findById(id).orElseThrow(() -> new UserNotFoundException(id));
```

- `orElse(x)` always evaluates x; `orElseGet(() -> x)` evaluates only when empty.
- Use Optional as a **return type**, not for fields or method parameters. Never call `get()` without checking.

### 13. Multithreading basics: synchronized, volatile, deadlock

- **Thread lifecycle**: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.
- Create threads by extending `Thread`, implementing `Runnable` (no result) or `Callable` (returns a result and can throw checked exceptions). Prefer an ExecutorService.
- `start()` creates a new thread; calling `run()` directly just runs on the current thread.
- **synchronized** gives mutual exclusion and visibility. On an instance method it locks `this`; on a static method it locks the Class object.
- **volatile** guarantees visibility (every read sees the latest write) and stops reordering, but does **not** make `count++` atomic. Use `AtomicInteger` for counters.
- **wait() vs sleep()**: `wait()` releases the lock and must be called inside synchronized; `sleep()` keeps the lock.

```java
class Counter {
    private final AtomicInteger count = new AtomicInteger();
    public void increment() { count.incrementAndGet(); }   // atomic via CAS
}
```

**Deadlock** happens when two threads each hold a lock the other needs. All four conditions must hold: mutual exclusion, hold and wait, no preemption, circular wait.

- Prevent it by always acquiring locks in the same order, using `tryLock()` with a timeout, and keeping synchronized blocks small.
- Find it with a thread dump (`jstack <pid>`), which reports "Found one Java-level deadlock".

**ReentrantLock vs synchronized**: ReentrantLock adds tryLock with timeout, fairness, interruptible locking and multiple Conditions, but you must `unlock()` in a finally block.

### 14. ExecutorService and CompletableFuture

Creating a thread per task is expensive. A **thread pool** reuses a fixed set of threads.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> f = pool.submit(() -> compute());
Integer result = f.get();        // blocks
pool.shutdown();
```

**ThreadPoolExecutor parameters**: corePoolSize, maximumPoolSize, keepAliveTime, workQueue, threadFactory, rejection handler (AbortPolicy, CallerRunsPolicy, DiscardPolicy, DiscardOldestPolicy). Tasks go to core threads first, then the queue, then extra threads up to max, then rejection.

> Interview tip: In production, build ThreadPoolExecutor with a bounded queue. `Executors.newFixedThreadPool` uses an unbounded queue that can cause OutOfMemoryError.

**CompletableFuture** runs async tasks and chains them without blocking.

```java
CompletableFuture<User> userF = CompletableFuture.supplyAsync(() -> userService.get(id), pool);
CompletableFuture<List<Order>> ordersF = CompletableFuture.supplyAsync(() -> orderService.get(id), pool);
CompletableFuture<Profile> profile = userF
    .thenCombine(ordersF, Profile::new)          // combine two independent results
    .exceptionally(ex -> Profile.empty());       // fallback on error
CompletableFuture.allOf(userF, ordersF).join();  // wait for all
```

- `thenApply` transforms a result (like map); `thenCompose` chains another async call (like flatMap); `thenAccept` consumes it.
- Other tools: `CountDownLatch` (wait for N events), `CyclicBarrier` (threads wait for each other), `Semaphore` (limit concurrent access).
- **Virtual threads (Java 21)** are lightweight threads managed by the JVM, ideal for many blocking I/O tasks: `Executors.newVirtualThreadPerTaskExecutor()`.

### 15. JVM memory and garbage collection

**JVM architecture**: Class Loader subsystem, Runtime Data Areas, Execution Engine (interpreter, JIT compiler, garbage collector).

- **Class loaders**: Bootstrap (core classes), Platform, Application. They use the parent delegation model.

| Area | Shared? | Stores |
|---|---|---|
| Heap | All threads | Objects and arrays; the String pool |
| Stack | Per thread | Method frames, local variables, references |
| Metaspace (Java 8+) | All threads | Class metadata, static info (native memory, replaced PermGen) |
| PC register | Per thread | Current instruction address |
| Native method stack | Per thread | Native (C/C++) calls |

#### Heap generations

- **Young generation** (Eden, Survivor S0, S1): new objects are created in Eden. A **minor GC** moves live objects to a survivor space.
- **Old generation**: objects that survive several minor GCs are promoted here. A **major/full GC** cleans it and is slower.
- An object becomes eligible for GC when no live reference reaches it (GC roots: stack variables, static fields, active threads).

**Garbage collectors**: Serial (single thread), Parallel (throughput), **G1** (default since Java 9, region-based, predictable pauses), ZGC and Shenandoah (very low pause times for large heaps).

- `StackOverflowError`: deep or infinite recursion. `OutOfMemoryError: Java heap space`: heap full, often a memory leak.
- Common memory leaks: objects kept in static collections, unclosed resources, ThreadLocal not removed, listeners never deregistered.
- Useful flags: `-Xms` (initial heap), `-Xmx` (max heap), `-XX:+UseG1GC`, `-XX:+HeapDumpOnOutOfMemoryError`.

### 16. Singleton done right

Ensure only one instance exists and it is thread-safe.

```java
// Double-checked locking (volatile is required)
public class ConfigManager {
    private static volatile ConfigManager instance;
    private ConfigManager() {}
    public static ConfigManager getInstance() {
        if (instance == null) {
            synchronized (ConfigManager.class) {
                if (instance == null) instance = new ConfigManager();
            }
        }
        return instance;
    }
}
// Best: enum singleton (safe against reflection and serialization)
public enum AppConfig { INSTANCE; }
```

- Without `volatile`, another thread may see a partly constructed object because of instruction reordering.
- Bill Pugh (static inner holder class) is another lazy, thread-safe option.
- Reflection and serialization can break normal singletons; enum is immune. Handle serialization with `readResolve()`.

## SQL

### 1. Joins (including self join)

A join combines rows from two tables on a related column. Sample tables: `employee(id, name, salary,` `dept_id, manager_id)` and `department(id, name)`.

| Join | Returns |
|---|---|
| INNER JOIN | Only rows that match in both tables |
| LEFT JOIN | All rows from the left table + matches (NULL where none) |
| RIGHT JOIN | All rows from the right table + matches |
| FULL OUTER JOIN | All rows from both tables (not in MySQL; use UNION of LEFT and RIGHT) |
| CROSS JOIN | Every combination (Cartesian product) |
| SELF JOIN | A table joined with itself |

```sql
-- Employees with their department
SELECT e.name, d.name AS dept
FROM employee e
INNER JOIN department d ON e.dept_id = d.id;
-- Departments with no employees
SELECT d.name
FROM department d
LEFT JOIN employee e ON e.dept_id = d.id
WHERE e.id IS NULL;
-- Self join: employee and their manager
SELECT e.name AS employee, m.name AS manager
FROM employee e
LEFT JOIN employee m ON e.manager_id = m.id;
-- Employees earning more than their manager
SELECT e.name
FROM employee e
JOIN employee m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

> Interview tip: Putting a condition in `ON` vs `WHERE` changes a LEFT JOIN's result. A WHERE filter on the right table turns it into an inner join.

### 2. WHERE vs HAVING, GROUP BY

- `GROUP BY` groups rows with the same values so aggregate functions (COUNT, SUM, AVG, MIN, MAX) work per group.
- `WHERE` filters **rows before** grouping and cannot use aggregates.
- `HAVING` filters **groups after** aggregation.

**Logical order of execution**: FROM / JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT. This is why a SELECT alias cannot be used in WHERE.

```sql
-- Departments with more than 5 employees earning over 30k
SELECT dept_id, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM employee
WHERE salary > 30000          -- row filter
GROUP BY dept_id
HAVING COUNT(*) > 5           -- group filter
ORDER BY emp_count DESC;
```

- `COUNT(*)` counts all rows; `COUNT(column)` skips NULLs; `COUNT(DISTINCT column)` counts unique values.

### 3. Nth highest salary (3 ways)

```sql
-- 1. LIMIT / OFFSET (MySQL, PostgreSQL): 3rd highest
SELECT DISTINCT salary FROM employee
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
-- 2. Subquery: 2nd highest
SELECT MAX(salary) FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee);
-- 3. DENSE_RANK (works for any N, handles ties)
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employee
) t
WHERE rnk = 3;
-- Bonus: correlated subquery for Nth (N = 3)
SELECT DISTINCT salary FROM employee e1
WHERE 3 - 1 = (SELECT COUNT(DISTINCT salary) FROM employee e2 WHERE e2.salary > e1.salary);
```

> Interview tip: Always ask "what if salaries tie?". DENSE_RANK keeps ties on the same rank with no gaps, so it is the safest answer.

### 4. Window functions

A window function computes a value across related rows **without collapsing them** (unlike GROUP BY). Syntax: `function() OVER (PARTITION BY ... ORDER BY ...)`.

| Salary | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|
| 9000 | 1 | 1 | 1 |
| 8000 | 2 | 2 | 2 |
| 8000 | 3 | 2 | 2 |
| 7000 | 4 | 4 | 3 |

- `ROW_NUMBER` gives unique numbers; `RANK` skips numbers after ties; `DENSE_RANK` does not skip.
- `LAG` / `LEAD` read the previous / next row. `SUM() OVER` gives running totals.

```sql
-- Top 3 earners in each department
SELECT * FROM (
    SELECT name, dept_id, salary,
           DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
    FROM employee
) t WHERE rnk <= 3;
-- Month-over-month sales change
SELECT month, revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS change
FROM monthly_sales;
-- Running total
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

### 5. Indexing

An index is a separate data structure (usually a **B+ Tree**) that lets the database find rows without scanning the whole table. Lookup goes from O(n) to about O(log n).

- **Clustered index**: decides the physical order of rows on disk. Only one per table (in MySQL InnoDB, the primary key).
- **Non-clustered (secondary) index**: a separate structure holding the key plus a pointer (or the primary key) to the row. Many per table.
- **Composite index** on (a, b, c) follows the **leftmost prefix rule**: it helps queries on a, (a, b), (a, b, c), but not on b alone.
- **Covering index**: contains every column the query needs, so the table itself is never read.

```sql
CREATE INDEX idx_emp_dept_salary ON employee(dept_id, salary);
-- Uses the index
SELECT name FROM employee WHERE dept_id = 10 AND salary > 50000;
```

**When an index is not used**: a function on the column (`WHERE YEAR(created_at) = 2026`), a leading wildcard (`LIKE '%abc'`), type conversion, OR across different columns, very low selectivity (e.g. a gender column).

**Cost**: indexes take space and slow down INSERT, UPDATE and DELETE because each index must be updated too. Index columns used in WHERE, JOIN and ORDER BY.

### 6. Finding and deleting duplicates

```sql
-- Find duplicate emails
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
-- Delete duplicates, keep the lowest id (MySQL)
DELETE u1 FROM users u1
JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;
-- Delete duplicates with ROW_NUMBER (PostgreSQL / SQL Server)
DELETE FROM users WHERE id IN (
    SELECT id FROM (
        SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
        FROM users
    ) t WHERE rn > 1
);
```

> Interview tip: After cleaning, add a UNIQUE constraint so duplicates cannot come back.

### 7. ACID and isolation levels

A **transaction** is a group of operations that succeed or fail together.

- **Atomicity**: all or nothing (rollback on failure).
- **Consistency**: data moves from one valid state to another; constraints hold.
- **Isolation**: concurrent transactions do not interfere.
- **Durability**: once committed, data survives crashes (write-ahead log).

#### Read problems

- **Dirty read**: reading data another transaction has not committed.
- **Non-repeatable read**: reading the same row twice gives different values because another transaction updated it.
- **Phantom read**: running the same query twice returns new rows because another transaction inserted them.

| Isolation level | Dirty read | Non-repeatable | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED (PostgreSQL, Oracle default) | Prevented | Possible | Possible |
| REPEATABLE READ (MySQL default) | Prevented | Prevented | Possible (InnoDB mostly prevents) |
| SERIALIZABLE | Prevented | Prevented | Prevented |

Higher isolation means more correctness but less concurrency.

### 8. Optimistic vs pessimistic locking

Both stop **lost updates** when two users change the same row at the same time.

- **Pessimistic locking** locks the row when reading so nobody else can change it until commit. Best when conflicts are frequent (seat booking, wallet balance).
- **Optimistic locking** takes no lock. Each row has a version column; the update checks the version and fails if someone else changed it first. Best when conflicts are rare and reads are many.

```sql
-- Pessimistic
BEGIN;
SELECT * FROM seat WHERE id = 42 FOR UPDATE;   -- row locked
UPDATE seat SET status = 'BOOKED' WHERE id = 42;
COMMIT;
-- Optimistic
UPDATE product SET stock = stock - 1, version = version + 1
WHERE id = 7 AND version = 3;   -- 0 rows updated = someone else won, retry
```

In JPA: add `@Version` for optimistic locking; use `@Lock(LockModeType.PESSIMISTIC_WRITE)` for pessimistic.

> Interview tip: A **deadlock** in a database happens when two transactions lock rows in opposite order. The DB kills one; your code should retry it.

### 9. Normalization

Normalization removes redundancy and update anomalies by splitting data into related tables.

- **1NF**: atomic values (no lists in a cell), no repeating groups, each row unique.
- **2NF**: 1NF + no partial dependency (every non-key column depends on the whole composite key).
- **3NF**: 2NF + no transitive dependency (non-key columns depend only on the key, not on other non-key columns).
- **BCNF**: every determinant is a candidate key (a stricter 3NF).

Example: storing `dept_name` in the employee table repeats it for every employee. Move it to a department table and keep only `dept_id` (3NF).

**Denormalization** deliberately adds redundancy for faster reads (reporting, read-heavy systems) at the cost of harder updates.

- **Keys**: primary key (unique, not null, one per table), foreign key (links tables, keeps referential integrity), unique key (unique, one null allowed in most DBs), composite key (several columns), candidate key (any column set that could be the primary key).
- **DELETE vs TRUNCATE vs DROP**: DELETE removes chosen rows and can be rolled back; TRUNCATE removes all rows fast and resets identity; DROP removes the table itself.

### 10. Query optimization with EXPLAIN

`EXPLAIN` (or `EXPLAIN ANALYZE`) shows how the database will run a query: which indexes it uses, the join order and how many rows it scans.

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 101 AND status = 'PAID';
```

Look for: `type = ALL` (full table scan, bad), `key` (index used), `rows` (rows examined), `Using filesort` and `Using temporary` (extra work).

#### Optimization checklist

- Select only needed columns; avoid `SELECT *`.
- Add indexes on WHERE, JOIN and ORDER BY columns; use composite indexes in the right order.
- Do not wrap indexed columns in functions; avoid a leading `%` in LIKE.
- Use JOINs or EXISTS instead of large `IN (subquery)` where it helps.
- Use **keyset pagination** (`WHERE id > last_id LIMIT 20`) instead of large OFFSETs.
- Fix the **N+1 problem** (one query for a list, then one per row) with joins or batch fetching.
- Batch inserts and updates; keep transactions short.
- Cache hot read data (Redis); use read replicas for heavy read traffic.

## Spring Boot

### 1. @SpringBootApplication and auto-configuration

`@SpringBootApplication` is a shortcut for three annotations:

- `@SpringBootConfiguration` (a `@Configuration`): the class can define beans.
- `@EnableAutoConfiguration`: Spring Boot configures beans automatically based on the jars on the classpath.
- `@ComponentScan`: scans this package and its sub-packages for components.

```java
@SpringBootApplication
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

#### How auto-configuration works

- Spring Boot reads the list of auto-configuration classes from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (older versions: `spring.factories`).
- Each class is guarded by conditions such as `@ConditionalOnClass` (a library is present), `@ConditionalOnMissingBean` (you have not defined your own) and `@ConditionalOnProperty`.
- Example: add `spring-boot-starter-data-jpa` and a DB driver, and Boot creates a DataSource, EntityManagerFactory and TransactionManager for you. Define your own DataSource bean and Boot backs off.
- See what was applied with `debug=true` in application.properties (the condition evaluation report).

**What SpringApplication.run() does**: creates the ApplicationContext, prepares the Environment (properties, profiles), runs component scanning and auto-configuration, creates beans, starts the embedded server (Tomcat by default), then calls CommandLineRunner / ApplicationRunner beans.

- **Starters** are dependency bundles: `spring-boot-starter-web`, `-data-jpa`, `-security`, `-test`, `-actuator`.
- **Spring vs Spring Boot**: Spring is the framework (IoC, MVC, data). Spring Boot adds auto-configuration, starters, an embedded server and production features so you write almost no configuration.

### 2. IoC, dependency injection, bean scopes and lifecycle

**IoC (Inversion of Control)**: the Spring container, not your code, creates objects (beans) and wires their dependencies. **Dependency Injection** is how it supplies them.

| Type | How | Notes |
|---|---|---|
| Constructor injection | Dependencies passed to the constructor | Recommended: fields can be final, easy to test, fails fast |
| Setter injection | Through setter methods | For optional dependencies |
| Field injection | @Autowired on the field | Avoid: hidden dependencies, hard to test |

```java
@Service
public class OrderService {
    private final PaymentClient paymentClient;
    private final OrderRepository repo;
    // Single constructor: @Autowired is optional
    public OrderService(PaymentClient paymentClient, OrderRepository repo) {
        this.paymentClient = paymentClient;
        this.repo = repo;
    }
}
```

- **BeanFactory vs ApplicationContext**: ApplicationContext extends BeanFactory with events, internationalization, AOP integration and eager singleton creation. You always use ApplicationContext.

#### Bean scopes

| Scope | Instances |
|---|---|
| singleton (default) | One per Spring container |
| prototype | New instance every time it is requested |
| request | One per HTTP request |
| session | One per HTTP session |
| application | One per ServletContext |

> Interview tip: A prototype bean injected into a singleton is created only once. Use `ObjectProvider<T>`, `@Lookup` or a scoped proxy to get a new one each time.

**Bean lifecycle**: instantiate, inject dependencies, Aware callbacks (BeanNameAware, ApplicationContextAware), `BeanPostProcessor` before-init, `@PostConstruct` / `afterPropertiesSet()` / init-method, post-process after-init (proxies for AOP and @Transactional are created here), bean ready, then `@PreDestroy` / `destroy()` on shutdown.

- **Circular dependency**: A needs B and B needs A. With constructor injection Spring fails at startup (Boot 2.6+ disallows cycles by default). Fix it by redesigning, extracting a third class, or using `@Lazy` on one dependency.

### 3. Stereotype annotations and @Controller vs @RestController

| Annotation | Layer | Extra behaviour |
|---|---|---|
| @Component | Any generic bean | None (base annotation) |
| @Service | Business logic | None today; marks intent |
| @Repository | Data access | Translates DB exceptions into Spring's DataAccessException |
| @Controller | Web (MVC views) | Methods return view names |
| @RestController | REST APIs | @Controller + @ResponseBody: return values are written as JSON |

- **@Bean vs @Component**: `@Component` is put on your own class and found by scanning. `@Bean` is put on a method inside a `@Configuration` class; use it for third-party classes you cannot annotate (ObjectMapper, RestTemplate) or when creation needs logic.

```java
@Configuration
public class AppConfig {
    @Bean
    public RestClient restClient() {
        return RestClient.builder().baseUrl("https://api.payments.com").build();
    }
}
```

### 4. @Autowired, @Qualifier, @Primary

When more than one bean of the same type exists, Spring cannot decide which to inject and throws `NoUniqueBeanDefinitionException`.

- `@Primary` marks the default bean of that type.
- `@Qualifier("name")` picks a specific bean at the injection point and wins over @Primary.
- `@Autowired(required = false)` or `Optional<T>` for optional beans; `List<T>` injects all beans of a type.

```java
@Service("upiPayment")  class UpiPayment  implements PaymentGateway {}
@Service("cardPayment") @Primary class CardPayment implements PaymentGateway {}
@Service
public class CheckoutService {
    private final PaymentGateway gateway;
    public CheckoutService(@Qualifier("upiPayment") PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

**Configuration annotations**: `@Value("${app.timeout:5000}")` injects a single property (with a default). `@ConfigurationProperties(prefix = "app")` binds a group of properties into a typed class and is preferred for many values. `@Profile("dev")` creates a bean only in that profile.

### 5. Building REST APIs

**DispatcherServlet flow**: the request reaches DispatcherServlet, HandlerMapping finds the controller method, arguments are resolved (@PathVariable, @RequestBody via Jackson), the method runs, and an HttpMessageConverter writes the return value as JSON.

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final OrderService service;
    public OrderController(OrderService service) { this.service = service; }
    @GetMapping("/{id}")
    public ResponseEntity<OrderDto> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.findById(id));
    }
    @GetMapping
    public Page<OrderDto> list(@RequestParam(defaultValue = "PAID") String status,
                               Pageable pageable) {
        return service.findByStatus(status, pageable);
    }
    @PostMapping
    public ResponseEntity<OrderDto> create(@Valid @RequestBody CreateOrderRequest req) {
        OrderDto saved = service.create(req);
        return ResponseEntity.created(URI.create("/api/v1/orders/" + saved.id())).body(saved);
    }
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { service.delete(id); }
}
```

- `@PathVariable` reads part of the URL path (`/orders/10`) and identifies a resource. `@RequestParam` reads query parameters (`?status=PAID`) for filters, sorting and paging.
- `@RequestBody` converts the JSON body into a Java object. `@RequestHeader` reads a header.
- `ResponseEntity` controls the status code, headers and body.

**HTTP methods**: GET (read, idempotent), POST (create, not idempotent), PUT (replace whole resource, idempotent), PATCH (partial update), DELETE (idempotent).

**Status codes**: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized (not logged in), 403 Forbidden (no permission), 404 Not Found, 409 Conflict, 422 Unprocessable Entity, 429 Too Many Requests, 500 Internal Server Error, 503 Service Unavailable.

> Interview tip: Never expose JPA entities directly. Return DTOs (Java records work well) so you control the API shape and avoid lazy-loading errors.

### 6. Global exception handling

`@RestControllerAdvice` with `@ExceptionHandler` methods handles exceptions from all controllers in one place and returns a consistent error response.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> notFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("NOT_FOUND", ex.getMessage(), Instant.now()));
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> validation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(fe -> errors.put(fe.getField(), fe.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> generic(Exception ex) {
        log.error("Unexpected error", ex);
        return ResponseEntity.internalServerError()
                .body(new ErrorResponse("INTERNAL_ERROR", "Something went wrong", Instant.now()));
    }
}
```

- `@ControllerAdvice` is the MVC version; `@RestControllerAdvice` adds @ResponseBody.
- Spring Boot 3 supports the standard `ProblemDetail` (RFC 7807) error format.
- Never leak stack traces or internal messages in 500 responses.

### 7. Validation

Add `spring-boot-starter-validation`. Put constraints on the DTO and trigger them with `@Valid`.

```java
public record CreateUserRequest(
    @NotBlank(message = "Name is required") String name,
    @Email @NotBlank String email,
    @Size(min = 8, max = 64) String password,
    @Min(18) @Max(100) int age,
    @NotNull @Past LocalDate dob,
    @Pattern(regexp = "^[6-9]\\d{9}$") String mobile
) {}
@PostMapping
public UserDto create(@Valid @RequestBody CreateUserRequest req) { ... }
```

- `@NotNull`: not null. `@NotEmpty`: not null and not empty (strings, collections). `@NotBlank`: not null and has at least one non-space character (strings only).
- **@Valid vs @Validated**: `@Valid` (Jakarta) triggers validation, including nested objects. `@Validated` (Spring) also supports validation groups and enables method-level validation on a class (e.g. `@Min` on a @RequestParam).
- On failure Spring throws `MethodArgumentNotValidException`, which you handle globally (previous topic).
- Custom rules: create an annotation with `@Constraint(validatedBy = MyValidator.class)` and a class implementing `ConstraintValidator`.

### 8. @Transactional

`@Transactional` wraps a method in a DB transaction: commit if it finishes, rollback if it throws. Spring implements it with a **proxy** (AOP) around the bean.

```java
@Service
public class TransferService {
    @Transactional
    public void transfer(Long from, Long to, BigDecimal amount) {
        accountRepo.debit(from, amount);
        accountRepo.credit(to, amount);   // if this throws, the debit rolls back
    }
}
```

**Rollback rules**: by default it rolls back on unchecked exceptions (RuntimeException, Error) **only**, not on checked exceptions. Use `@Transactional(rollbackFor = Exception.class)` to include checked ones.

#### Propagation

| Type | Behaviour |
|---|---|
| REQUIRED (default) | Join the current transaction or create a new one |
| REQUIRES_NEW | Suspend the current one and always start a new one (e.g. audit logs that must save even if the main work fails) |
| NESTED | Savepoint inside the current transaction |
| SUPPORTS | Join if one exists, else run without |
| MANDATORY | Must already be in a transaction, else exception |
| NOT_SUPPORTED | Run without a transaction |
| NEVER | Exception if a transaction exists |

Other options: `isolation`, `timeout`, `readOnly = true` (optimizes read queries).

#### Why @Transactional sometimes does not work

- **Self-invocation**: calling a @Transactional method from another method of the same class skips the proxy, so no transaction starts. Move it to another bean.
- The method is private (proxies only intercept public methods by default).
- The exception is caught inside the method and not rethrown.
- A checked exception is thrown without rollbackFor.

> Interview tip: The same proxy rule applies to `@Async` and `@Cacheable`.

### 9. Spring Data JPA, the N+1 problem, lazy vs eager loading

Extend `JpaRepository<Entity, Id>` and Spring generates the implementation (CRUD, paging, sorting).

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByStatusAndCreatedAtAfter(String status, LocalDateTime after); // derived query
    @Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.customer.id = :cid")
    List<Order> findWithItems(@Param("cid") Long customerId);                      // JPQL
    @Query(value = "SELECT * FROM orders WHERE total > :amt", nativeQuery = true)
    List<Order> findBig(@Param("amt") BigDecimal amt);                             // native SQL
    @Modifying
    @Query("UPDATE Order o SET o.status = :s WHERE o.id = :id")
    int updateStatus(@Param("id") Long id, @Param("s") String s);
}
```

- Repository hierarchy: `Repository`, `CrudRepository` (CRUD), `PagingAndSortingRepository` (paging, sorting), `JpaRepository` (all + flush, batch).

#### Lazy vs eager

- `FetchType.LAZY` loads the relation only when it is accessed. `EAGER` loads it immediately.
- Defaults: `@OneToMany` and `@ManyToMany` are LAZY; `@ManyToOne` and `@OneToOne` are EAGER. Make everything LAZY and fetch what you need per query.
- `LazyInitializationException`: a lazy relation is accessed after the session is closed (e.g. in a controller). Fix it by fetching in the query or mapping to a DTO inside the transaction.

**N+1 problem**: loading 100 orders runs 1 query, then accessing each order's items runs 100 more queries.

- Fix with `JOIN FETCH` in JPQL, `@EntityGraph(attributePaths = "items")`, `@BatchSize` / `hibernate.default_batch_fetch_size`, or DTO projections.
- Detect it by turning on SQL logging (`spring.jpa.show-sql=true`) and counting queries.

#### Entity relationship example

```java
@Entity
public class Order {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "customer_id") private Customer customer;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
    @Version private Long version;   // optimistic locking
}
```

- `mappedBy` marks the non-owning side; the side with the foreign key (`@JoinColumn`) owns the relationship.
- Entity states: transient, managed (persistent), detached, removed. Managed entities are **dirty checked**: changes are saved at commit without calling save().

### 10. Spring Security + JWT flow

Spring Security is a chain of servlet filters (the **SecurityFilterChain**) that runs before your controllers.

- **Authentication**: who are you? (login). **Authorization**: what can you do? (roles, permissions).
- Main pieces: `UserDetailsService` (loads the user), `PasswordEncoder` (BCrypt), `AuthenticationManager` / `AuthenticationProvider` (verify credentials), `SecurityContextHolder` (stores the logged-in user for the request).

**JWT (JSON Web Token)** has three Base64URL parts: header (algorithm), payload (claims: subject, roles, expiry) and signature. It is signed, not encrypted, so never put secrets in it.

#### JWT login flow

- The client sends username and password to `/auth/login`.
- The server authenticates with AuthenticationManager and returns a signed access token (short expiry, e.g. 15 min) and a refresh token (longer).
- The client sends `Authorization: Bearer <token>` on every request.
- A custom JWT filter (`OncePerRequestFilter`) validates the signature and expiry, loads the user and sets the Authentication in the SecurityContext.
- When the access token expires, the client uses the refresh token to get a new one.

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http, JwtAuthFilter jwtFilter) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                       // stateless REST API
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**", "/actuator/health").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
    @Bean PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
@PreAuthorize("hasRole('ADMIN')")
@DeleteMapping("/users/{id}") public void delete(@PathVariable Long id) { ... }
```

- `hasRole('ADMIN')` checks the authority `ROLE_ADMIN`; `hasAuthority('ADMIN')` checks the exact string.
- Spring Security 6 removed `WebSecurityConfigurerAdapter`; you define a SecurityFilterChain bean.
- **OAuth2 / OpenID Connect**: delegate login to an identity provider (Google, Keycloak, Okta); your API becomes a resource server that validates its JWTs.

> Interview tip: To log out with stateless JWT, keep tokens short-lived and maintain a denylist (e.g. in Redis) of revoked token IDs.

### 11. Profiles, application.yml, Actuator

**Profiles** let you run the same code with different configuration (dev, test, prod).

- Files: `application.yml` (common) plus `application-dev.yml`, `application-prod.yml`.
- Activate with `spring.profiles.active=prod`, an environment variable `SPRING_PROFILES_ACTIVE=prod`, or `--spring.profiles.active=prod`.
- `@Profile("dev")` on a bean creates it only in that profile.

```yaml
# application.yml
server:
  port: 8081
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/orders
    username: ${DB_USER}
    password: ${DB_PASSWORD}
app:
  payment:
    timeout-ms: 3000
```

**Property precedence** (high to low, simplified): command-line arguments, environment variables, profile-specific files, `application.yml`, defaults. Keep secrets in environment variables or a vault, never in Git.

**Spring Boot Actuator** adds production endpoints: `/actuator/health` (liveness and readiness for Kubernetes), `/actuator/metrics`, `/actuator/info`, `/actuator/env`, `/actuator/loggers` (change log levels at runtime), `/actuator/prometheus`.

- Expose only what you need: `management.endpoints.web.exposure.include=health,info,prometheus`, and secure the rest.
- Custom health checks: implement `HealthIndicator`.

### 12. Important annotations quick reference

| Annotation | Purpose |
|---|---|
| @SpringBootApplication | Main class: configuration + auto-configuration + component scan |
| @Configuration / @Bean | Java config class / a method that creates a bean |
| @Component, @Service, @Repository | Mark classes as beans by layer |
| @RestController / @Controller | REST controller (JSON) / MVC controller (views) |
| @RequestMapping, @GetMapping, @PostMapping, @PutMapping, @PatchMapping, @DeleteMapping | Map URLs and HTTP methods |
| @PathVariable, @RequestParam, @RequestBody, @RequestHeader | Read path, query, body, header |
| @ResponseStatus | Set the response status |
| @Autowired, @Qualifier, @Primary | Inject beans and resolve conflicts |
| @Value, @ConfigurationProperties | Read properties |
| @Profile, @ConditionalOnProperty | Load beans conditionally |
| @Scope, @Lazy | Bean scope; create on first use |
| @PostConstruct, @PreDestroy | Lifecycle callbacks |
| @RestControllerAdvice, @ExceptionHandler | Global exception handling |
| @Valid, @Validated, @NotNull, @NotBlank, @Size, @Email | Validation |
| @Transactional | Transaction management |
| @Entity, @Table, @Id, @GeneratedValue, @Column | JPA mapping |
| @OneToMany, @ManyToOne, @ManyToMany, @OneToOne, @JoinColumn | JPA relationships |
| @Query, @Modifying, @Param, @Version | Custom queries, updates, optimistic lock |
| @EnableWebSecurity, @EnableMethodSecurity, @PreAuthorize | Security |
| @EnableCaching, @Cacheable, @CacheEvict, @CachePut | Caching |
| @EnableAsync, @Async, @EnableScheduling, @Scheduled | Async and scheduled jobs |
| @Aspect, @Around, @Before, @After, @Pointcut | AOP |
| @FeignClient, @EnableFeignClients, @KafkaListener | Microservice communication |
| @SpringBootTest, @WebMvcTest, @DataJpaTest, | Testing |
| @MockitoBean |  |

## Microservices

### 1. Monolith vs microservices

A **monolith** is one deployable application containing every module. **Microservices** split the system into small, independently deployable services, each owning one business capability and its own database.

| Point | Monolith | Microservices |
|---|---|---|
| Deployment | Whole app at once | Each service separately |
| Scaling | Scale the whole app | Scale only the busy service |
| Tech stack | One | Each service can choose |
| Failure | One bug can crash everything | Failures can be isolated |
| Complexity | Simple to build, test, debug | Network calls, distributed data, monitoring |
| Team fit | Small teams, early products | Many teams, large products |

- **Design principles**: single responsibility, database per service, loose coupling, high cohesion, design around business domains (DDD bounded contexts), API-first contracts.
- **Migrating a monolith**: use the **Strangler Fig** pattern. Put a gateway in front, move one module at a time into a new service, and route its traffic there until the monolith disappears.

> Interview tip: Do not say microservices are always better. For a small team or a new product, a well-structured monolith is often the right choice.

### 2. Service communication: REST, Feign, WebClient

- **Synchronous** (REST, gRPC): the caller waits for the answer. Simple, but creates runtime coupling: if the callee is slow or down, so is the caller.
- **Asynchronous** (Kafka, RabbitMQ): the caller publishes an event and moves on. Loose coupling and better resilience, but eventual consistency and harder debugging.

**OpenFeign**: a declarative HTTP client. You write an interface; Spring generates the implementation, with load balancing through service discovery.

```java
@FeignClient(name = "payment-service", fallback = PaymentFallback.class)
public interface PaymentClient {
    @PostMapping("/api/payments")
    PaymentResponse pay(@RequestBody PaymentRequest request);
    @GetMapping("/api/payments/{id}")
    PaymentResponse get(@PathVariable("id") Long id);
}
// Enable with @EnableFeignClients on the main class
```

**WebClient**: non-blocking reactive client (Spring WebFlux), good for many parallel calls. **RestClient** (Spring 6.1+) is the modern synchronous client; RestTemplate is in maintenance mode.

```java
PaymentResponse res = webClient.post().uri("/api/payments")
    .bodyValue(request)
    .retrieve()
    .bodyToMono(PaymentResponse.class)
    .timeout(Duration.ofSeconds(3))
    .block();   // only if you need a blocking result
```

> Interview tip: Always set connection and read timeouts on every remote call. A missing timeout is a common cause of thread exhaustion and cascading failures.

### 3. API Gateway and service discovery (Eureka)

**Service discovery**: service instances start and stop with changing IPs, so they register in a registry, and clients look them up by name.

- **Eureka Server** is the registry (`@EnableEurekaServer`). Each service is a Eureka client that registers and sends heartbeats.
- **Client-side discovery**: the client gets the instance list and load balances itself (Spring Cloud LoadBalancer). **Server-side discovery**: a load balancer does it (Kubernetes Services work this way, so Eureka is often unnecessary on Kubernetes).

**API Gateway** (Spring Cloud Gateway) is the single entry point for clients.

- Responsibilities: routing to services, authentication (validate JWT once), rate limiting, CORS, request/response transformation, logging, SSL termination.
- Pattern variant: **BFF (Backend for Frontend)**, a separate gateway per client type (mobile, web).

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service          # lb = load-balanced via discovery
          predicates:
            - Path=/api/orders/**
          filters:
            - name: CircuitBreaker
              args: { name: orderCB, fallbackUri: forward:/fallback/orders }
```

### 4. Circuit breaker and retry (Resilience4j)

When a downstream service is failing, continuing to call it wastes threads and spreads the failure. A **circuit breaker** stops calling it for a while.

- **CLOSED**: calls flow normally; failures are counted over a sliding window.
- **OPEN**: when the failure rate passes a threshold (e.g. 50%), calls fail fast and go straight to the fallback.
- **HALF_OPEN**: after a wait time, a few trial calls are allowed. Success closes the circuit; failure opens it again.

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
@Retry(name = "paymentService")
public PaymentResponse pay(PaymentRequest req) {
    return paymentClient.pay(req);
}
private PaymentResponse paymentFallback(PaymentRequest req, Throwable ex) {
    return PaymentResponse.pending(req.orderId());   // queue it, try later
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
  retry:
    instances:
      paymentService:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true
```

Other resilience patterns: **Retry** with exponential backoff and jitter (only for idempotent calls), **Timeout** (TimeLimiter), **Bulkhead** (limit concurrent calls so one slow dependency cannot use every thread), **Rate limiter**, **Fallback** (cached or default response).

### 5. Kafka basics: partitions, consumer groups, offsets

Kafka is a distributed, durable event log.

- **Topic**: a named stream of events (e.g. `order-created`). **Partition**: a topic is split into ordered partitions for parallelism. **Offset**: the position of a message within a partition.
- **Broker**: a Kafka server. Each partition has a **leader** and follower replicas; `replication.factor=3` survives broker failures. ISR = in-sync replicas.
- **Ordering** is guaranteed only within a partition. Messages with the same **key** (e.g. orderId) always go to the same partition, so they stay in order.
- **Consumer group**: consumers sharing a group id split the partitions; each partition is read by exactly one consumer in the group. More consumers than partitions means idle consumers.
- **Rebalancing**: when a consumer joins, leaves or crashes, partitions are reassigned.
- **Offset commit**: the consumer records how far it has processed. After a crash it resumes from the last committed offset, so messages may be processed again. Retention keeps messages for a set time (e.g. 7 days) even after they are consumed.

```java
// Producer
kafkaTemplate.send("order-created", order.getId().toString(), event);
// Consumer
@KafkaListener(topics = "order-created", groupId = "inventory-service")
public void onOrderCreated(OrderCreatedEvent event) {
    inventoryService.reserve(event);
}
```

#### Delivery guarantees

- **At-most-once**: commit before processing; messages can be lost.
- **At-least-once** (most common): commit after processing; duplicates are possible, so consumers must be idempotent.
- **Exactly-once**: idempotent producer (`enable.idempotence=true`) plus transactions; only within Kafka-to-Kafka flows.
- Failed messages: retry topics, then a **Dead Letter Topic (DLT)** for manual inspection.
- **Kafka vs RabbitMQ**: Kafka is a replayable log for high-throughput event streaming; RabbitMQ is a message broker with flexible routing, where messages are removed once consumed.

### 6. Saga pattern and distributed transactions

With a database per service, one business operation (place order: create order, take payment, reserve stock) spans several databases. A normal ACID transaction cannot cover them.

- **2PC (two-phase commit)**: a coordinator asks all participants to prepare, then commit. It is strongly consistent but blocking, slow and fragile, so it is rarely used in microservices.
- **Saga**: a sequence of local transactions. Each step publishes an event or triggers the next step. If a step fails, **compensating transactions** undo the earlier steps (refund the payment, cancel the order).

| Type | How it works | Good for |
|---|---|---|
| Choreography | Each service listens to events and reacts; no central coordinator | Few steps, simple flows |
| Orchestration | A central orchestrator tells each service what to do next | Many steps, complex flows, easier to track |

**Example (order flow)**: Order Service creates the order as PENDING, Payment Service charges and emits PaymentCompleted, Inventory Service reserves stock. If inventory fails, it emits InventoryFailed; Payment refunds, and Order marks the order CANCELLED.

> Interview tip: Sagas give eventual consistency, not isolation. Use states like PENDING and CONFIRMED, and make every step and compensation idempotent.

### 7. Idempotency and the outbox pattern

**Idempotency** means doing the same operation twice has the same effect as doing it once. It is essential because retries and at-least-once delivery cause duplicates.

- **API idempotency key**: the client sends an `Idempotency-Key` header; the server stores the key with the result and returns the stored result for repeats (critical for payments).
- **Idempotent consumers**: store processed event IDs in a table (unique constraint) and skip ones already seen.

**The dual-write problem**: saving to the database and then publishing to Kafka are two separate operations. If the service crashes between them, the DB and the event stream disagree.

#### Transactional outbox pattern

- In the same local DB transaction, save the business data **and** an event row in an `outbox` table.
- A separate relay (a poller, or CDC with **Debezium**) reads the outbox and publishes to Kafka, then marks rows as sent.
- Result: the event is published if and only if the data was committed (at-least-once, so consumers stay idempotent).

```java
@Transactional
public void placeOrder(Order order) {
    orderRepo.save(order);
    outboxRepo.save(new OutboxEvent("order-created", order.getId(), toJson(order)));
}
```

### 8. Config Server

**Spring Cloud Config Server** stores configuration for all services in one place (usually a Git repo), per service and per profile.

- Services fetch their config at startup (`spring.config.import=configserver:http://config:8888`).
- `@RefreshScope` beans reload values when `/actuator/refresh` is called; Spring Cloud Bus broadcasts the refresh to every instance.
- Benefits: change config without rebuilding, version history in Git, consistent environments.
- Secrets belong in **HashiCorp Vault**, AWS Secrets Manager or Kubernetes Secrets, not in plain Git. On Kubernetes, ConfigMaps and Secrets often replace Config Server.

### 9. Distributed tracing and centralized logging

One user request may touch 5 to 10 services. Without observability you cannot find where it failed or slowed down. The three pillars are **logs, metrics and traces**.

- **Centralized logging**: every service ships logs to one place: ELK (Elasticsearch, Logstash, Kibana), EFK (Fluentd) or Loki with Grafana. Use structured JSON logs.
- **Correlation / trace ID**: a unique ID created at the gateway and passed in headers to every service, and printed in every log line (MDC), so you can search one request across all services.
- **Distributed tracing**: Micrometer Tracing (Spring Boot 3) with **OpenTelemetry**, exported to Zipkin, Jaeger or Tempo. A **trace** is the whole request; each **span** is one hop with its timing, so you see exactly which service was slow.
- **Metrics**: Micrometer exposes metrics at `/actuator/prometheus`; **Prometheus** scrapes them and **Grafana** shows dashboards and alerts (latency, error rate, throughput, JVM heap).

```
logging:
  pattern:
    level: "%5p [${spring.application.name},%X{traceId},%X{spanId}]"
management:
  tracing:
    sampling:
      probability: 1.0      # sample everything in dev; lower in prod
```

### 10. Docker and Kubernetes basics

**Docker** packages an application with its runtime and dependencies into an **image**; a **container** is a running instance of an image. Same behaviour on every machine.

```
# Multi-stage Dockerfile for a Spring Boot app
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -q package -DskipTests
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/order-service.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

- `docker-compose` runs several containers locally (app, MySQL, Kafka, Redis).

**Kubernetes (K8s)** runs and manages containers across many machines.

| Object | What it does |
|---|---|
| Pod | Smallest unit; one or more containers |
| Deployment | Keeps N replicas of a pod running; rolling updates and rollbacks |
| Service | Stable network name and load balancing for a set of pods |
| Ingress | HTTP routing from outside into Services |
| ConfigMap / Secret | Configuration and secrets injected into pods |
| HPA | Horizontal Pod Autoscaler: adds pods based on CPU or other metrics |

- **Liveness probe**: is the app alive? If not, restart it. **Readiness probe**: is it ready for traffic? If not, stop sending requests. Map them to Actuator's `/actuator/health/liveness` and `/readiness`.
- **Deployment strategies**: rolling update (default), blue-green (switch traffic between two full environments), canary (send a small percentage of traffic to the new version first).

## System Design

### 1. How to approach a system design round

Interviewers judge your process more than your final diagram. Follow these steps out loud (about 45 minutes):

- **Clarify requirements (5 min)**. Functional: what the system must do (e.g. shorten a URL, redirect). Non-functional: scale, latency, availability, consistency, durability. Ask about users, read/write ratio and data size.
- **Estimate (5 min)**: daily active users, requests per second (QPS), storage per year, bandwidth. Rough numbers are fine.
- **Define the API (5 min)**: main endpoints with inputs and outputs.
- **Data model (5 min)**: entities, SQL or NoSQL and why.
- **High-level design (10 min)**: clients, load balancer, services, cache, database, queue, CDN.
- **Deep dive (10 min)**: the hardest part: scaling the database, caching strategy, consistency, hot keys.
- **Trade-offs and bottlenecks (5 min)**: single points of failure, what you would monitor, what changes at 10x scale.

**Estimation cheat sheet**: 1 day is about 86,400 seconds (round to 100,000). 1 million requests per day is about 12 per second. 100 million per day is about 1,200 per second; peak is often 2 to 3 times the average.

**HLD vs LLD**: HLD (high-level design) covers components, data flow and scaling. LLD (low-level design) covers classes, interfaces, design patterns and code structure.

### 2. Horizontal vs vertical scaling

| Point | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | Bigger machine (more CPU, RAM) | More machines |
| Limit | Hardware ceiling | Almost unlimited |
| Downtime | Often needs a restart | None (add nodes live) |
| Failure | Single point of failure | Redundant |
| Complexity | Simple | Needs load balancing, stateless services, distributed data |

- To scale horizontally, make services **stateless**: keep sessions in Redis or use JWT, and keep files in object storage (S3), not on local disk.
- Scale the application tier horizontally first; the database is usually the hardest part (see sharding).
- **Auto-scaling** adds or removes instances based on CPU, memory or queue length.

### 3. Load balancing

A load balancer spreads incoming traffic across healthy servers, removes failed ones (health checks) and is the entry point for horizontal scaling.

- **L4 (transport layer)**: routes by IP and port; very fast, no view of HTTP content.
- **L7 (application layer)**: routes by URL path, headers or cookies; can do SSL termination, path-based routing (`/api/orders` to the order service).

#### Algorithms

- **Round robin**: each server in turn. **Weighted round robin**: more traffic to stronger servers.
- **Least connections**: the server with the fewest active connections (good for long requests).
- **IP hash / consistent hashing**: the same client goes to the same server (sticky sessions, caches).
- Examples: Nginx, HAProxy, AWS ALB (L7) and NLB (L4).

> Interview tip: The load balancer itself must not be a single point of failure. Run it in an active-passive or active-active pair.

### 4. Caching with Redis

A cache stores frequently read data in memory so requests skip the slow database. Redis responds in under a millisecond.

**Where to cache**: browser, CDN (static files), API gateway, application (local cache such as Caffeine), distributed cache (Redis), database buffer.

| Strategy | How it works | Good for |
|---|---|---|
| Cache-aside (lazy loading) | App checks the cache; on a miss reads the DB and fills the cache | Read-heavy data (most common) |
| Write-through | Write to cache and DB together | Data that must always be fresh in cache |
| Write-behind (write-back) | Write to cache; DB updated later in batches | Very write-heavy, can tolerate small loss |
| Read-through | The cache itself loads from the DB on a miss | Simplifies app code |

```java
@Cacheable(value = "products", key = "#id")
public Product getProduct(Long id) { return repo.findById(id).orElseThrow(); }
@CacheEvict(value = "products", key = "#product.id")
public Product update(Product product) { return repo.save(product); }
```

- **Eviction policies**: LRU (least recently used, most common), LFU (least frequently used), FIFO, TTL expiry.
- **Cache invalidation**: on update, delete the cache key (safer than updating it) and set a TTL as a safety net.

#### Common cache problems

- **Cache stampede**: a hot key expires and thousands of requests hit the DB together. Fix with a lock so one request rebuilds, or refresh before expiry.
- **Cache penetration**: requests for keys that do not exist always miss. Fix by caching null results briefly or using a Bloom filter.
- **Cache avalanche**: many keys expire at the same moment. Fix by adding random jitter to TTLs.
- Redis also provides distributed locks, rate limiting counters, sessions, leaderboards (sorted sets) and pub/sub.

### 5. Sharding, replication and consistent hashing

**Replication** copies the same data to several database servers.

- **Leader-follower (master-slave)**: all writes go to the leader; followers copy it and serve reads. It scales reads and gives failover. Asynchronous replication means followers can lag (replication lag).
- **Multi-leader / leaderless**: writes accepted in many places (Cassandra, DynamoDB); needs conflict resolution.

**Sharding (horizontal partitioning)** splits the rows of one table across several databases, so each shard holds part of the data. It scales writes and storage.

| Strategy | How | Problem |
|---|---|---|
| Range-based | user_id 1-1M on shard 1, 1M-2M on shard 2 | Hot shards if traffic is uneven |
| Hash-based | shard = hash(user_id) % N | Adding a shard moves almost all data |
| Directory-based | A lookup table maps key to shard | The lookup service is extra and must be highly available |
| Geo-based | By region | Uneven regions |

- **Choosing a shard key**: high cardinality, even spread, and used in most queries. Cross-shard joins and transactions become hard.

**Consistent hashing** places servers and keys on a hash ring; each key belongs to the next server clockwise. Adding or removing a server moves only about 1/N of the keys instead of nearly all. **Virtual nodes** (each server placed many times on the ring) spread load evenly. Used in Cassandra, DynamoDB, Redis Cluster-style systems and load balancers.

- **Partitioning vs sharding**: partitioning splits a table inside one database (e.g. by month); sharding spreads it across different servers.

### 6. CAP theorem

In a distributed system, when a **network partition** happens (nodes cannot talk to each other), you must choose between:

- **Consistency (C)**: every read gets the latest write, or an error.
- **Availability (A)**: every request gets a response, possibly with stale data.
- **Partition tolerance (P)**: the system keeps working despite network splits.

Partitions will happen in any real distributed system, so the real choice is **CP or AP** during a partition.

| Type | Behaviour during a partition | Examples | Use for |
|---|---|---|---|
| CP | Rejects some requests to stay correct | HBase, MongoDB (default), ZooKeeper, etcd | Payments, bank balance, inventory |
| AP | Always answers, may be stale, syncs later | Cassandra, DynamoDB, CouchDB | Social feeds, likes, product catalog, carts |

- **Strong consistency**: reads always see the latest write. **Eventual consistency**: replicas converge after some time.
- **PACELC** extends CAP: if there is a Partition choose A or C, **E**lse (normal operation) choose **L**atency or **C**onsistency.

> Interview tip: CAP's C is not ACID's C. CAP consistency means all nodes see the same data; ACID consistency means constraints hold.

### 7. Rate limiting algorithms

Rate limiting caps how many requests a client can make in a time window. It protects services from abuse and overload and enforces API plans. Exceeded requests get **HTTP 429 Too Many Requests** with a `Retry-After` header.

| Algorithm | How it works | Pros / cons |
|---|---|---|
| Token bucket | A bucket refills with tokens at a fixed rate; each request takes one; empty bucket = reject | Allows short bursts; most used (AWS, Stripe) |
| Leaky bucket | Requests enter a queue that drains at a fixed rate | Smooth output rate; bursts are delayed or dropped |
| Fixed window counter | Count requests per fixed window (e.g. per minute) | Simple; allows 2x burst at window edges |
| Sliding window log | Keep timestamps of each request; count those in the last window | Accurate; uses more memory |
| Sliding window counter | Weighted mix of the current and previous window counts | Accurate and memory-efficient |

- **Where**: at the API gateway (Spring Cloud Gateway with Redis), or in services with Resilience4j / Bucket4j.
- **Distributed rate limiting**: keep counters in Redis (atomic `INCR` with `EXPIRE`, or a Lua script) so every instance shares the same limits.
- **Limit by**: user ID, API key, IP address or endpoint.

### 8. Message queues

A message queue lets services communicate **asynchronously**: a producer puts a message on the queue and continues; a consumer processes it later.

#### Why use one

- **Decoupling**: producers and consumers do not need to know about or wait for each other.
- **Load leveling**: absorbs traffic spikes; consumers work at their own pace.
- **Resilience**: if a consumer is down, messages wait instead of being lost.
- **Async work**: emails, notifications, video processing, reports.
- **Point-to-point (queue)**: each message goes to one consumer. **Publish-subscribe (topic)**: each message goes to every subscriber group.

| Tool | Best for |
|---|---|
| Kafka | High-throughput event streaming, replay, event sourcing, logs |
| RabbitMQ | Task queues, complex routing, request-reply |
| AWS SQS / SNS | Managed queue / pub-sub with no servers to run |

- Things to handle: duplicate messages (idempotent consumers), ordering (partition keys), poison messages (dead letter queue), **back pressure** (consumers slower than producers: scale consumers, limit producers).

### 9. Design patterns (LLD)

**Singleton**: exactly one instance (config, cache manager). See the Core Java section for a thread-safe version. Spring beans are singletons by default.

**Factory**: a method decides which subclass to create, so callers do not use `new` with concrete classes.

```java
public class NotificationFactory {
    public static Notification create(String type) {
        return switch (type) {
            case "EMAIL" -> new EmailNotification();
            case "SMS"   -> new SmsNotification();
            case "PUSH"  -> new PushNotification();
            default -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}
```

**Builder**: builds complex objects step by step, avoiding long constructors (Lombok `@Builder`).

```java
User user = User.builder().name("Asha").email("asha@mail.com").age(28).build();
```

**Strategy**: choose an algorithm at runtime through a common interface. Removes long if-else chains.

```java
interface PaymentStrategy { void pay(double amount); }
class UpiPayment  implements PaymentStrategy { public void pay(double a) { /* UPI */ } }
class CardPayment implements PaymentStrategy { public void pay(double a) { /* card */ } }
class Checkout {
    private final PaymentStrategy strategy;
    Checkout(PaymentStrategy strategy) { this.strategy = strategy; }
    void complete(double amount) { strategy.pay(amount); }
}
```

**Observer**: when one object changes, all its subscribers are notified (event listeners, Kafka consumers, Spring `ApplicationEvent` with `@EventListener`).

```java
interface OrderListener { void onOrderPlaced(Order order); }
class OrderService {
    private final List<OrderListener> listeners = new ArrayList<>();
    void subscribe(OrderListener l) { listeners.add(l); }
    void place(Order o) { /* save */ listeners.forEach(l -> l.onOrderPlaced(o)); }
}
```

**Other patterns to know**: Adapter (convert one interface to another), Decorator (add behaviour by wrapping, e.g. Java I/O streams), Proxy (control access, e.g. Spring AOP and @Transactional), Facade (simple interface over a complex subsystem), Template Method (JdbcTemplate), Chain of Responsibility (servlet filters, Spring Security filter chain).

**SOLID**: Single responsibility, Open/closed (open for extension, closed for modification), Liskov substitution (subclasses usable wherever the parent is), Interface segregation (small focused interfaces), Dependency inversion (depend on abstractions, not concrete classes).

### 10. Common design questions

#### URL shortener (TinyURL)

- API: `POST /shorten {longUrl}` returns a short code; `GET /{code}` returns a 301/302 redirect.
- Code generation: Base62 encoding of a unique ID (7 characters give about 3.5 trillion codes). Get unique IDs from a counter service, ranges handed out per server, or Snowflake IDs; avoid hash collisions.
- Storage: a key-value or NoSQL store (code to long URL). Reads far outnumber writes, so cache hot codes in Redis and use read replicas.
- Extras: custom aliases, expiry, click analytics sent asynchronously through Kafka.

**Rate limiter**: token bucket or sliding window counter, counters in Redis with atomic operations, configured per user or API key, deployed at the gateway, returning 429. Decide what happens if Redis is down (fail open or fail closed).

#### Parking lot (LLD)

- Classes: ParkingLot (singleton), Floor, ParkingSpot (types: compact, large, bike, EV), Vehicle (Car, Bike, Truck), Ticket, Payment, EntryGate, ExitGate.
- Patterns: Strategy for spot allocation (nearest first) and pricing (hourly, flat), Factory for vehicles and spots, Singleton for the lot.
- Concurrency: two cars must not get the same spot; lock or atomically claim the spot.

#### BookMyShow (ticket booking)

- Core flow: search shows, view the seat map, temporarily **lock seats** (e.g. 10 minutes with a TTL in Redis or a status column), pay, confirm booking; release seats on timeout or failed payment.
- Preventing double booking: pessimistic lock (`SELECT ... FOR UPDATE`), optimistic lock with a version column, or a unique constraint on (show_id, seat_id) for confirmed bookings.
- Scale: cache movie and show data, queue notifications, idempotent payment callbacks.

**Also practise**: chat app (WebSockets, message storage, online status), notification system (queues, retries, user preferences), news feed (fan-out on write vs read), file storage (chunking, S3, metadata DB) and food delivery (location tracking, matching).
