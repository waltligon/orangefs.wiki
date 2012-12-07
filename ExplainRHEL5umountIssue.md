Problem: kernel panic from umount

Descriptions: a subdirectory is created from the root using the kernel
module. Then, a file is created in that subdirectory. When the
filesystem is unmounted, the kernel panics and the system hangs. Reboot
is the only way to recover.

Example:

mount -t pvfs2 tcp:*myNode:3334/pvfs2-fs /mnt/pvfs2*

mkdir /mnt/pvfs2/foo[BR](BR)

echo "bar" \> /mnt/pvfs2/foo/bar

umount /mnt/pvfs2

`Resolution/Notes:` Excerpt from email:

    After researching the problem you described below,
    I have determined that a kernel bug with dcache
    processing is the culprit, affecting OrangeFS as well
    as other filesystems. The bug is first introduced in
    RHEL 5.8, linux-2.6.18-308.1.1.el5.x86_64 and
    persists throughout the remaining 5.8 life cycle
    (linux-2.6.18-308.20.1.el5.x86_64). The initial
    release of 5.8, which uses linux-2.6.18-308.el5.x86_64,
    works correctly. The first
    release of RHEL 6.0, which uses linux-2.6.32-71.18.1, 
    also works correctly.
    
    I have tried to narrow down which vanilla linux
    version contains the correction to this problem and
    have determined that somewhere between 2.6.25
    and 2.6.27 is where the fix occurred. I found bug
    reports about similar kernel panics surrounding
    slightly different scenarios where a fix was available
    in 2.6.25. In addition, I found where major dcache
    changes were made starting in 2.6.27. I haven't
    actually tried running these particular linux versions
    to verify, but the research seems sound.
    If you find out which vanilla linux version has the
    correction in it, please let us know.
