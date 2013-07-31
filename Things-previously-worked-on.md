Some bugs and features that have been worked on previously:

### Add code_of_unix_error() to C interface of Unix module
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [Mantis: 4919](http://caml.inria.fr/mantis/view.php?id=4919)
* Mentor: Jeremy
* Who worked on this: vbmithr
* What needed to be done: add an inverse of the `unix_error_of_code` function to [unixsupport.c](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/unix/unixsupport.c), [unixsupport.h](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/unix/unixsupport.h) and the corresponding Windows files ([unixsupport.c](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/win32unix/unixsupport.c), [unixsupport.h](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/win32unix/unixsupport.h)).
* Resolution: Extended goswin's patch to the win32 version of unixsupport.{c,h}, wrote a simple test program for it and updated the issue on Mantis.

### Add command-line options to stop the compiler at certain stages
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* [Mantis: 6102](http://caml.inria.fr/mantis/view.php?id=6102)
* Mentor: ???
* Who worked on this: Jon Ludlam / Euan Harris
* What needed to be done: It would be occasionally useful to stop compilation just after parsing, or just after type-checking but without outputting anything unless there are errors, etc. A regular way to support this would be to allow stopping after any phase of the compiler (or at least: parsing, typing, lambda and cmm).
* Resolution: Wrote patch and updated the issue on Mantis

### Add "-impl-suffix" and "-intf-suffix" options to ocamldep
* Expertise: ★★☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 3725](http://caml.inria.fr/mantis/view.php?id=3725)
* Mentor: ???
* Who worked on this: vbmithr
* What needed to be done: Add "-impl-suffix" and "-intf-suffix" options to ocamldep that specify additional file extensions to be treated as ".ml" and ".mli" files respectively. This would make it much easier for ocamldep to handle generated source files. "-impl-suffix" should probably also be added to the compiler.
* Resolution: Found that "-ml-synonym" and "-mli-synonym" already existed for ocamldep. Updated the mantis issue to reflect this. Wrote a patch to add "-impl-suffix" to the compiler and created a Mantis issue for it ([6110](http://caml.inria.fr/mantis/view.php?id=6110)).

### Add "Filename.get_extension"
* Expertise: ★☆☆☆☆
* Time: ★☆☆☆☆
* [Mantis: 5807](http://caml.inria.fr/mantis/view.php?id=5807)
* Mentor: ???
* Who worked on this: Jon Ludlam / Euan Harris / Mike McClurg
* What needed to be done: The is a Filename.chop_extension function that returns the part of the filename without the extension (e.g. "foo" from "foo.mli"). A function that returned the extension would also be useful.
* Resolution: A patch (actually two competing patches) were written and the mantis issue was updated.