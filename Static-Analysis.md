##Terminology
- concrete type: instantiation of a generic type with applied (concrete) type parameters, or type without type parameters

##Goals
- Type Statistics
    - How many concrete types of a given generic type exist?
        - How many and which specializations would we need for a given generic function/method of a generic type?
        - Which are the potential concrete instances of closures that are passed to a HOF/assigned to some var 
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
