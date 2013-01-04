# How to Make an OrangeFS Release

1\. '''Create release tag in SVN'''

  - Prerequisites
  - write access to SVN
  - identified the branch/code base for the release

<!-- end list -->

  - Steps
  - create a tag in SVN against the code the release should be based on.
    Usually, this is the stable branch. You can do this using: [BR](BR)
    ''svn copy <https://www.orangefs.org/svn/orangefs/branches/>\<branch
    name\> <https://www.orangefs.org/svn/orangefs/tags/>\<tag name\>''

The \<tag name\> should be of the format''
v.\<major\>.\<minor\>.\<sub\>''

2\. '''Update files in release tag'''

  - Prerequisites
  - Check out a working copy of the release tag created in the first
    step: [BR](BR) ''svn co
    <https://www.orangefs.org/svn/orangefs/tags/>\<tag name\>
    orangefs-\<tag name\>''

<!-- end list -->

  - Steps
  - Update ''configure.in'' to a release configuration by:
  - Commenting out ''PVFS2\_VERSION\_PRE''
  - Changing ''PVFS2\_VERSION\_MAJOR'', ''PVFS2\_VERSION\_MINOR'',
    and/or ''PVFS2\_VERSION\_SUB'' as needed
  - Un-commenting ''PVFS2\_VERSION\_RELEASE'' and setting it to
    ''orangefs''
  - Change ''PVFS2\_VERSION'' to end at ''PVFS2\_VERSION\_RELEASE''
    instead of ''PVFS2\_VERSION\_PRE'' (e.g.
    ''PVFS2\_VERSION=$PVFS2\_VERSION\_MAJOR.$PVFS2\_VERSION\_MINOR.$PVFS2\_VERSION\_SUB-$PVFS2\_VERSION\_RELEASE'')
  - Run ''./prepare'' from the working copy.

'''Note:''' This must be a version of autoconf newer than 2.59 or the
generated files will be incorrect. Version 2.65 of autoconf works, not
sure on the minimum acceptable version.

  - Update \!ChangeLog to include descriptions of updates between the
    last release and the new release.
  - Commit changes to the release branch

3\. '''Create tarball of release branch'''

  - Prerequisites
  - A working copy of the release branch

<!-- end list -->

  - Steps
  - Change into the working copy of the branch in the directory above
    pvfs2/
  - Rename pvfs2 to orangefs-\<major\>.\<minor\>.\<sub\>
  - Create exclude from file with contents, one per line, of:
  - ''.svn, dokan, install-windows, ldap-windows, openssl-windows,
    src/client/windows, include/windows''
  - Create tarball using ''tar --exclude-from=exclude-files -czvf
    orangefs-\<major\>.\<minor\>.\<sub\>.tar.gz
    orangefs-\<major\>.\<minor\>.\<sub\>'' (e.g. ''tar
    --exclude-from=exclude-files -czf orangefs-2.8.4.tar.gz orangefs'')
  - Create zip (for Windows) using ''zip --exclude \\\*.svn\\\* -r
    orangefs-2.8.5.zip orangefs-\<major\>.\<minor\>.\<sub\>'' 4, '''Move
    tarball to FTP/website'''
  - Prerequisites
  - Account on PARL with write access
  - Steps
  - Copy tarball from last step to /var/ftp/pub/pvfs2/ on PARL ftp
    server
  - Copy zip from last step to /var/ftp/pub/pvfs2/ on PARL ftp server
  - On PARL web server update /web/orangefs/download/download.php to
    point to the version of the tarball copied in last step
  - On PARL web server update /web/orangefs/header.php to specify the
    new, current version
  - Copy the new \!ChangeLog file to /web/orangefs/download/ChangeLog
  - Un-tar the release tarball into /web/orangefs/documents/releases
  - Rename /web/orangefs/documentation/releases/orangefs to
    /web/orangefs/documentation/releases/orangefs-\<major\>-\<minor\>-\<sub\>
  - rename the directory pointed to by the "current" symlink.
  - Update ''current'' symlink to point to the new release directory
  - In the ''/web/orangefs/documentation/releases/current'' directory
    execute:
  - '' ./configure --enable-redhat24 --disable-nptl-workaround'' and
  - ''make docs''
  - In the ''/web/orangefs/documentation/releases/current'' directory
    execute:
  - ''doxygen doc/doxygen/pvfs2-doxygen.conf''
  - Refresh page, make sure link is updated and works
  - Download tarball, extract, configure, make, make install, make
    kmod\_install, and insmod to confirm all is well with the new
    tarball and links to documentation on orangefs.org
