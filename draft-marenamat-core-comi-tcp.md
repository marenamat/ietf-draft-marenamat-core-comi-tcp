---
title: CORECONF over TCP and WebSockets
category: std

docname: draft-marenamat-core-comi-tcp-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Constrained RESTful Environments"
keyword:
 - NETCONF
 - CORECONF
 - CoAP
 - TCP
 - WebSocket
venue:
  group: "Constrained RESTful Environments"
  type: "Working Group"
  mail: "core@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/core/"
  github: "marenamat/ietf-draft-marenamat-core-comi-tcp"
  latest: "https://marenamat.github.io/ietf-draft-marenamat-core-comi-tcp/draft-marenamat-core-comi-tcp.html"

author:
  - name: Maria Matejka
    org: CZ.NIC
    street: Milesovska 1136/5
    city: Praha
    code: 13000
    country: Czechia
    email:
    - maria.matejka@nic.cz
    - mq@jmq.cz

normative:
  RFC7252: coap
  RFC8323: coap-over-tcp
  I-D.ietf-core-comi: coreconf

informative:

...

--- abstract

The CoAP Management Interface (CORECONF) has been specified for CoAP/UDP only.
This document updates TODO by specifying CORECONF transport over CoAP/TCP
and CoAP/WebSockets.

--- middle

# Introduction {#intro}

This document allows CORECONF to be transported over TCP or WebSockets.

## CORECONF over UDP limitations

It is impossible to access CoAP over UDP from a web browser, as UDP
is not available in such environments.

Whenever large amounts of data is needed to be sent, packet fragmentation or
the block-wise transfer is required. This brings implementation complexity
which is outweighed by the overall transport being lightweight, in regular cases.

The CoAP over UDP also has a bandwidth limitation. Considering default values
in {{Section 4.8.2 of -coap}}, the safe time for reusing a Message ID
confirmable messages is 247 seconds (the EXCHANGE_LIFETIME value),
and for non-confirmable messages it's 145 seconds (the NON_LIFETIME value).
Within this time, only 65536 different messages may be sent, due to the Message
ID being 16 bytes only.

Therefore, the maximum theoretical bandwidth is given by the formula:

    65536 * MTU / LIFETIME

|:------------|:------------|:----------------|
|             | Confirmable | Non-Confirmable |
| MTU 1500    | 389 kB/s    | 662 kB/s        |
| MTU 65536   | 16.6 MB/s   | 28.2 MB/s       |

## Transport over TCP or WebSocket

The full TCP implementation is way more complicated than CoAP over UDP,
and a constrained device clearly benefits from not implementing TCP at all.
Yet, whenever the device needs a full TCP implementation anyway for different
purposes, it may be a natural choice to use TCP also for CORECONF transport.

There is also the consideration for client implementations. By deploying
a CoAP proxy between the CORECONF-enabled device and the client side, it may
be easier for a client application to use regular TCP, or be implemented
as a web application.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Using CoAP over TCP or WebSocket for CORECONF

Both TCP and WebSockets handle arbitrarily-large data without anything
special to be considered. Yet, as described in {{Section 6 of -coap-over-tcp}},
the block-wise transfer extension (BERT) MUST be supported on both clients and
servers.

The existence of a socket does not establish any sort of semantic persistency
between a client and a server, and each request and response MUST be handled
as if they were sent and received over a separate connection.

If the client sends a data editing requests, as defined in
{{Section 3.2 of -coreconf}}, RPC and Actions ({{Section 3.5 of -coreconf}}),
before a previous request has returned a response, the order of these requests
being applied is undefined. The server SHOULD NOT deliberately reorder data
editing requests just for fun, though.

The ordering of events in an event stream, as defined in
{{Section 3.4 of -coreconf}}, MUST be kept at all times, which is also already
specified in {{Section 7 of -coap-over-tcp}}.

# Security Considerations {#security}

Whenever the reader is slower than the writer, there is an opportunity for allocating
too many buffers. The implementations SHOULD check for the TCP window being zero,
and refrain from generating more data, or simply close the connection.

CORECONF over TCP or WebSockets reuses the security mechanisms already specified
in {{Section 9 of -coap-over-tcp}}.

All the security considerations of {{-coap-over-tcp}} and {{-coreconf}} apply to
this document as well.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
