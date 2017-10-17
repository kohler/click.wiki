click-devirtualize
==================

removes virtual function calls from a Click configuration

Synopsis
--------

**click-devirtualize**
&#91;<i>options</i>&#93;
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>router-file</i>&#93;

Description
-----------

The
**click-devirtualize**
tool speeds up a Click configuration by removing virtual function calls
from its elements. It reads a router configuration file in the
[<b>click</b>](Language) language and creates specialized C++ source code for each element. The
virtual function calls in this specialized C++ code are replaced with
direct function calls to other elements in the configuration.

After creating the source code,
**click-devirtualize**
will optionally compile it into dynamically loadable packages. The elements
in the input configuration are changed to use new, specially generated
element classes, and the resulting configuration, plus source code and any
compiled packages, are combined into an archive and written to the standard
output. You can install such an archive into the
[<b>click.o</b>](Linuxmodule) Linux kernel module with
[<b>click-install</b>](click-install): <br>  
<pre>  % click-devirtualize -k CONFIGURATION | click-install
</pre>The
[<b>click</b>](Userlevel) user level driver can read the archives directly.

The
**click-devirtualize**
transformation can be reversed with the
**--reverse**
option.

Options
-------

If any filename argument is a single dash "-",
**click-devirtualize**
will use the standard input or output instead, as appropriate.

* **-f** _file_

* **--file** _file_

    Read the router configuration to transform from
    _file_.
    The default is the standard input.

* **-e** _expr_

* **--expr** _expr_

    Use
    _expr_,
    a string in the Click language, as the router configuration to transform.

* **-o** _file_

* **--output** _file_

    Write the output router configuration to
    _file_.
    The default is the standard output.

* **-l**, **--linuxmodule**

    Generate a dynamically loadable package for the
    [<b>click.o</b>](Linuxmodule) Linux kernel module.

* **-u**, **--userlevel**

    Generate a dynamically loadable package for the
    [<b>click</b>](Userlevel) user-level driver.

* **-s**, **--source**

    Output only the specialized element class source code.

* **-c**, **--config**

    Output only the new configuration (the one that includes specialized
    elements).

* **-r**, **--reverse**

    Reverse the tranformation. That is, change any existing devirtualized
    element classes into the equivalent normal elements.

* **-n** _class_

* **--no-devirtualize** _class_

    Do not devirtualize elements whose element class is
    _class_.
    Such elements will continue using normal source code.

* **-i** _file_

* **--instructions** _file_

    Read devirtualization instructions from
    _file_.
    This file can contain any number of lines. Comments start with ‘&#35;’;
    non-blank, non-comment lines should have devirtualization directives. There
    is currently one directive: "noclass
    _class1 class2_..."
    is equivalent to several ‘--no-devirtualize
    <i>class</i>i’
    options.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


See Also
--------

[<b>click</b>](Userlevel), [<b>click-install</b>](click-install), [<b>click</b>](Language), [<b>click.o</b>](Linuxmodule)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http://www.pdos.lcs.mit.edu/click/">http://www.pdos.lcs.mit.edu/click/</a>
