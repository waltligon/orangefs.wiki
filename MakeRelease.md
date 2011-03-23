# How to Make an OrangeFS Release

1\. '''Create branch in CVS'''

  - Prerequisites
  - write access to CVS
  - identified the branch/code base for the release

<!-- end list -->

  - Steps
  - create a branch in CVS based on the code base that the release
    should be based on. Usually, this is the current Orange-Branch. You
    do not require a working copy to perform this step. You can do this
    using: [BR](BR) ''cvs rtag -b -r Orange-Branch
    orangefs-2-8-3-20110323 pvfs2''

The branch name should be of the format''
orangefs-\<major\>-\<minor\>-\<sub\>-\<release date\>'',
\<release-date\> should be in format ''YYYYMMDD''

2\. '''Update files in the release branch'''

  - Prerequisites
  - A working copy of the release branch created in the first step

<!-- end list -->

  - Steps
  - Update ''configure.in'' to a release configuration by:
  - Commenting out ''PVFS2\_VERSION\_PRE''
  - Changing ''PVFS2\_VERSION\_MAJOR'', ''PVFS2\_VERSION\_MINOR'', or
    ''PVFS2\_VERSION\_SUB'' if needed
  - Un-commenting ''PVFS2\_VERSION\_RELEASE'' and setting it to the
    appropriate value (e.g.
    ''PVFS2\_VERSION\_RELEASE=orangefs-20110320'')
  - Change ''PVFS2\_VERSION'' to end in ''PVFS2\_VERSION\_RELEASE''
    instead of ''PVFS2\_VERSION\_PRE'' (e.g.
    ''PVFS2\_VERSION=$PVFS2\_VERSION\_MAJOR.$PVFS2\_VERSION\_MINOR.$PVFS2\_VERSION\_SUB-$PVFS2\_VERSION\_RELEASE'')
  - Run ''./prepare'' from the working copy. '''Note:''' This must be a
    version autoconf newer than 2.59 or the generated files will be
    incorrect. Version 2.65 of autoconf works, not sure on the minimum
    acceptable version.
  - Update ChangeLog to include descriptions of updates between the last
    release and the new release.
  - Commit changes to the release branch

3\. '''Commit updated files to the release branch'''

  - Prerequisites

<!-- end list -->

  - Steps

4\. '''Create tarball of release branch'''

  - Prerequisites

<!-- end list -->

  - Steps

5\. '''Post tarball to website'''

  - Prerequisites

<!-- end list -->

  - Steps
