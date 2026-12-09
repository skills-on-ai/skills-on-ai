---
name: java-programming
description: Use when asked to write, explain, or debug general-purpose Java code — records, sealed types, switch pattern matching, streams, Optional, try-with-resources, virtual threads — independent of any framework or build tool. Distinct from [[kotlin-programming]] (a JVM language with null safety), [[c-sharp-programming]] (a close relative on .NET), and [[programming-from-java-into-kotlin]] (converting code between languages).
---

# Java Programming

Covers the Java language and its standard library: statically typed,
class-based, garbage collected, and compiled to bytecode that runs on the
JVM. This skill covers the language, not a framework (Spring, Jakarta EE)
or a build tool (Maven, Gradle). Features below depend on the Java version,
so confirm the version in use before using them.

## Records and sealed types

```java
record Point(double x, double y) {}

sealed interface Shape permits Circle, Square {}
record Circle(double r) implements Shape {}
record Square(double side) implements Shape {}

static double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.r() * c.r();
        case Square q -> q.side() * q.side();
    };
}
```

A `record` is a concise, immutable data carrier with generated `equals`,
`hashCode`, and `toString`. A `sealed` type lists its permitted subtypes, so
a `switch` over it can be checked for completeness by the compiler. Both
need a recent Java version (records Java 16, sealed types Java 17, pattern
matching for `switch` Java 21).

## Null and Optional

```java
Optional<String> name = findName(id);
String shown = name.map(String::trim).orElse("unknown");
```

Any reference can be `null`, and the compiler does not track it.
`Optional` is intended for return values that may be absent; avoid it for
fields and parameters. Use `Objects.requireNonNull` to fail fast at
boundaries.

## Streams and collections

```java
List<String> names = people.stream()
    .filter(p -> p.age() >= 18)
    .map(Person::name)
    .sorted()
    .toList();
```

Streams describe a pipeline over a collection; nothing runs until a
terminal operation such as `toList()` or `collect(...)`. Prefer plain loops
when a pipeline hurts readability, and do not mutate shared state inside a
stream.

## Exceptions and resources

```java
try (var reader = Files.newBufferedReader(path)) {
    return reader.readLine();
}
```

Java has checked exceptions (the compiler forces callers to handle or
declare them) and unchecked ones (`RuntimeException` and subclasses).
`try`-with-resources closes anything that implements `AutoCloseable`, even
when an exception is thrown.

## Concurrency

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> handleRequest());
}
```

Use executors, not raw `Thread` objects, and `CompletableFuture` for
composed asynchronous work. Virtual threads (Java 21) make blocking-style
code cheap to run at scale. Shared mutable state needs `synchronized`,
`java.util.concurrent` classes, or immutability.

## Generics and erasure

Generic type arguments are erased at run time, so `List<String>` and
`List<Integer>` are the same class when the program runs. You cannot
create `new T()` or check `instanceof List<String>`; use a class token or a
factory instead.

## Common pitfalls

- **Comparing strings with `==`** — compares references; use `equals`.
- **Mutating a collection while iterating it** — throws
  `ConcurrentModificationException`.
- **Overriding `equals` without `hashCode`** — breaks `HashMap` and
  `HashSet`.
- **Using `float` or `double` for money** — use `BigDecimal` or integer
  cents.
- **Swallowing exceptions** with an empty `catch` block.
- **Forgetting to close resources** — use `try`-with-resources.
- **Integer overflow** — `int` arithmetic wraps silently; use
  `Math.addExact` and related methods where it matters.
- **Assuming `HashMap` iteration order** — it is unspecified.

## Learn more

- [dev.java](https://dev.java/) — official learning site.
- [Java SE documentation](https://docs.oracle.com/en/java/javase/)
- [[kotlin-programming]] for a JVM language with null safety.
- [[c-sharp-programming]] for a close relative on .NET.
- [[programming-from-java-into-kotlin]] and [[programming-from-java-into-csharp]]
  for converting Java code.
