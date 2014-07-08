# Object Interface

With the introduction of the posix-like OrangeFS API, there has become
an ability to expand upon these concepts into more features with even
more specific and helpful functions. Typically when OrangeFS interacts
with a distributed file, it writes a portion of the file to each of the
servers (depending on the number of data files requested and the number
of servers available). Whenever a user of OrangeFS tries to manipulate
these files they are only given the option to manipulate all of these
files as one whole. This is where the Object Interface intervenes, it
gives the user the ability to re-break up the data files into individual
portions so that the user can manipulate these data files individually
instead of one lump sum.

## Distribution Modification

The first modification needed make OrangeFS able to incorporate this new
functionality is to add a new distribution

    Object Distribution
        * Called object_dist
        * Requires no parameters

The object distribution is a variation of the basic distribution with
only one slight modification, the ability to create a file with as many
data files as the user requests (regardless of how many servers are
available).

## API Modification

The next modification was to incorporate new sysint function calls.

    PVFS_sys_io_object
         * Same parameters as PVFS_sys_io with the addition of an object number at the end
    PVFS_isys_io_object
         * Same parameters as PVFS_sys_io with the addition of an object number at the end

The PVFS\_sys\_io and PVFS\_isys\_io are already preexisting API
function calls, but in order to incorporate an object interface, there
needed to be new function calls to also include the object number in the
function prototype. This object number is then passed into the client
side state machine through this function and placed in a new variable in
the state machine pointer called object\_num. This object number is used
in the state machine in the io\_find\_target\_datafiles function to pick
out an individual data file rather than pull out all the datafiles.

Also the functionality of PVFS\_sys\_io, PVFS\_isys\_io, PVFS\_sys\_read
and PVFS\_sys\_write remains the same as from previous implementations.

\[wiki:"" "Return to OrangeFS Main Page"\]
