Other reading resources:

## Programming Languages

- [A key paper in language development](https://homepages.inf.ed.ac.uk/wadler/papers/papers-we-love/landin-next-700.pdf)
- [On complexity (Waterbed Theory)](http://wiki.c2.com/?WaterbedTheory)
- [Haskell vs. Go vs. OCaml](https://pl-rants.net/posts/haskell-vs-go-vs-ocaml-vs/)
- [Wikipedia: Programming Language Comparisons](https://en.wikipedia.org/wiki/Comparison_of_programming_languages)
- [Category Theory for Programmers](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/)
- [Functional Programming in Bash](https://github.com/ssledz/bash-fun)
- [Lisp and Haskell](https://markkarpov.com/post/lisp-and-haskell.html)
- [Flow Charts of Programming Constructs](https://www.progsbase.com/blog/flow-charts-of-programming-language-constructs/)
- [Fearless Concurrency: Clojure, Rust, Pony, Erlang, and Dart](https://sites.google.com/a/athaydes.com/renato-athaydes/posts/fearlessconcurrencyhowclojurerustponyerlanganddartletyouachievethat)
- [Functional Thinking: IBM Blog Series](https://www.ibm.com/developerworks/java/library/j-ft5/index.html)
- [Erlang and Distributed Systems](https://corecursive.com/012-erlang-and-distributed-systems-with-steven-proctor/)
- [Grokking Simplicity](https://www.manning.com/books/grokking-simplicity)

## Learn X in Y Minutes

- [Go](https://learnxinyminutes.com/docs/go/)
- [Haskell](https://learnxinyminutes.com/docs/haskell/)
- [Rust](https://learnxinyminutes.com/docs/rust/)
- [Clojure](https://learnxinyminutes.com/docs/clojure/)
- [Clojure Macros](https://learnxinyminutes.com/docs/clojure-macros/)

## Podcasts

### Series

- [CoRecursive](https://corecursive.com/)
- [New Rustacean](https://newrustacean.com/) -- haven't listened to yet

### Episodes

- [Bjarne Stroustrup: C++](https://lexfridman.com/bjarne-stroustrup/) -- lots of general PL talk
- [Folds and Corecursion](https://corecursive.com/046-don-and-adam-folds/)
- [Algebraic Domain Modelling using Functions With Debashish Ghosh](https://corecursive.com/005-algebraic-domain-modelling-using-functions-with-debashish-ghosh/)
  - Focus on verbs and behavior instead of nouns; related behaviors go in one module (e.g. typeclass)
  - Steps of domain modeling:
    - Establish algebra of behaviors
    - Refine the algebra
    - Organize behaviors into modules
    - Think of compositionality
- [Gene Kim and Clojure](https://www.functionalgeekery.com/episode-128-gene-kim/)

## Go

- [Interfaces in Go](https://jordanorelli.com/post/32665860244/how-to-use-interfaces-in-go)
- [Error handling in Go](https://blog.golang.org/error-handling-and-go)
- [Effective Go](https://golang.org/doc/effective_go.html)
- [Problems with Go](https://fasterthanli.me/blog/2020/i-want-off-mr-golangs-wild-ride/)
  - Example of ["Waterbed Theory"](http://wiki.c2.com/?WaterbedTheory). Go is "simple", but this
    makes doing certain things complicated. Rather reinforces that Go is meant for Unix-y web
    services, and is awkward for certain other applications.
- [Go Bug Causes Problems at LetsEncrypt](https://www.zdnet.com/article/lets-encrypt-to-revoke-3-million-certificates-on-march-4-due-to-bug/)
  - The bug: [Github link](https://github.com/letsencrypt/boulder/commit/aa01f4d0eb9a871e5de097089e3278a966bed00b)
  - Exhibits the danger of passing by reference. Since references are automatically referenced and
      dereferenced, this type of bug is very easy to write.

## Haskell

- [Haskell in Production](http://www.stephendiehl.com/posts/production.html)
- [Scripting with Haskell](https://www.youtube.com/watch?v=hMQtGzJFV_8)
- [Haskell-ish Web Languages: Elm and PureScript](https://www.slant.co/versus/380/389/~elm_vs_purescript)
- [Writing Performant Functional Code](https://dzone.com/articles/high-performance-functional-programming-through-ef)
- [Option (in Rust) vs Maybe (in Haskell)](https://notes.iveselov.info/cheatsheet-rust-option-vs-haskell-maybe)

## Rust

- [The Book (documentation)](https://doc.rust-lang.org/book/)
- [Strings in Rust](https://fasterthanli.me/blog/2020/working-with-strings-in-rust/)
- [Allocations in Rust](https://speice.io/2019/02/understanding-allocations-in-rust.html)
- [A Half-hour to Learn Rust](https://fasterthanli.me/blog/2020/a-half-hour-to-learn-rust/)
- [Option (in Rust) vs Maybe (in Haskell)](https://notes.iveselov.info/cheatsheet-rust-option-vs-haskell-maybe)
- [Secure Rust Guide](https://anssi-fr.github.io/rust-guide/)
- [App Architecture in Rust](https://dpc.pw/how-i-structure-my-apps-in-rust-and-other-languages)
- [Error Handling in Rust](http://sled.rs/errors)

## Clojure

- [Rationale for Design](https://clojure.org/about/rationale)
- [Clojure Newbie Guide](https://www.clojurenewbieguide.com/)
- [Clojure Made Simple (Video)](https://www.youtube.com/watch?v=VSdnJDO-xdg&feature=youtu.be)
- [Simple build and run process](https://clojurebridge.org/community-docs/docs/getting-started/helloworld/)
