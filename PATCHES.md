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
