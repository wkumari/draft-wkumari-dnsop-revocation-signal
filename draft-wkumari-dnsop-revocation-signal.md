---
title: "DNS Signalling of Certificate Revocation"
category: info

docname: draft-wkumari-dnsop-revocation-signal-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Internet"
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
    organization: Google, Inc.
    email: warren@kumari.net
  -
    fullname: Yaroslav Rosomakho
    organization: Zscaler
    email: yrosomakho@zscaler.com

normative:

informative:
  RFC1881:

...

--- abstract

Certificate revocation has traditionally been a hard problem to solve.
This document proposes that a site owner can publish that a certificate
should no longer be trusted.


--- middle

# Introduction

Various solution to the certificate revocation problem have been proposed and
implemented. These include Certificate Revocation Lists (CRLs {CITE}) and OCSP
({cite}). For various reasons, including privacy, distribution, etc these are
not universally used.

This document proposed a new mechanism whereby a site operator can publish, in
the DNS, that a certificate should not be trusted for a connection.

This does not, and does not claim to completely solve the certificate revocation
problem, and should instead be thought of as an opportunistic or better than
nothing security.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Detail

Many HTTP connections begin with a browser fetching an HTTPS record.
For example:

 www.example.com. HTTPS    1 . alpn="h2,h3"

If example.com were to lose their certificate, for example because one of their
webservers gets stolen, they may want to signal that it should no longer be trusted.
In order to do so, they can update their HTTPS record with a new, "revoke" attribute containing the serial number of the certificate that should not be trusted.

 www.example.com. HTTPS    1 . alpn="h2,h3" revoke=123456

When a client fetches the HTTPS record they will see this attribute, and will not trust a certificate for www.example.com with the serial number 123456.
This gets cached along with the DNS answer for www.example.com. It does not permanently revoke the certificate to prevent a malicious or compromised DNS server from revoking certificates for non-signalling sites. Obviously, a malicious recursive resolver could temporarily block access by falsely claiming that a certificate has been revoked - but this server could already do so by e.g returning 127.0.0.1 as the IP address.

# Security Considerations

This solution does not, and does not claim to completely solve the certificate
revocation problem. An attacker who can control the client's access to the DNS
will be able to suppress the "revoked" signal. There are mitigation to this as
well, including DoH to a "trusted" resolver, and DNSSEC (with client-side
validation), but these are not widely deployed.


# IANA Considerations

The IANA is requested to add "revoke" to the HTTPS record.

--- back

# Acknowledgments
{:numbered="false"}

The authors would like to thank the members of the TIPTOP working group for
their feedback and suggestions on this document, and for their work on the
broader topic of IP communication in space environments. In addition, the
authors would sincerely like to thank Kim Davies, John Curran and Geoff Huston
for helping us understand the history, complexity and sensitivities around IP
address governance. In addition, we would like to thank the members of the RIPE
Address Policy Working Group for their feedback and suggestions on this topic.
One of the authors (Warren) has an awful memory for names and faces, and is
embarrassed that he can't remember who all he spoke to about this topic, but he
is grateful to everyone who provided feedback and suggestions - please drop me
a note and I'll be happy to add you to this list.
