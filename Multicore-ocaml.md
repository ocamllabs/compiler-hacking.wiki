Git branch: [multicore](https://github.com/ocamllabs/ocaml/tree/multicore)

This project aims to add support for executing multiple threads of OCaml 
code in parallel within the same process. There are two sides to this 
project:

1. Creating a multicore OCaml runtime.
2. Creating programming models and libraries to support parallel 
   programming in OCaml.

## Multicore runtime

The basic idea of this runtime is to allow multiple OCaml runtimes 
(called contexts) to exist in the same process, and then to add a 
shared heap for objects that can be accessed by multiple contexts.

See [[Multicore runtime]] for a more detailed discussion.

### Shared heap

A major constraint is that we'd like the performance of
single-threaded to be as unaffected as possible. This includes both
actually singlethreaded programs, and singlethreaded parts of parallel
programs (if a program uses parallel constructs to divide up work into
large singlethreaded chunks, each of those chunks should run at normal
ocaml speed).

The basic idea is to have per-core major and minor heaps, managed 
much as they are at the moment, each of which can copy objects into 
the single global shared heap. There is no communication and no 
pointers between different local heaps, and local GCs are independent. 
There are also no pointers from the shared heap to any local heap.

### Promoting data to the shared heap

When we copy an object to the shared heap, we can't tell what else might 
be using the local version without scanning the local heap. Thus, we have 
to keep two copies around until we're sure the local version isn't used 
any more. This is fine for immutable objects, but tricky for mutable ones: 
we can't let the two mutable copies of an object be modified independently.
  
Each local heap maintains a hashtable "forward", which maps local objects 
to their copy in the shared heap. There are two bits in the object header 
for the GC to muck around with. One of those bit patterns (caml_blue) 
currently means "free". It is illegal for a caml_blue object to be reachable 
from a value, so we can abuse caml_blue (with some gc changes) to mean "has 
a copy in the shared heap".
  
We can then define the following function:
    canon(obj):
      if (color(obj) == caml_blue)
        return forward[obj];
      else
        return obj;
  
For unshared data, canon is a single predicted branch and therefore almost 
free. For shared data, there is a more expensive hashtable lookup.

A wonderful advantage that we have in OCaml is that we statically know which 
reads are reads from mutable fields. Before each mutable field read, we insert 
a call to canon (the fast path of which will be inlined for ocamlopt). Since 
a local object can only become shared by action of the core that owns it, 
we can safely common-subexpression-eliminate calls to canon() when there are
multiple reads from the same object. So, if we have a function doing several 
lookups in a mutable array, it need run canon(array) only for the first.
  
Mutating writes (that is, all non-initialising writes) will require the 
following write barrier, where obj is the object being modified:

    write(obj, field, val):
      if (val is not pointer): return
      obj = canon(obj)
      val = canon(val)
      if obj is shared and val is local:
        val = globalise(val)
      obj[field] = val

Again, the canon() calls can be CSE'd out for code that touches the same 
object(s) several times. globalise() does a deep copy to the shared heap, 
and fills in forward[obj] for every object copied.

### Garbage collection
  
Local garbage collection can happen at any time and requires no 
synchronisation. During tracing, any pointers to an object of color 
caml_blue are replaced with forward[obj], so the local copy of any shared 
object becomes garbage after the next GC, and the forward table becomes 
empty after every GC.
  
To collect the shared heap, we'll need a concurrent garbage collector. 
Each core marks the roots reachable from its own local heap, and marking 
continues until the normal fixpoint. We need not lock any objects for 
marking - we can allow harmless data races between two threads trying to 
mark the same object, as the worst case is two threads doing some redundant 
work. Stephen has suggested a concurrent GC based on the Very Concurrent 
Garbage Collector design (http://doc.cat-v.org/inferno/concurrent_gc/).
  
