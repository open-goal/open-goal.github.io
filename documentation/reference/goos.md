---
sidebar_position: 6
---

```opengoal

;; an individual entry to a subtitle2 text making up a "scene" (audio file, spool), comprised of a series of lines
(deftype subtitle2-scene (structure)
  (
   ;; the name of the spool-anim or audio file
   (name  string)
   ;; the amount of lines
   (length int32)
   ;; line data
   (lines (inline-array subtitle2-line))
   )
  :pack-me
  :size-assert #xc  ;; compact!

  (:methods
    (get-line-at-pos (_type_ float int) subtitle2-line)
    )
  )
```

# GOOS

GOOS is a macro language for GOAL. It is a separate language. Files written in GOAL end in `.gc` and files written in GOOS end in `.gs`. The standard library of GOOS is in `goal_src/goos-lib.gs`, which is loaded when the compiler starts.

There is a special namespace shared between GOOS and GOAL containing the names of the macros (written in GOOS) which can be used in GOAL code.

GOOS is an interpreter that lives inside the compiler. GOOS code can't access anything in the game's memory, and GOAL code can't access GOOS variables (other than through macros and `defglobalconstant`).

You will run into GOOS in three places:

- The body of every `defmacro` is GOOS code.
- The conditions of `#cond`, `#when` and `#unless` are GOOS code.
- The project makefiles (`goal_src/<game>/game.gp`), which tell the build system how to build the game, are written in GOOS.

To run GOOS code from GOAL code or from the REPL, wrap it in `(seval ...)`. To get an interactive GOOS prompt, run `(gs)` from the compiler's prompt. Use `(exit)` to get back to GOAL.

:::info
The REPL will display a `goos>` prompt for GOOS and `gc >` for GOAL.
:::

This document assumes some familiarity with the Scheme programming language. It's recommended to read a bit about Scheme first.

Note that most Scheme things will work in GOOS, with the following exceptions:

- Scheme supports fractions, GOOS does not (it has separate integer/floating point types)
- The short form for defining functions is `(desfun function-name (arguments) body...)`
- GOOS does not have tail call optimization and prefers looping to recursion (there is a `while` form)
- There is no `else` in `cond`, use `#t` instead

## Special Forms

Most forms in Scheme have a name, and list of arguments. Like:

```scheme
(my-operation first-argument second-argument ...)
```

Usually, each argument is evaluated, then passed to the operation, and the resulting value is returned. However, there are cases where not all arguments are evaluated. For example:

```scheme
(if (want-x?)
    (do-x)
    (do-y)
 )
```

In this case, only one of `(do-x)` and `(do-y)` are executed. This doesn't follow the pattern of "evaluate all arguments...", so it is a _SPECIAL FORM_. It's not possible for a function call to be a special form - GOOS will automatically evaluate all arguments. It is possible to build macros which act like special forms. There are some special forms built-in to the GOOS interpreter, which are documented in this section.

### `define`

This is used to define a value in the current lexical environment.
For example:

```scheme
(define x 10)
```

will define `x` as a variable equal to `10` in the inner-most lexical environment. (Note, I'm not sure this is actually how Scheme works)

There is an optional keyword argument to pick the environment for definition, but this is used rarely. The only named environments are:

- `*goal-env*`
- `*global-env*`

Example:

```scheme
(define :env *global-env* x 10)
```

will define `x` in the global (outer-most) environment, regardless of where the `define` is written.

There are a few macros for defining functions and macros:

```scheme
(desfun name (args...) body...)    ;; define a GOOS function
(defsmacro name (args...) body...) ;; define a GOOS macro, for use in GOOS code
(defgmacro name (args...) body...) ;; define a GOAL macro (in *goal-env*), for use in GOAL code
```

Inside of GOAL code, `(defmacro name (args...) body...)` is the same as a `defgmacro`. `desfun` and `defsmacro` work as well.

### `quote`

This form simply returns its argument without evaluating it. There's a reader shortcut for this:

```scheme
(quote x)

;; reader shortcut
'x ;; same as (quote x)
```

It's often used to get a symbol, but you can quote complex things like lists, pairs, and arrays.

```scheme
goos> (cdr '(1 . 2))
2
goos> (cdr '(1 2))
(2)
goos> '#(1 2 3)
#(1 2 3)
```

### `set!`

Set is used to search for a variable in the enclosing environments, then set it to a value.

```scheme
(set! x (+ 1 2))
```

will set the lexically closest `x` to 3. It's an error if there's no variable named `x` in an enclosing scope.

### `let` and `let*`

```scheme
(let ((name value)...) body...)
(let* ((name value)...) body...)
```

Define local variables. Like in Scheme, the values in a `let` can't refer to the other variables of the same `let`, and the values in a `let*` can refer to the earlier ones.

### `lambda`

See any Lisp/Scheme tutorial for a good explanation of `lambda`. Unlike a GOAL `lambda`, a GOOS `lambda` is a real closure and can capture local variables.

Note that GOOS has some extensions for arguments. You can have a "rest" argument at the end, like this:

```scheme
(lambda (a b &rest c) ...) ;; c is the rest arg
(lambda (&rest a) ...) ;; a is the rest
```

The rest argument will contain a list of all extra arguments passed to the function. If there are no extra arguments, the rest argument will be the empty list.

There are also keyword arguments, which contain a `&key` before the argument name.

```scheme
(lambda (a b &key c) ...) ;; c is a keyword argument, a and b are not.
(lambda (&key a &key b) ...) ;; a and b are keyword arguments
```

These keyword arguments _must_ be specified by name. So to call the two functions above:

```scheme
(f 1 2 :c 3) ;; a = 1, b = 2, c = 3
(f :a 1 :b 2) ;; a = 1, b = 2
```

Each keyword argument needs to be prefixed with `&key`.

Note that it is not required to put keyword arguments last, but it is a good idea to do it for clarity.

There are also keyword default arguments, which are like keyword arguments, but can be omitted from the call. In this case a default value is used instead.

```scheme
(lambda (&key (c 12)) ...)
(f :c 2) ;; c = 2
(f) ;; c = 12
```

All of this applies to macros too.

:::warning
Because a keyword argument is recognized by the `:` at the start of its name, you can't pass a symbol starting with `:` as a normal argument to a function or macro with a normal argument list.
:::

The order of argument evaluation is:

- All "normal" arguments, in the order they appear
- All keyword/keyword default arguments, in alphabetical order
  - It is not recommended to rely on this
- All rest arguments, in the order they appear

### `cond`

Normal Scheme `cond`. If no cases matches, returns `#f`.
`else` isn't implemented, use `#t` as the test for the last case instead. If a case has only a test and no body, the value of the test is returned.

There are also `if`, `when` and `unless` macros. Note that a GOOS `if` must always have both the true and the false case.

### `or`

Short circuiting `or`. If nothing is truthy, `#f`. Otherwise returns first truthy.

### `and`

Short circuiting `and`. If not all truthy, `#f`. Otherwise returns last truthy.

### `macro`

Kind of like `lambda`, but for a macro.

A lambda:

- Evaluate the arguments
- Evaluate the body

A macro:

- Don't evaluate the arguments
- Evaluate the body
- Evaluate that again

You can think about a `lambda` like a "normal" function, and a `macro` as a function that receives code as arguments (as opposed to values), and produces code as an output, which is then evaluated.

When a macro is used from GOAL code, the result is not evaluated by GOOS, it is compiled by the GOAL compiler.

### `quasiquote`

See any Lisp/Scheme tutorial. GOOS supports:

- `(quasiquote x)` or `` `x ``
- `(unquote x)` or `,x`
- `(unquote-splicing x)` or `,@x`

### `while`

Special while loop form for GOOS.

`(while condition body...)`

To add together `[0, 100)`:

```scheme
(define count 0)
(define sum 0)

(while (< count 100)
  (set! sum (+ sum count))
  (set! count (+ count 1))
  )

sum
```

## Not Special Built-In Forms

These are built in to the interpreter, but behave like normal functions. All arguments are evaluated.

- `begin` - evaluate all arguments, return the last one
- `eq?` - are two things equal? This compares the contents, so it works for symbols, numbers, strings, and also for lists.
- `+`, `-`, `*`, `/` - math. Like in GOAL, the type of the first argument (integer or float) decides the type of the result, and the other arguments are converted.
- `=`, `<`, `>`, `<=`, `>=` - compare numbers
- `ash` - arithmetic shift, positive is left
- `cons`, `car`, `cdr`, `set-car!`, `set-cdr!` - pairs
- `null?` - is this the empty list?
- `type?` - check the type of an object, like `(type? 'string x)`. The types are `empty-list`, `integer`, `float`, `char`, `symbol`, `string`, `pair`, `array`, `lambda`, `macro`, and `environment`.
- `gensym` - create a new symbol with a unique name
- `eval` - evaluate the argument (again)
- `print`, `inspect` - print an object
- `fmt` - format a string. `(fmt #t "x is {}\n" x)` prints, and `(fmt #f "x is {}" x)` returns a string. This uses `{}` for arguments like the C++ `fmt` library rather than GOAL's `format` codes.
- `error` - throw an error with the given message. In a macro, this becomes a compiler error.
- `string-ref`, `string-length`, `string-append`, `string-substr`, `string-split`, `string-starts-with?`, `string-ends-with?`, `int->string` - strings
- `symbol->string`, `string->symbol` - convert between symbols and strings. Useful for macros that make up new names.
- `make-string-hash-table`, `hash-table-set!`, `hash-table-try-ref` - hash tables with strings as keys. `hash-table-try-ref` returns a pair of "was it found" and the value.
- `read`, `read-file`, `read-data-file`, `load-file`, `try-load-file` - run the reader on a string or file, or load a file of GOOS code
- `get-environment-variable` - get an environment variable of the compiler process as a string
- `exit` - leave the GOOS REPL

When running inside of the compiler, there is also `(get-enum-vals enum-name)`, which returns a list of `(name . value)` pairs for a GOAL enum.

## The GOOS Library

`goos-lib.gs` defines many more functions and macros in GOOS. Some useful ones:

- Lists: `first`, `second`, `third`, `rest`, `list`, `length`, `reverse`, `member`, `assoc`, `nth`, `filter`, `append!`, and the usual `caar`, `cadr`, `cddr`...
- `(apply function list)` - call the function on each element of the list and return a list of the results. Note that this is what other languages call `map`, not what Scheme calls `apply`. `(apply-i function list)` also passes the index of the element as the second argument.
- Loops: `(dotimes (i count) body...)` and `(dolist (it list) body...)`. Like in GOAL, `dolist` gives you the pairs, not the elements.
- Numbers: `1+`, `1-`, `inc!`, `dec!`, `+!`, `-!`, `zero?`, `nonzero?`, `!=`
- Types: `string?`, `integer?`, `float?`, `number?`, `pair?`, `symbol?`
- `(with-gensyms (name...) body...)` - bind each name to a new unique symbol. See `defmacro` in the library section for an example.
- `(string->symbol-format "{}-{}" a b)` - make a symbol from a format string
- `(ferror "format string {}" x)` - throw an error with a formatted message
- `not`, `neq?`, `push!`, `pop!`
- `(user? name...)` - is the current user profile one of the given names?

There are also a few variables which are set up by the compiler, like `GAME_VERSION`, `INSTRUCTION_SET` and `*user*`.

## Namespace Details

The GOOS `define` form accepts an environment for definition. For example:

```scheme
(define :env *goal-env* x 10)
```

will define `x` in the `*goal-env*`. Any macros defined in the `*goal-env*` can be used as macros from within GOAL code.
Things that aren't macros in the `*goal-env*` cannot be accessed.
