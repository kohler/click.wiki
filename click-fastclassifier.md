click-fastclassifier
====================

specializes Classifier code in a Click configuration

SYNOPSIS
--------

**click-fastclassifier**
&#91;<i>options</i>&#93;
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>router-file</i>&#93;

DESCRIPTION
-----------

The
**click-fastclassifier**
tool speeds up a Click configuration by creating fast versions of all its
**Classifier**(n),
**IPClassifier**(n),
and
**IPFilter**(n)
elements. It reads a router configuration file in the
**click**(5)
language and creates specialized C++ source code for each Classifier-like
element. A Classifier is expanded into a series of if statements; for
example, the expansion of ‘Classifier(0/80, -)’ contains something like
this function&#58;


<pre>inline void
FastClassifier&#95;a&#95;ac&#58;&#58;length&#95;unchecked&#95;push(Packet &#42;p)
{
  const unsigned &#42;data = (const unsigned &#42;)(p-&gt;data() - 0);
 step&#95;0&#58;
  if ((data&#91;0&#93; &amp; 255U) == 128U) {
    output(0).push(p);
    return;
  }
  output(1).push(p);
  return;
}
</pre>

After creating the source code,
**click-fastclassifier**
will optionally compile it into dynamically loadable packages. The
Classifier elements in the input configuration are changed to use new
FastClassifier elements, and the resulting configuration, plus source code
and any compiled packages, are combined into an archive and written to the
standard output. You can install such an archive into the
**click.o**(8)
Linux kernel module with
**click-install**(1)&#58;
<br>  
<pre>  % click-fastclassifier -k CONFIGURATION | click-install
</pre>The
**click**(1)
user level driver can read the archives directly.

The
**click-fastclassifier**
transformation can be reversed with the
**--reverse**
option.

OPTIONS
-------

If any filename argument is a single dash "-",
**click-fastclassifier**
will use the standard input or output instead, as appropriate.

* **-f** _file_

* **--file** _file_

    Read the router configuration to transform from
    _file_.
    The default is the standard input.

* **-e** _expr_

* **--expression** _expr_

    Use
    _expr_,
    a string in the Click language, as the router configuration to transform.

* **-o** _file_

* **--output** _file_

    Write the output router configuration to
    _file_.
    The default is the standard output.

* **-k**, **--kernel**

    Generate a dynamically loadable package for the
    **click.o**(8)
    Linux kernel module.

* **-u**, **--user**

    Generate a dynamically loadable package for the
    **click**(1)
    user-level driver.

* **-s**, **--source**

    Output only the source code for the FastClassifier elements.

* **-c**, **--config**

    Output only the new configuration (the one that includes FastClassifiers).

* **-r**, **--reverse**

    Reverse the tranformation. That is, remove any existing FastClassifier
    elements and replace them with equivalent Classifiers.

* **-q**, **--quiet**

    Compile code quietly (without echoing commands or top-level warnings).

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


SEE ALSO
--------

**click**(1),
**click-devirtualize**(1),
**click-install**(1),
**click**(5),
**click.o**(8),
**Classifier**(n),
**IPClassifier**(n),
**IPFilter**(n)

AUTHOR
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
