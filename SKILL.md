---
name: post-quantum-checkup
description: Assess post-quantum cryptography readiness and implement requested defensive migrations in a codebase, self-hosted service, local server, website, CDN or managed platform. Use for RSA/ECC retirement, hybrid TLS, ML-KEM, ML-DSA, cryptographic inventories, harvest-now-decrypt-later exposure and practical PQC migration checklists.
---

# Post-Quantum Checkup

Start from the user's actual system and return a checklist they can act on. Write findings in the user's language. Use these English instructions in any supported environment.

## Resolve the task

1. Identify the target from the request, current project and conversation. Treat remembered domains, providers and hostnames as clues. Verify the relationship before using account access. A tool sandbox is not necessarily the user's server.
2. With a bare invocation in a project, inspect the project. Without an identifiable target, ask one short question about the website, host or project to review. For general advice, provide a conditional checklist immediately.
3. Treat “check”, “audit” and bare invocation as read-only. For “fix”, make in-scope, reversible changes and test them. Distinguish project edits from deployment. For an explicit live change, verify the resource and assess compatibility, recovery access and rollback before applying it. Resolve material ambiguity before modifying a live system.
4. Identify available evidence: repository, runtime, public endpoint, authorized server or provider access. Work with the surfaces available. If access is missing, complete independent checks and specify the smallest missing observation. Avoid disclosing credentials, private keys, session tickets and customer data.
5. Read [environment procedures](references/environments.md) for the applicable paths and [the control checklist](references/controls.md) for relevant checks. Consult [standards and developments](references/standards.md) for algorithm choices, news or deadlines. Verify changing product behavior against current official documentation.

## Connect evidence to action

Draw the actual connection path in words. Identify who operates each TLS termination point, signing service and key store. Review each relevant hop and cryptographic function independently. Distinguish client capability, configured support, observed negotiation and enforced policy. Use ordinary protocol handshakes and authorized configuration inspection. Keep tests scoped to the named systems.

Assign a status to each control: **Verified**, **Configured**, **Action needed**, **Unknown**, or **Not applicable**. Verified requires direct evidence for that precise claim. Configured requires a setting or artifact but deployment or behavior is unconfirmed. Action needed requires an observed gap against an applicable requirement or stated goal. Unknown means evidence is unavailable or inconclusive. Explain a material exclusion. A failed handshake alone does not identify which peer or intermediary caused the failure.

Prioritize long-lived confidential traffic first when interception today would expose useful data later. Rank signature migrations by trust impact, deployment lead time and verifier lifetime. Distinguish a confirmed weakness, a future migration dependency and an informational observation. Identify the person or provider controlling the next step.

## Remediate and verify

Use supported implementations and interoperable protocol profiles. Prefer the narrowest effective change at the component that controls the behavior. Preserve existing compatibility unless the user specifically requests enforcement. Record the previous setting, intended outcome, validation method and rollback. For SSH or VPN changes preserve a working management session and independent recovery route. Test new access before closing the original session.

Run the project's existing tests and relevant configuration checks. For an authorized deployment repeat the runtime observation, including a representative older client if compatibility matters. If only a local change was requested, report deployment verification as pending. On a regression, restore the previous setting within authorized scope and verify recovery. Never improvise a cryptographic construction.

## Deliver the result

Lead with the most consequential verified observation. For each applicable control give the component or hop, status, concise evidence, priority and next action. Use file and line, setting name, runtime version or timestamped handshake observation as appropriate. Separate completed changes from provider dependencies. Include rollback information for live changes. Avoid a percentage score when coverage is incomplete.

On repeat runs match by target, hop and control. Recheck observations and report resolved, persistent, new and unverified findings. If the previous result is unavailable, state that this is a fresh baseline.
