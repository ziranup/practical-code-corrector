# C/C++ Error Patterns

## Pointer Errors

### Null pointer dereference

**Incorrect:**
```c
int* ptr = NULL;
*ptr = 42;  // undefined behavior: dereferencing NULL pointer

char* name = NULL;
printf("%s", name);  // crash or garbage output
```

**Correct:**
```c
int* ptr = NULL;
if (ptr != NULL) {
    *ptr = 42;  // check before dereference
}

// Better: initialize properly or use assert
int value = 0;
int* ptr = &value;
*ptr = 42;
```

### Wild pointer usage

**Incorrect:**
```c
int* ptr;
*ptr = 42;  // wild pointer: points to uninitialized memory

int* alloc_ptr = malloc(sizeof(int));
free(alloc_ptr);
*alloc_ptr = 100;  // use after free (dangling pointer)
```

**Correct:**
```c
// Initialize pointer
int* ptr = NULL;
ptr = &some_int;
*ptr = 42;

// For dynamic allocation
int* alloc_ptr = malloc(sizeof(int));
if (alloc_ptr != NULL) {
    *alloc_ptr = 42;
    free(alloc_ptr);
    alloc_ptr = NULL;  // set to NULL after free
}
```

### Buffer overflows

**Incorrect:**
```c
char buffer[8];
strcpy(buffer, "This is too long!");  // overflow: exceeds 8 bytes
```

**Correct:**
```c
char buffer[64];
strncpy(buffer, "This is too long!", sizeof(buffer) - 1);
buffer[sizeof(buffer) - 1] = '\0';  // ensure null termination

// Or use safer alternatives
snprintf(buffer, sizeof(buffer), "%s", long_string);
```

## Memory Errors

### Memory leaks

**Incorrect:**
```c
void process() {
    int* data = malloc(100 * sizeof(int));
    // forgot to free
    if (error_condition) {
        return;  // leak!
    }
    free(data);
}
```

**Correct:**
```c
void process() {
    int* data = malloc(100 * sizeof(int));
    if (data == NULL) return;

    if (error_condition) {
        free(data);  // free before return
        return;
    }

    free(data);  // always free when done
}

// Better: use RAII in C++ or cleanup functions
```

### Double free

**Incorrect:**
```c
char* ptr = malloc(100);
free(ptr);
free(ptr);  // undefined behavior: double free
```

**Correct:**
```c
char* ptr = malloc(100);
free(ptr);
ptr = NULL;  // set to NULL after free

if (ptr != NULL) {
    free(ptr);  // safe: free(NULL) is a no-op
}
```

## Preprocessor Errors

### Macro parameter errors

**Incorrect:**
```c
#define SQUARE(x) x * x
int result = SQUARE(5 + 1);  // 5 + 1 * 5 + 1 = 11, not 36!
```

**Correct:**
```c
#define SQUARE(x) ((x) * (x))
int result = SQUARE(5 + 1);  // ((5 + 1) * (5 + 1)) = 36

// Or use inline function (C++)
template<typename T>
T square(T x) { return x * x; }
```

### Macro naming conflicts

**Incorrect:**
```c
#define max(a, b) ((a) > (b) ? (a) : (b))
int x = 5;
int y = max(++x, 3);  // increments x twice: 7 > 3? 7
```

**Correct:**
```c
// Use inline function in C++
template<typename T>
const T& max(const T& a, const T& b) {
    return a > b ? a : b;
}

// Or parenthesize arguments carefully
#define MAX(a, b) ((a) > (b) ? (a) : (b))
```

## Header Errors

### Missing include guards

**Incorrect:**
```c
// header.h
typedef struct {
    int x;
} MyStruct;

// main.c
#include "header.h"
#include "header.h"  // double inclusion causes redefinition error
```

**Correct:**
```c
// header.h
#ifndef HEADER_H
#define HEADER_H

typedef struct {
    int x;
} MyStruct;

#endif // HEADER_H

// Or use #pragma once (non-standard but widely supported)
#pragma once
```

### Header file circular dependencies

**Incorrect:**
```c
// a.h
#include "b.h"
typedef struct {
    B* b;
} A;

// b.h
#include "a.h"
typedef struct {
    A* a;
} B;
```

**Correct:**
```c
// a.h
#ifndef A_H
#define A_H

struct B;  // forward declaration

typedef struct {
    struct B* b;
} A;

#include "b.h"  // include only if needed

#endif

// b.h
#ifndef B_H
#define B_H

#include "a.h"  // include only if needed

typedef struct {
    A* a;
} B;

#endif
```

## Type Errors

### Implicit type conversion traps

**Incorrect:**
```c
int x = 320;
char c = x;  // overflow: char typically holds -128 to 127
printf("%d\n", c);  // prints -92, not 320
```

**Correct:**
```c
int x = 320;
char c = (char)(x & 0xFF);  // explicit truncation if intended
// Or check range
if (x >= CHAR_MIN && x <= CHAR_MAX) {
    char c = (char)x;
}
```

## C++ Specific Errors

### Virtual destructor issues

**Incorrect:**
```cpp
class Base {
public:
    Base() {}
    ~Base() {}  // non-virtual destructor
};

class Derived : public Base {
public:
    ~Derived() {}
};

Base* ptr = new Derived();
delete ptr;  // only Base destructor called, memory leak!
```

**Correct:**
```cpp
class Base {
public:
    Base() {}
    virtual ~Base() {}  // virtual destructor
};

class Derived : public Base {
public:
    ~Derived() {}
};

Base* ptr = new Derived();
delete ptr;  // properly calls Derived then Base destructors
```

### Diamond inheritance problems

**Incorrect:**
```cpp
class A { public: int value; };
class B : public A {};
class C : public A {};
class D : public B, public C {};  // two copies of A!

D d;
d.value;  // ambiguous: B::value or C::value?
```

**Correct:**
```cpp
class A { public: int value; };
class B : public virtual A {};  // virtual inheritance
class C : public virtual A {};  // virtual inheritance
class D : public B, public C {};  // single A

D d;
d.value;  // no ambiguity
```

### Iterator invalidation

**Incorrect:**
```cpp
std::vector<int> vec = {1, 2, 3, 4, 5};
auto it = vec.begin();
vec.push_back(6);  // may invalidate all iterators
std::cout << *it;  // undefined behavior!
```

**Correct:**
```cpp
std::vector<int> vec = {1, 2, 3, 4, 5};
auto it = vec.begin();
vec.reserve(vec.capacity() + 1);  // ensure no reallocation
vec.push_back(6);
std::cout << *it;  // still valid

// Or re-acquire iterator after modification
auto it = vec.begin();
vec.push_back(6);
it = vec.begin();  // re-acquire
```

### Smart pointer circular references

**Incorrect:**
```cpp
class B;  // forward declaration

class A {
public:
    std::shared_ptr<B> b;
};

class B {
public:
    std::shared_ptr<A> a;  // creates shared_ptr, not weak_ptr
};

auto a = std::make_shared<A>();
auto b = std::make_shared<B>();
a->b = b;
b->a = a;  // circular reference: both use_count = 2, never deleted
```

**Correct:**
```cpp
class B;

class A {
public:
    std::shared_ptr<B> b;
};

class B {
public:
    std::weak_ptr<A> a;  // use weak_ptr to break cycle
};

auto a = std::make_shared<A>();
auto b = std::make_shared<B>();
a->b = b;
b->a = a;  // a use_count = 1, b use_count = 1, properly deleted when out of scope
```

### Move semantics errors

**Incorrect:**
```cpp
class Buffer {
public:
    std::vector<char> data;
    Buffer() = default;
    Buffer(const Buffer&) = default;  // copy constructor
};

Buffer getBuffer() {
    Buffer b;
    b.data.resize(1000);
    return b;  // may copy instead of move in C++11/14
}
```

**Correct:**
```cpp
class Buffer {
public:
    std::vector<char> data;
    Buffer() = default;
    Buffer(const Buffer&) = default;
    Buffer(Buffer&&) noexcept = default;  // move constructor
    Buffer& operator=(Buffer&&) noexcept = default;  // move assignment
};

Buffer getBuffer() {
    Buffer b;
    b.data.resize(1000);
    return b;  // C++17 guaranteed to move or even elide
}
```
