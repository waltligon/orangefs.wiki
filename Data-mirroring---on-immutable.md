Data mirroring - on immutable

The redundancy project provides a system administrator with the tools to
add or remove servers and to move meta data objects from one server to
another. The administrator may take servers offline for backup or
maintenance or add new servers without interfering with normal
processing. The system administrator may also move objects between
servers if he wants to manually load balance the number of objects per
server.

In addition to new administrator tools, the redundancy project also
provides automatic failover when a server unexpectedly goes down by
duplicating the meta data and physical data across multiple servers. The
amount of system-wide redundancy is controlled by the system
administrator, while the individual user may control the amount of
redundancy for his own data.

Currently, the OrangeFS team has implemented the infrastructure that
creates copies of physical data files amongst the network of servers and
automatically reads from any of the servers if the primary source is
unobtainable. Creation of the copies occurs when the user marks a file
as immutable, either by calling chattr in Linux (or something similar in
other unix systems) or by calling the OrangeFS application pvfs2-xattr.
Prior to setting the file immutable, the user must set two other
extended attributes, the number of copies and the mirroring mode, by
using pvfs2-setmattr. The mirroring mode allows the user to turn
failover on and off at will but must be active when immutable is set to
trigger the creation process. The user may view his failover settings
for a particular file by calling pvfs2-getmattr.

This implementation is limited in scope but provides the basic steps
upon which to build a fully functional failover system. In the future,
the OrangeFS team will provide dynamic mirroring in which mirrored
copies are created as a file is being written, eliminating the need to
set the immutable attribute. In addition, the meta data will be
mirrored, and the system will continue to function in the event that a
server is down, both of which must exist before failover can be
realized.

\[wiki:"OrangeFS Projects" Back to OrangeFS projects page\]
