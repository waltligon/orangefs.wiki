These are improvements, fixes, or new options for the user-level data
cache implemented as part of the direct interface (usrint)

  - improve ucache security - each file in its own shared memory block
  - non-shared ucache
  - on/off (all or nothing exists - implement per-file option)
  - write-through/write-back/write-around
  - node-to-node invalidation via MPI

\[wiki:"OrangeFS Projects" Back to OrangeFS projects page\]
