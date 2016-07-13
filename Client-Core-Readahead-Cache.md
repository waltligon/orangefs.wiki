# Client Core Readahead Cache

To use the readahead cache the code must be configured and built with
the --enable-racache option. This compiles in support for the cache and
sets a default of 32 buffers of 2MB each. Three /proc files control the
readahead:

  - /proc/sys/pvfs2/readahead-count controls the number of buffers
  - /proc/sys/pvfs2/readahead-size controls the size of the buffers in
    bytes
  - /proc/sys/pvfs2/readahead-count-size controls both the number and
    size of buffers at the same time

You can cat each file to see the current value of the parameter(s) or
you can echo a string containing decimal numbers to set the
parameter(s). Each time the parameters are set the client-core will
flush the cache, free the buffers, and build a whole new set of buffers
based on the new parameter(s). For example:

echo "32 2000000" \> /proc/sys/pvfs2/readahead-count-size

creates 32 buffers with 2 million bytes each (note that buffers should
generally be an even power of 2 in size). Setting the count and size to
0 disables the readahead buffer.
