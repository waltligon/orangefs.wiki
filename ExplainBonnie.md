OrangeFS uses Bonnie++ in its nightly tests to ensure software
correctness. In addition, Bonnie++ also provides some basic performance
statistics, which is used to determine if recent changes have degraded
OrangeFS' performance.

Background on Bonnie++

1\. Bonnie++:

  - \[<http://www.coker.com.au/russell> History\]
  - \[<http://www.coker.com.au/bonnie++> 32/64 bit Download (same code
    is used for both)\]

2\. Bonnie:

  - \[<http://tbray.org/ongoing/When/200x/2004/11/16/Bonnie64> History\]
  - \[<http://www.textuality.com/bonnie> 32-bit download\]
  - \[<http://code.google.com/p/bonnie-64/source/checkout> 64-bit
    download\]

Summary of Tests

The first six tests emulate filesystem activities that tend to be
bottlenecks in I/O-intensive applications. The last six tests involve
file create/stat/unlink operations to simulate operations that are
common bottlenecks on machines having tens of thousands of mail files in
one directory (/var/spool/mail). In each case, an attempt is made to
keep optimizers from noticing it's all bogus to ensure that these are
real transfers to/from user space to physical disk.

Test Details:

1\. Sequential Output

  - Per Character: the file is written using the putc() stdio macro. The
    loop that does the writing should be small enough to fit into any
    reasonable I-cache. The CPU overhead here is that required to do the
    stdio code plus the OS file space allocation.
  - Block: the file is created using write(2). The CPU overhead should
    be just the OS file space allocation.
  - Rewrite: Each BUFSIZ of the file is read with read(2), dirtied, and
    rewritten with write(2), requiring an lseek(2). Since no space
    allocation is done, and the I/O is well-localized, this should test
    the effectiveness of the filesystem cache and the speed of data
    transfer.

2\. Sequential Input

  - Per Character: the file is read using the getc() stdio macro. Once
    againk, the inner loop is small. This should exercise only stdio()
    and sequential input.
  - Block: the file is read using read(2). This should be a very pure
    test of sequential input performance.

3\. Random Seeks

  - This test runs SeekProcCount processes (default 3) in parallel,
    doing a total of 8000 lseek()s to locations in the file specified by
    random() in bsd systems, drand48() on sysV systems. In each case,
    the block is read with read(2). In 10% of cases, it is dirtied and
    written back with write(2). The idea behind the SeekProcCount
    processes is to make sure there's always a seek queued up. AXIOM:
    For any unix filesystem, the effective number of lseek(2) calls per
    second declines asymptotically to near 30, once the effect of
    caching is defeated. One thing to note about this is that the number
    of disks in a RAID set increases the number of seeks. For read using
    RAID-1 (mirroring) will double the number of seeks. For write using
    RAID-0 will multiply the number of writes by the number of disks in
    the RAID-0 set (provided that enough seek processes exist). The size
    of the file has a strong nonlinear effect on the results of this
    test. Many Unix systems that have the memory available will make
    aggressive efforts to cache the whole thing, and report random I/O
    rates in the thousands per second, which is ridiculous. As an
    extreme example, an IBM RISC 6000 with 64 Mb of memory reported
    3,722 per second on a 50 Mb file. Some have argued that bypassing
    the cache is artificial since the cache is just doing what it's
    designed to. True, but in any application that requires rapid random
    access to file(s) significantly larger than main memory which is
    running on a system which is doing significant other work, the
    caches will inevitably max out. There is a hard limit hiding behind
    the cache which has been observed by the author to be of significant
    import in many situations - what we are trying to do here is measure
    that number.

4\. File Creation Tests

  - The file creation tests use file names with 7 digits numbers and a
    random number (from 0 to 12) of random alpha-numeric characters. For
    the sequential tests the random characters in the file name follow
    the number. For the random tests the random characters are first.
    The sequential tests involve creating the files in numeric order,
    then stat()ing them in readdir() order (IE the order they are stored
    in the directory which is very likely to be the same order as which
    they were created), and deleting them in the same order. For the
    random tests we create the files in an order that will appear random
    to the file system (the last 7 characters are in numeric order on
    the files). Then we stat() random files (NB this will return very
    good results on file systems with sorted directories because not
    every file will be stat()ed and the cache will be more effective).
    After that we delete all the files in random order. If a maximum
    size greater than 0 is specified then when each file is created it
    will have a random amount of data written to it. Then when the file
    is stat()ed it's data will be read.
