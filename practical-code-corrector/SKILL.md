---
name: practical-code-corrector
description: Corrects code errors across programming languages using comprehensive error classification. Invoke when user asks to fix bugs, debug code, correct syntax errors, or review code for common mistakes.
---

# Practical Code Corrector

A comprehensive skill for detecting, classifying, and correcting code errors across multiple programming languages.

## When to Use This Skill

Invoke this skill when:

- User asks to fix code errors or bugs
- User requests code review and error detection
- User encounters syntax, logic, or runtime errors
- User wants to check code for common mistakes
- User asks to debug or correct code in any programming language

## Error Classification System

### 1. Syntax and Structure Errors

#### 1.1 Basic Syntax Errors

- **Unmatched brackets/symbols**: Missing closing `)`, `}`, `]` or extra brackets
- **Quote mismatches**: Single, double, backticks, or triple quotes not properly closed
- **Missing/excess semicolons or commas**
- **Trailing commas**

#### 1.2 Keyword Errors

- **Spelling mistakes**: `fucntion`, `retunr`, `defin`
- **Keyword misuse**: `var` vs `let` vs `const`
- **Reserved word conflicts**
- **Language keyword confusion**: e.g., Python `elif` vs JavaScript `else if`

#### 1.3 Variable and Identifier Errors

- **Typo in variable names**
- **Non-standard naming conventions**
- **Illegal characters in identifiers**
- **Case sensitivity errors**
- **Reserved words as variable names**
- **Conflicts with built-in functions/types**

#### 1.4 Indentation and Formatting

- **Incorrect indentation levels**
- **Mixed spaces and tabs**
- **Inconsistent indentation**
- **Missing required indentation**

#### 1.5 Code Block Structure

- **Unclear code block boundaries**
- **Multi-line statement break errors**
- **Incorrect comment formatting**
- **Incorrect docstring format**
- **Improper use of blank lines**

#### 1.6 Type and Declaration Errors

- **Incorrect type annotations**
- **Type inference errors**
- **Type conversion errors**
- **Type mismatches**
- **Duplicate declarations**
- **Use of undeclared variables**
- **Scope errors**
- **Initialization errors**

### 2. Logic and Semantic Errors

#### 2.1 Control Flow Errors

- **Condition expression errors**
- **Logical operator precedence errors**
- **Missing boundary conditions**
- **Missing mutually exclusive conditions**

#### 2.2 Loop Logic Errors

- **Infinite loops**
- **Incorrect loop conditions**
- **Loop variable update errors**
- **Nested loop logic confusion**

#### 2.3 Branch Logic Errors

- **Incomplete branch coverage**
- **Missing default branches**
- **Incorrect branch order**
- **Missing early returns**

#### 2.4 Data Type Errors

- **Type conversion errors**
- **Type inference errors**
- **Type mismatches**
- **Implicit type conversion pitfalls**

#### 2.5 Data Structure Operation Errors

- **Array/list index out of bounds**
- **Dictionary/map key not found**
- **Set operation errors**
- **Iterator usage errors**

#### 2.6 Algorithm Logic Errors

- **Incorrect algorithm implementation**
- **Time complexity issues**
- **Space complexity issues**
- **Incorrect boundary case handling**

#### 2.7 Variable Scope Errors

- **Variable hoisting issues**
- **Closure traps**
- **Global variable pollution**
- **Scope chain errors**

#### 2.8 State Synchronization Errors

- **Race conditions**
- **State inconsistency**
- **Async state management errors**
- **State persistence errors**

### 3. Runtime Errors

#### 3.1 Null/Undefined Access Errors

- **Accessing properties on null objects**
- **Using uninitialized variables**
- **Missing optional chaining operator**
- **Missing null checks**

#### 3.2 Exception Throwing Errors

- **Division by zero**
- **Invalid argument errors**
- **Type errors**
- **Range errors**

#### 3.3 Memory Management Errors

- **Memory leaks**
- **Circular references**
- **Large objects not released**
- **Cache not cleared**

#### 3.4 File and I/O Errors

- **Files not closed**
- **Path errors**
- **Permission issues**
- **Encoding issues**

#### 3.5 Network and Connection Errors

- **Connections not closed**
- **Incorrect timeout settings**
- **Missing retry logic**
- **Connection pool management errors**

#### 3.6 Async/Concurrency Errors

- **Unhandled Promises**
- **async/await usage errors**
- **Callback hell**
- **Async race conditions**

#### 3.7 Threading Errors

- **Thread safety issues**
- **Deadlocks**
- **Livelocks**
- **Resource contention**

### 4. API and Dependency Errors

#### 4.1 Function Call Errors

- **Incorrect parameter order**
- **Incorrect parameter types**
- **Incorrect parameter count**
- **Incorrect return value handling**

#### 4.2 Method Chain Errors

- **Broken chained calls**
- **Method does not exist**
- **Return type mismatches**
- **Missing safe navigation calls**

#### 4.3 Package Import Errors

- **Incorrect import paths**
- **Incompatible package versions**
- **Circular dependencies**
- **Missing dependencies**

#### 4.4 Library Usage Errors

- **API version mismatches**
- **Using deprecated APIs**
- **Configuration errors**
- **Incorrect initialization order**

#### 4.5 HTTP Request Errors

- **Incorrect endpoint**
- **Wrong HTTP method**
- **Incorrect header configuration**
- **Authentication errors**

#### 4.6 Database Operation Errors

- **SQL syntax errors**
- **Incorrect connection configuration**
- **Transaction management errors**
- **ORM mapping errors**

### 5. Security Vulnerabilities

#### 5.1 Injection Attacks

- **SQL injection** via string concatenation
- **XSS** via unescaped user input
- **Command injection** via system command concatenation
- **Path traversal**
- **Environment variable injection**

#### 5.2 Authentication and Authorization

- **Hardcoded credentials**
- **Weak password policies**
- **Session management errors**
- **Missing permission checks**
- **Horizontal/vertical privilege escalation**

#### 5.3 Data Security

- **Sensitive data in logs**
- **Error message leakage**
- **Configuration file leakage**
- **Weak encryption algorithms**
- **Hardcoded keys**
- **Incorrect encryption implementation**

### 6. Performance Issues

#### 6.1 Algorithm Efficiency

- **Excessive nested loops**
- **Inefficient sorting algorithms**
- **Repeated calculations**

#### 6.2 Resource Usage

- **Blocking operations**
- **Infinite loops**
- **High-frequency polling**

#### 6.3 I/O Performance

- **Synchronous I/O blocking**
- **Unoptimized database queries**
- **Excessive file I/O**

#### 6.4 Network Performance

- **Not using caching**
- **Missing request coalescing**
- **Compression not enabled**
- **Excessive data transfer**
- **Not using pagination**
- **Unoptimized images**

### 7. Maintainability Issues

#### 7.1 Code Quality

- **Copy-paste code**
- **Duplicate logic**
- **Common functions not extracted**
- **Unclear naming**
- **Inconsistent naming**
- **Abuse of abbreviations**
- **Missing comments**
- **Outdated comments**
- **Useless comments**

#### 7.2 Architecture Design

- **Tightly coupled modules**
- **Dependency inversion principle violations**
- **Single responsibility principle violations**
- **Over-engineering**
- **Inappropriate pattern selection**
- **Incorrect pattern implementation**

#### 7.3 Testing Issues

- **Boundary conditions not tested**
- **Exception paths not tested**
- **Missing integration tests**
- **Fragile tests**
- **Hardcoded test data**
- **Tests depending on external state**

### 8. Compatibility Issues

#### 8.1 Browser Compatibility

- **New APIs not degraded**
- **Missing polyfills**
- **Missing feature detection**

#### 8.2 Platform Compatibility

- **Path separator issues**
- **Line ending issues**
- **Permission model differences**
- **Runtime environment differences**

#### 8.3 Version Compatibility

- **API breaking changes**
- **Configuration format changes**
- **Data format changes**
- **Transitive dependency conflicts**
- **Version ranges too wide**
- **Missing lock files**

### 9. Configuration and Deployment Errors

#### 9.1 Configuration Errors

- **Missing environment variables**
- **Incorrect configuration file format**
- **Unreasonable default values**

#### 9.2 Build Configuration

- **Build script errors**
- **Packaging configuration errors**
- **Missing optimization configuration**

#### 9.3 Deployment Errors

- **Path errors**
- **Permission issues**
- **Dependency installation errors**

#### 9.4 Containerization Errors

- **Dockerfile errors**
- **Large images**
- **Missing health checks**

### 10. LLM-Specific Error Patterns

#### 10.1 Hallucination and Fabrication

- **Fabricated APIs** (non-existent libraries/functions)
- **Using deprecated APIs**
- **Incorrect API signatures**
- **Non-existent design patterns**
- **Fabricated best practices**
- **Incorrect technical terminology**

#### 10.2 Context Understanding Errors

- **Requirements understanding deviations**
- **Business logic errors**
- **User story misunderstandings**
- **Inconsistent variable names**
- **Function signature changes**
- **State management confusion**

#### 10.3 Code Style Inconsistencies

- **Multiple naming conventions mixed**
- **Inconsistent indentation styles**
- **Inconsistent comment styles**
- **Anti-pattern usage**
- **Code smells**
- **Poor readability**

### 11. Internationalization and Localization Errors

#### 11.1 Encoding Issues

- **UTF-8 not specified**
- **Incorrect special character handling**
- **BOM issues**

#### 11.2 String Handling

- **Hardcoded strings**
- **String concatenation errors**
- **Formatting errors**

#### 11.3 Date/Time Issues

- **Timezone handling errors**
- **Hardcoded date formats**
- **Missing localization**

#### 11.4 Number and Currency Issues

- **Decimal point handling errors**
- **Hardcoded currency symbols**
- **Thousand separator issues**

### 12. Accessibility Issues

#### 12.1 ARIA Issues

- **Incorrect ARIA roles**
- **Missing state attributes**
- **Incorrect label associations**

#### 12.2 Keyboard Navigation

- **Focus management errors**
- **Missing keyboard events**
- **Unreasonable order**

#### 12.3 Semantic Errors

- **Incorrect HTML tag usage**
- **Semantic structure confusion**
- **Incorrect heading hierarchy**

#### 12.4 Alternative Text

- **Missing alt attributes**
- **Inaccurate descriptions**
- **Redundant information**

## Code Language Identification

Before applying error correction, identify the programming language using the following criteria:

### Language Detection Methods

1. **File Extension Matching**
   - `.py` → Python
   - `.js`, `.ts`, `.jsx`, `.tsx` → JavaScript/TypeScript
   - `.c`, `.h` → C
   - `.cpp`, `.hpp`, `.cxx`, `.hxx` → C++
   - `.java` → Java
   - `.rs` → Rust
   - `.go` → Go
   - `.php` → PHP
   - `.cs` → C#
   - `.m` → MATLAB
   - `.sql` → SQL
   - `.html`, `.css` → Web (HTML/CSS)

2. **Syntax Pattern Recognition**
   - `def` keyword → Python
   - `function` keyword with `()` → JavaScript/TypeScript/PHP
   - `public class` → Java/C#
   - `fn` keyword → Rust
   - `func` keyword → Go
   - `#include` → C/C++
   - `<?php` → PHP

3. **Shebang Detection**
   - `#!/usr/bin/env python` → Python
   - `#!/usr/bin/env node` → JavaScript
   - `#!/usr/bin/env go` → Go

4. **Language-Specific Keywords**
   - Python: `self`, `elif`, `print()`, `import`
   - JavaScript: `const`, `let`, `var`, `require()`, `import`
   - Java: `System.out`, `@Override`, `package`
   - Rust: `let mut`, `match`, `impl`, `use`
   - Go: `package main`, `fmt.Println`, `goroutine`
   - C/C++: `int main()`, `std::`, `class`

### Language Detection Workflow

1. Check file extension if available
2. Scan for language-specific keywords
3. Analyze syntax patterns
4. Confirm with multiple indicators

## Language-Specific Error Patterns

For detailed language-specific error patterns, refer to the dedicated language files:

## Next Steps

- For Python error patterns, see [PYTHON.md](reference/PYTHON.md)
- For JavaScript/TypeScript error patterns, see [JAVASCRIPT.md](reference/JAVASCRIPT.md)
- For C/C++ error patterns, see [CPP.md](reference/CPP.md)
- For Java error patterns, see [JAVA.md](reference/JAVA.md)
- For Rust error patterns, see [RUST.md](reference/RUST.md)
- For Go error patterns, see [GO.md](reference/GO.md)

## Correction Workflow

1. **Identify Error Type**: Classify the error using the categories above
2. **Locate the Issue**: Find the specific line/code causing the problem
3. **Understand the Root Cause**: Determine why the error occurs
4. **Apply the Fix**: Correct the code with appropriate changes
5. **Verify**: Ensure the fix resolves the issue without introducing new problems

## Best Practices

- Always validate input parameters
- Use proper error handling and exceptions
- Follow language-specific best practices
- Write self-documenting code with clear naming
- Keep functions small and focused
- Avoid global state
- Use immutable data structures where appropriate
- Implement proper resource cleanup
- Write comprehensive tests
- Use static analysis tools
- Enable strict type checking
- Follow security best practices

