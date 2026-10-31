# Lamo Language Wiki

Lamo is a small, statically checked programming language that transpiles to C and builds native executables. Its syntax is designed to stay approachable while supporting structs, enums, generics, traits, modules, and a standard library.

## Start here

- [Getting Started](Getting-Started) — install or build Lamo and run your first program.
- [Language Guide](Language-Guide) — syntax, types, functions, structs, enums, traits, and control flow.
- [Modules and Standard Library](Modules-and-Standard-Library) — imports, visibility, and built-in modules.
- [CLI and FAQ](CLI-and-FAQ) — compiler commands and common questions.

## Complete reference

- [Specification](Specification) — grammar, types, expressions, modules, built-ins, and runtime behavior.
- [Package Manager](Package-Manager) · [Editor Support](Editor-Support)
- [Memory Model](Memory-Model) · [Type System](Type-System) · [Generics Design](Generics-Design) · [Style Guide](Style-Guide)
- [Compiler Architecture](Compiler-Architecture) · [Project Layout](Project-Layout) · [Standard Library](Standard-Library)

### Standard-library API pages

[Collections](Std-Collections) · [Debug](Std-Debug) · [Environment](Std-Env) · [Filesystem](Std-Fs) · [I/O](Std-Io) · [JSON](Std-Json) · [Math](Std-Math) · [Networking](Std-Net) · [OS](Std-Os) · [Path](Std-Path) · [Process](Std-Process) · [Random](Std-Random) · [String](Std-String) · [Testing](Std-Testing) · [Time](Std-Time)

## At a glance

```lamo
struct Player {
    name: string,
    hp: int
}

impl Player {
    fn damage(amount: int) {
        self.hp -= amount
    }
}

fn main() {
    let hero = Player { name: "Ada", hp: 100 }
    hero.damage(25)
    print(hero.name)
    print(hero.hp)
}
```

Lamo source files use the `.lamo` extension. The compiler checks the program, generates C, and invokes a C compiler such as GCC to produce a native program.

## More documentation

This wiki is a user-facing reference based on the repository documentation and implementation. The [source repository](https://github.com/arthurlamonattopro/LamoLanguage) contains the compiler, examples, tests, and canonical documents. The Specification page retains the detailed spec; its original version header is historical and was not kept in sync with all later changes. Check its changelog and the current implementation when version-specific precision matters.

