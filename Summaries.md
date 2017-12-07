## Compiler Hacking @ Pembroke December 7 2017

Using [obi](http://obi.ocamllabs.io/triage.html) to find broken packages following the 4.06 release: 



----

## Compiler Hacking @ Pembroke November 9 2016

A few topics to hack on this evening are:

- "Junior jobs" in Mantis for the core OCaml compiler; https://caml.inria.fr/mantis/view_all_bug_page.php -- suitable for beginners.

- Using MirageOS 3 from the development tree and reporting bugs https://github.com/mirage/mirage-dev. The MirageOS3 release is in full swing, and we would like to port libraries to topkg and get them up on http://docs.mirage.io.

- Configuring the Merlin editor and getting Fred and Gemma more feedback on the roadmap for the next release due in a few months: https://github.com/the-lambda-church/merlin/projects/1

- Trying out the recent release of OCaml 4.04 (e.g. flambda) and the Spacetime debugger

- And anything else that captures your interest. A number of us are newcomers to these evenings, so please do feel free to mingle and ask questions of more regular attendees!

----

## Compiler Hacking at Citrix: July 7 2016

The OCaml Compiler Hacking session was held at Citrix this time - thanks Euan for providing the venue and drinks!

**People**  
Daniel Hillerstrom came down from Edinburgh to visit, and we had lots of people from Citrix join the fun too.

Anil fixed the Filesystem module to not [raise an exception at link time](https://github.com/ocaml/ocaml/pull/674)

dbuenzli fixed [MPR7179](http://caml.inria.fr/mantis/view.php?id=7178), [GPR](https://github.com/ocaml/ocaml/pull/675).

**Projects**  

- Olivier Nicole worked on adding macro support to `ocamlopt`, `ocamlc.opt` and `ocamlopt.opt`.


-------

##Compiler Hacking Session: 30th November 2015: Write Up

What a success!! We were all able to enjoy the beauty and history of Pembroke College whilst working hard on the compiler. Rest assured - all of those extra cheese scones went to a good home at Jimmy's Shelter :) 

We had a range of abilities and familiarity with OCaml this time, and it was a great collaborative group atmosphere. 

**Beginners**

* Thomas Haggett was finally enticed to the dark side that is OCaml, and contributed support for SmartOS/Illumos. He is by no means a beginner, but new to OCaml.

* Gemma Gordon pitched in by submitting her first PR to [ocaml.org](http://ocaml.org/) from scratch. Assistance was certainly required (!) but we did come across some holes in the onboarding documentation that could be addressed.

**Intermediate/Advanced**

**flambda**

* [flambda] opam switch:
  https://github.com/ocaml/opam-repository/pull/5208
  https://github.com/ocaml/opam-repository/pull/5209

* [flambda] Irmin tests' compilation never complete
  https://github.com/OCamlPro/flambda-task-force/issues/95

* [flambda] compilation of irmin-skeleton is ~25% slower
   https://github.com/OCamlPro/flambda-task-force/issues/96

* [flambda] Compilation does not terminate (#97)
   https://github.com/OCamlPro/flambda-task-force/issues/97

* [flambda] slow compilation of tsdl
   https://github.com/OCamlPro/flambda-task-force/issues/98

**Attempting to type algebraic effects**

**OPAM security signing infra**

* Hannes continued some testing and patches for a signed repository library, to-be-integrated into opam.  This is in sort-of alpha-stage, early testers, comments and feedback welcome (still needs test cases and proper library documentation) at https://github.com/hannesm/conex

**Misc**

* David Sheets was working on refactoring the OCaml source pprint to eliminate objects/classes. We think it was compiling before he left...

* Armael got to work on improving the performance of record functional update.

* Although 5000 miles away, Runhang helped tracking compiler performance regression and testing flambda against tsdl.