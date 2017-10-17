click
=====

Click configuration language

Description
-----------

The Click language describes Click router configurations.

Two basic statements can implement any router.
_Declaration_
statements create elements, and
_connection_
statements define packet flow among them.
Think of a Click router configuration as a directed graph of elements.
Then declarations list the graph’s vertices and connections list its edges.

A declaration looks like this&#58;

> _name_ &#58;&#58; _class_(<i>config</i>);

This introduces an element called
_name_
with element class
_class_
and configuration arguments
_config_.

A connection looks like this&#58;

> _name1_ &#91;<i>port1</i>&#93; -&gt; &#91;<i>port2</i>&#93; _name2_;

This connects
_name1_’s output port _port1_
and
_name2_’s input port _port2_.
The two
<i>name</i>s
must refer to previously declared elements, and the two
<i>port</i>s
must be nonnegative integers.

Each element must be declared exactly once before being used in
any connection.  It is an error to declare an element name more than
once in the same scope.  It is not an error to repeat a connection,
however.

Lexically, Click identifiers, such as element names and class names,
are sequences of letters, numbers, underscores, at-signs, and slashes
that do not begin or end with a slash.  Configuration strings are
sequences of characters delimited by parentheses, possibly including
balanced parentheses and quoted strings.  The semicolons that
terminate statements are generally optional (in some cases described
later they are required to avoid ambiguity).  Lexical issues are
described in more depth below.

Any configuration can be completely defined with these statements.
The rest of the Click language offers extensive shorthand and
abstraction features that simplify router programming.

Shorthand
---------

### Declaration shorthand

Empty configuration strings can be omitted.

> _name_ &#58;&#58; _class_;

Multiple elements can be declared using a comma-separated list of names.

> _name1_, _name2_, ..., _nameN_ &#58;&#58;
> _class_(<i>config</i>);

You may also declare an element without specifying its name. The
system will choose an element name for you. Such elements are called
_anonymous_.
For example&#58;

> _class_(<i>config</i>);

is equivalent to

> _generatedname_ &#58;&#58; _class_(<i>config</i>);

The
_generatedname_
has the form
‘<i>class</i>@<i>number</i>’;
Click chooses the
_number_
so that the name is unique. These numbers are predictable&#58; when the
system parses a Click file twice, that file’s anonymous elements will get
the same generated names each time. Users may also declare elements with names
like
‘<i>class</i>@<i>number</i>’,
though we suggest that users avoid the ‘@’
character in their element names.

### Connection shorthand

You can string together several connections into a single statement if the
output element of one is the same as the input element of the other&#58;

> _a_ &#91;1&#93; -&gt; &#91;2&#93; _x_
> &#91;3&#93; -&gt; &#91;4&#93; _b_;

means

> _a_ &#91;1&#93; -&gt; &#91;2&#93; _x_;  
> _x_ &#91;3&#93; -&gt; &#91;4&#93; _b_;

A missing port number implies port &#91;0&#93;. These two lines mean the same thing&#58;

> _n1_ &#91;0&#93; -&gt; &#91;0&#93; _n2_;  
> _n1_ -&gt; _n2_;


Elements may also be declared inside connections, either with names or
anonymously.  For instance,

> ... -&gt; &#91;<i>p1</i>&#93; _name_ &#58;&#58;
> _class_(<i>config</i>) &#91;<i>p2</i>&#93; -&gt; ...;

means

> _name_ &#58;&#58; _class_(<i>config</i>);  
> ... -&gt; &#91;<i>p1</i>&#93; _name_ &#91;<i>p2</i>&#93; -&gt; ...;

Similarly,

> ... -&gt; &#91;<i>p1</i>&#93; _class_(<i>config</i>)
> &#91;<i>p2</i>&#93; -&gt; ...;

means

> _generatedname_ &#58;&#58; _class_(<i>config</i>);  
> ... -&gt; &#91;<i>p1</i>&#93; _generatedname_ &#91;<i>p2</i>&#93; -&gt; ...;


### Many-to-one connections

A many-to-one connection connects many elements to the same port.

> _n1_, _n2_, _n3_ -&gt; _x_;

means

> _n1_ -&gt; _x_;  
> _n2_ -&gt; _x_;  
> _n3_ -&gt; _x_;

Port numbers are supported&#58;

> _n1_ &#91;<i>p1</i>&#93;, _n2_ &#91;<i>p2</i>&#93; -&gt; &#91;<i>p3</i>&#93; _x_;

means

> _n1_ &#91;<i>p1</i>&#93; -&gt; &#91;<i>p3</i>&#93; _x_;  
> _n2_ &#91;<i>p2</i>&#93; -&gt; &#91;<i>p3</i>&#93; _x_;

One-to-many connections are also allowed; put the comma-separated
list on the right.

You may declare elements within a many-to-one connection, but unlike with declaration shorthand,
each declaration applies to only one name. For example

> _n1_, _n2_ &#58;&#58; _class_ -&gt; _n3_;

means

> _n2_ &#58;&#58; _class_;  
> _n1_ -&gt; _n3_;  
> _n2_ -&gt; _n3_;

Note that
_n1_
was not declared.

### Many-to-many connections

A many-to-many connection connects many outputs to many
inputs. For example, consider a simple Classifier. This code&#58;

> _c_ &#58;&#58; Classifier(00/01, 00/02, 00/03);  
> _next_ &#58;&#58; _class_;
> <br><br>  
> _c_ &#91;0&#93; -&gt; Paint(0) -&gt; _next_;  
> _c_ &#91;1&#93; -&gt; Paint(1) -&gt; _next_;  
> _c_ &#91;2&#93; -&gt; Paint(2) -&gt; _next_;

can more concisely be written like this, using the ‘=&gt;’ many-to-many connector&#58;

> _c_ &#91;0&#93;, _c_ &#91;1&#93;, _c_ &#91;2&#93; =&gt; Paint(0), Paint(1), Paint(2) -&gt; _next_;

or, even more concisely, any of the following&#58;

> _c_ &#91;0,1,2&#93; =&gt; Paint(0), Paint(1), Paint(2) -&gt; _next_;  
> _c_ &#91;0-2&#93; =&gt; Paint(0), Paint(1), Paint(2) -&gt; _next_;  
> _c_ =&gt; Paint(0), Paint(1), Paint(2) -&gt; _next_;

Each many-to-many connection must list the same number of output ports (on the left) as input ports (on the right).
However, if one side of the connection has exactly one element and no port, Click implicitly assigns that
element’s ports sequentially starting from 0.

### Element groups

Element groups cleanly express small detours from a connection path.
For example, consider&#58;

> _c_ &#58;&#58; Classifier(00/01);  
> _x_ -&gt; _c_ -&gt; _y_;  
> _c_ &#91;1&#93; -&gt; Paint(1) -&gt; _y_;

Expressing the detour with an element group preserves the
configuration’s overall linear flow&#58;

> _x_ -&gt; _c_ &#58;&#58; Classifier(00/01) =&gt; (  
> &nbsp;&nbsp;&nbsp;&nbsp;input &#91;0&#93; -&gt; output;  
> &nbsp;&nbsp;&nbsp;&nbsp;input &#91;1&#93; -&gt; Paint(1) -&gt; output  
> ) -&gt; _y_;

An element group is one or more Click statements enclosed in parentheses.
Within the parentheses, the special pseudoelements "input" and
"output" refer to connections from outside the group.  Click expands
the group at parse time, so connections through "input" and "output"
have no run-time overhead.  The following five lines are equivalent&#58;

> _x_ -&gt; _y_;  
> _x_ -&gt; ( input -&gt; output ) -&gt; _y_;  
> _x_ -&gt; ( &#91;0&#93; -&gt; &#91;0&#93; ) -&gt; _y_;  
> _x_ -&gt; (-&gt;) -&gt; _y_;  
> _x_ -&gt; ( &#91;0&#93;-&gt;&#91;0&#93;; &#91;1&#93;-&gt;&#91;1&#93; ) =&gt; ( &#91;0&#93;-&gt;&#91;0&#93;; &#91;1&#93;-&gt;&#91;1&#93; ) -&gt; _y_;

Lines three through five use the fact that Click infers "input" at the
beginning of a connection, and "output" at the end of a connection,
when element names are missing.  (This language feature
can require explicit semicolons to avoid ambiguity.)  Line five also
uses the fact that connections may be repeated without error (the line
expands to "<i>x</i> -&gt; _y_; _x_ -&gt; <i>y</i>").  It is an error
to use an "input" pseudoelement’s input ports or an "output"
pseudoelement’s output ports.

Element groups have implicit, overridable port specifications that
list all their ports in sequential order.  For example, these three
lines are equivalent&#58;

> _x_ =&gt; ( &#91;0&#93;-&gt;&#91;0&#93;; &#91;1&#93;-&gt;&#91;1&#93; ) -&gt; _y_;  
> _x_ =&gt; &#91;0,1&#93; ( &#91;0&#93;-&gt;&#91;0&#93;; &#91;1&#93;-&gt;&#91;1&#93; ) &#91;0,1&#93; -&gt; _y_;  
> _x_ -&gt; _y_; _x_ &#91;1&#93; -&gt; _y_;

It is an error to define an element group with nonsequential ports, or
to leave one or more of its ports unconnected&#58;

> _x_ =&gt; &#91;0&#93; ( &#91;0&#93;-&gt;&#91;0&#93;; &#91;1&#93;-&gt;Idle ) -&gt; _y_; /&#42; Error! &#42;/  
> _x_ =&gt; ( &#91;0&#93;-&gt;&#91;0&#93;; &#91;2&#93;-&gt;Idle ) -&gt; _y_; /&#42; Error! &#42;/


An element group does not define a new scope.  Its contents may refer
to elements declared outside of the group, and declarations inside the
group are visible after the group closes.  This differs from compound
elements, described next, which have a related syntax but
introduce a new scope.

Compound Elements
-----------------

A
_compound element_
is a scoped collection of elements that behaves like a single element.
A compound element can be used anywhere an element class is
expected (that is, in a declaration or connection). Syntactically, a
compound element is a set of Click statements enclosed in braces ‘{ }’.
Inside the braces, the special names ‘input’ and ‘output’ represent
connections from or to the outside. Before a router is put on line,
compound elements are systematically expanded until none remain; thus, they
have no run-time overhead.

Here are some examples. This code, with a compound element,

> a -&gt; { input -&gt; X -&gt; output } -&gt; b;

expands to

> a -&gt; X -&gt; b;

Here is a more complicated example, with multiple ports&#58;

> compound &#58;&#58; {  
> <tt>&nbsp;&nbsp;</tt>input -&gt; X -&gt; output;  
> <tt>&nbsp;&nbsp;</tt>input &#91;1&#93; -&gt; Y -&gt; &#91;1&#93; output;  
> };  
> a -&gt; compound -&gt; b;  
> c -&gt; &#91;1&#93; compound &#91;1&#93; -&gt; d;

expands to

> a -&gt; X -&gt; b;  
> c -&gt; Y -&gt; d;


The "input" and "output" pseudoelements incur no run-time overhead.

The actual expansions will differ from these examples because the elements
will have different names. A prefix is prepended to the components’ names,
providing locality relative to other names in the configuration. The new
names have the form
‘<i>compoundname</i>/<i>componentname</i>’,
where
_compoundname_
is the name of the compound element being expanded, and
_componentname_
is the name of the component element inside that compound. For example,

> compound &#58;&#58; { input -&gt; x &#58;&#58; X -&gt; output };  
> a -&gt; compound -&gt; b;

is really expanded to

> a -&gt; compound/x &#58;&#58; X -&gt; b;

For this purpose, anonymous compound elements are given constructed names
like
‘@<i>number</i>’.
Nothing prevents a user from declaring an element named like a compound
element component. We suggest that users generally avoid using the "/"
character in their element names.

It is an error to use an "input" pseudoelement’s input ports or an
"output" pseudoelement’s output ports. It is also an error to leave an
intermediate port unused—for example, to use "input &#91;0&#93;" and "input &#91;2&#93;"
but not "input &#91;1&#93;".

### The ‘elementclass’ statement

The ‘elementclass’ statement lets the user name a frequently-occurring
compound element, and use the name as if it were a primitive element class.
Syntactically, it looks like this&#58;

> elementclass
> _identifier_
> _compoundelement_
> ;

After this statement, every occurrence of the
_identifier_
will be replaced with the
_compoundelement_.
For example, this code, with an ‘elementclass’&#58;

> elementclass MyQueue {  
> <tt>&nbsp;&nbsp;</tt>input -&gt; Queue -&gt; Shaper(1000) -&gt; output;  
> }  
> q &#58;&#58; MyQueue;  
> a -&gt; q -&gt; b;

is equivalent to this code, without it&#58;

> q &#58;&#58; { input -&gt; Queue -&gt; Shaper(1000) -&gt; output };  
> a -&gt; q -&gt; b;

which roughly expands to&#58;

> a -&gt; Queue -&gt; Shaper(1000) -&gt; b;


The user can declare element classes that have the names of previously
existing element classes&#58;

> elementclass Queue {  
> <tt>&nbsp;&nbsp;</tt>input -&gt; Queue -&gt; Shaper(1000) -&gt; output;  
> }

Element classes are nonrecursive and lexically scoped, so the ‘Queue’
inside this definition refers to the original ‘Queue’. The scope of an
element class definition extends from immediately after its closing right
brace to the end of the enclosing scope.

A variant of the elementclass statement makes synonyms for preexisting
element classes. For example, this statement

> elementclass MyQueue Queue;

makes MyQueue a synonym for Queue.

### Configuration parameters

Compound elements may take configuration parameters, which are expanded
into the configuration strings of its components. The parameters are named
at the beginning of the compound element. Each parameter looks like a Perl
variable—a dollar sign followed by one or more letters, numbers, and
underscores. For example, this compound element

> { $a, $b | ... }

takes two configuration parameters, named ‘$a’ and ‘$b’. Keyword arguments
are also supported. For example, this compound element

> { COUNT $count | ... }

takes a COUNT keyword parameter. Mismatched configuration parameters cause
errors; for example&#58;

> { $a, $b | ... } (1)         // Error&#58; too few arguments  
> { $a, $b | ... } (1, 2, 3)   // Error&#58; too many arguments  
> { COUNT $count | ... } (1)   // Error&#58; missing ’COUNT’ parameter

The special keyword ‘&#95;&#95;REST&#95;&#95;’ matches any additional arguments supplied to
the compound element. For example&#58;

> { $a, COUNT $count, &#95;&#95;REST&#95;&#95; $rest | ... }  
> <tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt>(1, 2, COUNT 3, FOO 4)

This compound element will be expanded with ‘$a’ set to ‘1’, ‘$count’ set
to ‘3’, and ‘$rest’ set to ‘2, FOO 4’.

In a compound element definition, all positional parameters must precede
any keyword parameters, and ‘&#95;&#95;REST&#95;&#95;’, if present, must appear last of
all.

As the compound is expanded, its components’ configuration strings are
searched for references to the parameters. Any such references are replaced
with the supplied arguments. For example, this code&#58;

> ... -&gt; { $a | input -&gt;  
> <tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt>A(1, $a, 3) -&gt; output } (100) -&gt; ...

expands to this&#58;

> ... -&gt; A(1, 100, 3) -&gt; ...

You can avoid substitution by putting the dollar sign inside single quotes.

Use braces, like ‘${a}’, to avoid including following letters in a variable
name. Click also supports the shell-like ‘${VAR-DEFAULT}’ syntax, which
substitutes the value of ‘$VAR’, or ‘DEFAULT’ if that variable was not set.
See also PARAMETER DEFINITIONS, below.

### Overloading

A single compound element may contain multiple overloaded definitions
separated from one another by two vertical bars "<tt>||</tt>". Different
definitions may have different numbers of input ports, different numbers of
output ports, or different sets of configuration arguments. For example,
this extended MyQueue compound element takes an optional capacity argument,
just like Queue itself&#58;

> elementclass MyQueue {  
> <tt>&nbsp;&nbsp;</tt>input -&gt; Queue -&gt; Shaper(1000) -&gt; output;  
> ||  
> <tt>&nbsp;&nbsp;</tt>$cap | input -&gt; Queue($cap)  
> <tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt>-&gt; Shaper(1000) -&gt; output;  
> }

For each use of an overloaded compound element, Click will choose the first
definition that matches the provided number of input ports, number of
output ports, and configuration arguments. It is an error if no definition
matches these properties exactly.

It is also possible to extend an existing element class with new overloaded
definitions with "<tt>...</tt>". For example, this definition introduces a
two-argument version of Queue&#58;

> elementclass Queue {  
> <tt>&nbsp;&nbsp;</tt>$cap, $rate | input -&gt; Queue($cap)  
> <tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt>-&gt; Shaper($rate) -&gt; output;  
> || ...  
> }

(The ellipsis in this example must be typed verbatim.) The overloadings
visible at a given declaration are those that lexically precede that
declaration. For example, the following example is an error since the
two-argument version of Test is not visible at the declaration where it is
required&#58;

> elementclass Test { $a | /&#42; nothing &#42;/ }  
> test &#58;&#58; Test(1, 2);  
> elementclass Test { $a, $b | /&#42; nothing &#42;/ || ... }


Configuration Strings
---------------------

Click configuration strings are comma-separated lists of arguments, where
each argument is a space-separated list of objects. This section describes
some common object types. See the element documentation for argument types
expected by a particular element.

Configuration strings may contain comments (‘// ... EOL’ and ‘/&#42; ... &#42;/’),
which are replaced with single space characters. Inside single- or
double-quoted strings, commas, spaces, and comment-starting sequences lose
their regular meaning and are treated as normal characters.

The most common object types are&#58;

1. **Strings.**
Any sequence of characters.  Single- or double-quoted strings are allowed
(and required, if the string contains a space or comma).  Inside
double-quoted strings, backslash substitutions are performed; see below.
You can concatenate strings by juxtaposing them.  For example, ‘a"b"c’ is
equivalent to ‘abc’.    

2. **Booleans.**
‘0’, ‘false’, and ‘no’ mean false; ‘1’, ‘true’, and ‘yes’ mean true.    

3. **Integers**
preceded by an optional ‘+’ or ‘-’ sign. Decimal, octal (first digit ‘0’),
and hexadecimal (starting with ‘0x’) are allowed.    

4. **Real numbers**
in decimal notation.    

5. **Times and delays**
in decimal real notation, followed by an optional unit&#58; ‘s’/‘sec’, ‘ms’,
‘us’, ‘ns’, ‘m’/‘min’, ‘h’/‘hr’.    

6. **Bandwidths**
in decimal real notation, followed by an optional unit&#58; ‘bps’ or ‘Bps’ for
bits or bytes per second, with an optional SI prefix ‘k’, ‘M’, or ‘G’.  The
default unit is generally ‘Bps’.    

7. **IP addresses**
in the conventional ‘n.n.n.n’ form (for example, ‘18.26.4.15’).    

8. **IP network prefixes**
in the CIDR form ‘n.n.n.n/k’ (for example, ‘18.26.4/24’).    

9. **IPv6 addresses**
in any of the conventional forms (for example, ‘&#58;&#58;’,
‘1080&#58;&#58;8&#58;800&#58;200C&#58;417A’, or ‘&#58;&#58;18.26.4.15’).    

10. **Ethernet addresses**
in the standard ‘x-x-x-x-x-x’ form (for example,
‘0-a0-c9-9c-fd-9c’), or the more conventional ‘x&#58;x&#58;x&#58;x&#58;x&#58;x’ form.    

11. **Element names.**


Some elements, like
_Classifier_,
take arguments that don’t fit any of these types. See the element
documentation for details.

If the last argument in a configuration string is empty (containing only
whitespace and comments), then it is ignored.  Thus, ‘Element(1, )’,
‘Element(1, /&#42; comment &#42;/)’, and ‘Element(1)’ behave exactly alike.

Configuration strings may also contain parameter references, such as
‘$interface’. The parameter values are substituted in. Parameters may be
defined either by compound element arguments, by explicit ‘define’
statements, or on the command line.

### Backslash Substitutions

The following backslash substitutions are performed inside double quotes.
Additionally, as a special case, a bare data substitution sequence ‘&#92;&lt;
... &gt;’ acts as if it were enclosed in double quotes.  (Inside single
quotes, ‘&#92;&lt; ... &gt;’ is not special.)

* C-like substitutions. Specifically, ‘&#92;a’, ‘&#92;b’, ‘&#92;t’, ‘&#92;n’, ‘&#92;v’,
‘&#92;f’, ‘&#92;r’, ‘&#92;&#92;’, and ‘&#92;&#91;1, 2, or 3 octal digits&#93;’ have their C
meanings.  ‘&#92;x&#91;any number of hex digits&#93;’ is replaced with the byte
defined by the last 2 hex digits.    

* Data substitutions. An escape sequence ‘&#92;&lt; ... hex digits and spaces ...
&gt;’ is replaced with the data represented by the hex digits. For example,
the sequence ‘&#92;&lt; 48 45 4c 4C 4f &gt;’ is replaced with ‘HELLO’.    

* Backlash-newline sequences (‘&#92;&#91;LF&#93;’, ‘&#92;&#91;CR&#93;’, or ‘&#92;&#91;CR&#93;&#91;LF&#93;’) are removed.    

* Any other ‘&#92;&#91;CHAR&#93;’ sequence is replaced with ‘&#91;CHAR&#93;’.


Requirements
------------

The ‘require’ statement is used to link a configuration with optional
packages and libraries. Its argument is a comma-separated list of
requirements.

Packages, which are dynamic objects including new compiled element
definitions, are included with ‘require(package)’ declarations&#58;

> require(package fastclassifier, package specialcode);

Installation programs can use the package names to find and upload any
necessary package code. The required package names are also checked against
a list of currently active packages when a configuration is installed. If
any required packages are unavailable, an error is reported.

Libraries, which are Click configuration files that (for instance) might
declare new compound element definitions, are included with
‘require(library)’ declarations&#58;

> require(library mycompounds.click);

Installation programs search CLICKPATH for the named library
file. ‘require(library)’ can only be used at file scope, and a given
library file is included at most once, no matter how many times it is
mentioned in ‘require’ statements.

Parameter Definitions
---------------------

Parameters are defined using the ‘define’ statement. Its argument is a
comma-separated list of pairs, each pair consisting of a configuration
variable and a value&#58;

> define($DEVNAME eth0, $COUNT 1);

This sets the ‘$DEVNAME’ parameter to ‘eth0’ and the ‘$COUNT’ parameter to
‘1’. Definitions are lexically scoped, so definitions inside a compound
element are not visible outside it. However, all definitions in a given
scope take place simultaneously, regardless of their ordering. The
following two configurations have the same effect&#58;

> 1) define($a 2); Message($a)  
> 2) Message($a); define($a 2)

It is an error to define a parameter more than once in any single
scope. Click programs such as
**click**(1)
and
**click-install**(1)
allow parameters to specified on the command line; these override any
global parameters with the same names.

Lexical Issues
--------------

Click identifiers are nonempty sequences of letters, numbers, underscores
‘&#95;’, at-signs ‘@’, and slashes ‘/’ that do not begin or end with a slash.
The system uses ‘@’ and ‘/’ for special purposes&#58; ‘@’ in constructed names
for anonymous elements and prefixes, and ‘/’ in names for components of
compound elements. Users are discouraged from using these characters in
their own identifiers. Identifiers are case-sensitive. No component of an
identifier may consist solely of numbers; for example, ‘1/x’ is an illegal
identifier.

The keywords ‘elementclass’, ‘require’, ‘provide’, and ‘define’
may not be used as identifiers. The normal identifiers ‘input’ and ‘output’
have special meaning inside compound element definitions.

The following characters and multi-character sequences are single Click
tokens&#58;

> -&gt;&nbsp;&nbsp;=&gt;&nbsp;&nbsp;&#58;&#58;&nbsp;&nbsp;;&nbsp;&nbsp;,&nbsp;&nbsp;(&nbsp;&nbsp;)&nbsp;&nbsp;&#91;&nbsp;&nbsp;&#93;&nbsp;&nbsp;{&nbsp;&nbsp;}&nbsp;&nbsp;|&nbsp;&nbsp;||&nbsp;&nbsp;...


Whitespace (using the C definition) and comments separate Click tokens.
Click uses C++-style comments&#58; from ‘//’ to the end of the line, or from
‘/&#42;’ to the next ‘&#42;/’. Either form of comment terminates an identifier, so
this Click fragment

> an/identifier/with/slashes//too/many

has an identifier ‘an/identifier/with/slashes’ and a comment
‘//too/many’. No identifier contains two consecutive slashes.

Parameters, which are used in compound elements, look like Perl variables. A
parameter consists of a dollar sign ‘$’ followed by one or more letters,
numbers, and underscores.

A configuration string starts immediately following a left parenthesis ‘(’,
and continues up to the next unbalanced right parenthesis ‘)’. However,
parentheses inside single or double quotes or comments do not affect
balancing. Here are several examples; in each case, the configuration
string consists of the text between the ‘&#35;’ marks (including the ‘&#35;’ marks
themselves).

> C1(&#35;simple string&#35;)  
> C2(&#35;string with (balanced parens)&#35;)  
> C3(&#35;string with ")quoted" paren&#35;)  
> C4(&#35;// end-of-line comment)  
> <tt>&nbsp;&nbsp;&nbsp;</tt>still going!&#35;)  
> C5(&#35;/&#42; slash-star comment) &#42;/ and backslash &#92;&#35;)


A Click program may contain C preprocessor-style line directives. These
lines start with ‘&#35;’ and have the form ‘&#35; _linenumber_
"<i>filename</i>"’ or ‘&#35;line _linenumber_ "<i>filename</i>"’; they change
the filenames and line numbers used for error messages. The filename
portion is optional. Line directives are not recognized inside
configuration strings.

Archives
--------

Many Click programs also accept
**ar**(1)
archives as configurations. The archive must contain a member called
‘config’, which is treated as a Click-language configuration. The archive
may also contain package code required by the configuration. The
**click-install**(1)
and
**click**(1)
programs will decompose the archive and install any package code before
installing the configuration itself. The
**click.o**(8)
kernel module will not accept archives; use
**click-install**(1).

Bnf Grammar
-----------

_stmts_ &#58;&#58;= _stmts_ _stmt_ | _empty_  
_stmt_ &#58;&#58;= _connection_  
<tt>&nbsp;&nbsp;&nbsp;&nbsp;</tt>| _elementclassstmt_ | _requirestmt_  
<tt>&nbsp;&nbsp;&nbsp;&nbsp;</tt>| _definestmt_ | ";"  
_connection_ &#58;&#58;= _elements_ _opt-conntail_ | _conntail_  
_opt-conntail_ &#58;&#58;= _conntail_ | _empty_  
_conntail_ &#58;&#58;= _arrow_ _elements_ _opt-conntail_ | _arrow_  
_arrow_ &#58;&#58;= "-&gt;" | "=&gt;"  
_elements_ &#58;&#58;= _element_ | _elements_ "," _element_  
_element_ &#58;&#58;= _opt-port_ _element-reference_ _opt-port_  
_element-reference_ &#58;&#58;= _element-name_  
<tt>&nbsp;&nbsp;&nbsp;&nbsp;</tt>| _element-name_ "&#58;&#58;" _class_ _opt-config_  
<tt>&nbsp;&nbsp;&nbsp;&nbsp;</tt>| _class_ _opt-config_  
<tt>&nbsp;&nbsp;&nbsp;&nbsp;</tt>| _group_  
_element-name_ &#58;&#58;= identifier  
_opt-port_ &#58;&#58;= "&#91;" _ports_ "&#93;" | _empty_  
_ports_ &#58;&#58;= portnumber | _ports_ "," portnumber  
_opt-config_ &#58;&#58;= "(" configstring ")" | _empty_  
_class_ &#58;&#58;= identifier | "{" _compounds_ "}"  
<tt>&nbsp;&nbsp;&nbsp;&nbsp;</tt>| "{" _compounds_ "||" "..." "}"  
_compounds_ &#58;&#58;= _compound_ | _compounds_ "||" _compound_  
_compound_ &#58;&#58;= _stmts_ | _opt-formals_ "|" _stmts_  
_opt-formals_ &#58;&#58;= _formals_ | _empty_  
_formals_ &#58;&#58;= _formal_ | _formals_ "," _formal_  
_formal_ &#58;&#58;= parameter | identifier parameter  
_group_ &#58;&#58;= "(" _stmts_ ")"  
_elementclassstmt_ &#58;&#58;= "elementclass" identifier _class_  
_requirestmt_ &#58;&#58;= "require" "(" configstring ")"  
_definestmt_ &#58;&#58;= "define" "(" configstring ")"  
_empty_ &#58;&#58;=

See Also
--------

**click**(1),
**click-install**(1),
**click.o**(8)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http&#58;//www.pdos.lcs.mit.edu/click/">http&#58;//www.pdos.lcs.mit.edu/click/</a>
