Some bugs and features that have been worked on previously:

### Add code_of_unix_error() to C interface of Unix module
* Expertise: ★★☆☆☆
* Time: ★★☆☆☆
* Mantis: [Mantis: 4919](http://caml.inria.fr/mantis/view.php?id=4919)
* Mentor: Jeremy
* Who worked on this: vbmithr
* What needed to be done: add an inverse of the `unix_error_of_code` function to [unixsupport.c](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/unix/unixsupport.c), [unixsupport.h](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/unix/unixsupport.h) and the corresponding Windows files ([unixsupport.c](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/win32unix/unixsupport.c), [unixsupport.h](https://github.com/ocaml/ocaml/blob/trunk/otherlibs/win32unix/unixsupport.h)).
* Resolution: Extended goswin's patch to the win32 version of unixsupport.{c,h}, wrote a simple test program for it and updated the issue on Mantis.