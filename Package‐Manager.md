# Package Manager

Lamo includes a package manager in the `lamo` executable. Packages are Git repositories recorded in `lamo.pkg`; installed sources are placed in the configured packages directory (by default `lamo_modules`).

## Initialize a project

```sh
lamo init my_app
```

This creates `lamo.pkg`, a starter `main.lamo` if one is not already present, a `.gitignore` if needed, and the packages directory. `lamo new my_app` creates a project directory and starter files.

## Manifest format

```ini
name = my_app
version = 0.1.0
packages_dir = lamo_modules

[dependencies]
json_tools = owner/json-tools@v1.2.0
```

The dependency key is the local alias. The value is `owner/repository` with an optional `@ref` (branch, tag, or commit reference). Unknown manifest keys are ignored for forward compatibility.

## Commands

```sh
lamo install owner/repository       # add and install a dependency
lamo install owner/repository@v1.0  # install a specific ref
lamo install owner/repository json  # choose the local alias
lamo install                        # install all manifest dependencies
lamo update [alias]                 # update one or all dependencies
lamo remove alias                   # remove a dependency and its install
lamo list                           # show project and dependency state
lamo info alias                     # inspect one dependency
lamo outdated                       # check for remote updates
lamo lock                           # refresh lamo.lock
lamo cache list                     # list cached repositories
lamo cache clean                    # clean the package cache
lamo doctor                         # inspect package-manager setup
```

Run `lamo help <command>` for command-specific options. Package commands require a project manifest, except initialization and cache operations.

## Lockfile and reproducible installs

`lamo.lock` records resolved commits for dependencies. `install` uses the lockfile when possible; `update` fetches newer revisions and refreshes it. The generated `.gitignore` currently ignores both the packages directory and lockfile. For reproducible installs, remove `lamo.lock` from `.gitignore` and commit it.

## Importing dependencies

Import a dependency using its module path and source layout. Imports are resolved relative to the importing file and project layout. See [Modules and Standard Library](Modules-and-Standard-Library) for import resolution and aliases.
