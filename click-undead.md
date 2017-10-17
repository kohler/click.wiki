click-undead
============

removes dead code from a Click configuration

SYNOPSIS
--------

**click-undead**
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>options</i>&#93;
&#91;<i>router-file</i>&#93;

DESCRIPTION
-----------

The
**click-undead**
tool speeds up some Click configurations by removing dead code. This
includes&#58;

1. Any
**Null**(n),
**StaticSwitch**(n),
and
**StaticPullSwitch**(n)
elements.    

2. Any elements not reachable from both a
_source element_
and a
_sink element_.
Click packet source elements include
**FromDevice**(n)
and
**InfiniteSource**(n);
packet sink elements include
**ToDump**(n),
**ToDevice**(n),
and
**Discard**(n)
(when it is used as a pull element).    

3. Dead ports on scheduler elements
(<b>RoundRobinSched</b>(n),
**PrioSched**(n),
**StrideSched**(n),
and so on) are removed. These are ports that no packet could ever enter.    

4. Scheduler elements that have only one attached input are redundant, so they
are removed.    

5. Dead ports on tee elements
(<b>Tee</b>(n),
**PullTee**(n))
are removed. These are ports with no packet sink downstream.    

6. Tee elements that have only one attached output are redundant, so they are
removed.


**click-undead**
will not remove any information elements. Connections to removed elements
are rerouted appropriately.

For example,
**click-undead**
will transform this configuration,
<br>  
<pre>   Idle -&gt; Counter -&gt; td1 &#58;&#58; ToDump(a);
   InfiniteSource -&gt; ss &#58;&#58; StaticSwitch(1);
     ss&#91;0&#93; -&gt; ToDump(c);
     ss&#91;1&#93; -&gt; Queue -&gt; rr &#58;&#58; RoundRobinSched;
     Idle -&gt; &#91;1&#93;rr;
     rr -&gt; td2 &#58;&#58; ToDump(b);
</pre>into this configuration&#58;
<br>  
<pre>   InfiniteSource -&gt; Queue -&gt; td2 &#58;&#58; ToDump(b);
</pre>Note that the resulting configuration is not guaranteed to have the same
semantics as the input configuration. Here, for example, the result
configuration does not truncate the files ‘a’ and ‘c’.

The resulting configuration is written to the standard output.

OPTIONS
-------

If any filename argument is a single dash "-",
**click-undead**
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

    Check the configuration only for the
    **click.o**(8)
    Linux kernel module driver.

* **-u**, **--user**

    Check the configuration only for the
    **click**(1)
    user-level driver.

* **-c**, **--config**

    Output only the new configuration, not any archived packages.

* **-V**, **--verbose**

    Print debugging information about the transformation—for example, which
    elements are chosen as sources and sinks.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


SEE ALSO
--------

**click**(1),
**click-install**(1),
**click**(5),
**click.o**(8),
**Discard**(n),
**FromDevice**(n),
**InfiniteSource**(n),
**ToDump**(n),
**ToDevice**(n)

AUTHOR
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
