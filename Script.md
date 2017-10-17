Script Element Documentation
============================

NAME
----

**Script** — Click element;
script a Click router configuration

SYNOPSIS
--------

Script(INSTRUCTIONS...)

<strong>Ports</strong>: normally none<br />

DESCRIPTION
-----------

The Script element implements a simple scripting language useful for
controlling Click configurations.  Scripts can set variables, call handlers,
wait for prodding from other elements, and stop the router.


INSTRUCTIONS
------------

Each configuration argument is an <em>instruction</em> (except for optional
keywords; see below).  Script generally processes these instructions
sequentially.


### Handler Instructions

In all cases, text arguments are subject to substitutions; see below.  Many
instructions come in two forms, as in <code>set</code> and <code>setq</code>, <code>read</code> and
<code>readq</code>, and <code>write</code> and <code>writeq</code>.  The non-<code>q</code> forms perform
substitutions on the text, but do not remove any quotes from the result, while
the <code>q</code> forms perform substitutions and then remove a layer of quoting.  For
example, assuming the 'c.count' read handler returns 0:
       set x $(c.count)
       print $x             => 0
       set x "$(c.count)"
       print $x             => "0"
       setq x "$(c.count)"
       print $x             => 0


    

* '<code>set</code> VAR TEXT', '<code>setq</code> VAR TEXT'

    Sets the script variable $VAR to TEXT.

* '<code>init</code> VAR TEXT', '<code>initq</code> VAR TEXT'

    Initializes the script variable $VAR to TEXT.  The assignment happens exactly
    once, when the Script element is initialized.  Later the instruction has no
    effect.

* '<code>export</code> VAR &#91;TEXT&#93;', '<code>exportq</code> VAR &#91;TEXT&#93;'

    Like <code>init</code>, but also makes the value of script variable VAR available via a
    read handler named VAR.

* '<code>print</code> &#91;>FILE | >>FILE&#93; &#91;TEXT | HANDLER&#93;'

    Prints text, or the result of calling a read handler, followed by a newline.
    At user level, the text is written to the standard output, except that if the
    argument begins with > or >>, then the text is written or appended to the
    specified FILE.  In the kernel, the text is written to the system log.
    
    If <code>print</code>'s argument starts with a letter, '@', or '&#95;', then it is treated
    as a read handler.  Otherwise, a layer of quotes is removed and the result is
    printed.  For example, assuming the 'c.count' read handler returns "0":
           print c.count     => 0
    
           print "c.count"   => c.count
    
           print '"c.count"' => "c.count"
    
           set x c.count
    
           print $x          => c.count
    
           print $($x)       => 0
    


* '<code>printq</code> &#91;>FILE | >>FILE&#93; &#91;TEXT | HANDLER&#93;'

    Like <code>print</code>, but unquotes HANDLER

* '<code>printn</code> &#91;>FILE | >>FILE&#93; &#91;TEXT | HANDLER&#93;'

    Like <code>print</code>, but does not append a newline.

* '<code>printnq</code> &#91;>FILE | >>FILE&#93; &#91;TEXT | HANDLER&#93;'

    Like <code>printn</code>, but unquotes HANDLER

* '<code>read</code> HANDLER &#91;ARGS&#93;', '<code>readq</code> HANDLER &#91;ARGS&#93;'

    Call a read handler and print the handler name and result to standard error.  (In the kernel, the result is printed to the system log.)  For example, the
    configuration 'Idle -> c::Counter -> Idle; Script(read c.count)' would print
    print this to standard error:
           c.count:
    
           0
    Contrast the '<code>print</code>' instruction.


* '<code>write</code> HANDLER &#91;ARGS&#93;', '<code>writeq</code> HANDLER &#91;ARGS&#93;'

    Call a write handler.  The handler's return status is available in following
    instructions as the '$?' variable.




### Blocking Instructions



    

* '<code>pause</code> &#91;COUNT&#93;' — Block until the Script element's 'step' handler is called COUNT times.  COUNT
defaults to 1.
* '<code>wait</code> TIME' — Wait for TIME seconds, or until a step, whichever comes first; then go to the
next instruction.  TIME has microsecond precision.




### Control Instructions



    

* '<code>label</code> LABEL' — Defines a label named LABEL.
* 
'<code>goto</code> LABEL &#91;CONDITION&#93;'

    Transfers control to the named label.  Script elements detect loops; if an
    element's script appears to be looping (it executes 1000 goto instructions
    without blocking), the script is disabled.  If CONDITION is supplied, then the
    branch executes only when CONDITION is true.
    
    Also, '<code>goto exit &#91;CONDITION&#93;</code>' and '<code>goto end &#91;CONDITION&#93;</code>' end execution
    of the script, like '<code>exit</code>' and '<code>end</code>' respectively.  '<code>goto loop
    &#91;CONDITION&#93;</code>' transfers control to the first instruction, like '<code>loop</code>'.
    '<code>goto error &#91;CONDITION&#93;</code>' ends execution of the script with an error, like
    '<code>error</code>'.  '<code>goto stop &#91;CONDITION&#93;</code>' ends execution of the script and asks
    the driver to stop, like '<code>stop</code>'.

* '<code>loop</code>' — Transfers control to the first instruction.
* '<code>end</code>' — End execution of this script.  In signal scripts, '<code>end</code>' causes the script
to be reinstalled as a signal handler.  In packet scripts, '<code>end</code>' emits
the packet on output 0.  An implicit '<code>end</code>' is executed if execution falls
off the end of a script.
* '<code>exit</code>' — End execution of this script.  In signal scripts, '<code>exit</code>' will <em>not</em>
reinstall the script as a signal handler.  In packet scripts, '<code>exit</code>' will
drop the packet.
* '<code>stop</code>' — End execution of this script as by '<code>end</code>', and additionally ask the driver
to stop.  (A TYPE DRIVER Script, or [DriverManager](DriverManager) element, can intercept
this request.)
* 
'<code>return</code> &#91;VALUE&#93;', '<code>returnq</code> &#91;VALUE&#93;'

    End execution of this script.  In passive scripts, VALUE is returned as the
    value of the <code>run</code> handler.  In packet scripts, VALUE is the port on which
    the packet should be emitted.

* 
'<code>error</code> &#91;MSG&#93;', '<code>errorq</code> &#91;MSG&#93;'

    End execution of the script and indicate an error.  The optional error message
    MSG is reported if given.





SCRIPT TYPES
------------

Scripts come in several types, including active scripts, which start running
as soon as the configuration is loaded; passive scripts, which run only when
prodded; signal scripts, which run in response to a signal; and driver
scripts, which are active scripts that also control when the driver stops.

The optional TYPE keyword argument selects a script type. The types
are:

    

* <code>ACTIVE</code> — The script starts running as soon as the router is initialized. ACTIVE is
the default for Script elements without ports.
* 
<code>PASSIVE</code>

    The script runs in response to a handler, namely the <code>run</code> handler.
    Passive scripts can help build complex handlers from existing simple ones; for
    example, here's a passive script whose <code>s.run</code> read handler returns the sum
    of two Counter handlers.
           ... c1 :: Counter ... c2 :: Counter ...
    
           s :: Script(TYPE PASSIVE,
    
                  return $(add $(c1.count) $(c2.count)))
    Within the script, the <code>$args</code> variable equals the <code>run</code> handler's
    arguments.  <code>$1</code>, <code>$2</code>, etc. equal the first, second, etc. space-separated
    portions of <code>$args</code>, and <code>$&#35;</code> equals the number of space-separated
    arguments.


* <code>PACKET</code> — The script runs in response to a packet push or pull event. Within the
script, the <code>$input</code> variable equals the packet input port. The script's
return value is used as the output port number. PACKET is the default for
Script elements with ports.
* 
<code>PROXY</code>

    The script runs in response to <em>any</em> handler (except Script's predefined
    handlers).  Within the script, the <code>$0</code> variable equals the handler's name,
    and the <code>$write</code> variable is "true" if the handler was called as a write
    handler.  For example, consider:
           s :: Script(TYPE PROXY,
    
                  goto nota $(ne $0 a),
    
                  returnq "you called 'a'",
    
                  label nota,
    
                  goto notb $(ne $0 b),
    
                  returnq "you called 'b'",
    
                  label notb,
    
                  error bad handler);
    Calling the read handler "s.a" will return "you called 'a'", calling "s.b"
    will return "you called 'b'", and anything else will produce a "bad handler"
    error.


* <code>DRIVER</code> — The script manages the Click driver's stop events.  See [DriverManager](DriverManager) for
more information.
* <code>SIGNAL</code> SIGNO... — User-level only: The script runs in response to the signal(s) specified
by the SIGNO argument(s).  Each SIGNO can be an integer or a signal name, such
as INT or HUP.  Soon after the driver receives a named signal, this script
will run.  The signal handler is automatically blocked until the script runs.
The signal script will be reinstalled atomically as long as the script
completes without blocking.  If it blocks, however, the signal script will not
be installed from the blocking point until the script completes.  If multiple
Script elements select the same signal, all the scripts will run.




SUBSTITUTIONS
-------------

Text in most Script instructions undergoes variable substitution.  References
to script variables, such as '<code>$x</code>', are replaced by the variable text.
Additionally, the form '<code>$(HANDLER &#91;ARG...&#93;)</code>' can be used to interpolate a
read handler's value.  Variable and handler references can be nested inside
a '<code>$(...)</code>' block.  For example, the following script will print 0, 1, 2, 3,
and 4 on separate lines, then exit.  Note the use of Script's arithmetic
handlers.
       s :: Script(set x 0,
                   label begin_loop,
                   print $x,
                   set x $(s.add $x 1),
                   goto begin_loop $(s.lt $x 5),
                   stop);
This can be further shortened since local handler references do not require
the element name.  Thus, "$(s.add ...)" can be written "$(add ...)", as below.
       Script(set x 0,
              label begin_loop,
              print $x,
              set x $(add $x 1),
              goto begin_loop $(lt $x 5),
              stop);



ELEMENT HANDLERS
----------------



    

* <strong>step</strong> (write-only) — Advance the instruction pointer past the current blocking instruction (<code>pause</code> or <code>wait</code>).  A numeric argument will step past that many blocking instructions.
* <strong>goto</strong> (write-only) — Move the instruction pointer to the specified label.
* <strong>run</strong> (read/write) — Run the script.  If the script ends with a '<code>return</code>' instruction, then the
handler returns with that value.
* 
<strong>add</strong> (read with parameters)

    Useful for arithmetic.  Adds a space-separated list of integers; for example,
    '<code>add 10 5 2</code>' returns "<code>17</code>".  (At user level, the arithmetic and
    comparison operators can parse floating-point numbers as well as integers.)

* 
<strong>sub</strong> (read with parameters)

    Subtracts a space-separated list of
    numbers; for example, '<code>sub 10 5 2</code>' returns
    "<code>3</code>".

* 
<strong>min, max</strong> (read with parameters)

    Finds the minimum or maximum of a space-separated list of
    numbers; for example, '<code>max 5 10 2</code>' returns "<code>10</code>".

* 
<strong>mul, div, idiv</strong> (read with parameters)

    Multiplies or divides a space-separated list of numbers and returns the
    result.  At user level, the '<code>idiv</code>' handler truncates its result to an
    integer and returns that, whereas the '<code>div</code>' handler returns a
    floating-point number; in the kernel, '<code>idiv</code>' and '<code>div</code>' both perform
    integer division.

* 
<strong>mod, rem</strong> (read with parameters)

    Returns the remainder of two space-separated numbers; for example, '<code>mod 7 3</code>'
    returns "<code>1</code>".  '<code>mod</code>' expects integer operands and returns the integer
    modulus.  At user level, '<code>rem</code>' implements floating-point remainder; in the
    kernel, it is the same as '<code>mod</code>'.

* 
<strong>neg</strong> (read with parameters)

    Returns the negative of its numeric parameter.

* 
<strong>abs</strong> (read with parameters)

    Returns the absolute value of its numeric parameter.

* 
<strong>eq, ne, lt, gt, le, ge</strong> (read with parameters)

    Compares two parameters and returns the result.  For example, '<code>eq 10 0xA</code>'
    returns "<code>true</code>", and '<code>le 9 8</code>' returns "<code>false</code>".  If either parameter
    cannot be interpreted as a number, performs a string comparison in bytewise
    lexicographic order.  For example, '<code>eq 10x 10x</code>' returns "<code>true</code>".

* 
<strong>not</strong> (read with parameters)

    Useful for true/false operations.  Parses its parameter as a Boolean and
    returns its negation.

* 
<strong>and, or</strong> (read with parameters)

    Useful for true/false operations.  Parses all parameters as Booleans and
    returns their conjunction or disjunction, respectively.

* 
<strong>nand, nor</strong> (read with parameters)

    Like "not (and ...)" and "not (or ...)", respectively.

* 
<strong>if</strong> (read with parameters)

    Expects three space-separated parameters, the first a Boolean.  Returns the
    second parameter if the Boolean is true, or the third parameter if the Boolean
    is false.

* 
<strong>in</strong> (read with parameters)

    Returns true if the first space-separated argument equals any of the other
    arguments, using string comparison.  For example, '<code>in foo bar foo</code>'
    returns "<code>true</code>".

* 
<strong>sprintf</strong> (read with parameters)

    Parses its parameters as a space-separated list of arguments.  The first
    argument is a format string; the remaining arguments are formatted
    accordingly.  For example, '<code>sprintf "%05x" 127</code>' returns "<code>0007F</code>".

* 
<strong>random</strong> (read with parameters)

    Given zero arguments, returns a random integer between 0 and RAND&#95;MAX.  Given
    one argument N, returns a random integer between 0 and N-1.  Given two
    arguments N1 and N2, returns a random integer between N1 and N2.

* 
<strong>length</strong> (read with parameters)

    Returns the length of its parameter string as a decimal number.  For
    example, '<code>read abcdef</code>' returns "<code>5</code>".

* 
<strong>unquote</strong> (read with parameters)

    Returns its parameter string with one layer of quotes removed.

* 
<strong>readable, writable</strong> (read with parameters)

    Parses its parameters as a space-separated list of handler names.  Returns
    true if all the named handlers exist and are readable (or writable).

* <strong>now</strong> (read-only) — Returns the current timestamp.
* 
<strong>cat</strong> (read with parameters)

    User-level only.  Argument is a filename; reads and returns the file's
    contents.  This handler is not accessible via ControlSocket.

* 
<strong>catq</strong> (read with parameters)

    User-level only.  Like cat, but returns a quoted version of the file.

* 
<strong>kill</strong> (read with parameters)

    User-level only.  Argument is a signal ID followed by one or more process
    IDs.  Those processes are killed by that signal.  This handler is not
    accessible via ControlSocket.  The "$$" variable may be useful when calling
    <code>kill</code>; it expands to the driver's process ID.

* 
<strong>get</strong> (read with parameters)

    The argument is a variable name.  Returns the value of that script variable.

* <strong>set</strong> (write-only) — The argument is a variable name, followed by a value.  Sets the named variable
to that value.
* <strong>shift</strong> (write-only) — The argument is a variable name, which defaults to <code>args</code>.  Shifts the first
space-separated argument off the named variable and returns the result.




SEE ALSO
--------

[DriverManager](DriverManager)



Generated by click-elem2man from <code>../elements/standard/script.hh:9</code> on 2017/10/17.
