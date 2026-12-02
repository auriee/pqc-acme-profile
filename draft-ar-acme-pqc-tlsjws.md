---
title: "Post-Quantum Algorithm Agility for ACME"
abbrev: "PQ Algorithm Agility for ACME"
category: std

docname: draft-ar-acme-pqc-tlsjws-02
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "ACME"
keyword:
 - PQC
 - ACME

updates: RFC8555

venue:
  group: "acme"
  type: "Working Group"
  mail: "acme@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/acme/"


stand_alone: yes
pi: [toc, sortrefs, symrefs, strict, comments, docmapping]

author:
 -
    fullname: Aritra Banerjee
    organization: Nokia
    city: London
    country: United Kingdom
    email: "aritra.banerjee@nokia.com"
 -
    fullname: Tirumaleswar Reddy
    organization: Nokia
    city: Bangalore
    region: Karnataka
    country: India
    email: "k.tirumaleswar_reddy@nokia.com"

normative:
    RFC2119:
    RFC8174:
    RFC8555:
    RFC7518:
    IANA-JOSE:
      title: "JSON Web Signature and Encryption Algorithms"
      target: https://www.iana.org/assignments/jose
      author:
        - org: IANA
      date: false
informative:
    RFC7515:
    RFC8037:
    RFC8446:
    RFC9847:
    RFC9958:
    IANA-TLS:
      title: "Transport Layer Security (TLS) Parameters"
      target: https://www.iana.org/assignments/tls-parameters
      author:
        - org: IANA
      date: false


--- abstract

This document updates RFC 8555 (ACME) to remove the traditional mandatory-to-implement JSON Web Signature (JWS) algorithm, which a Cryptographically Relevant Quantum Computer (CRQC) can break. ACME deployments instead adopt post-quantum (PQ) and post-quantum/traditional (PQ/T) hybrid algorithms from the JOSE and TLS registries, with no further update to ACME.

--- middle

# Introduction

The Automatic Certificate Management Environment (ACME) {{RFC8555}} automates certificate issuance, validation, and management. ACME uses JSON Web Signatures (JWS) {{RFC7515}} to authenticate client requests to the Certificate Authority (CA), and relies on TLS {{RFC8446}} for the confidentiality and integrity of protocol messages and for authentication of the ACME server. Both depend on traditional public-key cryptography.

The emergence of Cryptographically Relevant Quantum Computers (CRQCs) threatens these mechanisms. Shor's algorithm renders RSA, ECDSA, and ECDH insecure. This has three consequences for ACME:

* An adversary with a CRQC can forge JWS signatures made with a traditional account key, impersonate the ACME client, and submit fraudulent certificate requests.

* An adversary with a CRQC can impersonate the ACME server in TLS.

* An adversary can record ACME traffic today and decrypt it once a CRQC is available ("Harvest Now, Decrypt Later"). This traffic carries account contact information, identifiers, and authorization state.

Section 6.2 of {{RFC8555}} requires ACME servers to implement ES256 and recommends Ed25519. A CRQC breaks both. ACME servers will need to withdraw them, which RFC 8555 does not permit for ES256. Mandating a specific post-quantum algorithm in their place would require another update to ACME at each future algorithm change. This document removes the algorithm requirements from ACME. To protect against a CRQC, ACME deployments use the post-quantum (PQ) and PQ/T hybrid entries in the IANA JOSE registry for JWS request authentication, and in the IANA TLS registries for key exchange and server authentication.

This document does not change ACME messages, resources, or challenge types.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms traditional, post-quantum (PQ), and PQ/T hybrid as described in {{RFC9958}}.

# Update to Section 6.2 of RFC 8555 {#update}

This document updates Section 6.2 of {{RFC8555}} as follows.

OLD:

> An ACME server MUST implement the "ES256" signature algorithm {{RFC7518}} and SHOULD implement the "EdDSA" signature algorithm using the "Ed25519" variant (indicated by "crv") {{RFC8037}}.

NEW:

> An ACME server selects the JWS signature algorithms it supports from the IANA "JSON Web Signature and Encryption Algorithms" registry {{IANA-JOSE}}. The "JOSE Implementation Requirements" column of that registry indicates which algorithms to implement.

The rest of Section 6.2 of {{RFC8555}} is unchanged.

Without a mandatory algorithm, a client and a server can still find an algorithm they both support. If a server rejects the JWS algorithm a client used, Section 6.2 of {{RFC8555}} requires the server to return a "badSignatureAlgorithm" error that lists the algorithms the server supports. The client then uses one of the listed algorithms for its account key.

# Post-Quantum Migration {#migration}

## JWS Request Authentication {#jws}

PQ and PQ/T hybrid JWS algorithms are registered in {{IANA-JOSE}}. Algorithms registered later apply to ACME without an update to this document.

ACME clients sign JWS requests with their account key. A client whose account uses a traditional account key changes to a PQ or PQ/T hybrid account key with the key rollover procedure in Section 7.3.5 of {{RFC8555}}, without creating a new account.

## The ACME Channel {#tls}

ACME deployments use the PQ and PQ/T hybrid entries in the IANA "TLS Supported Groups" registry for key exchange, and in the IANA "TLS SignatureScheme" registry for server authentication {{IANA-TLS}}. The "Recommended" column of these registries is defined in {{RFC9847}}.

# Security Considerations

Removing the algorithm requirements from {{RFC8555}} does not by itself protect an ACME deployment against a CRQC. PQ or PQ/T hybrid JWS protects ACME requests against forgery, but does not protect the ACME channel:

* If the TLS key exchange is traditional, an adversary can record ACME traffic and decrypt it once a CRQC is available.

* If TLS server authentication is traditional, an adversary with a CRQC can impersonate the ACME server in TLS.

A server that still accepts traditional JWS algorithms exposes only accounts that use a traditional account key. An adversary with a CRQC can forge requests for such an account, including a key rollover request that moves the account to a key the adversary controls. Accounts that use a PQ or PQ/T hybrid account key are not affected.

The security considerations in {{RFC9958}} apply.

# IANA Considerations

This document has no IANA actions.

--- back

# Acknowledgements
{:numbered="false"}

Thanks to Aaron Gable, Mike Ounsworth, David Benjamin, Michael Sweet, and Alexandre Augusto Giron for their reviews and discussion.
