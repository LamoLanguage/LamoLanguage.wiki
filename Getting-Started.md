# Getting Started

## What you need

To build Lamo from source, install a C99-compatible compiler (GCC or Clang) and `make`. Python 3 is optional; the repository includes generated runtime files.

## Build the compiler

```sh
git clone https://github.com/arthurlamonattopro/LamoLanguage.git
cd LamoLanguage
make
```

This builds the `lamo` compiler. On Windows, use the repository's supported build instructions and PowerShell test script.

## Create and run a program

Save this as `hello.lamo`:

```lamo
fn main() {
    print("Hello, Lamo!")
}
```

Run it with:

```sh
lamo run hello.lamo
```

`lamo run` compiles and executes the program. To check syntax and types without building, use `lamo check hello.lamo`. To build a standalone executable, use `lamo build hello.lamo -o hello`.

## A small example

```lamo
fn greet(name: string) -> string {
    return "Hello, " + name
}

fn main() {
    let names = ["Ada", "Grace"]
    let i = 0

    while (i < names.len()) {
        print(greet(names[i]))
        i += 1
    }
}
```

This example uses a function, an inferred local variable, an array, a loop, and string concatenation. Semicolons are optional at the end of statements.

## Try the interpreter or REPL

```sh
lamo eval hello.lamo
lamo repl
```

`eval` runs through Lamo's tree-walking interpreter without invoking a C compiler. Some platform features, including GUI and HTTP server functionality, are not available in eval mode. The REPL evaluates expressions interactively; enter `.exit` or `.quit` to leave.

## New projects and packages

```sh
lamo new my_app
cd my_app
lamo run main.lamo
```

For package commands, use `lamo help` or `lamo help install`. Dependencies are declared and managed through the integrated package manager.

