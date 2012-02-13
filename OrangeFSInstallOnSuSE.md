Installing OrangeFS on SUSE

The client kernel interface is the only portion that is different than
other distributions.

1\. Confirm that the following packages are installed:

  - `gcc`
  - `kernel-syms`
  - `bison`
  - `flex`
  - `db-devel`
  - `openssl-devel`

Note: for SLES the SUSE SDK is required for devel packages.

2\. Change to the kernel object directory, ``/lib/modules/`uname
-r`/build`` (link to something like
`/usr/src/linux-2.6.37.6-0.7-obj/x86_64/desktop/`).

3\. Execute:

    make oldconfig
    make modules_prepare
    ln -s /lib/modules/`uname -r`/build/Module.symvers /lib/modules/`uname -r`/source

4\. Configure OrangeFS using ``--with-kernel=/lib/modules/`uname
-r`/source`` and follow standard installation directions.
