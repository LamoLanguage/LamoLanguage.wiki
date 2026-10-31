# Modules and Standard Library

## Importing a module

Use a dotted path to import a standard module. The last path segment becomes the default alias, or specify one with `as`:

```lamo
import std.io
import std.math as math

print(math.sqrt(81))
```

User modules can be imported by path:

```lamo
import "geometry.lamo" as geometry

let area = geometry.circleArea(2.0)
```

Folder modules can also be addressed through their module path. The loader detects repeated imports and reports broken imported files. `pub` marks declarations intended to be part of a module public API. In the current compiler, an aliased reference to an unmarked member still works but emits a warning that this behavior may become private in a future release. Add `pub` to exports to make intent clear.

## Available standard modules

| Module | Purpose |
| --- | --- |
| `std.io` | Console input and output |
| `std.fs` | Files and directories |
| `std.path` | Path manipulation |
| `std.string` | String utilities |
| `std.math` | Numeric functions and constants |
| `std.random` | Random values and selection |
| `std.time` | Clocks and delays |
| `std.collections` | Lists, stacks, queues, maps, sets, and result helpers |
| `std.process` | Process execution and information |
| `std.env` | Environment variables |
| `std.os` | Operating-system information |
| `std.net` | HTTP client helpers |
| `std.json` | JSON parsing and serialization |
| `std.testing` | Assertions and test summaries |
| `std.debug` | Logging and diagnostics |

Import only the modules you use. Browse each API page here: [I/O](Std-Io), [filesystem](Std-Fs), [path](Std-Path), [string](Std-String), [math](Std-Math), [random](Std-Random), [time](Std-Time), [collections](Std-Collections), [process](Std-Process), [environment](Std-Env), [OS](Std-Os), [network](Std-Net), [JSON](Std-Json), [testing](Std-Testing), and [debug](Std-Debug).

## Example: reading a file

```lamo
import std.fs as fs
import std.io as io

if (fs.exists("notes.txt")) {
    io.println(fs.readText("notes.txt"))
} else {
    io.println("No notes file found")
}
```

Several filesystem functions report success as `1` and failure as `0`; `readText` returns an empty string if it cannot read the file.

## Standard library resolution

The compiler searches its configured standard-library location first, including the `LAMO_STD_DIR` override, then installed and development locations. A local `std/` folder may provide a project-specific module override. Resolution details are documented in the repository's `Standard-Library`.


