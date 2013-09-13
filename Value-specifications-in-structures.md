Git branch: [valspecs](https://github.com/ocamllabs/ocaml/tree/valspecs)

## Outline

This is a project to allow value specifications to appear in structures. 
This supports a style of programming more similar to Haskell's:

```ocaml
val map : ('a -> 'b) -> 'a list -> 'b list
let map f = function
  [] -> []
| a :: rest -> f a :: map f rest
```

it would also allow more interesting recursive definitions:

```ocaml
val f: 'a -> 'a list
module M = struct
  let g x l = f x :: l
  let h x = [x] 
end
let f x = M.h x
```

These recursive definitions work similarly to recursive definitions of 
values: a value that has been declared but not defined can only be 
used in "statically constructive" positions (see 
[OCaml manual](http://caml.inria.fr/pub/docs/manual-ocaml/manual021.html#toc70)).

If an value's definition references a value that has been declared 
and not yet defined, then that value is also considered undefined until 
the original value has been defined.

Note that a predeclared value must have exactly one definition in the 
module, so the following would produce an error:

```ocaml
val x : int
let x = 4
let x = 5 (* ERROR: x has a value specification and multiple definitions *)
```

## Things to be done