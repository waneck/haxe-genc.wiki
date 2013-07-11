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