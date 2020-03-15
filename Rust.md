Notes and lessons from the Rust programming language.

# Language Features

## Data

### Data

- _Immutable_ by default
- Easily printable through formatting `traits`, which optional formatting args for dec vs hex, e.g.
- Array out-of-bounds fault is an compile-time error
- Constants my be declared in any scope, and have two types:
  - `const`: unchangeable value
  - `static`: possibly mutable with a `'static` lifetime; any use is `unsafe`

### Types

- Static
- Declared or inferred
- Literals can be type annotated
- Support for tuples
- Support for `traits`, which are like typeclasses or interfaces
- Lists:
  - Array: collections of the same type; size known at compile time; signature `[T]`; on stack
  - Slice: arrays, but size _not_ known at compile time; comprised of a pointer and a length;
    signature `&[T]`
- Structs:
  - Tuple structs (basically named tuples)
  - "Classic C structs"
  - Unit structs (empty, useful for generics)
- Enums:
  - Creates a type that can be any type of struct, and even a mix! Kind of like a big `Either`. See
    [here](https://doc.rust-lang.org/stable/rust-by-example/custom_types/enum.html)
- Type aliases: `type Alias = OldTypeName;`

### Variables

- Declared with `let`; types declared or inferred
- As mentioned in the data section, variables are immutable by default; `let mut` declares mutable
  variables
- Scoped to blocks, `{}`
- Shadowing is allowed
  - Can shadow in a lower scope
  - Can shadow in same scope by redeclaring with `let`, which can also change types

## Structure and Control

### Syntax

- Uses semicolons (sadly to me)

### Execution

### Functions

- `return` is not mandatory; expressions == statements
- Only one return value, but it can be a tuple

### Objects and Interfaces

### Error Handling

- Forced by type system with `Maybe`s

## Tooling

- Installation process is simple
- Compiler warnings:
  - Helpful, and has many sensible defaults (e.g. warnings for unused variables)
  - Handy built-in conventions (e.g. no warnings for vars starting with `_`)

## Feel

Initial reaction: I expected to instantly find my next favorite language, but the syntax isn't very
pretty.
