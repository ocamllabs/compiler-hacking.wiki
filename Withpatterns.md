## Add a "with" syntax for patterns

* Expertise: ★★★★☆
* Time: ★★★★☆
* Mantis: None
* Mentor: Jeremy/Leo
* Who is working on this: ???
* What needs to be done: Add the following construct
```ocaml
match x with
  Foo(y, z)
| Bar y with z = 3 -> y + z
```
The `with z = 3` binds `z` to `3` if the `Bar` clause in the or-pattern matches.

See the [ocaml-patterns documentation](http://code.google.com/p/ocaml-patterns/wiki/PatternGuards) for a more detailed semantics.

Git branch: [with-patterns](https://github.com/ocamllabs/ocaml/tree/with-patterns)