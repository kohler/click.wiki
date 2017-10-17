click-uncombine
===============

separates a component from a combined Click configuration

Synopsis
--------

**click-uncombine**
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>options</i>&#93;
&#91;<i>router-file</i> &#91;<i>component</i>&#93;&#93;

Description
-----------

The
**click-uncombine**
tool reads a combined router configuration created by
[<b>click-combine</b>](click-combine) and outputs one of its components. The chosen component is specified by its
name, as originally specified to
[<b>click-combine</b>](click-combine).

Options
-------

If any filename argument is a single dash "-",
**click-uncombine**
will use the standard input or output instead, as appropriate. You can give
one or two non-option arguments; the first is the router file and the
second, the component name.

* **-f** _file_

* **--file** _file_

    Read the combined router configuration from
    _file_.
    The default is the standard input.

* **-n** _name_

* **--name** _name_

    Output the router component named
    _name_.

* **-o** _file_

* **--output** _file_

    Write the output router configuration to
    _file_.
    The default is the standard output.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


See Also
--------

[<b>click-combine</b>](click-combine), [<b>click</b>](Language)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http://www.pdos.lcs.mit.edu/click/">http://www.pdos.lcs.mit.edu/click/</a>
