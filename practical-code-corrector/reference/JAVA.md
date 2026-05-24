# Java Error Patterns

## OOP Errors

### `super` call errors

**Incorrect:**
```java
class Parent {
    Parent(String value) {}
}

class Child extends Parent {
    Child() {
        // Forgot to call super()
        this("default");  // calling another constructor
    }

    Child(String value) {
        super(value);
    }
}
```

**Correct:**
```java
class Parent {
    Parent(String value) {}
}

class Child extends Parent {
    Child() {
        this("default");  // must be first statement
    }

    Child(String value) {
        super(value);  // must be first statement if no this() call
    }
}
```

### Method override errors

**Incorrect:**
```java
class Parent {
    void display() {}
}

class Child extends Parent {
    @Override
    void Display() {}  // won't override (wrong case)
}
```

**Correct:**
```java
class Parent {
    void display() {}
}

class Child extends Parent {
    @Override
    void display() {}  // correctly overrides
}
```

### Access modifier errors

**Incorrect:**
```java
class Parent {
    private void method() {}

    void caller() {
        method();  // OK within same class
    }
}

class Child extends Parent {
    void tryCall() {
        method();  // Error: method is private
    }
}
```

**Correct:**
```java
class Parent {
    protected void method() {}  // or public

    void caller() {
        method();  // works
    }
}

class Child extends Parent {
    void tryCall() {
        method();  // OK: protected accessible in subclass
    }
}
```

## Exception Errors

### Empty catch blocks

**Incorrect:**
```java
try {
    riskyOperation();
} catch (Exception e) {
    // Silent swallowing - bad!
}
```

**Correct:**
```java
try {
    riskyOperation();
} catch (SpecificException e) {
    LOG.log(Level.WARNING, "Operation failed", e);
    // handle or re-throw
    throw new RuntimeException("Operation failed", e);
}
```

### Exception type order errors

**Incorrect:**
```java
try {
    operation();
} catch (Exception e) {
    // catches all exceptions first
} catch (IOException e) {
    // unreachable code!
}
```

**Correct:**
```java
try {
    operation();
} catch (IOException e) {
    // catch more specific first
    handleIOException(e);
} catch (Exception e) {
    // catch general last
    handleGeneral(e);
}
```

## Collection Errors

### `equals` and `hashCode` inconsistency

**Incorrect:**
```java
class Person {
    private String name;

    Person(String name) {
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        return name.equals(((Person) o).name);
    }

    // Forgot hashCode!
}

public static void main() {
    Set<Person> set = new HashSet<>();
    set.add(new Person("John"));
    System.out.println(set.contains(new Person("John")));  // false! broken contract
}
```

**Correct:**
```java
class Person {
    private String name;

    Person(String name) {
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Person person = (Person) o;
        return Objects.equals(name, person.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name);
    }
}
```

### Immutable collection modification

**Incorrect:**
```java
List<String> list = Collections.unmodifiableList(new ArrayList<>());
list.add("item");  // throws UnsupportedOperationException
```

**Correct:**
```java
List<String> list = new ArrayList<>();
list.add("item");  // works

// If you need to return an immutable list, create a new one
public List<String> getItems() {
    return Collections.unmodifiableList(new ArrayList<>(internalList));
}
```

## Generic Errors

### Generic type erasure misunderstandings

**Incorrect:**
```java
// Runtime type information is erased
List<String> stringList = new ArrayList<>();
List<Integer> intList = new ArrayList<>();

if (stringList.getClass() == intList.getClass()) {
    // true! Both are just ArrayList at runtime
}

// Can't do this due to type erasure
public static <T> T[] toArray(List<T> list) {
    T[] array = new T[list.size()];  // Error: can't create generic array
}
```

**Correct:**
```java
// Use reified types or Class objects
public static <T> T[] toArray(List<T> list, Class<T> clazz) {
    T[] array = (T[]) java.lang.reflect.Array.newInstance(clazz, list.size());
    return array;
}

// Or use ArrayList which doesn't need explicit generic array creation
public static <T> List<T> toList(T[] array) {
    return Arrays.asList(array);
}
```

### Wildcard usage errors

**Incorrect:**
```java
// Can't add to List<?>
List<? extends Number> numbers = new ArrayList<Integer>();
numbers.add(1);  // Error: can't add
numbers.add(1.0); // Error: can't add
```

**Correct:**
```java
// Use bounded wildcard for read-only
List<? extends Number> numbers = new ArrayList<Integer>();
Number n = numbers.get(0);  // OK: can read

// Use super bounded wildcard for write-only
List<? super Integer> integers = new ArrayList<Number>();
integers.add(1);  // OK: can write
Number n = integers.get(0);  // Error: can't guarantee type
```

## Concurrency Errors

### `volatile` misuse

**Incorrect:**
```java
public class Counter {
    private volatile int count = 0;

    public void increment() {
        count++;  // not atomic! read-modify-write
    }
}
```

**Correct:**
```java
public class Counter {
    private AtomicInteger count = new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();  // atomic operation
    }
}

// Or use synchronized
public class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

### `synchronized` lock scope errors

**Incorrect:**
```java
public class BankAccount {
    private int balance = 1000;

    public synchronized void withdraw(int amount) {
        if (balance >= amount) {
            // no synchronized here for other operations
            performWithdraw(amount);
        }
    }

    public synchronized int getBalance() {
        return balance;
    }
}
```

**Correct:**
```java
public class BankAccount {
    private int balance = 1000;

    public void withdraw(int amount) {
        synchronized (this) {
            if (balance >= amount) {
                performWithdraw(amount);
            }
        }
    }

    public int getBalance() {
        synchronized (this) {
            return balance;
        }
    }
}
```

### `ExecutorService` not shutdown

**Incorrect:**
```java
public class TaskRunner {
    private final ExecutorService executor = Executors.newFixedThreadPool(4);

    public void submit(Task task) {
        executor.submit(task);  // submitted but executor never shut down
    }
}  // application exits, tasks may not complete, executor not terminated
```

**Correct:**
```java
public class TaskRunner implements AutoCloseable {
    private final ExecutorService executor = Executors.newFixedThreadPool(4);

    public void submit(Task task) {
        executor.submit(task);
    }

    @Override
    public void close() {
        executor.shutdown();  // stop accepting new tasks
        try {
            if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
                executor.shutdownNow();  // force terminate
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}

// Or use try-with-resources
try (TaskRunner runner = new TaskRunner()) {
    runner.submit(task);
}
```

## JVM Errors

### Memory leaks

**Incorrect:**
```java
public class Cache {
    private static final Map<String, Object> cache = new HashMap<>();

    public static void put(String key, Object value) {
        cache.put(key, value);  // never cleared
    }
}

// Objects grow indefinitely
```

**Correct:**
```java
public class Cache {
    private static final Map<String, Object> cache = new WeakHashMap<>();

    public static void put(String key, Object value) {
        cache.put(key, value);  // garbage collected when no references
    }
}

// Or use LRU cache with size limit
public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

### Reflection misuse

**Incorrect:**
```java
// Bypassing encapsulation
Field field = obj.getClass().getDeclaredField("secret");
field.setAccessible(true);  // breaks encapsulation
Object value = field.get(obj);
```

**Correct:**
```java
// Use proper accessors
public class MyClass {
    private Object secret;

    public Object getSecret() {
        return secret;
    }
}

// Only use reflection when necessary and handle exceptions
try {
    Field field = clazz.getDeclaredField("name");
    field.setAccessible(true);
    // validate access, handle appropriately
} catch (NoSuchFieldException e) {
    // handle
}
```
