click-align
===========

adds required Align elements to a Click configuration

Synopsis
--------

**click-align**
&#91;<i>options</i>&#93;
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>router-file</i>&#93;

Description
-----------

The
**click-align**
tool makes Click router configurations usable on machines that don’t
support unaligned accesses. It reads a router configuration file in the
**click**(5)
language, adds any required
**Align**(n)
elements, and writes the new configuration to the standard output.

Several Click elements, such as
**CheckIPHeader**(n)
and
**ToLinux**(n),
have alignment requirements. The CheckIPHeader element, for example,
expects that the packet begins with an IP header, and that this IP header
is four-byte-aligned. Normally, Click does not guarantee this&#58; elements
cannot know how input packets will be aligned. The
**click-align**
tool first analyzes the router configuration, then inserts
**Align**(n)
elements as required to ensure that packets will be properly aligned. It
also adds an
**AlignmentInfo**(n)
element so elements can figure out what packet alignment they can expect.

The list of alignment requirements is currently built in to the
**click-align**
tool and cannot be changed except by recompilation.

Options
-------

If any filename argument is a single dash "-",
**click-align**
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

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


See Also
--------

**click**(5),
**Align**(n),
**AlignmentInfo**(n)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
