Notes and lessons from the Clojure programming language.

# Language Features

## Data

### Data

- Immutable by default

### Types

### Variables

- Declared with `let`
  - `def` creates global mutable variables, so is to be avoided
- Shadowing is allowed
- Uses lexical scope (variable is resolved to the one in the nearest scope)

## Structure and Control

### Execution

### Functions

- Defined with `(defn name [args] (commands (of body)))`
- Evaluated with `(name arg1 arg2)`
- Clojure is functional, and tries to be purer than other lisps
- Have implicit `do`s, which are procedural
- Defined unnamed with `(fn [args] (commands (of body)))`
- Shortcuts
  - `#()` is a shortcut for `fn`, so you can do `#(+ 1 1)`
  - `%` is replaced with arguments; when multiple, `%1`, `%2`, etc
- Curried by default
- Supports closures

### Objects and Interfaces

### Error Handling

## Tooling

- [Leiningen](https://leiningen.org/) is a project automation tool--package manage, build
    configurator, etc. It was easy to setup and start using.
- The compilation errors are very poor Java stack traces.
- Probably due to the nature of the language, there are no errors when you (accidentally) redefine a
    function. Can see this being tricky.

## Feel
