# Berkeley DB Version for OrangeFS

OrangeFS support staff have identified an issue occurring with OrangeFS
with versions of Berkeley DB prior to 4.8.30. The issue manifests itself
in missing attribute information from files. The issues describe in
these threads are examples of how the issue can manifest
iteself:

<http://www.beowulf-underground.org/pipermail/pvfs2-users/2010-September/003186.html>
<http://www.beowulf-underground.org/pipermail/pvfs2-users/2011-March/003298.html>

As of version 2.8.5 OrangeFS will warn about Berkeley DB versions prior
to 4.8.30. Of course the warning can be ignored but may lead to the
issues described. It is highly recommend for production OrangeFS file
systems to use a new version of Berkeley DB.

Many OS distributions do not come with that new of a version of Berkeley
DB. Although requirements are different for all sites, the easiest
work-around is to install a copy of Berkeley DB 4.8.30 in a non-standard
location.

'''Only the build system and server require Berkeley DB headers and
libraries (respectively)'''

Previous releases of Berkeley DB are available here
\[<http://www.oracle.com/technetwork/database/berkeleydb/downloads/index-082944.html>\]

Main download page for Berkeley DB is at
\[<http://www.oracle.com/technetwork/database/berkeleydb/downloads/index.html>\]

'''OrangeFS has not been thoroughly tested against 11gR2 (e.g. version
5) of Berkeley DB'''. Although compilation and basic functionality
appears to work it hasn't yet been validated.

## Non-standard location installation
