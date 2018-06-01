# Distributions and Layouts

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

* Distribution "basic_dist" - files are stored in one datafile.
* No parameters.
* Distribution "simple_stripe" - files are striped round-robin with a
fixed size stripe.
* Parameter "strip_size" - integer number of bytes per block written
to all datafiles.
* Distribution "twod_stripe" - files are striped in a 2D pattern
across different groups of datafiles.
* Parameter "num_groups" - integer number of groups of datafiles.
* Parameter "strip_size" - integer number of bytes per block written
to all datafiles.
* Parameter "group_strip_factor" - integer number of strips written
to each server in each group before moving to the next group.
* Distribution "varstrip_dist" - files are striped round-robin with a
variable strip size.
* Parameter "strips" - string specifies number of bytes per block for
each datafile.
* Example "0:25K; 1:128K; 2:64K; 3:128K;"

Distributions can be specified as a default in the configuration file
under the "Filesystem" context. If no distribution is specified the
default is simple_stripe.

```no-highlight
<Distribution>
    Name simple_stripe
    Param strip_size
    Value 65536
</Distribution>
```

Default Distributions can also be set on a directory causing all new
files under it to use the new distribution. A create can still override
the distribution, but if none is given the directory default will
override the configuration default. This is accomplished by setting two
extended attributes on the desired directory as shown:

```no-highlight
prompt# setfattr -n "user.pvfs2.dist_name" -v "simple_stripe" /mnt/pvfs2/directory
prompt# setfattr -n "user.pvfs2.dist_params" -v "strip_size:4096" /mnt/pvfs2/directory
```

You can specify more than one "parameter:value" pair by separating them
with commas.

You can also specify the number of datafiles to stripe across:

```no-highlight
prompt# setfattr -n "user.pvfs2.num_dfiles" -v "16" /mnt/pvfs2/directory
```

Distributions can also be specified with creating a new file via the
system interface PVFS_sys_create function call. A distribution must
first be created before the call as follows:

```no-highlight
PVFS_sys_dist *new_dist;
PVFS_size strip_size;

new_dist = PVFS_sys_dist_lookup("simple_stripe");
ret = PVFS_sys_dist_setparam(new_dist, "strip_size", &strip_size);
ret = PVFS_sys_create(entry_name, parent_ref, attr, credentials,
		 new_dist, &resp_create, NULL, hints);
```

## Layouts

A related concept on OrangeFS is layouts. A layout is the ordered set of
servers that hold datafiles for a given file. There are several layouts
provided by OrangeFS:

* PVFS_SYS_LAYOUT_NONE
* servers are selected in the order listed in the configuration
starting with the first one
* PVFS_SYS_LAYOUT_ROUND_ROBIN
* servers are selected in the order listed in the configuration
starting with a random one
* PVFS_SYS_LAYOUT_RANDOM
* servers are selected in random order but no server is used twice
* PVFS_SYS_LAYOUT_LIST
* servers are selected in the order provided as a list
* PVFS_SYS_LAYOUT_LOCAL
* the local server is selected as the one and only server - if the
local machine is not a server defaults to ROUND_ROBIN

Layouts can be provided to PVFS_sys_create call.

```no-highlight
   PVFS_sys_layout new_layout;

   new_layout.algorithm = PVFS_SYS_LAYOUT_RANDOM;
   ret = PVFS_sys_create(entry_name, parent_ref, attr, credentials,
                         dist, &resp_create, &new_layout, hints);
```

Otherwise the default layout is PVFS_SYS_LAYOUT_ROUND_ROBIN.

## Setting Layouts and Distributions via Hints

Distributions and Layouts can be set for a new file through the
PVFS_hint parameter to pvfs_open and its variants. Hints are
constructed using PVFS_add_hint and specifying the hint type
PVFS_HINT_DISTRIBUTION_NAME or PVFS_HINT_LAYOUT_NAME and
specifying the desired value:

```no-highlight
int fd;
PVFS_hint myhint = NULL;
int layout = PVFS_SYS_LAYOUT_RANDOM;

PVFS_hint_add(&myhint, PVFS_HINT_LAYOUT_NAME, sizeof(layout), &layout);

fd = pvfs_open( PVFS_PATH "testfile", O_CREAT|O_RDWR|O_TRUNC|O_HINTS, 0644, myhint);
```

Available file creation hints include:

* PVFS_HINT_LAYOUT_NAME ("pvfs.hint.layout") specifies layout (an
int)
* PVFS_HINT_DISTRIBUTION_NAME ("pvfs.hint.distribution") specifies
distribution (a string)
* PVFS_HINT_DISTIBUTION_PV_NAME ("pvfs.hint.distribution.pv")
specifies distribution parameter values
* PVFS_HINT_DFILE_COUNT_NAME ("pvfs.hint.dfile.count") specifies
the number of servers (an int)
* PVFS_HINT_SERVER_LIST_NAME ("pvfs.hint.server.list") specifies a
list of servers by number (string with a list of int values)
* PVFS_HINT_CACHE_NAME ("pvfs.hint.cache") specifies a flag to turn
on or off the user-level cache (an int)

Distribution parameters depend on the distribution. The default
"simple_stripe" distribution has one parameter "stripe_size" which is
an int. distribution parameters are provided in a string with the
parameter name serparated from the value by a colon ":" and different
parameters separated by a plus "+". Hints can be added in any order and
unrecognized hints are ignored silently. Erroneous hint values (the hint
is recognized but the value is wrong) cause an EINVAL to be returned.

[[Return to OrangeFS Programmers Guide|OrangeFS Programmers Guide]]
