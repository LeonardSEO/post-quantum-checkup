# Standards and dated developments

Baseline reviewed 3 December 2026. Recheck primary sources when a request concerns recent news, timelines, jurisdiction or product support. Note the event date, intended audience, evidence and practical consequence. If sources are unavailable, label the baseline date. Do not turn a vendor roadmap into a legal obligation.

| Function | Migration reference |
|---|---|
| Establishing a shared secret | ML-KEM, standardized in [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final). Use it through a supported protocol. In TLS, X25519MLKEM768 combines classical X25519 with ML-KEM-768. |
| Digital signatures | ML-DSA, standardized in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final). SLH-DSA is a hash-based alternative under [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). Verify protocol, format, issuer and verifier support. |
| Bulk encryption and hashing | Evaluate symmetric encryption, hash functions and key protection separately. AES-256 data encryption can coexist with quantum-vulnerable public-key wrapping. |

RSA and elliptic-curve schemes have different roles across protocols. TLS 1.3 can authenticate with an RSA credential while using a different mechanism for session keys. Hybrid key establishment can reduce exposure to capture-now-decrypt-later attacks while certificate authentication still depends on classical signatures. PQC runs on conventional hardware. Distinguish standardized algorithms from deployment support and policy requirements.

## US guidance and December 2026 events

- **27 October 2026.** Final [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) describes deprecation of quantum-vulnerable public-key cryptography after 2030 and disallowance after 2035 under NIST standards and guidance, with earlier requirements for certain sensitive federal systems. Check the exact use, jurisdiction and applicable policy.
- **30 November and 1 December 2026.** Research on lattice problems prompted assessments by the [UK NCSC](https://www.ncsc.gov.uk/sites/default/files/2026-12/NCSC-statement-on-recent-post-quantum-cryptography-research_0.pdf) and [Cloudflare](https://blog.cloudflare.com/pq-is-still-safe/). Both distinguished theoretical results from a practical attack on deployed standardized lattice schemes.
- **2 December 2026.** Read the [ONCD, NSA and CISA joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) and the [NSA advisory for national security systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). The latter calls for immediate transition for US national security systems. An accelerated migration advisory is not evidence that a properly generated RSA-2048 key was publicly factored. Require a reproducible public result before reporting a public break.

Use dated vendor documentation for implementation behavior, such as the [OpenSSL TLS group configuration reference](https://docs.openssl.org/master/man3/SSL_CONF_cmd/). OpenSSL 3.5 introduced X25519MLKEM768 at the head of the default group list. Confirm actual build, policy and negotiated group. When evaluating a Dutch organization, check current Dutch NCSC and applicable sector guidance before assigning deadlines.
