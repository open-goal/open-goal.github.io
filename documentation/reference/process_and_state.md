---
sidebar_position: 8
---

# Process and State

This section is a short introduction to the GOAL kernel's process system, found in `goal_src/<game>/kernel`. The examples here are for Jak 1. The later games mostly work the same way, with minor differences.

## What is a `process`?

A `process` object stores the state of some in-game object and tells the GOAL kernel how to update this object on each frame.

For example, there is a process for Jak, a process for each orb, and a process for each enemy. There is also a process for the time-of-day system and the pause menu.

In most cases, `process` is used as a parent type for a specific game object. For example, `money` (orb) is a child of `process-drawable`, which is a child of `process`. A `process-drawable` is a process that can be drawn as part of the `drawable` system.

## What does a process store?

Each `process` stores a small amount (112 bytes in Jak 1) of metadata, fields from child classes, and a process heap. The process heap will automatically contain the "main thread" of the process, which contains space to back up the stack and registers when the thread suspends. You may also allocate objects on the process heap yourself with `(new 'process 'my-type ...)`, which should only be done while the process is being initialized.

## How is a process run?

The `process` class is a child of `process-tree`, which is a left-child right-sibling binary tree. On each frame, the kernel iterates through the `*active-pool*` and runs each process. Each run consists of three steps:

- Run the `trans-hook` of the process in a temporary stack.
- Resume the main thread of the process.
- After the main thread suspends, run the `post-hook`.

The GOAL kernel is single-threaded. There's no scheduling or multi-threading and no locks, so processes can mutate each other. All processes run one after the other. A process runs until it suspends itself, and nothing else can run in between. A process that never suspends will freeze the game if the main thread never returns.

Each process has a `mask` which the kernel compares with some global masks to decide if it should run. This is how the game pauses. When the game is paused, processes with the `pause` bit in their mask are skipped.

## How do I create a process?

The simplest way is to use the `process-spawn` macro, explained further down. The next section explains how it works behind the scenes.

Setting up a process requires three steps:

- Getting an actual process object
- "Activating" a process so it will be run by the kernel
- Setting up the code for the process to run

There are a few "dead pools" which contain process objects that are not in use. The `*4k-dead-pool*` contains processes that are 4kb each. There is also a dynamic pool called the `*nk-dead-pool*` that allows you to create dynamically sized processes. You must do all allocations during initialization with these processes because they automatically "shrink" their heap as small as possible. Also, `*nk-dead-pool*` processes will be relocated in memory as part of the process GC system, so you must make sure that all objects on the process heap support relocation, and you must use a `handle` to safely refer to the process, not just a normal `process` reference.

For example, to get a process:

```
gc> (define *test-proc* (get-process *nk-dead-pool* process 1024))
#<process process dead :state #f :stack -1904/1441188 :heap 0/1024 @ #x193454>
```

This shows that:

- The process name is `process` (just a temporary name, until we activate)
- The status is `dead`
- The process is not in a `state`.
- The stack is bogus because we don't have a main thread yet.
- We have used 0 out of 1024 bytes of our process heap.

Next, we need to activate it:

```
(activate *test-proc* *active-pool* 'hello *kernel-dram-stack*)
```

This means:

- We put it in the `*active-pool*`. We could specify another process in the `*active-pool*` if we wanted this to be a child process of an existing process.
- Our name is `'hello`, a symbol. In Jak 2 and later, process names are `string`s.
- When we run code, it will run on the `*kernel-dram-stack*`.

Now, if we `(print *test-proc*)` we will see:

```
#<process hello ready :state #f :stack 0/256 :heap 384/1024 @ #x193454>
```

Indicating that we are "ready" to be initialized, and that we now have a correctly set up main thread/stack.

If we run `inspect`, it will print out all objects on the process heap, including our main thread:

```
        ----
        [001934c4] cpu-thread
        	name: code
        	process: #<process hello ready :state #f :stack 0/256 :heap 384/1024 @ #x193454>
        	previous: #f
        	suspend-hook: #<compiled function @ #x1679c4>
        	resume-hook: #<compiled function @ #x167b24>
        	pc: #x0
        	sp: #x170b30
        	stack-top: #x170b30
        	stack-size: 256
        	rreg[7] @ #x1934e8
        	freg[8] @ #x193520
        	stack[0] @ #x193540
        ----
```

If we want a reference to this process, we must create a handle. For example:

```
gc> (process->handle *test-proc*)
#<handle :process #<process hello ready :state #f :stack 0/256 :heap 384/1024 @ #x192fe4> :pid 2>
```

this is now a safe reference to this process, even if it is relocated or deactivated.

## How do I make a process do something?

The `state` system is used to control a process. Each process can be in a `state`, which specifies what functions should run. To switch states in the current process, use `go`.

For example, we can create a simple test state like this:

```opengoal
(defstate test-state (process)
    :enter (behavior () (format #t "enter!~%"))
    :exit (behavior () (format #t "exit!~%"))
    :trans (behavior () (format #t "trans!~%"))
    :post (behavior () (format #t "post!~%"))
    :code (behavior ()
            (dotimes (i 3)
              (format #t "Code ~D~%" i)
              (suspend)
              )
            (process-deactivate)
            )
    )
```

`code` is the function that runs in the main thread. This code should `suspend` itself, and the kernel will resume it after the suspend on each frame. Once the process is done, it can call `process-deactivate`. This will cause it to exit the current state, immediately exit the `code`, and clean up the process, returning it to the dead pool. Alternatively, if the `code` function returns normally, the process is deactivated as well.

Each handler is a `behavior`, which is a `lambda` where `self` is the process, with the type given in the `defstate`. See the section on states below.

To switch the process to this state, you can use the `run-now-in-process` to switch to the test process and run the given code.

```opengoal
(run-now-in-process *test-proc* (lambda () (go test-state)))
```

And you will see:

```
enter!
trans!
Code 0
post!

trans!
Code 1
post!

trans!
Code 2
post!

trans!
exit!
```

Note 1: After deactivation, the handle is no longer valid as the process is dead and it will print like this:

```
#<handle :process #f :pid 2>
```

Note 2: There is also a `run-next-time-in-process` that sets up the process to run your initialization stub function as the `code` on the next time the kernel iterates through the process tree.

## Some notes on "the current process"

When the kernel runs a process, it sets `(-> *kernel-context* current-process)` and the `pp` register to that process. This process is called the "current kernel process".

This process may then "run code in another process". This can be done with `run-now-in-process`, by deactivating another process, or using `go` on another process. This changes `pp`, but not the kernel context. The process in `pp` is called the "current pp process".

The value of the `pp` register determines the current process.

## `deactivate`

To stop a process, you can call the `deactivate` method of that process. The `process-deactivate` macro does this for the current process.

This does the following:

- Set state to `dead-state`.
- Calls `entity-deactivate-handler`, if you have an entity
- Calls `exit` of states
- Cleans up any pending `protect-frame` (calling them with pp set for the process)
- Disconnects it from the `connection` system
- Deactivates all children process
- Returns itself to the pool
- If you deactivated the process that the kernel-dispatcher started running, immediately bail out of the thread
- If you deactivated during a `run-now-in-process`, immediately bail out of the initialization and return to caller of `run-now-in-process`.
- If the process is a child type of `process` and an override of the `deactivate` method is defined for this type, that also runs. This is used for any extra cleanup that may be needed, e.g. if there is a global variable that is set to that process, it is usually set to `#f` there to avoid keeping a stale reference.

## Defining a Process Type

In the game, all actors are a child type of `process` (usually of `process-drawable`):

```opengoal
(deftype my-door (process-drawable)
  ((open-speed float)
   (opener     handle))
  (:state-methods
   idle
   (opening float))
  (:states
   my-door-broken)
  )
```

There are two kinds of states:

- A normal state, declared in `:states`, is a global variable holding a `state` object. The name must be unique across the entire codebase, which is why these are usually prefixed with the type name.
- A virtual state, declared in `:state-methods`, is a `state` object stored in the method table of the type, similar to how normal methods store `function` objects in the method table. Each child type can have its own version of the state, and going to a virtual state will pick the version that belongs to the type of the process. The name only has to be unique within the type, so these usually have short names like `idle` or `die`.

Jak 1 heavily favors using normal states, whereas Jak 2 and later use virtual states almost everywhere.

If a state takes arguments (see below), the types of the arguments are written after the name of the state, like `(opening float)` above. Declaring states in the `deftype` is required for virtual states. For normal states it is optional, but it allows you to `go` to a state that is only fully defined later.

## `defstate`

```opengoal
(defstate state-name (process-type)
  [:virtual #t|#f|override]
  [:parent parent-state]
  [:event handler]
  [:enter handler]
  [:trans handler]
  [:exit handler]
  [:code handler]
  [:post handler]
  )
```

A state is a collection of up to 6 functions. All of them are optional.

- `enter` runs once when the process goes into this state.
- `trans` runs every frame before `code` is resumed. It is meant for checking if the process should "transition" to another state.
- `code` runs in the main thread of the process. It can use `suspend` to wait for the next frame. Local variables are backed up and kept across a `suspend`.
- `post` runs every frame after `code` suspends. This is usually where things like animation, collision and drawing are updated.
- `exit` runs once when leaving the state, including when the process is killed.
- `event` runs when another process sends an event to this process.

Jak 3 added a `parent` field to the `state` type, used to define a parent state to inherit handlers from. This leads to some confusing cases like virtual states that inherit from non-virtual states and virtual states inheriting from other virtual states of the same type:

```opengoal
;; non-virtual state inheriting from non-virtual state "target-swim"
(defstate target-swim-stance (target)
  :parent target-swim
  )

;; virtual state inheriting from the virtual state "launching-base-state" of type "gun-dark-3-nuke"
(defstate launch-0 (gun-dark-3-nuke)
  :virtual #t
  :parent (gun-dark-3-nuke launching-base-state)
  )

;; virtual state inheriting from the non-virtual state "gun-yellow-3-saucer-base-state"
(defstate falling-down (gun-yellow-3-saucer)
  :virtual #t
  :parent gun-yellow-3-saucer-base-state
  )
```

Each handler can be set to:

- `(behavior (args...) body...)`, an anonymous behavior. `self` is bound to the process and has type `process-type`.
- The name of a function (usually one made with `defbehavior`). This is used to share a handler between states.
- `#f` to explicitly have no handler. This is already done by default inside of the `defstate` macro.

You can use `defstatehandler` to define default handlers for all states of a certain process type:

```opengoal
(defstatehandler auto-save :post auto-save-post)
```

This will set the function `auto-save-post` to be the default `post` handler for any `auto-save` state. You can, of course, still override this per state if desired.

The `enter` and `code` handlers can take arguments. These are the arguments of the state, which must be given when going to the state. If both have arguments, they must have the same types. The other handlers take no arguments, except for `event`, which always has the same four arguments.

```opengoal
(defstate opening (my-door)
  :virtual #t
  :event (behavior ((proc process) (argc int) (message symbol) (block event-message-block))
    (case message
      (('close)
       (go-virtual idle))))
  :enter (behavior ((speed float))
    (set! (-> self open-speed) speed))
  :code (behavior ((speed float))
    (until (door-fully-open? self)
      (move-door! self (* speed (seconds-per-frame)))
      (suspend))
    (go my-door-broken))
  :post ja-post)
```

A virtual state must have `:virtual #t`. If a parent type has the same virtual state, handlers which are not given are inherited from the state of the parent. With `:virtual override`, nothing is inherited. Inside of a virtual state's handler, `call-parent-state-handler` can be used to call the corresponding parent state's handler.

The type of a state is `(state arg-types... process-type)`.

### `go`

The `go` macro is used to change the state of the current process.

```opengoal
(go state-name args...)
(go-virtual state-name [:proc process] args...)
(go-process some-process state-name args...)
```

`go` is for normal states and `go-virtual` is for virtual states. The compiler checks that the arguments match the arguments of the state. For `go-virtual`, the state is looked up in the type of `self` or of the process given with `:proc`.

You can also use `go-process` to make another process change state, but the preferred method is to send it an event and let it handle the state change on its own.

If you use `go` when in `run-now-in-process`, it will immediately return to the caller of `run-now-in-process`, and the actual state change will happen on the next execution of the main thread of that process.

If you use `go-process` on another process, the `go-process` will return immediately and the state transition will happen on the next run of that process.

If you use `go` in the main thread, it will immediately transition states, run exits, enter, trans, and begin running the new state `code`.

If you use `go` in `trans` it will set up the next run of the main thread, then abandon the current `trans`.
If you use `go` in `post`, it will set up the next run of the main thread to transition, but not abandon the current `post`.

### Suspending

```opengoal
(suspend)
```

Stop running the `code` for this frame. The kernel will continue right after the `suspend` on the next frame. This can only be used in the main thread (the `code` handler and any functions called by it).

When the thread is suspended, the part of the stack that is in use is copied to the process heap, and copied back when it is resumed. It is an error to suspend with more stack in use than the process has space for.

`(suspend-for duration body...)` suspends repeatedly until the given time has passed, running the body before each suspend. The duration is in ticks (300 ticks = 1 second), so use the `seconds` macro: `(suspend-for (seconds 0.5))`.

## Behaviors

A behavior is a function that is meant to be run by a specific process type. Inside, the variable `self` is bound to the current process, cast to the specific process type.

```opengoal
(defbehavior my-door-update-sound my-door ((volume float))
  (if (> (-> self open-speed) 0.0)
      (play-door-sound self volume)))
```

The kernel permanently stores the current process in register `r13` on x86-64, `self` is bound to the value of this register and cast to the given type. Nothing actually checks the current process type, so only call a behavior from other behaviors (or states, or methods) of the same type or a child of it.

In code which isn't a behavior, you can get the current process using the `with-pp` macro (or the `PP` constant), which gives you the variable `pp` with type `process`: `(with-pp (-> pp name))`.

## `process-spawn`

```opengoal
(process-spawn process-type init-args... [:init init-function] [:to parent] [:from dead-pool] [:name name] [:stack-size size])
```

It gets a process from a dead pool, activates it as a child of `parent` and runs the init function in the new process, right now, with the given arguments. It returns a `(pointer process-type)` (see handles below), or `#f` if there was no free process.

The default init function is the function named `<process-type>-init-by-other`, so normally you just define a behavior with this name. The init function should set up the fields of the process, and finish with a `go` to the first state:

```opengoal
(defbehavior my-door-init-by-other my-door ((position vector) (speed float))
  (set! (-> self root) (new 'process 'trsqv))
  (vector-copy! (-> self root trans) position)
  (set! (-> self opener) (the handle #f))
  (go-virtual opening speed))

;; in some other behavior: spawn a door as a child of the current process
(process-spawn my-door (-> self root trans) 2.0 :to self)
```

When a process is killed, all of its children are killed too. So `:to self` means that the new process will not outlive the one which made it. The default parent is `*default-pool*`.

There is also `process-spawn-function`, which spawns a process that runs a given function as its main thread, for simple things that don't need a state.

## Handles and Process Pointers

Processes can be killed at any time, and their memory will be reused for something else. Processes on the actor heap can also be moved around in memory by the kernel. So it is not safe to store a `process` reference anywhere for longer than the current frame. Instead, there are two other ways to refer to a process:

- A `(pointer process)`, or "ppointer", is a pointer to a location which contains the current address of the process. It stays valid when the process is moved, but not when it is killed. The `parent`, `brother`, and `child` fields of a process are ppointers. Use `(ppointer->process x)` or just `(-> x 0)` to get the process.
- A `handle` is a ppointer combined with the process ID (`pid`). Since every process gets a new unique PID, a handle can tell if the process it referred to is gone. This is the preferred way to remember a process. A `handle` is a 64-bit value type, so it can be stored in a field like any other value type.

:::danger
Global variables are 32-bit, so you cannot directly store a `handle` in a global variable, you must either store a ppointer, the process directly (and have a `relocate` method override to update the address when the process gets moved) or wrap the `handle` in a structure. Jak X has a `handle-wrapper` type for this purpose.
:::

```opengoal
(set! (-> self opener) (process->handle some-process)) ;; make a handle
(ppointer->handle (process-spawn my-door ...))         ;; handle from the result of process-spawn

(let ((proc (handle->process (-> self opener))))       ;; get the process back, or #f
  (if proc
      (do-something proc)))
```

`handle->process` gives you a `process`. You'll need a cast to get to the fields of a more specific type.

## Events

Processes can talk to each other by sending events. An event has a name (a symbol) and up to 6 parameters (7 in Jak 1).

```opengoal
(send-event target-process 'message-name param...)
```

This immediately runs the `event` handler of the current state of the target process, with `self` being the target, and returns the result of the handler function call. If the target is `#f` or has no event handler, the result is `#f`.

On the receiving side, the handler gets the process which sent the event, the number of parameters, the name of the event, and an `event-message-block` with the parameters. The parameters are stored as 64-bit integers and need a cast back to the appropriate type.

```opengoal
:event (behavior ((proc process) (argc int) (message symbol) (block event-message-block))
  (case message
    (('attack)
     (let ((damage (the-as float (-> block param 0))))
       (handle-attack! self damage)
       #t))
    (('who-opened-you?)
     (handle->process (-> self opener)))))
```

Sender and receiver must agree on the parameters, there are no checks. An event handler runs in the middle of whatever the sender was doing, so it should be quick and it can't `suspend`. It is allowed to `go`, which sets up the state change for the next time the process runs.

The event handler of a process is stored in the `event-hook` field, which is set from the state on every `go`. It can also be set by hand for processes without states.

## Allocating on the `process` heap and `relocate`

Each process has its own heap for storing objects. If a `process` child type has a field that is not a value type, the object it points to usually belongs on the process heap. The alternatives are:

- `:inline` fields, which are directly stored inside the process itself and need no allocating or patching.
- Handles, for references to other processes.
- Pointers to static or level data, which never move.

Processes and their heaps get relocated in memory continuously via heap compaction.

### When are processes relocated?

The actor heap `*nk-dead-pool*` is a compacting heap. Every frame, `level-group::actors-update` calls `compact` on it, and each compaction slides a process into the free gap below. More passes are done when actor memory is running low. Processes from fixed size pools (`*4k-dead-pool*`, `*8k-dead-pool*`, `*16k-dead-pool*`) never move. The debug menu has a `debug` setting under `Actor -> Actor Compaction`, which forces every process to relocate all the time.

When a process is moved, its `relocate` method is called with the offset it is about to be moved by so that it can patch up any pointers.

:::danger
There's many things to keep in mind when using `relocate`, make sure you follow these guidelines or you may end up having to track down tricky bugs/crashes!

- **Do not patch pointers outside of the process heap.** Pointers to static data, level data or the global heap should be left alone.
- **`relocate` runs just before the memory is copied.** The actual copy happens at the end of `process`'s `relocate`. The old pointers are still valid while the `relocate` runs, which is why for arrays, the elements should be patched before the array pointer if the elements are also allocated on the process heap.
- **Call the parent method last.** After it returns, the process has been copied and `this` is the old address.
- **Check for `#f` and nonzero.** Fields start out zeroed, so `nonzero?` checks for fields that were never set. If a field or array slot could be `#f`, you have to check with `(and (nonzero? x) x)`.
- **Only allocate `basic`s on the process heap.** `process`'s `relocate` iterates through every object on the heap by its type tag and calls `relocate` on it (`structure`s have no type tags). The default `relocate` does nothing. A custom type can define its own `relocate`.
- **Only allocate during init.** Once the process has entered a state, the heap is shrunk down, so a later allocation will fail.
- **Local variables are not patched.** If you store a process heap allocated object in a local variable, the pointer will become stale after a `suspend` if the process was relocated in that time.

:::

### Example

```opengoal
(deftype my-label (basic)
  ((text  string)
   (count int32)
   )
  )

;; called automatically for every "my-label" object on a process heap when that process moves
(defmethod relocate ((this my-label) (offset int))
  (if (and (nonzero? (-> this text)) (-> this text))
    (&+! (-> this text) offset)
    )
  this
  )

(deftype my-process (process)
  ((my-str string)
   (my-str-arr (array string))
   (my-int-arr (array uint32))
   (my-label my-label)
   (my-int int32)
   )
  (:state-methods
    idle
    )
  )

(defmethod relocate ((this my-process) (offset int))
  ;; fields are zeroed by default, so check that the field was allocated
  (if (nonzero? (-> this my-str))
    (&+! (-> this my-str) offset)
    )
  (when (nonzero? (-> this my-str-arr))
    ;; patch the array elements first while the array pointer is still valid
    (dotimes (i (length (-> this my-str-arr)))
      ;; may be #f or unset
      (if (and (nonzero? (-> this my-str-arr i)) (-> this my-str-arr i))
        (&+! (-> this my-str-arr i) offset)
        )
      )
    (&+! (-> this my-str-arr) offset)
    )
  ;; array of value types, only the array pointer needs patching
  (if (nonzero? (-> this my-int-arr))
    (&+! (-> this my-int-arr) offset)
    )
  ;; will be patched by the custom relocate method
  (if (nonzero? (-> this my-label))
    (&+! (-> this my-label) offset)
    )
  ;; must be last
  (call-parent-method this offset)
  )

(defbehavior my-process-init-by-other my-process ()
  (set! (-> self my-str) (new 'process 'string 64 (the string #f)))
  ;; this only allocates the array, not the objects it will contain
  (set! (-> self my-str-arr) (new 'process 'boxed-array string 10))
  (dotimes (i (length (-> self my-str-arr)))
    (set! (-> self my-str-arr i) (new 'process 'string 32 (the string #f)))
    )
  (set! (-> self my-int-arr) (new 'process 'boxed-array uint32 5))
  (set! (-> self my-label) (new 'process 'my-label))
  (set! (-> self my-label text) (new 'process 'string 32 (the string #f)))
  ;; value type, nothing to relocate
  (set! (-> self my-int) 45)
  (go-virtual idle)
  )
```

## Process stack and heap size

### `:stack-size`

The `:stack-size` key of `process-spawn` is passed to `get-process` and determines how much memory the process gets in total (including all the default `process` fields). The default is `#x4000` (16 KB). This memory includes:

- All fields of the type
- The main thread and the backup stack
- Everything allocated on the process heap with `(new 'process ...)`

```opengoal
(process-spawn my-process :to *default-pool* :stack-size #x8000)
```

Processes spawned from entities do not go through `process-spawn`. If a type spawned from an entity requires a different size from the default, it has an entry in `entity-table.gc`'s `*entity-info*`.

Once the process has entered a state, the unused part is automatically shrunk down and returned to the process pool. This means that you should do all process heap allocations in the init function.

### The stack save size

Processes do not have their own stack, they share one with the other processes. When a process calls `suspend`, the part of the stack it is using is copied into a backup area on its heap and copied back when resuming.

This area is 256 bytes by default. If the code uses more stack than that when suspending, the suspend cannot happen and the game calls `(break)` and crashes. You will see an error like this:

```
ERROR: suspend called without enough stack in proc:
#<my-process ...>
Stack: 312/256
```

What counts is the stack in use at the moment of the `suspend`. Objects allocated with `(new 'stack ...)`, locals in the function that suspends and everything else in the call stack count towards this. Code that never `suspend`s is not limited by this.

To get a larger save area, call `stack-size-set!` at the very start of the init function, before any process heap allocation:

```opengoal
(defbehavior my-process-init-by-other my-process ()
  ;; must come before any (new 'process ...)
  (stack-size-set! (-> self main-thread) 512)
  (set! (-> self my-str) (new 'process 'string 64 (the string #f)))
  (go-virtual idle)
  )
```

The backup area comes from the process heap, so a larger one may also need a larger heap. The stack size should be a multiple of 16.

### The execution stack

The `:stack` argument chooses which shared stack the process runs on. The default is `*scratch-memory-top*`, the scratchpad stack. On PS2, the scratchpad was the fastest memory to access, so most processes used it for better performance. Some processes use `*kernel-dram-stack*` instead.

```opengoal
(process-spawn my-process :to *default-pool* :stack *kernel-dram-stack*)
```
