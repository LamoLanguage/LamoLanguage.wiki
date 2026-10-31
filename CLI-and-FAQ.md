# CLI and FAQ

## Common commands

| Command | What it does |
| --- | --- |
| `lamo run <file.lamo>` | Compile and run a program |
| `lamo build <file.lamo> -o <name>` | Build an executable without running it |
| `lamo check <file.lamo>` | Check parsing and types without building |
| `lamo eval <file.lamo>` | Interpret a file without compiling C |
| `lamo repl` | Start the interactive REPL |
| `lamo fmt <file.lamo>` | Format source files in place |
| `lamo test` | Run the repository test suite |
| `lamo new <project>` | Create a starter project |
| `lamo help [command]` | Show general or command-specific help |

The integrated package manager also provides `init`, `install`, `update`, `remove`, `list`, `info`, `outdated`, `lock`, `cache`, and `doctor` commands. Run `lamo help install` for current options.

## Build options and environment

`lamo run` and `lamo build` accept multiple source files and an optional `-o <output>` name. The C compiler defaults to GCC; set `LAMO_CC` to choose another compatible compiler. `--verbose` (or `LAMO_VERBOSE=1`) shows progress, `--quiet` (or `LAMO_QUIET=1`) suppresses success messages, and `--no-color` (or `LAMO_NO_COLOR=1`) disables colored diagnostics.

`lamo fmt` is an AST-based formatter: it parses source and writes canonical layout while preserving comments. It accepts multiple files. Use `--check` to show a diff and return a failure status without rewriting files.

## Which execution mode should I use?

Use `lamo run` for normal compiled execution. Use `lamo check` for a fast validation step, and `lamo eval` or `lamo repl` for quick experiments. Eval mode does not support every platform feature; GUI and HTTP server features require compiled execution.

## Do I need semicolons?

No. Semicolons are optional statement terminators. Newlines usually separate statements; use semicolons when multiple statements share one line or to clarify parsing.

## Can I convert an integer into a float with an annotation?

No. An annotation checks a type; it does not convert a value. Mixed numeric expressions such as `2 + 0.5` are supported and produce a float. Use an explicit conversion helper when you need a conversion.

## How do I choose between an enum and a struct?

Use a struct for a record with named fields. Use an enum when a value represents one of several alternatives, optionally with different payloads. `match` is the usual way to handle enum variants.

## Where are detailed references?

The [Specification](Specification) is the detailed language reference. The [standard-library API pages](Modules-and-Standard-Library) document each module, and the [Memory Model](Memory-Model) explains allocations and the optional garbage collector.

## Report an issue

For compiler behavior, documentation corrections, or feature requests, open an issue in the [LamoLanguage repository](https://github.com/arthurlamonattopro/LamoLanguage/issues). Include a small `.lamo` example and the command you ran when reporting a bug.

