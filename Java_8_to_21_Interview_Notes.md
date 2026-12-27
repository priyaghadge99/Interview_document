# Java 8 to 21 Interview Notes

## Contents

- [Java 8](#java-8)
- [Java 11 (with Java 9 and 10)](#java-11-with-java-9-and-10)
- [Java 17 (with Java 12 to 16)](#java-17-with-java-12-to-16)
- [Java 21 (with Java 18 to 20)](#java-21-with-java-18-to-20)
- [Stream Coding Questions](#stream-coding-questions)

## Java 8

### 1. Lambda expressions

A lambda is a short, anonymous implementation of a functional interface's single method. It lets you pass behaviour as data, which made functional-style programming possible in Java.

Syntax: `(parameters) -> expression` or `(parameters) -> { statements; }`

```java
// Before Java 8: anonymous class
Comparator<String> byLength = new Comparator<String>() {
    @Override
    public int compare(String a, String b) { return a.length() - b.length(); }
};
// Java 8: lambda
Comparator<String> byLength = (a, b) -> a.length() - b.length();
Runnable task = () -> System.out.println("Running");
BinaryOperator<Integer> add = (x, y) -> x + y;
Function<String, String> greet = name -> {
    String msg = "Hello " + name;
    return msg.toUpperCase();
};
```

- Parameter types are inferred; parentheses are optional for a single parameter.
- A lambda can use local variables only if they are **final or effectively final** (never reassigned).
- Unlike an anonymous class, `this` inside a lambda refers to the enclosing object, and a lambda does not create a new scope for variable names.
- Lambdas are compiled using `invokedynamic`, not into separate `.class` files like anonymous classes.

> Interview tip: "Why must variables be effectively final?" Lambdas capture the value, not the variable. Allowing changes would cause confusing behaviour and race conditions when lambdas run on other threads.

### 2. Functional interfaces

A functional interface has **exactly one abstract method** (it may also have default and static methods). Any lambda or method reference can be used where a functional interface is expected. `@FunctionalInterface` is optional but makes the compiler check the rule.

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
    default void info() { System.out.println("Calculator"); } // allowed
}
Calculator multiply = (a, b) -> a * b;
```

#### Built-in functional interfaces (java.util.function)

| Interface | Method | Example |
|---|---|---|
| Predicate&lt;T&gt; | boolean test(T t) | e -&gt; e.getSalary() &gt; 50000 |
| Function&lt;T,R&gt; | R apply(T t) | String::length |
| Consumer&lt;T&gt; | void accept(T t) | System.out::println |
| Supplier&lt;T&gt; | T get() | () -&gt; new ArrayList&lt;&gt;() |
| BiFunction&lt;T,U,R&gt; | R apply(T t, U u) | (a, b) -&gt; a + b |
| UnaryOperator&lt;T&gt; | T apply(T t) | s -&gt; s.toUpperCase() |
| BinaryOperator&lt;T&gt; | T apply(T a, T b) | Integer::sum |
| BiConsumer&lt;T,U&gt; | void accept(T, U) | (k, v) -&gt; print(k + v) |

- Primitive versions avoid boxing: `IntPredicate`, `IntFunction`, `ToIntFunction`, `IntBinaryOperator` and so on.
- They can be combined: `Predicate.and/or/negate`, `Function.andThen/compose`, `Function.identity()`.

```java
Predicate<String> notEmpty = s -> !s.isEmpty();
Predicate<String> startsWithJ = s -> s.startsWith("J");
Predicate<String> both = notEmpty.and(startsWithJ);
Function<Integer, Integer> doubleIt = x -> x * 2;
Function<Integer, Integer> plusTen = x -> x + 10;
doubleIt.andThen(plusTen).apply(5);   // (5*2)+10 = 20
doubleIt.compose(plusTen).apply(5);   // (5+10)*2 = 30
```

> Interview tip: Older interfaces such as `Runnable`, `Callable` and `Comparator` are also functional interfaces. Comparator has two abstract-looking methods, but `equals()` comes from Object, so it does not count.

### 3. Method references

A method reference is a shorter way to write a lambda that just calls an existing method.

| Type | Syntax | Lambda equivalent |
|---|---|---|
| Static method | Integer::parseInt | s -&gt; Integer.parseInt(s) |
| Instance method of a particular object | System.out::println | x -&gt; System.out.println(x) |
| Instance method of an arbitrary object | String::toUpperCase | s -&gt; s.toUpperCase() |
| Constructor | ArrayList::new | () -&gt; new ArrayList&lt;&gt;() |

```java
List<String> names = List.of("asha", "ravi", "neha");
names.stream().map(String::toUpperCase).forEach(System.out::println);
List<Integer> nums = Stream.of("1", "2", "3").map(Integer::parseInt).toList();
Supplier<Map<String, Integer>> mapMaker = HashMap::new;
Function<String, Employee> create = Employee::new;   // constructor taking a String
```

### 4. Stream API basics

A stream is a sequence of elements that supports a pipeline of operations. It does not store data and does not change its source.

**A pipeline has three parts**: a source (collection, array, `Stream.of`, file lines), zero or more intermediate operations, and one terminal operation.

```java
List<String> result = employees.stream()            // source
    .filter(e -> e.getDept().equals("IT"))           // intermediate
    .map(Employee::getName)                          // intermediate
    .sorted()                                        // intermediate
    .collect(Collectors.toList());                   // terminal
```

#### Key characteristics

- **Lazy**: intermediate operations run only when a terminal operation is called.
- **One-time use**: a stream cannot be reused after a terminal operation (`IllegalStateException`).
- **Short-circuiting**: `findFirst`, `anyMatch`, `limit` can stop early without processing every element.
- **Internal iteration**: the library controls the loop, which allows optimizations and parallelism.
- Creating streams: `list.stream()`, `Arrays.stream(arr)`, `Stream.of(a, b)`, `IntStream.range(0, 10)`, `Stream.iterate(1, n -> n * 2)`, `Stream.generate(Math::random)`, `Files.lines(path)`.

### 5. Intermediate vs terminal operations

| Intermediate (return a Stream, lazy) | Terminal (produce a result, trigger execution) |
|---|---|
| filter, map, flatMap | collect, toArray |
| distinct, sorted | forEach, forEachOrdered |
| limit, skip | reduce, count, sum (IntStream) |
| peek | min, max, average |
| mapToInt, boxed | anyMatch, allMatch, noneMatch |
|  | findFirst, findAny |

- **Stateless** intermediate operations (`filter`, `map`) handle each element independently. **Stateful** ones (`sorted`, `distinct`) must see many elements first.

```java
// Laziness: nothing is printed until a terminal operation runs
Stream<String> s = names.stream().peek(n -> System.out.println("Seen " + n));
s.count();  // now peek runs (may be skipped if the count is known; avoid side effects in peek)
int total = IntStream.rangeClosed(1, 5).reduce(0, Integer::sum);   // 15
boolean anyRich = employees.stream().anyMatch(e -> e.getSalary() > 100000);
Optional<Employee> youngest = employees.stream().min(Comparator.comparing(Employee::getAge));
```

### 6. map vs flatMap

- `map` transforms each element into exactly **one** new element: Stream&lt;T&gt; to Stream&lt;R&gt;.
- `flatMap` transforms each element into a **stream of elements** and flattens all of them into one stream: Stream&lt;List&lt;T&gt;&gt; to Stream&lt;T&gt;.

```java
List<String> words = List.of("java", "spring");
words.stream().map(String::length).toList();             // [4, 6]
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4));
List<Integer> flat = nested.stream()
    .flatMap(List::stream)                               // [1, 2, 3, 4]
    .toList();
// All unique skills of all employees
Set<String> skills = employees.stream()
    .flatMap(e -> e.getSkills().stream())
    .collect(Collectors.toSet());
// Unique characters of words
List<String> chars = words.stream()
    .flatMap(w -> Arrays.stream(w.split("")))
    .distinct().toList();
```

> Interview tip: With Optional, `map` would give `Optional<Optional<T>>` when the function itself returns an Optional; `flatMap` avoids that nesting. Same idea as streams.

### 7. Collectors

`Collectors` provides ready-made reduction operations for `collect()`.

| Collector | Result |
|---|---|
| toList(), toSet() | List, Set |
| toMap(keyFn, valueFn) | Map (throws on duplicate keys unless you pass a merge function) |
| joining(", ", "[", "]") | One String |
| groupingBy(classifier) | Map&lt;K, List&lt;T&gt;&gt; |
| groupingBy(classifier, downstream) | Map&lt;K, result of downstream&gt; |
| partitioningBy(predicate) | Map&lt;Boolean, List&lt;T&gt;&gt; (always two keys) |
| counting(), summingInt(), averagingDouble() | Count, sum, average |
| maxBy(), minBy() | Optional of the max/min |
| mapping(fn, downstream) | Transform before collecting |
| summarizingInt() | count, sum, min, avg, max in one object |
| collectingAndThen(c, fn) | Apply a final transformation |

```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept));
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept, Collectors.counting()));
Map<String, Set<String>> namesByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept,
             TreeMap::new,                                         // sorted keys
             Collectors.mapping(Employee::getName, Collectors.toSet())));
Map<Boolean, List<Employee>> seniors = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getExperience() >= 5));
Map<Integer, String> idToName = employees.stream()
    .collect(Collectors.toMap(Employee::getId, Employee::getName,
             (a, b) -> a,                                          // keep first on duplicate key
             LinkedHashMap::new));
IntSummaryStatistics stats = employees.stream()
    .collect(Collectors.summarizingInt(Employee::getAge));
```

### 8. Parallel streams

A parallel stream splits the data into chunks and processes them on multiple threads of the common **ForkJoinPool** (size = CPU cores - 1).

```java
long count = bigList.parallelStream().filter(this::isPrime).count();
// or: list.stream().parallel()
```

**Use parallel streams when**: the data set is large, the work per element is CPU-heavy, operations are stateless and independent, and the source splits well (ArrayList, arrays, IntStream.range).

**Avoid them when**:

- The work is I/O or blocking (it blocks the shared common pool used by the whole JVM).
- The data set is small (thread overhead is bigger than the gain).
- The source splits badly (LinkedList, Stream.iterate).
- You change shared mutable state (race conditions). Use `collect`, never `forEach` that adds to an outside list.
- Order matters: `forEach` on a parallel stream is unordered; use `forEachOrdered` if needed.

```java
// WRONG: ArrayList is not thread-safe
List<Integer> out = new ArrayList<>();
nums.parallelStream().map(n -> n * 2).forEach(out::add);
// RIGHT
List<Integer> out2 = nums.parallelStream().map(n -> n * 2).toList();
```

> Interview tip: Measure before using parallel streams. In web applications they are usually a bad idea because all requests share one common pool.

### 9. Optional

`Optional<T>` is a container that holds either a value or nothing. It makes "no result" explicit in a method's return type and helps avoid NullPointerException.

```java
Optional<String> a = Optional.of("java");         // value must be non-null
Optional<String> b = Optional.ofNullable(name);    // may be null
Optional<String> c = Optional.empty();
String city = userRepo.findById(id)                // Optional<User>
    .map(User::getAddress)
    .map(Address::getCity)
    .filter(cityName -> !cityName.isBlank())
    .orElse("Unknown");
User user = userRepo.findById(id)
    .orElseThrow(() -> new UserNotFoundException(id));
userRepo.findById(id).ifPresent(u -> sendEmail(u));
```

- `orElse(value)` always evaluates its argument; `orElseGet(supplier)` evaluates only when empty. Use orElseGet for expensive defaults.
- `map` transforms the value; `flatMap` is for functions that already return Optional.

#### Best practices

- Use Optional as a **return type** only. Do not use it for fields, method parameters or in collections.
- Never call `get()` without checking; prefer `orElse`, `orElseThrow`, `ifPresent`.
- Never return `null` from a method whose return type is Optional.

### 10. Default and static methods in interfaces

Before Java 8, adding a method to an interface broke every class that implemented it. **Default methods** have a body, so existing implementations inherit them automatically. This is how `forEach`, `stream()` and `removeIf` were added to Collection without breaking old code.

```java
interface Vehicle {
    void drive();                                      // abstract
    default void honk() { System.out.println("Beep"); } // default: inherited, can be overridden
    static Vehicle electric() { return new ElectricCar(); } // static: called on the interface
}
Vehicle.electric().honk();
```

- Static interface methods are called with the interface name (`Comparator.naturalOrder()`), are not inherited by implementing classes, and cannot be overridden.
- Default methods cannot override `Object` methods such as `equals`, `hashCode` or `toString`.

### 11. The diamond problem with default methods

If a class implements two interfaces that both have the same default method, the compiler cannot choose, so the class **must override** the method. Inside, it can call a specific parent with `InterfaceName.super.method()`.

```java
interface Camera { default String start() { return "Camera on"; } }
interface Phone  { default String start() { return "Phone on"; } }
class SmartPhone implements Camera, Phone {
    @Override
    public String start() {
        return Phone.super.start() + " + " + Camera.super.start();
    }
}
```

#### Resolution rules

- A method in the class (or its superclass) always wins over interface defaults.
- A more specific interface wins: if B extends A and both define the method, B's version is used.
- Otherwise the class must override it explicitly.

### 12. New Date and Time API (java.time)

The old `java.util.Date` and `Calendar` were mutable, not thread-safe, had 0-based months and confusing APIs. Java 8 added `java.time`, whose classes are **immutable and thread-safe**.

| Class | Represents |
|---|---|
| LocalDate | A date without time: 2026-12-20 |
| LocalTime | A time without date: 10:30 |
| LocalDateTime | Date and time without time zone |
| ZonedDateTime | Date and time with a time zone |
| Instant | A point on the timeline (UTC), for timestamps |
| Duration | Time-based amount (hours, seconds) |
| Period | Date-based amount (years, months, days) |
| DateTimeFormatter | Formatting and parsing (thread-safe, unlike SimpleDateFormat) |

```java
LocalDate today = LocalDate.now();
LocalDate joining = LocalDate.of(2022, 6, 15);
Period exp = Period.between(joining, today);           // years, months, days
LocalDate nextWeek = today.plusWeeks(1);               // returns a NEW object
boolean leap = today.isLeapYear();
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm");
String text = LocalDateTime.now().format(fmt);
LocalDate parsed = LocalDate.parse("2026-12-20");
ZonedDateTime india = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
Duration callTime = Duration.between(startInstant, Instant.now());
```

> Interview tip: Store timestamps as `Instant` (UTC) in the database and convert to the user's zone only for display.

### 13. CompletableFuture

`Future` (Java 5) could only block with `get()`. `CompletableFuture` lets you run tasks asynchronously, **chain** steps, **combine** results and handle errors without blocking.

```java
ExecutorService pool = Executors.newFixedThreadPool(10);
CompletableFuture<User> userF =
    CompletableFuture.supplyAsync(() -> userService.getUser(id), pool);
CompletableFuture<List<Order>> ordersF =
    CompletableFuture.supplyAsync(() -> orderService.getOrders(id), pool);
CompletableFuture<Dashboard> dashboard = userF
    .thenCombine(ordersF, Dashboard::new)              // both results, run in parallel
    .thenApply(d -> d.withRecommendations())           // transform
    .exceptionally(ex -> Dashboard.empty());           // fallback on any error
Dashboard result = dashboard.join();                   // wait only at the end
```

| Method | Purpose |
|---|---|
| supplyAsync / runAsync | Start a task that returns / does not return a value |
| thenApply | Transform the result (like map) |
| thenCompose | Chain another async call that returns a CompletableFuture (like flatMap) |
| thenCombine | Combine two independent futures |
| thenAccept / thenRun | Consume the result / run an action |
| allOf / anyOf | Wait for all / the first of many futures |
| exceptionally / handle | Recover from errors / handle result or error |
| orTimeout / completeOnTimeout (Java 9) | Timeouts |

- Without an executor argument, async methods use the common ForkJoinPool. For I/O calls, pass your own executor.
- `join()` throws an unchecked `CompletionException`; `get()` throws checked exceptions.

### 14. New Map methods, forEach and removeIf

Java 8 added default methods to Collection and Map that remove a lot of boilerplate.

```java
Map<String, Integer> stock = new HashMap<>();
stock.getOrDefault("pen", 0);                       // value or default
stock.putIfAbsent("pen", 10);                       // only if the key is missing
stock.computeIfAbsent("book", k -> loadFromDb(k));  // compute only if missing (great for caches)
stock.computeIfPresent("pen", (k, v) -> v - 1);     // update only if present
stock.merge("pen", 5, Integer::sum);                // add, or combine with the old value
Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent("IT", k -> new ArrayList<>()).add("Asha");   // multimap idiom
stock.forEach((item, qty) -> System.out.println(item + " = " + qty));
stock.replaceAll((k, v) -> v * 2);
List<String> names = new ArrayList<>(List.of("a", "", "b"));
names.removeIf(String::isEmpty);                    // no ConcurrentModificationException
names.replaceAll(String::toUpperCase);
names.forEach(System.out::println);
```

> Interview tip: Word frequency in one line: `words.forEach(w -> freq.merge(w, 1, Integer::sum));`

### 15. Metaspace replaces PermGen

Before Java 8, class metadata lived in **PermGen**, a fixed-size part of the heap. Applications that loaded many classes (or redeployed often on app servers) hit `OutOfMemoryError: PermGen space`.

- Java 8 removed PermGen and added **Metaspace**, which lives in **native memory** (outside the heap) and grows automatically by default.
- Interned Strings and static variables moved to the regular heap.
- Limit it with `-XX:MaxMetaspaceSize=256m`; otherwise a classloader leak can use all native memory (`OutOfMemoryError: Metaspace`).
- Flags `-XX:PermSize` and `-XX:MaxPermSize` no longer work.

| Point | PermGen (Java 7 and earlier) | Metaspace (Java 8+) |
|---|---|---|
| Location | Java heap | Native memory |
| Size | Fixed maximum | Grows dynamically (can be capped) |
| Common error | OutOfMemoryError: PermGen space | OutOfMemoryError: Metaspace |

### 16. StringJoiner, String.join and Base64

```java
String csv = String.join(", ", List.of("Java", "Spring", "SQL"));  // "Java, Spring, SQL"
StringJoiner sj = new StringJoiner(", ", "[", "]");
sj.add("Java").add("Spring");
sj.toString();                                                     // "[Java, Spring]"
sj.setEmptyValue("EMPTY");                                         // shown when nothing was added
// Base64 (java.util.Base64) replaced unofficial sun.misc classes
String encoded = Base64.getEncoder().encodeToString("devllabs".getBytes(StandardCharsets.UTF_8));
String decoded = new String(Base64.getDecoder().decode(encoded), StandardCharsets.UTF_8);
String urlSafe = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes); // used in JWT
```

- `Collectors.joining()` uses StringJoiner internally.
- Base64 is **encoding, not encryption**: anyone can decode it.

## Java 11 (with Java 9 and 10)

### 1. Immutable collection factories: List.of, Set.of, Map.of (Java 9)

Java 9 added one-line factory methods that create **unmodifiable** collections.

```java
List<String> langs = List.of("Java", "Kotlin", "Scala");
Set<Integer> primes = Set.of(2, 3, 5, 7);
Map<String, Integer> ports = Map.of("http", 80, "https", 443);   // up to 10 pairs
Map<String, Integer> big = Map.ofEntries(
    Map.entry("mysql", 3306), Map.entry("redis", 6379));
```

- Any change (`add`, `remove`, `put`) throws `UnsupportedOperationException`.
- **Nulls are not allowed** (NullPointerException), and duplicate elements in Set.of or duplicate keys in Map.of throw `IllegalArgumentException`.
- Iteration order of Set.of and Map.of is not defined and can change between runs.

| Point | Arrays.asList | Collections.unmodifiableList | List.of |
|---|---|---|---|
| Change size (add/remove) | No | No | No |
| Change elements (set) | Yes | No | No |
| Nulls | Allowed | Allowed | Not allowed |
| Backed by original data | Yes (the array) | Yes (a view; original changes show) | No (independent) |

### 2. List.copyOf and unmodifiable collectors (Java 10)

- `List.copyOf(collection)`, `Set.copyOf()`, `Map.copyOf()` create an unmodifiable **copy**. If the input is already an unmodifiable collection from these factories, the same object is returned (no copy).
- Collectors added: `Collectors.toUnmodifiableList()`, `toUnmodifiableSet()`, `toUnmodifiableMap()`.

```java
public final class Team {
    private final List<String> members;
    public Team(List<String> members) {
        this.members = List.copyOf(members);   // defensive copy for an immutable class
    }
}
List<String> names = employees.stream()
    .map(Employee::getName)
    .collect(Collectors.toUnmodifiableList());
```

> Interview tip: `Collections.unmodifiableList(list)` is a **view**: if someone changes the original list, the view changes too. `List.copyOf` is a real copy.

### 3. Private methods in interfaces (Java 9)

Default methods often share logic. Java 9 allows `private` (and `private static`) methods in interfaces so that shared code is not exposed to implementing classes.

```java
interface ReportGenerator {
    default String pdf(String data)  { return header() + "PDF:" + data; }
    default String html(String data) { return header() + "HTML:" + data; }
    private String header() {                 // helper, not visible outside
        return "Report generated at " + LocalDateTime.now() + "\n";
    }
    private static String sanitize(String s) { return s.strip(); }
}
```

**Interface method types by version**: abstract (always), default and static (Java 8), private and private static (Java 9).

### 4. Module system, JPMS (Java 9)

Project Jigsaw split the JDK into about 70 modules and let applications define their own. A module is a named group of packages with a `module-info.java` file that states what it **needs** and what it **exposes**.

```java
// module-info.java
module com.devllabs.orders {
    requires java.sql;                        // depends on another module
    requires transitive com.devllabs.common;  // consumers get this dependency too
    exports com.devllabs.orders.api;          // only this package is public
    opens com.devllabs.orders.model to com.fasterxml.jackson.databind; // reflection access
    uses com.devllabs.orders.spi.PaymentProvider;   // service loading
}
```

#### Benefits

- **Strong encapsulation**: public classes in non-exported packages are not accessible from other modules.
- **Reliable configuration**: missing modules are detected at startup instead of a `ClassNotFoundException` at runtime.
- **Smaller runtimes**: `jlink` builds a custom JRE with only the modules you need (useful for small Docker images).
- Code without `module-info.java` still runs on the classpath (the "unnamed module"), which is why most Spring Boot apps do not use modules.

### 5. JShell (Java 9)

JShell is Java's **REPL** (Read-Eval-Print Loop). Run `jshell` and type Java statements to see results instantly, with no class, no main method and no compile step.

```bash
$ jshell
jshell> var list = List.of(3, 1, 2)
list ==> [3, 1, 2]
jshell> list.stream().sorted().toList()
$2 ==> [1, 2, 3]
jshell> /vars      // list variables     /methods, /imports, /exit
```

- Useful for learning, testing an API quickly and trying out stream expressions.

### 6. Stream API additions (Java 9)

```java
// takeWhile: take elements WHILE the condition is true, stop at the first false
Stream.of(2, 4, 6, 7, 8).takeWhile(n -> n % 2 == 0).toList();   // [2, 4, 6]
// dropWhile: skip elements WHILE the condition is true, then keep the rest
Stream.of(2, 4, 6, 7, 8).dropWhile(n -> n % 2 == 0).toList();   // [7, 8]
// iterate with a condition (like a for loop)
Stream.iterate(1, n -> n <= 100, n -> n * 2).toList();          // [1, 2, 4, ..., 64]
// ofNullable: empty stream for null instead of NPE
Stream.ofNullable(user.getNickname()).count();                  // 0 if null
```

- `takeWhile` differs from `filter`: filter checks every element, takeWhile stops at the first failure. Use it on ordered (e.g. sorted) data.

### 7. Optional additions (Java 9, 10, 11)

| Method | Version | Purpose |
|---|---|---|
| ifPresentOrElse(action, emptyAction) | 9 | Do one thing if present, another if empty |
| or(supplier) | 9 | Fall back to another Optional |
| stream() | 9 | Turn Optional into a 0- or 1-element stream |
| orElseThrow() | 10 | Same as get(), but with a clear name (throws NoSuchElementException) |
| isEmpty() | 11 | Opposite of isPresent() |

```java
repo.findById(id).ifPresentOrElse(
    u -> log.info("Found {}", u.getName()),
    () -> log.warn("User {} not found", id));
Optional<User> user = cache.get(id).or(() -> repo.findById(id));   // cache, then DB
List<String> emails = ids.stream()
    .map(repo::findById)          // Stream<Optional<User>>
    .flatMap(Optional::stream)    // drop empties
    .map(User::getEmail)
    .toList();
```

### 8. try-with-resources improvement (Java 9)

In Java 7 and 8, the resource had to be declared inside the `try (...)`. From Java 9 you can use an existing variable if it is **final or effectively final**.

```java
// Java 7/8
BufferedReader br = new BufferedReader(new FileReader(path));
try (BufferedReader r = br) { ... }
// Java 9+
BufferedReader br = new BufferedReader(new FileReader(path));
try (br) {
    return br.readLine();
}
```

Other Java 9 small additions: diamond operator `<>` with anonymous classes, `@SafeVarargs` on private methods, and the underscore `_` is no longer a valid identifier.

### 9. G1 as the default garbage collector (Java 9)

Java 9 made **G1 (Garbage-First)** the default GC, replacing the Parallel GC on server machines.

- G1 divides the heap into many equal-sized **regions** (1 to 32 MB). Each region can act as Eden, Survivor or Old.
- It collects the regions with the most garbage first (hence the name) and tries to meet a **pause-time goal** (`-XX:MaxGCPauseMillis=200` by default).
- It does most marking work concurrently with the application and compacts as it goes, which reduces fragmentation.
- Huge objects (more than half a region) go into special "humongous" regions.
- Best for heaps from a few GB upward where predictable pauses matter (typical backend services).

### 10. var: local variable type inference (Java 10)

`var` lets the compiler infer the type of a **local variable** from its initializer. Java is still statically typed: the type is fixed at compile time.

```java
var list = new ArrayList<String>();          // ArrayList<String>
var map = new HashMap<String, List<Order>>();
for (var entry : map.entrySet()) { ... }
try (var reader = Files.newBufferedReader(path)) { ... }
```

#### Where var is NOT allowed

- Fields, method parameters and return types.
- Without an initializer (`var x;`) or with `null` (`var x = null;`).
- Array initializers (`var arr = {1, 2};`) and lambdas without a target type (`var f = () -> 1;`).

**Good practice**: use var when the type is obvious from the right side. Avoid it when it hides important type information (`var result = service.process();`).

- `var` is a reserved type name, not a keyword, so a variable can still be called `var`.
- Watch out: `var list = new ArrayList<>();` infers `ArrayList<Object>`.

### 11. New HTTP Client API (Java 11)

`java.net.http.HttpClient` replaces the old, hard-to-use `HttpURLConnection`. It supports HTTP/1.1 and **HTTP/2**, WebSockets, and both **synchronous and asynchronous** requests.

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(5))
    .version(HttpClient.Version.HTTP_2)
    .build();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users/1"))
    .header("Accept", "application/json")
    .timeout(Duration.ofSeconds(10))
    .GET()
    .build();
// Synchronous
HttpResponse<String> res = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(res.statusCode() + " " + res.body());
// Asynchronous
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
      .thenApply(HttpResponse::body)
      .thenAccept(System.out::println);
// POST with JSON
HttpRequest post = HttpRequest.newBuilder(URI.create("https://api.example.com/users"))
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString("{\"name\":\"Asha\"}"))
    .build();
```

> Interview tip: In Spring Boot you usually use RestClient, WebClient or Feign, but this is the JDK's built-in option with no extra dependency.

### 12. New String methods (Java 11)

| Method | What it does |
|---|---|
| isBlank() | true if empty or only whitespace |
| strip() | Removes leading and trailing whitespace (Unicode-aware) |
| stripLeading() / stripTrailing() | Only one side |
| lines() | Stream of lines (splits on \n, \r, \r\n) |
| repeat(n) | Repeats the string n times |

```java
"   ".isBlank();                 // true   ("   ".isEmpty() is false)
"  hi  ".strip();                // "hi"
"\u2003hi\u2003".trim();         // trim() does NOT remove this Unicode space
"\u2003hi\u2003".strip();        // "hi"
"a\nb\nc".lines().count();       // 3
"-".repeat(20);                  // "--------------------"
```

- `trim()` removes only characters with code &lt;= U+0020; `strip()` uses `Character.isWhitespace()` and handles all Unicode whitespace.

### 13. Files.readString and writeString (Java 11)

```java
Path path = Path.of("notes.txt");                  // Path.of is also new in Java 11
Files.writeString(path, "Hello Java 11");          // UTF-8 by default
String content = Files.readString(path);
Files.writeString(path, "\nMore", StandardOpenOption.APPEND);
```

- Before Java 11 you needed `new String(Files.readAllBytes(path), StandardCharsets.UTF_8)`.
- `readString` loads the whole file into memory; for large files use `Files.lines(path)` (a lazy stream).
- Java 12 added `Files.mismatch()` (see Java 17 section).

### 14. var in lambda parameters (Java 11)

Lambda parameters could already be inferred. Java 11 allows `var` there so that you can add **annotations** or modifiers to inferred parameters.

```java
BiFunction<Integer, Integer, Integer> add = (var a, var b) -> a + b;
list.forEach((@NonNull var item) -> process(item));   // annotation needs a type, var provides it
```

- All parameters must use var, or none: `(var a, b)` and `(var a, String b)` are not allowed.

### 15. Predicate.not (Java 11)

A static method that negates a predicate, mainly so you can use method references for "not" conditions.

```java
// Before
lines.stream().filter(s -> !s.isBlank()).toList();
// Java 11
lines.stream().filter(Predicate.not(String::isBlank)).toList();
// with static import
lines.stream().filter(not(String::isBlank)).toList();
```

### 16. Optional.isEmpty (Java 11)

```java
Optional<User> user = repo.findByEmail(email);
if (user.isEmpty()) {                         // clearer than !user.isPresent()
    throw new UserNotFoundException(email);
}
```

Also in Java 11: `Collection.toArray(IntFunction)`, e.g. `list.toArray(String[]::new)`.

### 17. Running single-file programs (Java 11)

You can run a single `.java` file directly; the JVM compiles it in memory.

```bash
$ java HelloWorld.java          # no javac step, no .class file
$ java Script.java arg1 arg2
```

- Only for a single source file (it can contain several classes; the first top-level class must have main).
- On Linux/macOS you can even add a shebang (`#!/usr/bin/java --source 11`) and run Java files like scripts.
- Great for learning, small utilities and quick tests.

### 18. ZGC and Epsilon GC (Java 11, experimental)

#### ZGC (Z Garbage Collector)

- A scalable, **low-latency** GC: pause times under 10 ms (later under 1 ms), regardless of heap size (works with multi-terabyte heaps).
- Does almost all work concurrently using coloured pointers and load barriers.
- Experimental in Java 11 (`-XX:+UnlockExperimentalVMOptions -XX:+UseZGC`), **production-ready in Java 15**, generational in Java 21.

#### Epsilon GC

- A **no-op** GC: it allocates memory but never frees it. When the heap is full, the JVM stops.
- Used for performance testing (to measure GC overhead), very short-lived jobs and memory-pressure tests. Enable with `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC`.

| GC | Best for |
|---|---|
| Serial | Small heaps, single CPU |
| Parallel | Maximum throughput, batch jobs |
| G1 (default) | Balanced throughput and predictable pauses |
| ZGC / Shenandoah | Very low pause times, large heaps |
| Epsilon | Testing only |

### 19. Removed and deprecated modules (Java 11)

Java 11 removed several Java EE and old modules from the JDK (JEP 320):

- **JAXB** (java.xml.bind), **JAX-WS** (java.xml.ws), **JAF** (java.activation), Common Annotations (java.xml.ws.annotation), **CORBA** and JTA.
- **JavaFX** was also unbundled and is now a separate project (OpenJFX).
- **Nashorn** JavaScript engine was deprecated (removed in Java 15). Applets and Java Web Start were removed.

**Impact on migration from Java 8**: code using JAXB or JAX-WS compiles on Java 8 but fails on 11 with `ClassNotFoundException`. Fix it by adding the libraries as Maven dependencies (e.g. `jakarta.xml.bind-api` with an implementation).

> Interview tip: "What problems did you face migrating from Java 8 to 11?" Missing JAXB dependencies, illegal reflective access warnings, older library versions (Lombok, Mockito, ASM) that needed upgrading, and the removed `sun.misc` internals.

### 20. Why Java 11 mattered

- First **LTS** (Long-Term Support) release after Java 8, under the new 6-month release cadence started in Java 9.
- Oracle JDK licensing changed for commercial use, so many companies switched to OpenJDK builds (Eclipse Temurin, Amazon Corretto).
- Brought together Java 9 and 10 features (modules, var, collection factories) in one supported version.

**LTS versions**: 8, 11, 17, 21, 25. Most companies upgrade only between LTS versions.

## Java 17 (with Java 12 to 16)

### 1. Switch expressions (Java 14)

Switch can now **return a value** and use the arrow (`->`) form, which has **no fall-through** and needs no `break`.

```java
// Old switch statement: verbose and error-prone (forgotten break)
String type;
switch (day) {
    case SATURDAY:
    case SUNDAY:
        type = "Weekend";
        break;
    default:
        type = "Weekday";
}
// Switch expression (Java 14)
String type = switch (day) {
    case SATURDAY, SUNDAY -> "Weekend";     // multiple labels with a comma
    case MONDAY -> "Start of week";
    default -> "Weekday";
};
```

- A switch expression must be **exhaustive**: every possible value must be covered (default, or all enum constants).
- With enums, if all constants are listed, `default` is not needed, and the compiler warns you when a new constant is added.
- Arrow cases can have a block in braces.

### 2. yield in switch (Java 14)

When an arrow case needs several statements, use a block and return the value with `yield`.

```java
int bonus = switch (rating) {
    case 5 -> 20;
    case 4 -> 10;
    case 3 -> {
        log.info("Average rating");
        yield 5;                              // returns a value from the block
    }
    default -> 0;
};
// yield also works with the old colon syntax in a switch expression
int days = switch (month) {
    case FEBRUARY: yield isLeap ? 29 : 28;
    case APRIL, JUNE, SEPTEMBER, NOVEMBER: yield 30;
    default: yield 31;
};
```

> Interview tip: `return` inside a switch expression is not allowed (it would exit the method). `yield` returns from the switch only.

### 3. Text blocks (Java 15)

A text block is a multi-line string literal between triple quotes `"""`. No more `\n` and `+` for JSON, SQL or HTML.

```java
String json = """
    {
      "name": "Asha",
      "role": "Backend Engineer"
    }
    """;
String sql = """
    SELECT e.name, d.name
    FROM employee e
    JOIN department d ON e.dept_id = d.id
    WHERE e.salary > ?
    """;
```

- The opening `"""` must be followed by a line break.
- Common indentation is removed automatically (based on the least-indented line, including the closing `"""`).
- `\` at the end of a line joins it with the next line (no newline). `\s` keeps a trailing space.
- Use `formatted()` (Java 15) to insert values: `"""Hello %s""".formatted(name)`.

### 4. Records (Java 16)

A record is a concise, **immutable data carrier**. The compiler generates the constructor, accessor methods, `equals()`, `hashCode()` and `toString()`.

```java
public record Employee(String name, String dept, double salary) {}
Employee e = new Employee("Asha", "IT", 90000);
e.name();          // accessor: name(), not getName()
e.toString();      // Employee[name=Asha, dept=IT, salary=90000.0]
e.equals(new Employee("Asha", "IT", 90000));   // true: compares all fields
```

#### Rules

- Fields are `private final`; there are no setters. The record class is implicitly `final` and extends `java.lang.Record`, so it cannot extend another class.
- It **can** implement interfaces, have static fields and methods, instance methods and nested types.
- It **cannot** declare extra instance fields.
- Records are shallowly immutable: a `List` field can still be changed unless you copy it.

**Common uses**: DTOs, API request and response objects, keys in maps, results of queries, events.

```java
public record OrderResponse(Long id, String status, List<String> items) {
    public OrderResponse {
        items = List.copyOf(items);   // make the list immutable too
    }
    public boolean isPaid() { return "PAID".equals(status); }   // extra method
    public static OrderResponse empty() { return new OrderResponse(0L, "NONE", List.of()); }
}
```

### 5. Record compact constructor

A **compact canonical constructor** has no parameter list. It runs before the fields are assigned, so it is the place for validation and normalization. Fields are assigned automatically after it.

```java
public record Money(BigDecimal amount, String currency) {
    public Money {                                         // compact constructor
        Objects.requireNonNull(amount, "amount is required");
        if (amount.signum() < 0) throw new IllegalArgumentException("Negative amount");
        currency = currency.toUpperCase();                 // normalize the parameter
    }
    public Money(BigDecimal amount) {                      // extra constructor
        this(amount, "INR");                               // must call the canonical one
    }
}
```

- You may also write the full canonical constructor with parameters, but then you must assign every field yourself.
- Records work with Jackson (JSON) and as Spring `@ConfigurationProperties`. They are **not suitable as JPA entities** (entities need a no-arg constructor, mutable state and proxies).

### 6. Records vs Lombok @Data

| Point | record | Lombok @Data |
|---|---|---|
| Part of Java | Yes (no dependency) | No (annotation processor library) |
| Mutability | Immutable (final fields, no setters) | Mutable (getters and setters) |
| Accessor names | name() | getName() |
| Inheritance | Cannot extend a class | Can extend classes |
| JPA entity | Not suitable | Often used (with care) |
| Builder | Not built in | @Builder available |
| Best for | DTOs, value objects, events | Entities, mutable beans |

> Interview tip: For immutable Lombok classes use `@Value`, which is the closest match to a record. Prefer records for new DTOs in Java 17+ projects.

### 7. Pattern matching for instanceof (Java 16)

Checking a type and then casting used to need two steps. Now the check and the cast happen together and create a **pattern variable**.

```java
// Before
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
// Java 16
if (obj instanceof String s) {
    System.out.println(s.length());
}
// Combined with a condition
if (obj instanceof String s && s.length() > 5) { ... }
// Flow scoping: s is available after the if when the negative branch exits
if (!(obj instanceof String s)) {
    return;
}
System.out.println(s.toUpperCase());
```

- Much cleaner `equals()` implementations: `return o instanceof Point p && x == p.x && y == p.y;`
- `||` does not work with pattern variables (`obj instanceof String s || s.isEmpty()` will not compile) because s might not be assigned.

### 8. Sealed classes (Java 17)

A sealed class or interface **restricts which classes may extend or implement it**, using `permits`.

```java
public sealed class Payment permits CardPayment, UpiPayment, WalletPayment {}
public final class CardPayment extends Payment {}         // cannot be extended further
public sealed class UpiPayment extends Payment permits UpiAutopay {}  // sealed again
public non-sealed class WalletPayment extends Payment {}   // open again to anyone
```

#### Rules

- Every permitted subclass must be `final`, `sealed` or `non-sealed`.
- Permitted subclasses must be in the same module (or, without modules, the same package).
- If all subclasses are in the same file, `permits` can be left out.

#### Why it matters

- You model a **closed set of types** (like an enum, but each type can carry different data).
- The compiler knows all subtypes, so a switch over a sealed type can be **exhaustive without a default** (fully useful with pattern matching for switch in Java 21).
- Library authors can stop others from adding unexpected implementations.

### 9. Sealed interfaces

Interfaces can be sealed too, and records (which are implicitly final) are perfect implementations. This combination is called an **algebraic data type**.

```java
public sealed interface Shape permits Circle, Square, Rectangle {}
public record Circle(double radius) implements Shape {}
public record Square(double side) implements Shape {}
public record Rectangle(double w, double h) implements Shape {}
// Java 21: exhaustive switch, no default needed
double area(Shape s) {
    return switch (s) {
        case Circle c    -> Math.PI * c.radius() * c.radius();
        case Square sq   -> sq.side() * sq.side();
        case Rectangle r -> r.w() * r.h();
    };
}
```

Real examples: API results (`Success`, `Failure`), payment states, AST nodes, domain events.

### 10. Helpful NullPointerExceptions (Java 14)

Before, an NPE message only gave a line number, so in `a.getB().getC().getName()` you could not tell which part was null. Since Java 14 (enabled by default from Java 15) the JVM explains exactly what was null.

```java
order.getCustomer().getAddress().getCity();
// Old: java.lang.NullPointerException
// New:
// java.lang.NullPointerException: Cannot invoke "Address.getCity()" because
// the return value of "Customer.getAddress()" is null
```

- It also works for arrays and fields: `Cannot load from int array because "arr" is null`.
- Saves a lot of time debugging production logs.

### 11. Stream.toList() (Java 16)

```java
List<String> names = employees.stream().map(Employee::getName).toList();
```

| Point | collect(Collectors.toList()) | Collectors.toUnmodifiableList() | stream.toList() |
|---|---|---|---|
| Modifiable | Yes (in practice an ArrayList, not guaranteed) | No | No |
| Nulls allowed | Yes | No (NPE) | Yes |
| Version | 8 | 10 | 16 |

> Interview tip: When replacing `collect(Collectors.toList())` with `toList()`, check that no code later adds to the list, or you will get UnsupportedOperationException.

### 12. Collectors.teeing (Java 12)

`teeing` sends every element to **two collectors** and then merges their results. It solves "compute two things in one pass".

```java
// Average = sum / count in one pass
double avg = Stream.of(10, 20, 30).collect(Collectors.teeing(
    Collectors.summingInt(i -> i),
    Collectors.counting(),
    (sum, count) -> (double) sum / count));
// Min and max salary employees together
record Range(Employee min, Employee max) {}
Range r = employees.stream().collect(Collectors.teeing(
    Collectors.minBy(Comparator.comparing(Employee::salary)),
    Collectors.maxBy(Comparator.comparing(Employee::salary)),
    (min, max) -> new Range(min.orElseThrow(), max.orElseThrow())));
```

### 13. String indent and transform (Java 12)

```java
"line1\nline2".indent(4);     // adds 4 spaces before each line (negative removes)
" hello ".transform(String::strip).transform(String::toUpperCase);  // "HELLO"
// transform applies any function to the string: useful for fluent chains
int length = "devllabs".transform(String::length);
```

Other String additions: `formatted()` (15), `stripIndent()` and `translateEscapes()` (15), `describeConstable()` (12).

### 14. Files.mismatch (Java 12)

Compares two files and returns the position of the first byte that differs, or `-1` if they are identical.

```java
long pos = Files.mismatch(Path.of("v1.json"), Path.of("v2.json"));
if (pos == -1L) System.out.println("Files are identical");
else System.out.println("First difference at byte " + pos);
```

### 15. Compact number formatting (Java 12)

Formats numbers in a short, human-friendly way, based on locale.

```java
NumberFormat shortFmt = NumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.SHORT);
shortFmt.format(1_000);         // "1K"
shortFmt.format(70_000);        // "70K"
shortFmt.format(2_500_000);     // "2M"
NumberFormat longFmt = NumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.LONG);
longFmt.format(70_000);         // "70 thousand"
```

Useful for dashboards and social counters (followers, views).

### 16. ZGC and Shenandoah ready for production (Java 15)

- Both are **concurrent, low-pause** garbage collectors that do marking, relocation and compaction while the application runs.
- **ZGC** (Oracle): pause times typically under 1 ms, heaps from MBs to many TBs. Enable with `-XX:+UseZGC`.
- **Shenandoah** (Red Hat): similar goals using Brooks forwarding pointers. Enable with `-XX:+UseShenandoahGC` (not in every JDK build).
- **Trade-off**: slightly lower throughput and more CPU usage than G1 in exchange for tiny pauses.
- Use them for latency-sensitive services (trading, real-time APIs) and very large heaps. G1 stays the default and is right for most services.

### 17. Strong encapsulation of JDK internals (Java 17)

Java 9 began hiding internal JDK classes (`sun.*`, `com.sun.*` internals) but allowed reflective access with warnings. In **Java 16 it was denied by default**, and **Java 17 removed the** `--illegal-access` **option** completely (JEP 403).

- Libraries that use deep reflection into JDK internals fail with `InaccessibleObjectException` unless upgraded.
- Temporary workaround: `--add-opens java.base/java.lang=ALL-UNNAMED`.
- `sun.misc.Unsafe` remains available (it is in the jdk.unsupported module) but is being phased out.

> Interview tip: This is a common Java 17 migration issue: old versions of Lombok, Mockito, Hibernate, Spring and ASM must be upgraded.

### 18. Enhanced pseudo-random number generators (Java 17)

A new `RandomGenerator` interface unifies `Random`, `ThreadLocalRandom` and `SplittableRandom`, and adds new algorithm families (LXM).

```java
RandomGenerator gen = RandomGenerator.of("L64X128MixRandom");
int dice = gen.nextInt(1, 7);                  // 1 to 6
RandomGenerator def = RandomGenerator.getDefault();
```

- For security (tokens, passwords) still use `SecureRandom`.
- For multi-threaded code, `ThreadLocalRandom.current()` avoids contention.

### 19. Deprecations in Java 17

- **Applet API** deprecated for removal (browsers dropped Java plugins long ago).
- **Security Manager** deprecated for removal (permanently disabled in Java 24).
- **RMI Activation** removed. The experimental AOT and JIT compilers (Graal-based) were removed from the JDK.
- Always-strict floating point semantics restored (`strictfp` is now redundant).

### 20. Why companies moved to Java 17

- **Spring Boot 3 and Spring Framework 6 require Java 17**, and moved from `javax.*` to `jakarta.*` packages. This alone pushed most companies to upgrade.
- LTS release with long support from all vendors.
- Developer productivity: records, switch expressions, text blocks, pattern matching and sealed classes.
- Better performance and GCs (G1 improvements, production ZGC), and helpful NPEs.

**Typical migration steps from Java 8/11**: upgrade build plugins and libraries (Lombok, Mockito, Hibernate, Jackson), fix removed APIs (JAXB), handle strong encapsulation (`--add-opens` temporarily), move to `jakarta.*` imports when upgrading Spring Boot, run the full test suite, and check GC and memory settings in performance tests.

## Java 21 (with Java 18 to 20)

### 1. Virtual threads (Java 21)

Virtual threads (Project Loom, JEP 444) are **lightweight threads managed by the JVM**, not the operating system. You can create millions of them cheaply.

**The problem they solve**: classic "thread-per-request" servers (Tomcat) use one OS thread per request. OS threads are expensive (about 1 MB stack each, slow to create and switch), so a server runs out of threads at a few hundred or thousand concurrent requests, even though most threads are just **waiting** on a database or HTTP call.

#### How they work

- Many virtual threads run on a small pool of OS threads called **carrier threads** (a ForkJoinPool, about one per CPU core).
- When a virtual thread hits a blocking call (JDBC, HTTP, `sleep`, a lock), the JVM **unmounts** it from the carrier and saves its stack to the heap. The carrier thread immediately runs another virtual thread.
- When the I/O completes, the virtual thread is **mounted** again on any carrier and continues.
- Result: you write simple blocking code, but get the scalability of async/reactive code.

```java
// Create and start a virtual thread
Thread vt = Thread.ofVirtual().name("worker-1").start(() -> callApi());
Thread.startVirtualThread(() -> System.out.println("Hello from a virtual thread"));
vt.isVirtual();   // true
```

### 2. Virtual threads vs platform threads

| Point | Platform thread | Virtual thread |
|---|---|---|
| Managed by | Operating system (1:1 with an OS thread) | JVM (many:few onto carrier threads) |
| Memory | About 1 MB stack, reserved upfront | A few KB, grows on the heap as needed |
| Creation cost | Expensive | Very cheap |
| How many | Thousands | Millions |
| Pooling | Should be pooled | Never pool: create one per task |
| Best for | CPU-heavy work | I/O-bound, blocking work (DB, HTTP, files) |
| Daemon | Configurable | Always daemon |

- Virtual threads do **not** make code run faster. They improve **throughput** (more concurrent requests), not latency of a single request.
- For CPU-heavy tasks there is no gain, because the number of CPU cores is still the limit.
- Avoid large `ThreadLocal` caches: with millions of threads they use a lot of memory. Prefer scoped values (see later).

### 3. Executors.newVirtualThreadPerTaskExecutor()

The easiest way to use virtual threads with existing ExecutorService code: every submitted task gets its own new virtual thread.

```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> results = new ArrayList<>();
    for (int i = 0; i < 10_000; i++) {
        int id = i;
        results.add(executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));      // blocking is fine
            return "Task " + id;
        }));
    }
    // 10,000 tasks finish in about 1 second, not 10,000 seconds
}   // ExecutorService is AutoCloseable since Java 19: close() waits for all tasks
```

- Do **not** put virtual threads in a fixed-size pool. To limit concurrency (e.g. max 50 DB calls), use a `Semaphore`, not a smaller pool.
- `ExecutorService` implements `AutoCloseable` (Java 19), so try-with-resources waits for tasks to finish.

### 4. Thread pinning

A virtual thread is **pinned** to its carrier thread when it cannot be unmounted during a blocking operation. The carrier is then blocked too, which removes the benefit.

#### Causes in Java 21

- Blocking inside a `synchronized` block or method.
- Blocking inside a native method or foreign function call.

```java
// Pins the carrier in Java 21 while waiting on the DB
public synchronized Order load(long id) { return jdbc.query(id); }
// Better on Java 21: ReentrantLock lets the virtual thread unmount
private final ReentrantLock lock = new ReentrantLock();
public Order load(long id) {
    lock.lock();
    try { return jdbc.query(id); }
    finally { lock.unlock(); }
}
```

- Detect pinning with `-Djdk.tracePinnedThreads=full` (Java 21) or JFR event `jdk.VirtualThreadPinned`.
- Short, non-blocking synchronized blocks are fine; the problem is long blocking I/O inside them.
- **Java 24 (JEP 491) fixed pinning for** `synchronized`, so this mainly matters on Java 21.

### 5. Virtual threads in Spring Boot

Spring Boot 3.2+ on Java 21 supports virtual threads with one property:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

- Tomcat (and Jetty) then handle each request on a virtual thread instead of a limited platform thread pool (default 200).
- `@Async` methods, `@Scheduled` tasks, Kafka and RabbitMQ listeners also use virtual threads.
- Traditional blocking code (Spring MVC, JDBC, RestClient, JPA) can now handle many more concurrent requests, often removing the need for WebFlux.

#### Watch out

- The DB **connection pool** (HikariCP, default 10) becomes the bottleneck: more threads waiting does not mean more DB capacity.
- Libraries that block inside `synchronized` can pin threads (check driver versions).
- Downstream services can be overloaded because you can now send far more requests: add rate limits or semaphores.

### 6. Pattern matching for switch (Java 21)

Switch can now match on **types** (not just constants), with automatic casting.

```java
static String describe(Object obj) {
    return switch (obj) {
        case null      -> "null value";                 // null can be handled directly
        case Integer i -> "Integer " + i;
        case Long l    -> "Long " + l;
        case String s  -> "String of length " + s.length();
        case int[] arr -> "Array of " + arr.length;
        default        -> "Something else: " + obj;
    };
}
```

- Before Java 21, `switch` on null threw NullPointerException; now you can add `case null` (otherwise it still throws).
- **Dominance**: a more general case cannot come before a more specific one (`case Object o` before `case` `String s` does not compile).
- With **sealed** types the switch can be exhaustive without `default`.
- Replaces long `if (x instanceof A a) ... else if (x instanceof B b) ...` chains and many uses of the Visitor pattern.

### 7. Record patterns (Java 21)

A record pattern **deconstructs** a record into its components directly in `instanceof` or `switch`.

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}
// instanceof with deconstruction
if (obj instanceof Point(int x, int y)) {
    System.out.println(x + y);                     // no p.x() calls needed
}
// Nested patterns
if (obj instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
    double length = Math.hypot(x2 - x1, y2 - y1);
}
// In switch with sealed types
sealed interface Result permits Success, Failure {}
record Success(String data) implements Result {}
record Failure(int code, String message) implements Result {}
String render(Result r) {
    return switch (r) {
        case Success(String data)            -> "OK: " + data;
        case Failure(int code, String msg)   -> "Error " + code + ": " + msg;
    };
}
```

- `var` can be used for components to infer their types.

### 8. Guarded patterns (when)

A `when` clause adds a condition to a case label.

```java
String classify(Object o) {
    return switch (o) {
        case Integer i when i < 0    -> "negative";
        case Integer i when i == 0   -> "zero";
        case Integer i               -> "positive";
        case String s when s.isBlank() -> "blank text";
        case String s                -> "text";
        default                      -> "unknown";
    };
}
record Order(double total, String country) {}
String shipping(Order order) {
    return switch (order) {
        case Order(var total, var country) when total > 5000 -> "Free shipping";
        case Order(var total, var country) when country.equals("IN") -> "Rs 49";
        case Order o -> "Rs 199";
    };
}
```

- Guarded cases must come before the unguarded case of the same type (dominance rule).

### 9. Sequenced collections (Java 21)

Before Java 21 there was no common way to get the first or last element: `list.get(0)`, `deque.getFirst()`, `sortedSet.first()`, `linkedHashSet.iterator().next()`, and no easy last element for LinkedHashSet. Java 21 adds three interfaces (JEP 431):

- `SequencedCollection` (List, Deque, LinkedHashSet, SortedSet)
- `SequencedSet`
- `SequencedMap` (LinkedHashMap, SortedMap/TreeMap)

These collections have a **defined encounter order** and share one API.

### 10. getFirst, getLast and reversed()

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
list.getFirst();         // "a"   (instead of list.get(0))
list.getLast();          // "c"   (instead of list.get(list.size() - 1))
list.addFirst("z");      // [z, a, b, c]
list.removeLast();       // [z, a, b]
list.reversed();         // reversed VIEW: [b, a, z] (no copy)
LinkedHashSet<Integer> set = new LinkedHashSet<>(List.of(1, 2, 3));
set.getLast();           // 3 (previously required iterating the whole set)
LinkedHashMap<String, Integer> map = new LinkedHashMap<>();
map.put("one", 1); map.put("two", 2);
map.firstEntry();        // one=1
map.lastEntry();         // two=2
map.pollFirstEntry();    // removes and returns one=1
map.putFirst("zero", 0); // inserts at the front
map.sequencedKeySet().reversed();
```

- `reversed()` returns a **view**: changes to it affect the original.
- On unmodifiable lists (`List.of`), `addFirst` throws UnsupportedOperationException; `getFirst()` on an empty list throws NoSuchElementException.

### 11. Generational ZGC (Java 21)

Most objects die young (the **weak generational hypothesis**). G1 already used generations, but ZGC treated the whole heap as one generation.

- Java 21 (JEP 439) splits ZGC into **young and old generations**, so it can collect young objects more often and cheaply.
- Benefits: lower CPU usage, less memory overhead and higher throughput, while keeping sub-millisecond pauses.
- Enable on Java 21: `-XX:+UseZGC -XX:+ZGenerational`. Generational mode became the default for ZGC in Java 23, and the old mode was removed in Java 24.
- G1 remains the default collector.

### 12. Structured concurrency (preview in Java 21)

Structured concurrency (JEP 453) treats a group of related subtasks running in different threads as **one unit of work**, with a clear start and end.

```java
// Preview API in Java 21 (needs --enable-preview); the API changed in later versions
Response handle(long userId) throws Exception {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        Subtask<User> user    = scope.fork(() -> findUser(userId));
        Subtask<List<Order>> orders = scope.fork(() -> fetchOrders(userId));
        scope.join().throwIfFailed();      // wait for both; throw if either failed
        return new Response(user.get(), orders.get());
    }
}
```

#### Why it is better than plain ExecutorService or CompletableFuture

- If one subtask fails, the others are **cancelled automatically** (no leaked threads still working).
- If the parent is interrupted, the subtasks are cancelled too.
- Thread dumps show the parent-child relationship, which makes debugging easier.
- Status: preview in Java 21 and still in preview in later versions (the API was redesigned in Java 25).

### 13. Scoped values (preview in Java 21)

Scoped values (JEP 446) share **immutable data** with all code called within a scope, including child threads, as a safer and cheaper alternative to `ThreadLocal`.

```java
private static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();
void handle(Request req) {
    ScopedValue.where(REQUEST_ID, req.id())
               .run(() -> service.process());     // value is available inside this call
}
void process() {
    log.info("Processing request {}", REQUEST_ID.get());
}
```

| Point | ThreadLocal | ScopedValue |
|---|---|---|
| Mutability | Can be set anytime | Immutable for the scope |
| Lifetime | Until removed (memory leaks if forgotten) | Ends automatically with the scope |
| Child threads | InheritableThreadLocal copies values (expensive) | Shared cheaply with structured concurrency |
| With millions of virtual threads | High memory cost | Lightweight |

- Status: preview in Java 21, **final in Java 25**.

### 14. Unnamed patterns and variables (preview in Java 21)

The underscore `_` marks a variable or pattern component you do not need (JEP 443, final in Java 22).

```java
// Unused variables
for (Order _ : orders) count++;
try { parse(input); } catch (NumberFormatException _) { return 0; }
map.forEach((_, value) -> total += value);
// Unused record components
if (obj instanceof Point(int x, _)) { ... }          // only need x
case Failure(_, String message) -> log(message);
```

- Makes code clearer and avoids "unused variable" warnings.

### 15. Simpler main method / unnamed classes (preview in Java 21)

Aimed at beginners and small programs (JEP 445). You can write a `main` method without a class declaration, without `public static` and without `String[] args`.

```java
// Hello.java (Java 21 with --enable-preview)
void main() {
    System.out.println("Hello, Java 21!");
}
```

- The feature evolved in later releases and is **final in Java 25** ("compact source files and instance main methods").
- Run it with `java --enable-preview --source 21 Hello.java` on Java 21.

### 16. String templates (preview, later withdrawn)

Java 21 previewed string templates (JEP 430) for safe string interpolation:

```java
// Preview syntax in Java 21 and 22 only
String msg = STR."Hello \{name}, your balance is \{balance}";
```

- After feedback, the feature was **withdrawn in Java 23** and is not part of Java today.
- Use `String.formatted()`, `String.format()`, `MessageFormat` or a `StringBuilder` instead.

> Interview tip: If asked about string interpolation in Java, say it was previewed in 21 and 22 and then removed. This shows you follow how features evolve.

### 17. UTF-8 by default (Java 18)

Before Java 18, the default charset depended on the operating system (UTF-8 on Linux and macOS, Windows-1252 and others on Windows). The same code could read a file correctly on Linux and produce garbled characters on Windows.

- JEP 400 made **UTF-8 the default charset** for standard APIs (`FileReader`, `FileWriter`, `InputStreamReader`, `Files` already used UTF-8) on all platforms.
- Console output still uses the native encoding (`System.out` via `stdout.encoding`).
- Restore the old behaviour with `-Dfile.encoding=COMPAT` if needed.

### 18. Simple web server: jwebserver (Java 18)

A minimal, command-line static file server (JEP 408) for testing and prototyping.

```bash
$ jwebserver                       # serves the current folder on http://127.0.0.1:8000
$ jwebserver -p 9000 -d /tmp/site  # custom port and directory
```

- Serves static files only, HTTP/1.1, no HTTPS. **Not for production.**
- Also available as an API: `SimpleFileServer.createFileServer(...)`.
- Java 18 also added `@snippet` for code examples in Javadoc (JEP 413).

### 19. Math.clamp, StringBuilder.repeat and other small additions

### (Java 21)

```java
int volume = Math.clamp(userInput, 0, 100);   // keeps a value within [0, 100]
StringBuilder sb = new StringBuilder();
sb.repeat("-", 30);                           // appends 30 dashes
sb.repeat('*', 5);
String s = "a,b;c";
s.splitWithDelimiters("[,;]", 0);             // [a, ",", b, ";", c]
"hello".indexOf('l', 0, 3);                   // search within a range
Character.isEmoji(cp);                        // emoji properties
```

Other Java 21 additions: Key Encapsulation Mechanism API (`javax.crypto.KEM`) for post-quantum-ready encryption, and the Vector and Foreign Function &amp; Memory APIs continued in preview (FFM became final in Java 22).

### 20. Finalization deprecated for removal (Java 18)

`Object.finalize()` was meant to clean up resources before an object is garbage collected. It has serious problems:

- No guarantee when (or if) it runs.
- It can resurrect objects, slows down GC and can cause memory leaks.
- Exceptions inside it are ignored.

JEP 421 deprecated finalization for removal. Test without it using `--finalization=disabled`.

#### Use instead

- **try-with-resources** with `AutoCloseable` for deterministic cleanup.
- `java.lang.ref.Cleaner` (Java 9) as a safety net for native resources.

> Interview tip: "Java 8 to 21 in one line each": 8 = functional programming (lambdas, streams); 11 = modern APIs and the first new LTS (var, HTTP Client); 17 = modern data modelling (records, sealed, switch expressions); 21 = scalable concurrency and pattern matching (virtual threads, record patterns).

## Stream Coding Questions

### Setup used in all examples

Every answer below uses this record and sample data. Practise writing each answer from memory, then explain it line by line, as interviewers ask you to.

```java
record Employee(int id, String name, String dept, double salary, int age, List<String> skills) {}
List<Employee> employees = List.of(
    new Employee(1, "Asha",  "IT",      95000, 29, List.of("Java", "Spring")),
    new Employee(2, "Ravi",  "IT",      72000, 34, List.of("Java", "Kafka")),
    new Employee(3, "Neha",  "HR",      55000, 41, List.of("Excel")),
    new Employee(4, "Arjun", "Finance", 88000, 38, List.of("SQL", "Excel")),
    new Employee(5, "Meera", "IT",      95000, 26, List.of("React", "Java")),
    new Employee(6, "Kabir", "Finance", 61000, 31, List.of("SQL")));
List<Integer> nums = List.of(5, 3, 8, 3, 9, 1, 8, 10, 2);
```

> Interview tip: Say the steps out loud before writing: "First I group by department, then for each group I take the max by salary." Interviewers grade your thinking as much as your syntax.

### 1. Second highest salary

```java
Optional<Double> second = employees.stream()
    .map(Employee::salary)
    .distinct()                                   // ignore duplicate salaries
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst();                                 // Optional[88000.0]
// Employee(s) with the second highest salary
double secondSal = second.orElseThrow();
List<Employee> who = employees.stream().filter(e -> e.salary() == secondSal).toList();
```

- `distinct()` matters: without it, two employees at 95000 would make 95000 the "second highest".
- Nth highest: change `skip(1)` to `skip(n - 1)`.

### 2. Find duplicate elements

```java
// Way 1: Set.add returns false for duplicates
Set<Integer> seen = new HashSet<>();
Set<Integer> dups = nums.stream()
    .filter(n -> !seen.add(n))
    .collect(Collectors.toSet());                 // [3, 8]
// Way 2: group and count (no side effects, safe for parallel streams)
Set<Integer> dups2 = nums.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .collect(Collectors.toSet());
// Way 3: Collections.frequency (simple but O(n squared))
Set<Integer> dups3 = nums.stream()
    .filter(n -> Collections.frequency(nums, n) > 1)
    .collect(Collectors.toSet());
```

- Way 1 uses an outside mutable set: fine for sequential streams, wrong for parallel ones.

### 3. First non-repeated character

```java
String input = "swiss";
Character first = input.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(),
             LinkedHashMap::new,                  // keeps insertion order
             Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);                                // 'w'
```

- **LinkedHashMap is the key**: a plain HashMap loses order, so "first" would be random.
- First **repeated** character: change the filter to `e.getValue() > 1`.

### 4. Character frequency in a string

```java
Map<Character, Long> freq = "programming".chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
// {p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
// Ignore case and spaces, sorted by character
Map<Character, Long> sorted = "Java Developer".toLowerCase().chars()
    .filter(c -> c != ' ')
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), TreeMap::new, Collectors.counting()));
// Word frequency
Map<String, Long> words = Arrays.stream("java is fun and java is fast".split("\\s+"))
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

### 5. Group employees by department

```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept));
// Only names per department
Map<String, List<String>> namesByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.mapping(Employee::name, Collectors.toList())));
// {IT=[Asha, Ravi, Meera], HR=[Neha], Finance=[Arjun, Kabir]}
```

### 6. Count employees per department

```java
Map<String, Long> count = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));
// {IT=3, HR=1, Finance=2}
// Department with the most employees
String biggest = count.entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElseThrow();                               // "IT"
```

### 7. Highest-paid employee in each department

```java
Map<String, Optional<Employee>> top = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.maxBy(Comparator.comparingDouble(Employee::salary))));
// Without Optional in the values
Map<String, Employee> top2 = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.collectingAndThen(
                 Collectors.maxBy(Comparator.comparingDouble(Employee::salary)),
                 Optional::get)));
// Alternative with toMap and a merge function
Map<String, Employee> top3 = employees.stream()
    .collect(Collectors.toMap(Employee::dept, Function.identity(),
             BinaryOperator.maxBy(Comparator.comparingDouble(Employee::salary))));
```

- `groupingBy` never creates empty groups, so `Optional::get` is safe here.

### 8. Average salary per department

```java
Map<String, Double> avg = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.averagingDouble(Employee::salary)));
// {IT=87333.33, HR=55000.0, Finance=74500.0}
// Total salary per department
Map<String, Double> total = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.summingDouble(Employee::salary)));
// Full statistics in one pass
DoubleSummaryStatistics stats = employees.stream()
    .mapToDouble(Employee::salary).summaryStatistics();
stats.getMax(); stats.getMin(); stats.getAverage(); stats.getSum(); stats.getCount();
```

### 9. Partition numbers into even and odd

```java
Map<Boolean, List<Integer>> parts = nums.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));
// {false=[5, 3, 3, 9, 1], true=[8, 8, 10, 2]}
// Employees above and below 30 years, names only
Map<Boolean, List<String>> byAge = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.age() > 30,
             Collectors.mapping(Employee::name, Collectors.toList())));
```

- **partitioningBy vs groupingBy**: partitioningBy always returns exactly two keys (true and false), even if a group is empty. Use groupingBy for more than two groups.

### 10. Sort employees by salary, then by name

```java
List<Employee> sorted = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::salary).reversed()   // highest first
                      .thenComparing(Employee::name))                 // tie-break by name
    .toList();
// Asha (95000), Meera (95000), Arjun (88000), Ravi, Kabir, Neha
// Sort by department, then age descending
List<Employee> s2 = employees.stream()
    .sorted(Comparator.comparing(Employee::dept)
                      .thenComparing(Employee::age, Comparator.reverseOrder()))
    .toList();
```

- `reversed()` applies to the **whole comparator built so far**, so call it before `thenComparing` if only the first key should be descending.

### 11. Top 3 highest salaries

```java
List<Double> top3Salaries = employees.stream()
    .map(Employee::salary)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .limit(3)
    .toList();                                    // [95000.0, 88000.0, 72000.0]
// Top 3 highest-paid employees
List<String> top3People = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::salary).reversed())
    .limit(3)
    .map(Employee::name)
    .toList();
```

### 12. Merge two lists without duplicates

```java
List<Integer> a = List.of(1, 2, 3, 4);
List<Integer> b = List.of(3, 4, 5, 6);
List<Integer> merged = Stream.concat(a.stream(), b.stream())
    .distinct()
    .toList();                                    // [1, 2, 3, 4, 5, 6]
// Common elements (intersection)
List<Integer> common = a.stream().filter(b::contains).toList();   // [3, 4]
// Merge sorted, descending
List<Integer> mergedDesc = Stream.concat(a.stream(), b.stream())
    .distinct().sorted(Comparator.reverseOrder()).toList();
```

- For large lists, convert `b` to a `HashSet` first so `contains` is O(1): `Set<Integer> bs = new HashSet<>(b);`

### 13. Flatten a list of lists (flatMap)

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4), List.of(5));
List<Integer> flat = nested.stream()
    .flatMap(List::stream)
    .toList();                                    // [1, 2, 3, 4, 5]
// All unique skills across employees, sorted
List<String> skills = employees.stream()
    .flatMap(e -> e.skills().stream())
    .distinct()
    .sorted()
    .toList();                                    // [Excel, Java, Kafka, React, SQL, Spring]
// Employees who know Java
List<String> javaDevs = employees.stream()
    .filter(e -> e.skills().contains("Java"))
    .map(Employee::name)
    .toList();
```

### 14. Reverse each word in a sentence

```java
String sentence = "Java Streams are powerful";
// Reverse the letters of each word
String reversedWords = Arrays.stream(sentence.split(" "))
    .map(w -> new StringBuilder(w).reverse().toString())
    .collect(Collectors.joining(" "));            // "avaJ smaertS era lufrewop"
// Reverse the order of words
List<String> words = Arrays.asList(sentence.split(" "));
Collections.reverse(words);
String reversedOrder = String.join(" ", words);   // "powerful are Streams Java"
// Reverse the order with streams only
String reversedOrder2 = IntStream.range(0, words.size())
    .mapToObj(i -> words.get(words.size() - 1 - i))
    .collect(Collectors.joining(" "));
```

### 15. Find the longest string

```java
List<String> langs = List.of("Java", "Kotlin", "JavaScript", "Go");
String longest = langs.stream()
    .max(Comparator.comparingInt(String::length))
    .orElse("");                                  // "JavaScript"
// Using reduce
String longest2 = langs.stream()
    .reduce((x, y) -> x.length() >= y.length() ? x : y)
    .orElse("");
// Length of the longest word in a sentence
int maxLen = Arrays.stream(sentence.split(" ")).mapToInt(String::length).max().orElse(0);
```

### 16. Sum and average of numbers

```java
int sum = nums.stream().mapToInt(Integer::intValue).sum();             // 49
double avg = nums.stream().mapToInt(Integer::intValue).average().orElse(0);
int sum2 = nums.stream().reduce(0, Integer::sum);                      // with reduce
// Sum of squares of even numbers
int sumSq = nums.stream().filter(n -> n % 2 == 0).mapToInt(n -> n * n).sum();
// Max and min
int max = nums.stream().max(Integer::compare).orElseThrow();
int min = Collections.min(nums);
```

- `mapToInt` gives an `IntStream` with `sum()`, `average()`, `max()` and no boxing overhead.

### 17. Convert a list to a map

```java
// id -> name
Map<Integer, String> idToName = employees.stream()
    .collect(Collectors.toMap(Employee::id, Employee::name));
// name -> salary, keep insertion order
Map<String, Double> nameToSalary = employees.stream()
    .collect(Collectors.toMap(Employee::name, Employee::salary,
             (s1, s2) -> s1, LinkedHashMap::new));
// dept -> total salary (duplicate keys merged by summing)
Map<String, Double> deptTotal = employees.stream()
    .collect(Collectors.toMap(Employee::dept, Employee::salary, Double::sum));
```

- `toMap` throws `IllegalStateException: Duplicate key` when two elements share a key, unless you pass a **merge function** (third argument).
- `toMap` also throws NullPointerException if a value is null.

### 18. Join names with commas

```java
String names = employees.stream()
    .map(Employee::name)
    .collect(Collectors.joining(", "));           // "Asha, Ravi, Neha, Arjun, Meera, Kabir"
String bracketed = employees.stream()
    .map(Employee::name)
    .sorted()
    .collect(Collectors.joining(", ", "[", "]")); // "[Arjun, Asha, Kabir, Meera, Neha, Ravi]"
// Names in upper case per department
Map<String, String> perDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept,
             Collectors.mapping(e -> e.name().toUpperCase(), Collectors.joining("|"))));
```

### 19. Remove nulls and empty strings

```java
List<String> raw = Arrays.asList("java", null, "", "  ", "spring", null);
List<String> clean = raw.stream()
    .filter(Objects::nonNull)
    .filter(s -> !s.isBlank())                    // removes "" and "  "
    .toList();                                    // [java, spring]
// One filter with Predicate.not
List<String> clean2 = raw.stream()
    .filter(Objects::nonNull)
    .filter(Predicate.not(String::isBlank))
    .map(String::strip)
    .toList();
```

- Note: `List.of(...)` does not allow null elements, which is why this example uses `Arrays.asList`.

### 20. Check if a string is a palindrome

```java
String word = "Madam";
boolean isPalindrome = IntStream.range(0, word.length() / 2)
    .allMatch(i -> Character.toLowerCase(word.charAt(i))
                == Character.toLowerCase(word.charAt(word.length() - 1 - i)));   // true
// Simple approach
String clean = word.toLowerCase();
boolean p2 = new StringBuilder(clean).reverse().toString().equals(clean);
// All palindromes in a list
List<String> pals = Stream.of("level", "java", "noon", "spring")
    .filter(s -> new StringBuilder(s).reverse().toString().equals(s))
    .toList();                                    // [level, noon]
```

- The `IntStream` version compares only half the string and stops at the first mismatch (`allMatch` short-circuits).

### Bonus: quick patterns to remember

| Task | Pattern |
|---|---|
| Count by key | groupingBy(key, counting()) |
| Max per group | groupingBy(key, maxBy(comparator)) |
| Values per group | groupingBy(key, mapping(fn, toList())) |
| Two groups | partitioningBy(predicate) |
| Unique items across lists | flatMap(...).distinct() |
| Nth highest | distinct().sorted(reverseOrder()).skip(n-1).findFirst() |
| Frequency keeping order | groupingBy(identity(), LinkedHashMap::new, counting()) |
| List to map with duplicates | toMap(key, value, mergeFn) |
| Numeric stats | mapToInt(...).summaryStatistics() |
| Join | map(...).collect(joining(", ")) |
