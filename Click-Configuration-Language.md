# <a name="configuration-language" id="configuration-language">Configuration Language</a>

<div class="level1">

Click configuration language

</div>

## <a name="description" id="description">DESCRIPTION</a>

<div class="level2">

The Click language is used to describe Click router configurations.

Two fundamental statements suffice to describe any router: _declarations_ introduce elements, and _connections_ define packet flow between them. If you think of a Click router configuration as a directed graph of elements, declarations list the graph's vertices and connections list its edges.

A declaration looks like this:

_name_ :: _class_(_config_);

This introduces an element called _name_ that has element class _class_ and configuration arguments _config_.

A connection looks like this:

_name1_ [_port1_] -> [_port2_] _name2_;

This says that _name1_'s output port _port1_ connects _name2_'s input port _port2_. The two _name_s must refer to previously declared elements, and the two _port_s must be nonnegative integers.

Each element must be declared exactly once before being used in any connection. It is an error to declare an element name more than once in the same scope. It is not an error to repeat a connection, however.

Lexically, Click identifiers, such as element names and class names, are sequences of letters, numbers, underscores, at-signs, and slashes that do not begin or end with a slash. Configuration strings are sequences of characters delimited by parentheses, possibly including balanced parentheses and quoted strings. The semicolons that terminate statements are generally optional (in some cases described later they are required to avoid ambiguity). Lexical issues are described in more depth below.

Any configuration can be completely defined with these statements. The rest of the Click language offers extensive shorthand and abstraction features that simplify router programming.

</div>

## <a name="shorthand" id="shorthand">SHORTHAND</a>

### <a name="declaration-shorthand" id="declaration-shorthand">Declaration shorthand</a>

<div class="level3">

Declarations can omit empty configuration strings entirely, and can declare multiple elements using a comma-separated list of names:

_name_ :: _class_;  
_name1_, _name2_, ..., _nameN_ :: _class_(_config_);

You may also declare an element without specifying its name, in which case the system will choose an element name for you. Such elements are called _anonymous_. For example:

_class_(_config_);

is equivalent to

_generatedname_ :: _class_(_config_);

The _generatedname_ has the form '_class_@_number_', where the _number_ is chosen to make the name unique. These numbers are predictable: when the system parses a Click file twice, that file's anonymous elements will get the same generated name. Users may also declare elements with names like '_class_@_number_', though we suggest that users avoid the '@' character in their element names.

</div>

### <a name="connection-shorthand" id="connection-shorthand">Connection shorthand</a>

<div class="level3">

Connections can be strung together into a single statement if the output element of one is the same as the input element of the other:

_n1_ [_p1_] -> [_p2_] _x_ [_p3_] -> [_p4_] _n2_;

means

_n1_ [_p1_] -> [_p2_] _x_;  
_x_ [_p3_] -> [_p4_] _n2_;

If a port number is missing, [0] is implied. These two lines are equivalent:

_n1_ [0] -> [0] _n2_;  
_n1_ -> _n2_;

Elements may also be declared inside connections, either with names or anonymously. For instance,

... -> [_p1_] _name_ :: _class_(_config_) [_p2_] -> ...;

is equivalent to

_name_ :: _class_(_config_);  
... -> [_p1_] _name_ [_p2_] -> ...;

and

... -> [_p1_] _class_(_config_) [_p2_] -> ...;

is equivalent to

_generatedname_ :: _class_(_config_);  
... -> [_p1_] _generatedname_ [_p2_] -> ...;

</div>

### <a name="many-to-one-connections" id="many-to-one-connections">Many-to-one connections</a>

<div class="level3">

It is sometimes useful to connect many elements to the same port, for example a Discard. This is concisely specified with a many-to-one connection:

_n1_, _n2_, _n3_ -> _x_;

is equivalent to

_n1_ -> _x_;  
_n2_ -> _x_;  
_n3_ -> _x_;

Port numbers are supported:

_n1_ [_p1_], _n2_ [_p2_] -> [_p3_] _x_;

is equivalent to

_n1_ [_p1_] -> [_p3_] _x_;  
_n2_ [_p2_] -> [_p3_] _x_;

One-to-many connections are also allowed (the comma-separated list is on the right).

Declarations may occur within a many-to-one connection, but in this context each declaration applies only to one name. For example

_n1_, _n2_ :: _class_ -> _n3_;

means

_n2_ :: _class_;  
_n1_ -> _n3_;  
_n2_ -> _n3_;

Note that _n1_ was not declared.

</div>

### <a name="many-to-many-connections" id="many-to-many-connections">Many-to-many connections</a>

<div class="level3">

A many-to-many connection describes how many outputs connect to many inputs. One example might be connecting a simple Classifier. This code:

_c_ :: Classifier(00/01, 00/02, 00/03);  
_next_ :: _class_;  

_c_ [0] -> Paint(0) -> _next_;  
_c_ [1] -> Paint(1) -> _next_;  
_c_ [2] -> Paint(2) -> _next_;

can instead be written like this, using the '=>' many-to-many connector:

_c_ [0], _c_ [1], _c_ [2] => Paint(0), Paint(1), Paint(2) -> _next_;

or, even more concisely, either of the following:

_c_ [0,1,2] => Paint(0), Paint(1), Paint(2) -> _next_;  
_c_ => Paint(0), Paint(1), Paint(2) -> _next_;

A many-to-many connection matches output ports to input ports. There must be as many ports on the left as on the right. However, if one side has exactly one element and no port, the connection assigns that element's ports sequentially starting from 0.

</div>

### <a name="element-groups" id="element-groups">Element groups</a>

<div class="level3">

Element groups cleanly express small detours from a connection path. For example, consider:

_c_ :: Classifier(00/01);  
_x_ -> _c_ -> _y_;  
_c_ [1] -> Paint(1) -> _y_;

Expressing the detour with an element group preserves the configuration's overall linear flow:

_x_ -> _c_ :: Classifier(00/01) => (  
input [0] -> output;  
input [1] -> Paint(1) -> output  
) -> _y_;

An element group is one or more Click statements enclosed in parentheses. Within the parentheses, the special pseudoelements "input" and "output" refer to connections from outside the group. Click expands the group at parse time, so connections through "input" and "output" have no run-time overhead. The following five lines are equivalent:

_x_ -> _y_;  
_x_ -> ( input -> output ) -> _y_;  
_x_ -> ( [0] -> [0] ) -> _y_;  
_x_ -> (->) -> _y_;  
_x_ -> ( [0]->[0]; [1]->[1] ) => ( [0]->[0]; [1]->[1] ) -> _y_;

Lines three through five use the fact that Click infers "input" at the beginning of a connection, and "output" at the end of a connection, when element names are missing. (This language feature can require explicit semicolons to avoid ambiguity.) Line five also uses the fact that connections may be repeated without error (the line expands to "_x_ -> _y_; _x_ -> _y_"). It is an error to use an "input" pseudoelement's input ports or an "output" pseudoelement's output ports.

Element groups have implicit, overridable port specifications that list all their ports in sequential order. For example, these three lines are equivalent:

_x_ => ( [0]->[0]; [1]->[1] ) -> _y_;  
_x_ => [0,1] ( [0]->[0]; [1]->[1] ) [0,1] -> _y_;  
_x_ -> _y_; _x_ [1] -> _y_;

It is an error to define an element group with nonsequential ports, or to leave one or more of its ports unconnected:

_x_ => [0] ( [0]->[0]; [1]->Idle ) -> _y_; /* Error! */  
_x_ => ( [0]->[0]; [2]->Idle ) -> _y_; /* Error! */

An element group does not define a new scope. Its contents may refer to elements declared outside of the group, and declarations inside the group are visible after the group closes. This differs from compound elements, described next, which have a related syntax but additionally introduce a new scope.

</div>

## <a name="compound-elements" id="compound-elements">COMPOUND ELEMENTS</a>

<div class="level2">

A _compound element_ is a scoped collection of elements that behaves like a single element. A compound element can be used anywhere an element class is expected (that is, in a declaration or connection). Syntactically, a compound element is a set of Click statements enclosed in braces '{ }'. Inside the braces, the special names 'input' and 'output' represent connections from or to the outside. Before a router is put on line, compound elements are systematically expanded until none remain; thus, they have no run-time overhead.

Here are some examples. This code, with a compound element,

a -> { input -> X -> output } -> b;

expands to

a -> X -> b;

Here is a more complicated example, with multiple ports:

compound :: {  
input -> X -> output;  
input [1] -> Y -> [1] output;  
};  
a -> compound -> b;  
c -> [1] compound [1] -> d;

expands to

a -> X -> b;  
c -> Y -> d;

The "input" and "output" pseudoelements incur no run-time overhead.

The actual expansions will differ from these examples because the elements will have different names. A prefix is prepended to the components' names, providing locality relative to other names in the configuration. The new names have the form '_compoundname_/_componentname_', where _compoundname_ is the name of the compound element being expanded, and _componentname_ is the name of the component element inside that compound. For example,

compound :: { input -> x :: X -> output };  
a -> compound -> b;

is really expanded to

a -> compound/x :: X -> b;

For this purpose, anonymous compound elements are given constructed names like '@_number_'. Nothing prevents a user from declaring an element named like a compound element component. We suggest that users generally avoid using the "/" character in their element names.

It is an error to use an "input" pseudoelement's input ports or an "output" pseudoelement's output ports. It is also an error to leave an intermediate port unused -- for example, to use "input [0]" and "input [2]" but not "input [1]".

</div>

### <a name="the-elementclass-statement" id="the-elementclass-statement">The 'elementclass' statement</a>

<div class="level3">

The 'elementclass' statement lets the user name a frequently-occurring compound element, and use the name as if it were a primitive element class. Syntactically, it looks like this:

elementclass _identifier_ _compoundelement_ ;

After this statement, every occurrence of the _identifier_ will be replaced with the _compoundelement_. For example, this code, with an 'elementclass':

elementclass MyQueue {  
input -> Queue -> Shaper(1000) -> output;  
}  
q :: MyQueue;  
a -> q -> b;

is equivalent to this code, without it:

q :: { input -> Queue -> Shaper(1000) -> output };  
a -> q -> b;

which roughly expands to:

a -> Queue -> Shaper(1000) -> b;

The user can declare element classes that have the names of previously existing element classes:

elementclass Queue {  
input -> Queue -> Shaper(1000) -> output;  
}

Element classes are nonrecursive and lexically scoped, so the 'Queue' inside this definition refers to the original 'Queue'. The scope of an element class definition extends from immediately after its closing right brace to the end of the enclosing scope.

A variant of the elementclass statement makes synonyms for preexisting element classes. For example, this statement

elementclass MyQueue Queue;

makes MyQueue a synonym for Queue.

</div>

### <a name="configuration-parameters" id="configuration-parameters">Configuration parameters</a>

<div class="level3">

Compound elements may take configuration parameters, which are expanded into the configuration strings of its components. The parameters are named at the beginning of the compound element. Each parameter looks like a Perl variable -- a dollar sign followed by one or more letters, numbers, and underscores. For example, this compound element

{ $a, $b | ... }

takes two configuration parameters, named '$a' and '$b'. Keyword arguments are also supported. For example, this compound element

{ COUNT $count | ... }

takes a COUNT keyword parameter. Mismatched configuration parameters cause errors; for example:

{ $a, $b | ... } (1) // Error: too few arguments  
{ $a, $b | ... } (1, 2, 3) // Error: too many arguments  
{ COUNT $count | ... } (1) // Error: missing 'COUNT' parameter

The special keyword '__REST__' matches any additional arguments supplied to the compound element. For example:

{ $a, COUNT $count, __REST__ $rest | ... }  
(1, 2, COUNT 3, FOO 4)

This compound element will be expanded with '$a' set to '1', '$count' set to '3', and '$rest' set to '2, FOO 4'.

In a compound element definition, all positional parameters must precede any keyword parameters, and '__REST__', if present, must appear last of all.

As the compound is expanded, its components' configuration strings are searched for references to the parameters. Any such references are replaced with the supplied arguments. For example, this code:

... -> { $a | input ->  
A(1, $a, 3) -> output } (100) -> ...

expands to this:

... -> A(1, 100, 3) -> ...

You can avoid substitution by putting the dollar sign inside single quotes.

Use braces, like '${a}', to avoid including following letters in a variable name. Click also supports the shell-like '${VAR-DEFAULT}' syntax, which substitutes the value of '$VAR', or 'DEFAULT' if that variable was not set. See also PARAMETER DEFINITIONS, below.

</div>

### <a name="overloading" id="overloading">Overloading</a>

<div class="level3">

A single compound element may contain multiple overloaded definitions separated from one another by two vertical bars "`||`". Different definitions may have different numbers of input ports, different numbers of output ports, or different sets of configuration arguments. For example, this extended MyQueue compound element takes an optional capacity argument, just like Queue itself:

elementclass MyQueue {  
input -> Queue -> Shaper(1000) -> output;  
||  
$cap | input -> Queue($cap)  
-> Shaper(1000) -> output;  
}

For each use of an overloaded compound element, Click will choose the first definition that matches the provided number of input ports, number of output ports, and configuration arguments. It is an error if no definition matches these properties exactly.

It is also possible to extend an existing element class with new overloaded definitions with "`...`". For example, this definition introduces a two-argument version of Queue:

elementclass Queue {  
$cap, $rate | input -> Queue($cap)  
-> Shaper($rate) -> output;  
|| ...  
}

(The ellipsis in this example must be typed verbatim.) The overloadings visible at a given declaration are those that lexically precede that declaration. For example, the following example is an error since the two-argument version of Test is not visible at the declaration where it is required:

elementclass Test { $a | /* nothing */ }  
test :: Test(1, 2);  
elementclass Test { $a, $b | /* nothing */ || ... }

</div>

## <a name="configuration-strings" id="configuration-strings">CONFIGURATION STRINGS</a>

<div class="level2">

Click configuration strings are comma-separated lists of arguments, where each argument is a space-separated list of objects. This section describes some common object types. See the element documentation for argument types expected by a particular element.

Configuration strings may contain comments ('// ... EOL' and '/* ... */'), which are replaced with single space characters. Inside single- or double-quoted strings, commas, spaces, and comment-starting sequences lose their regular meaning and are treated as normal characters.

The most common object types are:

*   <div class="li">**Strings.** Any sequence of characters. Single- or double-quoted strings are allowed (and required, if the string contains a space or comma). Inside double-quoted strings, backslash substitutions are performed; see below. You can concatenate strings by juxtaposing them. For example, 'a"b"c' is equivalent to 'abc'.</div>

*   <div class="li">**Booleans.** '0', 'false', and 'no' mean false; '1', 'true', and 'yes' mean true.</div>

*   <div class="li">**Integers** preceded by an optional '+' or '-' sign. Decimal, octal (first digit '0'), and hexadecimal (starting with '0x') are allowed.</div>

*   <div class="li">**Real numbers** in decimal notation.</div>

*   <div class="li">**Times and delays** in decimal real notation, followed by an optional unit: 's'/'sec', 'ms', 'us', 'ns', 'm'/'min', 'h'/'hr'.</div>

*   <div class="li">**Bandwidths** in decimal real notation, followed by an optional unit: 'bps' or 'Bps' for bits or bytes per second, with an optional SI prefix 'k', 'M', or 'G'. The default unit is generally 'Bps'.</div>

*   <div class="li">**IP addresses** in the conventional 'n.n.n.n' form (for example, '18.26.4.15').</div>

*   <div class="li">**IP network prefixes** in the CIDR form 'n.n.n.n/k' (for example, '18.26.4/24').</div>

*   <div class="li">**IPv6 addresses** in any of the conventional forms (for example, '::', '1080::8:800:200C:417A', or '::18.26.4.15').</div>

*   <div class="li">**Ethernet addresses** in the standard 'x-x-x-x-x-x' form (for example, '0-a0-c9-9c-fd-9c'), or the more conventional '0:a0:c9:9c:fd:9c' form.</div>

*   <div class="li">**Element names.**</div>

Some elements, like _Classifier_, take arguments that don't fit any of these types. See the element documentation for details.

If the last argument in a configuration string is empty (containing only whitespace and comments), then it is ignored. Thus, 'Element(1, )', 'Element(1, /* comment */)', and 'Element(1)' behave exactly alike.

Configuration strings may also contain parameter references, such as '$interface'. The parameter values are substituted in. Parameters may be defined either by compound element arguments, by explicit 'define' statements, or on the command line.

</div>

### <a name="backslash-substitutions" id="backslash-substitutions">Backslash Substitutions</a>

<div class="level3">

The following backslash substitutions are performed inside double quotes. Additionally, as a special case, a bare data substitution sequence '\< ... >' acts as if it were enclosed in double quotes. (Inside single quotes, '\< ... >' is not special.)

1.  <div class="li">C-like substitutions. Specifically, '\a', '\b', '\t', '\n', '\v', '\f', '\r', '\\', and '\[1, 2, or 3 octal digits]' have their C meanings. '\x[any number of hex digits]' is replaced with the byte defined by the last 2 hex digits.</div>

2.  <div class="li">Data substitutions. An escape sequence '\< ... hex digits and spaces ... >' is replaced with the data represented by the hex digits. For example, the sequence '\< 48 45 4c 4C 4f >' is replaced with 'HELLO'.</div>

3.  <div class="li">Backlash-newline sequences ('\[LF]', '\[CR]', or '\[CR][LF]') are removed.</div>

4.  <div class="li">Any other '\[CHAR]' sequence is replaced with '[CHAR]'.</div>

</div>

## <a name="requirements" id="requirements">REQUIREMENTS</a>

<div class="level2">

The 'require' statement is used to link a configuration with optional packages and libraries. Its argument is a comma-separated list of requirements.

Packages, which are dynamic objects including new compiled element definitions, are included with 'require(package)' declarations:

require(package fastclassifier, package specialcode);

Installation programs can use the package names to find and upload any necessary package code. The required package names are also checked against a list of currently active packages when a configuration is installed. If any required packages are unavailable, an error is reported.

Libraries, which are Click configuration files that (for instance) might declare new compound element definitions, are included with 'require(library)' declarations:

require(library mycompounds.click);

Installation programs search CLICKPATH for the named library file. 'require(library)' can only be used at file scope, and a given library file is included at most once, no matter how many times it is mentioned in 'require' statements.

</div>

## <a name="parameter-definitions" id="parameter-definitions">PARAMETER DEFINITIONS</a>

<div class="level2">

Parameters are defined using the 'define' statement. Its argument is a comma-separated list of pairs, each pair consisting of a configuration variable and a value:

define($DEVNAME eth0, $COUNT 1);

This sets the '$DEVNAME' parameter to 'eth0' and the '$COUNT' parameter to '1'. Definitions are lexically scoped, so definitions inside a compound element are not visible outside it. However, all definitions in a given scope take place simultaneously, regardless of their ordering. The following two configurations have the same effect:

1) define($a 2); Message($a)  
2) Message($a); define($a 2)

It is an error to define a parameter more than once in any single scope. Click programs such as [userdriver](http://read.cs.ucla.edu:80/click/docs/userdriver "docs:userdriver") and [click-install](http://read.cs.ucla.edu:80/click/docs/click-install "docs:click-install") allow parameters to specified on the command line; these override any global parameters with the same names.

</div>

## <a name="lexical-issues" id="lexical-issues">LEXICAL ISSUES</a>

<div class="level2">

Click identifiers are nonempty sequences of letters, numbers, underscores '_', at-signs '@', and slashes '/' that do not begin or end with a slash. The system uses '@' and '/' for special purposes: '@' in constructed names for anonymous elements and prefixes, and '/' in names for components of compound elements. Users are discouraged from using these characters in their own identifiers. Identifiers are case-sensitive. No component of an identifier may consist solely of numbers; for example, '1/x' is an illegal identifier.

The keywords 'elementclass', 'require', 'provide', and 'define' may not be used as identifiers. The normal identifiers 'input' and 'output' have special meaning inside compound element definitions.

The following characters and multi-character sequences are single Click tokens:

-> => :: ; , ( ) [ ] { } | || ...

Whitespace (using the C definition) and comments separate Click tokens. Click uses C++-style comments: from '//' to the end of the line, or from '/*' to the next '*/'. Either form of comment terminates an identifier, so this Click fragment

an/identifier/with/slashes//too/many

has an identifier 'an/identifier/with/slashes' and a comment '//too/many'. No identifier contains two consecutive slashes.

Parameters, which are used in compound elements, look like Perl variables. A parameter consists of a dollar sign '/div> followed by one or more letters, numbers, and underscores.

A configuration string starts immediately following a left parenthesis '(', and continues up to the next unbalanced right parenthesis ')'. However, parentheses inside single or double quotes or comments do not affect balancing. Here are several examples; in each case, the configuration string consists of the text between the '#' marks (including the '#' marks themselves).

C1(#simple string#)  
C2(#string with (balanced parens)#)  
C3(#string with ")quoted" paren#)  
C4(#// end-of-line comment)  
still going!#)  
C5(#/* slash-star comment) */ and backslash \#)

A Click program may contain C preprocessor-style line directives. These lines start with '#' and have the form '# _linenumber_ "_filename_"' or '#line _linenumber_ "_filename_"'; they change the filenames and line numbers used for error messages. The filename portion is optional. Line directives are not recognized inside configuration strings.

</div>

## <a name="archives" id="archives">ARCHIVES</a>

<div class="level2">

Many Click programs also accept **ar**(1) archives as configurations. The archive must contain a member called 'config', which is treated as a Click-language configuration. The archive may also contain package code required by the configuration. The [click-install](http://read.cs.ucla.edu:80/click/docs/click-install "docs:click-install") and [userdriver](http://read.cs.ucla.edu:80/click/docs/userdriver "docs:userdriver") programs will decompose the archive and install any package code before installing the configuration itself. The [linuxmodule](http://read.cs.ucla.edu:80/click/docs/linuxmodule "docs:linuxmodule") kernel module will not accept archives; use [click-install](http://read.cs.ucla.edu:80/click/docs/click-install "docs:click-install").

</div>

## <a name="bnf-grammar" id="bnf-grammar">BNF GRAMMAR</a>

<div class="level2">

_stmts_ ::= _stmts_ _stmt_ | _empty_  
_stmt_ ::= _connection_  
| _elementclassstmt_ | _requirestmt_  
| _definestmt_ | ";"  
_connection_ ::= _elements_ _opt-conntail_ | _conntail_  
_opt-conntail_ ::= _conntail_ | _empty_  
_conntail_ ::= _arrow_ _elements_ _opt-conntail_ | _arrow_  
_arrow_ ::= "->" | "=>"  
_elements_ ::= _element_ | _elements_ "," _element_  
_element_ ::= _opt-port_ _element-reference_ _opt-port_  
_element-reference_ ::= _element-name_  
| _element-name_ "::" _class_ _opt-config_  
| _class_ _opt-config_  
| _group_  
_element-name_ ::= identifier  
_opt-port_ ::= "[" _ports_ "]" | _empty_  
_ports_ ::= portnumber | _ports_ "," portnumber  
_opt-config_ ::= "(" configstring ")" | _empty_  
_class_ ::= identifier | "{" _compounds_ "}"  
| "{" _compounds_ "||" "..." "}"  
_compounds_ ::= _compound_ | _compounds_ "||" _compound_  
_compound_ ::= _stmts_ | _opt-formals_ "|" _stmts_  
_opt-formals_ ::= _formals_ | _empty_  
_formals_ ::= _formal_ | _formals_ "," _formal_  
_formal_ ::= parameter | identifier parameter  
_group_ ::= "(" _stmts_ ")"  
_elementclassstmt_ ::= "elementclass" identifier _class_  
_requirestmt_ ::= "require" "(" configstring ")"  
_definestmt_ ::= "define" "(" configstring ")"  
_empty_ ::=

</div>

## <a name="see-also" id="see-also">SEE ALSO</a>

<div class="level2">

[userdriver](http://read.cs.ucla.edu:80/click/docs/userdriver "docs:userdriver"), [click-install](http://read.cs.ucla.edu:80/click/docs/click-install "docs:click-install"), [linuxmodule](http://read.cs.ucla.edu:80/click/docs/linuxmodule "docs:linuxmodule")

</div>

## <a name="author" id="author">AUTHOR</a>

<div class="level2">

Eddie Kohler, kohler@seas.harvard.edu  

</div>