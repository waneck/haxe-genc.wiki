##Requirements
1. calls
    - all-dynamic calls need some kind of wrapper, how should that look like?
    - regular calls with (some) dynamic arguments need callsite-checks
2. field access
    -  how do we access fields dynamically?
    -  how do we access and store unknown fields?

3. Std.is (especially inheritance)
   

##Approaches
###General
Every non-valuetype instance carries runtime type information
