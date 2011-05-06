Example of how to add Root Squashing to a config file:

    <Filesystem>
        <ExportOptions>
            RootSquash tcp://10.127.*
            AnonUID 3454
            AnonGID 3454
        </ExportOptions>
    </Filesystem>

The root squash mechanism will look for PVFS\_SERV\_CREATE,
PVFS\_SERV\_MKDIR, or PVFS\_SERV\_SETATTR requests coming from the
10.127.\* network, in this particular case, for root (uid=0,gid=0) and
will change uid.gid to 3454.3454. If the AnonUID or AnonGID is not
specified, then the uid or gid for the user "nobody" is used.

You can add root squashing dynamically, while the server is running, by
issuing a kill -1 \<server processid\> (this is the SIGHUP
functionality).
