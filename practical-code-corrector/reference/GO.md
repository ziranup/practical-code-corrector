# Go Error Patterns

## Concurrency Errors

### Goroutine leaks

**Incorrect:**
```go
func process() {
    go fetchData()  // goroutine started but never tracked
}

func main() {
    process()
    time.Sleep(time.Second)  // hope it finishes in time
}
```

**Correct:**
```go
func process(done chan<- bool) {
    go func() {
        fetchData()
        done <- true
    }()
}

func main() {
    done := make(chan bool)
    process(done)
    <-done  // wait for completion
}
```

### Race conditions

**Incorrect:**
```go
var counter int

func increment() {
    counter++  // race condition: multiple goroutines accessing
}

func main() {
    for i := 0; i < 1000; i++ {
        go increment()
    }
    time.Sleep(time.Second)
    fmt.Println(counter)  // unpredictable result
}
```

**Correct:**
```go
var (
    counter int
    mutex   sync.Mutex
)

func increment() {
    mutex.Lock()
    counter++
    mutex.Unlock()
}

func main() {
    for i := 0; i < 1000; i++ {
        go increment()
    }
    time.Sleep(time.Second)
    fmt.Println(counter)  // predictable result
}
```

### Channel blocking

**Incorrect:**
```go
func main() {
    ch := make(chan int)
    ch <- 1  // deadlock: no receiver
}
```

**Correct:**
```go
func main() {
    ch := make(chan int)
    go func() {
        ch <- 1  // send in goroutine
    }()
    fmt.Println(<-ch)  // receive
}
```

### Incorrect channel closure

**Incorrect:**
```go
func sender(ch chan int) {
    ch <- 1
    ch <- 2
    close(ch)
    ch <- 3  // panic: send on closed channel
}
```

**Correct:**
```go
func sender(ch chan<- int) {
    ch <- 1
    ch <- 2
    close(ch)  // close only after done sending
}
```

## Error Handling Errors

### Error ignoring

**Incorrect:**
```go
func read() {
    data, _ := os.ReadFile("file.txt")  // error ignored!
    process(data)
}
```

**Correct:**
```go
func read() error {
    data, err := os.ReadFile("file.txt")
    if err != nil {
        return fmt.Errorf("read failed: %w", err)
    }
    return process(data)
}
```

### Error wrapping errors

**Incorrect:**
```go
if err != nil {
    return fmt.Errorf("operation failed: %v", err)  // %v doesn't wrap
}
```

**Correct:**
```go
if err != nil {
    return fmt.Errorf("operation failed: %w", err)  // %w wraps the error
}
```

### Panic abuse

**Incorrect:**
```go
func divide(a, b int) int {
    if b == 0 {
        panic("division by zero")  // panic is for unrecoverable errors
    }
    return a / b
}
```

**Correct:**
```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}
```

## Interface Errors

### Empty interface misuse

**Incorrect:**
```go
func process(value interface{}) {
    str := value.(string)  // type assertion without check
    fmt.Println(str)
}

func main() {
    process(123)  // panic!
}
```

**Correct:**
```go
func process(value interface{}) {
    if str, ok := value.(string); ok {
        fmt.Println(str)
    }
}

// or use type switch
func process(value interface{}) {
    switch v := value.(type) {
    case string:
        fmt.Println(v)
    case int:
        fmt.Println(v)
    default:
        fmt.Printf("unknown type %T\n", v)
    }
}
```

### Type assertion errors

**Incorrect:**
```go
var i interface{} = "hello"
n := i.(int)  // panic: interface conversion failed
```

**Correct:**
```go
var i interface{} = "hello"
if n, ok := i.(int); ok {
    fmt.Println(n)
} else {
    fmt.Println("not an int")
}
```

## Common Patterns

### Missing context propagation

**Incorrect:**
```go
func handler() {
    dbQuery()  // context not passed
}

func dbQuery() {
    // no way to cancel or timeout
}
```

**Correct:**
```go
func handler(ctx context.Context) {
    dbQuery(ctx)
}

func dbQuery(ctx context.Context) {
    rows, err := db.QueryContext(ctx, "SELECT ...")
    // respects context cancellation
}
```

### HTTP handler errors

**Incorrect:**
```go
func handler(w http.ResponseWriter, r *http.Request) {
    data, _ := json.Marshal(result)  // error ignored
    w.Write(data)
}
```

**Correct:**
```go
func handler(w http.ResponseWriter, r *http.Request) {
    data, err := json.Marshal(result)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    w.Header().Set("Content-Type", "application/json")
    w.Write(data)
}
```

### JSON serialization issues

**Incorrect:**
```go
type Person struct {
    name string  // lowercase, not exported
}

p := Person{name: "John"}
data, _ := json.Marshal(p)  // {"name":""} - empty!
```

**Correct:**
```go
type Person struct {
    Name string  // uppercase, exported
}

p := Person{Name: "John"}
data, _ := json.Marshal(p)  // {"Name":"John"}
```

### `nil` interface handling

**Incorrect:**
```go
var err error = nil
if err == nil {
    fmt.Println("no error")
}
// but err is actually nil interface, works fine

var ptr *int = nil
var iface interface{} = ptr
if iface == nil {
    fmt.Println("nil")  // won't print! interface not nil
}
```

**Correct:**
```go
func isNil(i interface{}) bool {
    if i == nil {
        return true
    }
    v := reflect.ValueOf(i)
    return v.Kind() == reflect.Ptr && v.IsNil()
}
```
