See [[ Getting started ]] for OCaml installation instructions and other important details.  Please keep this page updated: if you're working on an issue, edit the *Who is working on this* field; put your name down as a *Mentor* if you're willing to act as one; add other projects that you're working on to the list.

## Junior Jobs

The [Mantis bug tracker](http://caml.inria.fr/mantis/view_all_bug_page.php) contains a list of tasks that are resolvable by people unfamiliar with OCaml internals.  These are listed under the tag [`junior job`](http://caml.inria.fr/mantis/search.php?project_id=1&sticky_issues=1&sortby=last_updated&dir=DESC&highlight_changed=24&hide_status_id=90&tag_string=junior_job).

##Learn OCaml in Y minutes

[Learn X in Y minutes](http://learnxinyminutes.com/) gives hands on guides to many programming languages. OCaml is not one of them but it's just [a pull request away](https://github.com/adambard/learnxinyminutes-docs)!

## Large projects

Here's a list of larger compiler-related projects, some of which we're actively working on at OCaml Labs.  We've outlined what needs to be done, and welcome contributions.

### [[ Add a "with" syntax for patterns ]]
### [[ Multicore OCaml ]]
### [[ Value specifications in structures ]]
<!-- ### [[ Macros for OCaml | Macros ]] -->
<!-- ### [[ Stackless OCaml ]] -->
<!-- ### [[ Support for immutable and UTF-8 strings | Strings ]] -->
### [[ Document the compiler | Compiler documentation ]]

## Bugs & Features

Some bugs and features to work on:

### Existential types for exceptions
* Expertise: ★★★★☆
* Time: ★★★☆☆
* Mantis: [6219](http://caml.inria.fr/mantis/view.php?id=6219)
* Mentor: Leo
* Who is working on this: 
* What needs to be done: The syntax is apparently already supported, but type checking is not yet supported.
* Status: 



### Infix constructors
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Mike McClurg, Jeremy
* What needs to be done: add support for user-defined infix constructors like (::+) or (::>). This mostly needs some small changes in the lexer and parser, as well as some simple changes to the top-level's value printer.
* Status: WIP on branch https://github.com/yallop/ocaml/tree/infix-constructors



### Fix evaluation order for function arguments
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: [6316](http://caml.inria.fr/mantis/view.php?id=6136)
* Mentor: 
* Who is working on this: 
* What needs to be done: The manual says that in a function call with multiple arguments all the arguments should be evaluated before the call.  However, sometimes the generated code calls the function before evaluating all the arguments.  The behaviour should be changed to match the manual.  See the [bug report](http://caml.inria.fr/mantis/view.php?id=6136) for details.
* Status: 







### Name clashes ###
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [1956](http://caml.inria.fr/mantis/view.php?id=1956)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: Check all external names have a "caml_" prefix and add C macros for backwards compatibility.
* Status: Stephen added a list of the remaining name clashes to the mantis issue, and added a patch to stop `marshall_flags` from being exported.


### Value printer should detect cycles ###
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [6228](http://caml.inria.fr/mantis/view.php?id=6228)
* Mentor: Leo
* Who is working on this: Stephen
* What needs to be done: Stop the value printer (i.e. the part of the toplevel that prints values) from looping dozens of times on recursive values.
```ocaml
# let rec x = `Foo x;;
val x : [> `Foo of 'a ] as 'a =
  `Foo
    (`Foo
       (`Foo
          (`Foo
             (`Foo
                (`Foo
                   (`Foo
                      (`Foo
                         (`Foo
                            (`Foo
                               (`Foo
                                  (`Foo
                                     (`Foo
                                        (`Foo
                                           (`Foo
                                              (`Foo
                                                 (`Foo
                                                    (`Foo
                                                       (`Foo
                                                          (`Foo
                                                             (`Foo
                                                                (`Foo
                                                                   (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    (`Foo
                                                                    ...))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))
```
Status: patch [submitted](http://caml.inria.fr/mantis/view.php?id=6228) to Mantis. 

### Signatured open command ###
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Stephen
* What needs to be done: Add a version of `open` which accepts a path and a signature, and only adds the members of the module that are in the signature into the environement.
```ocaml
module type S = sig val x : int end

module M = struct let x = 3 let y = 4 end

open (M : S)

(* Only M.x has been added to the environment as x *)
```
* Status: There is a patch ([signatured-open](https://github.com/lpw25/ocaml/tree/signatured-open)) that allows the above code. However, it does not yet take account of changes in the ordering of module items, so code such as
```ocaml
module type S = sig val y : int val x : int end

module M = struct let x = 3 let y = 4 end

open (M : S)

let z = x - y
```
is not handled correctly (and can result in a segmentation fault).

### Add "handler case" exception syntax ###
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Jeremy
* What needs to be done: Add the following construct
```ocaml
try 
  expr1 
with 
  Exn -> expr2
| val p -> expr3
```
The semantics of this is that if `expr1` raises `Exn` then `expr2` is evaluated. Otherwise the value of `expr1` is bound to the pattern `p` and `expr3` is evaluated. Note that this allows calls in `expr3` to be tail calls, which can be very useful.

### Give location information for warnings in ocamldoc
* Expertise: ★☆☆☆☆
* Time: ★★★☆☆
* Mantis: [5901](http://caml.inria.fr/mantis/view.php?id=5901) 
* Mentor: ???
* Who is working on this: ???
* What needs to be done: Currently ocamldoc reports warnings for problems such as unresolved cross-references, but does not report the location in the source where the problem occurred:
```
$ cat w.ml
(** the function {!bar} is called by {!foo} *)
let bar x = x + 1

(** the function {!foo} calls {!bear} *)
let foo x = bar x
$ ocamldoc w.ml
Warning: Element bear not found
```
The ocamldoc code needs to be updated to propagate location information and include it in warning messages.


### OCamldoc error location format improvements
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mantis: [4518](http://caml.inria.fr/mantis/view.php?id=4518)
* Mentor: Daniel Buenzli
* Who is working on this: ???
* What needs to be done: The format in which ocamldoc reports error locations is inconvenient for tools such as Emacs, which parse error messages and navigate to the reported source location.  See the [Mantis bug](http://caml.inria.fr/mantis/view.php?id=4518) for more details.

### Support extending existing object types
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: ???
* What needs to be done: Polymorphic variant types can be used to build other polymorphic variant types:
```ocaml
  type foo = [ `A of int | `B of float ]
  type bar = [ foo | `C of string ]
```
It would be useful to do the same thing with object types:
```ocaml
  type foo = < a: int; b: float >
  type bar = < foo; c: string >
```
Note that this will only work for exact (closed) object types.

### Constructor range
* Expertise: ?
* Time: ?
* Mantis: None
* Mentor:
* Who is working on this:
* What needs to be done: add support for `char`-style range for constructors
```ocaml
type t = A | B | C | D
let f = function
  | A..C -> 0
  | D -> 1
```

### Empty polymorphic variant type
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: ?
* Who is working on this: 
* What needs to be done: add a polymorphic variant type `[ ]` with no labels and no inhabitants (dual to the object type with no methods `< >`).  See [this discussion thread about phantom types](https://groups.google.com/forum/#!topic/fa.caml/1WCwAKPsLa0) for an example use case.


### Document `Char.unsafe_chr`
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* Mantis: [6141](http://caml.inria.fr/mantis/view.php?id=6141)
* Mentor: ?
* Who is working on this: 
* What needs to be done: The `Char` module has two functions for converting integers to characters: [chr](https://github.com/ocaml/ocaml/blob/trunk/stdlib/char.mli#L19-22), which checks that the integer is in range, and [unsafe_chr](https://github.com/ocaml/ocaml/blob/trunk/stdlib/char.mli#L48), which doesn't check.  `unsafe_chr` is currently undocumented, but is useful in speed-critical code, and should be documented.


### Archive manipulation tool
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [2375](http://caml.inria.fr/mantis/view.php?id=2375)
* Mentor: ?
* Who is working on this: 
* What needs to be done: It would be useful to have a tool that could extract, list, and describe object files (`.cmo`) within an archive file (`.cma`), in the spirit of [GNU ar](http://sourceware.org/binutils/docs/binutils/ar.html).

### Improve error reporting for functional comparisons
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* Mantis: [4539](http://caml.inria.fr/mantis/view.php?id=4539)
* Mentor: ?
* Who is working on this: [@nbraud](https://github.com/nbraud) proposed a (trivial) patch
* What needs to be done: We currently have this behaviour:
```ocaml
# sin < tan;;
Exception: Invalid_argument "equal: functional value".
```
but we'd like this behaviour
```
# sin < tan;;
Exception: Invalid_argument "compare: functional value".
```

### Support explicit polymorphic types in value specifications
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: ?
* What needs to be done: Add support for the following syntax
```ocaml
val id: 'a . 'a -> 'a
```
which would mean the same as:
```ocaml
val id: 'a -> 'a
```
This should also be the default way to print out value specifications. This proposal should help users to appreciate the difference between the (universally quantified) type variables in value specifications and the (unification) type variables in regular type annotations (e.g. `(add : 'a -> 'a)`).

### Use `String.unsafe_blit` instead of `String.blit` in `Buffer`
* Expertise: ★★☆☆☆
* Time: ★☆☆☆☆
* Mantis: [3560](http://caml.inria.fr/mantis/view.php?id=3560)
* Mentor: ?
* Who is working on this: ?
* What needs to be done: It seems that buffer already does enough checks to allow it to use `unsafe_blit` instead of `blit`. Check whether this is the case, and then either add a patch to the Mantis issue or a comment explaining why it would not be safe.


### Fix the function reported in the Invalid_argument exception in the Array module
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [4950](http://caml.inria.fr/mantis/view.php?id=4950)
* Mentor: Jeremy
* Who is working on this: ???
* What needs to be done:  various functions in the Array module report ```Invalid_argument "Array.make"``` when the arguments are invalid.  Instead they should report the function that was actually called by the user.  Files: [array.c](https://github.com/ocaml/ocaml/blob/trunk/byterun/array.c), [array.ml](https://github.com/ocaml/ocaml/blob/trunk/stdlib/array.ml), [array.mli](https://github.com/ocaml/ocaml/blob/trunk/stdlib/array.mli)
This may involve factoring out the tests for negative array sizes etc. that currently appear in several places in the OCaml and C code.

### Improve time printing and parsing functions ###
* Expertise: ★★★★☆
* Time: ★★★★☆
* Mantis: [3849](http://caml.inria.fr/mantis/view.php?id=3849)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: investigate supporting the printf/scanf-like functions [strftime](http://pubs.opengroup.org/onlinepubs/009695399/functions/strftime.html) and [strptime](http://pubs.opengroup.org/onlinepubs/009695399/functions/strptime.html).  It may be worth investigating Benoit Vaugon's [new implementation of format strings based on GADTs](http://caml.inria.fr/mantis/view.php?id=6017) for inspiration.


### Fix documentation of printf's treatment of width specifiers
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mantis: [4799](http://caml.inria.fr/mantis/view.php?id=4799)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: document [printf](http://caml.inria.fr/pub/docs/manual-ocaml/libref/Printf.html)'s treatment of width specifiers for the format specifiers `%b`, `%c` and `%a`.  Investigate the interaction of width specifiers with other format specifiers.  See the [Mantis issue](http://caml.inria.fr/mantis/view.php?id=4799) for details.
