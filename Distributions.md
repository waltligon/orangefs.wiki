Distributions are algorithms that determine how a logical file which is
a sequence of bytes is mapped to multiple datafile objects on the
servers. Distributions are specified as a set of methods that are used
by the client and server to control the follow of data from user to
storage and back. Additional methods are provided to facilitate the
management of the distribution and for special purposes such as
computing the logical size of a file. These methods are implemented in
C, compiled in the src/io/description/ directory, and added to a
distribution table where they can be found when needed. In theory
distributions can be compiled as shared objects and dynamically loaded,
though at this time there are no facilities for this in the OrangeFS
code.

The following are distributions that are provided with OrangeFS:

  - Distribution "basic\_dist" - files are stored in one datafile.
  - No parameters.
  - Distribution simple\_stripe" - files are striped round-robin with a
    fixed size stripe.
  - Parameter "strip\_size" - integer number of bytes per block written
    to all datafiles.
  - Distribution "twod\_stripe" - files are striped in a 2D pattern
    across different groups of datafiles.
  - Parameter "num\_groups" - integer number of groups of datafiles.
  - Parameter "strip\_size" - integer number of bytes per block written
    to all datafiles.
  - Parameter "group\_strip\_factor" - integer number of strips written
    to each server in each group before moving to the next group.
  - Distribution "varstrip\_dist" - files are striped round-robin with a
    variable strip size.
  - Parameter "strips" - string specifies number of bytes per block for
    each datafile.
  - Example "0:25K; 1:128K; 2:64K; 3:128K;"

Distributions can be selected as a default in the configuration file. If
no distribution is specified the default is simple\_stripe.

    <Distribution>
       <NAME> simple_stripe
       <PARAMETER> strip_size
       <VALUE> 65536
    </Distribution>

Distributions can also be specified with creating a new file via the
system interface PVFS\_sys\_create function call. A distribution must
first be created before the call as follows:

``` 
   PVFS_sys_dist *new_dist;
   PVFS_size strip_size;

   new_dist = PVFS_sys_dist_lookup("simple_stripe");
   ret = PVFS_sys_dist_setparam(new_dist, "strip_size", &strip_size);
   ret = PVFS_sys_create(entry_name, parent_ref, attr, credentials,
                         new_dist, &resp_create, NULL, hints);
```

\[wiki:"OrangeFS Programmers Guide" "Return to OrangeFS Programmers
Guide"\]
