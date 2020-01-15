Notes on Robert Nystrom's [Crafting Interpreters](http://craftinginterpreters.com/)
([source](https://github.com/munificent/craftinginterpreters)).

## Chapter 1: Introduction

[Link](http://craftinginterpreters.com/introduction.html)

- The book is action instead of theory oriented. This is similar to the Lang-By-Example approaches
  I'm taking with the languages. I appreciate this. I love theory, but theory is always improved by
  grounding in experience.
- Reasons to learn how to build languages
  - Little languages are everywhere
  - Makes you a better programmer
  - It's a little magical
- Part II is a Java interpreted implementation; this is what I will do. Part III is a C compiled
  implementation. This sounds very fun, but I don't have the time right now.

## Chapter 2: A Map of the Territory

[Link](http://craftinginterpreters.com/a-map-of-the-territory.html)

- Steps in interpreting source code
  - Front end (particular to language)
    - Scanning/lexing: convert strings into meaningful tokens
    - Parsing: use language grammar to convert linear token streams into syntax trees
    - Static analysis: perform binding, enforce scope, type check, store attributes
  - Middle end (independent of language and target)
    - Intermediate representations: logical representation of code; a few standardized forms
    - Optimization: self-explanatory, but consumes a lot of the research focus
  - Back end (particular to target)
    - Code generation: reduce abstraction towards primitives of the target, whether VM or bytecode
    - Virtual machine: for bytecode languages, execute code on the real hardware
    - Runtime: provide language-specific services during program operation
- Other avenues
  - Single-pass compilers
  - Transpilers
  - Just-in-time compilers
- Compilers and interpreters: the lines are blurred
  - Compilers tranlate, but do not execute, code
  - Interpreters execute code
  - jlox, the language implemented in section II of this book, is an interpreter

## Chapter 3: The Lox Language

[Link](http://craftinginterpreters.com/the-lox-language.html)

- Lox...
  - Has C-like syntax
  - Is fairly small
  - Is dynamically typed
  - Garbage collected
  - Has features:
    - Data types (represent a value): Boolean, Number (double), String, and Nil
    - Expressions (produce a value): arithmetic, comparison, logical operations, and grouping
    - Statements (produce an effect)
    - Variables (store values)
    - Control flow (traverse statements)
    - Functions (group statements): functions are first class and support closures; declarations are
        statements
    - Classes (group data and functions):
      - True classes instead of prototypes
      - Dynamic addition of fields and methods
      - Single-inheritance
    - Standard library (implement basic functions): only `print` and `clock()`!
- Defintions
  - Argument: value passed to a function; a function call has an argument list
  - Parameter: variable storing an argument; a function declaration has a parameter list

## Chapter 4: Scanning

[Link](http://craftinginterpreters.com/scanning.html)
