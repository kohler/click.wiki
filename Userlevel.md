click
=====

Click user-level driver

Synopsis
--------

**click**
&#91;<i>options</i>&#93;
&#91;<i>param</i>=<i>value</i> ...&#93;
&#91;<i>router-file</i>&#93;

Description
-----------

The
**click**
driver executes a Click modular router specification in a user-level
program. It reads a router configuration file, sets up the router according
to that file, and generally continues until interrupted. The router
configuration is written in the Click language (see
[<b>click</b>](Language)), and can contain dynamically loadable code, which
**click**
will link against before installing the configuration.

The
**click**
program can read and write packets from the network using Berkeley Packet
Filters—see
[<b>FromDevice.u</b>](FromDevice.u) and
[<b>ToDevice.u</b>](ToDevice.u). It can also read and write BPF dump files, such as those created by
**tcpdump**(1)—see [<b>FromDump</b>](FromDump) and
[<b>ToDump</b>](ToDump). The
[<b>InfiniteSource</b>](InfiniteSource) element, and others like it, may be useful for testing configurations
without affecting the network.

Options
-------

Arguments such as "NAME=value" set configuration parameters, overriding any
existing settings. Thus, "echo ’Message($MSG)’ | **click** MSG=Hi" will
print "Hi".

If any filename argument is a single dash "-",
**click**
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

* **-p** _port_

* **--port** _port_

    Open a
    [<b>ControlSocket</b>](ControlSocket) connection listening on TCP port
    _port_.
    ControlSockets allow users to connect to the router and call its read and
    write handlers remotely.  The names of added ControlSocket elements will be
    "click&#95;driver@@ControlSocket", "click&#95;driver@@ControlSocket@1",
    "click&#95;driver@@ControlSocket@2", and so forth.

* **-u** _file_

* **--unix-socket** _file_

    Open a
    [<b>ControlSocket</b>](ControlSocket) connection listening on a Unix socket, on file
    _file_.

* **-R**, **--allow-reconfigure**

    Provide a "hotconfig" handler, which allows remote
    [<b>ControlSocket</b>](ControlSocket) users, and elements within the router, to reconfigure the router
    dynamically. See
    [<b>click.o</b>](Linuxmodule)’s "/click/hotconfig" section for more information on hot-swapping.

* **-j** _N_

* **--threads** _N_

    Run with
    _N_
    threads.  Only available if Click was configured with the
    --enable-user-multithread option.

* **-a**

* **--affinity**

    Pin all threads to cores exclusively. Thread 0 to core 0, thread 1
    to core 1, ...

* **--dpdk DPDK_ARGS --**

    Run in DPDK mode, passing DPDK_ARGS to the DPDK EAL. Only available
    if Click was configured with the --enable-dpdk option. The options 
    --threads and -a will be ignored when using DPDK. Use the DPDK EAL
    -c or -l arguments instead. Please refer to the DPDK documentation
    for more informations about EAL arguments.

* **--simtime**

    Run in simulation time rather than real time, turning Click into an
    event-based simulator. In simulation time, the driver starts running at
    time 1000000000. Every request for the current time advances the simulated
    clock by 1 subsecond (either 1 microsecond or 1 nanosecond, depending on
    Click’s timestamp precision). The simulated clock jumps ahead to the next
    scheduled Timer event whenever a real-time Click process would block. This
    mode is particularly useful for tests.

* **-h** &#91;<i>element</i>.&#93;<i>handler</i>

* **--handler** &#91;<i>element</i>.&#93;<i>handler</i>

    After running the driver, call
    _element_’s
    read handler named
    _handler_,
    or the global read handler named
    _handler_,
    and print the result to standard output.  Each element has several generic
    handlers—for example,
    **config**
    returns the element’s configuration string and
    **class**
    returns the element’s class name.  Some elements have additional handlers;
    [<b>Counter</b>](Counter), for example, has
    **count** and **rate**
    handlers that return the number of packets arrived and the recent arrival
    rate in packets per second.  See
    [<b>click.o</b>](Linuxmodule) for more information on generic handlers, and the element documentation for
    more information on element-specific handlers.
    <br><br><i>element</i>
    may be a pattern that uses the shell’s globbing syntax (&#42;, ?, and
    &#91;...&#93;).  In this case,
    **click**
    will run each
    _handler_
    whose element’s name matches the pattern.
    _element_
    may also be an element class or interface name, such as "Queue" or "Storage";
    **click**
    will run each
    _handler_
    whose element has that class or interface.

* **-x** &#91;<i>element</i>.&#93;<i>handler</i>

* **--exit-handler** &#91;<i>element</i>.&#93;<i>handler</i>

    After running the driver, call
    _element_’s
    read handler named
    _handler_,
    or the global read handler named
    _handler_,
    and use the result as the
    **click**
    process exit value.  The handler should return an integer, which is used directly, or a boolean (true means 0, false means 1).

* **-o** _file_

* **--output** _file_

    Write a flattened version of the router configuration to
    _file_.
    The flattening process removes all compound elements and additional archive
    members.

* **-q**, **--quit**

    Do not run the driver. This option can be used to check a configuration for
    errors, or to check handler results (with the
    **--handler**
    option) without running the configuration.

* **-t**, **--time**

    Print the time it took to run the driver.

* **-w**, **--no-warnings**

    Do not print any warning messages.

* **-C** _path_

* **--clickpath** _path_

    Use
    _path_
    for CLICKPATH.

* **--help**

    Print usage information and exit.

* **--version**

    Print the version number and some quickie warranty information and exit.


Environment
-----------

The CLICK&#95;BACKTRACE environment variable controls Click’s printing of stack
backtraces.  Set CLICK&#95;BACKTRACE to 1 and Click will print a stack
backtrace immediately before crashing.

Bugs
----

If you get an unaligned access error, try running your configuration
through
[<b>click-align</b>](click-align) first.

See Also
--------

[<b>click-align</b>](click-align), [<b>click</b>](Language), [<b>click.o</b>](Linuxmodule), [<b>ControlSocket</b>](ControlSocket), [<b>FromDevice.u</b>](FromDevice.u), [<b>ToDevice.u</b>](ToDevice.u), [<b>FromDump</b>](FromDump), [<b>ToDump</b>](ToDump), **tcpdump**(1), [<b>InfiniteSource</b>](InfiniteSource)

Author
------

Eddie Kohler, kohler@seas.harvard.edu  
<a href="http://www.pdos.lcs.mit.edu/click/">http://www.pdos.lcs.mit.edu/click/</a>
