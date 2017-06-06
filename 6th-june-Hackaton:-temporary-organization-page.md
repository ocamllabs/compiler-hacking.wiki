# Important stuff

If you participate to this hackaton, add yourself to [the distributed log page](https://github.com/ocamllabs/compiler-hacking/wiki/6th-june-Hackaton:-log-page) to record your participation.

# Where

*Online*:
- IRC: `#ocaml` on Freenode. any question can be asked!
- [OCaml Discourse](http://discuss.ocaml.org/): for self-contained topics, you can create topics on the forum. See also [the hackathon's topic](https://discuss.ocaml.org/t/ocaml-hacking-session-at-mit-cambridge-us-on-june-6th/334).

*Physically*:
- main meeting place: room 3-133, MIT, Cambridge, MA; see [access instructions](http://www.ccs.neu.edu/home/gasche/tmp/ocaml-hacking-session-june-6-2017/announce.html)
- anywhere on earth: you are welcome to join the hackathon as well

# How

See the [Getting Started](https://github.com/ocamllabs/compiler-hacking/wiki/Getting-started) page on this wiki.

# What

## OCaml compiler codebase

The [official OCaml bug-tracker](http://caml.inria.fr/mantis/view_all_bug_page.php) lists many more reported issues and feature requests.  Tasks tagged [`junior_job`](https://caml.inria.fr/mantis/search.php?project_id=1&status_id[]=10&status_id[]=20&status_id[]=30&status_id[]=40&status_id[]=50&sticky_issues=on&sortby=last_updated&dir=DESC&hide_status_id=-2&tag_string=junior_job) may be particularly suitable for the inexperienced, but the tagging is very far from exhaustive, so feel free to look around.

The [[Things to work on]] wiki page has a list of suggested projects that tend to be larger chunks of work (probably not something you can finish in one evening, but it's fine to start now and finish later). In the "harder things to try", the Multicore project also has a [list of proposed tasks](https://github.com/ocamllabs/ocaml-multicore/labels/Good%20first%20task).

Other tasks that are super-useful and accessible to beginners (in fact very good way to learn around) are to **review [pull requests](https://github.com/ocaml/ocaml/pulls)**, **document [code](https://github.com/ocaml/ocaml)** and **write [documentation](http://caml.inria.fr/pub/docs/manual-ocaml/)**. If you wonder how to do any of these, ask someone!

## OCaml.org website

The ocaml.org website is community-maintained; it is as good as we make it. The people doing the bulk of the work right now would welcome help, and they have an [issue](https://github.com/ocaml/ocaml.org/issues/824) to track things that you can do to help!

## Lwt

If you have used the asynchronous library Lwt before, they have a major [Pull Request (#354)](https://github.com/ocsigen/lwt/pull/354) that they need help reviewing. The point of the change is to make the system more accessible to non-experts, so *non-expert feedback helps a lot*.

## Fuzzing code!

We have a new surprisingly effective (afl-based) fuzzed called Crowbar, and you can run it on the library of your choice to find and report plenty of bugs. See this [blog post](https://somerandomidiot.com/blog/2017/04/26/crowbar-dhcp/)!

## Profiling a SAT solver

The pure OCaml SAT solver [mSAT](https://github.com/Gbury/mSAT) has an issue about performance improvement: [#8](https://github.com/Gbury/mSAT/issues/8) that could be fun to look at.

# Food

Mass Ave.:

- Flour: Mass Ave, closes at 8pm
- Tatte: Third Street, closes at 8pm
- Clover: Main Street, closes at 11pm
- Chipotle