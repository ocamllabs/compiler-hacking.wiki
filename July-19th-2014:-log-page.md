## OUPS meetup in Irill, Paris (July 19th 2014)

During this hacking session, there were 25 active participants, and here is what we did: 
- thizanne: 
  * add_new to Map [576](http://caml.inria.fr/mantis/view.php?id=576)
  * usleep feature [4023](http://caml.inria.fr/mantis/view.php?id=4023)
- remyzorg: debug messages for %apply & %revapply [6258](http://caml.inria.fr/mantis/view.php?id=6258)
- dinosaure: add VERSION number in C header file [6406](http://caml.inria.fr/mantis/view.php?id=6406)
- Roven : Assertion bug caml_make_array (http://caml.inria.fr/mantis/view.php?id=6460)
- companion_cube: discussion and [basic design draft](http://cedeela.fr/~simon/software/design_ty.html) for a simple version of ocaml-ty
- Fabien: i*printf : http://caml.inria.fr/mantis/view.php?id=6286
- Enguerrand: Simple addition to Sys mli (http://caml.inria.fr/mantis/view.php?id=6051) and discussions about deploying OCaml applications with Docker
- sagotch: Ocamllex: Discussion about using rule parameters as regexp (see original thread here http://yquem.inria.fr/pipermail/menhir-list/2014-June/000076.html)
- @bobot:
  * discussions about the ephemerons merge request with Thomas Braibant
  * gather .emacs tips
  * presented soqool a library for highlevel access to postgresql database
- @pirbo: 
  * Informal discussion with Adrien Nader about minimal port of lablgtk to gtk3
  * Review path [Generalized polymorphic #install_printer](http://caml.inria.fr/mantis/view.php?id=5958) with @chambart.
- @chambart:
  * discution with @bobot and Adrien Nader about a different way to tackle cross-compilation makefiles (see https://github.com/chambart/ocaml/tree/makefile_fu)
- @klakplok: started to write a multi-mode for emacs to handle ppx extension nodes with dedicated modes
- Adrien Nader:
  * discussion with pirbo on rebooting the GTK+3 effort in lablgtk
  * discussion with chambart on cross-compilation and using a single makefile for building ocaml
  * discussion with gasche to get a clear decision on the future of ocamlbuild in the compiler _before_ the 4.02 release (decision, not necessary the actual commit).
  * update of some patches merging Makefile and Makefile.nt files