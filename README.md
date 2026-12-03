![Post-Quantum Checkup](assets/quantum-banner.png)

# The post-quantum migration checklist

**If someone records your encrypted traffic tonight, how many years does it need to stay secret?** You can upgrade a server tomorrow. You cannot recall a copy of yesterday’s traffic.

Cloudflare put a date on its own migration: **2027**. On December 2, 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle jointly backed an accelerated move to NIST’s post-quantum standards. [Cloudflare’s Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap/) · [Joint statement at Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) · [Joint statement at OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/)

> **About those RSA rumors.** The December 2 statement calls for migration. It offers no public demonstration of AI cracking RSA-2048. The reason to act today is the data you send today.

**Run this checklist before you declare your stack quantum-ready.** A browser can show a post-quantum connection while the next hop to your origin is still a question mark. Give the skill your project, server or domain. It follows the connection, records what each check proves, and identifies the next change you can actually make.

[Quick start](#quick-start) · [Example report](#example-report) · [Coverage](#coverage) · [Technical references](#technical-references)

## Quick start

Install the folder containing `SKILL.md` in your agent’s skills directory. From a local checkout, clients using the skills CLI can install it with:

```sh
npx skills add . --skill post-quantum-checkup
```

Open your project in Codex and ask:

> Use $post-quantum-checkup to check this project. Show where TLS terminates, what the configuration proves, and what still needs a runtime check.

A bare invocation starts a read-only review. To request changes, specify the scope:

> Fix the reverse-proxy configuration in this repository. Run the existing tests and give me a deployment check I can repeat.

## Example report

*Illustrative findings for a self-hosted application behind a CDN.*

| Scope | Status | Evidence | Next action |
| --- | --- | --- | --- |
| Browser → CDN | **Verified** | One observed TLS handshake selected X25519MLKEM768. | Check representative clients if fleet-wide coverage matters. |
| Origin listener | **Configured** | The repository enables TLS 1.3 in nginx. | Check the configuration loaded by the deployed listener. |
| CDN → origin | **Unknown** | The public handshake ends at the CDN. | Ask the origin operator for the group negotiated on this hop. |
| Certificate authentication | **Verified** | The inspected leaf certificate contains an RSA public key. | Check issuer and client support before scheduling a signing migration. |

Each finding names the evidence needed to close it. On a repeat review, supply the previous report to see which findings have changed.

## Coverage

| Environment | What the skill examines |
| --- | --- |
| Application repository | Dependencies, ingress, container images, outbound connections, token signing and deployment configuration |
| Local server | Actual listeners, running services, effective settings, SSH or VPN access and recovery options |
| Website or managed CDN | Public TLS negotiation, certificate authentication, provider settings and the separate origin connection |
| Storage and backups | Data encryption, key wrapping, KMS dependencies and restore compatibility |
| Signing infrastructure | Issuers, trust anchors, software updates, firmware, verifier compatibility and key lifetimes |

The agent uses the access available in the session. An offline review can identify a setting in source. A production claim needs a corresponding observation. Requested changes include a verification method and, for live changes, a rollback path.

## Technical references

- [Review workflow](SKILL.md) · Target selection, evidence levels, remediation and reporting.
- [Environment procedures](references/environments.md) · Practical checks for repositories, hosts, CDNs and offline reviews.
- [Control checklist](references/controls.md) · Key establishment, signatures, stored data and migration dependencies.
- [Standards and dated developments](references/standards.md) · NIST standards, US guidance, primary sources and the scope of each claim.
