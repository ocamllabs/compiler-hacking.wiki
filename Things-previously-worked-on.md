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
