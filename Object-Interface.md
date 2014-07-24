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

## Sysint (State Machine) Modification

The next modification was to incorporate new sysint (sys-io.sm) function
calls.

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
out an individual data file rather than pull out all the data files.

Also the functionality of PVFS\_sys\_io, PVFS\_isys\_io, PVFS\_sys\_read
and PVFS\_sys\_write remains the same as from previous implementations.

## More Posix Like API's

Lastly the final modification to incorporate the object interface at a
user level is the incorporation of a few more function calls for the
user

    pvfs_creat_object
         * Takes the same parameters as pvfs_creat
    pvfs_open_object
         * Takes an file descriptor and object number

These last few functions are used to incorporate the object interface at
a user level. pvfs\_creat\_object is the same as the pvfs\_creat except
that the function passes one more flag, O\_OBJ. This flag is used set
the distribution to object distribution and the number of data files to
a current default (4 data files). From there the object number is set to
a default -1, meaning that the file will be treated normally until a non
negative integer is specified for the object number. This is where
pvfs\_open\_object comes into play. pvfs\_open\_object allows the user
to select a specific object number for what data file needs to be
viewed/modified (currently can only be 0-3). The other function calls,
being pvfs\_read and pvfs\_write, should work exactly the same as if no
non-negative object number is specified.

## Notes

All of these modifications are included in libpvfs2 as well as libofs

## Example implementation

Below is an example implementation of how a user might write out to
individual data files using the object interface. Be sure to include all
headers that are in these programs to properly make use of the programs.

    #define _LARGEFILE_SOURCE 1
    #define _LARGEFILE64_SOURCE 1
    #include <features.h>
    #include <sys/uio.h>
    #include <stdio.h>
    #include <stdlib.h>
    #include <pvfs2.h>
    #include <pvfs2-usrint.h>
    
    int main(int argc, char *argv[])
    {
        int fd;
        int array[256000];
    
        int i = 0;
        for(;i < 256000; i++){
            array[i] = i;   
        }
        fd = pvfs_creat_object("/mnt/kirbyOrange/testForC.txt", 0777);
    
        fd = pvfs_open_object(fd, 1);
    
        pvfs_write(fd, array, 256000 * sizeof(int));
        fd = pvfs_open_object(fd, 0);
        i = 0;
        for(;i < 256000; i++){
            array[i] = 1;   
        }
    
        pvfs_write(fd, array, 256000 * sizeof(int));
    
        fd = pvfs_open_object(fd, 2);
        i = 0;
        for(;i < 256000; i++){
            array[i] = 2;   
        }
    
        pvfs_write(fd, array, 256000 * sizeof(int));
    
        fd = pvfs_open_object(fd, 3);
        i = 0;
        for(;i < 256000; i++){
            array[i] = 3;   
        }
    
        pvfs_write(fd, array, 256000 * sizeof(int));
        
    
        pvfs_close(fd);
        
        return 0;
    }

Next is an example implementation of how a user might read from an
individual data file using the object interface

    #define _LARGEFILE_SOURCE 1
    #define _LARGEFILE64_SOURCE 1
    #include <features.h>
    #include <sys/uio.h>
    #include <stdio.h>
    #include <stdlib.h>
    #include <pvfs2.h>
    #include <pvfs2-usrint.h>
    
    int main(int argc, char *argv[])
    {
        int fd1, fd2;
        int array[1024 * 1024];
        int bytes_read = 1;
    
        fd1 = pvfs_open("/mnt/kirbyOrange/testForC.txt", O_RDONLY);
        fd1 = pvfs_open_object(fd1, 2);
        fd2 = creat("/home/kirby/PVFSSource/testPVFS/src/testForCcopy.txt", 0777);
    
        while(bytes_read > 0)
        {
            bytes_read = pvfs_read(fd1, array, (1024 * 1024 * sizeof(int)));
            if (bytes_read < 0)
            {
                fprintf(stderr, "error on read\n");
                exit(-1);
            }
            if (bytes_read > 0)
            {
                write(fd2, array, bytes_read);
            }
        }
    
        pvfs_close(fd1);
        close(fd2);
        
        return 0;
    }

## Get Handles State Machine

Also incorporated with the new object interface is a new state machine.
Called the gethandles state machine, it piggybacks the getattr state
machine and uses the getattr functionality to retrieve metadata. In
later implementations, the user will be given access to be able to pull
data file handles, store them locally on a program and send them back
into OrangeFS acache. This means that if a program needs to access
information, it can more quickly access the information without as many
lookups in the file system, the user will be able to put in the final
address of the file that they want to access where the new functionality
will put it into acache so that the user may more instantaneously access
information from the file system.

\[wiki:"" "Return to OrangeFS Main Page"\]
