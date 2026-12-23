---
sidebar_position: 3
---

# Syntax and Examples

## The Basics

### Atoms

An "atom" in Lisp is a form that can't be broken down into smaller forms. For example `1234` is an atom, but `(1234 5678)` is not. OpenGOAL supports the following atoms:

### Integers

All integers are by default `int`, a signed 64-bit integer. You can use:

- decimal: Like `123` or `-232`. The allowable range is `INT64_MIN` to `INT64_MAX`.
- hex: Like `#x123`. The allowable range is `0` to `UINT64_MAX`. Values over `UINT64_MAX` will wrap around.
- binary: Like `#b10101010`. The range is the same as hex.
- character:
  - Most can be written like `#\c` for the character `c`.
  - Space is `#\\s`
  - New Line is `#\\n`
  - Tab is `#\\t`
  - A character is just an integer with the ASCII value of the character. There is no separate character type.

GOAL has some weird behavior when it comes to integers. It may seem complicated to describe, but it really makes the implementation simpler - the integer types are designed around the available MIPS instructions.

Integers that are used as local variables (defined with `let`), function arguments, function return values, and intermediate values when combining these are called "register integers", as the values will be stored in CPU registers.

Integers that are stored in memory as a field of a `structure`/`basic`, an element in an array, or accessed through a `pointer` are "memory integers", as the values will need to be loaded/stored from memory to access them.

The "register integer" types are `int` and `uint`. They are 64-bit and mostly work exactly like you'd expect. Multiplication, division, and mod, are a little weird and are documented separately.

The "memory integer" types are `int8`, `int16`, `int32`, `int64`, `uint8`, `uint16`, `uint32`, and `uint64`.

Conversions between these types are completely automatic - as soon as you access a "memory integer", it will be converted to a "register integer", and trying to store a "register integer" will automatically convert it to the appropriate "memory integer". Signed memory integers are sign extended when they are loaded, and unsigned ones are zero extended. Storing just writes the lower bits, without any check that the value fits. The only exception is static data, where the compiler gives an error if a value does not fit. It (should be) impossible to accidentally get this wrong.

Enums and bitfield types are children of memory integers, and they keep their type when they are loaded into a register. So if you load a field with an enum type, you get that enum type, not `int`.

The 128-bit integers `int128` and `uint128` follow their own rules. See the type system section.

#### Side Note

- Integers are value types, so you can't do things like `(new 'static 'int32)` or `(new 'stack 'int32)`. If you need the address of an integer, use an array of size 1.
- If there aren't enough hardware registers, "register integers" can be spilled to stack, but keep their "register integer" types. This process should be impossible to notice, so you don't have to worry about it.

### String

A string generates a static string constant. Currently the "const" of this string "constant" isn't enforced. Creating two identical string constants creates two different string objects, which is different from GOAL and should be fixed at some point.

The string data is in quotes, like in C. The following escapes are supported:

- Newline: `\n`
- Tab: `\t`
- The `\` character: `\\`
- The `"` character: `\"`
- Any character: `\cXX` where `XX` is the hex number for the character.

### Float

Any number constant with a decimal in it. The trailing and leading zeros and negative sign is flexible, so you can do any of these:

- `1.`, `1.0`, `01.`, `01.0`
- `.1`, `0.1`, `.10`, `0.10`
- `-.1`, `-0.1`, `-.10`, `-0.10`

Like string, it creates a static floating point constant. In later games the float was inlined instead of being a static constant.

All floats are 32-bit single precision. There is no `double`.

### Symbol

Use `symbol-name` to get the value of a symbol and `'symbol-name` to get the symbol object.

`#t` and `#f` are an exception, you can omit the `'` for them.

### Comments

Use `;` for line comments and `#|` and `|#` for block comments.

## Compiling a list

When the compiler encounters a list like `(a b c)` it attempts to parse in multiple ways in this order:

1. A GOOS macro
2. A compiler form
3. An enum
4. A function or method call

Note that macros come first, so it is possible (but a terrible idea) to define a macro with the same name as a compiler form. For the last case, it is a function call if the head of the list is a local variable, a known global symbol, or anything that isn't a symbol (like a `lambda` or another list). `inspect` and `print` are special cases, they are always considered method calls despite function symbols with those names existing. Otherwise the compiler treats it as a method call on the first argument. See the method system section.

## Compiling an integer

Integers can be specified as

- decimal: `1` or `-1234` (range of `INT64_MIN` to `INT64_MAX`)
- hex: `#x123`, `#xbeef` (range of `0` to `UINT64_MAX`)
- binary: `#b101010` (range of `0` to `UINT64_MAX`)

All integers are converted to the signed "integer in variable" type called `int`, regardless of how they are specified.
Integer "constant"s are not stored in memory but instead are generated by code, so there's no way to modify them.

## Compiling a string

A string constant can be specified by just putting it in quotes. Like `"this is a string constant"`.
There is an escape code `\` for string:

- `\n` newline
- `\t` tab character
- `\\` the `\` character
- `\"` the `"` character
- `\cXX` where `XX` is a two character hex number: insert this character.
- Any other character following a `\` is an error.

OpenGOAL stores strings in the same segment of the function which uses the string. I believe GOAL does the same.

In GOAL, string constants are pooled per object file (or perhaps per segment) - if the same string appears twice, it is only included once. OpenGOAL currently does not pool strings. If any code is found that modifies a string "constant", or if repeated strings take up too much memory, string pooling will be added.

For now I will assume that string constants are never modified.

## Compiling a float

A floating point constant is distinguished from an integer by a decimal point. Leading/trailing zeros are optional. Examples of floats: `1.0, 1., .1, -.1, -0.2`. Floats are stored in memory, so it may be possible to modify a float constant. For now I will assume that float constants are never modified. It is unknown if they are pooled like strings.

Trivia: Jak 2 realized that it's faster to store floats inline in the code.

## Compiling a symbol

A `symbol` appearing in code is compiled by trying each of these in the following order

1. Is it `#t` or `#f`? Then it is the symbol object.
2. Try `mlet` symbols
3. Try "lexical" variables (defined in `let`, or function arguments)
4. Try global constants (`defconstant` and `defglobalconstant`)
5. Try global variables (includes named functions and all types)

It is an error if a name is both a global constant and a global variable. If nothing matches, you get an error that the symbol was looked up as a global variable but does not exist. If you want to use something that is defined later, you must tell the compiler about it first with `define-extern` or `declare-type`.

## The Special `none` type

Anything which doesn't return anything has a return type of `none`, indicating the return value can't be used. This is similar to C's `void`.

The form `(none)` gives you a value of type `none`. This is useful as the last form in a function that should return nothing. There is also `(empty)`, which the decompiler uses as the body of a loop with nothing in it.

:::warning
This is not to be confused with the function `nothing`, which is a real function that takes no arguments, does nothing, and returns `none`. It's used as a placeholder for function pointers.
:::

## GOAL Structs vs. C Structs

There is one significant difference between C and GOAL when it comes to structs/classes - GOAL variables can only be references to structs.

As an example, consider a GOAL type `my-type` and a C type `my_type`. In C/C++, a variable of type `my_type` represents an entire copy of a `my_type` object, and a `my_type*` is like a reference to an existing `my_type` object. In GOAL, an object of `my-type` is a reference to an existing `my-type` object, like a C `my_type*`. There is no equivalent to a C/C++ `my_type`.

As a result you cannot pass or return a structure by value.

Another way to explain this is that GOAL structures (including `pair`) always have reference semantics. All other GOAL types have value semantics.

## Pointers

GOAL pointers work a lot like C/C++ pointers, but have some slight differences:

- A C `int32_t*` is a GOAL `(pointer int32)`
- A C `void*` is a GOAL `pointer`
- In C, if `x` is a `int32_t*`, `x + 1` is equivalent to `uintptr_t(x) + sizeof(int32_t)`. In GOAL, all pointer math is done in units of bytes.
- In C, you can't do pointer math on a `void*`. In GOAL you can, and all math is done in units of bytes.

In both C and GOAL, there is a connection between arrays and pointers. A GOAL array field will have a pointer-to-element type, and a pointer can be accessed as an array.

To do pointer math, use `&+`, which adds a number of bytes to a pointer and keeps the type of the pointer. To get the difference between two pointers in bytes, use `&-`. To get the address of a field or array element, use `&->`. Pointer arithmetic with `&+` and `&-` is always in bytes, unlike C where it depends on the type size.

One confusing thing is that a `(pointer int32)` is a C `int32_t*`, but a `(pointer my-structure-type)` is a C `my_structure_type**`, because a GOAL `my-structure-type` is like a C `my_structure_type*`.

## Inline Arrays

One limitation of the system above is that an array of `my_structure_type` is actually an array of references to structures (C `object*[]`). It would be more efficient if instead we had an array of structures, laid out together in memory (C `object[]`).

GOAL has a "inline array" to represent this. A GOAL `(inline-array thing)` is like a C `thing[]`. The inline-array can only be used on structure types, as these are the only reference types.

## Fields in Structs

For a field with a reference type (structure/basic)

- `(data thing)` is like C `Thing* data;`
- `(data thing :inline)` is like C `Thing data;`
- `(data thing 12)` is like C `Thing* data[12];`. The field has `(pointer thing)` type.
- `(data thing 12 :inline)` is like `Thing data[12];`. The field has `(inline-array thing)` type

For a field with a value type (integer, etc)

- `(data int32)` is like C `int32_t data;`
- `(data int32 12)` is like `int32_t data[12];`. The field has `(pointer int32)` type.

Using the `:inline` option on a value type is not allowed.

## `->`

Fields, array elements, and pointers are all accessed with the dereference form `->`. You can chain as many accesses as you want in a single `->`:

```opengoal
(-> obj position)       ;; &obj->position (inline field)
(-> obj position x)     ;; obj->position.x
(-> obj root)           ;; obj->root (reference field)
(-> obj root trans x)   ;; obj->root->trans.x (reference field, then inline field)
(-> obj items i name)   ;; obj->items[i].name (inline array)
(-> int-pointer)        ;; *int_pointer
(-> int-pointer 0)      ;; equivalent to (-> int-pointer)
(-> int-pointer 3)      ;; int_pointer[3]
```

The syntax is the same for reference and inline fields. If `position` is stored inline, `(-> obj position)` gives you a reference to it (`&obj->position` in C). Inline structures cannot be `set!` directly, you have to copy their contents instead.

The result can be used as a value, or as a place to `set!`:

```opengoal
(set! (-> obj position x) 1.0)
```

Leaving out the index, like in `(-> int-pointer)`, only works on pointers. For an inline array or a boxed array, you have to use index 0.

See the library section for the exact rules.

## Dynamic Structs

GOAL structure can be dynamically sized, which means their size isn't determined at compile time. Instead the user should implement `asize-of` to return the actual size.

This works by having the structure end in an array of unknown size at compile time. In a dynamic structure definition, the last field of the struct should be an array with an unspecified size. To create this, add a `:dynamic` option to the field and do not specify an array size. This can be an array of value types, an array of reference types, or an inline-array of reference types.

The `size` of a dynamic struct (in its `type`, and from `size-of`) is the size assuming the dynamic array has 0 elements.

A dynamic type needs its own `new` method that takes the number of elements, computes the real size, and gives it to `object-new`. For example, this is (roughly) how `inline-array-class` in the kernel does it. Each child type stores the size of its elements in the `heap-base` field of its type.

```opengoal
(deftype inline-array-class (basic)
  ((length           int32)
   (allocated-length int32)
   (data             uint8 :dynamic))
  (:methods
   (new (symbol type int) _type_)))

(defmethod new inline-array-class ((allocation symbol) (type-to-make type) (len int))
  (let ((this (object-new allocation
                          type-to-make
                          (the-as int (+ (-> type-to-make size) (* len (the-as int (-> type-to-make heap-base))))))))
    (when (nonzero? this)
      (set! (-> this length) len)
      (set! (-> this allocated-length) len))
    this))
```

## How To Create GOAL Objects - `new`

GOAL has several different ways to create objects, all using the `new` form.

### Heap Allocated Objects

A new object can be allocated on a heap with `(new 'global 'obj-type [new-method-arguments])`.
This simply calls the `new` method of the given type, with the allocation and the type as the first two arguments. The supported allocations are:

- `'global` - the global heap. Things allocated here are never freed.
- `'debug` - the debug heap. Only use this for things that are only needed in debug mode, because in retail mode the debug heap has no memory.
- `'loading-level` - the heap that things are currently being loaded into. While a level is loading, this is the heap of the level.
- `'process` - the heap of the current process. This should only be done while the process is being initialized.
- `'process-level-heap` - a level heap picked by the engine while it is spawning the processes of a level.

There is no way to free a single object. Memory is only given back when the entire heap is reset, for example when a level is unloaded or a process dies.

To do an "in place new" in memory that you already have, you can't use the `new` form. Instead, call the `new` method directly with the address as the allocation: `((method-of-type my-type new) (the-as symbol my-memory) my-type)`.

This will only work on structures and basics. If you want a heap allocated float/integer/pointer, create an array of size 1.
This will work on dynamically sized items.

### Heap Allocated Arrays

You can construct a heap array with `(new 'global 'inline-array 'obj-type count)` or `(new 'global 'array 'obj-type count)`.
The memory is zeroed, but no constructors are called. Note that the `array` version creates a `(pointer obj-type)` plain array,
**not** a boxed GOAL `array` type fancy array.

Because no constructors are called, you cannot provide constructor arguments. This also means that an inline array of basics made this way will not have the `type` fields set up.
You cannot use this on dynamically sized member types. However, the array size can be determined at runtime.

To get a fancy boxed array, use `(new 'global 'boxed-array obj-type count)`. This calls the `new` method of `array` and gives you an `(array obj-type)`. Note that the content type is not quoted here. The `length` and `allocated-length` are both set to `count`.

```opengoal
(let ((arr (new 'global 'boxed-array int16 12)))
  (set! (-> arr 3) 100)
  (length arr) ;; 12
  )
```

### Static Objects

You can create a static object with `(new 'static 'obj-type [field-def]...)`. It can be a structure, basic, bitfield, array, boxed array, or inline array. The object is stored in the object file, next to the code, and the `new` form just returns the address to it.

:::danger
There is only one copy of a static object, so if you modify it, it stays modified the next time the code runs. This is very important to keep in mind in places like loops, as creating a static object there will not give you multiple objects.

```opengoal
(let ((arr (new 'static 'boxed-array :type my-type :length 5)))
  (dotimes (i (length arr))
    (set! (-> arr i) (new 'static 'my-type))
    )
  )
```

In this example, only one static `my-type` will be created and all array entries will end up pointing to the same object. You can use a macro or call `new` multiple times to get unique objects.

Stack allocations in a loop behave similarly. Each `(new 'stack ...)` form gets a single slot in the function's stack frame, so every iteration returns the same address.
:::

Each static field def looks like `:field-name field-value`. The `field-value` is evaluated at compile time. Fields
can be integers, floats, symbols, pairs, strings, types, enums, lambdas, or other statics. These field values may come from macros or GOAL constants.

```opengoal
(define *my-settings*
  (new 'static 'my-settings
       :name "default"
       :speed (meters 2.5)
       :mode 'fast
       :flags (my-flags enabled visible)
       :offset (new 'static 'vector :x 1.0 :y 2.0 :w 1.0)
       :callback (lambda ((x int)) (+ x 1))
       :parent-type (type-ref process)))
```

- A field which is an inline structure is set with another `(new 'static ...)` of the same type, which is then stored inside.
- A field which is a reference can be set to another `(new 'static ...)`, or to `#f`.
- A field which is an array (inline or not) is set with a static array of the same size or smaller.
- A field of type `type` (or `object`) can be set to a type with `(type-ref type-name)`. Just writing the type name doesn't work as it is a global variable that isn't known at compile time. If the compiler doesn't know the type yet, use `(type-ref type-name :method-count 20)` to tell it how many methods the type will have, so the linker can create an empty type with enough space if it has to.
- Integer fields are checked to make sure the value fits in the field.

For bitfields, there is an exception, and fields can be set to expression that are not known at compile time. The compiler will generate the appropriate code to combine the values known at compile time and run time. This exception does not apply to a bitfield inside of another `(new 'static ...)`. Note that a static bitfield isn't really "static data", it is just an integer constant.

Fields which aren't explicitly initialized are zeroed, except for the type field of basics, which is properly initialized to the correct type.

This works on dynamically sized structures too, but only if the dynamic field is given a static array.

### Static Arrays

There are three kinds of static arrays:

```opengoal
;; plain array: (new 'static 'array type min-size values...)
;; type is (pointer int32)
(new 'static 'array int32 4 1 2 3)

;; inline array: (new 'static 'inline-array type min-size values...)
;; type is (inline-array vector)
(new 'static 'inline-array vector 2
     (new 'static 'vector :x 1.0)
     (new 'static 'vector :y 1.0))

;; boxed array: (new 'static 'boxed-array :type type [:length l] [:allocated-length al] values...)
;; type is (array symbol)
(new 'static 'boxed-array :type symbol :length 2 :allocated-length 8 'a 'b)
```

For the plain and inline arrays, the size of the array is the larger of the given `min-size` and the number of values. For boxed arrays, the `length` defaults to the number of values and `allocated-length` defaults to `length`. Elements which aren't given are zero. The element type is not quoted in any of these.

### Static Pairs and Lists

Quoting a list creates static pairs.

```opengoal
(define *my-list* '(a b (c d) "string" 12))
```

A static list can contain symbols, strings, integers (which are stored as `binteger`s), other lists, and `(new 'static ...)` forms. Nothing inside is evaluated. The exception is that you can use `,` (unquote) to expand a macro or insert a `lambda`.

```opengoal
'(func ,(lambda () (format #t "hello~%")))
```

### Stack Allocated Arrays

Use `(new 'stack-no-clear 'array 'int32 4)` to get a `(pointer int32)` to 4 integers on the stack, or `(new 'stack-no-clear 'inline-array 'vector 4)` to get an `(inline-array vector)`. Unlike heap allocated arrays, these stack arrays
must have a size that can be determined at compile time. The objects are uninitialized.

A boxed array on the stack is created with `(new 'stack 'boxed-array int32 4)`. This one does call the `new` method of `array`, so it is zeroed and set up properly.

### Stack Allocated Structures

`(new 'stack 'obj-type [new-method-arguments])` works like a heap allocation, the object is initialized with the constructor. The constructor must support "stack mode". Using `object-new` supports stack mode so usually you don't have to worry about this. The structure's memory will be memset to 0 with `object-new` automatically.

`(new 'stack-no-clear 'obj-type)` only reserves the memory and does not call the constructor. The memory is not zeroed. This is faster than calling the constructor. It can't be used for basics, because nothing would set up the `type` field.

```opengoal
(let ((temp (new 'stack-no-clear 'vector)))
  (vector-! temp a b)
  (vector-length temp))
```

`structure`s and `basic`s on the stack are 16-byte aligned. Arrays of value types like `uint8` only have the alignment of their elements, but at least 8 bytes.

The memory is reserved once for the whole function, and it is only valid until the function returns. So don't use `(new 'stack ...)` in a loop expecting to get a new object every time, and never return a stack object or store it somewhere that outlives the function. Also keep in mind that when a process suspends, the part of the stack it is using has to be backed up. If you have too many objects on the stack at that point, the game will crash. You can increase the backup stack size by calling `stack-size-set!` during process init.

Types with a dynamic size, like `string`, cannot be allocated on the stack directly. You can work around this by reserving enough stack memory for a fixed maximum size and calling the `new` method with the address of that memory as the destination heap.

```opengoal
(defmacro new-stack-string (len &key (copy-str (the string #f)))
  "Allocate a string object on the stack. copy-str must not be longer than len."
  `((method-of-type string new)
    ;; 9 = type tag (4 bytes) + length (4 bytes) + null terminator (1 byte), aligned to 16 bytes
    (the symbol (new 'stack-no-clear 'array 'uint128 ,(/ (+ len 9 15) 16)))
    string
    ,len
    ,copy-str
    )
  )
```

#### Stack Singletons

`(new 'stack-singleton-no-clear 'obj-type)` is like `stack-no-clear`, but every use for the same type within a function gives you the same memory. A type defined with the `:always-stack-singleton` option does the same with just `'stack-no-clear`. This is used for `event-message-block`, so that a function sending lots of events doesn't need a separate block of stack memory for each `send-event`.

### Defining a `new` Method

See the `new` section of the method system. In short, a `new` method gets the allocation and the type to make as the first two arguments, and should use the `object-new` macro to get the memory.

## Array Spacing

In general, all GOAL objects are 16-byte aligned and the boxing system requires this. All heap memory allocations are 16-byte aligned too, so this is usually not an issue.

## Truth

Everything is true except for `#f`. This means `0` is true, and `'()` is true.
The value of `#f` can be used like C++ `nullptr` for any reference type or pointer. The compiler allows you to `set!` any reference or pointer to `#f` without a cast. It doesn't work for numbers without a cast.

The type of a comparison or of `#t`/`#f` is `symbol`. There is no separate boolean type.

Technical note: the hex number `0x147d24` is considered false in Jak 1 NTSC due to where the symbol table happened to be allocated. However, checking numbers for true/false shouldn't be done, you should use `(zero? x)` instead.

## Empty Pair

The empty list `'()` is a special object. It is not `#f`, and it is not a null pointer. It has type `pair`, but it is really a special symbol (named `_empty_`) in the symbol table, set up so that both the `car` and the `cdr` of the empty pair are the empty pair itself.

Use `(null? x)` to check if something is the empty pair. To check if something is a non-empty pair, use `(pair? x)`.

```opengoal
(let ((iter my-list))
  (while (not (null? iter))
    (print (car iter))
    (set! iter (cdr iter))))
```
