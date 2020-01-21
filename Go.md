Notes and lessons from the Go programming language.

# Language Features

## Execution

The language is compiled, though `go run` is a one-step compiler and runner that gives the feel of
an interpreter.

## Data

- Declared (with `var`, `:=`, or `const`)
- Always initialized (explicitly, or implicitly to 0)
- Mutable by default

## Types

- Static
- Declared or inferred
- Context dependent for `const`s
- Discernable at runtime via `someVar.(type)`
- Supports "blank identifiers" `_` to ignore types and return values

## Functions

- `return` is mandatory; expressions != statements
- May have multiple return values
- May have variadic arguments
- Are first class objects
  - May be anonymous
  - May form closures
- Supports recursion
