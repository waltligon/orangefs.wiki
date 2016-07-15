OrangeFS Posix-like Interfaces

OrangeFS comes with two user libraries: libpvfs2 and libofs. These are
installed in the orangefs install directory under lib. The first library
libpvfs2 is called the "System Interface" or "sysint" and it contains
the set of routines that are used to access the file system, regardless
of what interface is used. If the Linux VFS interface is used,
ultimately the routines in libpvfs2 are called. If the Posix-like
interfaces are used, these APIs are eventually called as well.
Programmers can call these system level calls directly, but they are
cumbersome and unfamiliar to most programmers. These APIs are designed
to have user level interfaces implemented on top of them. Typical sysint
calls are as follows:

``` 
    PVFS_sys_lookup()
    PVFS_sys_getattr()
    PVFS_sys_io()
```

At this time we do not have a complete documentation of this API, other
than the headers in the source code.

Also included in libpvfs2 are two other APIs that ARE suitable
programmers. These are the "Posix-pvfs" and "Posix" interfaces. The
Posix-pvfs interface works just like the Posix interface except every
function call has "pvfs\_" appended to it, and the Posix-pvfs interface
ONLY works for files in an OrangeFS file system. These calls are
familliar to most programmers as they are the same as the I/O system
calls used with most Unix-based file system with the same names,
arguments, and mostly the same semantics. Examples of the Posix-pvfs API
are:

``` 
    pvfs_open()
    pvfs_read()
    pvfs_write()
    pvfs_stat()
    pvfs_truncate()
    pvfs_mkdir()
```

And so on. A few of these calls are modified, and these are described
later in this document. All of the rest of the calls are the same as
those on a modern Linux system and the best documentation is probably
the online man pages or one of the many web site that document Linux
calls. A complete list of these calls is given later in this document.

The Posix API has exactly the same calls as the Posix-pvfs API and use
exactly the same names, arguments and semantics, except that these
functions operate on both OrangeFS and non-OrangeFS file systems. Since
these are exactly the same as the Linux system calls any program that is
written using these system calls can be linked to libpvfs2 in order to
enable the use of OrangeFS. Note that by linking directly to libpvfs2
the file system is accessed without going through the Linux kernel.
Programs can be linked statically or dynamically directly to libpvfs, or
libpvfs can be preloaded allowing a program that was not explicitly
linked for OrangeFS to utilize the same access pathway.

The second library included is libofs. This library contains several I/O
related APIs from the standard C library. These include the stdio API,
the FTS API, and glob. These are included because many programs do not
use the Linux system calls directly, but prefer user-level routines that
offer benefits such as buffering and other access methods. Examples of
calls in this library include:

``` 
    fopen()
    fread()
    fwrite()
    opendir()
    fts_open()
    fts_read()
```

And so forth. In most cases the code included in this library is in fact
exactly the same code as used in GNU C library. In the case of buffered
IO we have made our own implementation in order to optimize things for
OrangeFS, but the code has the same interface and semantics. These are
included in their own library because a program that links to these in
existing C library cannot then direct the underlying system calls
through the APIs in libpvfs2. Thus, we provide them in libofs so that
linking will happen properly. In most cases when a programer wants to
use the direct interface they should link libofs before libpvfs2.

Examples of how to link with the direct (posix-like) interfaces:

``` 
    gcc -o my_prog my_prog.c -L$(OFSDIR)/lib -lofs -lpvfs2
```

In this case the program is linked explicitly with libofs and libpvfs2.
If you are using shared libraries the path the these needs to be in
LD\_LIBRARY\_PATH.

Example of running a program NOT linked to the libraries

``` 
    export LD_PRELOAD=$(OFSDIR)/lib/libofs.so:$(OVFSDIR)/lib/libpvfs2.so

    some_program 
```

Rather than export the LD\_PRELOAD variable you can run the program on
the same line. In many cases the best thing to do is set the preload,
run a shell (such as bash) and then run programs under that shell. Be
aware that a few programs will not run well with these libraries. Most
notably gdb can only be run without the preload, but you can preload the
libraries before starting the debugged program with a "set exec-wrapper
env" inside of gdb. Currently vi gives an error on exit when using the
preload, but seems to work correctly.

One advantage to use the posix-like interfaces is the ability to access
special features of OrangeFS. Currently this is done through the "open"
call using hints. Hints are a generic method for passing information
into a function call. Multiple hints can be used, each of which has a
key string, and a value. Available keys include:

``` 
    PVFS_HINT_DISTRIBUTION_NAME
    PVFS_HINT_DFILE_COUNT_NAME
    PVFS_HINT_LAYOUT_NAME
    PVFS_HINT_SERVERLIST_NAME
    PVFS_HINT_CACHE_NAME
```

DFILE\_COUNT specifies how many servers a file's data is distributed to.
LAYOUT determines how those servers are selected. SERVERLIST allows a
specific list of servers to given, and CACHE indicates if caching on the
client is allowed. In the future additional hints will be implemented.

These are used as follows:

``` 
    int fd;
    PVFS_hint myhint = NULL;
    int layout = PVFS_SYS_LAYOUT_RANDOM;

    PVFS_hint_add(&myhint, PVFS_HINT_LAYOUT_NAME, sizeof(layout), &layout);

    fd = pvfs_open( PVFS_PATH "testfile", O_CREAT|O_RDWR|O_TRUNC|O_HINTS, 0644, myhint);
```

Each hint has its own expected value:

  - DISTRIBUTION expects a string. At this time we do not have
    distribution parameters available through a hint.
  - LAYOUT is specified with an integer, generally via a macro from the
    include files. See \[wiki:"Distributions"\] for more information on
    distributions and layouts.
  - DFILE\_COUNT expects an integer greater than 0 and no greater than
    the number of servers available.
  - SERVERLIST expects a string containing several integers separated by
    colons ":". The first integer indicates how many more integers
    follow and is equivalent to the DFILE\_COUNT. The remaining integers
    select one of the available servers and must be in the range 0 ..
    number-of-servers - 1. The exact ordering depends on the order
    servers are specified in the global config file. Finally,
  - CACHE expects an integer which is zero for false and non-zero for
    true.

All of these hints except CACHE are only used if a file is created.
OrangeFS files cannot change their distribution and layout once the file
is created. The CACHE flag can be used on any open. Also note that hints
can be used on pvfs\_open() and open(), but not fopen() calls. To use
buffered io with hints, create the file with open(), then use fdopen()
to add a stream, or close() the file and reopen it with fopen().
