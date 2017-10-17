click-mkmindriver
=================

generates a build environment for a minimal Click driver

Synopsis
--------

**click-mkmindriver**
-p _packagename_
&#91;<i>options</i>&#93; &#92;
&#91;<i>param</i>=<i>value</i> ...&#93;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#91;<i>router-files...</i>&#93;

Description
-----------

The
**click-mkmindriver**
tool generates a build environment for a minimal Click driver—that is, a
driver containing only the elements necessary to run the configurations in
the
_router-files_.
You must supply a name for the driver,
_packagename_.
Running
‘make MINDRIVER=<i>packagename</i>’
will create either a user-level driver named
‘<i>packagename</i>click’,
or a Linux kernel module named
‘<i>packagename</i>click.o’.
Run
**click-mkmindriver**
from the respective Click build directory, or supply a relevant
**--directory**
option.

Sometimes one element depends weakly on another, especially for parsing.
For instance, the
[<b>IPEncap</b>](IPEncap) element can take advantage of protocol names supplied by the
[<b>IPNameInfo</b>](IPNameInfo) class; if IPNameInfo is not available, IPEncap will still work, it just
won’t be able to parse protocol names.
**Click-mkmindriver**
does not include weakly dependent elements automatically, so you must
supply them explicitly with
**-E**
options if you want them.  Common examples include IPNameInfo and
IPFieldInfo.  If a configuration fails to parse, try including these
elements.

Options
-------

If any filename argument is a single dash "-",
**click-mkmindriver**
will use the standard input or output instead, as appropriate.

* **-p** _packagename_

* **--package** _packagename_

    Specifies the package name.

* **-f** _file_

* **--file** _file_

    Read a router configuration from
    _file_.

* **-e** _expr_

* **--expression** _expr_

    Use
    _expr_,
    a string in the Click language, as a router configuration.

* **-a**, **--all**

    Include every primitive element class, even those in compound elements that
    are not themselves used, in the following router configurations. This is
    useful to add support for
    [<b>click-xform</b>](click-xform), for example.

* **-l**, **--linuxmodule**

    Output a build environment for a Linux kernel module driver.

* **-u**, **--userlevel**

    Output a build environment for a user-level driver. This is the default.

* **-d** _dir_

* **--directory** _dir_

    Write output file ‘elements&#95;<i>packagename</i>.conf’ to the directory
    _dir_.
    This directory must already contain a normal build environment for the
    Click Linux module or user-level driver. (The driver required depends on
    the
    **-k**
    and
    **-u**
    options.) The default directory is ‘.’.

* **-E** _elts_

* **--elements** _elts_

    Include the element classes
    _elts_,
    a space-separated list of element class names.
    **Click-mkmindriver**
    will also read a router configuration, but see
    **--no-file**
    below.

* **--no-extras**

    Do not add optional, but useful, element classes by default.  Currently,
    these classes are
    [<b>Align</b>](Align) and
    [<b>IPNameInfo</b>](IPNameInfo).  If a configuration or option explicitly requires one of these classes, it
    will of course be included.

* **-V**, **--verbose**

    Print verbose progress information to standard error.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


See Also
--------

[<b>click</b>](Userlevel), [<b>click.o</b>](Linuxmodule)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http://www.read.seas.harvard.edu">http://www.read.seas.harvard.edu</a>
