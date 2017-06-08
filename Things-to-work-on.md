## OCaml compiler implementation

The [official OCaml bug-tracker](http://caml.inria.fr/mantis/view_all_bug_page.php) lists many more reported issues and feature requests.  Tasks tagged [`junior_job`](https://caml.inria.fr/mantis/search.php?project_id=1&status_id[]=10&status_id[]=20&status_id[]=30&status_id[]=40&status_id[]=50&sticky_issues=on&sortby=last_updated&dir=DESC&hide_status_id=-2&tag_string=junior_job) may be particularly suitable for the inexperienced, but the tagging is very far from exhaustive, so feel free to look around.
A couple more things worth knowing: 

 * the `assigned` state doesn't necessarily mean that you should not work on the issue, since many bugs are auto-assigned by area of responsibility, and patches may still be welcome
 * issues in the `resolved/suspended` state are not considered closed; the core developer team isn't intending to work on such issues further but, again, patches may still be welcome

The [[Compiler or Language projects to work on]] wiki page has a list of suggested projects that tend to be larger chunks of work (probably not something you can finish in one evening, but it's fine to start now and finish later). Past entries moved to the list of [[Things previously worked on]].

Other tasks that are super-useful and accessible to beginners (in fact very good way to learn around) are to **review [pull requests](https://github.com/ocaml/ocaml/pulls)**, **document [code](https://github.com/ocaml/ocaml)** and contribute to the **[manual](http://caml.inria.fr/pub/docs/manual-ocaml/)**. If you wonder how to do any of these, ask someone!

## Projects with curated lists of beginner-friendly issues

The [ocaml compiler](https://caml.inria.fr/mantis/search.php?project_id=1&status_id[]=10&status_id[]=20&status_id[]=30&status_id[]=40&status_id[]=50&sticky_issues=on&sortby=last_updated&dir=DESC&hide_status_id=-2&tag_string=junior_job) (see also above).

The [multicore runtime project](https://github.com/ocamllabs/ocaml-multicore) has a [list of proposed "first tasks"](https://github.com/ocamllabs/ocaml-multicore/labels/Good%20first%20task). See our dedicated [[ Multicore OCaml ]] wiki page.

The [ocaml.org website](https://ocaml.org) has a [tracking issue](https://github.com/ocaml/ocaml.org/issues/824).

The [lwt](https://github.com/ocsigen/lwt) asynchronous library has a major [Pull Request (#354)](https://github.com/ocsigen/lwt/pull/354) that they need help reviewing. The point of the change is to make the system more accessible to non-experts, so *non-expert feedback helps a lot*.

The pure OCaml SAT solver [mSAT](https://github.com/Gbury/mSAT) has an issue about performance improvement: [#8](https://github.com/Gbury/mSAT/issues/8) that could be fun to look at.

## Cross-project concerns

### Package metadata

The quality of the [central public opam repository]() directly affects most OCaml users. You can help improve its metadata to avoid bad surprises when installing packages by looking at the [[OPAM bulk logs]]. (TODO: also mention [opam-builder](https://github.com/OCamlPro/opam-builder/).)

### Documentation and usage examples

Documentation is often a weak point of open-source project, and virtually all OCaml projects (except maybe those by François Pottier or Daniel Bünzli) out there would benefit from contributions to their documentation. If you have used a specific library recently, taking the time to write an usage example for specific modules or APIs for example helps a lot. For instance, see the examples contributed to the standard library for the [Hashtbl (#30)](https://github.com/ocaml/ocaml/pull/40), [Map (#44)](https://github.com/ocaml/ocaml/pull/44) and [Set (#45)](https://github.com/ocaml/ocaml/pull/45). The [odoc](https://github.com/ocaml-doc/odoc) project has an in-progress centralized documentation website for OCaml packages at <http://docs.mirage.io/>, where your contribution will become visible and easy to find for users of the library.

### ocaml-migrate-parsetree migration

The [ocaml-migrate-parsetree](https://github.com/let-def/ocaml-migrate-parsetree) project, started in 2017, provide a support library to make programs manipulating the OCaml AST (in particular `ppx` extensions) robust to the change of AST definition across OCaml versions -- no more reimplementation of parts of the code at each new OCaml release. If you use some OCaml-AST-manipulating programs, in particular `ppx` extensions, have a look at whether they already use it, or consider submitting a Pull Request to make it happen! The [github page](https://github.com/let-def/ocaml-migrate-parsetree/blob/master/MANUAL.md) has a lot of information. Migration examples:

- [omonad#2](https://github.com/yallop/omonad/pull/2)
- [ocaml-cstruct#127](https://github.com/mirage/ocaml-cstruct/pull/127)

### Crowbar testing

We have a new surprisingly effective (afl-based) fuzzed called [Crowbar](https://github.com/stedolan/crowbar), and you can run it on the project of your choice to find and report plenty of bugs. See this [blog post](https://somerandomidiot.com/blog/2017/04/26/crowbar-dhcp/)!