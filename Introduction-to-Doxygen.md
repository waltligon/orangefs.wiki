## Contents

1. [Introduction to Doxygen](#introduction-to-doxygen)
2. [Documenting Code Entities](#documenting-code-entities)
    1.  [Documenting Files](#documenting-files)
    2. [Documenting Function Arguments](#documenting-function-arguments)
3. [Documenting Modules](#documenting-modules)

## Introduction to Doxygen

OrangeFS uses Doxygen to automatically generate HTML documentation.
Using Doxygen only requires that code be commented in a particular style
in order for documentation to be automatically extracted and formatted.
Doxygen provides multiple methods for marking up comments, but the
OrangeFS project primarily uses one of these methods. See the Doxygen
home page at http://www.stack.nl/~dimitri/doxygen/index.html for a
complete description of its features and capabilities.

### Documenting Code Entities

The primary method for documenting code entities including functions,
variables, structs, macros, etc. is to place a special comment
immediately before the entity as shown here:

```no-highlight
/** This is a brief (one-line) description
*
*  Skip one line, then put a detailed
*  description that is as long as you like
*/
int32_t some_func ()
{
...
}
```

Note that the two asterisks are what identify a comment to doxygen.

#### Documenting Files

The only entity that does not work this way are files. There is no way
to put a comment "before" a file, it must go inside the file, thus we
must used a special command to identify a doxygen document block as
follows:

```no-highlight
/**
*  \file This is the brief description
*
* This is the detailed description
*/
```

Note that any comment that starts with /\** can potentially be picked up
by doxygen. Comments that are really just intended for someone reading
the code should be left with a single asterisk. We normally configure
doxygen to include the source of each function.

#### Documenting Function Arguments

Function arguments are documented using an inline comment started with
"/\**<"

```no-highlight
/** This is a brief (one-line) description
*
*  Skip one line, then put a detailed
*  description that is as long as you like
*/
int32_t another_func (int argument_one,  /**< this is a description of an argument */
		  int argument_two   /**< be sure to document all of the arguments */
		 );
```

### Documenting Modules

The other doxygen feature we used is the ability to group entities into
"modules." A module can be any collection of code entities that form a
logical structure. A good example is the System Interface which consists
of a number of functions, macros, and structs defined in a set of files.
A group (or module) is defined using a \\defgroup command in a special
comment. Multiple entities can be gathered into the group using @{ and
@} as delimiters (again, inside of special comments. For example, the
System Interface module is defined in the include file
include/pvfs2-sysint.h as follows:

```no-highlight
/** \file
*  \defgroup sysint Brief description of the group
*  @{
*/

... /* header file defines are here */

/**
*  @}
*/
```

In cases where the contents of a file are not all part of one group the
delimiters can be used to identify the various entities using the
\\addtogroup command which works just like \\defgroup (but you can only
have one defgroup for a particular group label). Furthermore, in each
source file that makes up the System Interface there is a \\ingroup
command as follows:

```no-highlight
/** \file
*  \ingroup sysint
*/
```

Which defines that file as part of the system interface. Note this can
be used to add any entity such as a function or struct to a group. The
use of groups is an important method for organizing documentation, but
should be used judiciously. There are already a number of groups defined
in the code, and probably should be a few more. On important limitation
is that any given entity will only ultimately be linked to one module,
so the scheme should be thought out clearly before groups are
implemented.

[[Back to Developer Guidelines|Developer Guidelines]]

[[Back to OrangeFS Main Page|Home]]
