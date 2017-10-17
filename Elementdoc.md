elementdoc
==========

how to write Click element documentation

DESCRIPTION
-----------

Documentation for a Click element is automatically generated from formatted
comments in its header files. This manual page describes how to write one
of these formatted comments.

Click element documentation syntax is based on Perl-style PODs; see
_perlpod_(1)
for more information. However, not all POD constructs are usable in element
documentation at the moment; and Click element documentation is
line-oriented, not paragraph-oriented.

COMMAND QUICK REFERENCE
-----------------------

These are the sectioning commands and the sections they correspond to,
listed in the conventional order.

> 
> 
> 
> * <tt>=c</tt>
> 
>     SYNOPSIS
> 
> * <tt>=s</tt> _category_
> 
>     NAME (one-line summary)
> 
> * <tt>=io</tt>
> 
>     INPUTS AND OUTPUTS
> 
> * <tt>=processing</tt>
> 
>     PROCESSING TYPE
> 
> * <tt>=d</tt>
> 
>     DESCRIPTION
> 
> * <tt>=n</tt>
> 
>     NOTES
> 
> * <tt>=e</tt>
> 
>     EXAMPLES
> 
> * <tt>=h</tt> _name_ _type_
> 
>     ELEMENT HANDLERS
> 
> * <tt>=a</tt>
> 
>     SEE ALSO
> 
> * <tt>=head1</tt> _text_
> 
>     other heading


These are the other commands used in element documentation.

> 
> 
> 
> * <tt>=head2</tt> _text_
> 
>     subheading
> 
> * <tt>=over</tt> _amount_
> 
>     begin item list
> 
> * <tt>=item</tt> _text_
> 
>     add item
> 
> * <tt>=back</tt>
> 
>     end item list
> 
> * <tt>=for</tt> _format_
> 
>     selective formatting
> 
> * <tt>=begin</tt> _format_
> 
>     selective formatting
> 
> * <tt>=end</tt> _format_
> 
>     selective formatting
> 
> * <tt>=deprecated</tt> _new-element_
> 
>     element is deprecated


These are the formatting commands, used inside ordinary text.

> 
> 
> 
> * <tt>B&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     boldface
> 
> * <tt>I&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     italics
> 
> * <tt>U&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     underlined (if possible)
> 
> * <tt>P&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     plain text (i.e., no automatic links)
> 
> * <tt>C&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     code (fixed-width)
> 
> * <tt>F&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     filename (italics)
> 
> * <tt>L&lt;</tt><i>text</i>|<i>link</i><tt>&gt;</tt>
> 
>     hyperlink
> 
> * <tt>N&lt;&gt;</tt>
> 
>     line break
> 
> * <tt>E&lt;</tt><i>name</i><tt>&gt;</tt>
> 
>     entity
> 
> * <tt>V&lt;</tt><i>text</i><tt>&gt;</tt>
> 
>     hide text


And these are the category keywords, used in the summary section to
categorize elements.

> 
> 
> 
> * <tt>basicsources</tt>
> 
>     Basic Sources and Sinks
> 
> * <tt>classification</tt>
> 
>     Basic Classification and Selection
> 
> * <tt>basictransfer</tt>
> 
>     Basic Packet Transfer
> 
> * <tt>counters</tt>
> 
>     Counters
> 
> * <tt>timestamps</tt>
> 
>     Timestamps
> 
> * <tt>basicmod</tt>
> 
>     Basic Packet Modification
> 
> * <tt>storage</tt>
> 
>     Packet Storage
> 
> * <tt>aqm</tt>
> 
>     Active Queue Management
> 
> * <tt>scheduling</tt>
> 
>     Packet Scheduling
> 
> * <tt>shaping</tt>
> 
>     Traffic Shaping
> 
> * <tt>information</tt>
> 
>     Information Elements
> 
> * <tt>netdevices</tt>
> 
>     Network Devices
> 
> * <tt>comm</tt>
> 
>     Host and Socket Communication
> 
> * <tt>ethernet</tt>
> 
>     Ethernet
> 
> * <tt>arp</tt>
> 
>     ARP
> 
> * <tt>ip</tt>
> 
>     IPv4
> 
> * <tt>iproute</tt>
> 
>     IPv4 Routing
> 
> * <tt>icmp</tt>
> 
>     ICMP
> 
> * <tt>nat</tt>
> 
>     Network Address Translation
> 
> * <tt>tcp</tt>
> 
>     TCP
> 
> * <tt>udp</tt>
> 
>     UDP
> 
> * <tt>app</tt>
> 
>     Applications
> 
> * <tt>traces</tt>
> 
>     Trace Manipulation
> 
> * <tt>ipmeasure</tt>
> 
>     TCP/IP Measurement
> 
> * <tt>aggregates</tt>
> 
>     Aggregates
> 
> * <tt>ip6</tt>
> 
>     IPv6
> 
> * <tt>ipsec</tt>
> 
>     IPsec
> 
> * <tt>crc</tt>
> 
>     CRCs
> 
> * <tt>paint</tt>
> 
>     Paint Annotations
> 
> * <tt>annotations</tt>
> 
>     Annotations
> 
> * <tt>debugging</tt>
> 
>     Debugging
> 
> * <tt>control</tt>
> 
>     Control
> 
> * <tt>smpclick</tt>
> 
>     Multithreaded Click
> 
> * <tt>test</tt>
> 
>     Regression Tests


COMMENT SYNTAX
--------------

Each piece of documentation is stored in a single block comment
‘<tt>/&#42;...&#42;/</tt>’. Two kinds of block comment are recognized&#58;


<pre>    /&#42;
    =c
    ElementName(...)
    ... and so on ...
    &#42;/

    /&#42;
     &#42; =c
     &#42; ElementName(...)
     &#42; ... and so on ...
     &#42;/
</pre>

In the first form, commands and normal text MUST begin in the first column
of each line. In the second form, commands and normal text MUST begin in
the fourth column of each line, immediately following the initial star and
spaces ‘<tt>&nbsp;&#42;&nbsp;</tt>’. Indented lines are treated as verbatim text, as in
POD.

COMMANDS
--------

Commands are lines that begin with ‘<tt>=</tt>’ and a lower-case letter.
There are two kinds of commands, those that start new sections and those
that occur within sections. There is also a set of formatting
commands—for turning text bold, for example—that occurs inside normal
text; they are described in the next section.

### Section Commands


* <tt>=s</tt> &#91;<i>category</i>&#93;

    Begin the summary section. This should contain a very short,
    one-line summary of the element’s function. For example, for a
    _Queue_(n)
    element&#58;
    
    <pre>   =s storage
       stores packets in a FIFO queue
    </pre>The summary text should generally be a verb phrase.
    
    
    The optional _category_ specifies one or more element categories into
    which this element fits, separated by commas. Specifying meaningful
    categories helps a lot; documentation tools use categories to divide
    elements into manageable groups. Use existing categories, defined by the
    list of category keywords above in the Command Quick Reference, or create
    your own.

* <tt>=c</tt>

    Begin the synopsis section. This section is mandatory.
    
    
    The <tt>=c</tt> section gives the element’s name and any of its
    configuration arguments. For example&#58;
    
    <pre>   =c
       IPEncap(PROTOCOL, SADDR, DADDR)
    </pre>

Configuration arguments should be specified as all-upper-case words. The
    description section will use those upper-case words to talk about the
    arguments. Use brackets to show that an argument is optional&#58;
    
    <pre>   =c
       UDPIPEncap(SADDR, SPORT, DADDR, DPORT &#91;, CHECKSUM?&#93;)
    </pre>

Do not use anything more complicated than brackets. If an element has
    complex syntax, either use upper-case words and talk about the syntax more
    in the description section, or give multiple lines&#58;
    
    <pre>   =c
       ControlSocket(tcp, PORTNUMBER &#91;, READONLY?&#93;)
       ControlSocket(unix, PORTNUMBER &#91;, READONLY?&#93;)
    </pre>(‘tcp’ and ‘unix’ are lowercase because they should be typed verbatim.)

* <tt>=io</tt>

    Begin the inputs and outputs section. This section mentions how many inputs
    and outputs the element has. It is usually quite short; for example&#58;
    
    <pre>   =io
       None
    </pre>This section is optional, and most elements don’t bother to have one; they
    mention inputs and outputs in the description section.

* <tt>=processing</tt>

    Begin the processing type section. This section mentions the processing
    types of the element’s input and output ports. It is usually quite short; for
    example&#58;
    
    <pre>   =processing
       Push inputs, pull outputs
    </pre>This section is optional. Documentation processing tools will generate a
    <tt>=processing</tt> section from the element’s **processing**() method,
    if possible.

* <tt>=d</tt>

    Begin the description section.
    This section tells how the element should be used. It is usually the
    longest section. When mentioning configuration arguments, use the
    upper-case words given in the <tt>=c</tt> section.

* <tt>=n</tt>

    Begin the notes section.

* <tt>=e</tt>

    Begin the examples section.

* <tt>=h</tt> _handlername_ _type_

    Begin a handler description. Use this section to describe any special
    handlers that the element installs. _Handlername_ should be the name of
    the handler, and _type_ its type (either ‘<tt>read-only</tt>’,
    ‘<tt>write-only</tt>’, or ‘<tt>read/write</tt>’). The following text should
    describe that handler. For example&#58;
    
    <pre>   =h capacity read/write
       Returns or sets the queue's capacity.
    </pre>

* <tt>=a</tt> &#91;<i>text</i>&#93;

    Begin the "see also" section. Use this section to mention other relevant
    elements and programs, when appropriate. The more references, the better.
    For example&#58;
    
    <pre>   =a RED, FrontDropQueue
    </pre>The optional _text_ is just part of the body of the section.
    
    
    The references in this section should be either manual page references,
    like ‘<tt>tcpdump(1)</tt>’, or text references, like ‘RFC 959&#58; File Transfer
    Protocol’. However, the first paragraph in the section is special; there,
    you can just give element names without ‘<tt>(n)</tt>’ suffixes.

If one of these references occurs in some other section, it will be
    formatted like a link. For example, in
    
    <pre>   =d
       This element is like Queue.
       =a Queue
    </pre>the mention of ‘<tt>Queue</tt>’ in the description section will be formatted
    like a link.

* <tt>=head1</tt> _sectionname_

    Begin a section other than those listed. _Sectionname_ is the name of
    the section.


### Other Commands


* <tt>=head2</tt> _text_

    Produce a subheading with _text_ as the text.

* <tt>=over</tt> _amount_

    Begin a list of items that is indented by
    _amount_ characters. (Some translators may ignore _amount_.)

* <tt>=item</tt> _text_

    Add an item to the latest list opened by <tt>=over</tt>. It is illegal to
    use <tt>=item</tt> outside of any <tt>=over</tt> list. The text of the item
    is _text_. If you are creating a bulleted list, use ‘<tt>&#42;</tt>’ as the
    text; if you are creating a numbered list, use ‘<tt>1.</tt>’, ‘<tt>2.</tt>’,
    and so forth.

* <tt>=back</tt>

    Close the latest list opened by <tt>=over</tt>.

* <tt>=for</tt> _format_

    Output the next paragraph only when generating documentation in
    _format_. Valid <i>format</i>s include ‘html’, ‘man’, and ‘roff’. The
    paragraph ends at the next command or blank line, and it consists of text
    in the given format, not element documentation. For example, this code
    includes a picture in HTML mode&#58;
    
    <pre>   =for html
       &lt;p&gt;Here is a pretty picture&#58;
       &lt;img src="pretty.gif"&gt;&lt;/p&gt;
    
       Back to B&lt;normal text&gt; here.
    </pre>

* <tt>=begin</tt> _format_ ... <tt>=end</tt> _format_

    This is like <tt>=for</tt>, but can encompass multiple paragraphs. It
    outputs text in between the <tt>=begin</tt> command and the <tt>=end</tt>
    command only when generating documentation in _format_.

* <tt>=deprecated</tt> _new-element_

    This command notes that the element has been deprecated in favor of
    _new-element_. It does not result in any output.


TEXT
----

Each line that doesn’t begin with ‘<tt>=</tt>’ and a lower-case letter is
treated as text. (Unless it starts with a space or tab; see verbatim text,
below.) This text is formatted nicely, and perhaps even justified. You can
use several formatting commands inside normal text; they consist of an
uppercase letter, followed by ‘<tt>&lt;</tt>’, some text, and ‘<tt>&gt;</tt>’. The
commands are&#58;

* <tt>B&lt;</tt><i>text</i><tt>&gt;</tt>

    Print _text_ in **boldface**.

* <tt>I&lt;</tt><i>text</i><tt>&gt;</tt>

    Print _text_ in _italic_.

* <tt>R&lt;</tt><i>text</i><tt>&gt;</tt>

    Print _text_ in roman. Useful inside <tt>B&lt;...&gt;</tt> and so forth,
    or to prevent words from being highlighted.

* <tt>C&lt;</tt><i>text</i><tt>&gt;</tt>

    Print _text_ like source code, in a constant-width font.

* <tt>F&lt;</tt><i>text</i><tt>&gt;</tt>

    Print _text_ like a filename. By default, filenames appear in italics.

* <tt>L&lt;</tt><i>text</i>|<i>link</i><tt>&gt;</tt>

    Print _text_ as a hyperlink with destination _link_. This usually
    just comes out as _text_.

* <tt>N&lt;&gt;</tt>

    Put a line break here.

* <tt>E&lt;</tt><i>name</i><tt>&gt;</tt>

    Print the HTML-style entity named _name_. There are six entities&#58;
    <tt>E&lt;lt&gt;</tt> is ‘&lt;’, <tt>E&lt;gt&gt;</tt> is ‘&gt;’, <tt>E&lt;amp&gt;</tt> is ‘&amp;’,
    <tt>E&lt;solid&gt;</tt> is ‘/’, <tt>E&lt;verbar&gt;</tt> is ‘|’, <tt>E&lt;star&gt;</tt> is ‘&#42;’,
    and <tt>E&lt;eq&gt;</tt> is ‘=’. This is useful for typing one of these characters
    in a context that would seem like a command or formatting command.

* <tt>V&lt;</tt><i>text</i><tt>&gt;</tt>

    Do not print _text_.


VERBATIM TEXT
-------------

Lines that start with a space or tab character are printed out
verbatim—that is, without any changes, and with the line breaks and
indentation you specified. You can’t use formatting commands
in verbatim text. Verbatim text is useful for showing example code; for
example&#58;


<pre>  This code
     q &#58;&#58; Queue;
     ... -&gt; RED(5, 50, 0.02) -&gt; q -&gt; ...
  adds RED dropping to q.
</pre>

EXAMPLES
--------


<pre>/&#42; =c
 &#42; Align(MODULUS, OFFSET)
 &#42; =s modification
 &#42; aligns packet data
 &#42; =d
 &#42; Aligns packet data. Each input packet is aligned so that
 &#42; its first byte is OFFSET bytes off from a MODULUS-byte
 &#42; boundary. This may involve a packet copy.
 &#42;
 &#42; MODULUS I&lt;must&gt; be 2, 4, or 8.
 &#42; =n
 &#42; The click-align(1) tool will insert this element
 &#42; automatically wherever it is required.
 &#42; =e
 &#42;   ... -&gt; Align(4, 0) -&gt; ...
 &#42; =a AlignmentInfo, click-align(1) &#42;/
</pre>


<pre>/&#42; =c
 &#42; Counter(&#91;TYPE&#93;)
 &#42; =s measurement
 &#42; measures packet count and rate
 &#42; =d
 &#42; Passes packets unchanged from its input to its output,
 &#42; maintaining statistics information about packet count and
 &#42; rate if TYPE is "packets", or byte count and byte rate if
 &#42; TYPE is "bytes". The default TYPE is "packets".
 &#42; =h count read-only
 &#42; Returns the number of packets/bytes that have passed through.
 &#42; =h rate read-only
 &#42; Returns the recent arrival rate (measured by exponential
 &#42; weighted moving average) in packets/bytes per second.
 &#42; =h reset write-only
 &#42; Resets the count and rate to zero.
 &#42;/
</pre>

SEE ALSO
--------

_perlpod_(1),
_click_(1),
_click_(5)

AUTHOR
------

Eddie Kohler, kohler@seas.harvard.edu  
Robert Morris, rtm@lcs.mit.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
