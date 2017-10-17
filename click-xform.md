click-xform
===========

pattern-based Click configuration optimizer

Synopsis
--------

**click-xform**
&#91;<i>options</i>&#93;
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>router-file</i> &#91;<i>pattern-files</i>...&#93;&#93;

Description
-----------

The
**click-xform**
tool is a Click router configuration optimizer. It reads files giving Click
configuration patterns and their replacements, and a router configuration
file. Then it replaces pattern matches in the configuration until none
remain and writes the new configuration to the standard output.

Pattern files use the Click language (see
**click**(5)).
They contain pairs of ‘elementclass’ definitions, where each pair consists
of one pattern text and one replacement text. The replacement for a pattern
named
‘<i>X</i>’
must be named
‘<i>X</i>&#95;Replacement’.
This example pattern file replaces all Queues with Queue-Shaper
combinations&#58;

> 
> <pre>elementclass QueuePattern {
>   input -&gt; Queue -&gt; output;
> }
> elementclass QueuePattern&#95;Replacement {
>   input -&gt; Queue -&gt; Shaper(200) -&gt; output;
> }
> </pre>


A pattern text can contain an arbitrary number of elements, and an
arbitrary number of input and output ports. Basically, a pattern matches a
fragment of a router configuration when they have the same number of
elements; their element classes match; all of the pattern’s connections are
duplicated in the fragment; and any connections into or out of the fragment
correspond to connections to or from the pattern’s input and output ports.
The formal definition of matching is given below.

Any configuration strings in the pattern must match the configuration
strings in the configuration subset. The pattern can use variables, which
look like ‘$&#91;letters, numbers and underscores&#93;’, to match a set of
configuration strings; except for variables, the strings must match
verbatim. A variable matches a single configuration argument. The same
variable can be used multiple times in a pattern; if so, then it must match
the same text on each occurrence. If a variable is used in the
replacement’s configuration strings, then when a replacement is made, the
text that matched in the pattern will be inserted instead. For example,
applying this pattern

> 
> <pre>elementclass Meters {
>   input -&gt; Meter($a)
>         -&gt; Shaper($b) -&gt; output;
> }
> elementclass Meters&#95;Replacement {
>   input -&gt; Meter($b)
>         -&gt; SlowShaper($a) -&gt; output;
> }
> </pre>

to this configuration

> 
> <pre>... -&gt; Meter(1000) -&gt; Shaper(2000) -&gt; ...
> </pre>

will create this result&#58;

> 
> <pre>... -&gt; Meter(2000) -&gt; SlowShaper(1000) -&gt; ...
> </pre>


The optimizer will not apply the same pattern to a configuration subset
twice in succession. Specifically, every replacement element is marked with
the pattern that generated it; a pattern will not match a configuration
fragment if every element in that fragment came from that pattern. Thus, a
pattern like the QueuePattern above won’t cause an infinite loop. You can
still cause an infinite loop, if you’d like, by having two patterns that
match the same text&#58;

> 
> <pre>elementclass Evil1 {
>   input -&gt; Queue -&gt; output;
> }
> elementclass Evil1&#95;Replacement {
>   input -&gt; Queue -&gt; output;
> }
> elementclass Evil2 {
>   input -&gt; Queue -&gt; output;
> }
> elementclass Evil2&#95;Replacement {
>   input -&gt; Queue -&gt; output;
> }
> </pre>

This collection of patterns will make the optimizer run forever on any
configuration that has a Queue.

The
**click-xform**
transformation can be reversed with the
**--reverse**
option.

Options
-------

If any filename argument is a single dash "-",
**click-xform**
will use the standard input or output instead, as appropriate.

* **-p** _file_

* **--patterns** _file_

    Read patterns and replacements from
    _file_.
    You can give any number of these options.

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

* **-r**, **--reverse**

    Apply the patterns in reverse. That is, replace occurrences of the
    replacement texts with the corresponding pattern texts.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


Formal Definition Of Matching
-----------------------------

A pattern
_P_
matches a subset
_S_
of the configuration’s elements if the following conditions hold&#58;

1. There is a one-to-one mapping
_map_
from
_P_
to
_S_
that respects element classes (that is, if an element
_p_ in _P_
has class
_K_,
then
map(<i>p</i>) also has class <i>K</i>).    

2. The configuration strings match, possibly by using a consistent variable
assignment.    

3. For every connection
‘<i>p1</i> &#91;<i>x</i>&#93; -&gt; &#91;<i>y</i>&#93; _p2_’
in the pattern
_P_,
there exists a connection
‘map(<i>p1</i>) &#91;<i>x</i>&#93; -&gt; &#91;<i>y</i>&#93; map(<i>p2</i>)’
in the configuration subset
_S_.    

4. For every connection
‘<i>c1</i> &#91;<i>x</i>&#93; -&gt; &#91;<i>y</i>&#93; _c2_’
in the configuration, one of four conditions hold&#58;    


5. The connection is wholly outside the subset
_S_.
(That is,
_c1_ is not in _S_
and
_c2_ is not in _S_.)    

6. The connection is inside the subset, and corresponds to a connection in the
pattern. (That is,
_c1_ is in _S_,
_c2_ is in _S_,
and
_P_
has a connection
‘map-1(<i>c1</i>) &#91;<i>x</i>&#93; -&gt; &#91;<i>y</i>&#93; map-1(<i>c2</i>)’.)    

7. The connection goes into the subset, and corresponds to an input port in
the pattern. (That is,
_c1_ is not in _S_
but
_c2_ is in _S_,
and there exists an input port number
_i_
so that
_P_
has a connection
‘input &#91;<i>i</i>&#93; -&gt; &#91;<i>y</i>&#93; map-1(<i>c2</i>)’,
and for every connection in the pattern
‘input &#91;<i>i</i>&#93; -&gt; &#91;<i>z</i>&#93; _q_’,
there is a connection in the configuration
‘<i>c1</i> &#91;<i>x</i>&#93; -&gt; &#91;<i>z</i>&#93; map(<i>q</i>)’.)    

8. The connection goes out of the subset, and corresponds to an output port in
the pattern. (That is,
_c1_ is in _S_
but
_c2_ is not in _S_,
and there exists an output port number
_o_
so that
_P_
has a connection
‘map-1(<i>c1</i>) &#91;<i>x</i>&#93; -&gt; &#91;<i>o</i>&#93; output’,
and for every connection in the pattern
‘<i>q</i> &#91;<i>z</i>&#93; -&gt; &#91;<i>o</i>&#93; output’,
there is a connection in the configuration
‘map(<i>q</i>) &#91;<i>z</i>&#93; -&gt; &#91;<i>y</i>&#93; _c2_’.)    


See Also
--------

**click**(5)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
