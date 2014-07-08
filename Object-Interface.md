# Object Interface

With the introduction of the posix-like OrangeFS API, this has left the
possibility to expand upon these concepts into more features with even
more specific and helpful functions. Typically when OrangeFS interacts
with a distributed file, it writes a portion of the file to each of the
servers (depending on the number of data files requested and the number
of servers available). Whenever a user of OrangeFS tries to manipulate
these files they are only given the option to manipulate all of these
files as one whole. This is where the Object Interface intervenes, it
gives the user to re-break up the data files into individual portions so
that the user can manipulate these data files individually instead of
one lump sum.

## Distribution Modification

One of the first modifications needed made to the OrangeFS able to
incorporate this new functionality is to add a new distribution

    Object Distribution
        *Called object_dist
        *Requires no parameters

The object distribution is a variation of the basic distribution with
only one slight modification, the ability to create a file with as many
data files as the user requests (regardless of how many servers are
available).

The next modification was to incorporate

\[wiki:"" "Return to OrangeFS Main Page"\]
