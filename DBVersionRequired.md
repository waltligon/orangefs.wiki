# Berkeley DB Version for OrangeFS

## Background

OrangeFS support staff have identified an issue occurring with OrangeFS
with versions of Berkeley DB prior to 4.8.30. The issue manifests itself
in missing attribute information from files. The issues describe in
these threads are examples of how the issue can manifest
iteself:

<http://www.beowulf-underground.org/pipermail/pvfs2-users/2010-September/003186.html>
<http://www.beowulf-underground.org/pipermail/pvfs2-users/2011-March/003298.html>

## Configuration Warning

As of version 2.8.5 OrangeFS will warn about Berkeley DB versions prior
to 4.8.30. Of course the warning can be ignored but may lead to the
issues described. It is highly recommend for production OrangeFS file
systems to use a new version of Berkeley DB.

## Distribution provided Berkeley DB

Many OS distributions do not come with that new of a version of Berkeley
DB. Although requirements are different for all sites, the easiest
work-around is to install a copy of Berkeley DB 4.8.30 in a non-standard
location.

Determining the installed version of Berkeley DB varies based on package
manager however your distributions equivalent of \`yum info db4\` should
provide the version. If db4 utilties are installed (e.g. there is a
\`db\_stat\` executable in your path) the version can also be determined
with \`db\_stat -V\`

## OrangeFS Berkeley DB build and run-time requirements

The requirements for Berkeley DB have not changed they are still:

  - Build system required Berkeley DB headers and libraries
  - Servers running the pvfs2-server process require Berkeley DB
    libraries
  - Clients do not require any Berkeley DB software

## Obtaining Berkeley DB

  - Main download page for Berkeley DB is at
    \[<http://www.oracle.com/technetwork/database/berkeleydb/downloads/index.html>\]

<!-- end list -->

  - Previous releases of Berkeley DB are available here
    \[<http://www.oracle.com/technetwork/database/berkeleydb/downloads/index-082944.html>\]

<!-- end list -->

  - '''OrangeFS has not been thoroughly tested against Berkeley DB 11gR2
    (i.e. version 5)'''. Although compilation and basic functionality
    appears to work correctly it hasn't yet been validated.

## Non-standard location installation
