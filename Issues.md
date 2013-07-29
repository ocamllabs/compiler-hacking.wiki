Some bugs and features to work on:

### Queue.to_list and Queue.rev_iter ####
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 4737](http://caml.inria.fr/mantis/view.php?id=4737)
* Mentor: almost anyone
* What needs to be done: add `Queue.to_list` and `Queue.rev_iter` functions to [queue.ml](https://github.com/ocaml/ocaml/blob/trunk/stdlib/queue.ml) and [queue.mli](https://github.com/ocaml/ocaml/blob/trunk/stdlib/queue.ml)

### Infix constructors
* Expertise: ★★☆☆☆
* Time: ★★★☆☆
* Mantis: None
* Mentor: Leo
* What needs to be done: add support for user-defined infix constructors like (::!) or (::>). This mostly needs some small changes in the lexer and parser, as well as some simple changes to the top-level's value printer.