
# Algorithm

The basic algorithm is adopted from LuaJit 3.0: [New-Garbage-Collector](http://wiki.luajit.org/New-Garbage-Collector).

There are two kinds of GC phases a program might be in:
  1.  the mark phase
  2. the sweep phase

The basic idea of a tracing GC is that
  1. all roots are identified
  2. all objects reachable from the roots are marked (mark phase)
  3. all objects that have not been marked are freed (sweep phase)

Descriptions of the 2 and 3 color algorithms can also be found [here] (http://wiki.luajit.org/New-Garbage-Collector#Two-Color-Mark-&-Sweep)

The 4 color Lua algorithm takes this a step further, as explained [here] (http://wiki.luajit.org/New-Garbage-Collector#Quad-Color-Optimized-Incremental-Mark-&-Sweep).

I'll try to explain my understanding of the algorithm and how we can adopt it to genc.

