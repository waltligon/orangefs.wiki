# OrangeFS Overview

There are a number of specific areas where Orange development has been
focused over the last couple of years including:

## Metadata operations

OrangeFS uses server-to-server collective communication to improve the
scalability of metadata operations. OrangsFS is implementing distributed
directories to make directory operations more scalable. Another project
is developing the ability to search metadata as an alternative to
traditional path lookup.

## Small, unaligned accesses

OrangeFS is developing middleware driven caching on the client side
including configurable semantics that provide a tradeoff between
performance and consistency management.

## Cross-server redundancy

Hardware failover provides a invaluable services for large storage
systems. Some installations want additional redundancy, and smaller
installations want redundancy without the high cost of hardware
solutions. OrangeFS is developing configurable redundancy and fail-over
mechanisms into the file system. These allow different files to have
difference levels of redundancy as required by the application and also
allow FS redundancy to the turned off for maximum performance.

## Secure access control

OrangeFS has developed an access control method based on signed
credentials and capabilities that works with federated authentication
mechanisms and yet maintains performance characteristics. Current
research is working on flexible access control schemas beyond simple
userid based permissions.

## Improved documentation

The OrangeFS project is working to be production ready including
improving the documentation base for all of PVFS.

\[wiki:"WikiStart" Back to OrangeFS page\]
