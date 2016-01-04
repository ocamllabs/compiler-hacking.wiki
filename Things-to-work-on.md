See [[ Getting started ]] for OCaml installation instructions and other important details.  Please keep this page updated: if you're working on an issue, edit the *Who is working on this* field; put your name down as a *Mentor* if you're willing to act as one; add other projects that you're working on to the list.

* [Flambda projects](#flambda)
* [Other bugs and features](#bugsandfeatures)
* ["Junior Jobs"](#juniorjobs)
* [Large projects](#largeprojects)
* [[ OPAM bulk logs ]]
* [Code review of existing pull requests](#codereview)
* [Other things to work on](#otherthings)

<a name="flambda"></a>
## FLambda projects

The
[compiler-hacking label](https://github.com/OCamlPro/flambda-task-force/labels/compiler-hacking) in the flambda repository includes additional suggestions.

### Test/benchmark FLambda on existing OCaml programs
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mentor: Leo
* What needs to be done: The FLambda branch adds a whole new optimising phase to the OCaml compiler, intended to improve inlining in particular. It is being actively tested and benchmarked in order for it to be merged upstream in the next couple of weeks (in time for the OCaml 4.03 release). This effort would be greatly helped by testing and benchmarking existing OCaml programs with FLambda and OCaml trunk. Flambda can be found [here](https://github.com/chambart/ocaml-1) in the flambda_trunk branch. Any issues or regressions can be reported [here](https://github.com/OCamlPro/flambda-task-force).

### Investigate the performance of flambda on the [tsdl example](#performanceregression)
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: http://caml.inria.fr/mantis/view.php?id=7067
* Mentor: Mark/Leo
* Who is working on this: 
* What needs to be done: Besides tracking down the [performance problem in 4.02.3](#performanceregression), it would be useful to investigate how the flambda branch performs on the same code.

  The `flambda` branch is available in the [`chambart/ocaml-1`](https://github.com/chambart/ocaml-1) fork.  Please use the flags: `-inline 50 -inline-call-cost 50 -unroll 1`.  If it takes ages:

    (a) compile with -dtimings to see which part of the compiler is taking ages;

    (b) if it is the middle-end passes taking ages, please set `FLAMBDA_VERBOSE` in the environment to some value, rerun the compilation with `-dflambda` and save the stderr; if it's the backend, just use `-dflambda` without the environment variable and save the stderr.

    (c) Report findings to the [flambda issue tracker](https://github.com/OCamlPro/flambda-task-force/issues).

### Support segmentation faults in the FLambda branch
* Expertise: ★★★★☆
* Time: ★★☆☆☆
* Issue: https://github.com/OCamlPro/flambda-task-force/issues/24
* Mentor: Mark/Leo
* Who is working on this: 
* See the [issue](https://github.com/OCamlPro/flambda-task-force/issues/24) for details.

  It's sometimes useful for debugging purposes to have a way of reliably triggering segfaults.  The current approach (coercing `0` to a pointer and then writing to it) is statically detected as an error with the flambda branch, so a new approach is needed.

### Make ocamlobjinfo work with the flambda branch
* Expertise: ★★★☆☆
* Time: ★★★★☆
* Issue: https://github.com/OCamlPro/flambda-task-force/issues/92
* Mentor: Mark/Leo
* Who is working on this: [@marklrh](https://github.com/marklrh)
* See the [issue](https://github.com/OCamlPro/flambda-task-force/issues/92) for details.

  The worst part of this is probably fixing the Makefiles.  They must
  be fixed properly (in particular, the lists of object files making
  up Flambda should not be duplicated, but shared with the toplevel
  Makefile.shared).

  The rest is easy: in the Cmx_format.unit_infos type there is a field
  called ui_export_info, of type Export_info.t.  The Export_info
  module has a printer that can be used with Format, e.g.

  ```ocaml
    Format.eprintf "%a" Export_info.print_all cmx.ui_export_info
  ```
* Status: Makefile is fixed.

<a name="bugsandfeatures"></a>
## Bugs & Features

Some bugs and features to work on:

<a name="performanceregression"></a>
### Investigate why the OCaml 4.02.3 compiler is sometimes much slower than 4.01.0
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: http://caml.inria.fr/mantis/view.php?id=7067
* Mentor: 
* Who is working on this: 
* What needs to be done: Compiling [tsdl](http://erratique.ch/software/tsdl) takes significantly (30 times!) longer with OCaml 4.02.3 than with 4.01.0.  One way to track down the source of the slowdown is to use [git bisect](https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git#Binary-Search) on the compiler sources.  The [opam-compiler-conf script](https://github.com/gasche/opam-compiler-conf) may prove useful.  
  
  **Update**: The slowdown could be narrowed to the range between 4.01.0 and 4.02.0+rc1. However, during bisecting in this range, compiler fails to build for some commits for different reasons...

  **Update**: the commit [da96fcb]
    (https://github.com/ocaml/ocaml/commit/da96fcb1d0df19a764c36774cc5cbae7a7827026) caused the problem


### Warn when a `let rec` function is not recursive
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: 
* Mentor:
* Who is working on this: 
* What needs to be done: Currently, there is no warning when a recursive functions are not invoked recursively. This could lead to difficult to debug behaviors. For example:

    ```ocaml
    # let foo x = print_int x;;
    val foo : int -> unit = <fun>
    # let rec loop = function
        | [] -> ()
        | x::xs -> foo (x);; (* Recursive call missed? *)
    val loop : int list -> unit = <fun>
    ```
The following warning should be displayed:

    ```ocaml
    Warning ??: Recursive function 'loop' is not invoked recursively.
    ```

There is a range of possibilities for warning about groups of functions bound with 'let rec'.  For example, it might be helpful to issue a warning indicating that the following group

```ocaml
    let rec x = fun () -> (x; ())
    and y = fun () -> (z; ())
    and z = fun () -> (y; ())
```

can be broken up into two cliques:

```ocaml
    let rec x = fun () -> (x; ()) in
    let rec y = fun () -> (z; ())
    and z = fun () -> (y; ())
```

* Status:

### Allow recursive bindings with `_`
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: 
* Mentor: Leo
* Who is working on this: 
* What needs to be done: Currently, you cannot use `_` in recursive bindings:

    ```ocaml
    # let rec _ = () and x = 3;;
    Characters 8-9:
      let rec _ = () and x = 3;;
              ^
    Error: Only variables are allowed as left-hand side of `let rec'
    ```

  This is because patterns aren't allowed there, only variables. Really `_` should be considered a variable in this context.
* Status:



<a name="tailrec"></a>
### Add support for `[@tailrec]` annotations
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: 
* Mentor: 
* Who is working on this: 
* What needs to be done: The new `[@tailcall]` annotation makes it possible to ensure that individual calls are in tail position.  However, it's often more convenient to annotation function bindings (e.g. `let rec` groups) rather than individual calls.  For example, we might annotate `foldl` as follows:  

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



### Insert debug info for %revapply and %apply primitives
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [6258](http://caml.inria.fr/mantis/view.php?id=6258)
* Mentor: 
* Who is working on this: 
* What needs to be done: No debug information is inserted for used in backtraces for %revapply and %apply primitives.
* Status:



### Improve `-dsource`
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [6464](http://caml.inria.fr/mantis/view.php?id=6464) and [6469](http://caml.inria.fr/mantis/view.php?id=6469), but there are probably more bugs in `-dsource` than these two examples.
* Mentor: 
* Who is working on this: [dsheets](https://github.com/dsheets/)
* What needs to be done: The `-dsource` flag to the compiler prints out the final form of the input source code; it's useful for developing syntax extensions, for example.  The source code produced is not always identical to the input source, but it should be strongly semantically equivalent: compiling it should (probably) give output which is identical to the results of compiling the original source.

  Unfortunately, `-dsource` (implemented in `parsing/pprintast.ml`) has degenerated over time.  The task here is to find and fix cases where the generated output doesn't match the input source, as with Mantis bugs [6464](http://caml.inria.fr/mantis/view.php?id=6464) and [6469](http://caml.inria.fr/mantis/view.php?id=6469).

  `parsing/pprintast.ml` is currently written using objects and methods. However, this is unnecessary and needlessly complicates the code. Refactoring it to be a set of mutually recursive functions would be a definite improvement to the clarity of the code.
* Status: 



### Improve performance of record functional update
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [6217](http://caml.inria.fr/mantis/view.php?id=6217)
* Mentor: 
* Who is working on this: [Armaël](https://github.com/Armael)
* What needs to be done: OCaml records support a functional update operation, which copies a record while providing new values for some fields:

    ```ocaml
    { r with x = 3 }
    ```

  The form of the generated code depends on the number of fields in the record definition: for small numbers of fields the record is copied fieldwise; where there are more fields the generated code first copies the whole record then updates fields using `caml_modify`.  The task here is to measure the performance of the two approaches to determine the right point at which to switch from one to the other, then update the compiler accordingly.
* Status:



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
* Status:



### Document the "curried" functor syntax
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: None
* Mentor: 
* Who is working on this: 
* What needs to be done: update the grammar and text of the [OCaml manual](https://github.com/ocaml/ocaml-manual) to describe the [abbreviated functor syntax](https://github.com/ocaml/ocaml/commit/9e410c0cfec2dcd9b1cda21050c593da55703e50) ([see also](https://github.com/ocaml/ocaml/commit/3d1c1adaf392f1c740c8c2015b9d1032ef3226c5)) (implemented in a recent compiler hacking session).
* Status: 


### Document the `-opaque` option of `ocamlopt` and add `OCAMLPARAM` support
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆
* Mantis: [6955](http://caml.inria.fr/mantis/view.php?id=6955)
* Mentor: 
* Who is working on this: 
* What needs to be done: Add a description of the new `-opaque` option (added in [this pull request](https://github.com/ocaml/ocaml/pull/30)) to the [OCaml manual](https://github.com/ocaml/ocaml-manual) and to the `ocamlopt` man page. Add support for setting this option using the `OCAMLPARAM` environment variable.
* Status:



### Convert camlp4 extensions to use extension points
* Expertise: ★★★☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: 
* Who is working on this: ???
* What needs to be done: OCaml 4.02 adds support for [extension points](https://github.com/ocaml/ocaml/blob/trunk/experimental/frisch/extension_points.txt) as a partial replacement for camlp4. A number of popular camlp4 extensions (e.g. [pa_macro](http://docs.camlcity.org/docs/godisrc/camlp5-6.07.tgz/camlp5-6.07/ocaml_src/meta/pa_macro.ml)) would be very suitable for reimplementation using extension points. Peter Zotov has written a [guide to writing extension points](http://whitequark.org/blog/2014/04/16/a-guide-to-extension-points-in-ocaml/) which could be a good starting point.
* Status:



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
* Status:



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
* Status:



### Fix the function reported in the Invalid_argument exception in the Array module
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: [4950](http://caml.inria.fr/mantis/view.php?id=4950)
* Mentor: Jeremy
* Who is working on this: ???
* What needs to be done:  various functions in the Array module report ```Invalid_argument "Array.make"``` when the arguments are invalid.  Instead they should report the function that was actually called by the user.  Files: [array.c](https://github.com/ocaml/ocaml/blob/trunk/byterun/array.c), [array.ml](https://github.com/ocaml/ocaml/blob/trunk/stdlib/array.ml), [array.mli](https://github.com/ocaml/ocaml/blob/trunk/stdlib/array.mli)

  This may involve factoring out the tests for negative array sizes etc. that currently appear in several places in the OCaml and C code.
* Status:



### Improve time printing and parsing functions ###
* Expertise: ★★★★☆
* Time: ★★★★☆
* Mantis: [3849](http://caml.inria.fr/mantis/view.php?id=3849)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: investigate supporting the printf/scanf-like functions [strftime](http://pubs.opengroup.org/onlinepubs/009695399/functions/strftime.html) and [strptime](http://pubs.opengroup.org/onlinepubs/009695399/functions/strptime.html).  It may be worth investigating Benoit Vaugon's [new implementation of format strings based on GADTs](http://caml.inria.fr/mantis/view.php?id=6017) for inspiration.
* Status:



### Fix documentation of printf's treatment of width specifiers
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mantis: [4799](http://caml.inria.fr/mantis/view.php?id=4799)
* Mentor: ???
* Who is working on this: ???
* What needs to be done: document [printf](http://caml.inria.fr/pub/docs/manual-ocaml/libref/Printf.html)'s treatment of width specifiers for the format specifiers `%b`, `%c` and `%a`.  Investigate the interaction of width specifiers with other format specifiers.  See the [Mantis issue](http://caml.inria.fr/mantis/view.php?id=4799) for details.
* Status:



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
* Who is working on this: superbobry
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
* Status: see [comments](http://caml.inria.fr/mantis/view.php?id=5901) on Mantis.



### Support [] as a constructor name
* Expertise: ★★☆☆☆
* Time: ★☆☆☆☆
* Mentor: Jeremy
* Who is working on this: [@marklrh](https://github.com/marklrh)
* What needs to be done:
  The compact local open syntax `M.()` `M.[]` etc. makes it almost possible to override the list syntax, since `[x1; x2; ... xn]` desugars into `x1 :: x2 :: ... xn :: []`, and `::` and `[]` are resolved in the module M.  This doesn't quite work currently because `[]` is not allowed as a user-defined constructor name (although `::` is).  This change would give us convenient syntax for heterogeneous lists, for example:

    ```ocaml
    module H =
    struct
      type 'a hlist =
       [] : unit hlist
     | :: : 'a * 'b hlist -> ('a * 'b) hlist
    end

    let h = H.[1; "two"; false]
    ```
* Status: See [pull request 234](https://github.com/ocaml/ocaml/pull/234) 



### Support compact syntax for recursive modules
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mentor: Jeremy
* Who is working on this:
* What needs to be done:
  Recursive modules require both a signature and a definition:

    ```ocaml
    module rec M : S =
    struct ... end
    ```

  This becomes quite unwieldy for recursive functors:

    ```ocaml
    module rec F : functor (X: S) -> T =
    functor (X: S) -> struct end
    ```

  Recursive functors could be written more compactly with standard functor syntax along with a mandatory return module type:

    ```ocaml
    module rec F (X: S) : T =
    struct end
    ```

  but this syntax is not currently accepted.
* Status:



### Improve first-class module subtyping errors
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mentor: Jeremy
* Who is working on this:
* What needs to be done:

  OCaml 4.02 supports structural subtyping for first-class modules, so that you can write, for example:

    ```ocaml
    module type T = sig type t end
    module type ST = sig type s and t end
    
    let f (x : (module ST)) = (x:> (module T))
    ```

  The error messages for an invalid subyping coercion are currently much worse than the corresponding errors for functors.  For example, if you write

    ```ocaml
    module F (X : T) = (X : ST)
    ```

  then OCaml tells you exactly what went wrong:

    ```
    Error: Signature mismatch:
           Modules do not match: sig type t = X.t end is not included in ST
           The type `s' is required but not provided
    ```

  but if you write something analogous with first class modules the error message is less informative.

    ```
    Error: Type (module T) is not a subtype of (module ST) 
    ```

  The type checker needs to be updated to pass the information about why subtyping failed through to the user.
* Status:



### OCamldoc error location format improvements
* Expertise: ★☆☆☆☆
* Time: ★★☆☆☆
* Mantis: [4518](http://caml.inria.fr/mantis/view.php?id=4518)
* Mentor: Daniel Buenzli
* Who is working on this: ???
* What needs to be done: The format in which ocamldoc reports error locations is inconvenient for tools such as Emacs, which parse error messages and navigate to the reported source location.  See the [Mantis bug](http://caml.inria.fr/mantis/view.php?id=4518) for more details.
* Status:



### Integer range patterns
* Expertise: ?
* Time: ?
* Mantis: None
* Mentor:
* Who is working on this: dsheets and [@thizanne](https://github.com/thizanne) and [@mbouaziz](https://github.com/mbouaziz)
* What needs to be done: add support for `char`-style range for integers (`int`, `int32`, `int64` and `nativeint`)

    ```ocaml
    let f = function
      | 0..100 -> true
      | _ -> false
    ```
* Status:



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



### Add `Bigarray.[kind_]byte_size` functions
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* Mantis: http://caml.inria.fr/mantis/view.php?id=6263
* Mentor: Jeremy
* Who is working on this: [@marklrh](https://github.com/marklrh)
* What needs to be done: Add the following functions to the `Bigarray` API:

    ```
    val kind_byte_size : ('a, 'b) kind -> int
    (** [kind_byte_size k] is the byte length of an element of kind [k]. *)

    val byte_size : ('a, 'b, 'c) t -> int
    (** [byte_size a] is [a]'s byte length. *)
    ```

  The function `byte_size` can simply be implemented by exposing the existing C function `caml_ba_byte_size`
* Status: See [pull request 236](https://github.com/ocaml/ocaml/pull/236)



### Move `Bigarray` library to the standard library
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: http://caml.inria.fr/mantis/view.php?id=6139
* Mentor: Jeremy, Anil
* Who is working on this:
* What needs to be done: The `Bigarray` library needs to be moved to the standard library and the `Bigarray.*.map_file` functions to the `Unix` module.
* Status:



### Shrinkwrap optimisation for native code
* Expertise: ★★★★☆
* Time: ★★☆☆☆
* Mantis: 
* Mentor: Stephen
* Who is working on this: Stephen?
* What needs to be done: Prologue/epilogue code need only be inserted around the parts of a function's body that actually use the stack. This would make the common case of caml_apply{1,2,3,N} a bit shorter.
* Status:


<a name="juniorjobs"></a>
## "Junior Jobs"

The [Mantis bug tracker](http://caml.inria.fr/mantis/view_all_bug_page.php) contains a list of tasks that are resolvable by people unfamiliar with OCaml internals.  These are listed under the tag [`junior job`](http://caml.inria.fr/mantis/search.php?project_id=1&sticky_issues=1&sortby=last_updated&dir=DESC&highlight_changed=24&hide_status_id=90&tag_string=junior_job).

<a name="largeprojects"></a>
## Large projects

Here's a list of larger compiler-related projects.  We've outlined what needs to be done, and welcome contributions.

### [[ Add a "with" syntax for patterns ]]
### [[ Value specifications in structures ]]
### [[ Document the compiler | Compiler documentation ]]

<a name="opam-bulk-logs"></a>
## OPAM bulk logs

See [[ OPAM bulk logs ]]

<a name="codereview"></a>
## Code reviews

A number of existing pull requests, some from earlier compiler hacking sessions, are awaiting code review.  The core developers have limited time for thoroughly reviewing every proposal, so an "external" review is likely to increase the chances and speed of a proposal being accepted and merged.

There are a few dozen open requests at the [GitHub OCaml repository](https://github.com/ocaml/ocaml/pulls).

<a name="otherthings"></a>
## More
* [[ Documenting compiler internals | Compiler documentation ]]
* [[ Contribute to OCaml.org ]]
