Over the past several months I've undertaken a study of programming languages by diving into Go, Haskell, Rust, and
Clojure. This is what I've learned.

## Overall Lessons

Studying widely different languages gives one an appreciation of different programming paradigms and aspects of language
design. From these languages, I've learned a few general things.

**Opinionated can be good.** Programming may be described as communication between a human and a fancy electronic rock.
There are inevitably many layers of abstraction, and with each layer comes the possibility of a new structure or
computational paradigm. At the programming language level, a few paradigms are procedural, object oriented, functional,
and declarative. Data can be mutable or immutable, multiprocessing can be managed several ways, and programs can be
precompiled or run-time interpreted. With all this variation comes complexity. Having a language make opinionated
choices about how it will handle these questions can reduce the complexity for the programmer. One of the best ideas I
discovered during this study is [waterbed theory](http://wiki.c2.com/?WaterbedTheory), which states that "if you push
down the complexity in one part of a language or tool, there is a compensation which increases the complexity of another
part of the language or tool."

**I like types.** As a daily developer, my runtime failures are my nemesis. Adding functionality is usually the easy
part; making sure it functions in all cases, handles errors, and doesn't do what its not supposed to do is the hard
part. Having guarantees about these things at compile-time makes my heart warm. Functional languages help with this by
reducing boilerplate code and enforcing immutability. Strong types go even further by ensuring proper use of data
structures, providing memory safety (in the right type system), and preventing runtime exceptions at compile-time.

**Learning new languages makes you a better developer.** Even though I don't use Go, Haskell, Rust, or Clojure on the
job, learning these languages has introduced me to new ideas that make my daily programming better. My development style
in all languages is purer. My Bash and Ruby are more functional, and my C is architected by splitting up calculations
and I/O.

## Scramble Squares Solver

I learn well by doing, and even though the "[New language] by Example" tutorials use that approach, most of the code is
still supplied for you. In order to really put my knowledge to the test, I needed to create something original. To that
end, I implemented the same puzzle-solving program in each language as part of the deliverables for this study. This
project built on an implementation in C, the language in which I have the most experience. The repository is called
[Scramble Squares Solver](https://github.com/kkredit/scramble-squares-solver). This repo contains the source for each
solution and a writeup describing the puzzle, what makes each solution unique, and benchmarks.

## Summary of Each Language

What follows are some highlights from each language. See more on each language's specific wiki page.

<!-- Notables == tooling, language features, error handling, ecosystem -->

### Go

- Pros
  - Easy to pick up for C/C++ developers
  - Excellent multiprocessing primitives
  - Good tooling
- Cons
  - Some basic funcionality missing from standard libraries
  - Lack of generics
  - Being multiprocessing-oriented without data immutability seems like a dangerous mix
- Feel
  - C-ish but easier, safer, and more powerful
- When to use
  - A quick little tool for yourself
  - Containerized web services
  - Not for native or cross-platform applications
  - Not for embedded devices

### Haskell

- Pros
  - Excellent type system, which forces you to think carefully about the problem
  - Very helpful compiler
  - Opens your mind to a different approach to computing
- Cons
  - Mostly research oriented
  - Lacking a robust ecosystem of diverse and maintained libraries
- Feel
  - Writing Haskell feels like taking a "data structures and algorithms" class (in a good way!)
- When to use
  - To learn or do research
  - To build server-side applications
  - Might want to consider other languages for enterprise-grade projects

### Rust

- Pros
  - Memory safety
  - Good abstractions for portability and low level memory control
  - Functional-lite features while maintaining strong performance and low memory overhead
- Cons
  - If garbage collection is suitable for your situation, the memory management is a pain
  - The language learning curve is non-trivial
  - Syntax is a little clunky
- Feel
  - Strong and safe; more than a fad-language
- When to use
  - Cross platform native applications
  - Embedded systems
  - High criticality systems

### Clojure

- Pros
  - Strong macro system and concurrency support
  - Portable via the JVM platform
- Cons
  - Requires a very specific development environment and workflow
  - Lack of strong types can lead to runtime errors
  - Compiler warnings via the JVM can be difficult to parse
- Feel
  - Very unfamiliar, and harder to pick up than Haskell (at least if you don't have the perfect development setup)
  - Frustrating; I sense the power, but don't understand the language enough to appreciate it
- When to use
  - To build server-side applications
  - To build robust enterprise-grade projects
  - If you want a production-ready Lisp
