# Environment procedures

## Repository or self-hosted application

Start with manifests, lockfiles, container images, ingress definitions, reverse-proxy configuration, infrastructure code and deployment workflows. Trace public entry point to service. Locate crypto-library calls and follow each match to its caller. An RSA test fixture, a documentation example and a production token signer have different implications. Record the declared version and whether the deployed version is independently known. Check if a library is statically linked or supplied by the runtime. An OS package upgrade may leave a container or application binary unaffected.

Identify outgoing API calls and database connections as separate client paths. For provider-managed endpoints, capture which side the project controls. Avoid adding application-level cryptography to compensate for an ingress setting. After edits run the native config validator, relevant tests and a local integration handshake where feasible.

## Local server

Confirm host identity and service scope. Use read-only package, process, service and container metadata to identify the actual listener. Inspect effective settings, including includes and overrides. Avoid dumping service environments. Check the proxy-to-upstream transport and distinguish a Unix socket, plaintext TCP, locally terminated TLS and a managed tunnel. Record a plaintext hop as an architectural observation with its trust boundary. Run service-specific config validation before an authorized reload. Verify service health and a fresh connection after the reload.

## Website, CDN and managed hosting

Start with the exact hostname, port and SNI. Determine whether DNS, proxying, TLS termination and origin hosting are managed by different parties. A DNS provider alone does not establish who terminates TLS. Use a matching provider account and zone only when relevant. Inspect effective settings for each leg, including per-host overrides. For Cloudflare distinguish visitor-to-edge, edge-to-origin and tunnel transport where applicable. Verify current provider documentation for supported modes and plan constraints. Never expose a private origin or alter public DNS merely to collect evidence.

With a compatible OpenSSL client, an example targeted probe is:

    openssl s_client -connect example.org:443 -servername example.org -tls1_3 -groups X25519MLKEM768 -verify_hostname example.org -verify_return_error -brief </dev/null

Replace the hostname in all three places. First confirm local TLS group support. Read the actual negotiated group, verification result and errors. If brief output omits the group, use a client that exposes it and record only the relevant fields. A successful forced-group test establishes support for this client-path combination. Repeat with default groups to observe normal selection. Do not infer universal adoption, client coverage, origin transport or a post-quantum certificate from the result. A private CA may require its own trust bundle.

## Provider-only or offline

Read provider attestations and documented defaults with their dates. For an unobservable hop report the precise question, such as which group is negotiated from the CDN to this origin and whether fallback can occur. If offline, review available artifacts, label stale references and give the shortest runtime check needed to close the gap.
