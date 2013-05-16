Installing OrangeFS on SUSE

The client kernel interface is the only portion that is different than
other distributions.

1\. Confirm that the following packages are installed:

  - `gcc`
  - `kernel-syms`
  - `bison`
  - `flex`
  - `libopenssl-devel`

Note: for SLES the SUSE SDK is required for devel packages. Some of the
above package names may have version numbers appended to them.

2\. The version of Berkeley DB that comes with SLES 11 (e.g.) is too
old. Download and install the latest Berkeley DB from www.oracle.com.

You may then need to ensure that the linker can locate the libraries.
For example:

    echo /usr/local/BerkeleyDB.5.3/lib > /etc/ld.so.conf.d/db.conf
    ldconfig

3\. Change to the kernel object directory, ``/lib/modules/`uname
-r`/build`` (link to something like
`/usr/src/linux-2.6.37.6-0.7-obj/x86_64/desktop/`).

4\. Execute:

    make oldconfig
    make modules_prepare
    ln -s /lib/modules/`uname -r`/build/Module.symvers /lib/modules/`uname -r`/source

5\. Configure OrangeFS (run `./configure`) using these options, plus any
additional options desired:

  - ``--with-kernel=/lib/modules/`uname -r`/build``
  - `--with-db=<Berkeley DB location>` (e.g.
    `/usr/local/BerkeleyDB.5.3`)

Follow the standard installation instructions to complete the
installation.
