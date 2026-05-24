# Python Error Patterns

## Syntax Errors

### Missing colons `:` after function/class definitions

**Incorrect:**
```python
def function()
    return True

class MyClass()
    pass
```

**Correct:**
```python
def function():
    return True

class MyClass:
    pass
```

### Indentation errors (especially mixing spaces/tabs)

**Incorrect:**
```python
def example():
    print("line 1")
\tprint("line 2")  # mixing tab with spaces
      print("line 3")  # inconsistent spaces
```

**Correct:**
```python
def example():
    print("line 1")
    print("line 2")
    print("line 3")
```

## Function/Class Errors

### `self` parameter omission in class methods

**Incorrect:**
```python
class MyClass:
    def method(value):
        self.value = value
```

**Correct:**
```python
class MyClass:
    def method(self, value):
        self.value = value
```

### `*args` and `**kwargs` misuse

**Incorrect:**
```python
def func(*args, arg1):  # *args must come before named args
    pass
```

**Correct:**
```python
def func(arg1, *args, **kwargs):
    pass
```

### Mutable default arguments trap

**Incorrect:**
```python
def func(items=[]):
    items.append(1)
    return items

print(func())  # [1]
print(func())  # [1, 1] - unexpected!
```

**Correct:**
```python
def func(items=None):
    if items is None:
        items = []
    items.append(1)
    return items

print(func())  # [1]
print(func())  # [1] - correct!
```

### Incorrect `super()` usage

**Incorrect:**
```python
class Child(Parent):
    def __init__(self):
        Parent.__init__(self, value)  # old style
```

**Correct:**
```python
class Child(Parent):
    def __init__(self):
        super().__init__(value)  # Python 3 style
```

## Import Errors

### Circular imports

**Incorrect:**
```python
# module_a.py
from module_b import func_b
def func_a():
    pass

# module_b.py
from module_a import func_a  # circular!
def func_b():
    pass
```

**Correct:**
```python
# module_a.py
def func_a():
    pass

# module_b.py - import inside function or at top with delayed execution
def func_b():
    from module_a import func_a
    pass
```

### Relative import errors

**Incorrect:**
```python
# package/module.py
import module  # looking for package.module, not local
```

**Correct:**
```python
# package/module.py
from . import sibling_module  # explicit relative import
# or
from package import sibling_module  # absolute import
```

## Async Errors

### `async/await` misuse in asyncio

**Incorrect:**
```python
import asyncio

def main():
    result = asyncio.run(fetch_data())  # forgot await
    print(result)

async def fetch_data():
    return await some_api_call()  # extra await on coroutine
```

**Correct:**
```python
import asyncio

async def main():
    result = await fetch_data()  # use await directly
    print(result)

async def fetch_data():
    return await some_api_call()

asyncio.run(main())
```

### Coroutines not awaited

**Incorrect:**
```python
async def fetch():
    return data

result = fetch()  # returns coroutine object, not data!
```

**Correct:**
```python
async def fetch():
    return data

result = await fetch()  # properly awaited
```

## Data Structure Errors

### List comprehension errors

**Incorrect:**
```python
# Using loop variable after comprehension
[x for x in range(5)]
print(x)  # x is 4, not the list!
```

**Correct:**
```python
result = [x for x in range(5)]
print(result)  # [0, 1, 2, 3, 4]
```

### Slice syntax errors

**Incorrect:**
```python
lst = [1, 2, 3, 4, 5]
print(lst[1:6])  # index 6 out of range, returns [2, 3, 4, 5]
print(lst[::-2])  # step with slice, wrong interpretation
```

**Correct:**
```python
lst = [1, 2, 3, 4, 5]
print(lst[1:5])  # [2, 3, 4, 5]
print(lst[::2])   # [1, 3, 5] - every other element
```

### Dictionary `get()` method misuse

**Incorrect:**
```python
data = {"key": None}
if data.get("key"):  # fails when value is None (falsy but valid)
    print("exists")
```

**Correct:**
```python
data = {"key": None}
if "key" in data:  # proper existence check
    print("exists")

# or if None is a valid value you want to detect
if data.get("key") is not None:
    print("exists and not None")
```

### Shallow copy vs deep copy confusion

**Incorrect:**
```python
import copy

original = [[1, 2], [3, 4]]
copied = copy.copy(original)
copied[0][0] = 99
print(original)  # [[99, 2], [3, 4]] - original modified!
```

**Correct:**
```python
import copy

original = [[1, 2], [3, 4]]
copied = copy.deepcopy(original)
copied[0][0] = 99
print(original)  # [[1, 2], [3, 4]] - original unchanged!
```

## Common Patterns

### Context manager `with` statement errors

**Incorrect:**
```python
f = open("file.txt")
content = f.read()
# forgot to close f
```

**Correct:**
```python
with open("file.txt") as f:
    content = f.read()
# file automatically closed
```

### Generator `yield` misuse

**Incorrect:**
```python
def gen():
    return [x for x in range(5)]  # returning list, not generator
```

**Correct:**
```python
def gen():
    for x in range(5):
        yield x  # yields one at a time

# or using generator expression
def gen():
    return (x for x in range(5))  # returns generator object
```

### Decorator application errors

**Incorrect:**
```python
@decorator  # applied after function definition, wrong order
def func():
    pass

def decorator(f):
    return f
```

**Correct:**
```python
def decorator(f):
    return f

@decorator  # decorator must be defined before
def func():
    pass
```

### Virtual environment issues

**Incorrect:**
```python
# Installing packages globally when venv is active
pip install package  # might install to system Python
```

**Correct:**
```python
# Always activate venv first
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\activate   # Windows

# Then install packages
pip install package  # now installs to venv
```
