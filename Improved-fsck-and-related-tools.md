# Improved fsck and related tools

## FSCK

  - currently takes too long to fsck a large FS
  - fsck only certain subdirs
  - parallelize fsck?
  - continuous fsck - check only with FS live report potential problems
  - fsck needs to handle new issues
  - replicated data
  - sysop tools for difficult FS repairs - some available from cmd line,
    but better tools are needed
  - Scrubbing - allow objects to become orphaned and then removed later.
    This is one solution to the "delete while in use" problem. This can
    also be used to remove old copies. Presupposes that we aren't
    leaving valid data orphans - thus orphaned objects are deletable.
  - Lazy quota checking - add up quota data while scanning FS - probably
    a directory quota approach rather than user.

## Other Mgmt Tools

What else do we need?

\[wiki:"OrangeFS Projects" Back to OrangeFS projects page\]
