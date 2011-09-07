Installing OrangeFS on SuSE

The client kernel interface is the only portion that is different than
other distributions.

1\. confirm that the following packages are installed

  - `kernel-devel`
  - `kernel-syms`
  - `bison`
  - `flex`
  - `db-devel`
  - `openssl-devel`

Note: for SLES the SuSE SDK is required for devel packages

2\. Change to the kernel object directory, similar to
`/usr/src/linux-2.6.37.6-0.7-obj/x86_64/desktop/`

3\. Execute `make modules_prepare`

4\. Configure OrangeFS using
`--with-kernel=/usr/src/linux-2.6.37.6-0.7-obj/x86_64/desktop/` and
follow standard installation directions
