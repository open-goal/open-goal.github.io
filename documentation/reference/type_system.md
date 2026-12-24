---
sidebar_position: 1
---

# Type System

## Type System Introduction

OpenGOAL has a type system. Every expression and object in OpenGOAL has a type. With the exception of three special types (`none`, `_varargs_`, and `_type_`), every type has a parent type, and the root of all types is `object`. Types themselves are objects in the runtime that contain some basic information and their method table.

One annoying detail of OpenGOAL is that the type system has some slightly different types for variables and places in memory, and automatic conversions between them.

Another annoying detail is that there are a totally separate set of rules for 128-bit integer types (or children of these). These don't fit in a normal register and are stored in a 128-bit register (an `xmm` register on x86-64) instead.

Some types are boxed vs. unboxed. If you have an object of boxed type, it is possible to figure out its type at runtime. If you have an object of unboxed type, you can't. If you have an unboxed type, you can't tell if it's a boxed or unboxed object.

Some types are value or reference. A value type means it has value semantics, it is passed by value everywhere. A reference type is like a C/C++ pointer or reference, where there is memory allocated for the data somewhere, and the you just pass around a reference to this memory.

This document explains the GOAL type system. The GOAL type system supports runtime typing, single inheritance, virtual methods, and dynamically sized structures.

There's a single type system library, located in `common/type_system`. It is used in both the decompiler and compiler. The decompiler has a single `all-types.gc` file per game (in `decompiler/config/<game>/`) which contains all type information (type definitions and types of globals) of the original game. The same `deftype` parser reads this file and the `deftype`s in `goal_src`, so a type definition in `all-types.gc` can be copied into the source code and will work as is.

The main features are:

- `TypeSystem`: Stores all type information and provides a convenient way to add new types or request information about existing types.
- `Type`: Information about a GOAL Type. A "base GOAL type" is identified by a single unique string. Examples: `function`, `string`, `vector3h`.
- `TypeSpec`: A way to specify either `Type` or a "compound type". Compound types are used to create types which represent specific function types (function which takes two integer arguments and returns a string), or specific pointer/array types (pointer to an integer). These can be represented as (possibly nested) lists, like `(pointer integer)` or `(function integer integer string)`.
- Type Checking for compiler
- Parsing of type definitions for compiler
- Lowest common ancestor implementation for compiler to figure out return types for branching forms.
- Logic to catch multiple incompatible type definitions for both compiler warnings and decompiler sanity checks

The type system stores:

- The types of all global variables (this includes functions)
- Information about all types:
  - Fields/specific details on how to load from memory, alignment, sign extension, size in arrays, etc...
  - Parent type
  - Methods not defined for the parent.
  - States declared for the type (see the process and state section)

It's important that all of the type-related info is stored/calculated in a single location. The proof of concept compiler did not have the equivalent of `TypeSystem` and scattered field/array access logic all over the place. This was extremely confusing to get right.

If type information is specified multiple times, and is also inconsistent, the TypeSystem will either throw an exception or print a warning. When debugging GOAL you will often put the same file through the compiler again and again, changing functions, but not types. In this case, there are no warnings. If the type does change, it will warn (as old code may exist that uses the old type layout), but won't cause the compiler to abort, error, or do something very unexpected.

## Compile-time vs Run-time

The types in the runtime are only a subset of the compile time types. Here are the rules:

- Any compound types become just the first type. So `(pointer my-type)` becomes `pointer`.
- The `inline-array` class just becomes `pointer`.
- Children of integers (bitfield types and enums) disappear and become their parent. So an enum with `:type uint32` is just a `uint32` at runtime.
- The register integer types `int` and `uint` do not exist at runtime.

## Types of Types

Everything in GOAL has a type at compile time. A subset of compile-time types are also available in the runtime as objects with the same name as the type. For example, there is a `string` type, and at runtime there is a global object named `string` which is an object of type `type` containing information about the `string` type.

Some objects have runtime type information, and others don't. Objects which have runtime type information can have their type identified at runtime, and are called "boxed objects". Objects without runtime type information are called "unboxed objects". An unboxed object cannot reliably be detected as a unboxed object - you can't write a function that takes an arbitrary object and tells you if its boxed or not. However, boxed objects can always be recognized as boxed.

All types have a parent type, and all types descend from the parent type `object`, except for the special type `none` (and `_type_` and `_varargs_`, but more on these later). The `none` type doesn't exist in the runtime and is used to represent an invalid value that the compiler should not use. For example, the return type of a function which doesn't return anything is `none`, and attempting to use this value should cause an error.

Here are some important special types:

- `object` - the parent of all types
- `structure` - parent type of any type with fields
- `basic` - parent type of any `structure` with runtime type information.

### Value Types

Some GOAL types are "value types", meaning they are passed by value when used as arguments to functions, return values from functions, local variables, and when using `set!`. These are always very small and fit directly into the CPU registers. Some example value types:

- Floating point numbers
- Integers
- Bitfield types and enums
- Pointers

### Reference Types

Other GOAL types are "reference types", meaning they act like a reference to data when used as arguments to functions, return values from functions, local variables, and when using `set!`. The data can be allocated on a heap, on the stack, or as part of static data included when loading code (which is technically also on a heap). All structure/basic types are reference types.

You can think of these like C/C++ pointers or references, which is how it is implemented. The difference is that there's no special notation for this. A GOAL `string` object is like a C/C++ `string*` or `string&`. A GOAL "pointer to reference type" is like a C/C++ `my_type**`.

Note - this is quite a bit different from C/C++. In C++ you can have a structure with value semantics (normal), or reference semantics (C++ reference or pointer). In GOAL, there is no value semantics for structures! This is great because it means function arguments/variables always fit into registers.

### Dynamic Size Types

Any type which ends with a dynamic array as the last field is dynamic. For these, it's a good idea to implement the `asize-of` method.

### Compound Types

A compound type is a type like "a pointer to an int64" or "a function which takes int as an argument and returns a string". These exist only at compile time, and get simplified at runtime. For example, all pointers become `pointer` and all functions become `function`.

#### Pointer

Pointers work like you would expect. They can only point to memory types - you can't have a `(pointer int)`, instead you must have a `(pointer int32)` (for example). Note that a `(pointer basic)` is like a C++ `basic**` as `basic` is already like a C++ pointer to struct. You can nest these, like `(pointer (pointer int64))`. If you want a pointer with no type, (like C++ `void*`) just use a plain `pointer`. The `(pointer none)` type is invalid.

Like in C/C++, you can use array indexing with a pointer. One thing to note is that a `(pointer basic)` (or pointer to any reference type) is like a C++ "array of pointers to structs". To get the C++ "array of structs", you need an `inline-array`.

#### Arrays

For value types, arrays work as you expect. They have type `(pointer your-type)`. Arrays of references come in two versions:

- Array of references: `(pointer your-type)`, like a C array of pointers
- Array of inline objects: `(inline-array your-type)`, like a C array of structs

The default alignment of structs is 16 bytes, which is also the minimum alignment of `kmalloc`, and the minimum alignment used when using a reference type as an inline field. However, it's possible to violate this rule in a `(inline-array your-type)` to be more efficient. The `your-type` can set a flag (`:pack-me`) indicating it should be packed in an inline array.

The alignment then becomes the maximum alignment of the `your-type` fields. So if you have a type with two `uint32`s (alignment 4 bytes), an `(inline-array your-type)` can then have spacing of 8 bytes, instead of the usual minimum 16. A `(field-name your-type :inline)` of a packed type is also allowed to start at this smaller alignment.

##### Inline Arrays

These are only valid for reference types. They refer to an array of the actual data (like C array of structs) rather than an array of reference (like C array of pointers to structs, or GOAL `(pointer structure)`). At runtime, `inline-array` becomes pointer.

For an inline array of basics, elements are 16-byte aligned. For `structure`s that aren't `basic`, the elements are also 16-byte aligned, unless the type has the `:pack-me` option, where it is the maximum alignment of all members of the structure.

For information about how to create these arrays, see `deftype` (fields in a type) and `new` (create just an array) sections.

##### Boxed Arrays

The compound type `(array your-type)` is a "fancy" array that knows its length and content type. See the `array` built-in type below. Unlike a `(pointer your-type)` or `(inline-array your-type)`, this is a `basic` and can be recognized at runtime. An `(array your-type)` of a reference type is always an array of references.

#### Function

Function compound types look like this `(function arg0-type arg1-type... return-type)`. There can be no arguments. The `return-type` must always be specified, and should be `none` if there is no return value. The argument types themselves can be compound types. In order to call a function, you must have a compound function type - a `function` by itself cannot be called.

A function can have at most 8 arguments.

The special argument type `_varargs_` can be used as the only argument, like `(function _varargs_ object)`, to disable checking of the number and type of arguments. This is used for `format` and a few kernel functions.

A function type can also have a "behavior tag", like `(function int none :behavior my-process-type)`. A behavior is a function that expects the process register to contain a process of the given type. See the method system and process and state sections for more details. Currently `:behavior` is the only tag.

#### State

The compound type `(state arg0-type arg1-type... process-type)` is the type of a state of a process, which is "entered" with the given arguments. See the process and state section. A plain `state` works as well, but you can't `go` to it.

## `deftype`

New types are created with `deftype`.

```opengoal
(deftype type-name (parent-type)
  ["doc-string"]
  (field...)
  [option]...
  )
```

There must be exactly one parent type.

- If the parent is `structure` (or a child of it), you create a new structure type.
- If the parent is `basic` (or a child of it), you create a new basic type.
- If the parent is an integer type, you create a new bitfield type where the fields describe ranges of bits inside that integer instead of separate memory locations.
- Other parents (like `float` or `pointer`) are not allowed.

Example:

```opengoal
(deftype vehicle (basic)
  "A thing with wheels."
  ((name        string)
   (wheel-count int32)
   (position    vector :inline)
   (passengers  handle 4)
   )
  (:methods
   (honk (_type_ float) none)
   (get-speed (_type_) float))
  )
```

A new type inherits all the fields and methods of the parent. The `deftype` form evaluates to `none`. At runtime, it creates (or updates) the `type` object and generates an `inspect` method for the type.

`_type_` is a placeholder used in method declarations that will automatically resolve to the type that the method is being called on. This will also propagate down to child types. As methods always have the object the method is called on as the first argument, `_type_` will almost always be used for that, but it can also be used for the return type or the later arguments.

### Field Definitions

GOAL field definitions look like this:

`(name type-name [array-size] [optional stuff])`

where optional stuff can include these, in any order:

- `:inline`, to mark field as inline. This can only be done for a reference type, and indicates that the data should be stored inline, in the type, rather than just storing a reference to data stored elsewhere.
- `:dynamic`, to mark field as dynamically-sized array (must be the last field in the type)
- `:offset x` where x is a number, to manually specify where the field is located
- `:overlay-at other-field` to place the field at the same offset as an existing field. Instead of a field name, you can also use a deref like `(-> other-field x)` or `(-> some-array 2)` to overlay a field inside of an inline structure, or an element of an array.
- `:override` to change the type of a field that was defined in a parent type. The new type must be a child of the old type, and everything else must stay the same. For example, a child of `process-drawable` can do `(root collide-shape :override)` if it knows that `root` will always be a `collide-shape`.
- `:offset-assert x` to make the compiler throw an error if the automatically placed field doesn't end up at offset `x`.

The array size, if given, must come right after the type. It can be a number or a constant.

There are also a few options that are only used by the decompiler and have no effect on compiled code: `:score`, `:decomp-as`, `:handle-type` and `:do-not-decompile`.

There are many combinations of reference/value, dynamic/not-dynamic, inline/not-inline, array-size/no-array-size, and it can be confusing. This list explains all that are valid.

- Value type, no modifiers: a single value is stored in the field. The field type is the value type.
- Value type, `:dynamic`: the field marks the beginning of an array (of unknown size). Field type is `(pointer your-type)`
- Value type, with array size: the field marks the beginning of an array (of known size). Field type is `(pointer your-type)`
- Value type, with `:inline`: invalid in all cases.
- Reference type, no modifiers: a single reference is stored in the type. Type of field is `your-type` (a C++ pointer).
- Reference type, `:inline`: a single object is stored inside the type. Type of field is `your-type` still (a C++ pointer). The access logic is different to make this work.
- Reference type, `:dynamic` or array size: the field marks the beginning of an **array of references**. Field type is `(pointer your-type)`. Like C array of pointers.
- Reference type, `:inline` and (`:dynamic` or array size): the field marks the beginning of an **array of inline objects**. Field type is `(inline-array your-type)`. Like C array of structs.

Bonus ones, for where the array is stored _outside_ of the type:

- A dynamically typed GOAL array, stored outside your type (think `std::vector`): use `(name (array your-type))`
- A dynamically typed GOAL array, stored inside your type: Not allowed, `array` is dynamic!
- An array of value types, stored outside your type: use `(name (pointer your-type))`
- An array of references (C++ array of pointers), stored outside your type: use `(name (pointer your-ref-type))`
- An array of objects of reference type (C++ array of structs), stored outside your type: use `(name (inline-array your-ref-type))`

Of course, you can combine these, to get even more confusing types! But this seems uncommon.

#### Field Placement

The compiler places fields with the simple approach of "place the next field as close as possible to the end of the last field", respecting the field's alignment. This results in the same layout as the original game in almost all cases. A value type is aligned to its size. A reference is aligned to 4 bytes. An inline structure is aligned to 16 bytes, unless it is a `:pack-me` or `:allow-misaligned` type.

The order of fields in the `inspect` method is the order fields are listed in in the type definition. In the cases where simple placement gives the wrong answer for a type from the original game, this is due to somebody manually specifying an offset, and you must use `:offset` or `:overlay-at`. Many GOAL types have overlapping fields (like a C `union`), which is done the same way:

```opengoal
(deftype vector (structure)
  ((data float 4)
   (x    float   :overlay-at (-> data 0))
   (y    float   :overlay-at (-> data 1))
   (z    float   :overlay-at (-> data 2))
   (w    float   :overlay-at (-> data 3))
   (quad uint128 :overlay-at (-> data 0))
   )
  )
```

A manually placed field must still be properly aligned.

In older code and `all-types.gc`, you will see every field with an `:offset-assert`, and every type with a `:size-assert`, `:method-count-assert` and `:flag-assert`. These were generated by the decompiler to check that the type system does the right thing. They are still supported, but not used.

### Type Options

After the field list, a number of options can be given.

- `(:methods method-declaration...)` declares new methods. See the method system section.
- `(:states state-declaration...)` and `(:state-methods state-declaration...)` declare states. Only useful for children of `process`. See the process and state section.
- `:pack-me` allows the type to be packed more tightly in inline arrays and inline fields, as described above.
- `:allow-misaligned` allows an inline array of this type to start at an address that isn't 16-byte aligned, without changing the spacing between elements.
- `:no-runtime-type` will not create a `type` object at runtime. This is used for types which are created by the C Kernel, or bitfield types that don't need it.
- `:no-inspect` will skip generating an `inspect` method.
- `:final` (only for basics) means that the type can't have children. This allows the compiler to skip the runtime type lookup for method calls. The only type in the games that uses this is `string`.
- `:always-stack-singleton` (only for structures, not basics) means that every `(new 'stack-no-clear 'my-type)` in a function will return the same memory.
- `:heap-base x` sets the `heap-base` field of the `type`. For children of `process`, the compiler computes this automatically. `inline-array-class` uses this to set the array stride/element size.
- `:size-assert x`, `:method-count-assert x` and `:flag-assert x` make the compiler throw an error if the size of the type, the number of methods, or the "flags" (a combination of size, heap base, and method count) is different from `x`.

### Bitfield Types

A bitfield type is a child of an integer type. It is a value type.

```opengoal
(deftype rgba (uint32)
  ((r uint8 :offset 0)
   (g uint8 :offset 8)
   (b uint8 :offset 16)
   (a uint8 :offset 24)
   )
  )
```

The fields of a bitfield type work differently:

- An `:offset` (in bits) is always required. Fields are never placed automatically, and are allowed to overlap.
- An optional `:size` (in bits) can be given. If it is left out, the size of the field's type is used.
- The type of the field can be an integer, a `float` (must be 32 bits), a `symbol`, a `pointer`, a reference to a structure, or another bitfield or enum type. If the type of the field is signed, the field will be sign extended when it is read.

Bitfields are accessed with `->` and modified with `set!`. Setting a bitfield reads the whole value, changes the bits, and writes the whole value back. A bitfield value can be created with `(new 'static 'rgba :r 255 :a 128)`.

The parent can be any integer type up to `uint128`. In a 128-bit bitfield, each field must fit entirely within the lower 64 bits (bits 0–63) or entirely within the upper 64 bits (bits 64–127). A field that starts in the lower half and ends in the upper half is a compile error, which also means no field can be wider than 64 bits.

### `declare-type`

Sometimes, a `deftype` may define fields of a type that is not defined yet, or you want to use a type that will only be defined in a later file.

```opengoal
(declare-type type-name parent-type)
```

This tells the compiler that the type `type-name` will exist, and that it is a child of `parent-type`. The parent doesn't have to be the real parent. It only needs to be good enough for the compiler to know what kind of type it is. After this, the type can be used as the type of a (non-inline) field, a function argument, or anywhere else where the compiler doesn't need to know the size or fields. Trying to access fields or create an object will be an error until the type is fully defined.

If you declare the type as `structure`, the compiler will not allow method calls on it, as it has no idea if the real type is a `basic` and needs a virtual call.

## `defenum`

An enum is a child of an integer type with named values.

```opengoal
(defenum enum-name ["doc-string"] [:type integer-type] [:bitfield #t|#f] [:copy-entries other-enum]
  (entry-name [value])...
  )
```

The default type is `int64`. If the value of an entry is left out, it is one higher than the  previous highest value, or 0 if it is the first one. The `:copy-entries` option copies all entries of another enum, which is useful if you need the same enum with a different integer type.

To get a value of an enum, use the name of the enum like a function:

```opengoal
(defenum fruit
  :type uint8
  (apple 0)
  (banana)
  (orange 5)
  (kiwi)
  )

(fruit banana) ;; 1, with type fruit
(fruit kiwi)   ;; 6, with type fruit
```

If `:bitfield` is `#t`, the enum is a "bitfield enum". The value of each entry is then the index of a bit, and any number of entries can be combined:

```opengoal
(defenum my-flags
  :bitfield #t
  :type uint32
  (enabled 0)
  (visible 1)
  (hidden-in-debug 4)
  )

(my-flags)                 ;; 0
(my-flags visible)         ;; 2
(my-flags enabled visible) ;; 3
```

Bitfield enums are usually tested and modified with `logtest?`, `logior!` and `logclear!`:

```opengoal
(if (logtest? (-> obj flags) (my-flags enabled))
    (logclear! (-> obj flags) (my-flags visible hidden-in-debug)))
```

Enums do not exist at runtime, they become their integer type, so an `inspect` will just print the raw value. There are some macros to help with this, like `enum->string` and `bit-enum->string`.

:::warning
Don't confuse bitfield enums (a `defenum` where each entry is one bit) with bitfield types (a `deftype` where each field is a range of bits).
:::

## Built-in Types

There are a number of built-in types. I use "abstract" type to refer to a type that is only a parent type.

### `none`

This is a special type that represents "no information". This is the return type of a function which returns nothing, and also the return type of an expression that doesn't return anything. For example, the expression `(goto x)` does not produce a value, so its type is `none`.

### `object`

This is the parent type of all types. This is an abstract class. In a variable, this is always `object`, and can hold any `object`. In memory, it takes up 4 bytes, so it can hold everything except for 64-bit and 128-bit integers. However, when used as a function argument, it works fine with 64-bit integers. This type is neither boxed nor unboxed and is neither value nor reference.

### `structure` (child of `object`)

This is the parent type of all types with fields. This is an abstract class and a reference class. A `structure` can hold any `structure`, both in memory and in a variable. It is unboxed.

### `basic` (child of `structure`)

This is the "boxed" version of `structure`. The first field of a basic is `type`, which contains the `type` of the object. It is boxed and a reference. A `basic` can hold any `basic`, both in memory and in a variable.

The reference to a basic points 4 bytes after the start of its memory, right after the `type` field. The lower three bits of `basic`'s address are always `100`, which is how the game tells a `basic` apart from a `pair` or a `binteger` at runtime.

### `symbol`

A symbol has a name and a value. The name is a string, and the value is an `object` in memory (4 bytes). Note that this means that you cannot store a 64-bit integer in a symbol. It is considered "bad" to store unboxed objects in symbols, though you can get away with it sometimes.

All `symbol`s are stored in the global symbol table. As a result, you cannot have multiple symbols with the same name. A name is enough to uniquely determine the symbol. To get a symbol, use the syntax `'symbol-name`. To get the value, use `symbol-name`.

In Jak 1 and 2, the symbol table is a hash table. In Jak 3 and X, the name lookup was replaced with symbol IDs and many symbols do not store their name in order to save space. OpenGOAL always stores the names and does not use the IDs, the names are looked up in a separate hash map in C++, while the GOAL table is just a list of slots.

On PS2, the `s7` register was set up to always point to the middle of the symbol table. On OpenGOAL, the equivalent is `r14`.

Each global variable, type, and named global function has a symbol for it which has the variable, type, or function as its value. The linker is able to perform symbol table lookups at link time and patch the code so you don't have to do a symbol table lookup every time you access a global variable, function, or type.

You can also use symbols as an efficient way to represent an enum. For example, a function may return `'error` or `'complete` as a status. The compiler is able to compare symbols for equality very efficiently (just a pointer comparison, as symbols are a reference type).

In Jak 1, `symbol` is a child of `basic` and has a size of 8 bytes.

In Jak 2 and later, symbols are a bit different:

- Only 4 bytes
- `symbol` is a child of `object`, so the `type` field is gone
- To make up for the missing `type` field, a symbol's address is offset by 1 byte past where it actually starts, similar to how `basic`s are offset by 4 bytes due to the type tag

### `type` (child of `basic`)

A `type` stores information about an OpenGOAL type, including its size, parent, and name (stored as a `symbol`). It also stores the method table. Some OpenGOAL types (children of integers, bitfield types, enums, compounds types) do not have runtime types, and instead become the parent/base type. But these types cannot have runtime type information. It is a reference type, is boxed, and is dynamically sized (the method table's size is not fixed).

### `string` (child of `basic`)

A string. The string is null terminated and also stores the buffer size. This type is a reference type, is boxed, and is also dynamically sized.

### `function` (child of `basic`)

A function. Boxed and reference. It is a reference to a function, so it's like a C/C++ function pointer type.

### `kheap` (child of `structure`)

A simple bump-allocated heap. Doesn't store the heap memory, just metadata. Supports allocating from either the top or the bottom. This is used as the memory allocation strategy for the global, debug, and level heaps. Unboxed, reference, not dynamic.

### `array` (child of `basic`)

A "fancy" array, also called a "boxed array". It stores its `length`, its `allocated-length`, and the `content-type` of its elements, followed by the data. It is boxed, a reference type, and dynamically sized. When used as the compound type `(array your-type)`, the compiler knows the type of the elements and you can access them directly with `(-> arr 0)`. The `print` and `inspect` methods of `array` will print all the elements.

An `array` of reference types stores 4-byte references, they are **not** inlined. An `array` of value types stores the values directly.

### `pair` (child of `object`)

A pair. It is boxed, the lower three bits are always `010`. You should not make child types of `pair`. The two objects stored by the pair are `object`s, so they are 4 bytes each.

Lists are built from pairs. The end of a list is the special empty list, written `'()`.

### `pointer` (child of `object`)

It is a 32-bit value type containing a pointer. Not boxed, value type. See section on compound types for more information.

### `inline-array` (child of `object`)

A pointer to an array of inline objects. Exists only at compile time, and is a `pointer` at runtime. Must be used as a compound type. See section on compound types for more information.

### `number` (child of `object`)

Abstract type for all numbers. Value type. 64-bits.

### `float` (child of `number`)

4-byte, single precision floating point number. Value type.

### `integer` (child of `number`)

Abstract class for integer numbers. Child classes are `sinteger` (signed integer), `uinteger` (unsigned integer), and `binteger` (boxed-integer, always signed). These are all 64-bit types.

Children of `sinteger` and `uinteger` are `int8`, `int16`, `int32`, `int64`, `int128`, `uint8`, `uint16`, `uint32`, `uint64`, `uint128`. These are the size you expect, value types, and not boxed. These only exist as memory types. In a variable, there is only `int` and `uint` (and the 128-bit types). These are both 64-bit types. All integer operations (math, logical, shifts) are 64-bit.

The `binteger` is a boxed integer. It is a 61 bit signed integer (the other three bits are lost due to the number being boxed). The lower 3 bits of a `binteger` are always zero.

There is also `seconds`, a child of `int64` that only exists at compile time. It is used for fields that store a time in ticks (300 ticks = 1 second), so `inspect` can print it as seconds.

The 128-bit integers are special. Variables of these types are stored in 128-bit registers. You can load them from memory, store them in memory, pass them to functions and return them from functions. But normal math does not work on them. To do something with them, you have to use the inline assembly forms, or convert them to 64-bit integers, which keeps the lower 64 bits.

### Other Built-in Types

These are also known to the compiler when it starts, created by the C Kernel:

- `vu-function` (child of `structure`): A chunk of code that would run on the PS2's vector units.
- `link-block` (child of `basic`): Linking data for an object file.
- `connectable` (child of `structure`): A node for the kernel's `engine` and `connection` system.
- `file-stream` (child of `basic`): A file that can be read or written. Kinda like a C `FILE`.

There are many more types that are built-in, like `process`, `thread`, `state`, `handle` or `inline-array-class`, but these are normal types that are defined in the kernel's GOAL code (`gcommon.gc` and `gkernel-h.gc`).

## The `type` Object

A `type` has the following fields:

- `symbol`: The symbol with the name of the type. The value of this symbol is the type.
- `parent`: The parent type. The parent of `object` is `object`.
- `size`: The size of an object of this type in memory. For a `basic`, this includes the type field. For dynamically sized types, this is the size without the dynamic part.
- `psize`: The size, rounded up to the next 16 bytes.
- `heap-base`: Only used for some types. For children of `process`, this is the amount of memory that the fields of the type (not including the fields of `process` itself) take up, so the kernel knows where the process heap starts. `inline-array-class` uses it for the size of an element.
- `allocated-length`: The number of entries in the method table.
- `method-table`: The method table. This is a dynamic array of `function`, but some types store other objects in the method table sometimes. Most notably, many `process`es store their `state` objects in the method table as virtual states, allowing you to inherit and override them in child types.

You can access `type`s like any other field.

```opengoal
;; get the parent type object of "my-obj"
(-> my-obj type parent)

;; get the size of the "vector" type
(-> vector size)

;; get the value of the 'basic symbol, which is just the "basic" type object
(-> 'basic value)
```
