# OpenTheory methods

Evidence producers (`methods/`) and worked examples (`examples/`) for
[OpenTheory](https://github.com/open-theory-org/open-theory). A producer writes a certificate and the
Lean kernel checks it against a statement in the core repository. Producers are untrusted: only the
kernel and the Lean statements are.

Split out of `open-theory-org/open-theory` (its `methods/` and `examples/` folders) on 2026-12-01,
with history. The kernel-checked instances of `examples/certified_accuracy` (Lean library
`CertifiedDigits`) stay in the core repository, because its blueprint cites them.

The scripts still expect the core repository's layout around them: they read `lean-toolchain` and
`verifier/core/merkle.py` and run `lake env lean` from their parent directory. Pointing them at a
separate core checkout is the next step.
