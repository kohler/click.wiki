IPClassifier Element Documentation
==================================

NAME
----

**IPClassifier** — Click element;
classifies IP packets by contents

SYNOPSIS
--------

IPClassifier(PATTERN&#95;1, ..., PATTERN&#95;N)

<strong>Ports</strong>: 1 input, any number of outputs<br />
<strong>Processing</strong>: push<br />

DESCRIPTION
-----------

Classifies IP packets according to [tcpdump](tcpdump)-like patterns. The
IPClassifier has N outputs, each associated with the corresponding pattern
from the configuration string. The input packets must have their IP header
annotation set; [CheckIPHeader](CheckIPHeader) and [MarkIPHeader](MarkIPHeader) do this.

Patterns are built from <em>pattern primitives</em>. The primitives
IPClassifier understands are:

    

* <strong>ip proto PROTO</strong> — PROTO is an IP protocol name (see below) or a valid IP protocol number.
Matches packets of the given protocol.
* 
<strong>&#91;SRCORDST&#93; host IPADDR</strong>

    IPADDR is an IP address and SRCORDST is 'src', 'dst', 'src or dst', or 'src
    and dst'. (If SRCORDST is missing, 'src or dst' is assumed.) Matches
    packets sent to and/or from the given address.

* 
<strong>&#91;SRCORDST&#93; net NETADDR</strong>

    NETADDR is an IP network address (either CIDR-style 'IPADDR/BITS' or
    'IPADDR mask MASK') and SRCORDST is as above. Matches packets sent to
    and/or from the given network.

* 
<strong>&#91;SRCORDST&#93; &#91;tcp | udp&#93; port PORT</strong>

    PORT is a TCP or UDP port name (see below) or number and SRCORDST is as
    above. Matches packets sent to and/or from the given TCP or UDP port. If
    you leave out 'tcp' or 'udp', then either TCP or UDP is accepted.

* <strong>ip vers VERSION</strong> — VERSION is a value between 0 and 15. Matches IP packets with the given
version.
* <strong>ip hl HL</strong> — HL is a value between 0 and 15. Matches IP packets with the given header
length.
* <strong>ip id ID</strong> — ID is a value between 0 and 65535. Matches IP packets with the given IP ID.
* <strong>ip tos TOS</strong> — TOS is a value between 0 and 255. Matches IP packets with the given TOS
value.
* <strong>ip dscp DSCP</strong> — DSCP is a value between 0 and 63. Matches IP packets with the given DSCP
value (the upper 6 bits of TOS).
* <strong>ip ect</strong> — Matches IP packets with ECN Capable Transport turned on.
* <strong>ip ce</strong> — Matches IP packets with ECN Congestion Experienced set.
* <strong>ip ttl TTL</strong> — TTL is a value between 0 and 255. Matches IP packets with the given TTL value.
* <strong>ip frag</strong> — Matches fragmented IP packets (that is, packets with the more-fragments bit
set and/or a nonzero fragment offset).
* <strong>ip unfrag</strong> — Equivalent to 'not ip frag'.
* <strong>tcp opt TCPOPT</strong> — TCPOPT is a TCP option name (see below). Matches TCP packets with the given
option.
* <strong>tcp win TCPWIN</strong> — TCPWIN is a TCP receive window length. Matches TCP packets with the given
window length. Note that window scaling is not applied.
* <strong>icmp type TYPE</strong> — TYPE is a value between 0 and 255 or an ICMP type name (see below). Matches
ICMP packets with the given ICMP type.
* 
<strong>ip&#91;POS:LEN&#93; VALUE</strong>

    Matches packets whose IP header field starting at byte position POS, and going
    on for LEN bytes, equals VALUE.  You can say <strong>ip&#91;POS&#93;</strong> instead of
    <strong>ip&#91;POS:1&#93;</strong>.

* 
<strong>transp&#91;POS:LEN&#93; VALUE</strong>

    Like <strong>ip&#91;POS:LEN&#93;</strong>, but for transport header fields.  You can also give
    particular transport protocols, such as <strong>tcp&#91;POS:LEN&#93;</strong>.

* 
<strong>&#91;SRCORDST&#93; ether host ETH</strong>

    Matches packets whose source and/or destination Ethernet address matches ETH.
    The packet's MAC header annotation must be set.

* <strong>true</strong> — Matches every packet.
* <strong>false</strong> — Matches no packets.

These primitives can be combined with the connectives 'and', 'or', and 'not'
(synonyms '&#38;&#38;', '||', and '!'), with the ternary operator '?:' (the colon
must be surrounded by spaces!), and with parentheses. For example, '(dst port
www or dst port ssh) and tcp opt syn'.

All primitives except <strong>tcp opt</strong> accept an optional OPERATION, '==' or '!=',
which can occur before the actual option.  If no OPERATION is specified, '=='
is assumed.  'src host == 10.0.0.10' matches packets whose source host is
10.0.0.10; 'src host != 10.0.0.10' matches packets whose source host <em>is not</em>
10.0.0.10.  Directives with integer values also support the '<', '>', '<=',
and '>=' operations.

For <strong>port</strong> and <strong>icmp type</strong> directives, 'DIRECTIVE != VALUE' is not the
same as 'not (DIRECTIVE == VALUE)'. For example, 'src tcp port != 5'
matches TCP packets whose source port is not 5, while '!(src tcp port ==
5)' matches non-TCP packets as well. (The 'src tcp port != 5' option is
effectively equivalent to 'tcp and not src tcp port 5'.) Similarly, 'icmp
type != 4' will not match non-ICMP packets. The same goes for the '<', '>',
'<=', and '>=' relations.

Most primitives also accept bitmasks: 'DIRECTIVE &#38; MASK &#91;&#91;OP&#93; VALUE&#93;'.  For
instance, 'src tcp port &#38; 10 == 8'.

The <strong>port</strong>, <strong>icmp type</strong>, and <strong>tcp opt</strong> directives will only match first
fragments.

You can omit a lot of this syntax. For example, instead of 'ip proto tcp',
you can just say 'tcp'; and similarly for 'port www' (just say 'www'), 'tcp
opt syn' (just say 'syn'), 'net 10.0.0.0/24' (just say '10.0.0.0/24'), and
'ip unfrag' (just say 'unfrag'). You can often eliminate repetitive
qualifiers, too: 'src port 80 or 81' is the same as 'src port 80 or src
port 81'.

A pattern consisting entirely of "-", "any", or "all" matches every packet.

The patterns are scanned in order, and the packet is sent to the output
corresponding to the first matching pattern. Thus more specific patterns
should come before less specific ones. You will get a warning if no packet
will ever match a pattern. Usually, this is because an earlier pattern is
more general, or because your pattern is contradictory ('src port www and
src port ftp').


NOTES
-----

Valid IP port names: 'echo', 'discard', 'daytime', 'chargen', 'ftp-data',
'ftp', 'ssh', 'telnet', 'smtp', 'domain', 'dns', 'bootps', 'bootpc',
'tftp', 'finger', 'www', 'pop3', 'sunrpc', 'auth', 'nntp', 'ntp',
'netbios-ns', 'netbios-dgm', 'netbios-ssn', 'snmp', 'snmp-trap', 'irc',
'imap3', 'https', 'rip', 'route', 'imaps', 'pop3s'

Valid IP protocol names: 'icmp', 'igmp', 'ipip', 'tcp', 'udp'

Valid TCP options: 'syn', 'fin', 'ack', 'rst', 'psh', 'urg'

Valid ICMP type names: 'echo-reply', 'unreachable', 'sourcequench',
'redirect', 'echo', 'routeradvert', 'routersolicit', 'timeexceeded',
'parameterproblem', 'timestamp', 'timestamp-reply', 'inforeq',
'inforeq-reply', 'maskreq', 'maskreq-reply'

This element correctly handles IP packets with options.

<strong>&#91;tcp | udp&#93; port</strong>, <strong>icmp type</strong>, <strong>tcp opt</strong>, and <strong>tcp win</strong> directives can
only be true on the first fragment of a fragmented packet.

Every IPClassifier element has an equivalent corresponding [IPFilter](IPFilter) element
and vice versa. Use the element whose syntax is more convenient for your
needs.


EXAMPLES
--------

For example,
      IPClassifier(10.0.0.0/24 and syn,
                   10.0.0.0/24 and fin ack,
                   10.0.0.0/24 and tcp,
                   -);
creates an element with four outputs. The first three outputs are for TCP
packets from net 10.0.0.x. SYN packets are sent to output 0, FIN packets
with the ACK bit set to output 1, and all other TCP packets to output 2.
The last output is for all other IP packets, and non-TCP packets from net
10.0.0.x.
      IPClassifier(dst tcp port 8000 or 8080,
                   dst tcp port > 1023,
                   tcp);
creates an element with three outputs. The first output is for TCP packets
destined for port 8000 or 8080; the second output is for TCP packets
destined for any other user port (that is, port > 1023); and the third
output is for all other TCP packets. Non-TCP packets are dropped.



ELEMENT HANDLERS
----------------



    

* <strong>program</strong> (read-only) — Returns a human-readable definition of the program the IPClassifier element
is using to classify packets. At each step in the program, four bytes
of packet data are ANDed with a mask and compared against four bytes of
classifier pattern.
* <strong>pattern0</strong> (read/write) — Returns or sets the element's pattern 0. There are as many <code>pattern</code>
handlers as there are output ports.




SEE ALSO
--------

[Classifier](Classifier), [IPFilter](IPFilter), [CheckIPHeader](CheckIPHeader), [MarkIPHeader](MarkIPHeader), [CheckIPHeader2](CheckIPHeader2),
[tcpdump](tcpdump)



Generated by click-elem2man from <code>../elements/ip/ipclassifier.hh:6</code> on 2017/10/17.
