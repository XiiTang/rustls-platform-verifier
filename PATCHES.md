# Boundless patches

The Windows SSL policy shares one status for both validity bounds.
Classify expiry only when its live chain and element indexes identify an
expired certificate at the time supplied to Crypt32.

Apple also uses one temporal status for both bounds. Use the
per-certificate result details and corresponding evaluated chain when
available. A future or ambiguous finding retains the original native
status. The helpers are used by both trust roles after native policy
evaluation. Scope and acceptance stay with the native verifier.

Boundless `d9cef650b3b9` passed the evaluated-chain regression in both
trust roles on Windows x86-64 with verifier `3ac5f9aac79e`. The later
verifier revision `622cb93ace0c` changes only an Apple import relative to
that Windows candidate. Boundless `2e0db26fa81f` passed the same native
proof, both DTLS roles and Connector TLS on macOS arm64 with `622cb93ace0c`.

Upstream v0.7.0 and v0.7.1 map the Windows policy status
`CERT_E_EXPIRED` directly to Rustls expiry. Their Apple error mapping does
not extract temporal evidence from the evaluated chain. This patch keeps
the v0.7.0 baseline used by Boundless. It leaves the trust inputs, purpose,
name checks, revocation, and native fallback in place. The native status
remains available on generic rejection.

The upstream validity report is open as
[rustls-platform-verifier #270](https://github.com/rustls/rustls-platform-verifier/issues/270).

The consumers are Boundless's `tls::client_trust` and the shared platform
verifier used by Connector, DTLS client-side trust and reqwest. Native platform
regressions cover expired and future leaves, evaluated intermediates, and
a presented unused intermediate.

Use the published Android support package, as the crates.io verifier manifest
does. Pinning this Git tree leaves the existing Android dependency unchanged.
