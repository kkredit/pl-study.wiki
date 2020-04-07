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

### Execution and Control Flow

- If
  - `(if predicate br1 br2)`
  - `if-let` binds the value of an expression to a variable if it's truthy
  - `when` is like `if`, but doesn't have the falsey branch and is wrapped in a `do` block, unlike
      `if`
  - `when-let` is the `when` version of `if-let`
- Case
  - `case` uses pattern matching
  - `cond` is like case, but uses tests
  - Together, these are kind of like haskell's pattern matching and guards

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
- The compilation errors are very poor Java stack traces. I hear the way to debug lisps is to
    evaluate forms directly. Hm.
- Probably due to the nature of the language, there are no errors when you (accidentally) redefine a
    function. Can see this being tricky.

## Feel
