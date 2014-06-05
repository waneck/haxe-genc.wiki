# Objects & Type Parameters
A precise GC needs to know where references are stored in objects. Type parameters can be either reference or value types, hence we need to store that info in instances of generic types, closures and have to pass it in calls to generic functions. 

The proposed layout uses 3 bits for every type parameter, which allows to encode
 - 0 -    reference types
 - 1 -    reference to value types
 - 2 -  8 bit value "
 - 3 - 16 bit value "
 - 4 - 32 bit value "
 - 5 - 64 bit value "
for now, and we have 2 more for future use.

object header:

[16 bits type tag][GC grey flag][GC value-type flag?][?][45 bits for 15 type parameters max]

this could be extended by as many 64 bit fields as required. 

When marking an object, the GC knows about non-TP fields by looking up the info using the type-tag, and about TP-fields using the info stored in the object header. 

All type parameters start as arguments to functions at some point. We want to avoid having to specialize every function/constructor call, we want to avoid trashing the cache by constantly looking up type-parameter info somewhere, so we'd ideally pass it on via the stack. 

For generic classes, enums, closures and anons we have to store that info within the objects.
Because we don't know whether an argument to a closure is actually a type-parameter or not, we have to pass that info for _every_ argument, regardless whether an argument is a TP originally or not.

We do that by adding a 64bit field to the closures arguments, which limits us to 21 arguments (because we need 3 bits per parameter), for now. 
Other generic functions are limited to 21 arguments that are type parameters, for now, they are passed in the same way. 

If we construct an instance of a type with TPs, we need to know the TP info. There are only three options where that can come from: 
1. It's a concrete type, so we just know it.
2. We are inside a method of a class instance, and the type parameter in question is also a parameter to `this`, in that case we look up the info from `this`' object header.
3. We are in a generic function, in that case the necessary info is passed to us as function argument. 

As a not-quite-accurate-but-good-enough-to-get-the-idea illustration see: https://gist.github.com/ousado/43d11fec19a1ed44bc09

As an example for calling a generic function/accessing type parameters in pseudo-C/Haxe code:
```Haxe
    class C<T> {

        var class_bits:UInt64;
        var t:T;

        function new<A,B,T>(new_bits:UInt64){
            class_bits = 7 & ( new_bits >> ((2-0)*3) );
        }

        function f<V,U>(f_bits:UInt64,a:U,s:String,b:V){
            
            var t_bits   = c_bits; // has type parameter in the correct position 0 (bits 0-2)
            
                // we calculate the bits argument as follows:
                // var MASK = ( 7 << (dest.pos*3))
                // if origin.pos 
                //    <  dest.pos: MASK & (origin << ((dest.pos - origin.pos)*3))
                //    == dest.pos: MASK & origin
                //    >  dest.pos: MASK & (origin >> ((origin.pos - dest.pos)*3))
                // so:
                
                // T has pos 0 in class_bits (origin) and pos 0 in call_bits (dest)
                call_bits  =  7 & class_bits;
                // U has pos 1 in f_bits (origin) and pos 2 in call_bits (dest)
                call_bits  |= (7 << (3*2)) & (f_bits  << ((2 - 1)*3));
                // V has pos 0 in f_bits (origin) and pos 1 in call_bits (dest)
                call_bits  |= (7 << (3*1)) & (f_bits << ((1 - 0) * 3));
                
                callMe(call_bits,t,v,u);
            
        }
        
        static function callMe<T,V,U>(bits:UInt64,t:T,v:V,u:U){
            
        }
        
    }
```
Known arguments are hardcoded. ( e.g. a 16-bit Int at position 3: (2 << (3*3)) == 1024 )

Possible optimizations include:

- if there's just one parameter in the TP-info, avoid &-ing
- if we're shifting the TP at origin.pos 0 to the last dest.pos, avoid &-ing
- if we know that we don't need the TPs inside the function for constructing an instance, or calling another generic function that does, recursively, just pass 0, as that's the only reason for passing the TPs.
(hum, actually we still might need it for boxed value types, but that's not passing a TP, technically, so yes)


# A Traversable Objects Life-Cycle

### Allocation
When we allocate an object, we know whether they are value types or not. We also know the exact size of
the object. We hence also know which pool we're allocating from, because our pool stores only objects of
this specific size (that is, objects where 2**n >= object_size < 2**(n+1))

```Haxe
    // this has to be called from the constructor, 
    // we already know the size of the object, and hence the pool idx,
    // as well as whether we're dealing with a value type or not
 
    function alloc_specific( pool_idx:Int, is_valtype:Bool):GC_t{
        var obj:GC_t = area.pool[idx].alloc();
        if (!is_valtype){
            obj.set_light_gray();
        } else {
           // do nothing, object stays white, optionally for possible val-types (type parameters):
           obj.set_valtype();
        }
        return obj;
    }
```
### Writing to objects I

We only write references to ref_types, obviously. When we encounter an object, and write
a reference to it, we check whether the grey bit is set. If so, we don't take any further action.

```Haxe

    // we have to call this after writing a non-null reference to the object.
    function on_write_reference(obj:GC_t){
        if (obj.is_gray() && !obj.is_valtype){ // we might need is_valtype here for type parameters
            // do nothing
        } else {
            // triggered write barrier
            obj.set_gray();
            if (obj.is_black()){
                graystack.push(obj);
            } else {
                // do nothing
            }
        }
    }
```

### Marking I

Now the GC starts marking and traversing objects from the roots, and eventually meets our object, which means that it's reachable. It was light-gray, now it's marked as reachable (mark-bit turned black), and the gray bit remains set - it turned into a dark-gray object. At this point it's also pushed onto the graystack.



While the object is dark-grey, it can still be written to by only checking the gray bit.

### Marking II

The next transition happens, when the GC pops the object from the graystack - It traverses all the objects references (sets their mark-bit black and pushes them on the graystack, as per above ), and after that the object doesn't have unchecked refs anymore, the gray bit can be cleared. The object is black now.

```Haxe

@:enum abstract MarkE {
    var ref_type     = 0; // a reference
    var val_ref_type = 1; // a reference to a value type
    var val_type     = 2; // a value type
    var type_param   = 3; // either a val_type, a ref_type or a val_type_ref
}

class Marking {
    
    var C_T_desc:RefData = {
        N   :  4,
        data: [type_param,val_type,ref_type,ref_type]
    }
    var ref_data = [_, C_T_desc ,_];

    function mark(v:GC_t){
        
        var data     = ref_data[v.type_tag];
        var tp_mask  = 7;
        
        for (idx in 0...ref_d.N) switch data[idx] {
            case ref_type:     mark_ref(v,idx);
            case val_type:     // do nothing
            case val_ref_type: mark_black(v);
            case type_param:   // check our TP info
                switch (tp_mask & v.class_bits){
                    case ref_type:     mark_ref(v,idx);
                    case val_ref_type: mark_black(v);
                    case _:            // do nothing
                }
                tp_mask <<= 3;
        }
    }
    
    function mark_ref(v:GC_t,idx:Int){
        if (v[idx] != null){
            pool.graystack.push(v[idx]);
        }
    }
}
```

### Write Barrier

If the object is written to now, we have an issue - because black objects may never refer to non-gray objects, we have to traverse the new reference, too. We prepare for this by setting the gray flag and pushing it onto the graystack again. This scenario is called "triggering the write barrier" in the Lua GCs description. 

### Sweeping

Now we reach a point where we have consumed the whole graystack - there's nothing to be done for the GC, except freeing unreachable objects. Here a slightly modified version of Mike Palls crazy optimization kicks in:
We have a bitmap of markbits and we have a bitmap in our freestack, we can sweep the entire used memory
by simply inverting the markbits (set, black bits are cleared, and all others are set) and writing them over the freestack bitmap. For any 64-bit item that contains at least one free (set) bit, we push the index of that bitfield on our freestacks stack. IOW, we reinitialize our freestack during the sweep completely:

```Haxe
    
    function sweep(){
        for (pool in area.pools){
            pool.freestack.idx = 0;
            for (idx in 0...pool.committed){
                var segment:UInt64 = pool.markbits[idx];
                pool.freestack.bitmap[idx] = ~segment;
                if (segment != 0){
                    pool.freestack.stack[pool.freestack.idx] = idx;
                    pool.freestack.idx += 1;
                }
            }
        }
    }
```

# A Non-Traversable Objects Life-Cycle

Value types are a bit different, because they don't have to be traversed. 

### Allocation
When we allocate them, we set the value-type flag on the object, and leave it white. 

### Marking
When we encounter a value type in the Mark I phase, we don't push it onto the graystack. Instead, we immediately turn the object black. As we will never write a reference to it, we'll never trigger the write barrier and push it back onto the graystack. This works both for true value types, and accidental value-types (objects with all-value-types type parameters), because we have the value-type flag, that prevents us from doing unnecessary work. 

### Sweeping
No difference to reference types.



***

***

***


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