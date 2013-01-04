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
    orangefs-\<major\>.\<minor\>.\<sub\>''

<!-- end list -->

  - Steps
  - Update ''configure.in'' to a release configuration by:
  - Commenting out ''PVFS2\_VERSION\_PRE''
  - Changing ''PVFS2\_VERSION\_MAJOR'', ''PVFS2\_VERSION\_MINOR'',
    and/or ''PVFS2\_VERSION\_SUB'' as needed
  - Un-commenting ''PVFS2\_VERSION\_RELEASE'' and setting it to
    ''orangefs''

<!-- end list -->

  - Run ''./prepare'' from the working copy.

'''Note:''' This must be a version of autoconf newer than 2.59 or the
generated files will be incorrect. Version 2.65 of autoconf works, not
sure on the minimum acceptable version.

  - Update \!ChangeLog to include descriptions of updates between the
    last release and the new release.
  - Commit changes to the release tag

3\. '''Create tarball of release tag'''

  - Steps
  - Change into the working copy of the tag in the directory above
    orangefs-\<major\>.\<minor\>.\<sub\>
  - Create exclude from file with contents, one per line, of:
  - ''.svn, dokan, ldap-windows, openssl-windows''
  - Create tarball using ''tar --exclude-from=\<exclude filename\> -czvf
    orangefs-\<major\>.\<minor\>.\<sub\>.tar.gz
    orangefs-\<major\>.\<minor\>.\<sub\>'' (e.g. ''tar
    --exclude-from=exclude-files -czf orangefs-2.8.4.tar.gz
    orangefs-2.8.4'')
  - Create zip (for Windows) using ''zip --exclude \\\*.svn\\\* -r
    orangefs-2.8.5.zip orangefs-\<major\>.\<minor\>.\<sub\>'' 4. '''Move
    tarball to website'''
  - Prerequisites
  - Account on ofsweb001(130.127.236.49) with write access and sudo
    capabilities. Note: everyone should have an eDir account on
    ofsweb001.
  - Steps
  - Create directories to store the new release tarball, webpack, and
    windows installers: [BR](BR) mkdir -p
    /web/orangefs/downloads/web/orangefs/downloads/\<major\>.\<minor\>.\<sub\>/{source,win32,win64}

<!-- end list -->

  - Copy tarball (orangefs-\<major\>.\<minor\>.\<sub\>.tar.gz) from last
    step to /web/ofsweb001/downloads/\<major\>.\<minor\>.\<sub\>/source/

<!-- end list -->

  - If necessary, create a new webpack for the new release. Check with
    Mike Marshall (hubcap@omnibond.com). To use the old webpack, copy it
    from the prior release and rename it.[BR](BR)
  - Put the new webpack in
    /web/orangefs/downloads/\<major\>.\<minor\>.\<sub\>/source/orangefs\_webpack-\<major\>.\<minor\>.\<sub\>.tar.gz

<!-- end list -->

  - If necessary, create new windows installers. Check with Sam Sampson
    (sampson@omnibond.com). To use the old installers, rename copy them
    into the appropriate directories.[BR](BR)
  - Put the 64-bit installer into
    /web/orangefs/downloads/web/orangefs/downloads/\<major\>.\<minor\>.\<sub\>/win64/orangefs-client-\<major\>.\<minor\>.\<sub\>-win64.exe
  - Put the 32-bit installer into
    /web/orangefs/downloads/web/orangefs/downloads/\<major\>.\<minor\>.\<sub\>/win32/orangefs-client-\<major\>.\<minor\>.\<sub\>-win32.exe
  - Put the optional silent installer into
    /web/orangefs/downloads/web/orangefs/downloads/\<major\>.\<minor\>.\<sub\>/win32/setup.iss

<!-- end list -->

  - Create a symbolic link in the old-releases directory to the current
    release: [BR](BR)
  - cd into /web/orangefs/downloads/old-releases
  - ln -s ../\<old release\> \<old release\>

<!-- end list -->

  - When ready to go live, create a symbolic link that points to the
    LATEST version:
  - cd /web/orangefs/downloads
  - rm LATEST
  - ln -s \<new release\> LATEST

<!-- end list -->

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
