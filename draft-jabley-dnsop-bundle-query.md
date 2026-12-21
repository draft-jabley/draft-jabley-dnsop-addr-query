---
title: "The BUNDLE Pseudo Query Type"
abbrev: "BUNDLE Query Type"
category: exp

docname: draft-jabley-dnsop-bundle-query-latest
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
 - svcb
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "draft-jabley/draft-jabley-dnsop-bundle-query"
  latest: "https://draft-jabley.github.io/draft-jabley-dnsop-bundle-query/draft-jabley-dnsop-bundle-query.html"

author:
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com

normative:

informative:

--- abstract

A DNS client that wants to use a domain name usually needs several
RRsets associated with it, such as A and AAAA for addresses, HTTPS
for web services, or MX for mail. Today the client has to decide for
itself which RRsets to ask for, and asks for each of them using a
specific QTYPE.

This document specifies BUNDLE, a pseudo query type. A query with
QTYPE=BUNDLE asks the responder to return the RRsets that it considers
most useful for the query name, in a single response. The selection is
made by the responder, which may have context about the name that the
client lacks.

Existing DNS software does not handle unknown query types in this
range consistently, so initiators discover support before using
BUNDLE, and fall back to separate queries whenever a response suggests
that support is missing.

--- middle

# Introduction {#intro}

The DNS {{!RFC1034}} {{!RFC1035}} publishes different kinds of
information about a name in RRsets of different types. A client that
wants to connect to a web service at a name typically sends queries
for A and AAAA {{!RFC3596}}, and increasingly for HTTPS {{?RFC9460}}
too, often in parallel {{?RFC8305}}. A client that wants to deliver
mail to a domain sends a query for MX, and then for the addresses of
the mail exchangers it finds.

The DNS Multiple QTYPEs mechanism {{!RFC10029}} allows a client to ask
for several RRsets in a single query, by listing additional QTYPEs in
an EDNS(0) option. That mechanism leaves the choice of what to ask for
entirely with the client.

The responder is often better placed than the client to know which
RRsets are useful for a name. An authoritative server that knows a
name is a web service could return A, AAAA and HTTPS RRsets together;
one that knows a name is a mail domain could return MX RRsets, the
addresses of the mail exchangers, and related policy records. An
authoritative server that synthesises addresses on the fly may know
that a particular name is only reachable over one address family. A
client that enumerates A, AAAA and HTTPS cannot ask "what do I need to
know about this name?"; it can only ask using specific QTYPEs.

This document specifies a pseudo query type, BUNDLE, that asks that
question. The responder decides which RRtypes constitute the most
useful answer for the owner name, and returns them together.

BUNDLE is not a replacement for {{RFC10029}}. A client that needs a
specific set of RRsets should use that mechanism, or separate queries.
BUNDLE is for the case where the client is content to let the
responder decide.

BUNDLE also differs from QTYPE=ANY. A responder to an ANY query may
return any subset of the RRsets at the name, including a single
arbitrary one {{?RFC8482}}, and clients cannot rely on the response
for anything. A response to a BUNDLE query is the responder's
deliberate selection of what is useful.

An early, narrower form of this mechanism, returning A and AAAA RRsets
only, has been deployed on Cloudflare's authoritative DNS servers since
around 2016; see {{deployment}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document assumes familiarity with DNS terminology as described in
{{!RFC9499}}.

"Initiator" refers to the side that sends a query. "Responder" refers
to an authoritative server, recursive resolver or other DNS component
that receives queries and generates responses. A recursive resolver is
both a responder (to its clients) and an initiator (towards
authoritative servers).

"Bundle" means the set of RRsets that a responder selects as most
useful in response to a BUNDLE query for a particular (QNAME, QCLASS).
A bundle has two parts: RRsets owned by the QNAME, which are returned
in the ANSWER section, and related RRsets owned by other names, which
are returned in the ADDITIONAL section.

"Address RRTYPE" means A or AAAA.

Stream transport:
: DNS over TCP {{!RFC7766}}, DNS over TLS {{?RFC7858}}, DNS over HTTPS
  {{?RFC8484}} or DNS over QUIC {{?RFC9250}}: at the time of writing,
  every standardised transport for DNS messages other than UDP.

# The BUNDLE Query Type {#specification}

BUNDLE is a QTYPE in the range reserved for QTYPEs and Meta-TYPEs by
{{Section 3.1 of !RFC6895}}. BUNDLE is defined only for CLASS IN; a
responder that receives a BUNDLE query for any other class responds
as it would for an unsupported QTYPE (see {{legacy}}).

## Sending BUNDLE Queries

An initiator sends a BUNDLE query in order to obtain the RRsets that
the responder considers most useful for a (QNAME, QCLASS). Apart from
the QTYPE, the query is constructed exactly as a query with QTYPE=A
or QTYPE=AAAA would be.

An initiator SHOULD NOT send a query with QTYPE=BUNDLE to a responder
unless it has discovered that the responder supports BUNDLE, or is
probing for support (see {{discovery}}). An initiator that sends
BUNDLE to a responder without support wastes a round trip; {{legacy}}
describes what such responders do, and {{receiving}} how the
initiator recovers.

## Constructing BUNDLE Responses {#auth}

A responder constructs a response to a BUNDLE query as follows. The
same steps apply to an authoritative server answering from its own
data and to a recursive resolver constructing a bundle itself (see
{{recursive}}).

1. If the responder is an authoritative server and the QNAME is at or
   below a zone cut for which it is not authoritative, it returns a
   referral, as it would for any other QTYPE. If the QNAME owns a
   CNAME RR, the responder follows the CNAME chain as it would for a
   query for any data RRTYPE, placing the CNAME RRs in the ANSWER
   section. References to the QNAME in the remaining steps then mean
   the name at the end of the chain.

2. The responder determines the bundle. How the responder chooses the
   bundle is a matter of local policy. Absent any such policy, the
   bundle is every A and AAAA RRset that exists at the QNAME, and
   nothing else. The bundle can contain:

   - RRsets of data RRTYPEs that exist at the QNAME, or that the
     responder would synthesise for the QNAME in response to a query
     for that RRTYPE;

   - RRsets that additional section processing for those RRsets would
     produce, for example the addresses of the targets of MX or HTTPS
     RRs; and

   - RRsets owned by other names that are related to the QNAME, such as
     names formed by prefixing the QNAME with underscore labels
     {{?RFC8552}}, that the responder considers useful together with
     the rest of the bundle.

   An authoritative server MUST only include RRsets owned by names
   other than the QNAME if they are in a zone for which it is
   authoritative.

3. The responder places the RRsets in the bundle that are owned by the
   QNAME in the ANSWER section, with the corresponding RRSIG RRs when
   DO=1 {{!RFC4035}}.

4. The responder places the remaining RRsets in the bundle in the
   ADDITIONAL section, with the corresponding RRSIG RRs when DO=1. It
   MUST NOT place RRsets owned by names other than the QNAME in the
   ANSWER section.

5. The responder places nothing else in the ANSWER or ADDITIONAL
   sections, apart from the OPT pseudo-RR {{!RFC6891}}.

6. The response makes no statement about RRtypes that are absent from
   it. The responder does not include proofs of nonexistence for RRtypes
   it leaves out, whether or not RRsets of those types exist.

7. If the bundle contains no RRsets owned by the QNAME, the responder
   responds as it would to a query for a single RRTYPE that does not
   exist at the QNAME: NXDOMAIN if the name does not exist, and otherwise NOERROR with an empty ANSWER
   section, in both cases with the usual AUTHORITY section contents and
   proofs of nonexistence when DO=1.

A DNS64 {{?RFC6147}} resolver includes in the bundle any AAAA RRset it
would synthesise in response to a query for AAAA. BUNDLE does not
change the well-known incompatibility between DNS64 and DNSSEC
({{Section 5.5 of RFC6147}}).

## BUNDLE over UDP {#udp}

Over UDP, a response to a BUNDLE query carries only address RRsets:
the ANSWER section MUST NOT contain RRsets of any other type, other
than RRSIG RRs and CNAME RRs, and the ADDITIONAL section MUST NOT
contain any part of the bundle. If the
bundle the responder would return over a stream transport contains
anything else, the responder sets TC=1, prompting the initiator to
retry over a stream transport, where the full bundle is returned.

This keeps BUNDLE over UDP to the modest size of a combined A and AAAA
response, which is also what the deployment described in
{{deployment}} returns, and moves larger responses to stream
transports, where amplification is not a concern. An initiator that
only wants addresses can use BUNDLE over UDP; one that wants the
responder's full selection uses a stream transport from the start.

## Truncation

If the RRsets of the bundle that belong in the ANSWER section do not
fit within the transport's size limit, the server sets TC=1 in the
usual way, and MUST NOT leave any of them out of a response that does
not have TC=1. RRsets of the bundle that belong in the ADDITIONAL
section MAY be left out to make the response fit, without setting
TC=1, as with any other additional section data.

## Failures and Extended DNS Errors {#errors}

A responder sometimes cannot obtain some of the RRsets it would
include in a bundle; this is mainly a concern for recursive resolvers
(see {{recursive}}). In that case the responder leaves those RRsets
out, returns the rest, and includes in the response an Extended DNS
Error {{!RFC8914}} describing each failure, using the INFO-CODE it
would have returned in a response to a query for that RRTYPE alone,
for example 22 (No Reachable Authority). The EXTRA-TEXT field SHOULD
name the RRTYPE concerned.

If no RRset can be included because of such failures, the responder
returns SERVFAIL, with the same Extended DNS Errors.

## Handling BUNDLE Queries at Recursive Resolvers {#recursive}

A recursive resolver that supports BUNDLE and receives a BUNDLE query
for a name that is not in its cache behaves as follows.

- If the resolver has discovered that the authoritative servers for
  the zone concerned support BUNDLE (see {{discovery}}), it sends a
  BUNDLE query to them and returns the bundle it receives.

- Otherwise, the resolver sends queries for A and AAAA and constructs
  the response itself as described in {{auth}}, with a bundle
  consisting of every A and AAAA RRset that exists. In this case the
  bundle reflects no policy at the authoritative server.

A resolver sends a BUNDLE query to an authoritative server only if it
has discovered that the server supports BUNDLE, or as part of a probe
(see {{probing}}).

The RRsets in a BUNDLE response are ordinary RRsets, and a resolver
caches them as it would if they had been received in responses to
queries for their own types, subject to the trustworthiness rules of
{{Section 5.4.1 of !RFC2181}}. RRsets from the ADDITIONAL section are
of lower trustworthiness, and a resolver MAY ignore them. A resolver
MAY also cache the composition of the bundle, keyed on (QNAME, QCLASS,
BUNDLE), for no longer than the smallest TTL of the RRs in the
bundle, and use that cached composition together with cached RRsets
to answer subsequent BUNDLE queries. A resolver MUST NOT answer a
BUNDLE query by assembling cached RRsets that were not obtained
together in a BUNDLE response if it would have sent a BUNDLE query to
the authoritative servers, since doing so would discard the
authoritative server's selection.

A resolver MAY remove RRsets from a bundle before returning it to its
client, for example because it has knowledge of the client's network
that the authoritative server lacks. A resolver MUST NOT add RRsets to
a bundle that the authoritative server left out of it, since doing
so would override a deliberate omission; the only exception is AAAA
RRsets synthesised by DNS64. This rule cannot be enforced by DNSSEC:
the RRSIGs in a BUNDLE response cover individual RRsets, not the
composition of the bundle, so a genuine RRset added by a resolver,
with its signatures, would validate. Any filtering that a resolver
applies to responses to queries for individual RRTYPEs, such as
removing private addresses to mitigate DNS rebinding, or policy
applied through a response policy zone, applies equally to the RRsets
in a BUNDLE response.

A stub resolver therefore cannot tell whether an omission was made by
the authoritative server or by its recursive resolver. This is no
different from the trust a stub resolver already places in its
recursive resolver for every other response. A stub resolver that is
not prepared to extend that trust can perform its own recursion, or
use an encrypted transport {{?RFC7858}} {{?RFC8484}} {{?RFC9250}} to
a resolver it does trust.

## Receiving BUNDLE Responses {#receiving}

An initiator that receives a NOERROR response to a BUNDLE query whose
ANSWER section contains at least one RRset owned by the QNAME (or by
the end of its CNAME chain) treats those RRsets as the responder's
selection of what is useful for the name. The initiator SHOULD NOT
send separate queries for address RRTYPEs that are absent from a
bundle that contains at least one address RRset. It MAY send separate
queries for any other RRTYPE it needs.

An initiator that receives a NOERROR response to a BUNDLE query with
no RRsets owned by the QNAME (or by the end of its CNAME chain) in the
ANSWER section MUST NOT conclude from it that the name has no data,
and MUST instead send separate queries for the RRTYPEs it needs. Such
a response can come from a responder that does not implement BUNDLE
(see {{legacy}}). If the separate queries return data, the initiator
records the responder as not supporting BUNDLE. This costs additional
queries for names that have no data at all, which is the price of
being able to use BUNDLE without a secure signal of support.

An initiator that receives SERVFAIL, NOTIMP, FORMERR or REFUSED in
response to a BUNDLE query, or no response, MUST fall back to separate
queries for the RRTYPEs it needs, and SHOULD record that the responder
does not support BUNDLE unless the response carries Extended DNS
Errors of the kind described in {{errors}}.

An initiator MAY use RRsets from the ADDITIONAL section, subject to
the usual rules for additional section data, but MUST NOT treat their
absence as meaningful.

## Discovering Support for BUNDLE {#discovery}

BUNDLE is intended to work over any transport, including UDP, so
discovery cannot depend on an authenticated channel. Instead, safety
comes from the fallback rules in {{receiving}}: an initiator that
sends BUNDLE to a responder that does not support it gets an error or
an empty answer, falls back to separate queries, and loses only a
round trip. Discovery mechanisms therefore serve to avoid that wasted
round trip, not to make BUNDLE safe.

An initiator learns that a responder supports BUNDLE in one of three
ways, listed in order of precedence: local configuration, an
advertisement in an SVCB RR, and probing. An initiator that records a
responder as not supporting BUNDLE SHOULD NOT send BUNDLE queries to
it until that record expires.

### Local Configuration

Initiators SHOULD support configuration that marks particular
responders as supporting, or not supporting, BUNDLE. This suits cases
where the initiator and the responder are operated by the same
organisation, or where a recursive resolver operator has an
arrangement with an authoritative DNS provider. Configuration
overrides any other discovery mechanism.

### SVCB Advertisement {#svcb}

A DNS server that supports BUNDLE signals this by including the
"bundle" SvcParamKey (see {{iana}}) in the SVCB RRs that describe it,
using the "dns" SVCB mapping {{!RFC9461}}:

- A recursive resolver includes "bundle" in the SVCB RRs it publishes
  for Discovery of Designated Resolvers {{!RFC9462}}, i.e. in its
  responses to queries for _dns.resolver.arpa with QTYPE=SVCB, and in
  any SVCB RRs used for Discovery of Network-designated Resolvers
  {{?RFC9463}}.

- An authoritative server includes "bundle" in SVCB RRs owned by the
  name formed from its nameserver name as specified in {{RFC9461}},
  e.g. _dns.ns1.example.net for the nameserver ns1.example.net on the
  default port.

The "bundle" SvcParamKey has no value; its presence indicates support.
Its presentation format is the key name alone, and its wire format
SvcParamValue is empty. A client MUST treat a non-empty value as a
malformed SVCB RR.

"bundle" describes the server's handling of queries, not a transport,
and applies to every transport by which the server can be reached,
including unencrypted DNS over UDP and TCP. A client that understands
"bundle" uses it from any SVCB RR in the RRset, whether or not that RR
is compatible for the purpose of selecting an encrypted transport. A
server that offers no encrypted transport can publish an SVCB RR with
"bundle" and no "alpn" key; {{Section 4.1 of RFC9461}} requires
clients that do not understand "bundle" to treat that RR as
incompatible, so it does not disturb transport selection.

~~~
_dns.resolver.arpa.     7200  IN  SVCB  1 dns.example.net. (
                                     alpn=dot bundle )

_dns.ns1.example.net.   3600  IN  SVCB  1 . bundle
~~~

A stub resolver that sees "bundle" in a SVCB RR for _dns.resolver.arpa
obtained from its resolver MAY send BUNDLE queries to that resolver,
over any transport, including the unencrypted transport over which the
SVCB RR was obtained. Verified Discovery ({{Section 4.2 of RFC9462}})
is not required, because a false advertisement costs at most a round
trip (see {{receiving}}).

A recursive resolver that sees "bundle" in the SVCB RRset for a
nameserver name MAY send BUNDLE queries to every address of that
nameserver. Looking up the SVCB RRset costs one additional query per
nameserver name, which can be cached for the TTL of the SVCB RRset; a
resolver that already looks up these RRsets for other reasons, such as
discovering encrypted transports, incurs no additional cost. Unlike
_dns.resolver.arpa, these RRsets can be signed and validated.

A server that advertises "bundle" MUST support BUNDLE on every
address and transport the advertisement covers. Authoritative servers
are often deployed using anycast {{?RFC4786}}, with many independent
instances answering on the same address, and all of them need to
support BUNDLE before the address is advertised as doing so.

### Probing {#probing}

An initiator that has neither configuration nor an SVCB advertisement
for a responder MAY probe for BUNDLE support. A recursive resolver
probing an authoritative server proceeds as follows; a stub resolver
can do the same with its recursive resolver.

1. When the resolver next needs to send a query with QTYPE=A or
   QTYPE=AAAA to that address, it sends queries for A, AAAA and BUNDLE
   for the same (QNAME, QCLASS) in parallel.

2. If the BUNDLE response is NOERROR, and every A or AAAA RRset in its
   ANSWER section matches the corresponding response to the separate
   query, and its ANSWER section is not empty when the A or AAAA
   response was not empty, the resolver records the address as
   supporting BUNDLE.

3. If the BUNDLE response is anything else, including NOERROR with an
   empty ANSWER section when the A or AAAA response was not empty, or
   FORMERR, NOTIMP, REFUSED, SERVFAIL or no response, the resolver
   records the address as not supporting BUNDLE.

4. If the A and AAAA responses were both negative, the probe is
   inconclusive and nothing is recorded.

Each record carries a timestamp, and the resolver repeats the probe
when the record is older than a locally configured lifetime. A
lifetime of one day is suggested as a starting point. Probing costs
one additional query per authoritative server address per lifetime.

The resolver uses the A and AAAA responses from a probe to answer the
query that triggered it, regardless of the probe's outcome.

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
outcomes for BUNDLE, since an initiator could read it as an assertion
that the name has no data. This is why {{receiving}} requires an
initiator to fall back to separate queries on receiving such a
response.

Separately, when an authoritative server that supports BUNDLE answers
a recursive resolver that does not, the resolver sees RRs in the
ANSWER section whose type does not match the QTYPE. The same tests
found that all three resolvers treated such responses as an error and
returned SERVFAIL to their clients.

It would help if DNS software responded with NOTIMP to a query whose
QTYPE is in the QTYPE and Meta-TYPE range and is not supported. That
would allow mechanisms like BUNDLE to be deployed more safely in
future, but does nothing for software already deployed.

# Examples {#examples}

The examples below show the output of the ISC "dig" utility, edited
for brevity. Signatures and other long values are elided as "[...]".
The first two examples show responses received over a stream
transport; over UDP, the responder would have set TC=1 (see {{udp}}).

## A Web Service

The authoritative server knows that www.example.com is a web service,
and returns its addresses and its HTTPS RRset.

~~~
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4055
;; flags: qr aa; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232

;; QUESTION SECTION:
;www.example.com.        IN  BUNDLE

;; ANSWER SECTION:
www.example.com.  300  IN  A      192.0.2.1
www.example.com.  300  IN  RRSIG  A 14 3 300 [...]
www.example.com.  300  IN  AAAA   2001:db8::1
www.example.com.  300  IN  RRSIG  AAAA 14 3 300 [...]
www.example.com.  300  IN  HTTPS  1 . alpn=h2,h3
www.example.com.  300  IN  RRSIG  HTTPS 14 3 300 [...]
~~~

## A Mail Domain

The authoritative server knows that example.org is a mail domain, and
returns its MX RRset, the addresses of the mail exchanger, and its
MTA-STS {{?RFC8461}} and SMTP TLS Reporting {{?RFC8460}} policy
records in the ADDITIONAL section.

~~~
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4056
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 4

;; QUESTION SECTION:
;example.org.                IN  BUNDLE

;; ANSWER SECTION:
example.org.           3600  IN  MX    10 mx.example.org.

;; ADDITIONAL SECTION:
mx.example.org.        3600  IN  A     192.0.2.25
mx.example.org.        3600  IN  AAAA  2001:db8::25
_mta-sts.example.org.  3600  IN  TXT   "v=STSv1; id=20261221"
_smtp._tls.example.org. 3600 IN  TXT   "v=TLSRPTv1; rua=[...]"
~~~

## A Partial Failure

A recursive resolver that does not know whether the authoritative
servers for example.com support BUNDLE builds the bundle itself. The
AAAA query fails, so the resolver returns the A RRset with an Extended
DNS Error.

~~~
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4057
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; EDE: 22 (No Reachable Authority): (AAAA)

;; QUESTION SECTION:
;api.example.com.        IN  BUNDLE

;; ANSWER SECTION:
api.example.com.  300  IN  A      192.0.2.7
~~~

# Operational Considerations

An operator that enables BUNDLE on an authoritative server whose
clients are mostly recursive resolvers without BUNDLE support gains
nothing until those resolvers learn of it, through configuration, the
SVCB advertisement in {{svcb}}, or probing.

A responder that applies policy to the bundle should bear in mind that
clients sending separate queries will still see every RRset. BUNDLE
does not provide a way to hide data.

Responders choosing a bundle should bear in mind that anything beyond
address RRsets is only delivered over stream transports (see
{{udp}}), so initiators that use UDP will see such bundles as
truncated and retry. Initiators that routinely want the full bundle
are better off using a stream transport from the start.

# Security Considerations

BUNDLE responses are larger than responses to queries for single
RRTYPEs, and the related RRsets permitted in the ADDITIONAL section
make them larger still. Over UDP this is limited by {{udp}} to
the size of a combined A and AAAA response, an amplification potential
that is modest and in practice much smaller than that of QTYPE=ANY.
Larger bundles are only returned over stream transports, which are not
useful for reflection attacks. Responders MAY also answer any BUNDLE
query over UDP with TC=1.

With DNSSEC, each RRset in a BUNDLE response carries its own
signatures, so responses for signed zones are larger again, and more
so for signature algorithms that produce large signatures.

A recursive resolver that builds a bundle itself (see {{recursive}})
does more upstream work per client query than it would for a single
RRTYPE. This is comparable to the work a client causes by sending the
separate queries itself.

The composition of a bundle is not protected by DNSSEC: a validating
initiator can verify each RRset that is present, but cannot tell
whether an RRset was omitted by the authoritative server or removed on
the way. An attacker on the path could remove an RRset to steer a
client, for example towards a particular address family. An attacker
in that position can already block queries for individual types, so
this does not introduce a new capability, but initiators that need
assurance can send separate queries.

An attacker that can modify SVCB responses can add or remove the
"bundle" SvcParamKey. Removing it causes initiators to send separate
queries, which is harmless. Adding it causes initiators to send BUNDLE
queries to a responder that may not support them. Because initiators
fall back to separate queries on an empty or failed BUNDLE response
(see {{receiving}}), the cost of such an attack is an extra round
trip, not a failed resolution. Probing results (see {{probing}}) can
likewise be poisoned by an attacker able to spoof authoritative
responses, with no worse effect than the same attacker could already
achieve by spoofing the separate responses.

# IANA Considerations {#iana}

IANA is requested to allocate a value for BUNDLE in the "Resource
Record (RR) TYPEs" registry within the "Domain Name System (DNS)
Parameters" registry group, from the range designated for QTYPEs and
Meta-TYPEs (128-255), as follows:

| TYPE    | Value | Meaning                               | Reference     |
| ---     | ---   | ---                                   | ---           |
| BUNDLE  | TBD1  | RRsets the responder considers useful | This document |

This document is Experimental, so the allocation is requested through
Expert Review ({{Section 3.1.1 of RFC6895}}), using the template in
{{template}}, rather than through Standards Action.

{{Section 3.1.1 of RFC6895}} asks that a new Meta-TYPE be one whose
processing is optional. BUNDLE meets the intent of that requirement in
the following sense: an initiator only sends a BUNDLE query after
discovering support (see {{discovery}}), and treats any unexpected
response, including an empty one, as a reason to fall back to
separate queries (see {{receiving}}). Software that does not
implement BUNDLE is therefore never relied upon to process it
correctly.

IANA is also requested to update the "iana-dns-class-rr-type" YANG
module as described in {{!RFC9108}}.

IANA is requested to register the following entry in the "DNS SVCB
Service Parameter Keys (SvcParamKeys)" registry {{!RFC9460}}:

| Number | Name   | Meaning                                    | Change Controller | Reference     |
| ---    | ---    | ---                                        | ---               | ---           |
| TBD2   | bundle | DNS server supports the BUNDLE pseudo QTYPE | IETF              | This document |

--- back

# Deployment {#deployment}

Cloudflare's authoritative DNS servers have answered queries with
QTYPE 65535 with the A and AAAA RRsets for the QNAME since around
2016. That behaviour corresponds to BUNDLE with the default policy
described in {{auth}}, but predates and differs in detail from this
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

   See draft-jabley-dnsop-bundle-query, Section 1.

E. Description of the proposed RR type.

   See draft-jabley-dnsop-bundle-query, Section 3.

F. What existing RRTYPE or RRTYPEs come closest to filling that
   need and why are they unsatisfactory?

   Separate queries for A, AAAA, HTTPS, MX and so on require the
   client to choose what to ask for. RFC 10029 allows several to be
   requested in one query, but the client still chooses. ANY may be
   answered with an arbitrary subset (RFC 8482).

G. What mnemonic is requested for the new RRTYPE (optional)?

   BUNDLE

H. Does the requested RRTYPE make use of any existing IANA
   registry or require the creation of a new IANA subregistry in
   DNS Parameters?

   No.

I. Does the proposal require/expect any changes in DNS
   servers/resolvers that prevent the new type from being
   processed as an unknown RRTYPE (see RFC 3597)?

   Yes. BUNDLE is a QTYPE; responders and resolvers must implement
   it. Initiators discover support before using it and fall back
   to separate queries when it is missing, so software that does
   not implement it is never relied upon to process it. See
   draft-jabley-dnsop-bundle-query, Section 4.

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
