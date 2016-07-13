## Debugging tutorial

[PageOutline](PageOutline)

### GDB Tutorial

Gdb is a debugger for c and c++ programs. I lets you control the
execution of a program, see what line of source code is being executed
at any given time, and inspect data structures while the program is
running. There are several other debuggers or interfaces built on top of
gdb, but gdb is still one of the most popular and most flexible.

#### Starting gdb

In order to use gdb, the code in question must have been compiled with
the debugging option turned on. For the gcc compiler (see section
\\ref{sec:gcc}), this just means using the -g option:

    gcc -g test.c -o test

In order to start debugging, just launch gdb with with the name of the
program you wish to debug as the only argument:

    gdb test

If you start gdb by this mechanism, then gdb will present you with a
prompt at which you can enter commands to gdb. At this point, the
program you wish to debug has not been started and must be launched with
the `run` command outlined below.

Alternatively, you can attach to a process that is already running if
you know it's pid. In this case, the command line arguments to gdb are
the program name followed by the pid of the running program.

    > ./test &
    > ps | grep test
    23716 ttyp4    00:00:00 test
    > gdb test 23716

In this scenario, gdb will still present you with a prompt for entering
gdb commands. However, the program that you are debugging will be in the
middle of execution but will have stopped running. In order to make it
continue where it left off you must use the `continue` command outlined
below.

#### Common gdb commands

This is a short list of the most common commands that you may wish to
use with gdb. You can find out more specific information by using the
`help` command or by looking at
<http://sources.redhat.com/gdb/\#documentation>.

  - '''help''': Typing just help at the prompt will give you a list of
    command classes that you can find out more information about. You
    can also get documentation for a particular command if you know its
    name.
  - '''break''': Break is used for specifying where you would like to
    pause execution of a program. You can either specify a function name
    or a line number with break. The next time you `run` or `continue`
    your program, it will stop at this breakpoint and wait for another
    gdb command. Once it stops you can either step through execution one
    line at a time, look at variables, or continue again. This is useful
    for debugging a particular area of interest in your program without
    having to step through the entire program. You can also specify
    multiple break points if you would like the execution to stop at
    more than one location.
  - '''run''': This command begins execution of your program. If you
    have not specified any breakpoints, the program will run until it
    exits normally or an error occurs. If you do specify a breakpoint,
    it will also stop when it hits that breakpoint.
  - '''continue''': Continue causes execution to resume if you are
    currently at a breakpoint or have been stepping through execution
    one line at a time. Continue will let program execution progress
    until it hits either an error, normal exit, or critical error.
  - '''step''': Step lets you execute one line of source code at a time.
    It will tell you what line it is on, as well as what line of code is
    about to be executed. This allows you to examine the effects of
    particular statements in your code.
  - '''next''': Next is very similar to step, except that it treats
    subroutine calls as a single instruction rather than stepping into
    all subroutines. This is very helpful for skipping over functions
    that you do not wish to inspect the internals of (such as `printf`
    for example). It is helpful to be able to skip over complex
    functions that are either known to work or were not compiled with
    debugging symbols.
  - '''print''': The print command is the primary mechanism for
    inspecting data structures and variables. Print can be used to show
    the contents of a single variable by using the variable name as the
    argument. It will also attempt to print out a comma separated list
    of the elements of a structure if you try to print a structure.
    Print is aware of a c like syntax for specifying struct elements and
    pointers so that you can specify elements and variables using
    struct.element, struct-$\>$element and \*pointer notation.
    Parenthesis are often required in situations where they are not in c
    notation, however.
  - '''where''': This command shows your current location in the
    execution stack. It prints the line number of the current
    instruction, as well as the heirarchy of subroutine line numbers
    that were passed through to get to this point.
  - '''list''': List is used to list the source code surrounding a
    particular instruction. By default, you it lists the 10 lines
    surrounding the current instruction. You can also use it to list
    source code surrounding a particular line number or function
    definition.

### Electric Fence tutorial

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
occur with staticly allocated memory. It also does not indicate memory
leaks. Other tools should be used for debugging those types of problems.

#### Using Electric Fence

To use Electric Fence, you just need to link in the efence library
during the last stage of linking (or compilation, if you do not have a
separate link step):

    gcc -g -Wall -Wstrict-prototypes -lefence test.c

When you run your program, it should print a message to the screen
indicating that Electric Fence is in use. If your program segfaults, it
will not show you where it occurred, but you can then debug the program
with gdb to determine this information (section \\ref{sec:gdb}).

#### Electric Fence options

There are several helpful Electric Fence options that can be controlled
by way of environment variables. The following list summarizes the most
useful ones. They can be turned on in tcsh by typing "setenv VARIABLE
value" or in bash by typing "export VARIABLE=value", where VARIABLE is
the option you wish to control and value is the value that you wish to
set it to.

  - EF\_ALIGNMENT: This controls the allignment of dynamically allocated
    memory. By default, this alignment is equal to your machines's word
    size. This means that small overruns might go unnoticed because
    extra memory has been allocated for certain buffers. To make sure
    that this does not happen, set alignment to 1 . This ensures that
    even the small overruns will be caught.
  - EF\_PROTECT\_BELOW: When this option is set to 1, it tells Electric
    Fence to check for buffer underruns in addtion to buffer overruns.
  - EF\_PROTECT\_FREE: When this option is set to 1, Electric Fence will
    check to be sure that memory is not being accessed after it has been
    released with the `free()` system call.

Turning on all of these options is helpful in debugging dynamic memory
problems. Note that using Electric Fence (especially with the stricter
options) will cau se the memory utilization of your application to
increase dramatically.

#### Debugging Malloc

All code internal to OrangeFS includes pint-internal.h which in turn
includes pint-malloc.h. This file redefines all calls to malloc, free,
and related calls via macros to call the functions pint-malloc,
pint-free, and so on. These functions provide several features for
debugging the use of malloc:

  - A magic number to verify that any block freed was originally
    allocated via this code
  - Zeros memory (similar to calloc) that is allocated AND freed
  - Can generate a trace of allocation and freeing that can be analyzed
    to find various bugs or to tune allocation

These features can be compiled out of the code with various configure
options, but under normal conditions all of these features except trace
generation happen automatically and should not be apparent in correctly
written code. Errors generated by this code indicates the file system's
code has an error in memory allocation.. For example, a memory region
not allocated on the heap (a global or stack variable) is accidentally
freed, or a region is freed and then freed again, or freed and simply
used as if it was not freed. More complex problems can be analyzed by
turning on the tracing facility. This is accomplished by setting an
environment variable PVFS\_MALLOC\_DEBUG with a path to a file. At file
system initialization this file is opened and tracing data is written to
the file with every call to malloc, free, etc. This file is readable and
includes information on block addresses, alignment, file and line where
the call was made, etc. An analysis tool can parse the data and match up
allocations and frees, gather statistics,
etc.

\[<https://www.orangefs.org/trac/orangefs/wiki/OrangeFS%20Developers%20Guide#OrangeFSDevelopmentTeamDeveloperGuidelines>
Back to Developer Guidelines\]

\[.. Back to OrangeFS Main Page\]
