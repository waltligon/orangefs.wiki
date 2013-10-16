# OrangeFS Projects

This is a dynamic list of projects recently conducted, currently under
way, and/or planned for the near future. Each project page describes the
project, technical issues involved, and progress. This is both a place
for developers to share ideas and users to both learn about developments
to come and provide input. To suggest a post on the developer's list or
email one of the developers.

## Current Projects

These projects are currently in development. These pages describe the
motivation behind the project, and highlight some of the design issues
as they are encountered. It is hoped these will also serve as a basis
for documenting the development effort and producing future detailed
documentation.

  - \[wiki:"Server to server communication"\]
  - \[wiki:"Access control"\]
  - \[wiki:"Distributed directories"\]
  - \[wiki:"Data mirroring - on immutable"\]
  - \[wiki:"Metadata mirroring and migration"\]
  - \[wiki:"Searchable metadata"\]
  - \[wiki:"Distributed server-supported data indexing"\]
  - \[wiki:"High performance user interface"\]
  - \[wiki:"Log users accessing each server"\]
  - \[wiki:"Support for remove and list extended attributes"\]
  - \[wiki:"Shared client cache - D, N, and/or A"\]
  - \[wiki:"aio/lio for direct interface"\]
  - \[wiki:"Automated testing system"\]

## Project Ideas

These are ideas that are not yet being actively developed but are, for
the most part, of particular interest to the OrangeFS community. These
may serve as a basis for graduate student research, summer intern
projects and future efforts of the OrangeFS development team. We invite
discussion on any of these projects.

Features and Performance

  - \[wiki:"Atomic operations on attributes"\]
  - \[wiki:"Gather/Scatter Broadcast/Reduce"\]
  - Plug-ins
  - State Machine Plug-ins
  - Event Plug-ins
  - Audit, MD5 Hash on File create, counters

<!-- end list -->

  - Background Tasks
  - \[wiki:"Directory Level Quotas"\]
  - Delete Issues
  - \[wiki:"Improved fsck and related tools"\]
  - \[wiki:"Async delete"\] - requires Atomic Ops
  - \[wiki:"Hard link support"\] -req atomic
  - \[wiki:"Server request to manage deleting open files"\] -req atomic

<!-- end list -->

  - \[wiki:"Improved monitoring and management tools"\]

<!-- end list -->

  - \[wiki:"Develop complete set of file utilities"\]
  - \[wiki:"Modify cp and any related commands to keep attributes with a
    file"\]
  - \[wiki:"Modify tar to improve performance - readdirplus?,
    rd/wr/create problem"\]
  - \[wiki:"Modify ls to use readdirplus, default unsorted - other
    improvements?"\]
  - \[wiki:"File Views"\]
  - \[wiki:"readdirplus"\]
  - \[wiki:"tunable ucache"\]
  - \[wiki:"Restore multi-lookup in security enhanced code"\]
  - \[wiki:"Subfiles"\]

<!-- end list -->

  - Permissions
  - \[wiki:"Add support for sticky bit"\]
  - \[wiki:"Test and improve ACL support"\]

<!-- end list -->

  - \[wiki:"Enhanced mmap support"\]
  - \[wiki:"Add default layout to configuration and directories"\]
  - \[wiki:"java client/interface"\] for easy integration with Hadoop MR
  - \[wiki:"Node.JS shim for Client"\] for easy server side javascript
    integration

<!-- end list -->

  - \[wiki:"Direct byte-stream implementation"\]
  - \[wiki:"Stuffed file implementation"\]
  - \[wiki:"Client side flash"\]

<!-- end list -->

  - \[wiki:"Provenance"\]
  - \[wiki:"Attribute based search"\]

Code Improvement

  - \[wiki:"Memory management framework (gFramework)"\]
  - \[wiki:"Protocol Definition Language"\]
  - \[wiki:"Remove asserts/add error handling"\]
  - \[wiki:"Real-time logging for debugging"\]
  - \[wiki:"Improved threading (BMI, metaops, client)\]
  - \[wiki:"Add ability to fork clients"\] - use pthread\_atfork()
  - \[wiki:"Compare readdirplus's way of gathering data size information
    against tree logic. Modify readdirplus, if tree logic is faster"\]

\[wiki:"WikiStart" Back to OrangeFS page\]
