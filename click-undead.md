click-undead
============

removes dead code from a Click configuration

Synopsis
--------

**click-undead**
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>options</i>&#93;
&#91;<i>router-file</i>&#93;

Description
-----------

The
**click-undead**
tool speeds up some Click configurations by removing dead code. This
includes:

1. Any
[<b>Null</b>](Null), [<b>StaticSwitch</b>](StaticSwitch), and
[<b>StaticPullSwitch</b>](StaticPullSwitch) elements.    

2. Any elements not reachable from both a
_source element_
and a
_sink element_.
Click packet source elements include
[<b>FromDevice</b>](FromDevice) and
[<b>InfiniteSource</b>](InfiniteSource); packet sink elements include
[<b>ToDump</b>](ToDump), [<b>ToDevice</b>](ToDevice), and
[<b>Discard</b>](Discard) (when it is used as a pull element).    

3. Dead ports on scheduler elements
([<b>RoundRobinSched</b>](RoundRobinSched), [<b>PrioSched</b>](PrioSched), [<b>StrideSched</b>](StrideSched), and so on) are removed. These are ports that no packet could ever enter.    

4. Scheduler elements that have only one attached input are redundant, so they
are removed.    

5. Dead ports on tee elements
([<b>Tee</b>](Tee), [<b>PullTee</b>](PullTee)) are removed. These are ports with no packet sink downstream.    

6. Tee elements that have only one attached output are redundant, so they are
removed.


**click-undead**
will not remove any information elements. Connections to removed elements
are rerouted appropriately.

For example,
**click-undead**
will transform this configuration,
<br>  
<pre>   Idle -&gt; Counter -&gt; td1 :: ToDump(a);
   InfiniteSource -&gt; ss :: StaticSwitch(1);
     ss&#91;0&#93; -&gt; ToDump(c);
     ss&#91;1&#93; -&gt; Queue -&gt; rr :: RoundRobinSched;
     Idle -&gt; &#91;1&#93;rr;
     rr -&gt; td2 :: ToDump(b);
</pre>into this configuration:
<br>  
<pre>   InfiniteSource -&gt; Queue -&gt; td2 :: ToDump(b);
</pre>Note that the resulting configuration is not guaranteed to have the same
semantics as the input configuration. Here, for example, the result
configuration does not truncate the files ‘a’ and ‘c’.

The resulting configuration is written to the standard output.

Options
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
    [<b>click.o</b>](Linuxmodule) Linux kernel module driver.

* **-u**, **--user**

    Check the configuration only for the
    [<b>click</b>](Userlevel) user-level driver.

* **-c**, **--config**

    Output only the new configuration, not any archived packages.

* **-V**, **--verbose**

    Print debugging information about the transformation—for example, which
    elements are chosen as sources and sinks.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


See Also
--------

[<b>click</b>](Userlevel), [<b>click-install</b>](click-install), [<b>click</b>](Language), [<b>click.o</b>](Linuxmodule), [<b>Discard</b>](Discard), [<b>FromDevice</b>](FromDevice), [<b>InfiniteSource</b>](InfiniteSource), [<b>ToDump</b>](ToDump), [<b>ToDevice</b>](ToDevice)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http://www.pdos.lcs.mit.edu/click/">http://www.pdos.lcs.mit.edu/click/</a>
