Notes and lessons from the Haskell programming language.

# Language Features

## Data

### Data

- Immutable

### Types

- Static
- Strong
- Inferred
- Lists
  - Dynamic
  - Strings are lists of chars
- Tuples
  - Basically structs
  - A 'pair' is a 2-tuple

### Variables

## Structure and Control

### Structure

- Common patterns
  - Write very small functions that compose toghether
  - Create sets and apply filters till have solution
- Everything is a statement (where a 'statement' is that which returns something)

### Execution

- Purely functional (no side-effects)
- Lazy (don't evaluate until needed)
- Order of operations is expected, with function applications highest

### Functions

- Syntax is `funcName arg1 arg2`
- Definition is `funcName arg1 arg2 = ...`
- Function types can also be inferred
- Functions may operaton on typeclasses, so may be generic

### Typeclasses

- Types can belong to a class if they implement all the methods required for that class

### Error Handling

## Cool Things

- Ranges: interpolated lists
- List comprehensions: generated lists using a generator function, bindings, and predicates

## Tooling

- Install process is trivial on Ubuntu

## Feel
