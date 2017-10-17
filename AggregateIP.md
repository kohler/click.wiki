AggregateIP Element Documentation
=================================

NAME
----

**AggregateIP** — Click element;
sets aggregate annotation based on IP packet field

SYNOPSIS
--------

AggregateIP(FIELD, <em>KEYWORDS</em>)

<strong>Ports</strong>: 1 input, 1-2 outputs<br />
<strong>Processing</strong>: agnostic, but output 1 is push<br />
<strong>Drivers</strong>: userlevel<br />

DESCRIPTION
-----------

AggregateIP sets the aggregate annotation on every passing packet to a portion
of that packet's IP header, transport header, or payload, depending on the
value of the FIELD argument.

FIELD can be the name of a header field, like <code>"ip tos"</code>, or a general
offset-length specification, like <code>"ip&#91;8:2&#93;"</code>. Either form can be modified
with a mask, such as <code>"ip src/8"</code> or <code>"ip&#91;8:2&#93; &#38; 0x3F0"</code>.

The aggregate annotation value uses host byte order.

Valid header field names are <code>"ip vers"</code>, <code>"ip hl"</code>, <code>"ip tos"</code>, <code>"ip
dscp"</code>, <code>"ip ecn"</code>, <code>"ip len"</code>, <code>"ip id"</code>, <code>"ip off"</code> (the entire
fragmentation offset field), <code>"ip rf"</code>, <code>"ip df"</code>, <code>"ip mf"</code>, <code>"ip
fragoff"</code> (just the fragmentation offset value, without the RF, DF, and MF
bits), <code>"ip ttl"</code>, <code>"ip proto"</code>, <code>"ip sum"</code>, <code>"ip src"</code>, <code>"ip dst"</code>,
<code>"udp sport"</code>, <code>"udp dport"</code>, <code>"udp len"</code>, <code>"udp sum"</code>, <code>"tcp sport"</code>,
<code>"tcp dport"</code>, <code>"tcp seq"</code>, <code>"tcp ack"</code>, <code>"tcp hl"</code>, <code>"tcp flags"</code>,
<code>"tcp fin"</code>, <code>"tcp syn"</code>, <code>"tcp rst"</code>, <code>"tcp psh"</code>, <code>"tcp ackf"</code>, <code>"tcp
urg"</code>, <code>"tcp win"</code>, <code>"tcp sum"</code>, <code>"tcp urp"</code>, <code>"icmp type"</code>, <code>"icmp
code"</code>, and <code>"icmp sum"</code>.

General offset-length specifications begin with <code>"ip"</code>, <code>"transp"</code>, or
<code>"data"</code>, depending on whether the offset should be measured relative to the
IP header, transport header, or payload. (The names <code>"tcp"</code>, <code>"udp"</code>, and
<code>"icmp"</code> act like <code>"transp"</code>, but enforce the specified IP protocol.) Next
comes the offset and length, which can take several forms:

    

* <code>&#91;OFFSET:LENGTH&#93;</code> — The LENGTH bytes starting at byte OFFSET.
* <code>&#91;OFFSET1-OFFSET2&#93;</code> — From byte OFFSET1 to byte OFFSET2, inclusive.
* <code>&#91;OFFSET&#93;</code> — The single byte at OFFSET.

* <code>{OFFSET:LENGTH}</code>, <code>{OFFSET1-OFFSET2}</code>, <code>{OFFSET}</code>

    Similar, but OFFSETs and LENGTHs are measured in bits.


Finally, the mask can equal either &#96;<code>/NUM</code>', which means take the top NUM
bits of the field, or &#96;<code>&#38; MASK</code>', which means bitwise-and the field with
MASK. (MASK must contain exactly one set of contiguous 1 bits.)

Keyword arguments are:

    

* INCREMENTAL — Boolean. If true, then incrementally update the aggregate annotation: given a
field N bits wide with value V, and an old aggregate annotation of O, the new
aggregate annotation will equal (O &#42; 2^N) + V. Default is false.
* UNSHIFT&#95;IP&#95;ADDR — Boolean. If true, and the aggregated field lies within either the IP source or
destination address, then set the aggregate annotation to the masked portion
of that address without shifting. For example, consider a packet with source
address 1.0.0.0, and aggregate field <code>"ip src/8"</code>. Without UNSHIFT&#95;IP&#95;ADDR,
the packet will get aggregate annotation 1; with UNSHIFT&#95;IP&#95;ADDR, it will get
aggregate annotation 16777216. Default is false.




NOTES
-----

Packets lacking the specified field are pushed onto output 1, or dropped if
there is no output 1. A packet may lack a field because it is too short, it is
a fragment, or it has the wrong protocol. (<code>"tcp sport"</code>, for example, is
relevant only for first-fragment TCP packets; <code>"data"</code> specifications work
only for first-fragment TCP and UDP.)

The simple specifications <code>"sport"</code> and <code>"dport"</code> (no <code>"ip"</code>, <code>"tcp"</code>, or
<code>"udp"</code>) apply to either TCP or UDP packets.


EXAMPLES
--------

Here are a bunch of equivalent ways to ask for the top 8 bits of the IP source
address:
            AggregateIP(ip src/8)
            AggregateIP(ip src & 0xFF000000)
            AggregateIP(ip[12])
            AggregateIP("ip[12, 1]")        // protect comma
            AggregateIP("ip{96, 8}")
            AggregateIP(ip{96-103})



ELEMENT HANDLERS
----------------



    

* <strong>header</strong> (read-only) — Returns the header type AggregateIP is using: either "ip", "transp", or
"payload".

* <strong>bit&#95;offset</strong> (read-only)

    Returns the offset into the header of the start of the aggregated field, in
    bits.


* <strong>bit&#95;length</strong> (read-only)

    Returns the length of the aggregated field, in bits.





SEE ALSO
--------

[AggregateLength](AggregateLength), [AggregateIPFlows](AggregateIPFlows), [AggregateCounter](AggregateCounter), [AggregatePaint](AggregatePaint)



Generated by click-elem2man from <code>../elements/analysis/aggregateip.hh:8</code> on 2017/10/17.
