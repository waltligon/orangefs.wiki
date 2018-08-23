## Contents

1. [GDB Tutorial](#gdb-tutorial)
    1. [Starting GDB](#starting-gdb)
    2. [Common GDB Commands](#common-gdb-commands)
2. [Electric Fence Tutorial](#electric-fence-tutorial)
    1. [Using Electric Fence](#using-electric-fence)
    2. [Electric Fence Options](#electric-fence-options)
    3. [Debugging Malloc](#debugging-malloc)

## GDB Tutorial

GDB is a debugger for C and C++ programs. It lets you control the
execution of a program, see what line of source code is being executed
at any given time, and inspect data structures while the program is
running. There are several other debuggers or interfaces built on top of
it, but GDB is still one of the most popular and most flexible.

### Starting GDB

In order to use GDB, the code in question must have been compiled with
the debugging option turned on. For the GCC compiler (see section
\\ref{sec:gcc}), this just means using the `-g` option:

```no-highlight
gcc -g test.c -o test
```

In order to start debugging, just launch `gdb` with the name of the
program you wish to debug as the only argument:

```no-highlight
gdb test
```

If you start GDB by this mechanism, then it will present you with a
prompt at which you can enter commands to `gdb`. At this point, the
program you wish to debug has not been started and must be launched with
the `run` command outlined below.

Alternatively, you can attach to a process that is already running if
you know its PID. In this case, the command line arguments to `gdb` are
the program name followed by the PID of the running program.

```no-highlight
$ ./test &
$ ps | grep test
23716 ttyp4    00:00:00 test
$ gdb test 23716
```

In this scenario, GDB will still present you with a prompt for entering
commands; however, the program that you are debugging will be in the
middle of execution but will have stopped running. In order to make it
continue where it left off, you must use the `continue` command outlined
below.

### Common GDB commands

This is a short list of the most common commands that you may wish to
use with GDB. You can find out more specific information by using the
`help` command or by looking at
http://www.sourceware.org/gdb/#documentation.


* **help**: gives you a list of command classes that you can find
out more information about. You can also get documentation for a
particular command if you know its name.
* **break**: used for specifying where you would like to
pause execution of a program. You can either specify a function name
or a line number with `break`. The next time you `run` or `continue`
your program, it will stop at this breakpoint and wait for another
GDB command. Once it stops you can either step through execution one
line at a time, look at variables, or continue again. This is useful
for debugging a particular area of interest in your program without
having to step through the entire program. You can also specify
multiple breakpoints if you would like the execution to stop at
more than one location.
* **run**: begins execution of your program. If you
have not specified any breakpoints, the program will run until it
exits normally or an error occurs. If you do specify a breakpoint,
it will also stop when it hits that breakpoint.
* **continue**: causes execution to resume if you are
currently at a breakpoint or have been stepping through execution
one line at a time. `continue` will let program execution progress
until it hits either an error, normal exit, or critical error.
* **step**: lets you execute one line of source code at a time.
It will tell you what line it is on, as well as what line of code is
about to be executed. This allows you to examine the effects of
particular statements in your code.
* **next**: similar to `step`, except that it treats
subroutine calls as a single instruction rather than stepping into
all subroutines. This is very helpful for skipping over functions
that you do not wish to inspect the internals of (such as `printf`,
for example). It is helpful to be able to skip over complex
functions that are either known to work or were not compiled with
debugging symbols.
* **print**: primary mechanism for
inspecting data structures and variables. `print` can be used to show
the contents of a single variable by using the variable name as the
argument. It will also attempt to print out a comma-separated list
of the elements of a structure if you try to print a structure.
`print` is aware of a C-like syntax for specifying struct elements and
pointers so that you can specify elements and variables using
`struct.element`, `struct->element`, and `*pointer` notation.
Parenthesis are often required in situations where they are not in C
notation, however.
* **where**: shows your current location in the
execution stack. It prints the line number of the current
instruction, as well as the hierarchy of subroutine line numbers
that were passed through to get to this point.
* **list**: used to list the source code surrounding a
particular instruction. By default, it lists the 10 lines
surrounding the current instruction. You can also use it to list
source code surrounding a particular line number or function
definition.

## Electric Fence Tutorial

Electric Fence is a tool used for debugging buffer overruns and
underruns that can occur when manipulating dynamically allocated memory.
It is implemented as a static library that can be linked into your code
without modifying the source in any way. It basically works by replacing
the malloc system call with a modified malloc that surrounds any new
memory regions with protected areas. If a process attempts to write into
such a protected area, it will cause a segmentation violation. Without
Electric Fence, buffer overruns can occur without being immediately
obvious, which makes debugging difficult.

Take note that Electric Fence does not help at all with problems that
occur with statically allocated memory. It also does not indicate memory
leaks. Other tools should be used for debugging those types of problems.

### Using Electric Fence

To use Electric Fence, you just need to link in the efence library
during the last stage of linking (or compilation, if you do not have a
separate link step):

```no-highlight
gcc -g -Wall -Wstrict-prototypes -lefence test.c
```

When you run your program, it should print a message to the screen
indicating that Electric Fence is in use. If your program segfaults, it
will not show you where it occurred, but you can then debug the program
with gdb to determine this information (section \\ref{sec:gdb}).

### Electric Fence Options

There are several helpful Electric Fence options that can be controlled
by way of environment variables. The following list summarizes the most
useful ones. They can be turned on in tcsh by typing `setenv VARIABLE
value` or in bash by typing `export VARIABLE=value`, where `VARIABLE` is
the option you wish to control and `value` is the value that you wish to
set it to.

* `EF_ALIGNMENT`: This controls the alignment of dynamically allocated
memory. By default, this alignment is equal to your machine's word
size. This means that small overruns might go unnoticed because
extra memory has been allocated for certain buffers. To make sure
that this does not happen, set the alignment to 1. This ensures that
even the small overruns will be caught.
* `EF_PROTECT_BELOW`: When this option is set to 1, it tells Electric
Fence to check for buffer underruns in addition to buffer overruns.
* `EF_PROTECT_FREE`: When this option is set to 1, Electric Fence will
check to be sure that memory is not being accessed after it has been
released with the `free()` system call.

Turning on all of these options is helpful in debugging dynamic memory
problems. Note that using Electric Fence (especially with the stricter
options) will cause the memory utilization of your application to
increase dramatically.

### Debugging Malloc

All code internal to OrangeFS includes `pint-internal.h`, which in turn
includes `pint-malloc.h`. This file redefines all calls to `malloc`, `free`,
and related calls via macros to call the functions `pint-malloc`,
`pint-free`, and so on. These functions provide several features for
debugging the use of `malloc`:

* A magic number to verify that any block freed was originally
allocated via this code
* Zeros memory (similar to `calloc`) that is allocated AND freed
* Can generate a trace of allocation and freeing that can be analyzed
to find various bugs or to tune allocation

These features can be compiled out of the code with various configure
options, but under normal conditions, all of these features except trace
generation happen automatically and should not be apparent in correctly
written code. Errors generated by this code indicate the file system's
code has an error in memory allocation. For example, a memory region
not allocated on the heap (a global or stack variable) is accidentally
freed, or a region is freed and then freed again, or freed and simply
used as if it was not freed. More complex problems can be analyzed by
turning on the tracing facility. This is accomplished by setting an
environment variable `PVFS_MALLOC_DEBUG` with a path to a file. At file
system initialization this file is opened and tracing data is written to
the file with every call to `malloc`, `free`, etc. This file is readable and
includes information on block addresses, alignment, file and line where
the call was made, etc. An analysis tool can parse the data and match up
allocations and frees, gather statistics, etc.

[[Back to Developer Guidelines|Developer Guidelines]]

[[Back to OrangeFS Main Page|Home]]