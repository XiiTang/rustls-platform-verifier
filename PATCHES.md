# Boundless patches

The Windows SSL policy shares one status for both validity bounds.
Classify expiry only when its live chain and element indexes identify an
expired certificate at the time supplied to Crypt32.

Apple also uses one temporal status for both bounds. Use the
per-certificate result details and corresponding evaluated chain when
available. A future or ambiguous finding retains the original native
status. The helpers are used by both trust roles after native policy
evaluation. Scope and acceptance stay with the native verifier.

Native macOS and Windows regression runs are pending integration.

Upstream v0.7.0 and v0.7.1 map the Windows policy status
`CERT_E_EXPIRED` directly to Rustls expiry. Their Apple error mapping does
not extract temporal evidence from the evaluated chain. This patch keeps
the v0.7.0 baseline used by Boundless. It leaves the trust inputs, purpose,
name checks, revocation, and native fallback in place. The native status
remains available on generic rejection.

The consumers are Boundless's `tls::client_trust` and the shared platform
verifier used by Connector, DTLS client-side trust and reqwest. Native platform
regressions cover expired and future leaves, evaluated intermediates, and
a presented unused intermediate.

Use the published Android support package, as the crates.io verifier manifest
does. Pinning this Git tree leaves the existing Android dependency unchanged.
