# Algorithm

The basic algorithm is adopted from LuaJit 3.0: [New-Garbage-Collector](http://wiki.luajit.org/New-Garbage-Collector).

There are two kinds of GC phases a program might be in:
  1.  the mark phase
  2. the sweep phase

The basic idea of a tracing GC is that
  1. all roots are identified
  2. all objects reachable from the roots are marked (mark phase)
  3. all objects that have not been marked are freed (sweep phase)

Descriptions of the 2 and 3 color algorithms can also be found [here] (http://wiki.luajit.org/New-Garbage-Collector#Two-Color-Mark-&-Sweep). The 4 color algorithm takes this a step further, as explained [here] (http://wiki.luajit.org/New-Garbage-Collector#Quad-Color-Optimized-Incremental-Mark-&-Sweep).

I'll try to explain my understanding of the algorithm and how we can adopt it to genc.

As far as the GC is concerned there are three kinds of objects WRT references (RefKind):
 1. objects that can and likely do contain references to other objects. References might be null, hence just likely
 2. objects that do not contain references to other objects (objects consisting of basic types only)
 3. objects of "type" Dynamic that potentially contain references to other objects, which is unknown at compile-time.

Further there are two kinds of objects WRT the write barrier (which kicks in when an object is marked black) (WBKind): 
 1. Arrays (tables in lua) which are marked gray in case they're written to
 2. All others which are traversed immediately and hence remain black in case they're written to.

Initialization: 
Before we allocate any objects, the GC has to be initialized. Among other things the initialization function stores a pointer to the stack. When the GC later traverses the stack this is the start of the area that is scanned for references. 

Let's assume we're at the very beginning of a mark phase:

  1. We get our roots:
    1. We write the contents of the registers to the stack, in case they contain references to live objects
    2. We store the stack pointer to get the area of the stack that's to be scanned. Then we scan that area for references, and add them to a list/stack with root objects.
  2. We traverse all objects referenced from the roots. The roots are always considered grey, all other objects are initially white.
    1. if an object can't contain references (RefKind 2) it is marked black immediately, without traversing the object itself
    2. if an object can potentially contain references, it is marked dark-grey and pushed on the greystack, a datastructure that exists to avoid deep recursion.
  3. Now we have some objects on the greystack. We pop objects from the greystack one by one, to traverse them following the same rules as above.
  4. At some point we stop processing the greystack, and give control back to the mutator.

Now the mutator (which is a term for the actual program as opposed to the GC-specific parts) is running, objects (anything that requires memory on the heap) are being allocated from the GC. 

