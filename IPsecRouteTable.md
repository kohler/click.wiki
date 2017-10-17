IPsecRouteTable Element Documentation
=====================================

NAME
----

**IPsecRouteTable** — Click element;
IP routing table superclass

SYNOPSIS
--------

IPsecRouteTable


DESCRIPTION
-----------

IPsecRouteTable defines an interface useful for implementing IPv4 route lookup
elements. It parses configuration strings -- see LinearIPLookup for an example
-- and calls virtual functions to add the resulting routes. A default <code>push</code>
function uses those virtual functions to look up routes and output packets
accordingly. There are also some functions useful for implementing handlers.
IPsecRouteTable also supports IPsec ESP tunnels between gateways.


PERFORMANCE
-----------

Click provides several elements that implement all or part of the IPsecRouteTable
interface.  Marko Zec has compared their performance, in terms of lookup speed
and memory size, for full BGP feeds; here are the results.

Methodology: 2.8GHz Pentium P4 CPU, 521K L2 cache, FreeBSD 4.10, userspace
Click.  [RangeIPsecLookup](RangeIPsecLookup) has two lookup tables, the larger of which is used only
at update time.  The "warm cache" numbers perform the same lookup several
times in a loop to populate the cache; only the last lookup's performance is
reported.
                  ICSI BGP dump, 150700 routes, 2 next-hops
     
             Element      | cycles  | lookups | setup | lookup
                          | /lookup | /sec    | time  | tbl. size
         -----------------+---------+---------+-------+----------------
         RadixIPLookup    |   1025  |  2.73M  | 0.59s |  5.8 MB
         DirectIPsecLookup   |    432  |  6.48M  | 0.74s | 33   MB
         RangeIPsecLookup    |    279  | 10.0 M  | 0.83s |  0.21MB (+33MB)
           " (warm cache) |     44  | 63.6 M  |   "   |    "       "
     
               routeviews.org dump, 167000 routes, 52 nexthops
     
             Element      | cycles  | lookups | setup | lookup
                          | /lookup | /sec    | time  | tbl. size
         -----------------+---------+---------+-------+----------------
         RadixIPLookup    |   1095  |  2.55M  | 0.67s |  6.6 MB
         DirectIPsecLookup   |    434  |  6.45M  | 0.77s | 33   MB
         RangeIPsecLookup    |    508  |  5.51M  | 0.88s |  0.51MB (+33MB)
           " (warm cache) |     61  | 45.9 M  |   "   |    "       "
The [RadixIPLookup](RadixIPLookup), DirectIPsecLookup, and [RangeIPsecLookup](RangeIPsecLookup) elements are well suited
for implementing large tables.  We also provide the LinearIPLookup,
StaticIPLookup, and SortedIPLookup elements; they are simple, but their O(N)
lookup speed is orders of magnitude slower.  [RadixIPLookup](RadixIPLookup) or DirectIPsecLookup
should be preferred for almost all purposes.
               1500-entry fraction of the ICSI BGP dump
     
             Method     | cycles  | lookups | setup | lookup
                        | /lookup | /sec    | time  | tbl. size
         ---------------+---------+---------+-------+----------
         LinearIPLookup |  12000  |  233K   |  10s  |   29 KB
         StaticIPLookup |  12000  |  233K   |  10s  |   29 KB
         SortedIPLookup |  12500  |  224K   |  38s  |   29 KB



INTERFACE
---------

These four IPsecRouteTable virtual functions should generally be overridden by
particular routing table elements.

    

* <code>int <strong>add&#95;route</strong>(const IPsecRoute&#38; r, bool set, IPsecRoute&#42; old&#95;route, ErrorHandler &#42;errh)</code>

    Add a route sending packets with destination addresses matching
    <code>r.addr/r.mask</code> to gateway <code>r.gw</code>, via output port <code>r.port</code>.  If a route
    for this exact prefix already exists, then the behavior depends on <code>set</code>.  If
    <code>set</code> is true, then any existing route is silently overwritten (after
    possibly being stored in <code>&#42;old&#95;route</code>); if <code>set</code> is false, the function
    should return <code>-EEXIST</code>.  Report errors to <code>errh</code>.  Should return 0 on
    success and negative on failure.  The default implementation reports an error
    "cannot add routes to this routing table".

* <code>int <strong>remove&#95;route</strong>(const IPsecRoute&#38; r, IPsecRoute&#42; old&#95;route, ErrorHandler &#42;errh)</code>

    Removes the route sending packets with destination addresses matching
    <code>r.addr/r.mask</code> to gateway <code>r.gw</code>, via the element's output port <code>r.port</code>.
    All four fields must match, unless <code>r.port</code> is less than 0, in which case
    only <code>r.addr/r.mask</code> must match.  If no route for that prefix exists, the
    function should return <code>-ENOENT</code>; otherwise, the old route should be stored
    in <code>&#42;old&#95;route</code> (assuming it's not null).  Any errors are reported to
    <code>errh</code>.  Should return 0 on success and negative on failure.  The default
    implementation reports an error "cannot delete routes from this routing
    table".

* <code>int <strong>lookup&#95;route</strong>(IPAddress dst, IPAddress &#38;gw&#95;return) const</code>

    Looks up the route associated with address <code>dst</code>. Should set <code>gw&#95;return</code> to
    the resulting gateway and return the relevant output port (or negative if
    there is no route). The default implementation returns -1.

* <code>String <strong>dump&#95;routes</strong>()</code>

    Returns a textual description of the current routing table. The default
    implementation returns an empty string.

The following functions, overridden by IPsecRouteTable, are available for use by
subclasses.

    

* <code>int <strong>configure</strong>(Vector\xFFString> &#38;conf, ErrorHandler &#42;)</code>

    The default implementation of <strong>configure</strong> parses <code>conf</code> as a list of routes,
    where each route is the space-separated list &#96;<code>address/mask &#91;gateway&#93;
    output</code>'. The routes are successively added to the element with <strong>add&#95;route</strong>.

* <code>void <strong>push</strong>(int port, Packet &#42;p)</code>

    The default implementation of <strong>push</strong> uses <strong>lookup&#95;route</strong> to perform IP
    routing lookup. Normally, subclasses implement their own <strong>push</strong> methods,
    avoiding virtual function call overhead.

* <code>static int <strong>add&#95;route&#95;handler</strong>(const String &#38;, Element &#42;, void &#42;, ErrorHandler &#42;)</code>

    This write handler callback parses its input as an add-route request
    and calls <strong>add&#95;route</strong> with the results. Normally hooked up to the &#96;<code>add</code>'
    handler.

* <code>static int <strong>remove&#95;route&#95;handler</strong>(const String &#38;, Element &#42;, void &#42;, ErrorHandler &#42;)</code>

    This write handler callback parses its input as a remove-route request and
    calls <strong>remove&#95;route</strong> with the results. Normally hooked up to the &#96;<code>remove</code>'
    handler.

* <code>static int <strong>ctrl&#95;handler</strong>(const String &#38;, Element &#42;, void &#42;, ErrorHandler &#42;)</code>

    This write handler callback function parses its input as a route control
    request and calls <strong>add&#95;route</strong> or <strong>remove&#95;route</strong> as directed. Normally hooked
    up to the &#96;<code>ctrl</code>' handler.

* <code>static String <strong>table&#95;handler</strong>(Element &#42;, void &#42;)</code>

    This read handler callback function returns the element's routing table via
    the <strong>dump&#95;routes</strong> function. Normally hooked up to the &#96;<code>table</code>' handler.




IPSEC ESP SUPPORT
-----------------


     Ports 0 and 1 must be connected to the proper IPSEC modules that handle incoming tunneled traffic and outgoing
tunneled traffic accordingly. All the routing table entries that refer to an IPSEC tunnel must use these ports respectively. Routing table entries that refer to an IPSEC ESP tunnel must have the following entries:
|SPI| |128-BIT ENCRYPTION&#95;KEY| |128-BIT AUTHENTICATION&#95;KEY| |REPLAY PROTECTION COUNTER| |OUT-OF-ORDER REPLAY WINDOW|
The encryption and authentication keys will generally be specified using
syntax such as <code>\\xFF0183 A947 1ABE 01FF FA04 103B B102<gt</code>>.
     This module uses 4 and 5 annotation space integers to pass Security Association Data between IPsec modules.



SEE ALSO
--------

[RadixIPLookup](RadixIPLookup), [RangeIPsecLookup](RangeIPsecLookup)



Generated by click-elem2man from <code>../elements/ipsec/ipsecroutetable.hh:10</code> on 2017/10/17.
