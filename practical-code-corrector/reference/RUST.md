# Rust Error Patterns

## Ownership Errors

### Ownership rule violations

**Incorrect:**
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 is moved to s2
    println!("{}", s1);  // Error: s1 is no longer valid
}
```

**Correct:**
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();  // deep clone if you need both
    println!("{}", s1);  // s1 still valid
}

// Or use Copy types (like i32)
let x = 5;
let y = x;
println!("{}", x);  // OK: i32 is Copy
```

### Borrowing rule violations

**Incorrect:**
```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;  // immutable borrow
    let r2 = &s;  // immutable borrow OK
    s.push_str(" world");  // Error: mutable borrow while immutable borrows exist

    println!("{} {}", r1, r2);  // borrows used here
}
```

**Correct:**
```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;  // immutable borrow
    let r2 = &s;  // immutable borrow OK
    println!("{} {}", r1, r2);  // use borrows before mutable borrow

    s.push_str(" world");  // mutable borrow after immutable borrows end

    println!("{}", s);
}
```

### Lifetime errors

**Incorrect:**
```rust
fn longest(x: &str, y: &str) -> &str {  // Error: missing lifetime specifiers
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

**Correct:**
```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    // lifetime 'a must outlive both references
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

// Or use anonymous lifetime (Rust 2021+)
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}
```

## Pattern Matching Errors

### Pattern matching incompleteness

**Incorrect:**
```rust
enum Color {
    Red,
    Green,
    Blue,
}

fn process(color: Color) -> u32 {
    match color {
        Color::Red => 1,
        Color::Green => 2,
        // Error: match is non-exhaustive, Blue is not covered
    }
}
```

**Correct:**
```rust
fn process(color: Color) -> u32 {
    match color {
        Color::Red => 1,
        Color::Green => 2,
        Color::Blue => 3,
    }
}

// Or use _ for catch-all
fn process(color: Color) -> u32 {
    match color {
        Color::Red => 1,
        Color::Green => 2,
        _ => 0,  // catch-all pattern
    }
}
```

### Pattern order errors

**Incorrect:**
```rust
let x = 5;
match x {
    _ => 0,  // catch-all first
    5 => 1,  // unreachable
}
```

**Correct:**
```rust
let x = 5;
match x {
    5 => 1,  // specific patterns first
    _ => 0,  // catch-all last
}
```

## Error Handling Errors

### `unwrap()` abuse

**Incorrect:**
```rust
fn main() {
    let s = "not a number".parse::<i32>().unwrap();  // panics!
    println!("{}", s);
}
```

**Correct:**
```rust
fn main() {
    // Use match for explicit handling
    match "not a number".parse::<i32>() {
        Ok(n) => println!("Parsed: {}", n),
        Err(e) => println!("Failed to parse: {}", e),
    }

    // Or use unwrap_or for default value
    let s = "not a number".parse::<i32>().unwrap_or(0);

    // Or use ? operator in functions that return Result
}

// For Option, use unwrap_or, unwrap_or_else, or match
let vec = vec![1, 2, 3];
let first = vec.get(0).copied().unwrap_or(-1);
```

### Incorrect error propagation

**Incorrect:**
```rust
fn read_config() -> Result<Config, io::Error> {
    let data = fs::read_to_string("config.txt")?;  // OK
    let config = parse(data)?;  // if parse returns ParseError, wrong error type
    Ok(config)
}
```

**Correct:**
```rust
use std::error::Error;

fn read_config() -> Result<Config, Box<dyn Error>> {
    let data = fs::read_to_string("config.txt")?;
    let config = parse(data)?;  // works with Box<dyn Error>
    Ok(config)
}

// Or map errors
fn read_config() -> Result<Config, ConfigError> {
    let data = fs::read_to_string("config.txt")
        .map_err(ConfigError::Io)?;  // convert io::Error to ConfigError
    let config = parse(data).map_err(ConfigError::Parse)?;
    Ok(config)
}
```

### `?` operator misuse

**Incorrect:**
```rust
fn get_value() -> Option<i32> {
    let x = Some(5)?;
    // Error: ? cannot convert from Option to Result in this context
}
```

**Correct:**
```rust
fn get_value() -> Option<i32> {
    let x = Some(5);
    x?;  // OK: returns None if None, unwraps if Some
    Some(6)
}

// Or use ok() to convert Option to Result
fn get_value() -> Result<i32, ()> {
    let x = Some(5).ok_or(())?;
    Ok(x)
}
```

## Concurrency Errors

### `Send`/`Sync` trait violations

**Incorrect:**
```rust
use std::rc::Rc;

fn main() {
    let data = Rc::new(5);

    std::thread::spawn({
        let data = data.clone();  // Error: Rc is not Send
        move || {
            println!("{}", data);
        }
    });
}
```

**Correct:**
```rust
use std::sync::Arc;

fn main() {
    let data = Arc::new(5);

    std::thread::spawn({
        let data = data.clone();  // Arc is Send
        move || {
            println!("{}", data);
        }
    });
}
```

### Channel usage errors

**Incorrect:**
```rust
use std::sync::mpsc::channel;
use std::thread;

fn main() {
    let (tx, rx) = channel();

    thread::spawn(move || {
        tx.send(5).unwrap();  // send before receiver exists
    });

    drop(tx);  // tx dropped, rx still waiting forever
    println!("{}", rx.recv().unwrap());  // deadlock
}
```

**Correct:**
```rust
use std::sync::mpsc::channel;
use std::thread;

fn main() {
    let (tx, rx) = channel();

    thread::spawn(move || {
        tx.send(5).unwrap();
    });

    println!("{}", rx.recv().unwrap());  // receive before tx is dropped
}
```

## Common Patterns

### Trait implementation errors

**Incorrect:**
```rust
trait Draw {
    fn draw(&self);
}

struct Circle;

impl Draw for Circle {
    fn draw(&self) {
        println!("Circle");
    }
}

impl Draw for Circle {
    fn draw(&self) {  // Error: conflicting implementations
        println!("Another Circle");
    }
}
```

**Correct:**
```rust
// Only one implementation per trait for a type
impl Draw for Circle {
    fn draw(&self) {
        println!("Circle");
    }
}

// If you need different behavior, use newtypes
struct CircleWithFill {
    circle: Circle,
    fill_color: String,
}

impl Draw for CircleWithFill {
    fn draw(&self) {
        println!("Circle with {}", self.fill_color);
    }
}
```

### Generic type errors

**Incorrect:**
```rust
fn print_vec<T>(v: Vec<T>) {
    for item in v {  // Error: T might not implement Clone
        println!("{:?}", item.clone());
    }
}
```

**Correct:**
```rust
fn print_vec<T: std::fmt::Debug>(v: Vec<T>) {
    for item in &v {  // borrow instead of consuming
        println!("{:?}", item);
    }
}

// Or use where clause for clearer constraints
fn print_vec<T>(v: Vec<T>
where T: std::fmt::Debug,
{
    for item in &v {
        println!("{:?}", item);
    }
}
```

### Unsafe code violations

**Incorrect:**
```rust
fn main() {
    let raw = 5 as *mut i32;
    unsafe {
        *raw = 10;  // Error: dereferencing raw pointer needs unsafe
    }
}
```

**Correct:**
```rust
fn main() {
    let mut value = 5;
    let raw = &mut value as *mut i32;

    unsafe {
        *raw = 10;  // OK: dereferencing in unsafe block
        println!("{}", *raw);
    }

    println!("{}", value);  // value is 10
}

// Always validate pointers before dereferencing
fn safe_deref(ptr: *mut i32) -> i32 {
    if ptr.is_null() {
        return 0;
    }
    unsafe { *ptr }
}
```
