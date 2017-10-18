click-combine
=============

combines two or more Click configurations into one

Synopsis
--------

**click-combine**
&#91;<i>options</i>&#93;
<i>name</i>=<i>file</i> ... &#92;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<i>name1</i>.<i>element1</i>=<i>name2</i>.<i>element2</i> ...

Description
-----------

The
**click-combine**
tool combines two or more Click router configurations into a single
virtual configuration representing the network. Special RouterLink elements
represent links between routers. For example, say there is a
point-to-point link from router A’s eth0 interface to router B’s eth1
interface. Then in the combined configuration, A’s ToDevice(eth0) element
and B’s PollDevice(eth1) element will be replaced with a new RouterLink
element; packets will flow from A to B via the RouterLink element.

Click drivers can’t execute the resulting virtual configuration since the
RouterLink "element class" has no definition. If you want to execute a
combined configuration, edit the configuration to replace the RouterLinks
with real elements representing the relevant link properties. For example,
this definition gives point-to-point links 10&nbsp;microsecond latency and
1&nbsp;MBps bandwidth:


<pre>   elementclass RouterLink { $srcclass, $srcargs, $dstclass, $dstargs |
       input -&gt; LinkUnqueue(10us, 1MBps) -&gt; output
   }
</pre>

You can
edit the combined configuration with tools, which are effectively able to
consider the whole network. For example, they can check cross-router
properties or perform cross-router optimizations. Use the
[<b>click-uncombine</b>](click-uncombine) tool to extract a component router configuration from the combination.

Component routers are identified by name. This name must be a legal Click
identifier (see
[<b>click</b>](Language)) that does not contain a slash. To add a router component named
_N_
whose configuration is in the file
_f_,
supply the option
‘<i>N</i>=<i>f</i>’.
You will generally supply at least two such options.

A link says that packets leaving one router via one element will arrive at
another router via another element. The routers are specified by component
name, and the elements can be specified by element name or by device name.
To connect the
_e1_
element from  router component
_A_
to the
_e2_
element from router component
_B_,
supply the option
‘<i>A</i>.<i>e1</i>=<i>B</i>.<i>e2</i>’.
If
_e1_
is a
[<b>ToDevice</b>](ToDevice) element, then you can use its device name argument instead of its name.
Similarly, if
_e2_
is a
[<b>PollDevice</b>](PollDevice) or
[<b>FromDevice</b>](FromDevice) element, you can use its device name argument instead of its name.

Link options are one-way, so if there is a duplex connection, you will need
to give two arguments: ‘A.eth0=B.eth1 B.eth1=A.eth0’, for example. You can
also support more than two routers sharing a link; for example,
‘A.eth0=B.eth1 A.eth0=C.eth2’.

Options
-------

If any filename argument is a single dash "-",
**click-combine**
will use the standard input or output instead, as appropriate.

* **-o**, **--output** _file_

    Write the output router configuration to
    _file_.
    The default is the standard output.

* **-n**, **--name** _name_

    The next router component will be named
    _name_.
    This option and the
    **--file**
    provide an alternative to the
    <i>name</i>=<i>file</i>
    syntax.

* **-f**, **--file** _file_

    Read a router configuration from
    _file_.
    Together with the
    **--name**
    option, the
    **--file**
    and
    **--expression**
    options provide an alternative to the
    <i>name</i>=<i>file</i>
    syntax.

* **-e**, **--expression** _expr_

    Use
    _expr_,
    a string in the Click language, as the next router configuration.

* **-l**, **--link** _component1_.<i>element1</i>=<i>component2</i>.<i>element2</i>

    Add a link specification as described above.

* **-c**, **--config**

    Output new configuration only (not an archive with extra information).

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


See Also
--------

[<b>click-uncombine</b>](click-uncombine), [<b>click-xform</b>](click-xform), [<b>click</b>](Language), [<b>PollDevice</b>](PollDevice), [<b>FromDevice</b>](FromDevice), [<b>ToDevice</b>](ToDevice)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http://www.pdos.lcs.mit.edu/click/">http://www.pdos.lcs.mit.edu/click/</a>
