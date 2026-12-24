---
sidebar_position: 0
description: Basic overview of the language's main features and abilities
---

# Language Basics

OpenGOAL is a compiled language. Source code is stored in `.gc` files. Each `.gc` file is compiled into a `.o` file. These `.o` files are then loaded by the game. When they are loaded, it has the effect of running every "top level" expression in the file. Usually these are function, type, and method declarations, but you can also use this for initialization code. For example, it is common to first define types, functions, and methods, then set up global instances.

There are effectively three different "languages":

1. **OpenGOAL** - the normal compiled language.
2. **OpenGOAL compiler commands** - simple commands to run the compiler, listener, and debugger. These run in the compiler only.
3. **GOOS** macro language. This is used in OpenGOAL macros and runs at compile-time. These macros generate OpenGOAL compiler commands or OpenGOAL source which is then processed. These run in the compiler only.

The OpenGOAL language uses a LISP syntax, but on the inside is closer to C or C++. There is no protection against use-after-free or other common pointer bugs.

Unlike a C/C++ compiler, the OpenGOAL compiler has a state. It remembers functions/methods/types/macros/constants/enums/etc defined in previous files.

## Sample

Here is a small snippet of OpenGOAL code.

```opengoal
;; define a new type with two fields and one method
(deftype counter (structure)
  ((count int32)
   (limit int32))
  (:methods
   (increment! (_type_ int) symbol)))

(defmethod increment! ((this counter) (amount int))
  "Add amount to the counter. Returns #t if the limit was reached."
  (+! (-> this count) amount)
  (>= (-> this count) (-> this limit)))

;; define a global function
(defun count-to-limit ((limit int))
  (let ((c (new 'stack 'counter))
        (steps 0))
    (set! (-> c limit) limit)
    (until (increment! c 3)
      (+! steps 1))
    (format #t "took ~D steps~%" steps)
    steps))
```

Some things to notice:

- Everything is an expression. The return value of a function is just the value of the last form in it. There is a `return` form if you want to early return from a function.
- Types of local variables and return types of functions are figured out by the compiler. Types of function arguments and fields must be written out.
- Symbols (like function or type names) can contain almost any character. By convention:
  - Words are separated with `-` (kebab case)
  - Functions that mutate any of their arguments end in `!`
  - Functions that return a GOAL boolean/symbol or fields/global variables of type symbol end in `?`
  - Global variables are surrounded by `*`
  - Constants use `UPPER_SNAKE_CASE`
- The `#t` and `#f` symbols are "true" and "false". Everything that is not `#f` is "truthy".

## Files

A `.gc` file is just a sequence of forms. The compiler wraps the entire file in a function, called the "top-level" function, which is run once when the object file is linked and loaded and is then thrown away. A form like `defun` compiles the function body into a separate function, and the code that sets the global symbol to this function goes in the top-level function.

Most `.gc` files start with a header like this:

```opengoal
;;-*-Lisp-*-
(in-package goal)
(bundles "ENGINE.CGO" "GAME.CGO")
(require "kernel/gkernel-h.gc")
```

- `in-package` was required by the original GOAL compiler, which was written in Common Lisp. It does nothing in OpenGOAL.
- `bundles` lists the CGO/DGO files that this file ends up in.
- `require` names a file that this one depends on.

`bundles` and `require` currently do nothing when the file is compiled. The project makefile, `goal_src/<game>/game.gp`, is what ends up deciding the actual build order and which CGO/DGO each object ends up in. See the [object file formats section](object_file_formats.md) for more information about CGO/DGO files.

Eventually, `bundles` and `require` will be used for building a proper dependency graph, which will cut down on a lot of boilerplate in the project makefile and speed up incremental compiles.

A file can also start with `(declare-file (debug))`. This puts all functions and static data of the file in the debug segment, meaning it only uses memory if the game is started in debug mode.

While there are no header files like in C (all files are translation units), it is still a convention to have files named `*-h.gc` that are similar in structure to C headers, containing type definitions as well as global variable and function declarations, while another file contains the actual implementations.

## Namespaces

GOAL has no namespaces, modules or private definitions. Every global function, variable, type, constant, enum and macro is visible everywhere, no matter which file it was defined in. A definition can be used by any code that is compiled after it.

This means that names have to be unique across the entire game.

Redefining existing functions, global variables or methods overwrites any previous definition. Whatever is compiled last is kept.

```opengoal
;; file-a.gc
(defun get-speed ((x int)) (* x 2))

;; file-b.gc
;; replaces the version from file-a everywhere
(defun get-speed ((x int)) (* x 3))
```

## Supported Games and Platforms

The compiler is started for a specific game. The game version changes a few details of the type system (see the section on `symbol`) and decides which library and project files are loaded. Code can be conditionally compiled per game with the GOOS variable `GAME_VERSION`, which can be `jak1`, `jak2`, `jak3` or `jakx`:

```opengoal
(#when (eq? GAME_VERSION 'jak2)
  (format #t "this only exists in Jak 2~%"))
```

The original GOAL compiler generated MIPS code for the PlayStation 2. OpenGOAL generates x86-64 code by default. There is also an ARM64 backend. There is a GOOS variable `INSTRUCTION_SET` that is either `x86` or `arm64`. Most of the documentation will reference x86-64 instructions and registers.

GOAL pointers are always 32 bits. All GOAL memory lives in a single block and a GOAL pointer is an offset from the start of that block. This keeps the memory layout of all types identical to the PS2 version.
