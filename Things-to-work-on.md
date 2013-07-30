See [[Getting started]] for OCaml installation instructions and other important details.  Please keep this page updated: if you're working on an issue, edit the *Who is working on this* field; put your name down as a *Mentor* if you're willing to act as one; add other projects that you're working on to the list.

Some bugs and features to work on:

### Infix constructors
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Mike McClurg
* What needs to be done: add support for user-defined infix constructors like (::+) or (::>). This mostly needs some small changes in the lexer and parser, as well as some simple changes to the top-level's value printer.
* Status: WIP on branch https://github.com/mcclurmc/ocaml/tree/infix-constructors


### Add code_of_unix_error() to C interface of Unix module
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [Mantis: 4919](http://caml.inria.fr/mantis/view.php?id=4919)
* Mentor: Jeremy
* Who is working on this: vbmithr (DONE: Extended goswin's patch to the win32 version of unixsupport.{c,h}, wrote a simple test program for it and updated the issue on Mantis.)
* What needs to be done: add an inverse of the `unix_error_of_code` function to [unixsupport.c](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/unix/unixsupport.c), [unixsupport.h](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/unix/unixsupport.h) and the corresponding Windows files ([unixsupport.c](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/win32unix/unixsupport.c), [unixsupport.h](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/win32unix/unixsupport.h)).

### Properly handle integer literals that are too large
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [Mantis: 3582](http://caml.inria.fr/mantis/view.php?id=3582)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: currently the literal denoting the integer following the highest representable value at a particular type is treated as a negative value:

```ocaml
# 4611686018427387904;;
- : int = -4611686018427387904
# 9223372036854775808L;;
- : int64 = -9223372036854775808L
# 2147483648l;;
- : int32 = -2147483648l
```

Instead all out-of-range integer literals should be treated as errors:

```ocaml
# 4611686018427387904;;
Characters 0-19:
  4611686018427387904;;
  ^^^^^^^^^^^^^^^^^^^
Error: Integer literal exceeds the range of representable integers of type int
```

See the discussion in [Mantis 3302](http://caml.inria.fr/mantis/view.php?id=3302) for why this is not entirely trivial.


### Improve "class should be virtual" message
* Expertise: ★★☆☆☆
* Time: ★☆☆☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Stephen
* What needs to be done: Give a more sensible error message for the case that a method is declared virtual within an immediate object. E.g.
```ocaml
# let o = object method virtual foo : int end;;
Error: This class should be virtual.
       The following methods are undefined : foo
```

### Fix the function reported in the Invalid_argument exception in the Array module
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [Mantis: 4950](http://caml.inria.fr/mantis/view.php?id=4950)
* Mentor: Jeremy
* Who is working on this: ???
* What needs to be done:  various functions in the Array module report ```Invalid_argument "Array.make"``` when the arguments are invalid.  Instead they should report the function that was actually called by the user.  Files: [array.c](https://github.com/ocaml/ocaml/blob/trunk/byterun/array.c), [array.ml](https://github.com/ocaml/ocaml/blob/trunk/stdlib/array.ml), [array.mli](https://github.com/ocaml/ocaml/blob/trunk/stdlib/array.mli)

This may involve factoring out the tests for negative array sizes etc. that currently appear in several places in the OCaml and C code.

### Check the return code of lseek ####
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 5350](http://caml.inria.fr/mantis/view.php?id=5350)
* Mentor: ???
* Who is working on this: moved to close report as superfluous (regardless of codebase analysis)
* What needs to be done: check the return code of `lseek` in the [`read_trailer`](https://github.com/ocaml/ocaml/blob/trunk/byterun/startup.c#L91) function and report a suitable error.

### Highly misleading error message when printing backtrace after chdir
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* [Mantis: 4788](http://caml.inria.fr/mantis/view.php?id=4788)
* Mentor: ???
* Who is working on this:
* What needs to be done: 
Here's what normally happens (and the behaviour we want) when a program terminates with an uncaught exception:

```
$ cat foo.ml
let g () =
  raise (Failure "???")

let () = g ()
$ ocamlc -g foo.ml -o foo
$ OCAMLRUNPARAM=b ./foo
Fatal error: exception Failure("???")
Raised at file "foo.ml", line 2, characters 8-23
Called from file "foo.ml", line 4, characters 9-13
```

Here's what happens if the program changes directory before the exception is raised:

```
$ cat bar.ml
let g () =
  Sys.chdir "/var";
  raise (Failure "???")

let () = g ()
$ ocamlc -g bar.ml -o bar$ OCAMLRUNPARAM=b ./bar
Fatal error: exception Failure("???")
(Program not linked with -g, cannot print stack backtrace)
```
Perhaps we need to store the full executable name at startup time to ensure that the executable can be located during backtrace printing.


### Improve time printing and parsing functions ###
* Expertise: ★★★★☆
* Time: ★★★★☆
* [Mantis: 3849](http://caml.inria.fr/mantis/view.php?id=3849)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: investigate supporting the printf/scanf-like functions [strftime](http://pubs.opengroup.org/onlinepubs/009695399/functions/strftime.html) and [strptime](http://pubs.opengroup.org/onlinepubs/009695399/functions/strptime.html).  It may be worth investigating Benoit Vaugon's [new implementation of format strings based on GADTs](http://caml.inria.fr/mantis/view.php?id=6017) for inspiration.


### Fix documentation of printf's treatment of width specifiers
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* [Mantis: 4799](http://caml.inria.fr/mantis/view.php?id=4799)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: document [printf](http://caml.inria.fr/pub/docs/manual-ocaml/libref/Printf.html)'s treatment of width specifiers for the format specifiers `%b`, `%c` and `%a`.  Investigate the interaction of width specifiers with other format specifiers.  See the [Mantis issue](http://caml.inria.fr/mantis/view.php?id=4799) for details.




### Name clashes ###
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* [Mantis: 1956](http://caml.inria.fr/mantis/view.php?id=1956)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: Check all external names have a "caml_" prefix and add C macros for backwards compatibility.

### Error-enabled warnings are always on line 1 ###
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Raphael
* What needs to be done: Remove the line number from error enabled warnings, or better yet, use the location of the warning itself.
```
$ cat error.ml

let a () = 3
let b () = 4
let c () = a(); b()
$ ocamlc -warn-error A error.ml
File "error.ml", line 4, characters 11-14:
Warning 10: this expression should have type unit.
File "error.ml", line 1:
Error: Error-enabled warnings (1 occurrences)
```

### Value printer should detect cycles ###
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: ???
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

### Add Nick Benton's exception syntax ###
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: ???
* What needs to be done: Add the following construct
```ocaml
try x = expr1 in
  expr2
with Exn -> expr3
```
The semantics of this is that if `expr1` raises `Exn` then `expr3` is evaluated. Otherwise the value of `expr1` is bound to `x` and `expr2` is evaluated. Note that this allows calls in `expr2` to be tail calls, which can be very useful.

### Add a "with" syntax for or-patterns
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

### Give location information for warnings in ocamldoc
* Expertise: ★☆☆☆☆
* Time: ★★★☆☆
* [Mantis: 5901](http://caml.inria.fr/mantis/view.php?id=5901) 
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

### Camlp4FoldGenerator has inadequate support for abstract types
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* [Mantis: 5650](http://caml.inria.fr/mantis/view.php?id=5650)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: Camlp4FoldGenerator generates traversal/visitor objects from type definitions, with one method for each type.  However, it doesn't support the case where some of the types used are abstract.  The generator should be updated to generate a virtual method for each abstract type.

### OCamldoc error location format improvements
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* [Mantis: 4518](http://caml.inria.fr/mantis/view.php?id=4518)
* Mentor: Daniel Buenzli
* Who is working on this: ???
* What needs to be done: The format in which ocamldoc reports error locations is inconvenient for tools such as Emacs, which parse error messages and navigate to the reported source location.  See the [Mantis bug](http://caml.inria.fr/mantis/view.php?id=4518) for more details.

### Big_int and Num "of_string" functions don't support hexadecimal etc.
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* [Mantis: 4323](http://caml.inria.fr/mantis/view.php?id=4323), [3599](http://caml.inria.fr/mantis/view.php?id=3599)
* Mentor: ???
* Who is working on this: patch submitted by zoep earlier today
* What needs to be done: The `int_of_string` function, and the corresponding functions in `Int64`, `Int32` and `Nativeint` support a variety of formats: decimal, binary, octal, hexadecimal, underscore-separated, etc.  The corresponding functions in `Num` and `Big_int` only support simple decimal literals, but should support the full range of formats

```
# int_of_string "68";;
- : int = 68
# int_of_string "0x44";;
- : int = 68
# #load "nums.cma";;
# Big_int.big_int_of_string "68";;
- : Big_int.big_int = <abstr>
# Big_int.big_int_of_string "0x44";;
Exception: Failure "invalid digit".
```

### Add command-line options to stop the compiler at certain stages
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* [Mantis: 6102](http://caml.inria.fr/mantis/view.php?id=6102)
* Mentor: ???
* Who is working on this: Jon Ludlam / Euan Harris
* What needs to be done: It would be occasionally useful to stop compilation just after parsing, or just after type-checking but without outputting anything unless there are errors, etc. A regular way to support this would be to allow stopping after any phase of the compiler (or at least: parsing, typing, lambda and cmm).

### The toplevel should have a -no-init option
* Expertise: ★★☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 6071](http://caml.inria.fr/mantis/view.php?id=6071)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: Add a "-no-init" option to the toplevel that prevents loading a ".ocamlinit" file.

### Add "-impl-suffix" and "-intf-suffix" options to ocamldep
* Expertise: ★★☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 3725](http://caml.inria.fr/mantis/view.php?id=3725)
* Mentor: ???
* Who is working on this: vbmithr
* What needs to be done: Add "-impl-suffix" and "-intf-suffix" options to ocamldep that specify additional file extensions to be treated as ".ml" and ".mli" files respectively. This would make it much easier for ocamldep to handle generated source files. "-impl-suffix" should probably also be added to the compiler.

### Add "Filename.get_extension"
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 5807](http://caml.inria.fr/mantis/view.php?id=5807)
* Mentor: ???
* Who is working on this: Jon Ludlam / Euan Harris
* What needs to be done: The is a Filename.chop_extension function that returns the part of the filename without the extension (e.g. "foo" from "foo.mli"). A function that returned the extension would also be useful.

### Allow omission of some module name in patterns
* Note: this is already possible! (Although it gives a warning 40 that could be suppressed in certain cases.)
* Expertise: 
* Time: 
* no mantis
* Mentor: ???
* Who is working on this: ???
* It is possible to write `{ Foo.a; b; c; }` in pattern thus omitting the repetition of `Foo`. It would be useful to be able to write `match x with Foo.A -> … | B -> … | C -> …` thus omiting the repetition of `Foo`.
