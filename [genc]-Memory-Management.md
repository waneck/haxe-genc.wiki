[WIP]

Terminology:
- object:  everything that occupies memory on the heap
- concrete type: the type of a value. Not a generic one, but a type with all type parameters resolved to concrete types
- value:   a unique, concrete instance of some concrete type in the data-flow.
- slot:    a haxe variable, an identifier, a field, anything that binds one out of a set of potentially many different concrete values
- region:  a region is a datastructure to keep track of the lifetimes of values at compile-time, and boils down to a region of memory into which objects with same or closely-related lifetimes are allocated into, and released/freed/destroyed in a bulk operation.
- origin (of a value): information about the scope and the concrete type of a value 
- side-effects: every operation that potentially affects the life-time of a value (find a better term)

## The general approach
is using a hybrid between GC and region-based memory management. The intuition is that short-lived objects shouldn't put pressure on the GC, and that the lifetime of many short-lived objects can be determined at compile-time. The static analysis should allow us to identify short-lived objects, so we can determine at which point they can be destroyed safely. We probably won't be able to determine the life-time of all objects, or encounter cases where the analysis would become too hard or inefficient. For those cases, we need a solid fallback option, the GC, and a way to make these two approaches play nicely together. 

## Static Analysis

### Goals
1. determine the lifetime of values, that is, the origin and last use of every value

### Overview
Use an interpreter that
- takes all branches, instead of taking branches depending on current runtime values.
- holds origin information about values instead of actual runtime values
- collects information about side-effects that affect values during evaluation of the program, more precisely during the evaluation of functions, their scopes, and in the scopes of blocks that are used for static initialization.

#### Evaluation & Side Effects

Side effects are the main issue. Potentially, on every function call, on every property access, any value could be assigned to some static or instance field, become part of a closures environment, and thus directly or indirectly become accessible from somewhere else, sometime later, and therefore these assignments affect the lifetime of a value.

Consider some callees and their callers:

    class C {

        var a:A;
        static var arr:Array<A>;

        function caller0() {
            var a = new A();
            var b = new B();
            return callee0(a,b);
        }
        function callee0(a,b) { var ab = {a:a,b:b}; trace(ab); return ab; }

        function caller1(){
            var a = new A();
            return callee0(a);
        }
        function callee1(a) { this.a = a; }

        function caller2(){
            var a = new A();
            callee2(a);
        }
        function callee2(a) { arr.push(a); }
    }

    
We can consider a callee memory-pure (callee0) if it doesn't assign any value to any slot outside the region of its caller. IOW, if we can destroy the returned value and all values that have been created during the call, and no dangling pointers would be left, we have a memory-pure function. 

Callees that do assign to slots outside the region of their caller (callee1) cause side-effects. We have to come up with a mechanism that allows us to deal with these effects. 

In the example of callee1 above, the lifetime of _a_ becomes dependent on the lifetime of the _this_ _C_ instance. This instance is represented as a value in our interpreter, so when evaluating callee1, we have to add a dependency of _a's_ lifetime to the region of "this'".

In the example of callee2 above, the lifetime of _a_ becomes dependent on the lifetime of the static array C.arr, IOW, _a_ potentially lives forever, and it's, in the general case, impossible to track lifetimes of values that at some point end up in _C.arr_. This is one of the cases where I think it's reasonable to not try to determine the lifetime at compile-time any longer, but instead to use the (or a) fallback mechanism to allocate _a_.


For every step of the program we have to know, given the current environment/state of the program, how it affects the lifetimes of values. 

##### Lifetimes of values

First, how do values get into our scope?

1. they are constructed in this scope or in a subscope (in a function we call)
2. they are accessed via function arguments
3. they are accessed via fields of the class instance of the current method
4. they are accessed via static fields

consider this:

    function f(...){
        var x 
            (1) { y = null, x = null }
            (2) function f(x:T) { ...
            (3) this.x;
            (4) SomeClass.x;
 
        var v = new V()
        var x.v = v;
        (5) return; 
        (6) return x;
        (7) return v;
    }

We construct a new value v, which we assign to a field of x. This means that the lifetime of v now depends on the lifetime of x. We need a mechanism to compare these to be able to make a statement about the "dominant" lifetime for a value, we have to answer the Question "Which object that has a reference to our value has the longest remaining lifetime?".

In order to do this, our values have to carry information about where they come from. In the above example:

1. x is a locally constructed object, it won't survive return (5) and (7) but it will survive return (6).
2. x is a function argument, it will survive
3. x is obtained from an instance var, it will survive
4. x is obtained from a static var, it will survive when we return from the current function.

Let's say we obtain x using a call to a static function SomeClass.get_x(), this could mean either case (1) or case (4) as get_x could be implemented as

(1) return new X()
(4) return SomeClass.field.otherfield.x;

The order of dominance (from the perspective of the currently evaluated function) is as follows:

- Static values are most dominant, they might live forever
- Arguments and Local instance field values are next, they will survive a return (but we can't say whether a field of a the local class instance is more dominant than an argument or not)
- Locally constructed values are the least dominant, they just _might_ survive a return.

So when we attach a value a to value b, if the lifetime of b is more dominant, a has to inherit that lifetime, as long as the reference exists. This implies that any value attached to a also inherits that lifetime, unless it has a more dominant lifetime itself. When we detach a from b, that change in lifetime again propagates through the values attached to a. Moreover if a is attached to b,c and d, and the dominance order is b > c > d, and we detach a from b, it has to inherit the next most dominant lifetime of c.

Question: How do we implement this propagation of dominance efficiently? 

possible implementations:
- store the dominance for each value and recursively update all attached values (on every change that affects it). Sounds very costly to me.

- traverse the references to a value at specific points in the program wher we have to determine if the value survives (e.g. when leaving a block-scope or returning from a function). Also sounds costly, but I suspect it's probably cheaper than the option above.

- ???

##### Branches 

We want to evaluate all branches in a given function, instead of one. Let S be the set of states of our program and S1, S2, .. SN specific states at some point during evaluation.

Let B be the set of branching instructions in a given Block, let B1 .. Bi .. BN the individual instructions of B, and Bi1, Bi2 .. BiN the alternative branches of one such instruction.
When we encounter a branching instruction B1, we have to take a snapshot of the current state Si, evaluate the branch and store the result in Si+1. Then we go back to state Si, evaluate BI2, store the result in Si+2, etc..

After we have evaluated the last branch of Bi, we end up with N new states, from Si+1 .. Si+N. From this point on, we have N states to consider for every node, until we return from the function. 

    function g(...){
        if (cond) 5 ... 
        else 6 ...
    }

    function f(...) {
    if (cond){
        1 ...
    } else {
        2 ...
    } 
    if (cond) {
        3 ...
    } else if (cond) {
        4 ...
    }
    g(...);
    }

in the above example, before the call to g(), we have 4 states, that are computed by evaluating following evaluation paths:

- 1, 3 -> S1
- 1, 4 -> S2
- 2, 3 -> S3
- 2, 4 -> S4

now we have to evaluate g with each of these states, to get the full picture of what f does to our values, which adds another 4 states, S1 .. S8

It's obvious that this means we have to maintain a lot of states throughout or program. One challenge to make this a viable strategy for our static analysis approach is to find ways to reduce them. Ideas to that end: 

- merging equivalent states into one before proceeding with evaluation
- use knowledge about our values to reduce the number of branches we evaluate. Especially enums come to mind here, as they're only used in switches, and our representation of values allows us to only evaluate those cases, that actually match a specific constructor. Considering code like the following

        enum X { [20 constructors] }
    
        function g(x:X) switch x { ... } 
        function h(x:X) switch x { ... }
        
        function f(s:String){
            var x:X = deserialize(s);
            g(x);
            h(x);
        }

    We don't know which enum constructor x will be, but the deserialization code will instantiate and return each of those constructors in some branch, so we have at least 20 states when deserialize has returned.
If we don't use our knowledge about these constructors, after evaluating g we'd have to handle 400 states instead of 20 and after evaluating h we'd be at 8000 states instead of 20.

    In the same way we could use conditionals that deal with integers to reduce the set of nested branches we evaluate. 

- Completely skip branches that don't modify state we're interested in.

##### Functions

Since practically everything happens inside functions, and since functions are the primary method of code-reuse, it would be good to be able to transform functions into other functions that, when applied to a set of arguments, and the current state, return a list of side-effects and the new state of the program.

something along the lines of 

    type state = {global:value set, instance: value set, local: value set}
    type evalfunc = state -> ~arguments:value set -> side_effect list * state

##### Branches (old)

While we want to evaluate all branches, we of course can't just evaluate them one after another, letting each branch modify some shared state. Instead, we use an immutable datastructure for the state, and after evaluating each of the branches with exactly the same input-state, we merge the side-effects these branches might cause. A trivial example:

    function one(b:{a:EnumA}) {
        if (cond) b.a = A1(1)[1] else b.a = A2("foo")[2];
    }
    function two(b:{a:EnumA}) {
        if (cond) b.a = A1(1)[1] else if (cond2) b.a = A2("foo")[2];
    }

1. before the branch, b.a holds some value [0]
2. we construct a new EnumA value in both branches, and assign it to field b.a.
3. after we have evaluated the branches
  - for function one:
a set of potential values [1|2] is bound to the slot representing b.a. Value [0] can't be bound to the slot anymore, because in every branch there has been an assignment of a different value.
  - for function two:
this is equivalent, except for the fact that there might not have been any assignment to b.a, value [0] could still be bound, and hence the set of potential values is [0|1|2].

IOW, we have to take the exhaustiveness of assignments in alternative branches into account to accurately determine the potential lifetime of values.

#### Classification

It's obvious that we have many different scenarios to consider, to come up with a solid implementation, we have to deal with every single one of them. The first challenge is to identify these scenarios. 


## GC

As we need something to get going, here some thoughts on the GC:

roots: all statics and references on the stack and in registers, IOW, all objects that can currently be reached directly or while travelling down the stack.

tricolor (white grey black) mark & sweep, what do the colors mean

- at the beginning of the marking phase:
    - grey:  all roots are initially grey - (reachable, but the references haven't all been checked yet) 
    - white: everything else              - (haven't been reached so far)
    - black: empty set

- during the marking phase
    - white: haven't been reached so far
    - grey:  live objects that are reachable, but the references haven't all been checked yet
    - black: live objects that definitely don't reference garbage (IOW reference only black and grey and never white)

- after a GC cycle is completed
    - black: live objects 
    - white: unreachable objects, garbage.
    - grey:  empty set after a cycle is completed

why is this clever? While a naive mark & sweep has to stop the program for a whole mark+sweep cycle, the tricolor invariants can, to a certain extent, be maintained while the program is running. 

Consider an allocation in the middle of the marking phase, while we have some black and grey objects:
we store a ref to the object to another object that is marked either
- white:  
- grey:  in this case we check its references. After that step it's a black object.
- black: same situation as after checking a grey one, 
We then could either mark 
the allocated object grey or check all references we've stored in the object, and then mark it black, too.





