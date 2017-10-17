ControlSocket Element Documentation
===================================

NAME
----

**ControlSocket** — Click element;
opens control sockets for other programs

SYNOPSIS
--------

ControlSocket("TCP", PORTNUMBER &#91;, <em>keywords READONLY, PROXY, VERBOSE, LOCALHOST, RETRIES, RETRY&#95;WARNINGS</em>&#93;)<br />
ControlSocket("UNIX", FILENAME &#91;, <em>keywords</em>&#93;)

<strong>Ports</strong>: none<br />
<strong>Drivers</strong>: userlevel<br />

DESCRIPTION
-----------

Opens a control socket that allows other user-level programs to call read or
write handlers on the router. Depending on its configuration string,
ControlSocket will listen on TCP port PORTNUMBER, or on a UNIX-domain socket
named FILENAME. With the PROXY keyword argument, you can make ControlSocket speak to
a kernel driver; see below.

The "server" (that is, the ControlSocket element) speaks a relatively
simple line-based protocol. Commands sent to the server are single lines of
text; they consist of words separated by spaces. The server responds to
every command with at least one message line followed optionally by some
data. Message lines start with a three-digit response code, as in FTP. When
multiple message lines are sent in response to a single command, all but
the last begin with the response code and a hyphen (as in "200-Hello!");
the last line begins with the response code and a space (as in "200
Hello!").

The server will accept lines terminated by CR, LF, or CRLF. Its response
lines are always terminated by CRLF.

When a connection is opened, the server responds by stating its protocol
version number with a line like "Click::ControlSocket/1.3". The current
version number is 1.3. Changes in minor version number will only add commands
and functionality to this specification, not change existing functionality.

ControlSocket supports hot-swapping, meaning you can change configurations
without interrupting existing clients. The hot-swap will succeed only if the
old ControlSocket and the new ControlSocket have the same element name, and
the same socket type and port/filename parameters. Additionally, the new
ControlSocket must have RETRIES set to 1 or more, since the old ControlSocket
has already bound the relevant socket.

Keyword arguments are:

    

* READONLY — Boolean.  Disallows write handlers if true (it is false by
default).
* PROXY — String. Specifies an element proxy. When a user requests the value of handler
E.H, ControlSocket will actually return the value of &#96;PROXY.E.H'. This is
useful with elements like [KernelHandlerProxy](KernelHandlerProxy). Default is empty (no proxy).
* VERBOSE — Boolean. When true, ControlSocket will print messages whenever it accepts a
new connection or drops an old one. Default is false.
* LOCALHOST — Boolean. When true, a TCP ControlSocket will only accept connections from the
local host (127.0.0.1). Default is false.
* RETRIES — Integer. If greater than 0, ControlSocket won't immediately fail when it can't
open its socket. Instead, it will attempt to open the socket once a second
until it succeeds, or until RETRIES unsuccessful attempts (after which it will
stop the router). Default is 0.
* RETRY&#95;WARNINGS — Boolean. If true, ControlSocket will print warning messages every time it
fails to open a socket. If false, it will print messages only on the final
failure. Default is true.

The PORT argument for TCP ControlSockets can also be an integer followed by a
plus sign, as in "ControlSocket(TCP, 41930+)".  This means that the
ControlSocket should bind on some port <em>greater than or equal to</em> PORT.  If
PORT itself is in use, ControlSocket will try several nearby ports before
giving up.  This can be useful in tests.


SERVER COMMANDS
---------------

Many server commands
take a <em>handler</em> argument. These arguments name handlers, and take one of
three forms: <code><em>elementname</em>.<em>handlername</em></code> names a particular element's
handler; <code><em>elementnumber</em>.<em>handlername</em></code> also names an element handler, but
the element is identified by index, starting from 1; and <code><em>handlername</em></code>
names a global handler. (There are seven global read handlers, named
<code>version</code>, <code>list</code>, <code>classes</code>, <code>config</code>, <code>flatconfig</code>, <code>packages</code>, and
<code>requirements</code>. See click.o(8) for more information.)

    

* READ <em>handler</em> &#91;<em>params...</em>&#93;

    Call a read <em>handler</em>, passing the <em>params</em>, if any,
    as arguments, and return the results.
    On success, responds with a "success" message (response
    code 2xy) followed by a line like "DATA <em>n</em>". Here, <em>n</em> is a
    decimal integer indicating the length of the read handler data. The <em>n</em>
    bytes immediately following (the CRLF that terminates) the DATA line are
    the handler's results.

* READDATA <em>handler</em> <em>n</em> — Call a read <em>handler</em>, passing the <em>n</em> bytes immediately following (the CRLF
that terminates) the READDATA line as arguments, and return the results with
"DATA <em>n</em>" as in the READ command. Introduced in version 1.2 of the
ControlSocket protocol.
* 
READUNTIL <em>handler</em> <em>terminator</em>

    Call a read <em>handler</em> and return the results with "DATA <em>n</em>" as in the READ
    command. Parameters for <em>handler</em> are read from the input stream. Parameter
    reading stops at the first line that equals <em>terminator</em>. If <em>terminator</em> is
    not supplied, parameter reading stops at the first blank line. When searching
    for a terminator, ControlSocket removes trailing spaces from both
    <em>terminator</em> and the input lines. Introduced in version 1.3 of the
    ControlSocket protocol.

* 
WRITE <em>handler</em> <em>params...</em>

    Call a write <em>handler</em>, passing the <em>params</em>, if any, as arguments.

* WRITEDATA <em>handler</em> <em>n</em> — Call a write <em>handler</em>. The arguments to pass are the <em>n</em> bytes immediately
following (the CRLF that terminates) the WRITEDATA line.
* 
WRITEUNTIL <em>handler</em> <em>terminator</em>

    Call a write <em>handler</em>. The arguments to pass are the read from the input
    stream, stopping at the first line that equals <em>terminator</em>.

* CHECKREAD <em>handler</em> — Checks whether a <em>handler</em> exists and is readable. The return status is 200
for readable handlers, and an appropriate error status for non-readable
handlers or nonexistent handlers.
* CHECKWRITE <em>handler</em> — Checks whether a <em>handler</em> exists and is writable.
* 
LLRPC <em>llrpc</em> &#91;<em>n</em>&#93;

    Call an LLRPC <em>llrpc</em> and return the results. <em>Llrpc</em> should have the form
    <code><em>element</em>&#35;<em>hexnumber</em></code>. The <code><em>hexnumber</em></code> is the LLRPC number, from
    <code>\xFFclick/llrpc.h></code>, in hexadecimal network format. Translate <code>CLICK&#95;LLRPC</code>
    constants to network format by calling
    <code>CLICK&#95;LLRPC&#95;HTON(CLICK&#95;LLRPC&#95;...)</code>. If <em>n</em> is given, then the <em>n</em> bytes
    immediately following (the CRLF that terminates) the LLRPC line are passed in
    as an argument. The results are returned after a "DATA <em>nn</em>" line, as in
    READ.
    
    ControlSocket will not call an LLRPC unless it can determine (from the command
    number) how much data the LLRPC expects and returns. (Only "flat" LLRPCs may
    be called; they are declared using the &#95;CLICK&#95;IOC&#95;&#91;RWS&#93;F macros.)

* QUIT — Close the connection.

The server's response codes follow this pattern.

    

* 2xy — The command succeeded.
* 5xy — The command failed.

Here are some of the particular error messages:
      200 OK.
      220 OK, but the handler reported some warnings.
      500 Syntax error.
      501 Unimplemented command.
      510 No such element.
      511 No such handler.
      520 Handler error.
      530 Permission denied.
      540 No router installed.
ControlSocket is only available in user-level processes.



EXAMPLES
--------


      ControlSocket(unix, /tmp/clicksocket);



ELEMENT HANDLERS
----------------



    

* <strong>port</strong> (read-only) — Returns the ControlSocket's port number.  Only available for TYPE TCP.
* <strong>filename</strong> (read-only) — Returns the ControlSocket's UNIX socket filename.  Only available for TYPE
UNIX.




SEE ALSO
--------

[ChatterSocket](ChatterSocket), [KernelHandlerProxy](KernelHandlerProxy)



Generated by click-elem2man from <code>../elements/userlevel/controlsocket.hh:10</code> on 2017/10/17.
