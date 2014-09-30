See [[ Getting started ]] for OCaml installation instructions and other important details.  Please keep this page updated: if you're working on an issue, edit the *Who is working on this* field; put your name down as a *Mentor* if you're willing to act as one; add other projects that you're working on to the list.

* [Bugs and features](#bugsandfeatures)
* [Large projects](#largeprojects)
* [OPAM bulk logs](#opam-bulk-logs)
* [Other things to work on](#otherthings)

<a name="bugsandfeatures"></a>
## Bugs & Features

Some bugs and features to work on:

<a name="tailcall"></a>
### Add support for `[@tailcall]` annotations
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: 
* Mentor: 
* Who is working on this: 
* What needs to be done: It's easy at present to inadvertently turn tail calls into calls that consume stack space, leading to runtime errors when the previously tail recursive code runs out of stack.  For example, changing 

   ```ocaml
   let rec foldl op acc = function
      [] -> acc
    | x :: xs -> foldl op (op x acc) xs
   ```
   to add an exception handler

   ```ocaml
   let rec foldl op acc = function
      [] -> acc
    | x :: xs -> try foldl op (op x acc) xs with Not_found -> assert false
   ```

   changes the function so that it's no longer tail recursive.

   Proposal: add support for an annotation `[@tailcall]` that causes the compiler to emit a warning when added to a non-tail call.  For example, annotating the recursive call to `foldl` in the second implementation will result in a warning, because the call is not a tail call:

   ```ocaml
   let rec foldl op acc = function
      [] -> acc
    | x :: xs -> try foldl op (op x acc) xs [@tailcall] with Not_found -> assert false
   ```
   The suggested implementation technique is to propagate the annotation through the compiler until the point at which the tail call is detected (e.g. when `APPTERM` rather than `APPLY` is emitted).
* Status: 


<a name="tailrec"></a>
### Add support for `[@tailrec]` annotations
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: 
* Mentor: 
* Who is working on this: 
* What needs to be done: The proposed [`[@tailcall]`](#tailcall) annotation makes it possible to ensure that individual calls are in tail position.  However, it's often more convenient to annotation function bindings (e.g. `let rec` groups) rather than individual calls.  For example, we might annotate `foldl` as follows:  

   ```ocaml
   let rec foldl [@tailrec] = fun op acc -> function
      [] -> acc
    | x :: xs -> try foldl op (op x acc) xs with Not_found -> assert false
   ```

   or perhaps

   ```ocaml
   let rec foldl = fun op acc -> function
      [] -> acc
    | x :: xs -> try foldl op (op x acc) xs with Not_found -> assert false
   [@@tailrec]
   ```

   The suggested approach is to implement `[@tailrec]` in terms of `[@tailcall]`.
* Status: 






### Don't ignore the `-o` option for C files
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mantis: [6475](http://caml.inria.fr/mantis/view.php?id=6475)
* Mentor: 
* Who is working on this: 
* What needs to be done: Currently `ocamlc` ignores the `-o` option for C files.  For example, the following command creates `code.o` in the current directory, not the `build` directory.

```bash
ocamlc -c -o build/code.o src/code.c
```

The task is to take `-o` into account when compiling C.


### Insert debug info for %revapply and %apply primitives
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [6258](http://caml.inria.fr/mantis/view.php?id=6258)
* Mentor: 
* Who is working on this: 
* What needs to be done: No debug information is inserted for used in backtraces for %revapply and %apply primitives.



### Improve `-dsource`
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [6464](http://caml.inria.fr/mantis/view.php?id=6464) and [6469](http://caml.inria.fr/mantis/view.php?id=6469), but there are probably more bugs in `-dsource` than these two examples.
* Mentor: 
* Who is working on this: 
* What needs to be done: The `-dsource` flag to the compiler prints out the final form of the input source code; it's useful for developing syntax extensions, for example.  The source code produced is not always identical to the input source, but it should be strongly semantically equivalent: compiling it should (probably) give output which is identical to the results of compiling the original source.

  Unfortunately, `-dsource` (implemented in `parsing/pprintast.ml`) has degenerated over time.  The task here is to find and fix cases where the generated output doesn't match the input source, as with Mantis bugs [6464](http://caml.inria.fr/mantis/view.php?id=6464) and [6469](http://caml.inria.fr/mantis/view.php?id=6469).

`parsing/pprintast.ml` is currently written using objects and methods. However, this is unnecessary and needlessly complicates the code. Refactoring it to be a set of mutually recursive functions would be a definite improvement to the clarity of the code.
* Status: 


### Improve performance of record functional update
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [6217](http://caml.inria.fr/mantis/view.php?id=6217)
* Mentor: 
* Who is working on this: ?
* What needs to be done: OCaml records support a functional update operation, which copies a record while providing new values for some fields:

```ocaml
{ r with x = 3 }
```

The form of the generated code depends on the number of fields in the record definition: for small numbers of fields the record is copied fieldwise; where there are more fields the generated code first copies the whole record then updates fields using `caml_modify`.  The task here is to measure the performance of the two approaches to determine the right point at which to switch from one to the other, then update the compiler accordingly.



### Support explicit polymorphic types in value specifications
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* Who is working on this: Jeremy
* What needs to be done: Add support for the following syntax
```ocaml
val id: 'a . 'a -> 'a
```
which would mean the same as:
```ocaml
val id: 'a -> 'a
```
This should also be the default way to print out value specifications. This proposal should help users to appreciate the difference between the (universally quantified) type variables in value specifications and the (unification) type variables in regular type annotations (e.g. `(add : 'a -> 'a)`).


### Document the "curried" functor syntax
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: None
* Mentor: 
* Who is working on this: 
* What needs to be done: update the grammar and text of the [OCaml manual](https://github.com/ocaml/ocaml-manual) to describe the [abbreviated functor syntax](https://github.com/ocaml/ocaml/commit/9e410c0cfec2dcd9b1cda21050c593da55703e50) ([see also](https://github.com/ocaml/ocaml/commit/3d1c1adaf392f1c740c8c2015b9d1032ef3226c5)) (implemented in a recent compiler hacking session).
* Status: 


### Punning for object copying
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: None
* Mentor: 
* Who is working on this: 
* What needs to be done: Add punning for instance variable bindings in the object copying construct.  The syntax
```ocaml
{< x; y >}
```
should be equivalent to the expanded form
```ocaml
{< x = x; y = y >}
```
* Status: 


### Convert camlp4 extensions to use extension points
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: 
* Who is working on this: ???
* What needs to be done: OCaml 4.02 adds support for [extension points](https://github.com/ocaml/ocaml/blob/trunk/experimental/frisch/extension_points.txt) as a partial replacement for camlp4. A number of popular camlp4 extensions (e.g. [pa_macro](http://docs.camlcity.org/docs/godisrc/camlp5-6.07.tgz/camlp5-6.07/ocaml_src/meta/pa_macro.ml)) would be very suitable for reimplementation using extension points. Peter Zotov has written a [guide to writing extension points](http://whitequark.org/blog/2014/04/16/a-guide-to-extension-points-in-ocaml/) which could be a good starting point.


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


### Warnings-as-errors not properly flushed in the toplevel
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [6396](http://caml.inria.fr/mantis/view.php?id=6396)
* Mentor: 
* Who is working on this: 
* What needs to be done: If a warning marked as an error is emitted in the top-level by a phrase which also triggers a regular error, then the warning-error will instead be raised for the next phrase. For example,
```ocaml
$ ocaml -w +A -warn-error +A 
        OCaml version 4.02.0+dev5-2014-04-29

# class c = object   method x = 1   end;;
class c : object method x : int end

# class e = object inherit c  method x = 3 method f = 1 + "x" end;;
Warning 7: the method x is overridden.
Error: This expression has type string but an expression was expected of type
         int

# ();;
Error: Some fatal warnings were triggered (1 occurrences)
```
* Status: 


### Make the argument of n-ary constructors behave as a tuple
* Expertise: ★★★★☆
* Time: ★★★★☆
* Mantis: [6455](http://caml.inria.fr/mantis/view.php?id=6455)
* Mentor: Leo
* Who is working on this: 
* What needs to be done: Since we use the tuple syntax for n-ary constructors:
```ocaml
type t = A of int * int
```
it would make sense to let the user manipulate the argument as a real tuple:
```ocaml
let f = function A x -> (x : int * int)
let g (x : int * int) = A x
```
This requires copying the constructor's fields into a fresh tuple. There is no new syntax required for this change, but the type-checker must be changed to allow a single argument to n-ary constructors. The compilation of pattern matching and expressions must also be changed to support the creation/destruction of the associated tuple.
* Status: 


### Document new Printexc values
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mantis: None
* Mentor: 
* Who is working on this: 
* What needs to be done: 
`Printexc.get_raw_backtrace` in particular is new but is not marked as such in the ocamldoc at http://caml.inria.fr/pub/docs/manual-ocaml/libref/Printexc.html.
* Status: 


### Add a `class type of` expression
* Expertise: ★★★★☆
* Time: ★★★☆☆
* Mantis: 
* Mentor: Leo
* Who is working on this: ??
* What needs to be done: It would be useful to have a `(class type of foo)` class type expression, similar to the `(module type of Foo)` module type expression. It should take a class expression and return the class type associated with that class. This is especially useful since you cannot give classes and class types the same name.


### Name clashes ###
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [1956](http://caml.inria.fr/mantis/view.php?id=1956)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: Check all external names have a "caml_" prefix and add C macros for backwards compatibility.
* Status: Stephen added a list of the remaining name clashes to the mantis issue, and added a patch to stop `marshall_flags` from being exported.


### Archive manipulation tool
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [2375](http://caml.inria.fr/mantis/view.php?id=2375)
* Mentor: ?
* Who is working on this: 
* What needs to be done: It would be useful to have a tool that could extract, list, and describe object files (`.cmo`) within an archive file (`.cma`), in the spirit of [GNU ar](http://sourceware.org/binutils/docs/binutils/ar.html).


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


### Fix evaluation order for function arguments
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: [6316](http://caml.inria.fr/mantis/view.php?id=6136)
* Mentor: 
* Who is working on this: 
* What needs to be done: The manual says that in a function call with multiple arguments all the arguments should be evaluated before the call.  However, sometimes the generated code calls the function before evaluating all the arguments.  The behaviour should be changed to match the manual.  See the [bug report](http://caml.inria.fr/mantis/view.php?id=6136) for details.
* Status: 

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


### Integer range patterns
* Expertise: ?
* Time: ?
* Mantis: None
* Mentor:
* Who is working on this: dsheets
* What needs to be done: add support for `char`-style range for integers (`int`, `int32`, `int64` and `nativeint`)
```ocaml
let f = function
  | 0..100 -> true
  | _ -> false
```

### `exception` in lazy patterns
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: [6423](http://caml.inria.fr/mantis/view.php?id=6423)
* Mentor: Jeremy
* Who is working on this: Jeremy
* What needs to be done: The [handler-case](https://github.com/ocamllabs/compiler-hacking/wiki/Things-previously-worked-on#add-handler-case-exception-syntax) construct extends the `match` construct with exception handling:
```ocaml
match g e with
  | (x, Some y) -> f x y
  | (x, None) -> f x ""
  | exception Invalid_argument _ -> f [] ""
```
We could extend `lazy` patterns in a similar way:
```ocaml
match g e with
  | x, lazy (Some y) -> f x y
  | x, lazy None -> f x ""
  | _, lazy (exception Invalid_argument _) -> f [] ""
```
There's some relevant discussion under [Mantis 6318](http://caml.inria.fr/mantis/view.php?id=6318).
* Status: 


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


### Junior Jobs

The [Mantis bug tracker](http://caml.inria.fr/mantis/view_all_bug_page.php) contains a list of tasks that are resolvable by people unfamiliar with OCaml internals.  These are listed under the tag [`junior job`](http://caml.inria.fr/mantis/search.php?project_id=1&sticky_issues=1&sortby=last_updated&dir=DESC&highlight_changed=24&hide_status_id=90&tag_string=junior_job).


<a name="largeprojects"></a>
## Large projects

Here's a list of larger compiler-related projects.  We've outlined what needs to be done, and welcome contributions.

### [[ Add a "with" syntax for patterns ]]
### [[ Value specifications in structures ]]
### [[ Document the compiler | Compiler documentation ]]

<a name="opam-bulk-logs"></a>
## OPAM bulk logs
The [opam-bulk-logs](https://github.com/ocaml/opam-bulk-logs/) repository contains the results of attempting to build every package in OPAM.  A number of the packages fail to build, and the failures are often easy to fix.  It's often helpful to take a local copy of the log files from the [repository](https://github.com/ocaml/opam-bulk-logs), but the repository is **very large** (multiple gigabytes), so it's probably unwise to clone the entire thing, especially over shared WiFi.  Instead, you can download a single directory from GitHub using `svn export` [sic]: 

```
svn export https://github.com/ocaml/opam-bulk-logs/trunk/ubuntu-trusty/4.02.0/20140930
```

Here are some typical errors with straightforward fixes:

* Dependencies are missing.  A typical case is a missing dependency on the camlp4 preprocessor, which used to be distributed with the compiler before the 4.02.0 release.  For example, the [log for the `heptagon` package](https://github.com/ocaml/opam-bulk-logs/blob/master/20140906/roo/4.02.0/raw/heptagon#L1320) shows that it failed to build because camlp4 was not available:
  ```  
  configure: error: Please install Camlp4 with extensions (camlp4of command)
  [ERROR] The compilation of heptagon.1.00.06 failed.
  ```
  [Pull request 2635](https://github.com/ocaml/opam-repository/pull/2635) adds the missing dependency.

* External dependencies are missing.  External dependencies are non-OCaml packages on which an OPAM package depends.  They're typically installed via an operating system package manager, and are recorded in the OPAM metadata using the `depexts` field.  For example, the [log for the `opus` package](https://github.com/ocaml/opam-bulk-logs/blob/master/20140906/roo/4.02.0/raw/opus#L245-L247) shows that it failed to build because `libopus-dev` was not available:
  ```
  checking whether pkg-config knows about opus >= 1.0.0... configure: error: opus.pc not found.. Do you need to set PKG_CONFIG_PATH?
  Removing opus.0.1.0.
  [ERROR] The compilation of opus.0.1.0 failed.
  ```

  [Pull request 2642](https://github.com/ocaml/opam-repository/pull/2642) adds the missing external dependency.

* A package only builds on certain versions of OCaml.  For example the [log for `opa-base`](https://github.com/ocaml/opam-bulk-logs/blob/master/ubuntu-trusty/4.02.0/20140913/raw/opa-base#L1485-L1495) shows that it failed to build with OCaml 4.02.0:
  ```
  # + ocamlc.opt -c -warn-error A -w L -w Z -I ocamllib/libbase -I compiler -I tools -I lib -I ocamllib -I tools/build -o ocamllib/libbase/uchar.cmo ocamllib/libbase/uchar.ml
  # File "ocamllib/libbase/uchar.ml", line 45, characters 38-40:
  # Warning 3: deprecated feature: operator (or); you should use (||) instead
  # File "ocamllib/libbase/uchar.ml", line 1:
  # Error: Some fatal warnings were triggered (1 occurrences)
  # Command exited with code 2.
  ```
  [Pull request 2748](https://github.com/ocaml/opam-repository/pull/2748) adds a constraint to indicate that `opa-base` is not available for OCaml 4.02.0 

<a name="otherthings"></a>
## More
* [[ Documenting compiler internals | Compiler documentation ]]
* [[ Contribute to OCaml.org ]]
