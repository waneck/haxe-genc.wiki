##Terminology
- concrete type: instantiation of a generic type with applied (concrete) type parameters, or type without type parameters

##Goals
- Type Statistics
    - How many concrete types of a given generic type exist?
        - How many and which specializations would we need for a given generic function/method of a generic type?
        - Which are the potential concrete instances of closures that are passed to a HOF/assigned to some 
var
    - Which Interfaces are implemented by which classes? Does it make sense to specialize certain functions for the classes implementing an Interface?
    - Which types are coerced to which structural types? Can the fields be arranged to find a common layout, so the field lookup via dtable can be avoided?
    - which structural types can be grouped in a way so a single dtable can be used for more than one type?
    - Which (private, implementation helper) types are isolated from the outside via their classes interface, so that the lifetime of their values entirely depends on the lifetime of their user-facing host-type, can we make use of that property?
    - Which types reference which other types? Can we identify groups of types that might be gc'd safely without doing a full GC cycle?
    
- Flow Analysis
    - Null Analysis
        - Could it be null? 
        - Does it leave context?
    - Side Effects & Lifetime Analysis
        - Does a function potentially throw? If yes, which types?
        - Is a function pure?
        - Does a given function mutate its arguments? Which ones?
        - Does a function assign to static/instance/context vars? Which ones?

        - How long does a value live? 
        - Does it leave context?
        - Which values have similar lifetimes and hence can be destroyed in bulk?

##Ideas
- metadata to enforce immutability?
- metadata to enforce purity?