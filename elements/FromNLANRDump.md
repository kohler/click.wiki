FromNLANRDump Element Documentation
===================================

NAME
----

**FromNLANRDump** — Click element;
reads packets from an NLANR file

SYNOPSIS
--------

FromNLANRDump(FILENAME &#91;, <em>KEYWORDS</em>&#93;)

<strong>Ports</strong>: no inputs, 1-2 outputs<br />
<strong>Processing</strong>: agnostic, but output 1 is push<br />
<strong>Drivers</strong>: userlevel<br />

DESCRIPTION
-----------

Reads IP packets from a file in a format used for NLANR traces: either FR,
FR+, or TSH. Pushes them out the output, and optionally stops the driver when
there are no more packets.

FromNLANRDump also transparently reads gzip- and bzip2-compressed files, if
you have zcat(1) and bzcat(1) installed.

Keyword arguments are:

    

* FORMAT — String.  Should be either 'fr', 'fr+', 'tsh', or 'guess'.  Default is 'guess'.
* STOP — Boolean.  If true, then FromNLANRDump will ask the router to stop when it is
done reading its file (or the END time is reached).  Default is false.
* ACTIVE — Boolean. If false, then FromNLANRDump will not emit packets (until the
&#96;<code>active</code>' handler is written). Default is true.
* FORCE&#95;IP — Boolean. This argument is ignored; it's here for compatibility with [FromDump](FromDump)
and the like. FromNLANRDump behaves as if FORCE&#95;IP was set to true.
* START — Absolute time in seconds since the epoch. FromNLANRDump will output packets with
timestamps after that time.
* START&#95;AFTER — Argument is relative time in seconds (or supply a suffix like &#96;min', &#96;h').
FromNLANRDump will skip the first <em>T</em> seconds in the log.
* END — Absolute time in seconds since the epoch. FromNLANRDump will stop when
encountering a packet with timestamp at or after that time.
* END&#95;AFTER — Argument is relative time in seconds (or supply a suffix like &#96;min', &#96;h').
FromNLANRDump will stop at the first packet whose timestamp is at least <em>T</em>
seconds after the first timestamp in the log.
* INTERVAL — Argument is relative time in seconds (or supply a suffix like &#96;min', &#96;h').
FromNLANRDump will stop at the first packet whose timestamp is at least <em>T</em>
seconds after the first packet output.
* END&#95;CALL — Specify a handler to call once the end time is reached, or the dump runs out
of packets.  This defaults to '<em>FromNLANRDump</em>.active false'.  END&#95;CALL and
STOP are mutually exclusive.
* SAMPLE — Unsigned real number between 0 and 1. FromNLANRDump will output each packet with
probability SAMPLE. Default is 1. FromNLANRDump uses fixed-point arithmetic, so
the actual sampling probability may differ substantially from the requested
sampling probability. Use the <code>sampling&#95;prob</code> handler to find out the actual
probability.
* TIMING — Boolean. If true, then FromNLANRDump tries to maintain the inter-packet timing
of the original packet stream. False by default.
* MMAP — Boolean. If true, then FromNLANRDump will use [mmap](mmap) to access the tcpdump
file. This can result in slightly better performance on some machines.
FromNLANRDump's regular file discipline is pretty optimized, so the difference
is often small in practice. Default is true on most operating systems, but
false on Linux.
* FILEPOS — File offset. If supplied, then FromNLANRDump will start emitting packets from
this (uncompressed) file position. This is dangerous; if you get the offset
wrong, FromNLANRDump will emit garbage.

You can supply at most one of START and START&#95;AFTER, and at most one of END,
END&#95;AFTER, and INTERVAL.

Only available in user-level processes.


NOTES
-----

In TSH dumps, FromNLANRDump sets packets' link annotations to the link number
stored in the dump.


ELEMENT HANDLERS
----------------



    

* <strong>sampling&#95;prob</strong> (read-only)

    Returns the sampling probability (see the SAMPLE keyword argument).

* <strong>active</strong> (read/write) — Value is a Boolean.
* <strong>encap</strong> (read-only) — Returns "IP".
* <strong>filename</strong> (read-only) — Returns the filename supplied to FromNLANRDump.
* <strong>filesize</strong> (read-only) — Returns the length of the FromNLANRDump file, in bytes, or "-" if that length
cannot be determined (because the file was compressed, for example).
* <strong>filepos</strong> (read-only) — Returns FromNLANRDump's position in the (uncompressed) file, in bytes.
* 
<strong>packet&#95;filepos</strong> (read-only)

    Returns the (uncompressed) file position of the last packet emitted, in bytes.
    This handler is useful for elements like AggregateIPFlows that can record
    statistics about portions of a trace; with packet&#95;filepos, they can note
    exactly where the relevant portion begins.

* 
<strong>extend&#95;interval</strong> (write-only)

    Text is a time interval. If END&#95;TIME or one of its cousins was specified, then
    writing to this handler extends END&#95;TIME by that many seconds. Also, ACTIVE is
    set to true.





SEE ALSO
--------

[FromDump](FromDump), [ToDump](ToDump), [mmap](mmap)



Generated by click-elem2man from <code>../elements/analysis/fromnlanrdump.hh:11</code> on 2017/10/17.
