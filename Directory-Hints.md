### Directory Hints that control file creation

A new utility has been provided that allows users to easily set hints on
directories that control creation of files in that directory. The new
utility is

ofs\_setdirhint \[options\] \<directory-name\> ...

options include:

  - \-h or --help - print this message
  - \-v or --verbose - print informative messages
  - \-V or --Version - print Version info
  - \-i or --interactive - ask before setting hints
  - \-d or --debug - print debugging info
  - \-r or --recursive - remove directories and their contents

These are directory hints (each takes an argument):

  - \-D or --dist\_name - string name of distribution
  - \-p or --dist\_params - string list K:V+K:V ...
  - \-n or --num\_dfiles - int number of dfiles
  - \-l or --layout - int layout number or layout name
  - \-L or --server\_list - string : list of server numbers

The arguments to option -n is an integer, all other arguments take a
string (-l can take an integer or a string). The arguments are as
follows:

  - \-D a string taking the name of the distribution (which must be
    compiled in) example: -D "simple\_stripe"
  - \-p a list of one or more distribution parameters (depends on the
    distribution) listed as key:val pairs and delimited by a '+'
    example: -p "strip\_size:65536"
  - \-n an integer which indicates the number of dfiles to use (may be
    overridden by distribution or layout) example: -n 8
  - \-l an integer indicating one of the built-in layouts (from 1..N) or
    the layout name taken from (none, random, round, list, local)
    example: -l list
  - \-L a string of integers delimited by colons ':' the first indicates
    how many more are in the list (the num\_dfiles) and the rest are
    from (0..N-1) based on the order they appear in the configuration
    file's data handles section.
