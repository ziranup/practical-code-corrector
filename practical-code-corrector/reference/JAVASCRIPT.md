# JavaScript/TypeScript Error Patterns

## Scope Errors

### `var` hoisting issues

**Incorrect:**
```javascript
function example() {
    console.log(x);  // undefined (hoisted but not assigned)
    var x = 5;
    console.log(y);  // undefined
    if (true) {
        var y = 10;
    }
    console.log(y);  // 10 (function-scoped, not block-scoped)
}
```

**Correct:**
```javascript
function example() {
    let x = 5;  // block-scoped, not hoisted to entire function
    console.log(x);  // ReferenceError in temporal dead zone before declaration

    if (true) {
        let y = 10;  // block-scoped
        console.log(y);  // 10
    }
    console.log(y);  // ReferenceError: y is not defined
}
```

### `this` binding errors

**Incorrect:**
```javascript
function Timer() {
    this.seconds = 0;
    setInterval(function() {
        this.seconds++;  // `this` is not Timer, it's window/global
    }, 1000);
}

const timer = new Timer();
console.log(timer.seconds);  // always 0
```

**Correct:**
```javascript
function Timer() {
    this.seconds = 0;
    // Use arrow function to preserve `this`
    setInterval(() => {
        this.seconds++;
    }, 1000);
}

const timer = new Timer();
console.log(timer.seconds);  // increments correctly

// Or bind explicitly
setInterval(function() {
    this.seconds++;
}.bind(this), 1000);
```

### Closure traps

**Incorrect:**
```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i);  // logs 3, 3, 3 (all closures share same i)
    }, 100);
}
```

**Correct:**
```javascript
// Use let for block scoping
for (let i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i);  // logs 0, 1, 2
    }, 100);
}

// Or use IIFE to create closure
for (var i = 0; i < 3; i++) {
    (function(j) {
        setTimeout(function() {
            console.log(j);  // logs 0, 1, 2
        }, 100);
    })(i);
}
```

## Async Errors

### Callback hell

**Incorrect:**
```javascript
getData(function(a) {
    getMoreData(a, function(b) {
        getMoreData(b, function(c) {
            getMoreData(c, function(d) {
                console.log(d);  // deeply nested
            });
        });
    });
});
```

**Correct:**
```javascript
// Use Promises
getData()
    .then(a => getMoreData(a))
    .then(b => getMoreData(b))
    .then(c => getMoreData(c))
    .then(d => console.log(d))
    .catch(err => console.error(err));

// Or async/await
async function fetchAll() {
    try {
        const a = await getData();
        const b = await getMoreData(a);
        const c = await getMoreData(b);
        const d = await getMoreData(c);
        console.log(d);
    } catch (err) {
        console.error(err);
    }
}
```

### Promise chain breakage

**Incorrect:**
```javascript
fetch('/api/data')
    .then(res => res.json())
    .then(data => {
        // forgot to return for next .then()
        process(data);
    })
    .then(result => {
        console.log(result);  // undefined, previous .then() didn't return
    });
```

**Correct:**
```javascript
fetch('/api/data')
    .then(res => res.json())
    .then(data => {
        return process(data);  // explicitly return
    })
    .then(result => {
        console.log(result);  // correctly receives result
    });
```

### `async/await` misuse

**Incorrect:**
```javascript
// Forgetting await
async function fetchData() {
    const response = fetch('/api/data');  // returns Promise, not data
    return response.json();
}

// Parallel execution as sequential
async function getAll() {
    const a = await fetchA();  // waits
    const b = await fetchB();  // waits (could run in parallel)
    return [a, b];
}
```

**Correct:**
```javascript
async function fetchData() {
    const response = await fetch('/api/data');  // properly awaited
    return response.json();
}

// Parallel execution when possible
async function getAll() {
    const [a, b] = await Promise.all([fetchA(), fetchB()]);  // parallel
    return [a, b];
}
```

### Unhandled Promise rejections

**Incorrect:**
```javascript
async function main() {
    const data = await fetch('/api/data');  // if fails, unhandled rejection
    return data;
}

main();
```

**Correct:**
```javascript
async function main() {
    try {
        const data = await fetch('/api/data');
        return data;
    } catch (error) {
        console.error('Fetch failed:', error);
        throw error;  // re-throw if caller should handle
    }
}

// Always handle the promise
main().catch(err => console.error('Unhandled:', err));

// Or use .catch()
fetch('/api/data')
    .then(res => res.json())
    .catch(err => console.error('Failed:', err));
```

## DOM Errors

### Event listener leaks

**Incorrect:**
```javascript
function onClick() {
    // creates closure over `element`
    element.addEventListener('click', function() {
        element.style.color = 'red';  // closure holds reference to element
    });
    // element never removed, causes memory leak
}

element = null;  // still referenced by event listener
```

**Correct:**
```javascript
function onClick() {
    const handler = function() {
        element.style.color = 'red';
    };
    element.addEventListener('click', handler);

    // When done, remove listener
    element.removeEventListener('click', handler);
}

// Or use AbortController for modern cleanup
const controller = new AbortController();
element.addEventListener('click', handler, { signal: controller.signal });

// Cleanup when done
controller.abort();
```

### Array mutation during iteration

**Incorrect:**
```javascript
const items = [1, 2, 3, 4, 5];
for (const item of items) {
    if (item === 3) {
        items.splice(items.indexOf(item), 1);  // modifying during iteration
    }
}
// unpredictable results
```

**Correct:**
```javascript
const items = [1, 2, 3, 4, 5];

// Filter instead of mutate
const filtered = items.filter(item => item !== 3);

// Or iterate backwards
for (let i = items.length - 1; i >= 0; i--) {
    if (items[i] === 3) {
        items.splice(i, 1);
    }
}

// Or create a copy first
for (const item of [...items]) {
    if (item === 3) {
        items.splice(items.indexOf(item), 1);
    }
}
```

## TypeScript Errors

### Type assertion abuse

**Incorrect:**
```typescript
const value: unknown = "hello";
const str: string = value as string;  // assumes it's string
str.toUpperCase();  // runtime error if value was actually number

// Unsafe assertion
const el = document.getElementById('app') as HTMLDivElement;
el.focus();  // could be null!
```

**Correct:**
```typescript
const value: unknown = "hello";
if (typeof value === 'string') {
    const str: string = value;  // safe check
    str.toUpperCase();
}

// Use type guard
function isHTMLDivElement(el: HTMLElement): el is HTMLDivElement {
    return el instanceof HTMLDivElement;
}

const el = document.getElementById('app');
if (isHTMLDivElement(el)) {
    el.focus();  // safe
}

// Or use optional chaining
(document.getElementById('app') as HTMLDivElement)?.focus();
```

### Generic usage errors

**Incorrect:**
```typescript
// Generic type inference failure
function identity<T>(arg: T): T {
    return arg;
}
const x = identity("hello");  // type is string
const y = identity<number>("hello");  // Error in TS, but compiles to any!

// Missing constraint
function getLength<T>(arg: T): number {
    return arg.length;  // Error: T doesn't have .length
}
```

**Correct:**
```typescript
// Proper generic usage
function identity<T>(arg: T): T {
    return arg;
}

// With constraint
function getLength<T extends { length: number }>(arg: T): number {
    return arg.length;  // works for strings, arrays, etc.
}

// Generic with interface
interface Repository<T> {
    getById(id: string): Promise<T>;
    getAll(): Promise<T[]>;
}
```

## Common Patterns

### NaN comparisons

**Incorrect:**
```javascript
const result = parseInt("hello");
if (result === NaN) {  // NaN === NaN is always false!
    console.log("not a number");
}
```

**Correct:**
```javascript
const result = parseInt("hello");
if (Number.isNaN(result)) {
    console.log("not a number");
}

// Or use isNaN (but be aware of its quirks)
if (isNaN(result)) {
    console.log("not a number");
}
```

### Loose equality (`==`) issues

**Incorrect:**
```javascript
if (value == true) {  // loose equality
    // matches: true, 1, "1", [1]
}

// "" == 0 is true
// "0" == 0 is true
// null == undefined is true
```

**Correct:**
```javascript
if (value === true) {  // strict equality
    // only matches: true
}

// Always use strict equality unless you specifically need type coercion
if (value === 0) { }
```

### Prototype pollution risks

**Incorrect:**
```javascript
function merge(target, source) {
    for (const key in source) {
        target[key] = source[key];  // no validation
    }
    return target;
}

const payload = JSON.parse('{"__proto__": {"admin": true}}');
merge({}, payload);  // polluted Object.prototype!
```

**Correct:**
```javascript
function merge(target, source) {
    for (const key in source) {
        if (Object.prototype.hasOwnProperty.call(source, key)) {
            target[key] = source[key];
        }
    }
    return target;
}

// Use Object.create(null) for prototype-less objects
const safeObj = Object.create(null);

// Validate keys
if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
    continue;
}
```
