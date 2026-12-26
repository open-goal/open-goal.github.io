---
sidebar_position: 4
---

# Standard Library

This section describes the forms that are built in to the compiler, macros in `goal_src/goal-lib.gc` (loaded when the compiler starts), and a few important functions and macros from the kernel. The game engine code has many more functions that are not listed here.

## Runtime Functions

These are provided by the C Kernel or the GOAL kernel and are always available.

### `string->symbol`

```opengoal
(string->symbol str)
```

Get the symbol with the given name, creating it if it doesn't exist yet. This does a lookup in the symbol table at runtime.

### `symbol->string`

```opengoal
(symbol->string sym)
```

Get the name of a symbol as a GOAL string. This is the string stored in the symbol table. Do not modify it. In Jak 1 and Jak 2 this is a macro, in Jak 3 it is a function of the C Kernel.

### `format`

GOAL's `printf`.

```opengoal
(format destination format-string args...)
```

The following destinations are currently supported:

- `#t` - print to the listener. After the current game frame is over, this will be sent to the compiler and you can see it at the GOAL prompt.
- `0` - print to `stdout` in the runtime immediately. This won't be visible from within the compiler - you must look at the runtime to see it. This is useful for debugging if the runtime crashes before flushing the normal print buffer.
- `#f` - print to a new string allocated on the global heap. The string is returned. The memory is never freed.
- a GOAL `string` object - append to an existing string. Use `(format (clear my-string) ...)` to replace the contents instead. The kernel has a global `*temp-string*` that can be used as a temporary buffer for this, as well as a `string-format` macro, which formats into `*temp-string*` and returns it.
- a GOAL `file-stream` object - write to a file.

The global variable `*print-column*` can be used to automatically print at a certain indentation. The very first thing printed during a frame will not have the indentation applied.

The format string escape sequences all start with `~`, then have arguments (possibly none), then have a single character code. The arguments look like:

- `~A`, the `A` code with no arguments
- `~12A`, the `A` code with an integer argument of `12`
- `~'zA`, the `A` code with a character argument of `z`
- `` ~`hello`A``, the `A` code with a string argument of `"hello"`
- `~12,'bA`, the `A` code with two arguments, integer `12` and character `b`

Because `format` is implemented in C with a fixed number of argument registers, it can take at most 6 arguments after the destination and the format string. The compiler does not convert arguments, so things like `(format #t "~f" 1)` will print garbage.

The escape codes are:

#### `~%`

Replace with a newline character.

#### `~~`

Replace with a `~` character

#### `~G` or `~g`

Replace with a C-style string given in `args`. Note that this will not work on a GOAL string.

#### `~A` or `~a`

Print a boxed object given in `args`. Uses the `print` method. Can take optional arguments for length and padding character. If the `print` method gives something shorter than the length argument, it will be padded on the left with the padding character (default is space). If the `print` method gives something too long, it will be truncated on the right. The last character printed will be changed to `~` to indicate it was truncated here.

There is an option to left justify instead but I don't think there's a way to turn it on.

#### `~S` or `~s`

Very similar to `~A`, but a GOAL string will be printed without quotes around it.

#### `~C` or `~c`

Print a single character (GOAL `uint8` or `int8` type)

#### `~P` or `~p`

Print an object, similar to `~A`, but does not have optional arguments for length or padding. Instead, there is an optional argument to give a type name, then use that types `print` method. This is useful for printing non-boxed objects. For example, ``(format #t "~`vector`P~%" my-vector)``. If no type name is given, behaves like `~A`.

#### `~I` or `~i`

Like `~P`, but uses the inspect method instead.

#### `~Q` or `~q`

Likely was supposed to be for printing 128-bit integers stored in registers, but will always prints `0`. The `format` function is written in C using varargs, which doesn't support 128-bit register values. Use the `print128` macro to print a 128-bit value.

#### `~B` or `~b`

Print integer as binary. Optional arguments for pad-length and pad-character (default is 0). Won't truncate.

#### `~D` or `~d`

Print integer as decimal (signed). Optional arguments for pad-length and pad-character (default is space). Won't truncate.

#### `~X` or `~x`

Print integer as hex. Optional arguments for pad-length and pad-character (default is 0). Won't truncate.

#### `~F`

Print floating point. Will print 4 digits after the decimal and pad with space to a width of 12 and does not accept any options.

#### `~f`

Print floating point. Takes optional arguments for pad-length (default don't pad), pad-character (default space), and precision (default 4).

#### `~R` or `~r`

Like `~f` but scales in-game rotation units to degrees. The float `65536.0` is 360 degrees.

#### `~M` or `~m`

Like `~f` but scales in-game distance units to meters. The float `4096.0` is 1 meter.

#### `~E` or `~e`

Like `~f` for argument, but takes an integer time-code as an input and scales time-code units to seconds. There are 300 ticks / second, which is the smallest number which has an integer number of ticks per NTSC and PAL frame. Something very weird happens when the input is negative?

#### `~T` or `~t`

Insert a tab character.

#### `~O` or `~o`

Only in Jak 2 and later. Takes an integer and inserts the font command `~<number>u` into the output, which is later interpreted by the code for drawing text.

#### Pass Through Codes

Some codes will be passed through automatically, along with any arguments. This will also pass through arguments of `+` or `-`. These options are later interpreted by the code for printing on-screen characters. For example, `~3L` changes the color of the text (see the font color tables), and `~Y` and `~Z` save and restore the current position.

The pass through codes are `H,J,K,L,N,V,W,Y,Z,h,j,k,l,n,v,w,y,z`.

Any other codes will result in an error message being printed.

### `print`, `printl` and `inspect`

```opengoal
(print obj)
(printl obj)
(inspect obj)
```

Call the `print` or `inspect` method of the object. `printl` prints a newline after the object. When you write `(print x)` or `(inspect x)`, the compiler always turns it into a method call using the compile-time type of `x`, so this works for objects that are not boxed too, as long as the compiler knows the type. All three return the object.

There are also real functions named `print`, `printl` and `inspect`, which you get if you use them as a value instead of calling them, like `(define my-printer print)`. These look at the object to figure out the type at runtime, so they only work on boxed objects.

### Type Checking

```opengoal
(basic-type? obj some-type)     ;; is obj a some-type, or a child of it? obj must be a basic.
(type? obj some-type)           ;; same, but for any boxed object. Jak 2 and later only.
(type-type? a-type parent-type) ;; is a-type the same as parent-type, or a child of it?
(as-type obj some-type)         ;; obj as a some-type if it is one, otherwise #f
(rtype-of obj)                  ;; the runtime type of a boxed object (basic, pair, or binteger)
(basic? obj) (pair? obj) (binteger? obj)
```

These all check types at runtime. Type checking is expensive, so use it sparsely. `as-type` is like a C++ `dynamic_cast`. All of these only work on boxed objects. There is no way to check the type of a plain `structure` at runtime.

## Block Forms

### `begin`

Execute forms in order.

```opengoal
(begin form...)
```

A `begin` form is just a list of other forms which are executed in order. A `begin` form evaluates to the value of the last form.

Example:

```opengoal
(begin
  (print "hello ")
  (print "world!")
  7
  )
```

will print `"hello ""world!"` and the value of the entire form is `7`.

The `begin` form is used a lot in macros, but not that much in code. It's generally used when you want to execute multiple things, but fit it into a single form.

### `block`

A `block` form is pretty similar to a `begin`, except the `block` has a name. You can then "return" from the block early with `return-from`.

```opengoal
(block block-name form...)
```

Example:

```opengoal
(block my-block
  (print "hello ")
  (return-from my-block 7)
  (print "world")
  "test"
  )
```

will print `"hello "` only and the value of the entire `block` form is `7`. The type of the `block` is the most specific type that describes all of the possible return values from any `return-from` or from reaching the end (even if its technically not possible to reach the end). In the case above, the possible return types are `int` and `string`, so the return type of the whole block is `object`, the lowest common ancestor type of `int` and `string`.

Block is almost never written by hand, but it is used by the loop macros to implement `break` and `continue`.

### `return-from`

Exit a `block` or function early.

```opengoal
(return-from block-name value)
```

Looks up the block and exits from it with the value. You can exit out nested blocks. If you are enclosed in multiple blocks with the same name, exits from the inner-most one with a matching name. Everything in a function is wrapped in a block named `#f`, so you can use `(return-from #f x)` to return early from a function with `x`. When using this form, it may change the return type of the function or block. The return type will be the lowest common ancestor type of all written return paths. If there is an unreachable return path, it will still be considered.

Example

```opengoal
(if (is-a-match? x)
  (return-from #f x)
  )
```

if `x` is a match, returns `x` from the function (not shown) immediately.

The `return-from` form is very rarely used to return from a block, but sometimes used to return from a function.

### `return`

Exit a function early.

```opengoal
(return value)
```

Has the same behavior as `(return-from #f value)`. The value is required. If the function doesn't return anything, the convention is `(return #f)`.

Note that functions that get inlined have their own `#f` block, so a `return` inside of an inline function returns from that function, not from the function it got inlined into. This is not the case for a `let`: a `return` inside the body of a `let` returns from the function containing the `let`.

### `label`

Create a named label for `goto` or `goto-when`.

```opengoal
(label label-name)
```

The label spaces are per-function and not nested. You can't jump from function to function. You can't jump in or out of functions which end up getting inlined. You can't jump in or out of an anonymous lambda function. You can jump in and out of `let`s.

See `goto` for an example.

Labels are used extremely rarely. Usually only in inline assembly and part of macros for `while` loops and similar.

### `goto`

Jump to a label.

```opengoal
(goto label-name)
```

The label must be in the current label space. You can jump forward or backward.

Example:

```opengoal
(if skip-code?
  (goto end)
  )

;; code here runs only if skip-code is false.

(label end)
```

The `goto` form used very rarely outside of macros and inline assembly. Try to avoid using `goto`.

### `top-level`

This form is reserved by the compiler. Internally all forms in a file are grouped under a `top-level` form, so you may see this in error messages. Do not name anything `top-level`.

## Control Flow Forms

### GOAL "Two Element" Conditions

These are `!=`, `eq?`, `neq?`, `=`, `>`, `<`, `>=`, `<=`. The default is to compare the two objects as unsigned 64-bit integers, unless a special case is hit. The special case is determined by the type of the **first** argument:

- Floating point: if second argument is a number, convert to floating point. Use floating point comparisons
- Binteger: convert first argument to integer. If second argument is a number, convert to integer. Use signed integer comparisons
- Integer: If second argument is a number, convert to integer. Use signed integer comparison
- Unsigned Integer: If second argument is a number, convert to integer. Use unsigned integer comparison

Note that comparing structures just checks if they refer to the same memory, not if the contents are the same. This is also true for strings: `(= "a" "a")` is false, because these are two different string objects. Use `string=` to compare the contents of strings.

Currently there is absolutely no type checking done on comparisons, which makes it quite easy to get things wrong. For example, `(< 1 my-float)` does an integer comparison, because the first argument is an integer.

When a two-element condition is used as a condition for an `if`, `cond`, `while`, `goto-when`, or any other branching condition, there is an optimization that avoids computing a GOAL boolean, then checking that GOAL boolean as a branch condition. Instead the comparison operation directly sets the x86-64 flags for a jump. Original GOAL has a similar optimization.

`=` and `eq?` do the same thing, same with `!=` and `neq?`.

There are a few macros for common comparisons:

```opengoal
(zero? x)    ;; (eq? x 0)
(nonzero? x) ;; (neq? x 0)
(null? x)    ;; (eq? x '())
```

Note that `(nonzero? x)` is often used to check if a field or global variable hasn't been set yet, as all memory is zeroed.

### `not`

```opengoal
(not value)
```

If value is `#f`, return `#t`. Otherwise return `#f`.

Using `not` on a "two element condition" will be optimized to modifying that condition.

### `and` and `or`

```opengoal
(and form...)
(or form...)
```

Short circuiting "and" and "or". The forms are evaluated in order.

- `and` stops at the first form which is `#f` and returns `#f`. If none are `#f`, it returns the value of the last form.
- `or` stops at the first form which is not `#f` and returns its value. If all are `#f`, it returns `#f`.

There must be at least one form. Because they return the value and not just `#t`, they are often used like this:

```opengoal
;; use the override, or the default if there is no override
(set! name (or (-> obj name-override) "default"))

;; only access the field if the object exists
(if (and obj (-> obj enabled)) (do-something obj))
```

The return type is the lowest common ancestor of the types of all forms, and `symbol` (because they can always return `#f`). So in the first example, the type is not `string` but something more general (`basic` in Jak 1, `object` in later games), and you may need a cast.

There is also `(xor a b)` which is `#t` if exactly one of the two is not `#f`. It always evaluates both.

### `when-goto`

```opengoal
(when-goto value-or-condition destination)
```

Examples:

```opengoal
(when-goto (> x y) some-label)
(when-goto (is-player-dead?) some-label)
```

Jump to `destination` if the condition is truthy (not `#f`). This ends up generating much better code than `(if condition (goto x))`.

Like normal `goto`, this isn't used much outside of macros.

### `cond`

A normal Lisp/Scheme `cond`.

```opengoal
(cond (test clause...)...)
```

Evaluates `test`s until one is truthy. Then evaluates all `clause`s in that case and returns the value of the last one. Optionally there can be a case with `else` as the test which runs if no other cases match. This must be the last case.

If there is no `else`, and no cases match, return `#f`.

The return type is the lowest common ancestor type of all cases. Note that for a `cond` without `else`, the possible return value of `#f` is **not** considered when determining the return type. So:

```opengoal
(print-type
  (cond (test1 "hi") (test2 "bye"))
  )
```

will print `[TYPE] string`, even though `cond` may return `#f`.

This behavior seems correct if the return value is a `basic`, but less clear if the return value is supposed to be a number.

Note that GOAL will load `#f` into a register for an else case even if the value of the `cond` is never used. Also, even if the value of the `cond` is never used, all cases will store their result into a common `cond` return-register. This is incredibly helpful for the decompiler!

### `if`

A normal Lisp/Scheme `if`.

```opengoal
(if test true-case [false-case])
```

The value of the entire statement is the value of the taken case. The false case can be left out. If the condition evaluates to false and the false case is left out, `#f` is returned. The return type follows the same logic as `cond`, as `if` is a macro using `cond`.

Each case is a single form. If you want to do more than one thing, use `begin`, `when`, or `cond`.

### `when`

A normal Lisp/Scheme `when`.

```opengoal
(when test forms...)
```

If `test` is truthy, evaluate all forms and return the value of the last one. If `test` isn't true, return `#f`.

### `unless`

A normal Lisp/Scheme `unless`.

```opengoal
(unless test forms...)
```

If `test` is false, evaluate all forms and return the value of the last one. If `test` isn't false, return `#f`.

### `aif` and `awhen`

```opengoal
(aif test true-case [false-case])
(awhen test forms...)
```

"Anaphoric" `if` and `when`, like in Common Lisp. They are used the same as `if` and `when`, but the value of the condition is available as a variable `it` inside:

```opengoal
(awhen (handle->process (-> self rider))
  (send-event it 'jump))
```

### `case`

A switch-case statement.

```opengoal
(case value [:comp comparison]
  ((option...) forms...)...
  [(else forms...)]
  )
```

`value` is evaluated once and then compared to the options of each case in order. If any of the options of a case is equal to the value, the forms of this case are evaluated and the value of the last one is returned. Unlike C, there is no "fall through". Each case puts the options in a list, even if there is only one. The options can be any expression. An `else` case is optional and must come last.

```opengoal
(case (-> msg message)
  (('touch 'attack)
   (do-touch)
   #t)
  (('notify)
   (do-notify))
  (else
   #f))
```

The comparison is done with `=` by default, which you can change with the `:comp` key. There is also `case-str`, which is the same thing using `string=` for comparing strings.

`case` is a macro that expands to a `let` and a `cond`, so everything about the return type of `cond` applies.

## Loop Forms

All loops are macros made from `label`, `goto`, `when-goto` and `block`.

### `while`

```opengoal
(while test [:label label-name] body...)
```

Evaluate the body as long as `test` is truthy. The test is checked before the body. The value of a `while` is `#f`.

### `until`

```opengoal
(until test [:label label-name] body...)
```

Evaluate the body until `test` is truthy. The body is run before the test is checked for the first time, so it always runs at least once (like a C `do { } while`).

### `loop`

```opengoal
(loop [:label label-name] body...)
```

Loop forever. You must use `return`, `return-from`, or `break` to get out, or be in a process that will be killed by something else. This is what the `code` of most states looks like:

```opengoal
(loop
  (do-something)
  (suspend))
```

### `dotimes`

```opengoal
(dotimes (var count [result]...) [:label label-name] body...)
```

Loop like C `for (int var = 0; var < count; var++)`. The `count` is evaluated again on every iteration. The optional `result` forms are evaluated after the loop is done.

```opengoal
(dotimes (i (-> arr length))
  (format #t "~D: ~A~%" i (-> arr i)))
```

### `countdown`

```opengoal
(countdown (var count) [:label label-name] body...)
```

Loop like C `for (int var = count; var-- > 0; )`. The body sees the values `count - 1` down to `0`. The `count` is only evaluated once.

### `doarray`

```opengoal
(doarray (var some-array) [:label label-name] body...)
```

Run the body for each element of a boxed array (or anything else with a `length` field that can be indexed).

### `dolist`

```opengoal
(dolist (var some-list) body...)
```

Iterate over a list. `var` is not set to the elements of the list, it is set to each _pair_ of the list. Use `(car var)` to get the element.

### `break` and `continue`

```opengoal
(continue [:from label-name])
(break [:from label-name])
```

`continue` skips the rest of the current iteration of the loop and `break` exits the loop. Without `:from`, they apply to the innermost loop. To get out of an outer loop, give the outer loop a name with `:label`, and use that name in `:from`:

```opengoal
(dotimes (i 10) :label outer
  (dotimes (j 10)
    (if (= j 5) (continue))
    (if (= (* i j) 42) (break :from outer))
    (format #t "~D ~D~%" i j)))
```

These are implemented with blocks. Every loop wraps itself in a block named `break` and the body in a block named `continue` (or `label-name-break` and `label-name-continue` for a labeled loop). So `(break)` is just `(return-from break #f)`.

:::warning
The kernel (`gkernel-h.gc`) defines another macro named `break`, which takes no arguments and crashes the game, replacing the loop version from `goal-lib.gc`. Use `(return-from break #f)` or `(break :from label-name)` with a labeled loop instead.
:::

## Definition Forms

### `set!`

Set a value!

```opengoal
(set! place value)
```

Sets `place` to `value`. The `place` can be once of:

- A lexical variable defined by `let`, or an argument of a function
- A global symbol
- A `car` or `cdr` of a pair
- A field of an object
- A dereferenced pointer
- An element in an array
- A bitfield within any of the above

The value is evaluated before the place. The type of the value must be compatible with the type of the place, with two relaxations: you can always set a place which is not a number to `#f`, and when setting something in memory there is no check that an integer fits.

The value of the `set!` form itself is the value that was set (except when setting a bitfield, where it is `none`).

There are a lot of macros which combine `set!` with another operation:

```opengoal
(+! place amount...)   ;; (set! place (+ place amount...)), also -! *! /!
(1+! place) (1-! place)
(logior! place bits)   ;; also logand! logxor! logclear!
(&+! place offset)     ;; (set! place (&+ place offset))
(max! place value)     ;; also min! fmax! fmin!
(minmax! place min max) (fminmax! place min max)
(not! place)           ;; (set! place (not place))
(true! place) (false! place)
(or! place value...)   ;; (set! place (or place value...))
(cons! place value)    ;; (set! place (cons value place))
(swap! a b)
```

Note that these are simple macros, so the `place` is evaluated twice. Don't use a `place` with side effects.

### `define`

Define a global symbol

```opengoal
(define symbol-name ["doc-string"] value [:no-typecheck #t|#f])
```

Kind of like `set!`, but works exclusively on global symbols. Also sets the type of the global symbol. If the global symbol already has a type (from a previous `define` or a `define-extern`), and the `define` tries to set it to something with an incompatible type, there will be an error. The `:no-typecheck #t` option skips this check.

The name can't be the same as a global constant.

### `define-extern`

Inform the compiler about the type of a global symbol.

```opengoal
(define-extern symbol-name type)
```

Useful to forward declare functions or to let the compiler know about things in the C Kernel. See `kernel-defs.gc` for where all the C Kernel stuff is declared. This generates no code. It is fine to `define-extern` the same thing several times, but changing the type to something incompatible is an error (or a warning, depending on a compiler setting).

There is also `(defun-extern name arg-types... return-type)`, which is a shorthand for `(define-extern name (function arg-types... return-type))`.

### `define-perm`

```opengoal
(define-perm symbol-name type value)
```

Define "permanent". This requires you to declare the type of the symbol and only sets the value if the symbol is currently unset (zero) or `#f`. This is used for global state that should not be reset when the file is loaded again from e.g. using `(ml)`.

### `let`

```opengoal
(let ((var-name value)...) body...)
```

Define local variables. The variables are automatically assigned a type, like C++ `auto`.

Example:

```opengoal
(let ((count-1 (+ a b))   ;; count_1 = a + b
      (count-2 (+ c d)))  ;; count_2 = c + d
  (if (> (+ count-1 count-2) 10)
    ;; print a message if count > 10.
    (format #t "count = ~D, ~D~%" count-1 count-2)
    )
  )
```

Note, if you define multiple variables in a `let`, you cannot refer to variables defined previously in the same `let`. In the example above, `count-2`'s value couldn't be defined in terms of `count-1` for example. See `let*`.

The value of the `let` is the value of the last form in the body.

Every variable needs an initial value. The type of the variable is the type of this value, and it can't be changed later. If you want a variable with a more general type than its initial value, use a cast: `(let ((thing (the basic #f))) ...)`.

### `let*`

```opengoal
(let* ((var-name value)...) body...)
```

Define local variables. If you define multiple in a single `let*`, you can refer to previous variables.

Example:

```opengoal
(let* ((count-1 (+ a b))
       (count-2 (+ count-1 d)))  ;; okay because we used let*
  (if (> count-2 10)
    ;; print a message if count > 10.
    (format #t "count = ~D, ~D~%" count-1 count-2)
    )
  )
```

### `protect`

```opengoal
(protect (place...) body...)
```

Back up the values of the places, run the body, and then restore the places. The value of the `protect` is the last value that is restored, not the value of the body.

:::warning
The restore is skipped if the body is left with `return`, `return-from`, or `goto`.
:::

## Functions

### `defun`

Define a new named global function!

```opengoal
(defun name arg-list ["doc-string"] body...)
arg-list = (arg...)
arg = (arg-name arg-type)|arg-name
```

Example:

```opengoal
(defun 1/ ((x float))
  "Compute 1.0 / x"
  (/ 1.0 x)
  )
```

Define a new function with the given name. Note that until the `defun` itself executes, the function **cannot be used!**. So don't call functions before the `defun`. This is unlike C, where you can forward declare a function and use it before the actual definition.

To write a function that calls another function that is defined later, you can tell the compiler about the other function with `define-extern`. This is fine as long as the actual call runs after the file containing the full definition has been loaded.

The return type of the function is the type of the last form in the body, combined with the types of any `return`s. If you want a function to return nothing, end it with `(none)`.

An argument without a type has type `object`. A function can have at most 8 arguments.

There is an optional docstring. The compiler remembers it, and it is used by the editor tools and the generated source documentation.

A few variations exist:

- `(defun-debug name arg-list body...)` defines a function that is put in the debug segment. If the game is not running in debug mode, the function is set to the function `nothing` instead.
- `(defun-recursive name return-type arg-list body...)` must be used for a function that calls itself, because the compiler can't figure out the return type of a function while it is still compiling it. There is a `defun-debug-recursive` as well.
- `(defbehavior name process-type arg-list body...)` defines a behavior. See below.

### `defbehavior`

```opengoal
(defbehavior name process-type arg-list ["doc-string"] body...)
```

Like `defun`, but defines a "behavior". This is a function where the variable `self` is bound to the value of the current process register (`r13` on x86-64), assumed to have type `process-type`. Nothing checks that `self` is actually of the given type.

The type of a behavior is a function type with a behavior tag, like `(function int none :behavior my-process)`.

### `defmethod`

Define a method!

```opengoal
(defmethod method-name ((this type-name) (arg-name arg-type)...) ["doc-string"] body...)
```

In many ways is similar to `defun`. See section on methods for more details.

You can only `defmethod` if one of these two is true:

- You are overriding a parent method
- You have declared this method in the type's `deftype`

Like `defun`, the method only exists after the `defmethod` executes. Before that the method may be undefined or the parent's method.

### `inline`

Make this function call inlined.

```opengoal
(inline function-name)
```

Example: inline call `my-function`

```opengoal
((inline my-function) my-arg)
```

Attempts to make the function call inline. If it is not possible, it will throw an error. You can't save the value of `(inline my-function)`, only use it immediately in a function call. You must provide a name of a global function as the function, not a function pointer.

The function must have been declared with `(declare (inline))` or `(declare (allow-inline))`, and the compiler must have seen its definition in this session.

Methods cannot be inlined.

### `lambda`

Create a GOAL Lambda.

```opengoal
(lambda [:name name] [:immediate #f|#t] [:segment main|debug] [:behavior process-type] arg-list body-form..)
arg-list = (arg...)
arg = (arg-name arg-type)|arg-name
```

The `:name` option is only used for debugging the compiler - it cannot be accessed or referenced outside of internal compiler debugging features. It should be ignored unless you are debugging the compiler.

The `:immediate` flag defaults to `#f`, but can be set to `#t` to force the compiler to not generate x86-64 code for the function. In this case, the lambda cannot be used as a function pointer/GOAL `function` object, and can only be used in the head of a list, where the body is compiled in place. This is used in the `let` macro and not really useful for general programming. If the flag is `#f` (default value), it will generate and store an x86-64 function, regardless of whether the function is ever called.

The `:segment` option defaults to `main`, unless the `lambda` is defined in a function in the `debug` segment, in which case it defaults to `debug`. It can be overridden by this flag. This picks the segment of the object file where the function will be stored.

The `:behavior` option makes the lambda a behavior for the given process type, see [`defbehavior`](#defbehavior).

The arguments default to type of `object` if no type is provided. In the case where a lambda is used immediately (a `let`) the compiler will propagate more specific types. This is why you don't have to give types when using `let`.

A GOAL lambda has three purposes:

1. Generate a function as a "real" x86-64 function.
2. Save the code so the function can later be inlined
3. Immediately use the lambda in the head of a list as part of a `let` or `let*` macro

**Example of 1:**

```opengoal
(sort my-list (lambda ((x int) (y int)) (< x y)))
```

We create a real x86-64 function to pass to the `sort` function. In this case you should specify types - the default of `object` is not suitable.

The other two cases are handled by `let` and `defun` macros, and shouldn't show up in other places, so they are left out.

:::warning
A GOAL lambda is **not** a closure. It is just an anonymous function, and it **cannot** use the local variables of the function that it is written in. Everything it needs must be passed as an argument or be global.
:::

### `declare`

Set options for a function or method

```opengoal
(declare [(inline)] [(allow-inline)] [(asm-func return-typespec)] [(allow-saved-regs)] [(print-asm)])
```

If used, this should be the first thing inside of a `defun`/`defmethod`, after the docstring. Don't use it anywhere else.
Example:

```opengoal
(defun my-function ()
  (declare (inline))
  ...
  )
```

- `inline` means "inline whenever possible". The compiler saves the code of the function, and every call to the function by name is replaced with the body of the function. A normal copy of the function is still generated, so it can still be used as a function pointer. Inlining only works in files compiled after the function was defined, in the same compiler session.
- `allow-inline` saves the code of the function so it can be inlined with the `inline` form, but will not inline it by default.
- `print-asm` if codegen runs on this function (`:color #t`), disassemble the result and print it. This is intended for compiler debugging.
- `asm-func` will disable the prologue and epilogue from being generated. You need to include your own `ret` instruction or similar. The compiler will error if it needs to use the stack for a stack variable or a spilled register. The coloring system will not use callee saved registers and will error if you force it to use one. As a result, complicated GOAL expression may fail inside an `asm-func` function. The intent is to use it for context switching routines inside in the kernel, where you may not be able to use the stack, or may not want to return with `ret`. The return type of an `asm-func` must manually be specified as the compiler doesn't automatically put the result in the return register and cannot do type analysis to figure out the real return type.
- `allow-saved-regs` allows an `asm-func`'s coloring to use saved registers without an error. Stacks spills are still an error. The compiler will not automatically put things in a saved register, you must do this yourself. The move eliminator may still be used on your variables which use saved registers, so you should be careful if you really care about where saved variables are used.

A function can only have one `declare`.

### `declare-file`

```opengoal
(declare-file (debug))
```

Set options for the entire file. This must be at the top of the file. The only option is `debug`, which puts everything in the file in the debug segment.

### `local-vars`

Declare variables local to a function, without an initial value. This is used by the decompiler when it can't figure out how to express something with `let`.

```opengoal
(local-vars (name type-spec)...)
```

The name can be any valid symbol. The scope of the variable is _always_ the function scope. Other scopes inside a function will always hide variables declared with `local-vars`. The type can be any GOAL typespec. If you use `float`, you get a floating point register, for a 128-bit integer type you get a 128-bit register, otherwise you get a normal GPR.

It's recommended to avoid using this form.

## Macro Forms

### `defmacro`

Define a new GOAL macro.

```opengoal
(defmacro name arg-list ["doc-string"] body...)
```

A macro is a function that runs in the compiler. When the compiler sees `(name ...)`, it calls the macro with the _unevaluated_ arguments as data (lists, symbols, numbers...), and then compiles whatever the macro returns instead. The body of a macro is GOOS code. See the GOOS section for all the details, including `&rest` and `&key` arguments.

Macros are almost always written with quasiquote (`` ` ``), which is like `quote` but allows you to insert the value of a GOOS expression with `,` (unquote) or splice in a list with `,@` (unquote-splicing).

```opengoal
(defmacro when (condition &rest body)
  `(if ,condition
       (begin ,@body)
       )
  )

;; (when (> x 2) (print x) (print y)) turns into
;; (if (> x 2) (begin (print x) (print y)))
```

If a macro needs a temporary variable, the name of that variable might be the same as a variable in the code the macro is used with. To avoid this, use `with-gensyms`, which creates symbols with unique names.

```opengoal
(defmacro swap-fields! (obj a b)
  (with-gensyms (temp)
    `(let ((,temp (-> ,obj ,a)))
       (set! (-> ,obj ,a) (-> ,obj ,b))
       (set! (-> ,obj ,b) ,temp))))
```

Macros are global and live in their own namespace (you can have a macro and a function with the same name, the macro wins). Macros are not not included in the object file and don't exist at runtime.

To see what a macro expands to, use `macro-expand`.

```opengoal
gc> (macro-expand (when (> x 2) (print x)))
(cond ((> x 2) (begin (print x))))
```

### `seval`

```opengoal
(seval goos-form...)
```

Evaluate the forms as GOOS code in the compiler. This is used to define GOOS variables and functions that can then be used in macros. There are also two shortcuts: `(desfun name args body...)` defines a GOOS function, and `(defsmacro name args body...)` defines a GOOS macro (one that can be used in GOOS code, not GOAL code).

```opengoal
(seval (define *my-list-of-things* '()))
```

### `#cond`

This is like an `#ifdef`, but the language for the conditions is GOOS and it's like a `cond`.

```opengoal
(#cond (test clause...)...)
```

The `#cond` is executed at compile time. The cases which don't match aren't compiled. There are `#when` and `#unless` macros that work like you would expect, and `(#if test true-case false-case)`. There is no `else` in GOOS. Use `#t` as the test of the last case instead.

Example:

```opengoal
(#when PRINT_DEBUG_INFO
  (format #t "debug info~%")
  )
```

The test can only use things that exist in GOOS, such as constants defined with `defglobalconstant` and things defined with `seval`. Commonly used ones are `PC_PORT`, `GAME_VERSION`, and the GOOS macro `(user? name)`, which checks the name of the current REPL user profile.

### `quote` / `'`

The reader will expand `'thing` to `(quote thing)`

```opengoal
(quote thing)
```

`quote` supports:

- `'a-symbol` - will return the symbol `a-symbol`
- `'()` - will return the empty list.
- `'(a b (c 1 2) "str")` - will return a static list. See the section on static pairs.

### `defconstant` and `defglobalconstant`

Define a constant.

```opengoal
(defconstant name ["doc-string"] value)
(defglobalconstant name ["doc-string"] value)
```

A constant defined with `defconstant` is available in GOAL code. One defined with `defglobalconstant` is available in both GOOS and GOAL. You can use it in `#cond` expressions (GOOS) and in GOAL code. The constant inserts the `value` as an s-expression in the code. This means it's a "code" constant, and doesn't have a type. The value is not evaluated when the constant is defined, it is compiled again at each place where the constant is used.

There are a few restrictions:

- Constants may not work in places where the compiler is expecting a symbol which isn't actually compiled. So `(+ MY_CONSTANT 2)` is fine, but `(defun MY_CONSTANT () ...)` isn't. Don't use constants for type names, function names, or symbol names. It is fine to have a constant with a value of a symbol, but don't `(define MY_CONSTANT)` or `(set! MY_CONSTANT)` or `(new MY_CONSTANT)` or things like that.
- An integer constant can be used as the array size of a field in a `deftype`, as the size of a stack array, and in other places where the compiler needs an integer at compile time. The value must be a plain integer here (or a `size-of`, or a macro that gives an integer). The compiler will not do math like `(* 2 SOME_CONSTANT)` at compile time.
- Don't use constants with the `method-of-type` form.
- You can modify constants created with `defglobalconstant` in GOOS (effect won't be seen in GOAL) with `(set!)`
- A constant can't have the same name as a global variable.
- Redefining a constant with a different value prints a warning.

In general constants should have `UPPERCASE` names otherwise things get very confusing when there are name conflicts.

The recommendation is to use constants for things like numbers or expressions like `(* NUM_THINGS SIZE_OF_EACH_THING)`.

### `mlet`

Scoped constants in GOAL. Syntax is like a `let`. This feature has all the restrictions of `defconstant`.
Avoid using `mlet` because it's confusing and not useful.

```opengoal
(mlet ((constant-name constant-value)...)
  body...
  )
```

Example:

```opengoal
(mlet ((NUM-THINGS 12)
       (THING-NAME "test"))
  ; in here, NUM-THING and THING-NAME are constants
  )
```

## Math Forms

Math forms will look at the type of the first argument to determine the "mode". So if you have `(+ 1 1.2)`, it will convert the `1.2` to an integer, do the add, and return an integer. The type of the result is the type of the first argument.

### `+` {/* #add */}

Addition. Can take 1 or more arguments. `(+ 1)` will give you `1`, like you'd expect.

```opengoal
(+ form...)
```

Works on integers and floats. Integer add is 64-bit and wrapping.

### `-` {/* #subtract */}

Subtraction or negative. Can take 1 or more arguments.

```opengoal
(- form...)
```

`(- 1)` gives you `-1`, but `(- 1 3)` gives you `-2`, which may be slightly confusing at first. Works on integers and floats. Integer subtract is 64-bit and wrapping.

### `*` {/* #multiply */}

Multiplication. Can take 1 or more arguments.

```opengoal
(* form...)
```

`(* 7)` will become `7`, as you'd expect. Works on integers and floats.

Integer multiplication is a **32-bit** multiply, and the result is sign extended to 64 bits. This is what the PS2 did. If you really need a 64-bit multiply, there is `(imul64 a b)`. Multiplying by a constant power of two is turned into a shift (which is 64-bit).

### `/` {/* #divide */}

Division. Takes exactly two arguments

```opengoal
(/ dividend divisor)
```

Works on floats and integers.

Integer division is a **32-bit** divide (signed or unsigned, depending on the type of the first argument) and the result is sign extended to 64 bits. Dividing by a constant power of two is turned into a shift. Dividing an integer by zero crashes on x86-64, unlike PS2, so there are macros like `/-0-guard` and `mod-0-guard` (and `-signed-` versions) to avoid this.

Float division by zero doesn't crash. Like on the PS2, the result is the largest possible float with the appropriate sign. Dividing a float by a constant power of two is turned into a multiplication.

### `mod`

Modulo operation. Takes exactly two arguments.

```opengoal
(mod dividend divisor)
```

Works on integers only. Like division, this is a 32-bit operation and comes in a signed and unsigned version. The result has the sign of the dividend, like `%` in C.

### `shl`, `sar`, `shr`

```opengoal
(shl value shift-amount)
(sar value shift-amount)
(shr value shift-amount)
```

- `shl` shift left
- `sar` shift arithmetic right (copies the sign bit)
- `shr` shift logical right (fills with zeros)

64-bit operations. The shift amount can be a constant or a variable. A constant shift amount must be between 0 and 64.

There is also `(ash value shift-amount)` which shifts left if the amount is positive and (arithmetic) right if it is negative.

### `logand`

Bitwise And

```opengoal
(logand a b)
```

64-bit operation. Also works with `pointer`s.

### `logior`

Bitwise Inclusive Or (normal Or)

```opengoal
(logior a b...)
```

64-bit operation. Can take more than two arguments.

### `logxor`

Bitwise Exclusive Or (Xor)

```opengoal
(logxor a b)
```

64-bit operation.

### `lognot`

Bitwise Not

```opengoal
(lognot a)
```

64-bit operation.

### Bit Macros

```opengoal
(logtest? a b)   ;; are any of the bits of b set in a?
(logtesta? a b)  ;; are all of the bits of b set in a?
(logclear a b)   ;; a, with all the bits of b cleared
(bit-field type value base size [:signed #t|#f]) ;; extract size bits starting at bit base
(align16 value)  ;; round up to a multiple of 16. also align64 and (align-n value n)
```

### `min`, `max`, `abs`

```opengoal
(min a b)
(max a b)
(abs a)
```

These are normal functions for **integers**. Using them on floats will not do what you want. Because the result type of these functions is `int`, you may need a cast when using them with other integer types. `(minmax value min max)` clamps a value between two others.

### `fmin`, `fmax`, `fabs`

```opengoal
(fmin a b...)
(fmax a b...)
(fabs a)
```

Minimum, maximum and absolute value for floats. All arguments must be floats. `(fminmax value min max)` clamps a float.

### `sqrtf`

```opengoal
(sqrtf a)
```

Square root of a float. This takes the absolute value first, so `(sqrtf -4.0)` is `2.0`, matching PS2.

### Other Math Macros

```opengoal
(1+ x) (1- x)                 ;; x + 1, x - 1
(basically-zero? x)           ;; is the float x extremely close to zero?
(fequal-epsilon? a b epsilon) ;; are the floats a and b within epsilon of each other?
(sext32 x)                    ;; sign extend the lower 32 bits of x
```

The engine has many more math functions (`sin`, `cos`, `lerp`, vector and matrix math, ...) in `goal_src/<game>/engine/math`.

### Units

Distances, angles and times are stored in special units, and there are macros to convert from something readable. If the argument is a constant, these are evaluated at compile time.

```opengoal
(meters 2.5)  ;; float. 1 meter is 4096.0
(degrees 90)  ;; float. A full rotation is 65536.0
(seconds 0.5) ;; integer. 1 second is 300
```

## Type Forms

### `deftype`

Define a new type. See the type system section.

### `defenum`

Define a new enum. See the type system section.

### `declare-type`

Forward declare a type. See the type system section.

### `->` {/* #deref */}

Access a field, an array element or dereference a pointer.

```opengoal
(-> thing [field-name|index]...)
```

Each thing after the first is applied to the result of the previous one.

- If it is a structure or basic, and you give a field name, you get the field. If the field is a value or a reference, it is loaded from memory. If the field is an inline structure or an array, nothing is loaded and you get a reference to the structure or a pointer to the start of the array.
- If it is a bitfield type, and you give a field name, you get the bitfield. The right bits are extracted and sign extended if needed.
- If it is a `(pointer x)`, and you give an index, it is used as an array and you get element `index`. If `x` is a reference type, this loads a reference.
- If it is an `(inline-array x)`, and you give an index, you get a reference to the element `index`.
- If it is an `(array x)`, and you give an index, you get the element `index` of the boxed array. If you give `length`, `allocated-length`, `content-type`, `type`, or `data` you get that field of the `array` object itself.
- If you do `(-> thing)`, it must be a `(pointer x)` and it is dereferenced. `(-> thing)` is the same as `(-> thing 0)`.

The index can be a constant or any expression that gives an integer. The index can be negative.

There are no bounds or null checks.

If field `x` has type `(pointer y)`, then `(-> obj x)` gives you a `(pointer y)`, not a `y`. Use `(-> obj x 0)` to get `y`.

The result of `->` can be used with `set!` and `&`, unless it is an inline structure or an inline array element, which you can't replace because they are not stored as a reference.

There is also `(deref type address field...)`, which is a shortcut for casting an address to a `(pointer type)` and then using `->` on it.

### `&`

Get the address of something.

```opengoal
(& thing)
```

`thing` can be:

- Something in memory that was accessed with `->`, like a field or an array element. If the thing has type `x`, you get a `(pointer x)`.
- A local variable or function argument. This forces the variable to live on the stack instead of in a register. For a variable of type `int`, you get a `(pointer int64)`.

You can't take the address of constants, global variables, or temporary values.

### `&->`

```opengoal
(&-> thing [field-name|index]...)
```

Same as `(& (-> thing ...))`. This is how you get a pointer to a field or to an array element.

```opengoal
(&-> obj count)    ;; (pointer int32), if count is an int32
(&-> arr 3)        ;; pointer to element 3
```

For an inline structure field, you don't need this. `(-> obj position)` is already a reference to the structure inside.

### `&+` {/* #pointer-add */}

```opengoal
(&+ pointer offset...)
```

Add an offset in bytes to a `pointer`, `inline-array`, or structure. The result has the type of the first argument. This is different from C, where pointer math is done in units of the element size.

To get the difference between two pointers in bytes, use `(&- a b)`, which gives you an `int`.

### `car` and `cdr`

Get element from pair. `car` returns the first element, `cdr` returns the second element.

```opengoal
(car some-pair)
(cdr some-pair)
```

The type of the result of `car` is always `object`, as pairs can hold any `object`. The type of the result of `cdr` is `pair`, because this is almost always what you want when going through a list. The type-check for `car` and `cdr` is relaxed - it allows it to be applied to any `pair` or `object`. The reason for allowing `object` is so you can write `(car (car x))` instead of `(car (the pair (car x)))`. However, if the argument to `car` is not a `pair`, you will get garbage or a crash.

Both can be used with `set!`.

There are macros for common combinations: `caar`, `cadr`, `cddr`, `caddr`, and `cadddr`. For example, `(cadr x)` is `(car (cdr x))`, the second element of a list.

### `cons` and `list`

```opengoal
(cons a b)
(list item...)
```

`cons` allocates a new pair on the global heap. `list` is a macro that makes a list with multiple calls to `cons`. As there is no way to free memory on the global heap, these should not be used in code that runs often. Use a static list (`'(a b c)`) if the contents are known at compile time. `(dcons a b)` allocates on the debug heap instead.

The kernel has the usual functions for working with lists, like `length`, `ref`, `last`, `member`, `assoc`, `append!`, `delete!`, and `sort`.

### `new`

```opengoal
(new allocation type-name [args])
```

See section on creating new GOAL objects.

### `object-new`

```opengoal
(object-new allocation type-to-make [size])
```

This macro should only be used inside of a `new` method. It allocates the memory for the object (and sets up the type field for a basic) by calling the `new` method of `object`, and returns it with the type that the method is being defined for. If the `size` is left out, the size is read from the type at runtime, so it is correct even when the method is used to create a child type. For dynamically sized objects, you must compute and pass the size yourself.

The `allocation` can be a symbol like `'global` or an address, in which case the memory at this address is zeroed and used. This is how `(new 'stack ...)` works.

### `method-of-object`

Get a method of an object.

```opengoal
(method-of-object object method-name)
```

This form takes an object and gets the method from it. If the object has runtime type information, will consult the method table at runtime to get a possibly more specific method than what is available at compile time. This uses the same lookup logic as method calling - see the section on method calls for more information.

### `method-of-type`

Get a method of a type.

```opengoal
(method-of-type type method-name)
```

If `type` is the name of a type, this returns the method of this type as a GOAL `function` with the right type. For example:

```opengoal
(method-of-type string inspect)
```

will return the `inspect` method of `string`. This is how you call a specific version of a method, skipping the virtual lookup:

```opengoal
((method-of-type process-drawable deactivate) this)
```

The `type` can also be any expression which gives you a `type` object. In this case the compiler only knows about the methods of `object`.

Sometimes, the method table stores things other than function pointers. The most common alternative is `state` objects for virtual states or processes storing an `entity-info` at method ID 13 if the type has an entry in `*entity-info*`.

There is also `(method-id-of-type type-name method-name)`, which gives you the index of the method in the method table as an integer constant.

### `print-type`

Print the type of some GOAL expression at compile time.

```opengoal
(print-type form)
```

This is mainly used to debug the compiler or figure out why some code is failing a type check. The thing inside is compiled fully and used as the result of `print-type`. Example:

```opengoal
(print-type "apples")        ;; [TYPE] string
(print-type (+ 12 1.2))      ;; [TYPE] int
(print-type (the float 12))  ;; [TYPE] float
```

### `the`

Convert between types, doing the expected thing for number conversions.

```opengoal
(the type thing)
```

If the `type` and the `thing` are both numbers, it will automatically convert between the different numeric types as needed. In all other cases, it does a dangerous `reinterpret_cast`. cppreference.com explains this idea clearly with "Converts between types by reinterpreting the underlying bit pattern."

If the `thing` is a number:

- If `type` is `binteger`, convert the number to a `binteger`
- If `type` is `int` or `uint` (or some other integer type, including enums and bitfields), convert the number to an integer.
- If `type` is `float`, convert the number to a `float`

In all other cases, directly use the 64-bit value in the register as the value of the desired `type`.

Example of number conversions:

```opengoal
(the binteger 12) ;; boxed integer for 12
(the float 1)     ;; floating point 1.0
(the int 1.234)   ;; signed integer 1
```

Converting a float to an integer truncates (rounds towards zero).

Examples of common casts:

```opengoal
(the uint 1)             ;; unsigned integer, doesn't do any modification if input is already an int.
(the (pointer uint8) x)  ;; like C (uint8_t*)x
(the string (car x))     ;; if you know (car x) is a string, do this.
```

Examples of dangerous things you can do but probably shouldn't:

```opengoal
(the string 1.234) ;; take the binary representation of 1.234 and treat it as a GOAL memory address to string data.
(the float 'bean)  ;; take the GOAL memory address of the "bean" symbol and treat it as the binary representation of a float.
```

There are some weird edge cases with `the` that are worth mentioning, if you try to set the value of something you've used `the` on.

```opengoal
(set! (-> (the (pointer uint8) x)) 1)      ;; OK, not casting the actual value
(set! (the int (-> obj x)) 1)              ;; NOT OK. Int is a value type
;; Will actually work if x is already an int/uint, and with non-numeric values types like pointer. Avoid just to be safe.
(set! (the string (-> obj x)) "test")      ;; OK, string is a basic, which is a reference type.
```

This becomes more clear if we look at the C equivalent:

```cpp
*(uint8_t*)(a->x) = 1; // makes sense

(int)(a->x) = 1; // doesn't make sense

*(thing*)(a->x) = thing(); // makes sense
```

Note that a cast to a memory integer type does not truncate. `(the uint8 300)` is still `300`.

### `the-as`

Convert between types, always using `reinterpret_cast`.

```opengoal
(the-as type thing)
```

cppreference.com explains this idea clearly with "Converts between types by reinterpreting the underlying bit pattern."

For anything that isn't a number, `the` and `the-as` do the same thing. For numbers, use `the` to convert, and `the-as` if you want to set an exact bit pattern of a `float`, or want to examine the bits in a `float`.

Example:

```opengoal
(the-as int 1.234) ;; result happens to be 1067316150
```

None of the edge cases of `the` apply to `the-as`.

There is no checks done at all that a cast makes sense.

### `size-of`

Get the size of a type, in bytes.

```opengoal
(size-of <type-name>)
```

Get the size of a type, by name. The type must be a plain name, like `pointer` or `dma-bucket`. Compound types are not supported. It works on value and structure types and returns the size in memory. For dynamic types, it returns the size as if the dynamic part has 0 size. For weird types like `none` it throws an error.

This value can be used in most places where the compiler is expecting a constant integer as well, such as the size of a stack array, which must be known at compile time.

Example:

```opengoal
(size-of dma-bucket)
```

Returns the size of the `dma-bucket` type which is 16 bytes.

For a `basic`, the size includes the 4 bytes of the type field.

There is also `(psize-of <type-name>)`, which gives the size rounded up to the next multiple of 16 bytes. This is how much memory an object of this type takes on a heap.

### `offset-of`

```opengoal
(offset-of <type-name> <field-name>)
```

Get the offset of a field in a structure or basic as an integer constant. Accounts for the basic type tag offset.

### Enum Macros

As enums don't exist at runtime, there are a few macros that generate code to work with them. These generate code for every entry of the enum, so they can get large.

```opengoal
(enum->string enum-name value)                  ;; the name of an enum value as a string, or "*unknown*"
(string->enum enum-name str default)            ;; the value with the given name, or default
(bit-enum->string enum-name value stream)       ;; print the name of each bit that is set to stream, for bitfield enums
(enum-length enum-name)                         ;; the number of entries, as a constant
(enum-max enum-name)                            ;; the highest value, as a constant
(doenum (name-var value-var enum-name) body...) ;; repeat the body for each entry
```

## Inline Assembly Forms

In general, assembly forms have a name that begins with a `.`. They all evaluate to `none` and copy the form of an x86-64 instruction. For example `(.sub dst src)`. A destination must be a settable register (ok if it's spilled). So you can't do something like `(.sub (-> obj field) x)`. Instead, do `(set! temp (-> obj field))`, `(.sub temp x)`, `(set! (-> obj field) temp)`. The sources can be any expression, or a register. This allows you to mix high-level code with assembly easily, like `(.mov rax (-> obj field))` or `(.push (+ 1 (-> obj field)))`.

By default, assembly forms work with the coloring system. This means that assembly and high level expression can be mixed together without clobbering each other. It also means use of callee-saved registers will cause them to be backed up/restored in the function prologue and epilogue. Use of weird registers like `r15`, `r14`, and `rsp` works as you would expect with the coloring system.

But you can also request to skip this with `:color #f` option, like `(.push my-reg-var :color #f)`. Be very careful with this. The `:color #f` option will only work with register variables from `rlet` which have a manually specified register. It will entirely bypass the coloring system and use this register. Use of this near high level GOAL variables is extremely dangerous and should be done very carefully or avoided, as the GOAL compiler will not know that you could be modifying its registers. In a form with `:color #f`, you cannot use higher level code or variables - all variables must be defined in `rlet`s. This is because higher level expressions and variables cannot be used without the coloring system.

### `rlet`

```opengoal
(rlet ((var-name [:reg reg-name] [:class reg-class] [:type typespec] [:reset-here #t|#f])...)
  body...
  )
```

Create register variables. You can optionally specify a register with the `:reg` option and a register name like `rax` or `xmm3`. The initial value of the register is not set. If you don't specify a register, a GPR will be chosen for you by the coloring system and it will behave like a `let`. If you don't specify a register, you can specify a register class (`gpr`, a normal 64-bit integer register; `fpr`, a 32-bit single precision float; `vf`, a 128-bit floating point vector register; or `i128`, a 128-bit integer register) and the compiler will pick a GPR or XMM for you. The `:type` option sets the GOAL type of the variable, the default is `object`.

If you pick a callee-saved register and use it within the coloring system, the compiler will back it up for you in the prologue and restore it in the epilogue.
If you pick a special register like `rsp`, it won't be backed up.

Inside the `rlet`, all uses of `var-name` will always be in the given register. If the variable goes dead (or is never live), the compiler may reuse the register as it wants. The compiler may also spill the variable onto the stack. Of course, if you are in an `asm-func`, the stack will never be used. Be extremely careful about using "normal" registers without the coloring system and with higher-level code as the compiler may use your "normal" register as a temporary. If you read the value of a register and use the coloring system, the variable will then be alive starting at the beginning of the function, and will make that register unavailable to the compiler and other `rlet`s that occur before. This is useful to preserve the value of a temporary register if needed, but can also be undesirable in other cases. If you add the `:reset-here #t` flag, it will make the variable dead until the start of the `rlet`. It "resets" the value of the register in the coloring system at the start of the `rlet`. The default value is false. It is recommended to keep the default value when accessing specific registers that are also normally used by the compiler. For special registers like `rsp`, `r15`, `r14`, and `r13`, if you plan to use them with the coloring system, it is recommended to set the `reset-here` flag.

Here is an example of using an `rlet` to access registers:

```opengoal
(defun get-goal-rsp-2 ()
  "Get the stack pointer as a GOAL pointer"
  (rlet ((rsp :reg rsp :type uint)
         (off :reg r15 :type uint))
        (the pointer (- rsp off))
        )
  )
```

### `.sub`

```opengoal
(.sub dest src [:color #t|#f])
```

x86-64 subtraction (64-bit). If coloring is on (the default), the `dest` must be a settable register (`rlet` var, `let` var, function argument, ...). It can't be a place like a symbol, field, stack variable, etc. If coloring is off, both `src` and `dest` must be registers defined and constrained in an enclosing `rlet`.

Example:

```opengoal
(defun get-goal-rsp ()
  (declare (asm-func uint))
  (rlet ((rsp :reg rsp :type uint)
         (off :reg r15 :type uint)
         (ret :reg rax :type uint)
         )

        ;; mov rax, rsp
        (set! ret rsp)
        ;; sub rax, r15
        (.sub ret off)
        ;; ret
        (.ret)
        )
  )
```

### `.add`

```opengoal
(.add dest src [:color #t|#f])
```

Addition (64-bit). Similar to subtraction.

### `.jr`

```opengoal
(.jr address-reg [:color #t|#f])
```

Jump-register. Jumps to the address given. The address is treated as a 64-bit pointer, not a GOAL pointer.

### `.load-sym`

```opengoal
(.load-sym dest symbol-name [:sext #t|#f] [:color #t|#f])
```

Load the value of a symbol into a register. By default, it will look at the type of the symbol to determine if it should be sign extended or not. You can override this with the `:sext` option if needed. The symbol must be known to the type system.

### `.push`

```opengoal
(.push src [:color #t|#f])
```

The x86-64 push instruction. Does a 64-bit GPR. The `src` can be any expression that can be put in a gpr if color is on. Otherwise it must be a register defined and constrained in an enclosing `rlet`.

### `.pop`

```opengoal
(.pop dst [:color #t|#f])
```

The x86-64 pop instruction. Does a 64-bit GPR. The `dst` can be any expression which evaluates to a settable register if color is on. Otherwise it must be a register defined and constrained in an enclosing `rlet`.

### `.ret`

```opengoal
(.ret [:color #t|#f])
```

The x86-64 ret instruction. The color option does nothing. This is not recognized as a control flow instruction by the coloring system. It does not touch the return register `rax`.

### `.mov`

```opengoal
(.mov dst src [:color #t|#f])
```

Move between two registers. The `dst` should be a register (either `rlet` or `let` variable), and the `src` can be a register or any expression. The following moves are supported:

- `gpr` to `gpr`
- `fpr` to `fpr` (only moves lower 32-bits of the xmms, uses `movss`)
- `vf` to `vf` (moves all 128-bits of the xmms, uses `vmovaps`)
- `gpr` to `fpr` (only moves 32-bits, uses `movd`)
- `fpr` to `gpr` (only moves 32-bits, upper 32-bits are zero, uses `movd`)

This code generation is identical to using a `(set! dst src)` form.

### `.nop.vf`

```opengoal
(.nop.vf)
```

Inserts a `FNOP` assembly instruction, which is fundamentally the same as a `NOP`. It is a 2-byte instruction.

### `.nop` or `(nop!)`

```opengoal
(.nop)
;; or
(nop!)
```

Inserts a single-byte `nop`.

### `.wait.vf`

```opengoal
(.wait.vf)
```

Inserts a `FWAIT` assembly instruction, x86 does not require as much synchronization as the PS2's VU registers did, but it has a purpose in rare cases. It is a 2-byte instruction.

### `.lvf`

```opengoal
(.lvf dst-reg src-loc [:color #t|#f] [:offset <int>])
```

Load a vector float register from `src-loc`. The `dst-reg` must be a vector float register. The `src-loc` can be a gpr containing a GOAL pointer or expression which gives a GOAL pointer. There is no type checking on the `src-loc` so be careful. The load uses `vmovaps`, so the source must be 16-byte aligned.

If the source is in the form `base-reg + constant-offset`, like from a `(&-> my-object my-inline-vector-field)`, the constant offset will be folded into the load instruction like `vmovaps xmm1, [r15 + rax + 12]`. An explicit offset can be provided via the `:offset` keyword, and will be used if applicable.

If the source is an immediate `(new 'static ...)` form that results in a statically allocated variable, it will use `RIP` relative addressing (32-bit immediate) form. This means that the code:

```opengoal
(.lvf vf1 (new 'static 'vector :x 1.2 :y 2.3 :z 3.4 :w 5.6))
```

will be just a single instruction to do a `vmovaps xmm1, [rip + XXX]`.

### `.svf`

```opengoal
(.svf dst-loc src-reg [:color #t|#f] [:offset <int>])
```

Store a vector float. Works similarly to the `lvf` form, but there is no optimized case for storing into a static because this isn't allowed in GOAL.

### `.mov.vf`

```opengoal
(.mov.vf dst src [:color #t|#f] [:mask #b<0-15>])
```

Move between two vector float registers. With a `:mask`, only the selected components are copied. There are also macros with the mask in the name, from `.mov.vf.x` to `.mov.vf.xyzw`.

### Three operand vector float operations

```opengoal
(.<op-name>[.<broadcast-element>].vf dst src0 src1 [:color #t|#f] [:mask #b<0-15>])
```

All the three operand forms work similarly. You can do something like `(.add.vf vf1 vf2 vf3)`. All operations use the similarly named `v<op-name>ps` instruction, xmm128 VEX encoding. We support the following `op-name`s:

- `xor`
- `add`
- `sub`
- `mul`
- `min`
- `max`

An optional `:mask` value can be provided as a binary number between 0-15 (inclusive). This determines _which_ of the resulting elements will be committed to the destination vector. For example, `:mask #b1011` means that the `w`, `y` and `x` results will be committed. Note that the components are defined left-to-right which may be a little counter-intuitive -- `w` is the left-most, `x` is the right-most. This aligns with the PS2's VU implementation.

Additionally, all of these operations support defining a single `broadcast-element`. This can be one of the 4 vector components `x|y|z|w`. Take the following for an example: `(.add.x.vf vf10 vf20 vf30)`, translates into:

```cpp
vf10[x] = vf20[x] + vf30[x]
vf10[y] = vf20[y] + vf30[x]
vf10[z] = vf20[z] + vf30[x]
vf10[w] = vf20[w] + vf30[x]
```

### Three operand vector float operations with the accumulator

```opengoal
(.<op-name>[.<broadcast-element>].vf dst src0 src1 acc [:color #t|#f] [:mask #b<0-15>])
```

There are a few functions that will perform multiple operations involving the accumulator. We support the following `op-name`s:

- `add.mul` - Calculate the product of `src0` and `src1` and add it to the value of `acc` => `acc + (src0 * src1)`
- `sub.mul` - Calculate the product of `src0` and `src1` and subtract it from the value of `acc` => `acc - (src0 * src1)`

An optional `:mask` value can be provided as a binary number between 0-15 (inclusive). This determines _which_ of the resulting elements will be committed to the destination vector. For example, `:mask #b1011` means that the `w`, `y` and `x` results will be committed. Note that the components are defined left-to-right which may be a little counter-intuitive -- `w` is the left-most, `x` is the right-most. This aligns with the PS2's VU implementation.

Additionally, all of these operations support defining a single `broadcast-element`. This can be one of the 4 vector components `x|y|z|w`.

### `.abs.vf`

```opengoal
(.abs.vf dst src [:color #t|#f] [:mask #b<0-15>])
```

Calculates the absolute value of the `src` vector, and stores in the `dst` vector.

### `.div.vf`, `.sqrt.vf` and `.isqrt.vf`

```opengoal
(.div.vf dst src1 src2 :ftf #b<0-3> :fsf #b<0-3> [:color #t|#f])
```

Calculates the quotient of _one_ of `src1`'s components specified by `fsf` _one_ of `src2`'s components specified by `ftf` and stores in every component of `dst`

```opengoal
(.sqrt.vf dst src :ftf #b<0-3> [:color #t|#f])
```

Calculates the square-root of _one_ of `src`'s components specified by `ftf` and stores in every component of `dst`

```opengoal
(.isqrt.vf dst src1 src2 :fsf #b<0-3> :ftf #b<0-3> [:color #t|#f])
```

Calculates the component of `src1` specified by `fsf` divided by the square-root of the component of `src2` specified by `ftf`, and stores it in every component of `dst`. Same as the VU `rsqrt`.

These instructions are interesting as they behave differently than the other math operations. In the original VU, results were stored in a seperate `Q` register, which was _NOT_ 128-bit. Instead it was a 32-bit register, meaning you have to pick which component from `src` you want to use. `:fsf` and `:ftf` are used to accomplish this, as usual, this is through bit flags -- `00` will select `x` and `11` will select `w`.

As `dst` is just yet another vector / xmm register in x86, things are kept simple and the quotient is copied to _all_ packed single-float positions. This allows:

- Selecting any of the resulting vector slots will be equal to the quotient.
- Since the low-floating-point (X) is defined, the xmm register should function as expected for normal math operations

### `.outer.product.vf`

```opengoal
(.outer.product.vf dst src1 src2 [:color #t|#f])
```

Calculates the outer-product of `src1` and `src2` and stores the result in `dst`. _ONLY_ the x,y,z components are considered, and `dst`'s `w` component will be untouched. The following example illustrates what the outer-product is:

Given 2 vectors `V1 = <1,2,3,4>` and `V2 = <5,6,7,8>` and assume `VDEST = <0, 0, 0, 999>`
The outer product is computed like so (only x,y,z components are operated on):

```
x = (V1y * V2z) - (V2y * V1z) => (2 * 7) - (6 * 3) => -4
y = (V1z * V2x) - (V2z * V1x) => (3 * 5) - (7 * 1) =>  8
z = (V1x * V2y) - (V2x * V1y) => (1 * 6) - (5 * 2) => -4
w = N/A, left alone                                => 999
```

> `VDEST = <-4, 8, -4, 999>`

This is equivalent to the following on the PS2:

```mips
vopmula.xyz acc src1 src2
vopmsub.xyz dst src2 src1
```

### `.blend.vf`

```opengoal
(.blend.vf dst src0 src1 mask [:color #t|#f])
```

Wrapper around `vblendps` (VEX xmm128 version) instruction. The `mask` must evaluate to a constant integer at compile time. The integer must be in the range of 0-15.

### `.itof.vf` and `.ftoi.vf`

```opengoal
(.itof.vf dst src [:mask mask-val] [:color #t|#f])
(.ftoi.vf dst src [:mask mask-val] [:color #t|#f])
```

Wrapper around `vcvtdq2ps` and `vcvtps2dq` to convert packed 32-bit signed integers to packed 32-bit floats and back. The `mask` and `color` arguments behave like other assembly operations.

### `.pw.sra`, `.pw.srl`, and `pw.sll`

```opengoal
(.pw.sra dst src shift-amount [:mask mask-val] [:color #t|#f])
(.pw.srl dst src shift-amount [:mask mask-val] [:color #t|#f])
(.pw.sll dst src shift-amount [:mask mask-val] [:color #t|#f])
```

Wrapper around `vpsrld`, `vpsrad`, and `vpslld`. Does shifts on each of the 4 32-bit integers in the register.

### 128-bit integer operations

```opengoal
(.pextlw dst src0 src1 [:color #t|#f])
(.pextuw dst src0 src1 [:color #t|#f])
(.pcpyud dst src0 src1 [:color #t|#f])
(.pcpyld dst src0 src1 [:color #t|#f])
(.pceqw dst src0 src1 [:color #t|#f])
(.ppach dest src0 src1)
```

Equivalents of the EE's MMI instructions with the same name. These can only be used on 128-bit variables. Most map to single x86 instructions:

- `pextlw` is `VPUNPCKLDQ` (sources swapped)
- `pextuw` is `VPUNPCKHDQ` (sources swapped)
- `pcpyld` is `VPUNPCKLQDQ` (sources swapped)
- `pcpyud` is `VPUNPCKHQDQ` (sources _not_ swapped)
- `pceqw` is `VPCMPEQD`

Some map to multiple instructions. These must use the coloring system.

- `ppach` is a sequence of 7 instructions (`VPSHUFLW`, `VPSHUFHW`, `VPSRLDQ`, `VPUNPCKLQDQ`).

