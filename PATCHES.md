# Boundless patches

Based on upstream v0.7.1 (`252e251`, tag `v/0.7.1`).

The Windows `windows-sys` requirement is `0.61.2` instead of upstream's
`>=0.52.0, <0.62.0`. Boundless's `tls::client_trust` passes `windows-sys`
0.61 chain, policy and `FILETIME` types through the patched Windows helpers,
so the verifier must resolve to the same `windows-sys` as Boundless; the
wider range let Cargo pick 0.52.

The Windows SSL policy shares one status for both validity bounds. Classify
expiry only when its live chain and element indexes identify an expired
certificate at the time supplied to Crypt32. Boundless passes the native
result to the same helper for a client certificate. Upstream v0.7.0 and
v0.7.1 map `CERT_E_EXPIRED` directly to Rustls expiry. The patch keeps
upstream's trust inputs, name and purpose checks, and revocation. An
unavailable index or a future validity failure goes through upstream's
generic fallback, which carries the original native status. The upstream
validity report is [#270](https://github.com/rustls/rustls-platform-verifier/issues/270).

On macOS, use upstream's generic reason for Apple's temporal refusal.
The same Security.framework status covers both bounds. The upstream generic
fallback already carries the native description and signed status. Both
certificate roles now use that fallback through the same evaluation path.
The server verifier retains upstream's verification time, policies, typed
name, issuer and revocation results, and the EKU test marker. ClientTrust
uses the current verification time and retains its invalid-purpose result.
The previous patch's evaluated-chain and result-detail reads are retired.
[.NET's Apple chain code](https://github.com/dotnet/runtime/blob/4c3c15ce09e962942f29778d5b36f55beb3b9f98/src/native/libs/System.Security.Cryptography.Native.Apple/pal_x509chain.c#L145-L148)
likewise groups both validity bounds into `NotTimeValid`.

Boundless's `tls::client_trust` and the shared platform verifier used by
Connector, DTLS client-side trust and reqwest rely on these paths.
`tls::client_trust::native_trust_preserves_the_platform_validity_result`
drives expired and future leaves, selected intermediates and a presented
unused intermediate through both policies. The DTLS role regressions check
the code and native cause at the Media failure. The CoAP validity peer
checks the opening answer. Network TLS and native HTTPS exercise the
outbound verifier through separate integrations.

Use the published Android support package, as the crates.io verifier manifest
does (0.2.0 for v0.7.1). Pinning this Git tree leaves the published Android
dependency unchanged.
