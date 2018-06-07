## Contents

1. [State Machines](#state-machines)
2. [OIDs and SIDs](#oids-and-sids)

### State Machines

When editing state machines make sure that the client state frame
(sm_p), protocol, and server state frame (s_op) are all consistent
with any changes made.

Pay special attention to freeing memory allocated. Memory allocated for
one state should be freed in that state. Memory used across states
should be referenced in the corresponding state frame and should be
freed in the cleanup state. Pay special attention to functions that may
allocate memory and expect it to be freed by the caller - especially
memory that may be referenced inside of a struct.

All structs should have a macro or inline function that frees the struct
and takes care to free these hidden items. Whenever structs are created
or updated pay attention to including these. Structs should usually have
macros or inlines to copy the struct, as well as endecode macros if they
are sent across the wire. These should all be defined in the same place
as the struct so that programmers updating them do no have to search for
them.

protocol req and resp structs are normally freed in a function in
src/proto/PINT-le-bytefield.c lebf_decode_release().

### OIDs and SIDs

OIDs and SIDs should normally be stored contiguously in memory with all
OIDs followed by all SIDS arranged with the SIDs for the first OID
followed by the SIDs for the second and so on. OID and SID order must be
maintained as these are significant. These groupings are stored in DB in
the same record to minimize disk accesses, and so it is best to allocate
thema nd pass them around in this format to avoid copying and its
potential for errors. sid_ccount always refers to the number sids per
OID, which must be consistent in a group, and missing or failed SIDs
must still be kept in the listing - filled my NULL if nothing else.

PVFS_object_ref is a struct that has a pointer to one or more handles,
and pointer to one or more SIDs, the number of OIDs and the number of
SIDs per OID. As such it should normally be copied with an appropriate
inline, allocated and freed in like manner.
