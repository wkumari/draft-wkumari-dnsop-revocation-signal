---
title: "DNS Signalling of Certificate Revocation"
category: info

docname: draft-wkumari-dnsop-revocation-signal-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "DNS Operations"
keyword:
 - certificate
 - revocation
venue:
  group: "DNS Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop"
  github: "wkumari/draft-wkumari-dnsop-revocation-signal"
  latest: "https://wkumari.github.io/draft-wkumari-dnsop-revocation-signal/draft-wkumari-dnsop-revocation-signal.html"

author:
  -
    ins: W. Kumari
    fullname: Warren Kumari
    organization: Google, Inc.
    email: warren@kumari.net
  -
    fullname: Yaroslav Rosomakho
    organization: Zscaler
    email: yrosomakho@zscaler.com

normative:
  RFC4648:
  RFC5280:
  RFC9460:

informative:
  RFC4033:
  RFC6960:
  RFC8484:

...

--- abstract

Existing certificate revocation mechanisms, such as Certificate Revocation
Lists (CRLs) and the Online Certificate Status Protocol (OCSP), are not
universally deployed or checked. This document defines a new "revoke"
SvcParamKey for the DNS HTTPS resource record. A domain owner can use it to
tell clients that a specific certificate, identified by its SHA-256 hash,
should not be trusted for connections to that name. The mechanism is
opportunistic and is intended to complement existing revocation methods, not
replace them.


--- middle

# Introduction

Various solutions to the certificate revocation problem have been proposed and
implemented. These include Certificate Revocation Lists (CRLs) {{RFC5280}} and
the Online Certificate Status Protocol (OCSP) {{RFC6960}}. For a number of
reasons, including privacy, scalability, and distribution concerns, these
mechanisms are not universally used, and many clients do not check them.

This document defines a new mechanism that allows a domain owner to publish, in
the DNS, that a certificate should not be trusted for connections to that name.
Clients that support the HTTPS resource record {{RFC9460}} already query it
before connecting, so this signal adds no extra round trips and does not reveal
the client's browsing activity to any additional third party.

This mechanism does not completely solve the certificate revocation problem,
and does not claim to. It should be viewed as an opportunistic, "better than
nothing" improvement.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

# The "revoke" SvcParamKey

## Overview

Clients that support {{RFC9460}} query the HTTPS resource record before
connecting to an HTTPS origin. For example:

~~~ dns
www.example.com. 3600 IN HTTPS 1 . alpn="h2,h3"
~~~

If the private key for one of example.com's certificates is compromised (for
example, because a web server is stolen), the domain owner may want to tell
clients to stop trusting that certificate. To do so, they add a "revoke"
SvcParam to the HTTPS record, containing the SHA-256 hash of the certificate:

~~~ dns
www.example.com. 3600 IN HTTPS 1 . alpn="h2,h3" (
    revoke="sAck8s39LdqyGpljln816vgmjEg2Cktla85NEaIKWvs=" )
~~~

A client that receives this record will not accept the certificate with that
hash for connections to www.example.com.

## Format

The value of the "revoke" SvcParam is a list of one or more certificate
hashes. Each hash is the SHA-256 digest of the DER encoding of the entire
certificate, as defined in {{RFC5280}}.

Wire format:
: The SvcParamValue is a concatenation of one or more 32-octet SHA-256
  digests. Its length MUST be a non-zero multiple of 32 octets. Clients MUST
  ignore a "revoke" SvcParam whose length is not a non-zero multiple of 32.

Presentation format:
: A comma-separated list of digests, each encoded in base64 (Section 4 of
  {{RFC4648}}), using the value-list format defined in {{RFC9460}}.

Future documents can define additional SvcParamKeys if hash algorithms other
than SHA-256 are needed.

## Publisher Behavior

A domain owner that wants to revoke a certificate adds its hash to the
"revoke" SvcParam of every HTTPS record for each name that the certificate
covers and the domain owner controls.

Publishers SHOULD keep a hash in the "revoke" SvcParam until the revoked
certificate has expired. Removing it earlier allows clients to trust the
certificate again once their cached copy of the record expires.

Publishers SHOULD continue to revoke the certificate using existing mechanisms
(e.g., CRLs and OCSP) as well. This mechanism supplements them.

## Client Behavior

A client that receives an HTTPS RRset containing a "revoke" SvcParam MUST NOT
accept a certificate whose SHA-256 hash matches any listed value when
connecting to the name the HTTPS record was retrieved for. If the server
presents a matching certificate, the client MUST treat it as a certificate
validation failure and abort the TLS handshake.

The signal applies only to the queried name. It does not affect connections to
other names, even if the same certificate covers them (for example, as a
Subject Alternative Name).

A "revoke" SvcParam can only cause a client to reject a certificate. It MUST
NOT cause a client to accept a certificate that would otherwise fail
validation.

## Caching

The revocation signal is cached along with the HTTPS RRset and is in effect
only for the RRset's TTL. Clients MUST NOT keep the revocation after the
cached RRset expires.

This limit is deliberate. If revocations were permanent, a malicious or
compromised DNS resolver could permanently revoke certificates for any domain,
including domains that never use this mechanism. Limiting the revocation to
the TTL limits the damage to the same window in which the resolver can already
interfere with the client's connections.


# Security Considerations

An attacker who can control the client's access to the DNS can suppress the
"revoke" SvcParam. This is an important limitation: an attacker with a stolen
private key who is on-path between the client and the server is often also
able to tamper with the client's DNS traffic. Using DNSSEC {{RFC4033}} with
client-side validation, or encrypted DNS (e.g., DNS over HTTPS {{RFC8484}}) to
a trusted resolver, reduces this risk, but neither is universally deployed.

A malicious recursive resolver could add a false "revoke" SvcParam and so
temporarily block access to a site. This does not give the resolver any new
capability: it could already deny service by, for example, returning
127.0.0.1 as the address of the site. The caching limits in
{{caching}} prevent such a resolver from causing lasting harm.


# Privacy Considerations

Clients already query the HTTPS record as part of connection setup, so this
mechanism adds no new queries and reveals no information to parties other than
the client's DNS resolver. This differs from OCSP, where the client tells the
Certificate Authority's OCSP responder which sites it visits.


# IANA Considerations

IANA is requested to add the following entry to the "Service Parameter Keys
(SvcParamKeys)" registry {{RFC9460}}:

| Number | Name   | Meaning                          | Change Controller | Reference     |
|--------|--------|----------------------------------|-------------------|---------------|
| TBD    | revoke | Hashes of revoked certificates   | IETF              | This document |


--- back

# Acknowledgments
{:numbered="false"}

TODO: Add acknowledgments.
