---
title: "The ADDR Pseudo Query Type"
abbrev: "ADDR Query Type"
category: exp

docname: draft-jabley-dnsop-addr-query-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dns
 - qtype
 - addresses
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "draft-jabley/draft-jabley-dnsop-addr-query"
  latest: "https://draft-jabley.github.io/draft-jabley-dnsop-addr-query/draft-jabley-dnsop-addr-query.html"

author:
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com

normative:

informative:

--- abstract

A DNS client that wants every address associated with a domain name
currently has to send one query per address family, and has to decide
for itself which address families to ask about.

This document specifies ADDR, a pseudo query type. A query with
QTYPE=ADDR asks the responder to return the set of address RRsets
that it considers appropriate for the query name, in a single
response. The selection of which addresses to return is made by the
responder, which may have context about the name that the client
lacks, rather than being enumerated by the client.

Existing DNS software does not handle unknown query types in this
range consistently, so initiators discover support before using ADDR,
and fall back to separate queries whenever a response suggests that
support is missing.

--- middle

# Introduction {#intro}

The DNS {{!RFC1034}} {{!RFC1035}} publishes addresses of different
families in RRsets of different types: A for IPv4 and AAAA for IPv6
{{!RFC3596}}. A client that wants all the addresses for a name sends a
separate query for each type, and software that connects to the
resulting addresses, e.g. as described in {{?RFC8305}}, typically
sends both queries in parallel.

The DNS Multiple QTYPEs mechanism {{!RFC10029}} allows a client to ask
for several RRsets in a single query, by listing additional QTYPEs in
an EDNS(0) option. That mechanism leaves the choice of what to ask for
entirely with the client.

There are situations in which the responder is better placed than the
client to know which addresses are appropriate for a name. An
authoritative server that synthesises addresses on the fly, for
example to direct clients to a nearby point of presence, may know that
a particular name is only reachable over one address family, or that
the set of address families appropriate for a name has changed since
the client last asked. A client that enumerates A and AAAA cannot ask
"what are the addresses for this name?"; it can only ask for specific
RRsets.

This document specifies a pseudo query type, ADDR, that asks exactly
that question. The responder decides which address RRsets constitute
an answer, and returns them together.

ADDR is not a replacement for {{RFC10029}}. A client that wants a
specific set of RRsets, including non-address RRsets such as HTTPS
{{?RFC9460}}, should use that mechanism. ADDR is for the narrower case
where the client wants the addresses for a name and is content to let
the responder decide what that means.

An earlier form of this mechanism has been deployed on Cloudflare's
authoritative DNS servers since around 2016; see {{deployment}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

"Initiator" refers to the side that sends a query. "Responder" refers
to an authoritative server, recursive resolver or other DNS component
that receives queries and generates responses. A recursive resolver is
both a responder (to its clients) and an initiator (towards
authoritative servers).

"Address RRTYPE" means A or AAAA. A future specification that updates
this document might add others.

"Address set" means the set of address RRsets that a responder
returns in an ADDR response for a particular (QNAME, QCLASS).

Other DNS terminology is used as defined in {{!RFC9499}}.

# The ADDR Query Type {#specification}

ADDR is a QTYPE in the range reserved for QTYPEs and Meta-TYPEs by
{{Section 3.1 of !RFC6895}}. ADDR is defined only for CLASS IN; a
responder that receives an ADDR query for any other class responds as
it would for an unsupported QTYPE (see {{legacy}}).

## Sending ADDR Queries

An initiator sends an ADDR query in order to obtain the address set
for a (QNAME, QCLASS). Apart from the QTYPE, the query is constructed
exactly as a query with QTYPE=A or QTYPE=AAAA would be.

An initiator SHOULD NOT send a query with QTYPE=ADDR to a responder
unless it has discovered that the responder supports ADDR, or is
probing for support (see {{discovery}}). An initiator that sends ADDR
to a responder without support wastes a round trip; {{legacy}}
describes what such responders do, and {{receiving}} how the initiator
recovers.

## Constructing ADDR Responses at Authoritative Servers {#auth}

An authoritative server constructs a response to an ADDR query as
follows.

1. The server determines the address set for the QNAME. The address
   set consists of zero or more RRsets of address RRTYPEs that exist
   at the QNAME (or that the server would synthesise for the QNAME in
   response to a query for that RRTYPE). How the server chooses the
   address set is a matter of local policy. Absent any such policy,
   the address set is every address RRset that exists at the QNAME.

2. For each address RRTYPE in the address set, the server constructs
   the response it would send to a query for that RRTYPE, and includes
   the union of the ANSWER, AUTHORITY and ADDITIONAL sections of those
   responses in the corresponding sections of the ADDR response. The
   server MUST include each RR only once in each section.

3. For each address RRTYPE that the server leaves out of the address
   set because no RRset of that type exists at the QNAME, the server
   MUST include whatever it would include in a negative response to a
   query for that RRTYPE, including any DNSSEC proof of nonexistence
   when DO=1 {{!RFC4035}}.

4. The RCODE, the AA flag and the other header flags are those that
   would be common to every component response. If the component
   responses would not share an RCODE and header flags, for example
   because one of them could not be generated, the responder MUST NOT
   combine them, and responds with SERVFAIL. The initiator then falls
   back to separate queries, and learns which component failed.

5. In all other respects the response is constructed normally,
   including the Question section, which contains QTYPE=ADDR, and the
   EDNS(0) OPT pseudo-RR {{!RFC6891}}.

A DNS64 {{?RFC6147}} resolver that receives an ADDR query includes
any AAAA RRset it would synthesise in response to a query for AAAA in
the address set, and is subject to the same constraints on DNSSEC as
it would be for AAAA. In particular, a DNS64 resolver that receives an
ADDR query with both CD=1 and DO=1 does not synthesise AAAA RRsets
({{Section 5.5 of RFC6147}}), and returns the address set unchanged.

If the QNAME owns a CNAME RR, the CNAME is processed once, as it would
be for a query for any single address RRTYPE, and the address set is
determined at the target.

If the combined response does not fit within the transport's size
limit, the server sets TC=1 in the usual way. The server MUST NOT
return a partial address set in a response that does not have TC=1.

An address RRTYPE that exists at the QNAME but that the server chooses
not to include for policy reasons is simply absent from the response.
No proof of nonexistence is included for it, since none could be
generated.

## Handling ADDR Queries at Recursive Resolvers {#recursive}

A recursive resolver that supports ADDR and receives an ADDR query
for a name that is not in its cache behaves as follows.

- If the resolver knows that the authoritative servers for the zone
  concerned support ADDR, it sends an ADDR query to them and relays
  the address set it receives.

- Otherwise, the resolver sends queries for each address RRTYPE and
  constructs the response itself as described in {{auth}}, with an
  address set consisting of every address RRset that exists. In this
  case the address set reflects no policy at the authoritative
  server.

A resolver relays an ADDR query to an authoritative server only if it
has discovered that the server supports ADDR, or as part of a probe
(see {{discovery}}).

The address RRsets in an ADDR response are ordinary A and AAAA
RRsets, and a resolver caches them as such. A resolver MAY also cache
the composition of the address set, keyed on (QNAME, QCLASS, ADDR),
for no longer than the smallest TTL of the RRs in the response, and
use that cached composition together with cached RRsets to answer
subsequent ADDR queries. A resolver MUST NOT answer an ADDR query by
combining cached A and AAAA RRsets that were not obtained together in
an ADDR response if it would have sent an ADDR query to the
authoritative servers, since doing so would discard the authoritative
server's selection.

A resolver MAY remove RRsets from an address set before returning it
to its client, for example because it has knowledge of the client's
network that the authoritative server lacks. A resolver MUST NOT add
address RRsets that the authoritative server left out, since doing so
would override a deliberate omission; the only exception is AAAA
RRsets synthesised by DNS64, described in {{auth}}. This rule cannot be
enforced by DNSSEC: the RRSIGs in an ADDR response cover individual
RRsets, not the composition of the address set, so a genuine RRset
added by a resolver, with its signatures, would validate. Any filtering that
a resolver applies to responses to queries for A or AAAA, such as
removing private addresses to mitigate DNS rebinding, or policy
applied through a response policy zone, applies equally to the
address RRsets in an ADDR response.

A stub resolver therefore cannot tell whether an omission was made by
the authoritative server or by its recursive resolver. This is no
different from the trust a stub resolver already places in its
recursive resolver for every other response. A stub resolver that is
not prepared to extend that trust can perform its own recursion, or
use an encrypted transport {{?RFC7858}} {{?RFC8484}} {{?RFC9250}} to
a resolver it does trust.

## Receiving ADDR Responses {#receiving}

An initiator that receives a NOERROR response to an ADDR query whose
ANSWER section contains at least one address RRset treats the address
RRsets in the ANSWER section as the complete set of addresses for the
QNAME, and SHOULD NOT send separate queries for address RRTYPEs that
are absent.

An initiator that receives a NOERROR response to an ADDR query with no
address RRsets in the ANSWER section MUST NOT conclude from it that
the name has no addresses, and MUST instead send separate queries for
each address RRTYPE. Such a response can come from a responder that
does not implement ADDR (see {{legacy}}). If the separate queries
return addresses, the initiator records the responder as not
supporting ADDR. This costs additional queries for names that have no
addresses at all, which is the price of being able to use ADDR
without a secure signal of support.

The absence of an address RRTYPE from an ADDR response does not by
itself mean that no RRset of that type exists; it means that the
responder did not consider it part of the answer. A validating
initiator can distinguish the two cases using the proofs of
nonexistence described in {{auth}}.

An initiator that receives SERVFAIL, NOTIMP, FORMERR or REFUSED in
response to an ADDR query, or no response, MUST fall back to separate
queries for each address RRTYPE, and SHOULD record that the responder
does not support ADDR.

## Discovering Support for ADDR {#discovery}

ADDR is intended to work over any transport, including UDP, so
discovery cannot depend on an authenticated channel. Instead, safety
comes from the fallback rules in {{receiving}}: an initiator that sends
ADDR to a responder that does not support it gets an error or an empty
answer, falls back to separate queries, and loses only a round trip.
Discovery mechanisms therefore serve to avoid that wasted round trip,
not to make ADDR safe.

An initiator learns that a responder supports ADDR in one of three
ways, listed in order of precedence: local configuration, an
advertisement through Discovery of Designated Resolvers, and probing.
An initiator that records a responder as not supporting ADDR SHOULD
NOT send ADDR queries to it until that record expires.

### Local Configuration

Initiators SHOULD support configuration that marks particular
responders as supporting, or not supporting, ADDR. This suits cases
where the initiator and the responder are operated by the same
organisation, or where a recursive resolver operator has an
arrangement with an authoritative DNS provider. Configuration
overrides any other discovery mechanism.

### Discovery of Designated Resolvers {#ddr}

A recursive resolver that supports ADDR signals this by including the
"addr" SvcParamKey (see {{iana}}) in the SVCB RRs it publishes for
Discovery of Designated Resolvers {{!RFC9462}}, i.e. in its responses
to queries for _dns.resolver.arpa with QTYPE=SVCB, and in any SVCB RRs
used for Discovery of Network-designated Resolvers {{?RFC9463}}.

The "addr" SvcParamKey has no value; its presence indicates support.
Its presentation format is the key name alone, and its wire format
SvcParamValue is empty. A client MUST treat a non-empty value as a
malformed SVCB RR.

~~~
_dns.resolver.arpa.  7200  IN  SVCB  1 dot.example.net. (
                                     alpn=dot addr )
~~~

A stub resolver that sees "addr" in a SVCB RR for _dns.resolver.arpa
obtained from its resolver MAY send ADDR queries to that resolver, over
any transport, including the unencrypted transport over which the SVCB
RR was obtained. Verified Discovery ({{Section 4.2 of RFC9462}}) is
not required, because a false advertisement costs at most a round trip
(see {{receiving}}).

A resolver that advertises "addr" MUST support ADDR on every
transport and address it advertises in the same SVCB RRset.

### Probing {#probing}

An initiator that has neither configuration nor a DDR advertisement
for a responder MAY probe for ADDR support. A recursive resolver
probing an authoritative server proceeds as follows; a stub resolver
can do the same with its recursive resolver.

1. When the resolver next needs to send a query with QTYPE=A or
   QTYPE=AAAA to that address, it sends queries for A, AAAA and ADDR
   for the same (QNAME, QCLASS) in parallel.

2. If the ADDR response is NOERROR and its ANSWER section contains
   exactly the address RRsets present in the A and AAAA responses,
   or a subset of them, the resolver records the address as
   supporting ADDR.

3. If the ADDR response is anything else, including NOERROR with an
   empty ANSWER section when the A or AAAA response was not empty, or
   FORMERR, NOTIMP, REFUSED, SERVFAIL or no response, the resolver
   records the address as not supporting ADDR.

4. If the A and AAAA responses were both negative, the probe is
   inconclusive and nothing is recorded.

Each record carries a timestamp, and the resolver repeats the probe
when the record is older than a locally configured lifetime. A
lifetime of one day is suggested as a starting point. Probing costs
one additional query per authoritative server address per lifetime.

The resolver uses the A and AAAA responses from a probe to answer the
query that triggered it, regardless of the probe's outcome.

Authoritative servers are often deployed using anycast {{?RFC4786}},
with many independent instances answering on the same address. All
instances that answer on a given address MUST support ADDR
consistently before that address is configured as supporting ADDR
anywhere.

# Behaviour of Existing Software {#legacy}

{{?RFC3597}} requires DNS software to handle RRs of unknown type
transparently, but explicitly excludes types in the range reserved
for QTYPEs and Meta-TYPEs. {{RFC6895}} does not specify how a
responder should treat a query with an unknown QTYPE in that range.
{{RFC1035}} defines the NOTIMP RCODE as indicating that "the name
server does not support the requested kind of query", but no
specification requires its use for unknown QTYPEs.

As a result, existing software behaves inconsistently. In tests made
in December 2026, queries for an unassigned QTYPE in the QTYPE and
Meta-TYPE range, sent through three large public recursive resolvers
for a name whose authoritative servers had no special handling for
it, produced NOERROR with an empty ANSWER section from two of the
resolvers and SERVFAIL from the third. Authoritative servers operated
by one large DNS provider returned FORMERR for the same QTYPE.

A NOERROR response with an empty ANSWER section is the worst of these
outcomes for ADDR, since an initiator could read it as an assertion
that the name has no addresses. This is why {{receiving}} requires an
initiator to fall back to separate queries on receiving such a
response.

Separately, when an authoritative server that supports ADDR answers a
recursive resolver that does not, the resolver sees A and AAAA RRs in
the ANSWER section of a response to a query of a different type. The
same tests found that all three resolvers treated such responses as
an error and returned SERVFAIL to their clients.

It would help if DNS software responded with NOTIMP to a query whose
QTYPE is in the QTYPE and Meta-TYPE range and is not supported. That
would allow mechanisms like ADDR to be deployed more
safely in future, but does nothing for software already deployed.

# Examples {#examples}

The examples below show the output of the ISC "dig" utility, edited
for brevity. Signatures and other long values are elided as "[...]".

## Address Set with Both Families

~~~
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4055
;; flags: qr aa; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232

;; QUESTION SECTION:
;www.example.com.        IN  ADDR

;; ANSWER SECTION:
www.example.com.  300  IN  A      192.0.2.1
www.example.com.  300  IN  RRSIG  A 14 3 300 [...]
www.example.com.  300  IN  AAAA   2001:db8::1
www.example.com.  300  IN  RRSIG  AAAA 14 3 300 [...]
~~~

## No AAAA RRset Exists

The proof that no AAAA RRset exists is included in the AUTHORITY
section, as it would be in a response to a query for AAAA.

~~~
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4056
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 4, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232

;; QUESTION SECTION:
;v4only.example.com.     IN  ADDR

;; ANSWER SECTION:
v4only.example.com.  300  IN  A      192.0.2.2
v4only.example.com.  300  IN  RRSIG  A 14 3 300 [...]

;; AUTHORITY SECTION:
example.com.         300  IN  SOA    ns1.example.com. [...]
example.com.         300  IN  RRSIG  SOA 14 2 300 [...]
v4only.example.com.  300  IN  NSEC   [...] A RRSIG NSEC
v4only.example.com.  300  IN  RRSIG  NSEC 14 3 300 [...]
~~~

## AAAA Omitted by Policy

The authoritative server has an AAAA RRset for this name but has
chosen not to return it. No proof of nonexistence is included.

~~~
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4057
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232

;; QUESTION SECTION:
;www.example.com.        IN  ADDR

;; ANSWER SECTION:
www.example.com.  300  IN  A      192.0.2.1
www.example.com.  300  IN  RRSIG  A 14 3 300 [...]
~~~

# Operational Considerations

An operator that enables ADDR on an authoritative server whose
clients are mostly recursive resolvers without ADDR support gains
nothing, since those resolvers will not send ADDR queries. ADDR is
most useful where the initiator and the responder are operated
together or by arrangement.

A responder that applies policy to the address set should bear in
mind that clients sending A and AAAA queries separately will still
see every address RRset. ADDR does not provide a way to hide
addresses.

# Security Considerations

ADDR responses are larger than responses to A or AAAA queries, since
they combine two responses. This provides some amplification
potential. The effect is modest compared with QTYPE=ANY, since only
address RRsets contribute, and those are small and few. Operators
concerned about amplification can decline to implement ADDR, or
answer ADDR queries over UDP with TC=1.

With DNSSEC, an ADDR response carries a signature for each address
RRset as well as any proofs of nonexistence, so the size advantage
over QTYPE=ANY is smaller for signed zones, and smaller again for
signature algorithms that produce large signatures. Responses that
exceed the UDP size limit will be truncated and retried over a stream
transport.

A recursive resolver that supports ADDR but sends separate queries
upstream (see {{recursive}}) does more upstream work per client query
than it would for A or AAAA. This is comparable to the work a client
causes by sending A and AAAA queries itself.

The selection of the address set by an authoritative server is not
protected by DNSSEC: a validating initiator can verify each RRset
that is present, but cannot tell whether an RRset was omitted by the
authoritative server or removed on the way. An attacker on the path
could remove an address RRset to steer a client towards a particular
address family. An attacker in that position can already block
queries for one address type, so this does not introduce a new
capability, but initiators that need assurance can fall back to
separate queries.

An attacker that can modify DDR responses can add
or remove the "addr" SvcParamKey. Removing it causes the stub to send
A and AAAA queries, which is harmless. Adding it causes the stub to
send ADDR queries to a resolver that may not support them. Because
initiators fall back to separate queries on an empty or
failed ADDR response (see {{receiving}}), the cost of such an attack is
an extra round trip, not a failed resolution. Probing results (see {{probing}})
can likewise be poisoned by an attacker able to spoof authoritative
responses, with no worse effect than the same attacker could already
achieve by spoofing A and AAAA responses.

# IANA Considerations {#iana}

IANA is requested to allocate a value for ADDR in the "Resource Record
(RR) TYPEs" registry within the "Domain Name System (DNS) Parameters"
registry group, from the range designated for QTYPEs and Meta-TYPEs
(128-255), as follows:

| TYPE  | Value | Meaning                | Reference     |
| ---   | ---   | ---                    | ---           |
| ADDR  | TBD1  | All address RRsets     | This document |

This document is Experimental, so the allocation is requested through
Expert Review {{Section 3.1.1 of RFC6895}}, using the template in
{{template}}, rather than through Standards Action.

{{Section 3.1.1 of RFC6895}} asks that a new Meta-TYPE be one whose
processing is optional. ADDR meets the intent of that requirement in
the following sense: an initiator only sends an ADDR query after
discovering support (see {{discovery}}), and treats any unexpected
response, including an empty one, as a reason to fall back to
separate A and AAAA queries (see {{receiving}}). Software that does not
implement ADDR is therefore never relied upon to process it correctly.

IANA is also requested to update the "iana-dns-class-rr-type" YANG
module as described in {{!RFC9108}}.

IANA is requested to register the following entry in the "DNS SVCB
Service Parameter Keys (SvcParamKeys)" registry {{!RFC9460}}:

| Number | Name | Meaning                                  | Change Controller | Reference     |
| ---    | ---  | ---                                      | ---               | ---           |
| TBD2   | addr | Resolver supports the ADDR pseudo QTYPE  | IETF              | This document |

--- back

# Deployment {#deployment}

Cloudflare's authoritative DNS servers have answered queries with
QTYPE 65535 with the A and AAAA RRsets for the QNAME since around
2016, in a form that predates and differs in detail from this
specification. Value 65535 is reserved in the RR TYPEs registry and is
not available for private use; the Private Use range is 65280-65534.
This document is in part an attempt to put that deployment on a
proper footing.

Recursive resolvers that do not support this mechanism return
SERVFAIL when a TYPE65535 query is sent through them to a Cloudflare
authoritative server, since they find A and AAAA RRs in the ANSWER
section of a response to a query of a different type.

# RRTYPE Allocation Template {#template}

~~~
DNS RRTYPE PARAMETER ALLOCATION TEMPLATE

A. Submission Date: TBD

B.1 Submission Type:  [X] New RRTYPE  [ ] Modification to RRTYPE
B.2 Kind of RR:  [ ] Data RR  [X] Meta-RR

C. Contact Information for submitter (will be publicly posted):
   Name: Joe Abley
   Email Address: jabley@cloudflare.com

D. Motivation for the new RRTYPE application.

   See draft-jabley-dnsop-addr-query, Section 1.

E. Description of the proposed RR type.

   See draft-jabley-dnsop-addr-query, Section 3.

F. What existing RRTYPE or RRTYPEs come closest to filling that
   need and why are they unsatisfactory?

   A and AAAA publish addresses, but obtaining both requires two
   queries, and the client must choose which to send. RFC 10029
   allows both to be requested in one query, but the client still
   chooses. ANY is not limited to addresses, and responders may
   answer it minimally (RFC 8482).

G. What mnemonic is requested for the new RRTYPE (optional)?

   ADDR

H. Does the requested RRTYPE make use of any existing IANA
   registry or require the creation of a new IANA subregistry in
   DNS Parameters?

   No.

I. Does the proposal require/expect any changes in DNS
   servers/resolvers that prevent the new type from being
   processed as an unknown RRTYPE (see RFC 3597)?

   Yes. ADDR is a QTYPE; responders and resolvers must implement
   it. Initiators discover support before using it and fall back
   to A and AAAA queries when it is missing, so software that does
   not implement it is never relied upon to process it. See
   draft-jabley-dnsop-addr-query, Section 4.

J. Comments:
~~~

# Acknowledgments
{:numbered="false"}

This is not the first attempt to specify some kind of multi-QTYPE
functionality. The bravery and foolish optimism of all those that
came before is hereby acknowledged, as is the success of {{RFC10029}}
in finally getting one published.

An early implementation of this mechanism was written for
Cloudflare's authoritative DNS servers by Olafur Gudmundsson,
Christian Elmerot and Pavel Odintsov, starting around 2016.

This document was prepared with the help of two AI tools. Claude Code
(Anthropic) was used to explore ideas, to research prior work, to
check statements about other documents and IANA registries, and to
check the document for internal consistency. Lumo (Lumo Max 2.0) was
used for an independent review of the document before submission. The
text was written and edited by the author and by both tools, and it is
difficult to assess precisely how much each contributed. The author
reviewed the final text and is responsible for its content.
