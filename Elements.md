Elements
========

This page lists Click element classes that have manual page documentation.

**By function:** <a href="#basic-sources-and-sinks">Basic&nbsp;Sources&nbsp;and&nbsp;Sinks</a>&nbsp;- <a href="#basic-classification-and-selection">Basic&nbsp;Classification&nbsp;and&nbsp;Selection</a>&nbsp;- <a href="#basic-packet-transfer">Basic&nbsp;Packet&nbsp;Transfer</a>&nbsp;- <a href="#counters">Counters</a>&nbsp;- <a href="#timestamps">Timestamps</a>&nbsp;- <a href="#basic-packet-modification">Basic&nbsp;Packet&nbsp;Modification</a>&nbsp;- <a href="#packet-storage">Packet&nbsp;Storage</a>&nbsp;- <a href="#active-queue-management">Active&nbsp;Queue&nbsp;Management</a>&nbsp;- <a href="#packet-scheduling">Packet&nbsp;Scheduling</a>&nbsp;- <a href="#traffic-shaping">Traffic&nbsp;Shaping</a>&nbsp;- <a href="#information-elements">Information&nbsp;Elements</a>&nbsp;- <a href="#network-devices">Network&nbsp;Devices</a>&nbsp;- <a href="#host-and-socket-communication">Host&nbsp;and&nbsp;Socket&nbsp;Communication</a>&nbsp;- <a href="#ethernet">Ethernet</a>&nbsp;- <a href="#arp">ARP</a>&nbsp;- <a href="#ipv4">IPv4</a>&nbsp;- <a href="#ipv4-routing">IPv4&nbsp;Routing</a>&nbsp;- <a href="#icmp">ICMP</a>&nbsp;- <a href="#network-address-translation">Network&nbsp;Address&nbsp;Translation</a>&nbsp;- <a href="#tcp">TCP</a>&nbsp;- <a href="#udp">UDP</a>&nbsp;- <a href="#applications">Applications</a>&nbsp;- <a href="#trace-manipulation">Trace&nbsp;Manipulation</a>&nbsp;- <a href="#tcp-ip-measurement">TCP/IP&nbsp;Measurement</a>&nbsp;- <a href="#aggregates">Aggregates</a>&nbsp;- <a href="#ipv6">IPv6</a>&nbsp;- <a href="#ipsec">IPsec</a>&nbsp;- <a href="#crcs">CRCs</a>&nbsp;- <a href="#paint-annotations">Paint&nbsp;Annotations</a>&nbsp;- <a href="#annotations">Annotations</a>&nbsp;- <a href="#debugging">Debugging</a>&nbsp;- <a href="#control">Control</a>&nbsp;- <a href="#thread-management">Thread&nbsp;Management</a>&nbsp;- <a href="#regression-tests">Regression&nbsp;Tests</a>&nbsp;- <a href="#devices">devices</a>&nbsp;- <a href="#grid">Grid</a>&nbsp;- <a href="#packet-framing">packet&nbsp;framing</a>&nbsp;- <a href="#wifi">Wifi</a>&nbsp;- <a href="#wireless-accesspoint">Wireless&nbsp;AccessPoint</a>&nbsp;- <a href="#wireless-station">Wireless&nbsp;Station</a>&nbsp;- <a href="#miscellaneous">Miscellaneous</a>

**[Alphabetical list](#alphabetical-list)**

Basic Sources and Sinks
-----------------------

* **[Discard](Discard)** — drops all packets
* **[DiscardNoFree](DiscardNoFree)** — drops all packets, but does not free any of them.
* **[Idle](Idle)** — discards packets
* **[InfiniteSource](InfiniteSource)** — generates packets whenever scheduled
* **[RandomSource](RandomSource)** — generates random packets whenever scheduled
* **[RatedSource](RatedSource)** — generates packets at specified rate
* **[SimpleIdle](SimpleIdle)** — discards packets
* **[TimedSink](TimedSink)** — periodically pulls and drops a packet
* **[TimedSource](TimedSource)** — periodically generates a packet

Basic Classification and Selection
----------------------------------

* **[Bypass](Bypass)** — sends packet stream through optional bypass with zero overhead
* **[CheckLength](CheckLength)** — drops large packets
* **[Classifier](Classifier)** — classifies packets by contents
* **[HashSwitch](HashSwitch)** — classifies packets by hash of contents
* **[InputSwitch](InputSwitch)** — accepts packet stream from settable input
* **[RandomSample](RandomSample)** — samples packets with some probability
* **[RandomSwitch](RandomSwitch)** — sends packets to random outputs
* **[RoundRobinSwitch](RoundRobinSwitch)** — sends packets to round-robin outputs
* **[StaticSwitch](StaticSwitch)** — sends packet stream to fixed output
* **[StrideSwitch](StrideSwitch)** — sends packets to stride-scheduled outputs
* **[Suppressor](Suppressor)** — passes packets unchanged, optionally dropping some input ports
* **[Switch](Switch)** — sends packet stream to settable output

Basic Packet Transfer
---------------------

* **[Hub](Hub)** — duplicates packets like a hub
* **[Null](Null)** — null element: passes packets unchanged
* **[Null1](Null1)** — copy of [Null](Null)
* **[PullNull](PullNull)** — pull-only null element
* **[PushNull](PushNull)** — push-only null element
* **[Tee](Tee)** — duplicates packets

Counters
--------

* **[AverageCounter](AverageCounter)** — measures historical packet count and rate
* **[Counter](Counter)** — measures packet count and rate
* **[CycleCountAccum](CycleCountAccum)** — collects differences in cycle counters
* **[RoundTripCycleCount](RoundTripCycleCount)** — measures round trip cycles on a push or pull path
* **[SetCycleCount](SetCycleCount)** — stores cycle count in annotation

Timestamps
----------

* **[AdjustTimestamp](AdjustTimestamp)** — adjust the time in the packet's timestamp annotation
* **[SetTimestamp](SetTimestamp)** — store the time in the packet's timestamp annotation
* **[SetTimestampDelta](SetTimestampDelta)** — replace packet timestamps with deltas
* **[StoreTimestamp](StoreTimestamp)** — store packet timestamps in packet data
* **[StoreUDPTimeSeqRecord](StoreUDPTimeSeqRecord)**
* **[TimeFilter](TimeFilter)** — filter packets by timestamp
* **[TimeRange](TimeRange)** — monitor range of packet timestamps
* **[TimeSortedSched](TimeSortedSched)** — merge sorted packet streams by timestamp
* **[TimestampAccum](TimestampAccum)** — collects differences in timestamps

Basic Packet Modification
-------------------------

* **[Align](Align)** — aligns packet data
* **[Clipboard](Clipboard)** — copies data from one packet to another
* **[Pad](Pad)** — extend packet length
* **[RandomBitErrors](RandomBitErrors)** — changes packet data with some probability
* **[Resize](Resize)** — adjust packet length.
* **[StoreData](StoreData)** — changes packet data
* **[Strip](Strip)** — strips bytes from front of packets
* **[StripToNetworkHeader](StripToNetworkHeader)** — strips everything preceding network header
* **[Truncate](Truncate)** — limit packet length
* **[TruncateIPPayload](TruncateIPPayload)** — limit payload length
* **[Unstrip](Unstrip)** — unstrips bytes from front of packets

Packet Storage
--------------

* **[FrontDropQueue](FrontDropQueue)** — stores packets in drop-from-front FIFO queue
* **[MixedQueue](MixedQueue)** — stores packets in a FIFO/LIFO queue
* **[NotifierQueue](NotifierQueue)** — stores packets in a FIFO queue
* **[Queue](Queue)** — stores packets in a FIFO queue
* **[QuickNoteQueue](QuickNoteQueue)** — stores packets in a FIFO queue
* **[SimpleQueue](SimpleQueue)** — stores packets in a FIFO queue
* **[ThreadSafeQueue](ThreadSafeQueue)** — stores packets in a FIFO queue

Active Queue Management
-----------------------

* **[AdaptiveRED](AdaptiveRED)** — drops packets according to Adaptive RED
* **[CoDel](CoDel)** — drops packets according to CoDel
* **[RED](RED)** — drops packets according to RED

Packet Scheduling
-----------------

* **[DRRSched](DRRSched)** — pulls from inputs with deficit round robin scheduling
* **[PrioSched](PrioSched)** — pulls from priority-scheduled inputs
* **[PullSwitch](PullSwitch)** — forwards pull requests to settable input
* **[RoundRobinSched](RoundRobinSched)** — pulls from round-robin inputs
* **[RoundRobinUnqueue](RoundRobinUnqueue)** — pull-to-push converter
* **[SimplePrioSched](SimplePrioSched)** — pulls from priority-scheduled inputs
* **[SimplePullSwitch](SimplePullSwitch)** — forwards pull requests to settable input, without notification
* **[SimpleRoundRobinSched](SimpleRoundRobinSched)** — pulls from round-robin inputs
* **[StaticPullSwitch](StaticPullSwitch)** — forwards pull requests to fixed input
* **[StrideSched](StrideSched)** — pulls from stride-scheduled inputs

Traffic Shaping
---------------

* **[BandwidthMeter](BandwidthMeter)** — classifies packet stream by arrival rate
* **[BandwidthRatedSplitter](BandwidthRatedSplitter)** — splits flow of packets at specified bandwidth rate
* **[BandwidthRatedUnqueue](BandwidthRatedUnqueue)** — pull-to-push converter
* **[BandwidthShaper](BandwidthShaper)** — shapes traffic to maximum rate (bytes/s)
* **[Block](Block)** — drops packets with high rate
* **[Burster](Burster)** — pull-to-push converter
* **[CompareBlock](CompareBlock)** — drops packets out of rate range
* **[DelayShaper](DelayShaper)** — shapes traffic to meet delay requirements
* **[DelayUnqueue](DelayUnqueue)** — delay-inducing pull-to-push converter
* **[LinkUnqueue](LinkUnqueue)** — link emulator
* **[Meter](Meter)** — classifies packet stream by rate (pkt/s)
* **[RatedSplitter](RatedSplitter)** — splits flow of packets at specified rate
* **[RatedUnqueue](RatedUnqueue)** — pull-to-push converter
* **[Shaper](Shaper)** — shapes traffic to maximum rate (pkt/s)
* **[TimedUnqueue](TimedUnqueue)** — pull-to-push converter
* **[Unqueue](Unqueue)** — pull-to-push converter
* **[Unqueue2](Unqueue2)** (deprecated) — pull-to-push converter

Information Elements
--------------------

* **[AddressInfo](AddressInfo)** — specifies address information
* **[AlignmentInfo](AlignmentInfo)** — specifies alignment information
* **[AnnotationInfo](AnnotationInfo)** — Define names for packet annotations.
* **[ClickyInfo](ClickyInfo)** — stores information for the Clicky GUI
* **[FlowInfo](FlowInfo)** — specifies flow codes
* **[PortInfo](PortInfo)** — stores named TCP/UDP port information
* **[ScheduleInfo](ScheduleInfo)** — specifies scheduling parameters
* **[ScheduleLinux](ScheduleLinux)** — returns to Linux scheduler
* **[WirelessInfo](WirelessInfo)** — Tracks 802.11 configuration information (ssid, etc).

Network Devices
---------------

* **[DPDKInfo](DPDKInfo)** — Set DPDK global parameters.
* **[FromDevice](FromDevice)** — reads packets from network device (Linux kernel)
* **[FromDevice.u](FromDevice.u)** — reads packets from network device (user-level)
* **[FromDPDKDevice](FromDPDKDevice)** — reads packets from network device using Intel's DPDK (user-level)
* **[FromSimDevice.u](FromSimDevice.u)** — reads packets from a simulator device
* **[FromUserDevice](FromUserDevice)** — Emit packets written to a character device.
* **[PollDevice](PollDevice)** — polls packets from network device (kernel)
* **[ToDevice](ToDevice)** — sends packets to network device (Linux kernel)
* **[ToDevice.u](ToDevice.u)** — sends packets to network device (user-level)
* **[ToDPDKDevice](ToDPDKDevice)** — sends packets to network device using Intel's DPDK (user-level)
* **[ToSimDevice.u](ToSimDevice.u)** — sends packets to simulated network device
* **[ToUserDevice](ToUserDevice)** — Pass packets to user-level programs via a character device.

Host and Socket Communication
-----------------------------

* **[FromHost](FromHost)** — reads packets from Linux
* **[FromHost.u](FromHost.u)** — interface to /dev/net/tun or ethertap (user-level)
* **[FromRawSocket](FromRawSocket)** — reads raw IP packets from safe raw socket (user-level)
* **[FromSocket](FromSocket)** — reads data from socket (user-level)
* **[IPFlowRawSockets](IPFlowRawSockets)** — creates separate sockets for each TCP/UDP flow
* **[KernelFilter](KernelFilter)** — block kernel from handling packets
* **[KernelTap](KernelTap)** — interface to /dev/tap or ethertap (user-level)
* **[KernelTun](KernelTun)** — interface to /dev/tun or ethertap (user-level)
* **[McastSocket](McastSocket)** — a multicast UDP socket transport (user-level)
* **[RawSocket](RawSocket)** — transports raw IP packets via safe raw sockets (user-level)
* **[Socket](Socket)** — a socket transport (user-level)
* **[ToHost](ToHost)** — sends packets to Linux
* **[ToHost.u](ToHost.u)** — sends packets to Linux via Universal TUN/TAP device.
* **[ToHostSniffers](ToHostSniffers)** — sends packets to Linux packet sniffers
* **[ToRawSocket](ToRawSocket)** — sends IP packets through a safe raw socket (user-level)
* **[ToSocket](ToSocket)** — sends data to socket (user-level)

Ethernet
--------

* **[EnsureEther](EnsureEther)** — ensures that IP packets are Ethernet encapsulated
* **[EtherEncap](EtherEncap)** — encapsulates packets in Ethernet header
* **[EtherMirror](EtherMirror)** — swaps Ethernet source and destination
* **[EtherPauseSource](EtherPauseSource)** — creates and emits Ethernet 802.3x pause frames
* **[EtherRewrite](EtherRewrite)** — rewrite source and destination Ethernet address
* **[EtherSpanTree](EtherSpanTree)** — 802.1d Ethernet spanning tree implementation
* **[EtherSwitch](EtherSwitch)** — learning, forwarding Ethernet switch
* **[EtherVLANEncap](EtherVLANEncap)** — encapsulates packets in 802.1Q VLAN Ethernet header
* **[GetEtherAddress](GetEtherAddress)** — stores an ethernet address from a packet into an annotation.
* **[HostEtherFilter](HostEtherFilter)** — drops Ethernet packets sent to other machines
* **[ListenEtherSwitch](ListenEtherSwitch)** — learning, forwarding Ethernet switch with listen port
* **[SetEtherAddress](SetEtherAddress)** — sets ethernet address annotations
* **[SetVLANAnno](SetVLANAnno)** — sets VLAN annotation
* **[StoreEtherAddress](StoreEtherAddress)** — stores Ethernet address in packet
* **[StripEtherVLANHeader](StripEtherVLANHeader)** — strips 802.1Q VLAN Ethernet header
* **[VLANDecap](VLANDecap)** — strip VLAN information from Ethernet packets
* **[VLANEncap](VLANEncap)** — add VLAN information to Ethernet packets

ARP
---

* **[ARPFaker](ARPFaker)** — periodically generates an ARP reply
* **[ARPPrint](ARPPrint)** — pretty-prints ARP packets a la tcpdump
* **[ARPQuerier](ARPQuerier)** — encapsulates IP packets in Ethernet headers found via ARP
* **[ARPResponder](ARPResponder)** — generates responses to ARP queries
* **[ARPTable](ARPTable)** — stores IP-to-Ethernet mappings
* **[CheckARPHeader](CheckARPHeader)** — checks ARP header

IPv4
----

* **[AnonymizeIPAddr](AnonymizeIPAddr)** — anonymizes top-level IP addresses in passing packets
* **[CheckIPHeader](CheckIPHeader)** — checks IP header
* **[CheckIPHeader2](CheckIPHeader2)** — checks IP header, no checksum
* **[DecIPTTL](DecIPTTL)** — decrements IP time-to-live, drops dead packets
* **[EraseIPPayload](EraseIPPayload)** — erases IP packet payload
* **[FixIPSrc](FixIPSrc)** — sets IP source field if requested by annotation
* **[ForceIP](ForceIP)** — Fixes fields to make packets into legal IP packets.
* **[GetIPAddress](GetIPAddress)** — sets destination IP address annotation from packet data
* **[IP6Encap](IP6Encap)** — encapsulates packets in static IP6 header
* **[IPClassifier](IPClassifier)** — classifies IP packets by contents
* **[IPEncap](IPEncap)** — encapsulates packets in static IP header
* **[IPFilter](IPFilter)** — filters IP packets by contents
* **[IPFragmenter](IPFragmenter)** — fragments large IP packets
* **[IPGWOptions](IPGWOptions)** — processes router IP options
* **[IPInputCombo](IPInputCombo)** — input combo for IP routing
* **[IPMirror](IPMirror)** — swaps IP source and destination
* **[IPNameInfo](IPNameInfo)** — stores name information about IP packets
* **[IPOutputCombo](IPOutputCombo)** — output combo for IP routing
* **[IPPrint](IPPrint)** — pretty-prints IP packets
* **[IPReassembler](IPReassembler)** — Reassembles fragmented IP packets
* **[IPsecEncap](IPsecEncap)** — encapsulates packets in static IP header
* **[MarkIPCE](MarkIPCE)** — sets IP packets' ECN field to Congestion Experienced
* **[MarkIPHeader](MarkIPHeader)** — sets IP header annotation
* **[MarkMACHeader](MarkMACHeader)** — sets MAC header annotation
* **[SetIPAddress](SetIPAddress)** — sets destination IP address annotations
* **[SetIPChecksum](SetIPChecksum)** — sets IP packets' checksums
* **[SetIPDSCP](SetIPDSCP)** — sets IP packets' DSCP fields
* **[SetIPECN](SetIPECN)** — sets IP packets' ECN fields
* **[SetRandIPAddress](SetRandIPAddress)** — sets destination IP address annotations randomly
* **[StoreIPAddress](StoreIPAddress)** — stores IP address in packet
* **[StripIPHeader](StripIPHeader)** — strips outermost IP header
* **[UnstripDSRHeader](UnstripDSRHeader)** — restores DSR Header
* **[UnstripIPHeader](UnstripIPHeader)** — restores outermost IP header

IPv4 Routing
------------

* **[DirectIPLookup](DirectIPLookup)** — IP routing lookup using direct-indexed tables
* **[IPRouteTable](IPRouteTable)** — IP routing table superclass
* **[IPsecRouteTable](IPsecRouteTable)** — IP routing table superclass
* **[LinearIPLookup](LinearIPLookup)** — simple IP routing table
* **[LinuxIPLookup](LinuxIPLookup)** — interface to Linux's routing table
* **[RadixIPLookup](RadixIPLookup)** — IP lookup using a radix trie
* **[RangeIPLookup](RangeIPLookup)** — IP routing lookup through binary search in a very compact table
* **[RIPSend](RIPSend)** — periodically generates specified RIP II packet
* **[SortedIPLookup](SortedIPLookup)** (deprecated) — simple IP routing table
* **[StaticIPLookup](StaticIPLookup)** — simple static IP routing table

ICMP
----

* **[CheckICMPHeader](CheckICMPHeader)** — checks ICMP header on ICMP packets
* **[ForceICMP](ForceICMP)** — sets ICMP checksum
* **[ICMPError](ICMPError)** — generates ICMP error packets
* **[ICMPIPEncap](ICMPIPEncap)** — encapsulates packets in ICMP/IP headers
* **[ICMPPingEncap](ICMPPingEncap)** — encapsulates packets in ICMP ping headers
* **[ICMPPingResponder](ICMPPingResponder)** — responds to ICMP echo requests
* **[ICMPPingSource](ICMPPingSource)** — periodically sends ICMP echo requests

Network Address Translation
---------------------------

* **[FTPPortMapper](FTPPortMapper)** — manipulates [IPRewriter](IPRewriter) for FTP
* **[ICMPPingRewriter](ICMPPingRewriter)** — rewrites ICMP echo requests and replies
* **[ICMPRewriter](ICMPRewriter)** — rewrites ICMP packets based on IP rewriter mappings
* **[IPAddrPairRewriter](IPAddrPairRewriter)** — rewrites IP packets' addresses by address pair
* **[IPAddrRewriter](IPAddrRewriter)** — rewrites IP packets' addresses
* **[IPRewriter](IPRewriter)** — rewrites TCP/UDP packets' addresses and ports
* **[IPRewriterPatterns](IPRewriterPatterns)** — specifies shared [IPRewriter](IPRewriter) patterns
* **[RoundRobinIPMapper](RoundRobinIPMapper)** — round-robin mapper for [IPRewriter](IPRewriter)
* **[SourceIPHashMapper](SourceIPHashMapper)** — Source IP Hash mapper for [IPRewriter](IPRewriter)
* **[TCPRewriter](TCPRewriter)** — rewrites TCP packets' addresses, ports, and sequence numbers
* **[UDPRewriter](UDPRewriter)** — rewrites TCP/UDP packets' addresses and ports

TCP
---

* **[BufferConverter](BufferConverter)** — converts TCP packets to/from buffers through handlers
* **[CheckTCPHeader](CheckTCPHeader)** — checks TCP header on TCP/IP packets
* **[CopyTCPSeq](CopyTCPSeq)** — sets TCP sequence number
* **[FastTCPFlows](FastTCPFlows)** — creates packets flows with static TCP/IP/Ethernet headers
* **[ForceTCP](ForceTCP)** — sets TCP packet fields
* **[RFC2507Comp](RFC2507Comp)** — RFC2507 IPv4/TCP header compressor.
* **[RFC2507Decomp](RFC2507Decomp)** — RFC2507 IPv4/TCP header decompressor.
* **[SetTCPChecksum](SetTCPChecksum)** — sets TCP packets' checksums
* **[TCPAck](TCPAck)** — acknowledge TCP packets
* **[TCPBuffer](TCPBuffer)** — buffer TCP packets
* **[TCPConn](TCPConn)** — manage tcp connections
* **[TCPDemux](TCPDemux)** — demultiplexes TCP flows
* **[TCPFragmenter](TCPFragmenter)** — fragments TCP packets to a maximum TCP payload size
* **[TCPIPSend](TCPIPSend)** — generates TCP/IP packets when requested
* **[TCPReflector](TCPReflector)** — pretend to be a TCP server
* **[ToyTCP](ToyTCP)**

UDP
---

* **[CheckUDPHeader](CheckUDPHeader)** — checks UDP header on UDP/IP packets
* **[CopyFlowID](CopyFlowID)** — sets UDP/TCP flow ID
* **[DynamicUDPIPEncap](DynamicUDPIPEncap)** — encapsulates packets in dynamic UDP/IP headers
* **[FastUDPFlows](FastUDPFlows)** — creates packets flows with static UDP/IP/Ethernet headers
* **[FastUDPSource](FastUDPSource)** — creates packets with static UDP/IP/Ethernet headers
* **[FastUDPSource](FastUDPSource)** — creates packets with static UDP/IP/Ethernet headers
* **[FastUDPSourceIP6](FastUDPSourceIP6)** — creates packets with static UDP/IP6/Ethernet headers
* **[ForceUDP](ForceUDP)** — sets UDP packet fields
* **[SetUDPChecksum](SetUDPChecksum)** — sets UDP packets' checksums
* **[UDPIP6Encap](UDPIP6Encap)** — encapsulates packets in static UDP/IP6 headers
* **[UDPIPEncap](UDPIPEncap)** — encapsulates packets in static UDP/IP headers

Applications
------------

* **[WebGen](WebGen)**

Trace Manipulation
------------------

* **[FromCapDump](FromCapDump)** — reads packets from a 'cap' output file
* **[FromDAGDump](FromDAGDump)** — reads packets from a DAG/ERF file
* **[FromDump](FromDump)** — reads packets from a tcpdump file
* **[FromIPSummaryDump](FromIPSummaryDump)** — reads packets from an IP summary dump file
* **[FromNetFlowSummaryDump](FromNetFlowSummaryDump)** — reads packets from a NetFlow summary file
* **[FromNLANRDump](FromNLANRDump)** — reads packets from an NLANR file
* **[FromTcpdump](FromTcpdump)** — reads packets from an ASCII tcpdump output file
* **[SimPacketAnalyzer](SimPacketAnalyzer)** — superclass for entering packet analyses in an ns2 trace
* **[ToDump](ToDump)** — writes packets to a tcpdump file
* **[ToIPFlowDumps](ToIPFlowDumps)** — creates separate trace files for each TCP/UDP flow
* **[ToIPSummaryDump](ToIPSummaryDump)** — writes packet summary information to an ASCII file
* **[ToSimTrace](ToSimTrace)** — adds trace entries to an ns2 trace file

TCP/IP Measurement
------------------

* **[AggregateIP](AggregateIP)** — sets aggregate annotation based on IP packet field
* **[AggregateIPAddrPair](AggregateIPAddrPair)** — sets aggregate annotation based on IP source/destination address pair
* **[AggregateIPFlows](AggregateIPFlows)** — sets aggregate annotation based on flow
* **[IPRateMonitor](IPRateMonitor)** — measures coming and going IP traffic rates

Aggregates
----------

* **[AggregateCounter](AggregateCounter)** — counts packets per aggregate annotation
* **[AggregateFilter](AggregateFilter)** — filters packets based on aggregate annotation
* **[AggregateFirst](AggregateFirst)** — lets through first packet per aggregate annotation
* **[AggregateLast](AggregateLast)** — lets through last packet per aggregate annotation
* **[AggregateLength](AggregateLength)** — sets aggregate annotation based on packet length
* **[AggregatePacketCounter](AggregatePacketCounter)** — counts packets per packet number and aggregate annotation
* **[AggregatePaint](AggregatePaint)** — sets aggregate annotation based on paint annotation

IPv6
----

* **[AddressTranslator](AddressTranslator)** — translates IPv6/ICMPv6, TCP, and UDP packets' addresses and ports
* **[CheckIP6Header](CheckIP6Header)**
* **[DecIP6HLIM](DecIP6HLIM)**
* **[GetIP6Address](GetIP6Address)**
* **[ICMP6Error](ICMP6Error)**
* **[IP6Fragmenter](IP6Fragmenter)**
* **[IP6Mirror](IP6Mirror)** — swaps IP6 source and destination
* **[IP6NDAdvertiser](IP6NDAdvertiser)**
* **[IP6NDSolicitor](IP6NDSolicitor)**
* **[IP6Print](IP6Print)** — pretty-prints IP6 packets
* **[LookupIP6Route](LookupIP6Route)**
* **[MarkIP6Header](MarkIP6Header)**
* **[ProtocolTranslator46](ProtocolTranslator46)** — translate IP/ICMP, TCP, and UDP packets between IPv4 and IPv6 protocols
* **[ProtocolTranslator64](ProtocolTranslator64)** — translate IP/ICMP, TCP, and UDP packets from the IPv6 to the IPv4 protocol
* **[SetIP6Address](SetIP6Address)**
* **[SetIP6DSCP](SetIP6DSCP)** — sets IP6 packets' DSCP fields

IPsec
-----

* **[IPsecAES](IPsecAES)** — encrypt packet using DES-CBC
* **[IPsecAuthHMACSHA1](IPsecAuthHMACSHA1)** — verify SHA1 authentication digest.
* **[IPsecAuthSHA1](IPsecAuthSHA1)** — verify SHA1 authentication digest.
* **[IPsecDES](IPsecDES)** — encrypt packet using DES-CBC
* **[IPsecESPEncap](IPsecESPEncap)** — apply IPSec encapsulation
* **[IPsecESPUnencap](IPsecESPUnencap)** — removes IPSec encapsulation
* **[RadixIPsecLookup](RadixIPsecLookup)** — IP lookup using a radix trie

CRCs
----

* **[CheckCRC32](CheckCRC32)** — checks packet CRC32s
* **[SetCRC32](SetCRC32)** — calculates CRC32 and prepends to packet

Paint Annotations
-----------------

* **[CheckPaint](CheckPaint)** — checks packets' paint annotation
* **[Paint](Paint)** — sets packet paint annotations
* **[PaintSwitch](PaintSwitch)** — sends packet stream to output chosen per-packet
* **[PaintTee](PaintTee)** — duplicates packets with given paint annotation

Annotations
-----------

* **[DropBroadcasts](DropBroadcasts)** — drops link-level broadcast and multicast packets
* **[SetAnnoByte](SetAnnoByte)** — sets packet user annotations
* **[SetPacketType](SetPacketType)** — sets packet type annotation

Debugging
---------

* **[Error](Error)** — always fails
* **[Print](Print)** — prints packet contents
* **[Print80211](Print80211)** — prints Aironet header contents
* **[PrintAiro](PrintAiro)** — Prints raw Aironet header contents including 802.11 PLCP information,
returns the underlying 802.11 packet.
* **[PrintTXFeedback](PrintTXFeedback)**
* **[PrintWifi](PrintWifi)**

Control
-------

* **[BlockThread](BlockThread)** — provides handler for blocking thread execution
* **[ChangeUID](ChangeUID)** — relinquish root privilege
* **[ChatterSocket](ChatterSocket)** — reports chatter messages to connected sockets
* **[ControlSocket](ControlSocket)** — opens control sockets for other programs
* **[DriverManager](DriverManager)** — a [Script](Script) that manages driver stop events
* **[KernelHandlerProxy](KernelHandlerProxy)** — proxies kernel module handlers at user level
* **[Message](Message)** — prints a message on configuration
* **[ProgressBar](ProgressBar)** — prints a progress bar to standard error
* **[QuitWatcher](QuitWatcher)** — stops router processing
* **[RandomSeed](RandomSeed)** — sets random seed
* **[Script](Script)** — script a Click router configuration

Thread Management
-----------------

* **[BalancedThreadSched](BalancedThreadSched)** — bin packing scheduler
* **[CPUQueue](CPUQueue)** — stores packets in FIFO queues.
* **[CPUSwitch](CPUSwitch)** — classifies packets by cpu
* **[LookupIPRouteMP](LookupIPRouteMP)** — simple static IP routing table
* **[MSQueue](MSQueue)** (deprecated) — stores packets in a FIFO queue
* **[SpinlockAcquire](SpinlockAcquire)** — acquires spinlock
* **[SpinlockInfo](SpinlockInfo)** — specifies names of spinlocks
* **[SpinlockPush](SpinlockPush)** — acquires a spinlock, push the packets then release the lock
* **[SpinlockRelease](SpinlockRelease)** — releases spinlock
* **[StaticThreadSched](StaticThreadSched)** — specifies element and thread scheduling parameters
* **[ThreadMonitor](ThreadMonitor)** — print out thread status

Regression Tests
----------------

* **[BigHashMapTest](BigHashMapTest)** — runs regression tests for BigHashMap
* **[BigintTest](BigintTest)** — Test multiple-precision multiply and divide with some simple tests.
* **[BitvectorTest](BitvectorTest)** — runs regression tests for Bitvector
* **[CheckPacket](CheckPacket)** — check packets against a specification
* **[CLPTest](CLPTest)** — runs regression tests for CLP command line parser
* **[ComparePackets](ComparePackets)** — compare packets in pairs
* **[ConfParseTest](ConfParseTest)** — run regression tests for configuration parsing
* **[CryptoTest](CryptoTest)** — runs regression tests for cryptography functions
* **[DequeTest](DequeTest)** — runs regression tests for Deque
* **[ErrorTest](ErrorTest)** — runs regression tests for error handling
* **[FunctionTest](FunctionTest)** — runs regression tests for other Click functions
* **[HandlerTask](HandlerTask)** — associated with a do-nothing Task
* **[HashTableTest](HashTableTest)** — runs regression tests for HashTable<K, V>
* **[HeapTest](HeapTest)** — runs regression tests for heap functions
* **[JsonTest](JsonTest)** — runs regression tests for Json
* **[ListTest](ListTest)** — runs regression tests for List<T, link>
* **[MTDieTest](MTDieTest)** — Runs regression tests for router stopping in multithreaded Click.
* **[NeighborhoodTest](NeighborhoodTest)** — check ElementNeighborhoodVisitor functionality
* **[NotifierDebug](NotifierDebug)** — useful for debugging notification
* **[NotifierTest](NotifierTest)** — run regression tests for Notifier
* **[NullTask](NullTask)** — associated with a do-nothing Task
* **[PacketTest](PacketTest)** — runs regression tests for Packet
* **[QueueThreadTest1](QueueThreadTest1)** — runs regression tests for Queue threading
* **[QueueThreadTest2](QueueThreadTest2)** — runs regression tests for Queue threading
* **[QueueYankTest](QueueYankTest)** — check packets against a specification
* **[SchedOrderTest](SchedOrderTest)** — remembers scheduling order
* **[SortTest](SortTest)** — runs regression tests for click&#95;qsort
* **[TaskThreadTest](TaskThreadTest)** — runs Task stress test
* **[TimerTest](TimerTest)** — runs regression tests for Timer
* **[TokenBucketTest](TokenBucketTest)** — runs regression tests for token bucket
* **[UpstreamNotifier](UpstreamNotifier)** — null element with an upstream notifier
* **[VectorTest](VectorTest)** — runs regression tests for Vector

devices
-------

* **[UMLSwitch](UMLSwitch)** — Connects to a UML switch daemon

Grid
----

* **[ACKResponder](ACKResponder)** — Send positive acknowledgements to unicast data packets.
* **[ACKResponder2](ACKResponder2)** — Send positive acknowledgements to unicast data packets.
* **[ACKRetrySender](ACKRetrySender)** — Resend packets until a positive acknowledgement is received.
* **[ACKRetrySender2](ACKRetrySender2)** — Resend packets until a positive acknowledgement is received.
* **[AiroInfo](AiroInfo)**
* **[BottleneckMetric](BottleneckMetric)**
* **[CheckGridHeader](CheckGridHeader)**
* **[DSDVRouteTable](DSDVRouteTable)** — Run DSDV local routing protocol
* **[DSRArpTable](DSRArpTable)** — Maintains an ARP table for DSR.
* **[DSRRouteTable](DSRRouteTable)** — A DSR protocol implementation
* **[E2ELossMetric](E2ELossMetric)**
* **[EstimateRouterRegion](EstimateRouterRegion)**
* **[ETX2Metric](ETX2Metric)**
* **[ETXMetric](ETXMetric)**
* **[FilterByGridHops](FilterByGridHops)**
* **[FilterByRange](FilterByRange)**
* **[FixDstLoc](FixDstLoc)**
* **[FixSrcLoc](FixSrcLoc)**
* **[FloodingLocQuerier](FloodingLocQuerier)** — Sets Grid Destination location by running a flooding query protocol
* **[GridEncap](GridEncap)** — Encapsulates packets in static Grid data encapsulation header
(GRID&#95;NBR&#95;ENCAP), including ethernet, Grid, and grid data encap
headers.
* **[GridGatewayInfo](GridGatewayInfo)** — Manage grid node gateway info.
* **[GridHeaderInfo](GridHeaderInfo)** — Provide information about Grid header version, header sizes, and offsets
for the current router exectuable.
* **[GridLocationInfo](GridLocationInfo)**
* **[GridLocationInfo2](GridLocationInfo2)**
* **[GridLogger](GridLogger)** — Log Grid-related events.
* **[GridProbeHandler](GridProbeHandler)** — Handles Grid route probes, producing probe replies
* **[GridProbeReplyReceiver](GridProbeReplyReceiver)** — Receives Grid route probe replies
* **[GridProbeSender](GridProbeSender)** — Produces a Grid route probe packet.
* **[GridProxy](GridProxy)**
* **[GridRouteTable](GridRouteTable)** — Run DSDV-like local routing protocol
* **[GridTxError](GridTxError)** — Reports packet transmission error to Grid logging infrastructure
* **[HopcountMetric](HopcountMetric)**
* **[IncrementSeqNo](IncrementSeqNo)**
* **[LinkStat](LinkStat)** — Track broadcast loss rates.
* **[LinkTester](LinkTester)**
* **[LinkTestReceiver](LinkTestReceiver)**
* **[LinkTracker](LinkTracker)**
* **[LIRMetric](LIRMetric)**
* **[LocationTable](LocationTable)**
* **[LocFromFile](LocFromFile)**
* **[LocQueryResponder](LocQueryResponder)** — generates responses to Grid Location queries
* **[LookupGeographicGridRoute](LookupGeographicGridRoute)**
* **[LookupLocalGridRoute](LookupLocalGridRoute)**
* **[LookupLocalGridRoute2](LookupLocalGridRoute2)**
* **[MovementSimulator](MovementSimulator)**
* **[PacketLogger](PacketLogger)** — Log packets for later dumping/analysis.
* **[PacketLogger2](PacketLogger2)** — Log packets for later dumping/analysis.
* **[PEP](PEP)** — runs the Grid Position Estimation Protocol
* **[PingPong](PingPong)**
* **[PrintGrid](PrintGrid)**
* **[RadioSim](RadioSim)** — simulates reachability and broadcast in an 802.11-like radio network
* **[SendGridHello](SendGridHello)**
* **[SendGridLRHello](SendGridLRHello)**
* **[SetGridChecksum](SetGridChecksum)**
* **[SimpleLocQuerier](SimpleLocQuerier)** — Sets Grid destination location by looking in a static table
* **[StripDSRHeader](StripDSRHeader)** — strips DSR header, saves offset to VLAN&#95;ANNO
* **[ThresholdMetric](ThresholdMetric)**
* **[UpdateGridRoutes](UpdateGridRoutes)** (deprecated) — Run DSDV-like local routing protocol.
* **[YarvisMetric](YarvisMetric)**

packet framing
--------------

* **[Reframe](Reframe)** — reframes a fragmented stream of packets

Wifi
----

* **[AssociationRequester](AssociationRequester)** — Sends 802.11 association requests when poked.
* **[AssociationResponder](AssociationResponder)** — Respond to 802.11 association requests.
* **[AthdescDecap](AthdescDecap)** — Pulls the click&#95;wifi&#95;athdesc header from a packet and stores it in Packet::anno()
* **[AthdescEncap](AthdescEncap)** — Pushes the click&#95;wifi&#95;radiotap header on a packet based on information in Packet::anno()
* **[AutoRateFallback](AutoRateFallback)** — ARF wireless bit-rate selection algorithm
* **[AvailableRates](AvailableRates)** — Tracks bit-rate capabilities of other stations.
* **[BeaconScanner](BeaconScanner)** — Listens for 802.11 beacons and sends probe requests.
* **[BeaconSource](BeaconSource)** — Send 802.11 beacons.
* **[BeaconTracker](BeaconTracker)** — Tracks beacon from an Access Point
* **[EtherCount](EtherCount)** — Track  each ethernet source.
* **[ExtraDecap](ExtraDecap)** — Pulls the click&#95;wifi&#95;extra header from a packet and stores it in Packet::anno()
* **[ExtraEncap](ExtraEncap)** — Pushes the click&#95;wifi&#95;extra header on a packet based on information in Packet::anno()
* **[FilterFailures](FilterFailures)** — Filters unicast packets that failed to be acknowledged
* **[FilterPhyErr](FilterPhyErr)** — Filters packets that failed the 802.11 CRC check.
* **[FilterTX](FilterTX)** — Filter out wireless transmission feedback packets
* **[LinkTable](LinkTable)** — Keeps a Link state database and calculates Weighted Shortest Path
for other elements
* **[MadwifiRate](MadwifiRate)** — Madwifi wireless bit-rate selection algorithm
* **[OpenAuthRequeser](OpenAuthRequeser)** — Sends 802.11 open authentication requests when poked.
* **[OpenAuthResponder](OpenAuthResponder)** — Respond to 802.11 open authentication requests.
* **[PacketStore](PacketStore)** — Log transmit feedback stats for later analysis.
* **[Prism2Decap](Prism2Decap)** — Pulls the prism2 header from a packet and store information in Packet::anno()
* **[Prism2Encap](Prism2Encap)** — Pushes a Prism2 header onto a packet based on information stored in Packet::anno()
* **[ProbeRequester](ProbeRequester)** — Sends 802.11 probe requests
* **[ProbeResponder](ProbeResponder)** — Respond to 802.11 probe packets.
* **[ProbeTXRate](ProbeTXRate)** — Madwifi wireless bit-rate selection algorithm
* **[PushAnno](PushAnno)** — Pushes Packet::anno() onto front of packet.
* **[RadiotapDecap](RadiotapDecap)** — Pulls the click&#95;wifi&#95;radiotap header from a packet and stores it in Packet::anno()
* **[RadiotapEncap](RadiotapEncap)** — Pushes the click&#95;wifi&#95;radiotap header on a packet based on information in Packet::anno()
* **[ReadAnno](ReadAnno)** — Pulls annotation from packet and stores it in Packet::anno()
* **[RXStats](RXStats)** — Track RSSI for each ethernet source.
* **[SetNoAck](SetNoAck)** — Sets the No-Ack bit in tx-flags
* **[SetRTS](SetRTS)** — Enable/disable RTS/CTS for a packet
* **[SetTXPower](SetTXPower)** — Sets the transmit power for a packet.
* **[SetTXRate](SetTXRate)** — Sets the bit-rate for a packet.
* **[WepDecap](WepDecap)** — Turns 802.11 packets into ethernet packets
* **[WepEncap](WepEncap)** — Turns 802.11 packets into ethernet packets
* **[WifiDecap](WifiDecap)** — Turns 802.11 packets into ethernet packets.
* **[WifiDefrag](WifiDefrag)** — Reassembles 802.11 fragments.
* **[WifiDupeFilter](WifiDupeFilter)** — Filters out duplicate 802.11 packets based on their sequence number.
* **[WifiEncap](WifiEncap)** — Converts ethernet packets to 802.11 packets with a LLC header.
* **[WifiFragment](WifiFragment)** — Reassembles 802.11 fragments.
* **[WifiSeq](WifiSeq)** — Sets the 802.11 sequence number in a packet.
* **[WirelessInfo](WirelessInfo)** — Tracks 802.11 configuration information (ssid, etc).

Wireless AccessPoint
--------------------

* **[AssociationResponder](AssociationResponder)** — Respond to 802.11 association requests.
* **[AvailableRates](AvailableRates)** — Tracks bit-rate capabilities of other stations.
* **[BeaconSource](BeaconSource)** — Send 802.11 beacons.
* **[OpenAuthResponder](OpenAuthResponder)** — Respond to 802.11 open authentication requests.
* **[ProbeResponder](ProbeResponder)** — Respond to 802.11 probe packets.
* **[WirelessInfo](WirelessInfo)** — Tracks 802.11 configuration information (ssid, etc).

Wireless Station
----------------

* **[AssociationRequester](AssociationRequester)** — Sends 802.11 association requests when poked.
* **[AvailableRates](AvailableRates)** — Tracks bit-rate capabilities of other stations.
* **[BeaconScanner](BeaconScanner)** — Listens for 802.11 beacons and sends probe requests.
* **[BeaconTracker](BeaconTracker)** — Tracks beacon from an Access Point
* **[OpenAuthRequeser](OpenAuthRequeser)** — Sends 802.11 open authentication requests when poked.
* **[ProbeRequester](ProbeRequester)** — Sends 802.11 probe requests
* **[WirelessInfo](WirelessInfo)** — Tracks 802.11 configuration information (ssid, etc).

Miscellaneous
-------------

* **[EnsureDPDKBuffer](EnsureDPDKBuffer)**

Alphabetical list
-----------------

* **[ACKResponder](ACKResponder)** — Send positive acknowledgements to unicast data packets.
* **[ACKResponder2](ACKResponder2)** — Send positive acknowledgements to unicast data packets.
* **[ACKRetrySender](ACKRetrySender)** — Resend packets until a positive acknowledgement is received.
* **[ACKRetrySender2](ACKRetrySender2)** — Resend packets until a positive acknowledgement is received.
* **[AdaptiveRED](AdaptiveRED)** — drops packets according to Adaptive RED
* **[AddressInfo](AddressInfo)** — specifies address information
* **[AddressTranslator](AddressTranslator)** — translates IPv6/ICMPv6, TCP, and UDP packets' addresses and ports
* **[AdjustTimestamp](AdjustTimestamp)** — adjust the time in the packet's timestamp annotation
* **[AggregateCounter](AggregateCounter)** — counts packets per aggregate annotation
* **[AggregateFilter](AggregateFilter)** — filters packets based on aggregate annotation
* **[AggregateFirst](AggregateFirst)** — lets through first packet per aggregate annotation
* **[AggregateIP](AggregateIP)** — sets aggregate annotation based on IP packet field
* **[AggregateIPAddrPair](AggregateIPAddrPair)** — sets aggregate annotation based on IP source/destination address pair
* **[AggregateIPFlows](AggregateIPFlows)** — sets aggregate annotation based on flow
* **[AggregateLast](AggregateLast)** — lets through last packet per aggregate annotation
* **[AggregateLength](AggregateLength)** — sets aggregate annotation based on packet length
* **[AggregatePacketCounter](AggregatePacketCounter)** — counts packets per packet number and aggregate annotation
* **[AggregatePaint](AggregatePaint)** — sets aggregate annotation based on paint annotation
* **[AiroInfo](AiroInfo)**
* **[Align](Align)** — aligns packet data
* **[AlignmentInfo](AlignmentInfo)** — specifies alignment information
* **[AnnotationInfo](AnnotationInfo)** — Define names for packet annotations.
* **[AnonymizeIPAddr](AnonymizeIPAddr)** — anonymizes top-level IP addresses in passing packets
* **[ARPFaker](ARPFaker)** — periodically generates an ARP reply
* **[ARPPrint](ARPPrint)** — pretty-prints ARP packets a la tcpdump
* **[ARPQuerier](ARPQuerier)** — encapsulates IP packets in Ethernet headers found via ARP
* **[ARPResponder](ARPResponder)** — generates responses to ARP queries
* **[ARPTable](ARPTable)** — stores IP-to-Ethernet mappings
* **[AssociationRequester](AssociationRequester)** — Sends 802.11 association requests when poked.
* **[AssociationResponder](AssociationResponder)** — Respond to 802.11 association requests.
* **[AthdescDecap](AthdescDecap)** — Pulls the click&#95;wifi&#95;athdesc header from a packet and stores it in Packet::anno()
* **[AthdescEncap](AthdescEncap)** — Pushes the click&#95;wifi&#95;radiotap header on a packet based on information in Packet::anno()
* **[AutoRateFallback](AutoRateFallback)** — ARF wireless bit-rate selection algorithm
* **[AvailableRates](AvailableRates)** — Tracks bit-rate capabilities of other stations.
* **[AverageCounter](AverageCounter)** — measures historical packet count and rate
* **[BalancedThreadSched](BalancedThreadSched)** — bin packing scheduler
* **[BandwidthMeter](BandwidthMeter)** — classifies packet stream by arrival rate
* **[BandwidthRatedSplitter](BandwidthRatedSplitter)** — splits flow of packets at specified bandwidth rate
* **[BandwidthRatedUnqueue](BandwidthRatedUnqueue)** — pull-to-push converter
* **[BandwidthShaper](BandwidthShaper)** — shapes traffic to maximum rate (bytes/s)
* **[BeaconScanner](BeaconScanner)** — Listens for 802.11 beacons and sends probe requests.
* **[BeaconSource](BeaconSource)** — Send 802.11 beacons.
* **[BeaconTracker](BeaconTracker)** — Tracks beacon from an Access Point
* **[BigHashMapTest](BigHashMapTest)** — runs regression tests for BigHashMap
* **[BigintTest](BigintTest)** — Test multiple-precision multiply and divide with some simple tests.
* **[BitvectorTest](BitvectorTest)** — runs regression tests for Bitvector
* **[Block](Block)** — drops packets with high rate
* **[BlockThread](BlockThread)** — provides handler for blocking thread execution
* **[BottleneckMetric](BottleneckMetric)**
* **[BufferConverter](BufferConverter)** — converts TCP packets to/from buffers through handlers
* **[Burster](Burster)** — pull-to-push converter
* **[Bypass](Bypass)** — sends packet stream through optional bypass with zero overhead
* **[ChangeUID](ChangeUID)** — relinquish root privilege
* **[ChatterSocket](ChatterSocket)** — reports chatter messages to connected sockets
* **[CheckARPHeader](CheckARPHeader)** — checks ARP header
* **[CheckCRC32](CheckCRC32)** — checks packet CRC32s
* **[CheckGridHeader](CheckGridHeader)**
* **[CheckICMPHeader](CheckICMPHeader)** — checks ICMP header on ICMP packets
* **[CheckIP6Header](CheckIP6Header)**
* **[CheckIPHeader](CheckIPHeader)** — checks IP header
* **[CheckIPHeader2](CheckIPHeader2)** — checks IP header, no checksum
* **[CheckLength](CheckLength)** — drops large packets
* **[CheckPacket](CheckPacket)** — check packets against a specification
* **[CheckPaint](CheckPaint)** — checks packets' paint annotation
* **[CheckTCPHeader](CheckTCPHeader)** — checks TCP header on TCP/IP packets
* **[CheckUDPHeader](CheckUDPHeader)** — checks UDP header on UDP/IP packets
* **[Classifier](Classifier)** — classifies packets by contents
* **[ClickyInfo](ClickyInfo)** — stores information for the Clicky GUI
* **[Clipboard](Clipboard)** — copies data from one packet to another
* **[CLPTest](CLPTest)** — runs regression tests for CLP command line parser
* **[CoDel](CoDel)** — drops packets according to CoDel
* **[CompareBlock](CompareBlock)** — drops packets out of rate range
* **[ComparePackets](ComparePackets)** — compare packets in pairs
* **[ConfParseTest](ConfParseTest)** — run regression tests for configuration parsing
* **[ControlSocket](ControlSocket)** — opens control sockets for other programs
* **[CopyFlowID](CopyFlowID)** — sets UDP/TCP flow ID
* **[CopyTCPSeq](CopyTCPSeq)** — sets TCP sequence number
* **[Counter](Counter)** — measures packet count and rate
* **[CPUQueue](CPUQueue)** — stores packets in FIFO queues.
* **[CPUSwitch](CPUSwitch)** — classifies packets by cpu
* **[CryptoTest](CryptoTest)** — runs regression tests for cryptography functions
* **[CycleCountAccum](CycleCountAccum)** — collects differences in cycle counters
* **[DecIP6HLIM](DecIP6HLIM)**
* **[DecIPTTL](DecIPTTL)** — decrements IP time-to-live, drops dead packets
* **[DelayShaper](DelayShaper)** — shapes traffic to meet delay requirements
* **[DelayUnqueue](DelayUnqueue)** — delay-inducing pull-to-push converter
* **[DequeTest](DequeTest)** — runs regression tests for Deque
* **[DirectIPLookup](DirectIPLookup)** — IP routing lookup using direct-indexed tables
* **[Discard](Discard)** — drops all packets
* **[DiscardNoFree](DiscardNoFree)** — drops all packets, but does not free any of them.
* **[DPDKInfo](DPDKInfo)** — Set DPDK global parameters.
* **[DriverManager](DriverManager)** — a [Script](Script) that manages driver stop events
* **[DropBroadcasts](DropBroadcasts)** — drops link-level broadcast and multicast packets
* **[DRRSched](DRRSched)** — pulls from inputs with deficit round robin scheduling
* **[DSDVRouteTable](DSDVRouteTable)** — Run DSDV local routing protocol
* **[DSRArpTable](DSRArpTable)** — Maintains an ARP table for DSR.
* **[DSRRouteTable](DSRRouteTable)** — A DSR protocol implementation
* **[DynamicUDPIPEncap](DynamicUDPIPEncap)** — encapsulates packets in dynamic UDP/IP headers
* **[E2ELossMetric](E2ELossMetric)**
* **[EnsureDPDKBuffer](EnsureDPDKBuffer)**
* **[EnsureEther](EnsureEther)** — ensures that IP packets are Ethernet encapsulated
* **[EraseIPPayload](EraseIPPayload)** — erases IP packet payload
* **[Error](Error)** — always fails
* **[ErrorTest](ErrorTest)** — runs regression tests for error handling
* **[EstimateRouterRegion](EstimateRouterRegion)**
* **[EtherCount](EtherCount)** — Track  each ethernet source.
* **[EtherEncap](EtherEncap)** — encapsulates packets in Ethernet header
* **[EtherMirror](EtherMirror)** — swaps Ethernet source and destination
* **[EtherPauseSource](EtherPauseSource)** — creates and emits Ethernet 802.3x pause frames
* **[EtherRewrite](EtherRewrite)** — rewrite source and destination Ethernet address
* **[EtherSpanTree](EtherSpanTree)** — 802.1d Ethernet spanning tree implementation
* **[EtherSwitch](EtherSwitch)** — learning, forwarding Ethernet switch
* **[EtherVLANEncap](EtherVLANEncap)** — encapsulates packets in 802.1Q VLAN Ethernet header
* **[ETX2Metric](ETX2Metric)**
* **[ETXMetric](ETXMetric)**
* **[ExtraDecap](ExtraDecap)** — Pulls the click&#95;wifi&#95;extra header from a packet and stores it in Packet::anno()
* **[ExtraEncap](ExtraEncap)** — Pushes the click&#95;wifi&#95;extra header on a packet based on information in Packet::anno()
* **[FastTCPFlows](FastTCPFlows)** — creates packets flows with static TCP/IP/Ethernet headers
* **[FastUDPFlows](FastUDPFlows)** — creates packets flows with static UDP/IP/Ethernet headers
* **[FastUDPSource](FastUDPSource)** — creates packets with static UDP/IP/Ethernet headers
* **[FastUDPSource](FastUDPSource)** — creates packets with static UDP/IP/Ethernet headers
* **[FastUDPSourceIP6](FastUDPSourceIP6)** — creates packets with static UDP/IP6/Ethernet headers
* **[FilterByGridHops](FilterByGridHops)**
* **[FilterByRange](FilterByRange)**
* **[FilterFailures](FilterFailures)** — Filters unicast packets that failed to be acknowledged
* **[FilterPhyErr](FilterPhyErr)** — Filters packets that failed the 802.11 CRC check.
* **[FilterTX](FilterTX)** — Filter out wireless transmission feedback packets
* **[FixDstLoc](FixDstLoc)**
* **[FixIPSrc](FixIPSrc)** — sets IP source field if requested by annotation
* **[FixSrcLoc](FixSrcLoc)**
* **[FloodingLocQuerier](FloodingLocQuerier)** — Sets Grid Destination location by running a flooding query protocol
* **[FlowInfo](FlowInfo)** — specifies flow codes
* **[ForceICMP](ForceICMP)** — sets ICMP checksum
* **[ForceIP](ForceIP)** — Fixes fields to make packets into legal IP packets.
* **[ForceTCP](ForceTCP)** — sets TCP packet fields
* **[ForceUDP](ForceUDP)** — sets UDP packet fields
* **[FromCapDump](FromCapDump)** — reads packets from a 'cap' output file
* **[FromDAGDump](FromDAGDump)** — reads packets from a DAG/ERF file
* **[FromDevice](FromDevice)** — reads packets from network device (Linux kernel)
* **[FromDevice.u](FromDevice.u)** — reads packets from network device (user-level)
* **[FromDPDKDevice](FromDPDKDevice)** — reads packets from network device using Intel's DPDK (user-level)
* **[FromDump](FromDump)** — reads packets from a tcpdump file
* **[FromHost](FromHost)** — reads packets from Linux
* **[FromHost.u](FromHost.u)** — interface to /dev/net/tun or ethertap (user-level)
* **[FromIPSummaryDump](FromIPSummaryDump)** — reads packets from an IP summary dump file
* **[FromNetFlowSummaryDump](FromNetFlowSummaryDump)** — reads packets from a NetFlow summary file
* **[FromNLANRDump](FromNLANRDump)** — reads packets from an NLANR file
* **[FromRawSocket](FromRawSocket)** — reads raw IP packets from safe raw socket (user-level)
* **[FromSimDevice.u](FromSimDevice.u)** — reads packets from a simulator device
* **[FromSocket](FromSocket)** — reads data from socket (user-level)
* **[FromTcpdump](FromTcpdump)** — reads packets from an ASCII tcpdump output file
* **[FromUserDevice](FromUserDevice)** — Emit packets written to a character device.
* **[FrontDropQueue](FrontDropQueue)** — stores packets in drop-from-front FIFO queue
* **[FTPPortMapper](FTPPortMapper)** — manipulates [IPRewriter](IPRewriter) for FTP
* **[FunctionTest](FunctionTest)** — runs regression tests for other Click functions
* **[GetEtherAddress](GetEtherAddress)** — stores an ethernet address from a packet into an annotation.
* **[GetIP6Address](GetIP6Address)**
* **[GetIPAddress](GetIPAddress)** — sets destination IP address annotation from packet data
* **[GridEncap](GridEncap)** — Encapsulates packets in static Grid data encapsulation header
(GRID&#95;NBR&#95;ENCAP), including ethernet, Grid, and grid data encap
headers.
* **[GridGatewayInfo](GridGatewayInfo)** — Manage grid node gateway info.
* **[GridHeaderInfo](GridHeaderInfo)** — Provide information about Grid header version, header sizes, and offsets
for the current router exectuable.
* **[GridLocationInfo](GridLocationInfo)**
* **[GridLocationInfo2](GridLocationInfo2)**
* **[GridLogger](GridLogger)** — Log Grid-related events.
* **[GridProbeHandler](GridProbeHandler)** — Handles Grid route probes, producing probe replies
* **[GridProbeReplyReceiver](GridProbeReplyReceiver)** — Receives Grid route probe replies
* **[GridProbeSender](GridProbeSender)** — Produces a Grid route probe packet.
* **[GridProxy](GridProxy)**
* **[GridRouteTable](GridRouteTable)** — Run DSDV-like local routing protocol
* **[GridTxError](GridTxError)** — Reports packet transmission error to Grid logging infrastructure
* **[HandlerTask](HandlerTask)** — associated with a do-nothing Task
* **[HashSwitch](HashSwitch)** — classifies packets by hash of contents
* **[HashTableTest](HashTableTest)** — runs regression tests for HashTable<K, V>
* **[HeapTest](HeapTest)** — runs regression tests for heap functions
* **[HopcountMetric](HopcountMetric)**
* **[HostEtherFilter](HostEtherFilter)** — drops Ethernet packets sent to other machines
* **[Hub](Hub)** — duplicates packets like a hub
* **[ICMP6Error](ICMP6Error)**
* **[ICMPError](ICMPError)** — generates ICMP error packets
* **[ICMPIPEncap](ICMPIPEncap)** — encapsulates packets in ICMP/IP headers
* **[ICMPPingEncap](ICMPPingEncap)** — encapsulates packets in ICMP ping headers
* **[ICMPPingResponder](ICMPPingResponder)** — responds to ICMP echo requests
* **[ICMPPingRewriter](ICMPPingRewriter)** — rewrites ICMP echo requests and replies
* **[ICMPPingSource](ICMPPingSource)** — periodically sends ICMP echo requests
* **[ICMPRewriter](ICMPRewriter)** — rewrites ICMP packets based on IP rewriter mappings
* **[Idle](Idle)** — discards packets
* **[IncrementSeqNo](IncrementSeqNo)**
* **[InfiniteSource](InfiniteSource)** — generates packets whenever scheduled
* **[InputSwitch](InputSwitch)** — accepts packet stream from settable input
* **[IP6Encap](IP6Encap)** — encapsulates packets in static IP6 header
* **[IP6Fragmenter](IP6Fragmenter)**
* **[IP6Mirror](IP6Mirror)** — swaps IP6 source and destination
* **[IP6NDAdvertiser](IP6NDAdvertiser)**
* **[IP6NDSolicitor](IP6NDSolicitor)**
* **[IP6Print](IP6Print)** — pretty-prints IP6 packets
* **[IPAddrPairRewriter](IPAddrPairRewriter)** — rewrites IP packets' addresses by address pair
* **[IPAddrRewriter](IPAddrRewriter)** — rewrites IP packets' addresses
* **[IPClassifier](IPClassifier)** — classifies IP packets by contents
* **[IPEncap](IPEncap)** — encapsulates packets in static IP header
* **[IPFilter](IPFilter)** — filters IP packets by contents
* **[IPFlowRawSockets](IPFlowRawSockets)** — creates separate sockets for each TCP/UDP flow
* **[IPFragmenter](IPFragmenter)** — fragments large IP packets
* **[IPGWOptions](IPGWOptions)** — processes router IP options
* **[IPInputCombo](IPInputCombo)** — input combo for IP routing
* **[IPMirror](IPMirror)** — swaps IP source and destination
* **[IPNameInfo](IPNameInfo)** — stores name information about IP packets
* **[IPOutputCombo](IPOutputCombo)** — output combo for IP routing
* **[IPPrint](IPPrint)** — pretty-prints IP packets
* **[IPRateMonitor](IPRateMonitor)** — measures coming and going IP traffic rates
* **[IPReassembler](IPReassembler)** — Reassembles fragmented IP packets
* **[IPRewriter](IPRewriter)** — rewrites TCP/UDP packets' addresses and ports
* **[IPRewriterPatterns](IPRewriterPatterns)** — specifies shared [IPRewriter](IPRewriter) patterns
* **[IPRouteTable](IPRouteTable)** — IP routing table superclass
* **[IPsecAES](IPsecAES)** — encrypt packet using DES-CBC
* **[IPsecAuthHMACSHA1](IPsecAuthHMACSHA1)** — verify SHA1 authentication digest.
* **[IPsecAuthSHA1](IPsecAuthSHA1)** — verify SHA1 authentication digest.
* **[IPsecDES](IPsecDES)** — encrypt packet using DES-CBC
* **[IPsecEncap](IPsecEncap)** — encapsulates packets in static IP header
* **[IPsecESPEncap](IPsecESPEncap)** — apply IPSec encapsulation
* **[IPsecESPUnencap](IPsecESPUnencap)** — removes IPSec encapsulation
* **[IPsecRouteTable](IPsecRouteTable)** — IP routing table superclass
* **[JsonTest](JsonTest)** — runs regression tests for Json
* **[KernelFilter](KernelFilter)** — block kernel from handling packets
* **[KernelHandlerProxy](KernelHandlerProxy)** — proxies kernel module handlers at user level
* **[KernelTap](KernelTap)** — interface to /dev/tap or ethertap (user-level)
* **[KernelTun](KernelTun)** — interface to /dev/tun or ethertap (user-level)
* **[LinearIPLookup](LinearIPLookup)** — simple IP routing table
* **[LinkStat](LinkStat)** — Track broadcast loss rates.
* **[LinkTable](LinkTable)** — Keeps a Link state database and calculates Weighted Shortest Path
for other elements
* **[LinkTester](LinkTester)**
* **[LinkTestReceiver](LinkTestReceiver)**
* **[LinkTracker](LinkTracker)**
* **[LinkUnqueue](LinkUnqueue)** — link emulator
* **[LinuxIPLookup](LinuxIPLookup)** — interface to Linux's routing table
* **[LIRMetric](LIRMetric)**
* **[ListenEtherSwitch](ListenEtherSwitch)** — learning, forwarding Ethernet switch with listen port
* **[ListTest](ListTest)** — runs regression tests for List<T, link>
* **[LocationTable](LocationTable)**
* **[LocFromFile](LocFromFile)**
* **[LocQueryResponder](LocQueryResponder)** — generates responses to Grid Location queries
* **[LookupGeographicGridRoute](LookupGeographicGridRoute)**
* **[LookupIP6Route](LookupIP6Route)**
* **[LookupIPRouteMP](LookupIPRouteMP)** — simple static IP routing table
* **[LookupLocalGridRoute](LookupLocalGridRoute)**
* **[LookupLocalGridRoute2](LookupLocalGridRoute2)**
* **[MadwifiRate](MadwifiRate)** — Madwifi wireless bit-rate selection algorithm
* **[MarkIP6Header](MarkIP6Header)**
* **[MarkIPCE](MarkIPCE)** — sets IP packets' ECN field to Congestion Experienced
* **[MarkIPHeader](MarkIPHeader)** — sets IP header annotation
* **[MarkMACHeader](MarkMACHeader)** — sets MAC header annotation
* **[McastSocket](McastSocket)** — a multicast UDP socket transport (user-level)
* **[Message](Message)** — prints a message on configuration
* **[Meter](Meter)** — classifies packet stream by rate (pkt/s)
* **[MixedQueue](MixedQueue)** — stores packets in a FIFO/LIFO queue
* **[MovementSimulator](MovementSimulator)**
* **[MSQueue](MSQueue)** (deprecated) — stores packets in a FIFO queue
* **[MTDieTest](MTDieTest)** — Runs regression tests for router stopping in multithreaded Click.
* **[NeighborhoodTest](NeighborhoodTest)** — check ElementNeighborhoodVisitor functionality
* **[NotifierDebug](NotifierDebug)** — useful for debugging notification
* **[NotifierQueue](NotifierQueue)** — stores packets in a FIFO queue
* **[NotifierTest](NotifierTest)** — run regression tests for Notifier
* **[Null](Null)** — null element: passes packets unchanged
* **[Null1](Null1)** — copy of [Null](Null)
* **[NullTask](NullTask)** — associated with a do-nothing Task
* **[OpenAuthRequeser](OpenAuthRequeser)** — Sends 802.11 open authentication requests when poked.
* **[OpenAuthResponder](OpenAuthResponder)** — Respond to 802.11 open authentication requests.
* **[PacketLogger](PacketLogger)** — Log packets for later dumping/analysis.
* **[PacketLogger2](PacketLogger2)** — Log packets for later dumping/analysis.
* **[PacketStore](PacketStore)** — Log transmit feedback stats for later analysis.
* **[PacketTest](PacketTest)** — runs regression tests for Packet
* **[Pad](Pad)** — extend packet length
* **[Paint](Paint)** — sets packet paint annotations
* **[PaintSwitch](PaintSwitch)** — sends packet stream to output chosen per-packet
* **[PaintTee](PaintTee)** — duplicates packets with given paint annotation
* **[PEP](PEP)** — runs the Grid Position Estimation Protocol
* **[PingPong](PingPong)**
* **[PollDevice](PollDevice)** — polls packets from network device (kernel)
* **[PortInfo](PortInfo)** — stores named TCP/UDP port information
* **[Print](Print)** — prints packet contents
* **[Print80211](Print80211)** — prints Aironet header contents
* **[PrintAiro](PrintAiro)** — Prints raw Aironet header contents including 802.11 PLCP information,
returns the underlying 802.11 packet.
* **[PrintGrid](PrintGrid)**
* **[PrintTXFeedback](PrintTXFeedback)**
* **[PrintWifi](PrintWifi)**
* **[PrioSched](PrioSched)** — pulls from priority-scheduled inputs
* **[Prism2Decap](Prism2Decap)** — Pulls the prism2 header from a packet and store information in Packet::anno()
* **[Prism2Encap](Prism2Encap)** — Pushes a Prism2 header onto a packet based on information stored in Packet::anno()
* **[ProbeRequester](ProbeRequester)** — Sends 802.11 probe requests
* **[ProbeResponder](ProbeResponder)** — Respond to 802.11 probe packets.
* **[ProbeTXRate](ProbeTXRate)** — Madwifi wireless bit-rate selection algorithm
* **[ProgressBar](ProgressBar)** — prints a progress bar to standard error
* **[ProtocolTranslator46](ProtocolTranslator46)** — translate IP/ICMP, TCP, and UDP packets between IPv4 and IPv6 protocols
* **[ProtocolTranslator64](ProtocolTranslator64)** — translate IP/ICMP, TCP, and UDP packets from the IPv6 to the IPv4 protocol
* **[PullNull](PullNull)** — pull-only null element
* **[PullSwitch](PullSwitch)** — forwards pull requests to settable input
* **[PushAnno](PushAnno)** — Pushes Packet::anno() onto front of packet.
* **[PushNull](PushNull)** — push-only null element
* **[Queue](Queue)** — stores packets in a FIFO queue
* **[QueueThreadTest1](QueueThreadTest1)** — runs regression tests for Queue threading
* **[QueueThreadTest2](QueueThreadTest2)** — runs regression tests for Queue threading
* **[QueueYankTest](QueueYankTest)** — check packets against a specification
* **[QuickNoteQueue](QuickNoteQueue)** — stores packets in a FIFO queue
* **[QuitWatcher](QuitWatcher)** — stops router processing
* **[RadioSim](RadioSim)** — simulates reachability and broadcast in an 802.11-like radio network
* **[RadiotapDecap](RadiotapDecap)** — Pulls the click&#95;wifi&#95;radiotap header from a packet and stores it in Packet::anno()
* **[RadiotapEncap](RadiotapEncap)** — Pushes the click&#95;wifi&#95;radiotap header on a packet based on information in Packet::anno()
* **[RadixIPLookup](RadixIPLookup)** — IP lookup using a radix trie
* **[RadixIPsecLookup](RadixIPsecLookup)** — IP lookup using a radix trie
* **[RandomBitErrors](RandomBitErrors)** — changes packet data with some probability
* **[RandomSample](RandomSample)** — samples packets with some probability
* **[RandomSeed](RandomSeed)** — sets random seed
* **[RandomSource](RandomSource)** — generates random packets whenever scheduled
* **[RandomSwitch](RandomSwitch)** — sends packets to random outputs
* **[RangeIPLookup](RangeIPLookup)** — IP routing lookup through binary search in a very compact table
* **[RatedSource](RatedSource)** — generates packets at specified rate
* **[RatedSplitter](RatedSplitter)** — splits flow of packets at specified rate
* **[RatedUnqueue](RatedUnqueue)** — pull-to-push converter
* **[RawSocket](RawSocket)** — transports raw IP packets via safe raw sockets (user-level)
* **[ReadAnno](ReadAnno)** — Pulls annotation from packet and stores it in Packet::anno()
* **[RED](RED)** — drops packets according to RED
* **[Reframe](Reframe)** — reframes a fragmented stream of packets
* **[Resize](Resize)** — adjust packet length.
* **[RFC2507Comp](RFC2507Comp)** — RFC2507 IPv4/TCP header compressor.
* **[RFC2507Decomp](RFC2507Decomp)** — RFC2507 IPv4/TCP header decompressor.
* **[RIPSend](RIPSend)** — periodically generates specified RIP II packet
* **[RoundRobinIPMapper](RoundRobinIPMapper)** — round-robin mapper for [IPRewriter](IPRewriter)
* **[RoundRobinSched](RoundRobinSched)** — pulls from round-robin inputs
* **[RoundRobinSwitch](RoundRobinSwitch)** — sends packets to round-robin outputs
* **[RoundRobinUnqueue](RoundRobinUnqueue)** — pull-to-push converter
* **[RoundTripCycleCount](RoundTripCycleCount)** — measures round trip cycles on a push or pull path
* **[RXStats](RXStats)** — Track RSSI for each ethernet source.
* **[SchedOrderTest](SchedOrderTest)** — remembers scheduling order
* **[ScheduleInfo](ScheduleInfo)** — specifies scheduling parameters
* **[ScheduleLinux](ScheduleLinux)** — returns to Linux scheduler
* **[Script](Script)** — script a Click router configuration
* **[SendGridHello](SendGridHello)**
* **[SendGridLRHello](SendGridLRHello)**
* **[SetAnnoByte](SetAnnoByte)** — sets packet user annotations
* **[SetCRC32](SetCRC32)** — calculates CRC32 and prepends to packet
* **[SetCycleCount](SetCycleCount)** — stores cycle count in annotation
* **[SetEtherAddress](SetEtherAddress)** — sets ethernet address annotations
* **[SetGridChecksum](SetGridChecksum)**
* **[SetIP6Address](SetIP6Address)**
* **[SetIP6DSCP](SetIP6DSCP)** — sets IP6 packets' DSCP fields
* **[SetIPAddress](SetIPAddress)** — sets destination IP address annotations
* **[SetIPChecksum](SetIPChecksum)** — sets IP packets' checksums
* **[SetIPDSCP](SetIPDSCP)** — sets IP packets' DSCP fields
* **[SetIPECN](SetIPECN)** — sets IP packets' ECN fields
* **[SetNoAck](SetNoAck)** — Sets the No-Ack bit in tx-flags
* **[SetPacketType](SetPacketType)** — sets packet type annotation
* **[SetRandIPAddress](SetRandIPAddress)** — sets destination IP address annotations randomly
* **[SetRTS](SetRTS)** — Enable/disable RTS/CTS for a packet
* **[SetTCPChecksum](SetTCPChecksum)** — sets TCP packets' checksums
* **[SetTimestamp](SetTimestamp)** — store the time in the packet's timestamp annotation
* **[SetTimestampDelta](SetTimestampDelta)** — replace packet timestamps with deltas
* **[SetTXPower](SetTXPower)** — Sets the transmit power for a packet.
* **[SetTXRate](SetTXRate)** — Sets the bit-rate for a packet.
* **[SetUDPChecksum](SetUDPChecksum)** — sets UDP packets' checksums
* **[SetVLANAnno](SetVLANAnno)** — sets VLAN annotation
* **[Shaper](Shaper)** — shapes traffic to maximum rate (pkt/s)
* **[SimPacketAnalyzer](SimPacketAnalyzer)** — superclass for entering packet analyses in an ns2 trace
* **[SimpleIdle](SimpleIdle)** — discards packets
* **[SimpleLocQuerier](SimpleLocQuerier)** — Sets Grid destination location by looking in a static table
* **[SimplePrioSched](SimplePrioSched)** — pulls from priority-scheduled inputs
* **[SimplePullSwitch](SimplePullSwitch)** — forwards pull requests to settable input, without notification
* **[SimpleQueue](SimpleQueue)** — stores packets in a FIFO queue
* **[SimpleRoundRobinSched](SimpleRoundRobinSched)** — pulls from round-robin inputs
* **[Socket](Socket)** — a socket transport (user-level)
* **[SortedIPLookup](SortedIPLookup)** (deprecated) — simple IP routing table
* **[SortTest](SortTest)** — runs regression tests for click&#95;qsort
* **[SourceIPHashMapper](SourceIPHashMapper)** — Source IP Hash mapper for [IPRewriter](IPRewriter)
* **[SpinlockAcquire](SpinlockAcquire)** — acquires spinlock
* **[SpinlockInfo](SpinlockInfo)** — specifies names of spinlocks
* **[SpinlockPush](SpinlockPush)** — acquires a spinlock, push the packets then release the lock
* **[SpinlockRelease](SpinlockRelease)** — releases spinlock
* **[StaticIPLookup](StaticIPLookup)** — simple static IP routing table
* **[StaticPullSwitch](StaticPullSwitch)** — forwards pull requests to fixed input
* **[StaticSwitch](StaticSwitch)** — sends packet stream to fixed output
* **[StaticThreadSched](StaticThreadSched)** — specifies element and thread scheduling parameters
* **[StoreData](StoreData)** — changes packet data
* **[StoreEtherAddress](StoreEtherAddress)** — stores Ethernet address in packet
* **[StoreIPAddress](StoreIPAddress)** — stores IP address in packet
* **[StoreTimestamp](StoreTimestamp)** — store packet timestamps in packet data
* **[StoreUDPTimeSeqRecord](StoreUDPTimeSeqRecord)**
* **[StrideSched](StrideSched)** — pulls from stride-scheduled inputs
* **[StrideSwitch](StrideSwitch)** — sends packets to stride-scheduled outputs
* **[Strip](Strip)** — strips bytes from front of packets
* **[StripDSRHeader](StripDSRHeader)** — strips DSR header, saves offset to VLAN&#95;ANNO
* **[StripEtherVLANHeader](StripEtherVLANHeader)** — strips 802.1Q VLAN Ethernet header
* **[StripIPHeader](StripIPHeader)** — strips outermost IP header
* **[StripToNetworkHeader](StripToNetworkHeader)** — strips everything preceding network header
* **[Suppressor](Suppressor)** — passes packets unchanged, optionally dropping some input ports
* **[Switch](Switch)** — sends packet stream to settable output
* **[TaskThreadTest](TaskThreadTest)** — runs Task stress test
* **[TCPAck](TCPAck)** — acknowledge TCP packets
* **[TCPBuffer](TCPBuffer)** — buffer TCP packets
* **[TCPConn](TCPConn)** — manage tcp connections
* **[TCPDemux](TCPDemux)** — demultiplexes TCP flows
* **[TCPFragmenter](TCPFragmenter)** — fragments TCP packets to a maximum TCP payload size
* **[TCPIPSend](TCPIPSend)** — generates TCP/IP packets when requested
* **[TCPReflector](TCPReflector)** — pretend to be a TCP server
* **[TCPRewriter](TCPRewriter)** — rewrites TCP packets' addresses, ports, and sequence numbers
* **[Tee](Tee)** — duplicates packets
* **[ThreadMonitor](ThreadMonitor)** — print out thread status
* **[ThreadSafeQueue](ThreadSafeQueue)** — stores packets in a FIFO queue
* **[ThresholdMetric](ThresholdMetric)**
* **[TimedSink](TimedSink)** — periodically pulls and drops a packet
* **[TimedSource](TimedSource)** — periodically generates a packet
* **[TimedUnqueue](TimedUnqueue)** — pull-to-push converter
* **[TimeFilter](TimeFilter)** — filter packets by timestamp
* **[TimeRange](TimeRange)** — monitor range of packet timestamps
* **[TimerTest](TimerTest)** — runs regression tests for Timer
* **[TimeSortedSched](TimeSortedSched)** — merge sorted packet streams by timestamp
* **[TimestampAccum](TimestampAccum)** — collects differences in timestamps
* **[ToDevice](ToDevice)** — sends packets to network device (Linux kernel)
* **[ToDevice.u](ToDevice.u)** — sends packets to network device (user-level)
* **[ToDPDKDevice](ToDPDKDevice)** — sends packets to network device using Intel's DPDK (user-level)
* **[ToDump](ToDump)** — writes packets to a tcpdump file
* **[ToHost](ToHost)** — sends packets to Linux
* **[ToHost.u](ToHost.u)** — sends packets to Linux via Universal TUN/TAP device.
* **[ToHostSniffers](ToHostSniffers)** — sends packets to Linux packet sniffers
* **[ToIPFlowDumps](ToIPFlowDumps)** — creates separate trace files for each TCP/UDP flow
* **[ToIPSummaryDump](ToIPSummaryDump)** — writes packet summary information to an ASCII file
* **[TokenBucketTest](TokenBucketTest)** — runs regression tests for token bucket
* **[ToRawSocket](ToRawSocket)** — sends IP packets through a safe raw socket (user-level)
* **[ToSimDevice.u](ToSimDevice.u)** — sends packets to simulated network device
* **[ToSimTrace](ToSimTrace)** — adds trace entries to an ns2 trace file
* **[ToSocket](ToSocket)** — sends data to socket (user-level)
* **[ToUserDevice](ToUserDevice)** — Pass packets to user-level programs via a character device.
* **[ToyTCP](ToyTCP)**
* **[Truncate](Truncate)** — limit packet length
* **[TruncateIPPayload](TruncateIPPayload)** — limit payload length
* **[UDPIP6Encap](UDPIP6Encap)** — encapsulates packets in static UDP/IP6 headers
* **[UDPIPEncap](UDPIPEncap)** — encapsulates packets in static UDP/IP headers
* **[UDPRewriter](UDPRewriter)** — rewrites TCP/UDP packets' addresses and ports
* **[UMLSwitch](UMLSwitch)** — Connects to a UML switch daemon
* **[Unqueue](Unqueue)** — pull-to-push converter
* **[Unqueue2](Unqueue2)** (deprecated) — pull-to-push converter
* **[Unstrip](Unstrip)** — unstrips bytes from front of packets
* **[UnstripDSRHeader](UnstripDSRHeader)** — restores DSR Header
* **[UnstripIPHeader](UnstripIPHeader)** — restores outermost IP header
* **[UpdateGridRoutes](UpdateGridRoutes)** (deprecated) — Run DSDV-like local routing protocol.
* **[UpstreamNotifier](UpstreamNotifier)** — null element with an upstream notifier
* **[VectorTest](VectorTest)** — runs regression tests for Vector
* **[VLANDecap](VLANDecap)** — strip VLAN information from Ethernet packets
* **[VLANEncap](VLANEncap)** — add VLAN information to Ethernet packets
* **[WebGen](WebGen)**
* **[WepDecap](WepDecap)** — Turns 802.11 packets into ethernet packets
* **[WepEncap](WepEncap)** — Turns 802.11 packets into ethernet packets
* **[WifiDecap](WifiDecap)** — Turns 802.11 packets into ethernet packets.
* **[WifiDefrag](WifiDefrag)** — Reassembles 802.11 fragments.
* **[WifiDupeFilter](WifiDupeFilter)** — Filters out duplicate 802.11 packets based on their sequence number.
* **[WifiEncap](WifiEncap)** — Converts ethernet packets to 802.11 packets with a LLC header.
* **[WifiFragment](WifiFragment)** — Reassembles 802.11 fragments.
* **[WifiSeq](WifiSeq)** — Sets the 802.11 sequence number in a packet.
* **[WirelessInfo](WirelessInfo)** — Tracks 802.11 configuration information (ssid, etc).
* **[YarvisMetric](YarvisMetric)**

