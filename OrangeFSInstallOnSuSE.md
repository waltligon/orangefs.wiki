Installing OrangeFS on SuSE

The client kernel interface is the only portion that is different than
other distributions.

1\. confirm that packages `kernel-devel` and `kernel-source` packages
are installed.

2\. Change to the kernel object directory, similar to
`/usr/src/linux-2.6.37.6-0.7-obj/x86_64/desktop/`

3\. Execute `make modules_prepare`

4\. Configure OrangeFS using
`--with-kernel=/usr/src/linux-2.6.37.6-0.7-obj/x86_64/desktop/`
