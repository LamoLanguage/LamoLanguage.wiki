# Language Guide

This page introduces the main parts of Lamo. For exact grammar and edge cases, consult `Specification` in the repository.

## Values and variables

The built-in types are `int`, `float`, `bool`, `string`, `void`, and arrays. Integers are signed 64-bit values; floats are double precision. Variables are declared with `let` and can be reassigned:

```lamo
let score = 10
score += 5
let title: string = "Lamo"
let enabled = true
let values: array<int> = [1, 2, 3]
```

Types are inferred for local variables. An optional annotation checks the inferred type; it does not convert values. For example, assigning an integer literal to a `float` annotation is a type error. Prefer `array<T>` to the deprecated bare `array` type.

Comments start with `//`. Strings use double quotes and support escapes such as `\n`, `\t`, `\\`, and `\"`.

## Operators and conditions

Lamo supports arithmetic (`+ - * / %`), comparisons (`== != < <= > >=`), logical operators (`&& || !`), and compound assignments (`+=`, `-=`, and others). `+` concatenates strings; mixed integer and float arithmetic is allowed and produces a float. Use `std.string` for string operations; it does not currently provide a general numeric-to-string conversion.

Conditions use truthiness: zero, `false`, an empty string, and an empty array are false-like. Nonzero numbers, nonempty strings and arrays, and structs are true-like. `void` cannot be used as a condition.

```lamo
if (score >= 10) {
    print("high score")
} else {
    print("keep going")
}

for (let i = 0; i < 3; i++) {
    print(i)
}
```

Lamo has `while` loops and C-style `for` loops. `break` and `continue` work inside loops. There is no `for-in` iterator syntax.

## Functions

```lamo
fn add(a: int, b: int) -> int {
    return a + b
}

fn announce(message: string) {
    print(message)
}
```

Parameter and return annotations are optional, but recommended for public APIs. Functions can be recursive and are visible throughout their file. Nested functions and closures are not supported. `main()` is the program entry point when present.

## Arrays

Arrays are dynamic and can be indexed with `values[index]`. Negative indexes count from the end, so `values[-1]` is the last item. Out-of-range access is a runtime error. Arrays support `push`, `pop`, and `len` operations.

```lamo
let values: array<int> = [10, 20]
values.push(30)
print(values[-1])
print(values.len())
```

## Structs and methods

Struct fields require type annotations. Use a struct literal to construct a value and an `impl` block to add methods. Methods receive `self` implicitly:

```lamo
struct Point {
    x: float,
    y: float
}

impl Point {
    fn moveBy(dx: float, dy: float) {
        self.x += dx
        self.y += dy
    }
}

let point = Point { x: 1.0, y: 2.0 }
point.moveBy(3.0, 4.0)
```

## Enums and match

Simple enums provide named variants. Tagged enums can carry values:

```lamo
enum Result<T, E> {
    Ok(T),
    Err(E)
}

fn describe(result: Result<int, string>) -> string {
    return match result {
        Ok(value) => "success",
        Err(message) => "error: " + message
    }
}
```

`match` supports enum variants, payload bindings, literals, wildcard `_`, nested patterns, and `when` guards. Use `Enum::Variant` to disambiguate variant names. Cover every enum variant or add a wildcard arm.

## Generics and traits

Generic functions and structs use type parameters in angle brackets:

```lamo
fn first<T>(items: array<T>) -> T {
    return items[0]
}

struct Box<T> {
    value: T
}
```

Constraints can require built-in capabilities or a user-defined trait. Traits declare method signatures; `impl Trait for Type` supplies them:

```lamo
trait Named {
    fn name() -> string
}

struct Cat { label: string }

impl Named for Cat {
    fn name() -> string { return self.label }
}

fn show<T: Named>(item: T) -> string {
    return item.name()
}
```

Trait calls are statically dispatched. Generic types are checked at compile time and erased in the runtime representation.

## Type checking

Lamo uses hybrid type inference: local `let` types are inferred, function annotations are optional, and struct fields are annotated. Where present, type annotations are checked at compile time. This is not a promise of full static typing for every runtime value; see the repository's type-system notes for details.

