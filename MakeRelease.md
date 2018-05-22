# How to Make an OrangeFS Release

1\. '''Create a release tag in SVN'''

  - Prerequisites
  - code to be released should be the HEAD of v.2.9.x
    (<https://dev.orangefs.org/svn/orangefs/branches/v.2.9.x>).
  - ''\!ChangeLog'' and ''configure.ac'' in trunk
    (<https://dev.orangefs.org/svn/orangefs/trunk>) should be updated
    with release information and version number, respectively.
  - v.2.9.x branch should be updated with the changes to ''\!ChangeLog''
    and ''configure.ac'' from trunk.
  - ''configure.ac'' was changed so the release information now looks
    like this: 2.9.5-orangefs-REV-12402, where rev is the svn revision
    of v.2.9.x at the time the code was released to the public. In
    trunk, the version information says DEV instead of REV and is
    followed by the current date and time instead of the rev number.
  - the SVN rev number for v.2.9.x should correspond to the value given
    in PVFS2\_VERSION\_PRE in ''configure.ac'', after v.2.9.x is
    updated.

<!-- end list -->

  - create a tag in SVN: [BR](BR) ''svn copy
    <https://dev.orangefs.org/svn/orangefs/branches/v.2.9.x>
    <https://dev.orangefs.org/svn/orangefs/tags/>\<tag name\>'', where
    \<tag name\> is ''v.\<major\>.\<minor\>.\<sub\>''

2\. '''Working with files in the release tag'''

  - Check out a working copy of the release tag created in the first
    step: [BR](BR) ''svn co
    <http://dev.orangefs.org/svn/orangefs/tags/>\<tag name\>
    orangefs-\<major\>.\<minor\>.\<sub\>''

<!-- end list -->

  - Run ''./prepare'' from the working copy directory. Then, run
    ''./prepare.sh'' from the src/client/webpack directory.

<!-- end list -->

  - Note: You must use a version of autoconf newer than 2.59 or the
    generated files will be incorrect. Version 2.65 of autoconf works,
    not sure on the minimum acceptable version.

3\. '''Create tarball of release tag'''

  - Change into the directory above orangefs-\<major\>.\<minor\>.\<sub\>
  - Create tarball using this command: [BR](BR) ''tar --exclude=.svn
    -czvf orangefs-\<major\>.\<minor\>.\<sub\>.tar.gz
    orangefs-\<major\>.\<minor\>.\<sub\>'' [BR](BR)(e.g. ''tar
    --exclude=.svn -czf orangefs-2.8.4.tar.gz orangefs-2.8.4'')

4\. '''Upload files to amazon'''

  - Prerequisites
  - Account on AWS Amazon with access to Omnibond's account.
  - Ask Boyd Wilson to have an account setup for you.

<!-- end list -->

  - Go to <https://aws.amazon.com>
  - Click on "Sign in to the console"
  - Enter your credentials
  - Click on "S3" under "Storage"
  - Scroll down to "download.orangefs.org" and click on it. You will see
    three folders: current, patches, and releases.

<!-- end list -->

  - NOTE: For any of the files that you upload, make sure the
    permissions are set correctly.
  - Click on the file
  - Click on ''Permissions'' tab
  - Click on ''Everyone'' under ''Public access''
  - Click on ''Read object'' and then ''Save''

<!-- end list -->

  - Click on "current", then "source". You will see the previous
    release. Delete this tarball and upload the tarball that you created
    in Step 3.
  - Delete \!ChangeLog.txt, upload \!ChangeLog for this release, rename
    to \!ChangeLog.txt, and change the property for this file as
    follows:
  - Click on the "Properties" tab
  - Click in the "Metadata" box
  - Make sure that key=Content-Type with Value=text/plain. Add this
    information, if it's not already there.
  - Ensure that permissions are set correctly.
  - In the "current" directory, you will also see "win", "win32", and
    "win64". "win" contains ''install.txt'', "win32" contains the
    executables for 32-bit machines, and "win64" contains executables
    for 64-bit machines. Update these directories with the latest
    windows executables.
  - NOTE: The windows executables are generated from the current release
    in a separate process ... See windows maintainer.

<!-- end list -->

  - From the download.orangefs.org page, click on "releases".
  - Create a directory for the new release and name it
    \<major\>.\<minor\>.\<sub\>
  - Click on the newly created directory and define four subdirectories,
    "source", "win", "win32", "win64".
  - Click on each subdirectory and upload the appropriate files into
    each of them.

5\. '''Updates to www.orangefs.org webpage?'''

  - Ask the webpage maintainer to update the webpage @ www.orangefs.org
    with any information about the new release that you think necessary.

6\. '''Update the documentation directory on the development web
server'''

  - This documentation directory (/web/orangefs/old/documentation)
    contains the legacy doc, not the doc found at docs.orangefs.com.
    Some updates MAY have been made, so we must still regenerate for the
    new release.

<!-- end list -->

  - log into ofsweb001.clemson.edu using your eDir Clemson ID.

<!-- end list -->

  - sudo su

<!-- end list -->

  - cd to /web/orangefs/old/documentation/releases

<!-- end list -->

  - svn co
    <http://dev.orangefs.org/svn/orangefs/tags/v>.\<major\>.\<minor\>.\<sub\>
    orangefs-\<major\>.\<minor\>.\<sub\>

<!-- end list -->

  - cd orangefs-\<major\>.\<minor\>.\<sub\>

<!-- end list -->

  - ./prepare

<!-- end list -->

  - ./configure \<no options are necessary\>

<!-- end list -->

  - make docs
  - this creates the doc directory with all of the html and php files
    needed for the web

<!-- end list -->

  - doxygen ./doc/doxygen/pvfs2-doxygen.conf
  - this creates online doc and cross reference of the code base
  - output goes to
    /web/orangefs/old/documentation/releases/orangefs-\<major\>.\<minor\>.\<sub\>/doc/doxygen/html
  - change the "current" symbolic link in the "releases" directory to
    point to the new release:
  - rm ''current''
  - ''ln -s orangefs-\<major\>.\<minor\>.\<sub\> current''

<!-- end list -->

  - ./maint/pvfs2-RoboHelp-parser.pl \<version\>
    ./src/common/misc/server-config.c ./include/pvfs2-debug.h \>
    ./config-file.htm
  - Send the resulting config-file.htm to docs.orangefs.com maintainer
    for inclusion in the documentation.

<!-- end list -->

  - ./maint/pvfs2-options-parser.pl \<version\>
    ./src/common/misc/server-config.c ./include/pvfs2-debug.h \>
    ./doc/pvfs-config-options.php
  - This generates code that displays the config file options from the
    dev.orangefs.org main page.

7\. '''Test'''

  - Download tarball from www.orangefs.org, extract, configure, make,
    make install, make kmod\_install, and insmod to confirm all is well
    with the new tarball
  - Verify that links to documentation on dev.orangefs.org are good,
    etc.
  - Verify that links on www.orangefs.org are working.

10\. '''Send out a notice to the users' and developers' lists.'''
