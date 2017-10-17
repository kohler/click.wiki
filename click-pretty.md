click-pretty
============

pretty-prints a Click configuration in HTML

Synopsis
--------

**click-pretty**
&#91;<i>options</i>, <i>param</i>=<i>value</i> ...&#93;
&#91;<i>routerfile</i>&#93;
&gt; _output_.html  
**click-pretty**
**--dot**
&#91;...&#93;
&#91;<i>routerfile</i>&#92;&#93;
| **dot** -Tpng
&gt; _output_.png

Description
-----------

The
**click-pretty**
tool pretty-prints Click configurations into HTML files, including syntax
highlighting and optional indexes; or, optionally, it can output a graph
definition suitable for passing to
**dot**(1).
**Click-pretty**
reads a router configuration and, optionally, an HTML-like template file,
replaces special tags in the template with HTML code derived from the
configuration, and writes the result to the standard output.

Html Templates
--------------

**Click-pretty**’s
output is based on a template file that contains special HTML-like tags
that start with a tilde "&#126;".  You can specify your own template or rely on
a built-in default.  HTML output is created simply by expanding the
template.  In
**--dot**
mode, graph labels are created by expanding a (smaller) template once per
element.

### The config Tag

The
<b>&lt;&#126;config&gt;</b>
tag expands to a pretty-printed version of the router configuration.
Various features in the configuration are highlighted with HTML
<b>&lt;span class=xxx&gt;</b>
tags; the class differs from feature to feature, so you can affect the
output with CSS. The classes are&#58;


* **c-cmt**

    Comments.

* **c-kw**

    Keywords.

* **c-cfg**

    Configuration strings.

* **c-cd**

    Element class declarations.

* **c-ed**

    Element declarations.

* **c-err**

    Configuration errors.


Other features of the output include&#58;

1. Anchors marking element declarations and element class declarations. For
example, the tag
<b>&lt;a name=’e-X’&gt;</b>
encloses the declaration of an element named
**X**.    

2. A
**span title**
attribute encloses every element reference, giving that element’s
declaration. Thus, a user can find out what class an element has by
hovering their mouse over a reference to it.    

3. Similarly,
<b>span title</b>s
explain configuration errors in more detail.    

4. Element class names are linked to element class declarations, for compound
elements, or, optionally, to Web documentation, for primitive element
classes. See the
**-u**
option, below.


### The elements Tag

The
<b>&lt;&#126;elements&gt;</b>
tag expands to an alphabetical list of the elements and/or element classes
used in the router configuration. The
**entry**
attribute determines how elements are rendered;
**typeentry**
does the same for classes. Inside these attributes, subtags like
<b>&lt;&#126;name&gt;</b>,
<b>&lt;&#126;type&gt;</b>,
and
<b>&lt;&#126;inputs&gt;</b>
expand to information about the relevant element or type. For example, this
<b>&lt;&#126;elements&gt;</b>
tag expands to a comma-separated list of the configuration’s elements&#58;
<br>

> 
> <pre>&lt;&#126;elements entry="&lt;&#126;name&gt;" sep=", "&gt;
> </pre>


This one expands to an unordered list of declarations, with element names
and type names linked to relevant declarations in the configuration&#58;
<br>

> 
> <pre>&lt;ul&gt;
> &lt;&#126;elements entry="&lt;li&gt;&lt;&#126;name link&gt; &#58;&#58; &lt;&#126;type link&gt;&lt;/li&gt;"&gt;
> &lt;/ul&gt;
> </pre>


### elements Tag Attributes


* <b>entry</b>=<i>text</i>

    Sets the text used for each element in the configuration. If this attribute
    is absent, the
    <b>&lt;&#126;element&gt;</b>
    tag’s expansion will not mention elements.

* <b>typeentry</b>=<i>text</i>

    Sets the text used for each element type used by the configuration. If this
    attribute is absent, the
    <b>&lt;&#126;element&gt;</b>
    tag’s expansion will not mention element types.

* <b>sep</b>=<i>text</i>

    Sets the text used to separate entries in the expansion.

* <b>column</b>=<i>which</i>/<i>count</i>

    If present,
    _count_
    should be a number greater than 1, and
    _which_
    should be between 1 and
    _count_.
    The
    <b>&lt;&#126;element&gt;</b>
    tag is expanded, then broken into
    _count_
    columns at entry boundaries. Only the
    <i>which</i>th
    column is printed.

* <b>configlink</b>=<i>text</i>

    See the
    <b>&lt;&#126;configlink&gt;</b>
    subtag below.

* <b>typeref</b>=<i>text</i>

    See the
    <b>&lt;&#126;typerefs&gt;</b>
    subtag below.

* <b>inputentry</b>=<i>text</i>, <b>noinputentry</b>=<i>text</i>

    See the
    <b>&lt;&#126;inputs&gt;</b>
    subtag below.

* <b>outputentry</b>=<i>text</i>, <b>nooutputentry</b>=<i>text</i>

    See the
    <b>&lt;&#126;outputs&gt;</b>
    subtag below.

* <b>inputconnection</b>=<i>text</i>, <b>noinputconnection</b>=<i>text</i>

    See the
    <b>&lt;&#126;inputconnections&gt;</b>
    subtag below.

* <b>outputconnection</b>=<i>text</i>, <b>nooutputconnection</b>=<i>text</i>

    See the
    <b>&lt;&#126;outputconnections&gt;</b>
    subtag below.


### Element-Specific Tags

In HTML mode, these tags apply within
<b>&lt;&#126;elements&gt;</b>
entries and type entries.  In
**--dot**
mode, only element-specific tags are meaningful, since the template is
instantiated once per element.

* <b>&lt;&#126;name &#91;link</b>=<i>link</i><b>&#93;&gt;</b>

    Expands to the current element’s name. When the
    **link**
    attribute is present, the name is contained in a link pointing at the
    declaration site within the router configuration or, when
    _link_
    equals "type", the element class’s Web documentation.

* <b>&lt;&#126;anonymous&gt;</b>

    Expands to "yes" if the current element was originally anonymous, and to
    nothing if it was not.  Generally useful as a
    **test**
    attribute in
    <b>&lt;&#126;if&gt;</b>.

* <b>&lt;&#126;type &#91;link&#93;&gt;</b>

    Expands to the current element type’s name, or the current element’s
    type-name. When the
    **link**
    attribute is present, the name is contained in a link pointing at the
    the element class’s Web documentation.

* <b>&lt;&#126;config &#91;limit</b>=<i>limit</i><b>&#93; &#91;parens&#93;&gt;</b>

    Elements only. Expands to the current element’s configuration string. The
    result contains at most _limit_ characters; if the configuration string
    was longer,
    **click-pretty**
    prints its first _limit_ characters, followed by an ellipsis. If
    **parens**
    was supplied, non-empty configuration strings are enclosed in parentheses.

* <b>&lt;&#126;configlink &#91;text</b>=<i>text</i><b>&#93;&gt;</b>

    Elements only. Expands to a link to the element’s declaration in the router
    configuration. The
    **text**
    attribute gives the link text; it defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **configlink**
    attribute.

* <b>&lt;&#126;typerefs &#91;entry</b>=<i>text</i><b>&#93; &#91;sep</b>=<i>sep</i><b>&#93;&gt;</b>

    Expands to an alphabetical list of elements in the configuration that have
    the current element type, separated by _sep_. The
    **entry**
    attribute specifies how to render each element; it defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **typeref**
    attribute.

* <b>&lt;&#126;ninputs &#91;english&#93;&gt;</b>

    Elements only. Expands to the current element’s number of input ports. If
    **english**
    was supplied, either "input" or "inputs" follows the number.

* <b>&lt;&#126;outputs &#91;english&#93;&gt;</b>

    Elements only. Expands to the current element’s number of output ports. If
    **english**
    was supplied, either "input" or "inputs" follows the number.

* <b>&lt;&#126;inputs &#91;entry</b>=<i>text</i><b>&#93; &#91;noentry</b>=<i>text</i><b>&#93; &#91;sep</b>=<i>sep</i><b>&#93;&gt;</b>

    Elements only. Expands to a list of the element’s input ports. The
    **entry**
    attribute specifies how to render each port; it defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **inputentry**
    attribute. If the element has no input ports, the
    **noentry**
    attribute is used instead, which defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **noinputentry**
    attribute.

* <b>&lt;&#126;outputs &#91;entry</b>=<i>text</i><b>&#93; &#91;noentry</b>=<i>text</i><b>&#93; &#91;sep</b>=<i>sep</i><b>&#93;&gt;</b>

    Elements only. Expands to a list of the element’s output ports. The
    **entry**
    attribute specifies how to render each port; it defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **outputentry**
    attribute. If the element has no output ports, the
    **noentry**
    attribute is used instead, which defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **nooutputentry**
    attribute.

* <b>&lt;&#126;if test</b>=<i>text</i> <b>&#91;then</b>=<i>text</i><b>&#93; &#91;else</b>=<i>text</i><b>&#93; &#91;eq</b>=<i>text</i><b>&#93;</b>

* <b><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt>&#91;ne</b>=<i>text</i><b>&#93; &#91;gt</b>=<i>text</i><b>&#93; &#91;lt</b>=<i>text</i><b>&#93; &#91;ge</b>=<i>text</i><b>&#93; &#91;le</b>=<i>text</i><b>&#93;&gt;</b>

    Silently expands the
    **test**
    attribute, then makes a comparison. If that comparison is true, expands the
    **then**
    attribute; otherwise, expands the
    **else**
    attribute. The comparison depends on which of the other attributes is
    present. When
    **eq**
    is supplied, the comparison is true if
    **test**’s
    expansion equals
    **eq**’s
    expansion.
    **ne**
    checks for inequality.
    The
    **gt**,
    **lt**,
    **ge**,
    and
    **le**
    attributes compare strings (or integers) in alphabetical (or numeric)
    sorting order. A
    **gt**
    comparison is true when
    **test**’s
    expansion is greater than
    **gt**’s
    expansion; similarly,
    **lt**
    checks for less than,
    **ge**
    for greater-than-or-equal-to, and
    **le**
    for less-than-or-equal-to. If none of these attributes are present, the
    test is true if
    **test**
    expands to a nonempty string.


### Port-Specific Subtags

These subtags apply only within
<b>&lt;&#126;inputs&gt;</b>
and
<b>&lt;&#126;outputs&gt;</b>
entries.

* <b>&lt;&#126;port&gt;</b>

    Expands to the current port number.

* <b>&lt;&#126;processing&gt;</b>

    Expands to the current port’s processing value&#58; either "push", "pull", or
    (rarely) "agnostic".

* <b>&lt;&#126;inputconnections &#91;entry</b>=<i>text</i><b>&#93; &#91;noentry</b>=<i>text</i><b>&#93; &#91;sep</b>=<i>sep</i><b>&#93;&gt;</b>

    Expands to a list of the output ports to which this input port is
    connected. List entries are separated by _sep_. The
    **entry**
    attribute specifies how to render each port; it defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **inputconnection**
    attribute. If the port is not connected to anything, the
    **noentry**
    attribute is used instead, which defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **noinputconnection**
    attribute.

* <b>&lt;&#126;outputconnections &#91;entry</b>=<i>text</i><b>&#93; &#91;noentry</b>=<i>text</i><b>&#93; &#91;sep</b>=<i>sep</i><b>&#93;&gt;</b>

    Expands to a list of the input ports to which this output port is
    connected. List entries are separated by _sep_. The
    **entry**
    attribute specifies how to render each port; it defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **outputconnection**
    attribute. If the port is not connected to anything, the
    **noentry**
    attribute is used instead, which defaults to the
    <b>&lt;&#126;elements&gt;</b>
    tag’s
    **nooutputconnection**
    attribute.


### Examples

The default
**--dot**
template is the following, which produces a string like "NAME &#58;&#58; TYPE" for
named elements and a string like "TYPE" for anonymous elements&#58;

<pre>    &lt;&#126;if test="&lt;&#126;anonymous&gt;" then="&lt;&#126;type&gt;" else="&lt;&#126;name&gt; &#58;&#58; &lt;&#126;type&gt;"&gt;
</pre>

To produce the name unconditionally, try the following template&#58;

<pre>    &lt;&#126;name&gt; &#58;&#58; &lt;&#126;type&gt;
</pre>which you might specify using a
**--template-text**
option, as follows&#58;

<pre>    **click-pretty** **--dot** **-T** "&lt;&#126;name&gt; &#58;&#58; &lt;&#126;type&gt;" ...
</pre>

To produce just the name&#58;

<pre>    **click-pretty** **--dot** **-T** "&lt;&#126;name&gt;" ...
</pre>

To produce just the type&#58;

<pre>    **click-pretty** **--dot** **-T** "&lt;&#126;type&gt;" ...
</pre>

Options
-------

If any filename argument is a single dash "-",
**click-align**
will use the standard input or output instead, as appropriate.

* **-f** _file_

* **--file** _file_

    Read the router configuration from
    _file_.
    The default is the standard input.

* **-e** _expr_

* **--expression** _expr_

    Use
    _expr_,
    a string in the Click language, as the router configuration.

* **-o** _file_

* **--output** _file_

    Write HTML output to
    _file_.
    The default is the standard output.

* **-t** _file_

* **--template** _file_

    Use
    _file_
    as the HTML template. If no template is specified,
    **click-pretty**
    will use a built-in default.

* **-T** _text_

* **--template-text** _text_

    Use
    _text_
    as the HTML (or graph) template. If no template is specified,
    **click-pretty**
    will use a built-in default.

* <b>-d</b><i>name</i>=<i>text</i>

* **--define** <i>name</i>=<i>text</i>

    Defines a new tag named
    _name_.
    Occurrences of
    <b>&lt;&#126;</b><i>name</i><b>&gt;</b>
    in the template will be replaced with the expansion of
    _text_.

* **--userlevel**

* **-k**, **--linuxmodule**

* **-b**, **--bsdmodule**

    Specifies the driver for which the configuration was designed. This is
    necessary to discover whether ports are push or pull. Usually, you don’t
    have to give any of these options;
    **click-pretty**
    will figure out the right answer by looking at the configuration.

* **-u** _url_

* **--class-docs** _url_

    Web documentation for primitive element classes is available at
    _url_.
    The
    _url_
    may contain a single "%s", which is replaced with the element class’s
    documentation name. (This is the same as its regular name, unless
    <b>=title</b>
    was specified in the documentation comment.) URLs specified in elementmap
    files with $webdoc take precedence over
    **-u**.

* **--package-docs** <i>package</i>=<i>url</i>

    Web documentation for primitive element classes in package
    _package_
    is available at
    _url_.
    The
    _url_
    may contain a single "%s", which is replaced with the element class’s
    documentation name. URLs specified in elementmap files take precedence over
    **--package-docs**.

* **--write-template**

    Output the template unmodified. This is useful for getting a look at the
    built-in default.

* **--dot**

    Rather than generating HTML, generate a graph definition suitable for input
    to the
    **dot**(1)
    program (part of the
    **graphviz**
    suite originally from Bell Labs).  Using
    **--dot**,
    you can automatically generate a PNG or PostScript graphic showing a
    picture of the Click configuration, as in "<b>click-pretty</b> router.click
    | **dot** -Tpng &gt;routerpicture.png".

* **-C** _path_

* **--clickpath** _path_

    Use
    _path_
    for CLICKPATH.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


Files
-----


* <b>CLICKDIR/share/click/elementmap</b>

    **Click-pretty**
    uses elementmap files to determine whether ports are push or pull. You can
    also add ‘$webdoc URL’ lines to elementmap files;
    **click-pretty**
    will use that URL for element classes described in that elementmap. As with
    the
    **-u**
    option, a $webdoc URL can contain ‘%s’, which is replaced with the element
    class name.


Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
