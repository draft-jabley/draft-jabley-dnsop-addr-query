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
RRSets associated with it, such as A and AAAA for addresses, HTTPS
for web services, or MX for mail. Today the client has to decide for
itself which RRSets to ask for, and asks for each of them using a
specific QTYPE.

This document specifies BUNDLE, a pseudo query type. A query with
QTYPE=BUNDLE asks the responder to return the RRSets that it considers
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
information about a name in RRSets of different types. A client that
wants to connect to a web service at a name typically sends queries
for A and AAAA {{!RFC3596}}, and increasingly for HTTPS {{?RFC9460}}
too, often in parallel {{?RFC8305}}. A client that wants to deliver
mail to a domain sends a query for MX, and then for the addresses of
the mail exchangers it finds.

The DNS Multiple QTYPEs mechanism {{!RFC10029}} allows a client to ask
for several RRSets in a single query, by listing additional QTYPEs in
an EDNS(0) option. That mechanism leaves the choice of what to ask for
entirely with the client.

The responder is often better placed than the client to know which
RRSets are useful for a name. An authoritative server that knows a
name is a web service could return A, AAAA and HTTPS RRSets together;
one that knows a name is a mail domain could return MX RRSets, the
addresses of the mail exchangers, and related policy records. An
authoritative server that synthesises addresses on the fly may know
that a particular name is only reachable over one address family. A
client that enumerates A, AAAA and HTTPS cannot ask "what do I need to
know about this name?"; it can only ask using specific QTYPEs.

This document specifies a pseudo query type, BUNDLE, that asks that
question. The responder decides which RRTypes constitute the most
useful answer for the owner name, and returns them together.

BUNDLE is not a replacement for {{RFC10029}}. A client that needs a
specific set of RRSets should use that mechanism, or separate queries.
BUNDLE is for the case where the client is content to let the
responder decide.

BUNDLE is not a revival of QTYPE=ANY. A responder to an ANY query may
return any subset of the RRSets at the name, including a single
arbitrary one {{?RFC8482}}, so clients cannot rely on the response for
anything, and support for ANY is being reduced further
{{?I-D.jabley-dnsop-no-longer-support-any}}. BUNDLE does not use ANY
queries. A response to a BUNDLE query is the responder's deliberate
selection of what is useful, and its size over UDP is bounded
({{udp}}).

An early, narrower form of this mechanism, returning A and AAAA RRSets
only, has been deployed on Cloudflare's authoritative DNS servers since
around 2016; see {{deployment}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document assumes familiarity with DNS terminology as described in
{{!RFC9499}}.

The following terms are used in this document.

Initiator:
: A DNS component that sends a query, such as a stub resolver, or a
  recursive resolver sending queries to authoritative servers.

Responder:
: A DNS component that receives queries and generates responses, such
  as an authoritative server, or a recursive resolver answering its
  clients. A recursive resolver is both a responder and an initiator.

Bundle:
: The set of RRSets that a responder selects as most useful in
  response to a BUNDLE query for a particular (QNAME, QCLASS). A bundle
  has two parts: RRSets owned by the QNAME, which are returned in the
  ANSWER section, and related RRSets owned by other names, which are
  returned in the ADDITIONAL section.

Address RRType:
: A or AAAA.

Stream transport:
: DNS over TCP {{!RFC7766}}, DNS over TLS {{?RFC7858}}, DNS over HTTPS
  {{?RFC8484}} or DNS over QUIC {{?RFC9250}}: at the time of writing,
  every standardised transport for DNS messages other than UDP.

# The BUNDLE Query Type {#specification}

BUNDLE is a QTYPE in the range reserved for QTYPEs and Meta-TYPEs by
{{Section 3.1 of !RFC6895}}. It is defined only for CLASS IN; a
responder treats a BUNDLE query for any other class as it would an
unsupported QTYPE.

## Sending BUNDLE Queries

Apart from the QTYPE, a BUNDLE query is constructed exactly as a query
with QTYPE=A or QTYPE=AAAA would be.

An initiator SHOULD NOT send a BUNDLE query to a responder unless it
has discovered that the responder supports BUNDLE, or is probing for
support ({{discovery}}).

## Constructing BUNDLE Responses {#auth}

A responder, whether an authoritative server answering from its own
data or a recursive resolver building a bundle itself
({{recursive}}), constructs a response as follows.

1. A responder that would not answer the query with data, such as an
   authoritative server that is not authoritative for the QNAME,
   responds as it would to a query with any other QTYPE, for example
   with a referral or with REFUSED. If the QNAME owns a CNAME RR, or is
   redirected by a DNAME RR {{!RFC6672}}, the responder
   follows the chain of redirections as it would for any data RRType,
   placing the DNAME RRs and the CNAME RRs, including any synthesised
   from DNAME RRs, in the ANSWER section. "The QNAME" in the remaining
   steps then means the name at the end of the chain.

2. The responder chooses the bundle by local policy. Absent any
   policy, the bundle is every A and AAAA RRSet at the QNAME. The
   bundle can contain:

   - RRSets of data RRTypes that exist at the QNAME, or that the
     responder would synthesise for it, including AAAA RRSets
     synthesised by DNS64 {{?RFC6147}};

   - RRSets that additional section processing for those RRSets would
     produce, such as the addresses of MX or HTTPS targets; and

   - RRSets owned by other names related to the QNAME, such as names
     formed by prefixing it with underscore labels {{?RFC8552}}.

   An authoritative server only includes RRSets owned by other names if
   they are in a zone for which it is authoritative.

3. RRSets in the bundle owned by the QNAME go in the ANSWER section.
   All other RRSets in the bundle go in the ADDITIONAL section, and
   MUST NOT go in the ANSWER section. RRSIG RRs accompany each RRSet
   when DO=1 {{!RFC4035}}. Nothing else goes in either section, apart
   from the OPT pseudo-RR {{!RFC6891}}.

4. The responder includes no proofs of nonexistence for RRTypes it
   leaves out of the bundle, whether or not they exist.

5. If the bundle contains no RRSets owned by the QNAME, the responder
   responds as it would to a query for an RRType that does not exist
   at the QNAME: NXDOMAIN or NODATA, with the usual AUTHORITY section
   and proofs of nonexistence.

## BUNDLE over UDP {#udp}

Over UDP, a bundle MUST contain only A and AAAA RRSets owned by the
QNAME, together with any CNAME, DNAME and RRSIG RRs. A responder answering
over UDP leaves everything else out, without setting TC=1.

If the address RRSets do not all fit, the responder MAY leave out
whole RRSets to make the response fit, and sets TC=1 only if no
address RRSet fits. A responder MUST NOT truncate an RRSet.

## BUNDLE over Stream Transports

Over a stream transport, the full bundle is returned. If the RRSets
that belong in the ANSWER section do not fit, the responder MAY leave
out whole RRSets as for UDP. RRSets in the ADDITIONAL section MAY be
left out to make the response fit.

## Failures and Extended DNS Errors {#errors}

If a responder cannot obtain an RRSet it would include in a bundle, it
leaves that RRSet out, returns the rest, and includes an Extended DNS
Error {{!RFC8914}} for each failure, with the INFO-CODE it would have
returned for a query for that RRSet alone, such as 22 (No Reachable
Authority). The EXTRA-TEXT field SHOULD give the owner name and RRType
of the RRSet concerned, for RRSets destined for either section.

If no RRSet owned by the QNAME can be obtained because of such
failures, the responder returns SERVFAIL, with the same Extended DNS
Errors.

## Recursive Resolvers {#recursive}

A recursive resolver handles BUNDLE queries as follows.

1. If a recursive resolver cannot answer a BUNDLE query from its cache,
   and has discovered that the authoritative servers for the QNAME
   support BUNDLE ({{discovery}}), the resolver sends them a BUNDLE
   query and returns the bundle it receives.

2. If a recursive resolver cannot answer a BUNDLE query from its cache
   and has not discovered support, the resolver builds the bundle
   itself, as described in {{auth}}, sending queries for any RRSets in
   the bundle that it does not hold.

3. When a recursive resolver builds a bundle itself, the resolver's
   policy MAY be informed by the RRSets it already holds in its cache
   for the QNAME, or by the RRTypes its clients commonly query for at
   that name. Absent any such policy, the bundle is the A and AAAA
   RRSets.

4. A recursive resolver caches the RRSets in a BUNDLE response from an
   authoritative server as if they had been received in responses to
   queries for their own types, subject to {{Section 5.4.1 of
   !RFC2181}}.

5. A recursive resolver MAY cache the composition of a bundle received
   from an authoritative server, for no longer than the smallest TTL in
   the bundle, and use it to answer later BUNDLE queries from cache.

6. A recursive resolver that would send a BUNDLE query to the
   authoritative servers (point 1) MUST NOT instead answer by
   assembling a bundle from cached RRSets of its own choosing.

7. A recursive resolver MAY remove RRSets from a bundle received from
   an authoritative server.

8. A recursive resolver applies to a bundle any filtering it applies to
   individual responses, such as DNS rebinding protection or response
   policy zones.

9. A recursive resolver MUST NOT add RRSets to a bundle received from
   an authoritative server, other than AAAA RRSets synthesised by
   DNS64.

## Receiving BUNDLE Responses {#receiving}

An initiator that receives a NOERROR response with at least one RRSet
owned by the QNAME in the ANSWER section treats the bundle as the
responder's selection of what is useful. It SHOULD NOT send separate
queries for address RRTypes absent from a bundle that contains an
address RRSet, and MAY send separate queries for anything else it
needs. It MAY use RRSets in the ADDITIONAL section, subject to the
usual rules for additional data, and MUST NOT treat their absence as
meaningful.

An initiator MUST fall back to separate queries for the RRTypes it
needs if it receives:

- a NOERROR response with no RRSet owned by the QNAME in the ANSWER
  section; or

- SERVFAIL, NOTIMP, FORMERR or REFUSED, or no response.

It SHOULD then record the responder as not supporting BUNDLE, unless
the separate queries also return no data, or the response carried
Extended DNS Errors of the kind described in {{errors}}.

## Discovering Support for BUNDLE {#discovery}

An initiator learns that a responder supports BUNDLE from, in order of
precedence, local configuration, an SVCB advertisement, or probing.
None of these needs an authenticated channel; see {{rationale}}. An
initiator that has recorded a responder as not supporting BUNDLE
SHOULD NOT send it BUNDLE queries until that record expires.

### Local Configuration

Initiators SHOULD support configuration that marks particular
responders as supporting, or not supporting, BUNDLE. Configuration
overrides any other mechanism.

### SVCB Advertisement {#svcb}

A DNS server that supports BUNDLE includes the "bundle" SvcParamKey
({{iana}}) in the SVCB RRs that describe it under the "dns" mapping
{{!RFC9461}}:

- a recursive resolver, in its SVCB RRs for _dns.resolver.arpa
  {{!RFC9462}} and in any SVCB RRs used for Discovery of
  Network-designated Resolvers {{?RFC9463}};

- an authoritative server, in the SVCB RRs owned by the name derived
  from its nameserver name ({{RFC9461}}), e.g. _dns.ns1.example.net.

"bundle" has no value; a client MUST treat a non-empty value as
malformed. It describes how the server handles queries, not a
transport, and applies to every transport by which the server can be
reached, including unencrypted UDP and TCP. A client that understands
"bundle" honours it in any SVCB RR in the RRSet. A server with no
encrypted transport can publish an SVCB RR with "bundle" and no
"alpn"; clients that do not understand "bundle" treat that RR as
incompatible ({{Section 4.1 of RFC9461}}) and ignore it.

~~~
_dns.resolver.arpa.     7200  IN  SVCB  1 dns.example.net. (
                                     alpn=dot bundle )

_dns.ns1.example.net.   3600  IN  SVCB  1 . bundle
~~~

A stub resolver MAY act on "bundle" seen in _dns.resolver.arpa without
Verified Discovery ({{Section 4.2 of RFC9462}}). A recursive resolver
MAY send BUNDLE queries to every address of a nameserver whose SVCB
RRSet includes "bundle".

A server that advertises "bundle" MUST support BUNDLE on every
address and transport the advertisement covers, including every
anycast instance {{?RFC4786}} of each address.

### Probing {#probing}

An initiator with neither configuration nor an SVCB advertisement for a
responder MAY probe it:

1. The next time it needs to send a query for A or AAAA to the
   responder, it sends queries for A, AAAA and BUNDLE in parallel.

2. If the BUNDLE response is NOERROR, every A and AAAA RRSet in it
   matches the separate responses, and it is not empty when the
   separate responses were not, the responder supports BUNDLE.

3. If the BUNDLE response is anything else, the responder does not
   support BUNDLE.

4. If the A and AAAA responses were both negative, the probe is
   inconclusive.

The initiator records the result with a timestamp, and probes again
when the record is older than a locally configured lifetime, such as
one day. It answers the triggering query from the A and AAAA
responses, whatever the outcome.

# Examples {#examples}

The examples below show the output of the ISC "dig" utility, edited
for brevity. Signatures and other long values are elided as "[...]".
The first two examples show responses received over a stream
transport. Over UDP, the responder would have returned only the A and
AAAA RRSets owned by the QNAME (see {{udp}}).

## A Web Service

The authoritative server knows that www.example.com is a web service,
and returns its addresses and its HTTPS RRSet.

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
returns its MX RRSet, the addresses of the mail exchanger, and its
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
AAAA query fails, so the resolver returns the A RRSet with an Extended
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
clients sending separate queries will still see every RRSet. BUNDLE
does not provide a way to hide data.

Anything in a bundle beyond address RRSets is only delivered over
stream transports (see {{udp}}). Initiators that want the full bundle,
such as mail transfer agents looking up MX RRSets, need to use a
stream transport.

# Security Considerations

## Amplification

BUNDLE responses are larger than responses to queries for single
RRTypes, and the related RRSets permitted in the ADDITIONAL section
make them larger still. Over UDP this is limited by {{udp}} to
the size of a combined A and AAAA response, an amplification potential
that is modest and much smaller than that of an ANY query answered in
full. Larger bundles are only returned over stream transports, which are not
useful for reflection attacks. Responders MAY also answer any BUNDLE
query over UDP with TC=1.

With DNSSEC, each RRSet in a BUNDLE response carries its own
signatures, so responses for signed zones are larger again, and more
so for signature algorithms that produce large signatures.

## Resolver Workload

A recursive resolver that builds a bundle itself (see {{recursive}})
does more upstream work per client query than it would for a single
RRType. This is comparable to the work a client causes by sending the
separate queries itself.

## Integrity of a Bundle

The composition of a bundle is not protected by DNSSEC: a validating
initiator can verify each RRSet that is present, but cannot tell
whether an RRSet was omitted by the authoritative server or removed on
the way. An attacker on the path could remove an RRSet to steer a
client, for example towards a particular address family. An attacker
in that position can already block queries for individual types, so
this does not introduce a new capability, but initiators that need
assurance can send separate queries.

## Tampering with Discovery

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
| BUNDLE  | TBD1  | RRSets the responder considers useful | This document |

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

# Design Rationale {#rationale}

This appendix explains some of the choices made in {{specification}}.

## Why the Responder Chooses

{{RFC10029}} lets a client ask for several RRTypes at once, but the
client must still know what to ask for. The authoritative server often
knows better: that a name is a web service, a mail domain, or reachable
over only one address family. BUNDLE lets the client ask "what do I
need to know about this name?" and leaves the answer to the party with
the context.

## Why Not Redefine ANY

ANY already asks for "everything at this name", and could in principle
be redefined to mean "what the responder considers useful". But ANY
is answered inconsistently by deployed software {{RFC8482}}, is a
well-known amplification vector, and is being deprecated
{{I-D.jabley-dnsop-no-longer-support-any}}, which advises that new
protocols not use it. Changing its meaning would leave initiators
unable to tell which behaviour they were getting. A new QTYPE, with
discovery and mandatory fallback, avoids that ambiguity.

## Why There Are No Proofs of Nonexistence

A bundle is a selection of useful data, not an answer to a set of
questions. A missing RRType might not exist, or might simply not have
been selected; proofs of nonexistence for some types and positive data
for others would mix two different ideas. A client that needs to know
whether a particular RRType exists can ask for it directly.

## Why Resolvers May Remove but Not Add

A resolver may know things about its clients' network that the
authoritative server does not, and already filters responses for
reasons such as DNS rebinding protection. Removing RRSets does to the
client only what the authoritative server could have done. Adding
RRSets would override a deliberate omission by the authoritative
server, which defeats the purpose of letting it choose.

This rule cannot be enforced by DNSSEC: signatures cover individual
RRSets, not the composition of a bundle, so a genuine RRSet added by a
resolver would validate. A stub resolver cannot tell whether an
omission was made by the authoritative server or by its resolver, but
this is no different from the trust a stub already places in its
resolver for every other response. A stub that is not prepared to
extend that trust can do its own recursion, or use an encrypted
transport {{?RFC7858}} {{?RFC8484}} {{?RFC9250}} to a resolver it
trusts.

## Why UDP Carries Only Addresses

Limiting UDP responses to address RRSets keeps their size close to
that of a combined A and AAAA response, which is the deployed behaviour
described in {{deployment}} and has modest amplification potential.
Larger bundles go over stream transports, consistent with the general
move of large DNS responses away from UDP. An initiator that wants
only addresses uses UDP and gets a complete, useful answer; one that
wants the full selection uses a stream transport from the start.
Setting TC=1 whenever a bundle held more than addresses would only add
a round trip for initiators that cannot use the extra data anyway.

## Why Discovery Needs No Authentication

BUNDLE is meant to work over transports without TLS, so discovery
cannot rely on an authenticated channel. Instead, safety comes from the
fallback rule in {{receiving}}: an initiator that sends BUNDLE to a
responder without support gets an error or an empty answer, falls back
to separate queries, and loses one round trip. A false advertisement,
or a poisoned probe, costs no more than that. The price is extra
queries for names that have no data at all.

Discovery through _dns SVCB RRs reuses an existing mechanism. For
authoritative servers, the SVCB RRSet can be signed and cached, and a
resolver that already looks it up to discover encrypted transports
pays nothing extra.

## Why Recursive Resolvers May Guess

A recursive resolver that builds a bundle itself has no view of the
authoritative server's policy, but often has a good view of what its
clients want: the RRTypes they commonly query for at a name, and the
RRSets it already holds in its cache. Using that to choose a bundle
gives clients a useful answer without waiting for authoritative
servers to deploy BUNDLE.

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


# Deployment {#deployment}

Cloudflare's authoritative DNS servers have answered queries with
QTYPE 65535 with the A and AAAA RRSets for the QNAME since around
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
   answered with an arbitrary subset (RFC 8482), and support for it
   is being reduced (draft-jabley-dnsop-no-longer-support-any).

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
   draft-jabley-dnsop-bundle-query, Section 3 and Appendix B.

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
(Claude Opus 5.5, Anthropic) was used to explore ideas, to research prior work, to
check statements about other documents and IANA registries, and to
check the document for internal consistency. Lumo (Lumo Max 2.0, Proton)
was used for an independent review of the document before submission. The
text was written and edited by the author and by both tools, and it is
difficult to assess precisely how much each contributed. The author
reviewed the final text and is responsible for its content.
