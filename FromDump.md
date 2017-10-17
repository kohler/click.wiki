FromDump Element Documentation
==============================

NAME
----

**FromDump** — Click element;
reads packets from a tcpdump file

SYNOPSIS
--------

FromDump(FILENAME &#91;, <em>keywords</em> STOP, TIMING, SAMPLE, FORCE&#95;IP, START, START&#95;AFTER, END, END&#95;AFTER, INTERVAL, END&#95;CALL, FILEPOS, MMAP&#93;)

<strong>Ports</strong>: no inputs, 1-2 outputs<br />
<strong>Processing</strong>: agnostic, but output 1 is push<br />
<strong>Drivers</strong>: userlevel, ns<br />

DESCRIPTION
-----------

Reads packets from a file produced by &#96;tcpdump -w FILENAME' or [ToDump](ToDump) and
emits them from the output, optionally stopping the driver when there are no
more packets.

FromDump also transparently reads gzip- and bzip2-compressed tcpdump files, if
you have zcat(1) and bzcat(1) installed.

Keyword arguments are:

    

* STOP — Boolean.  If true, then FromDump will ask the router to stop when it is done
reading its tcpdump file (or the END time is reached).  Default is false.
* TIMING — Boolean. If true, then FromDump tries to maintain the timing of the original
packet stream. The first packet is emitted immediately; thereafter, FromDump
maintains the delays between packets. Default is false.
* SAMPLE — Unsigned real number between 0 and 1. FromDump will output each packet with
probability SAMPLE. Default is 1. FromDump uses fixed-point arithmetic, so the
actual sampling probability may differ substantially from the requested
sampling probability. Use the <code>sampling&#95;prob</code> handler to find out the actual
probability.
* FORCE&#95;IP — Boolean. If true, then FromDump will emit only IP packets with their IP header
annotations correctly set. (If FromDump has two outputs, non-IP packets are
pushed out on output 1; otherwise, they are dropped.) Default is false.
* START — Absolute time in seconds since the epoch. FromDump will output packets with
timestamps after that time.
* START&#95;AFTER — Argument is relative time in seconds (or supply a suffix like &#96;min', &#96;h').
FromDump will skip the first <em>T</em> seconds in the log.
* END — Absolute time in seconds since the epoch. FromDump will stop when encountering
a packet with timestamp at or after that time.
* END&#95;AFTER — Argument is relative time in seconds (or supply a suffix like &#96;min', &#96;h').
FromDump will stop at the first packet whose timestamp is at least <em>T</em>
seconds after the first timestamp in the log.
* INTERVAL — Argument is relative time in seconds (or supply a suffix like &#96;min', &#96;h').
FromDump will stop at the first packet whose timestamp is at least <em>T</em>
seconds after the first packet output.
* END&#95;CALL — Specify a handler to call once the end time is reached, or the dump runs out
of packets.  This defaults to '<em>FromDump</em>.active false'.  END&#95;CALL and STOP
are mutually exclusive.
* ACTIVE — Boolean. If false, then FromDump will not emit packets (until the &#96;<code>active</code>'
handler is written). Default is true.
* FILEPOS — File offset. If supplied, then FromDump will start emitting packets from
this (uncompressed) file position. This is dangerous; there's no cheap way
to check whether you got the offset wrong, and if you did get it wrong,
FromDump will emit garbage.
* MMAP — Boolean. If true, then FromDump will use [mmap](mmap) to access the tcpdump file.
This can result in slightly better performance on some machines. FromDump's
regular file discipline is pretty optimized, so the difference is often small
in practice. Default is true on most operating systems, but false on Linux.

You can supply at most one of START and START&#95;AFTER, and at most one of END,
END&#95;AFTER, and INTERVAL.

Only available in user-level processes.


NOTES
-----

By default, &#96;tcpdump -w FILENAME' dumps only the first 68 bytes of
each packet. You probably want to run &#96;tcpdump -w FILENAME -s 2000' or some
such.

FromDump sets packets' extra length annotations to any additional length
recorded in the dump.

FromDump is a notifier signal, active when the element is active and the dump
contains more packets.

If FromDump uses mmap, then a corrupt file might cause Click to crash with a
segmentation violation.


ELEMENT HANDLERS
----------------



    

* <strong>count</strong> (read-only) — Returns the number of packets output so far.

* <strong>reset&#95;counts</strong> (write-only)

    Resets "count" to 0.


* <strong>sampling&#95;prob</strong> (read-only)

    Returns the sampling probability (see the SAMPLE keyword argument).

* <strong>active</strong> (read/write) — Value is a Boolean.
* <strong>encap</strong> (read-only) — Returns the file's encapsulation type.
* <strong>filename</strong> (read-only) — Returns the filename supplied to FromDump.
* <strong>filesize</strong> (read-only) — Returns the length of the FromDump file, in bytes, or "-" if that length
cannot be determined (because the file was compressed, for example).
* <strong>filepos</strong> (read/write) — Returns or sets FromDump's position in the (uncompressed) file, in bytes.

* <strong>packet&#95;filepos</strong> (read-only)

    Returns the (uncompressed) file position of the last packet emitted, in bytes.
    This handler is useful for elements like [AggregateIPFlows](AggregateIPFlows) that can record
    statistics about portions of a trace; with packet&#95;filepos, they can note
    exactly where the relevant portion begins.


* <strong>extend&#95;interval</strong> (write-only)

    Text is a time interval. If END&#95;TIME or one of its cousins was specified, then
    writing to this handler extends END&#95;TIME by that many seconds. Also, ACTIVE is
    set to true.


* <strong>reset&#95;timing</strong> (write-only)

    Resets timing information.  Useful when TIMING is true and you skate around in
    the file by writing <code>filepos</code>.





SEE ALSO
--------

[ToDump](ToDump), [FromDevice.u](FromDevice.u), [ToDevice.u](ToDevice.u), [tcpdump](tcpdump), [mmap](mmap), [AggregateIPFlows](AggregateIPFlows),
[FromTcpdump](FromTcpdump)



Generated by click-elem2man from <code>../elements/userlevel/fromdump.hh:12</code> on 2017/10/17.
