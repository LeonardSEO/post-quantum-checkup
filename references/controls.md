# Control checklist

Select applicable rows. Record the asset, owner, cryptographic purpose, observed algorithm, evidence, dependency and next test. Treat secrets as out of scope for collection.

| Control | What to establish | Evidence or action |
|---|---|---|
| Data lifetime | Which traffic would remain sensitive if captured and decrypted years later? | Identify retention and confidentiality requirements with the data owner. Prioritize externally exposed flows carrying lasting secrets. |
| TLS key establishment | Which groups can client and server negotiate? What did an ordinary client select? | Inspect supported and negotiated groups independently for each hop. TLS 1.3 alone is insufficient evidence of PQC. |
| TLS authentication | Which algorithm is in the leaf public key, handshake signature and issuer signature? | Record each separately. Inventory CA, client and trust-store dependencies before replacing certificates. |
| SSH and VPN | Which implementation and protocol negotiate session keys and which authenticate peers? | Inspect effective settings and a fresh authorized connection. Preserve compatibility and management access. |
| Service-to-service traffic | Which proxy, mesh, API client or database driver owns the connection? | Check both deployed endpoints and client policy. Document managed-service dependencies. |
| Signing and verification | Who signs releases, firmware, tokens or documents, and how long must verification work? | Trace signer, trust anchor, verifier fleet, format support and upgrade order. Test old and new artifacts during migration. |
| Stored data | How are data-encryption keys protected? | Trace a representative object or backup through encryption, wrapping, KMS/HSM policy and recovery. Record algorithms and key references only. Verify restore compatibility before migration. |
| Symmetric crypto and hashes | Are AES and SHA used appropriately for the specific purpose? | Keep these distinct from vulnerable public-key mechanisms. A hash name alone says little about password storage or signature security. |
| Crypto agility | Can dependencies, algorithm identifiers, keys and serialized formats evolve? | Check versioning, key identification, verifier compatibility, rollback and old-record readability. Avoid insecure fallback outside policy. |
| Unsupported components | Is an update available and maintained? | Identify vendor, supported release, roadmap, owner and next review. Flag hard-to-update devices and long-lived trust anchors. |
| Identity hygiene | Did the user also ask for personal or general security? | Include updates and passkeys/MFA as appropriate. Account protection is a separate outcome from PQC migration. |

For a managed dependency, distinguish “provider documents support” from “enabled on this tenant” and “observed in use”. For an application accepting signed tokens, moving the HTTPS connection to a hybrid group does not change the token issuer's signing algorithm.
