# Memory layout & allocator
We have several memory pools for objects, where the object sizes are powers of 2. Each such pool has a bitmap for the mark bits, and a bitmap for the allocator(free stack). On 64 bit systems, these pools reserve a large range of virtual memory, the actually used memory can be extended on demand. This way we obtain one large linear array per object size, which makes the mapping from an index in that array to the respective bits in the bitmaps trivial. 

As an example let's take object sizes of 16,32,128 and 256 bytes, and let's assume a maximum of 2^20 (ca. one million) objects per size. We need one bit per object for each the free stack and the mark bits.

- 16:  [192KB freestack bitmap+int array][192KB greystack bitmap+int array][128KB mark bitmap][16MB data]
- 32:  [192KB freestack bitmap+int array][192KB greystack bitmap+int array][128KB mark bitmap][32MB data]
- 128: [192KB freestack bitmap+int array][192KB greystack bitmap+int array][128KB mark bitmap][128MB data]
- 256: [192KB freestack bitmap+int array][192KB greystack bitmap+int array][128KB mark bitmap][256MB data]

The required space for freestack,greystack and mark bits remains constant for a given maximum number of  objects, only the data area varies. 

# Algorithm

The basic algorithm is adopted from LuaJit 3.0: [New-Garbage-Collector](http://wiki.luajit.org/New-Garbage-Collector).

Terms:

 - Mutator: The actual program being executed, as opposed to the garbage collector.
 - Object:  Any chunk of memory allocated from the GC
 - Root:    Roots are the references to objects that are reachable at the start of a collection cycle, including every reference in registers, on the stack and in static vars.


There are two kinds of GC phases a program might be in:
  1.  the mark phase
  2. the sweep phase

The basic idea of a tracing GC is that
  1. all roots are identified
  2. all objects reachable from the roots are marked (mark phase)
  3. all objects that have not been marked are freed (sweep phase)

Descriptions of the 2 and 3 color algorithms can also be found [here] (http://wiki.luajit.org/New-Garbage-Collector#Two-Color-Mark-&-Sweep). The 4 color algorithm takes this a step further, as explained [here] (http://wiki.luajit.org/New-Garbage-Collector#Quad-Color-Optimized-Incremental-Mark-&-Sweep).

I'll try to explain my understanding of the algorithm and how we can adopt it to genc.

As far as the GC is concerned there are two kinds of objects WRT references:
 1. objects that can (and likely do) contain references to other objects. These are traversable objects.
 2. objects that do not contain references to other objects, consisting of basic types only, these are non-traversable objects.

Initialization: 
Before we allocate any objects, the GC has to be initialized. Among other things the initialization function stores a pointer to the stack. When the GC later traverses the stack this is the start of the area that is scanned for references. 

Let's assume we're at the very beginning of a mark phase:

  1. We get our roots:
    1. We write the contents of the registers to the stack, in case they contain references to live objects
    2. We store the stack pointer to get the area of the stack that's to be scanned. Then we scan that area for references, and add them to a list/stack with root objects.
  2. We traverse all objects referenced from the roots. The roots are always considered grey, all other objects are initially white.
    1. if an object is non-traversable it is marked black immediately
    2. if an object is traversable, it is marked dark-grey (both black and grey flags are set) and pushed on the greystack, a datastructure that exists to avoid deep recursion.
  3. Now we have some objects on the greystack. We pop objects from the greystack one by one, to traverse them following the same rules as above. After we have processed an object from the greystack, it is marked black (they grey flag is cleared).
  4. At some point we stop processing the greystack, and give control back to the mutator.

Now the mutator  is running, objects are being allocated from the GC. (In the current situation after the initial steps of the marking phase we have black, dark-grey and white objects. We don't have any light-grey objects yet, I think). Any newly allocated traversable object is light-grey. Newly allocated non-traversable objects are white.

When we store a reference into a white or a black object (the grey bit is cleared) the write barrier kicks in:
1. The grey bit is set
2. the object is pushed to the greystack via the SSB (an intermediate buffer) in case it's black. The check for the mark bit can be done either when the objects are pushed to the SSB or when they're forwarded from the SSB to the greystack (profile both cases). 

When we store a reference into a light- or dark-grey object, we don't have to take further action, the color remains the same.

Every time the GC runs, it processes some items from the greystack. When the greystack is empty, the marking phase is done, and we can switch to the sweep phase. 



