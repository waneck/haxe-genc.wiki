## Outlook
The virtual table design in genc has three main goals:

* optimal virtual function dispatch
* very fast dynamic lookup
* memory efficient type metadata

Its raw (unoptimized) structure is the following:
```
typedef struct interface_info {
	char *interface;
	int offset;
} interface_info;

/* neko-like 31-bit int or pointer */
typedef void* offset_or_object;

typedef struct vtable_slot {
	char *field_name;
	int hash;
	offset_or_object offset_or_object;
} vtable_slot;

typedef struct vtable {
	const typeref* typeref;
	/* interfaces */
	interface_info *interfaces;
	int interfaces_len;
	/* dynamics */
	int dynamic_offset;
	int dynamic_len;
	/* slots */
	vtable_slot slots[];
} vtable;
```

## vtable_slot
Each vtable slot points either to a variable offset in the instance, or to a function pointer.
Like in Neko, it's encoded so that the offset always has: (var & 1) == 1, and the actual offset can be retrieved with: (var >> 1).
Also like Neko, it contains a hashed int that represents the field name.

## Virtual function dispatch
Virtual function dispatch is itself divided into two sections:
* Instances
* Interfaces

### Instances
Since the start of the hierarchy, a slot number is associated with each function:

```
class A
{
	public var i:Int;
	public function func():Void {} //slot 0
}

class B extends A
{
	public var j:Int;
	override function func():Void {} //slot 0
	function func2():Void {} //slot 1
}
```

In order to keep the source code more readable, this is implemented in C using enums:

```
enum HX_A
{
	HX_A_func
}

enum HX_B
{
	HX_B_func,
	HX_B_func2
}
```

Virtual function call is made by accessing the right slot:

```
var instance:A = new B();
instance.func();
```

```
A *instance = B_new();
( (void(*)()) instance->vtable.slots[HX_A_func].offset_or_object )();
```

### Interfaces
Take the following example:

```
interface IA
{
	function func():Void;
}

class A implements IA
{
	function func() {}
}
```

Let's first analyze how the following code will roughly look like:
```
var a:IA = new A();
a.func();
```
```
Interface a = hx_interface_cast(A_new(), "IA");
( (void(*)()) a.instance->vtable.slots[a.interface_offset + HX_IA_func] )();
```
The trick is in the `interface_offset`. The Interface struct is a stack-allocated struct with the following layout:

```
typedef struct Interface {
	Dynamic *instance;
	int interface_offset;
} Interface;
```

Each time a cast to an interface is identified, it is replaced by a call to hx_interface_cast() :

```
Interface hx_interface_cast(Dynamic *instance, char *target_interface)
{
	//search the target interface on instance->vtable.interfaces, and return a new Interface struct 
}
```

Of course, the hx_interface_cast can be further optimized to avoid doing a char* lookup, and also the interfaces variable can be laid down so a binary search is performed

### Interfaces layout example

Let's consider the following classes:

```
interface Interface
{
	function doInterface():Int; //slot 0
}

interface Unrelated
{
	function doUnrelated():Void; //slot 0
}

class A implements Unrelated
{
	function toString():String; //slot 0
	function doUnrelated():Void; //slot 1
}

class B extends A implements Interface
{
	override function toString():String; //slot 0
	function somethingElse():Void; //slot 2;
	function doInterface():Int; //slot 3
}

```

For class B, the vtable layout would look something like:
```
##########################################
# slot #      name      # current_offset #
########################################## begin of slots[]
#   0  #  toString      # 0              #
#   1  #  doUnrelated   # 1              #
#   2  #  somethingElse # 2              #
#   3  #  doInterface   # 3              #
########################################## begin of interface Unrelated
#   0  #  doUnrelated   # 4              #
########################################## begin of interface Interface
#   0  #  doInterface   # 5              #
##########################################
```

That's a simplified version of the info our vtable will contain (current_offset is just the index in the slots[] array).

Now let's say we have:
```
var a:Interface = cast someDynamic;
```

In order to call the functions correctly, we need to find (only one time, when the cast happens) what's the slots[] offset for Interface for this particular type.
In the proposal, this would be in the "interface_info" array:

```
###########################
#  interface  #   offset  #
###########################
# Unrelated   #     4     #
# Interface   #     5     #
###########################
```
So we do a lookup in this structure to see what's the slots[] offset for `Interface` in this type. When we find this, we can store at `struct Interface`'s `interface_offset` variable.
This structure can be further optimized by: 1) using int hashes instead of the interface name; 2) laying them down sorted by the hash, so we can lookup for a hash by using a binary search instead of a linear lookup (may not be worth it though, as these arrays will *tend* to be small)

## Dynamic lookup
Additionally, dynamic lookup can be performed using dynamic_offset and dynamic_len variables.

```
typedef IA = { function func():Void; };

class A
{
	function func() {}
}
```

The following code:
```
var a:IA = new A();
a.func();
```

can be (simplified) executed like:
```
Dynamic *a = A_new();
( (void(*)()) hx_lookup(a->vtable, "func") )();
```

`hx_lookup` is a function that will go through dynamic_offset slots until dynamic_len is filled, looking for the "func" variable. This also can be further optimized by using hashes instead of strings (like neko), and by performing binary search. The slots on `dynamic_offset` will be sorted accordingly.

## Variables and 'offset'
```
interface IA
{
	var i:Int;
	function func():Void;
}

class A implements IA
{
	var i:Int;
	function func():Void;
}
```

The following code:
```
var a:IA = new A();
a.i;
```

can be translated into:
```
Interface *a = hx_interface_cast(A_new(), "IA");
*((int *)((char*)a.instance)[a.instance->vtable.slots[a.interface_offset + HX_IA_i] >> 1]))
```

## Type metatada
Most of this part is still to be determined. We need to look into Std, Reflect and Type classes and determine efficient ways to retrieve all the needed info there.
In special, I think that Std.is() should be made very fast, so we can check casts and thus be memory safe.