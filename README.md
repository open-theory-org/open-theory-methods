# OpenTheory methods

Evidence producers (`methods/`) and worked examples (`examples/`) for
[OpenTheory](https://github.com/open-theory-org/open-theory). A producer writes a certificate and the
Lean kernel checks it against a statement in the core repository. Producers are untrusted: only the
kernel and the Lean statements are.

Split out of `open-theory-org/open-theory` (its `methods/` and `examples/` folders) on 2026-12-01,
with history. The kernel-checked instances of `examples/certified_accuracy` (Lean library
`CertifiedDigits`) stay in the core repository, because its blueprint cites them.

## Setup

Clone this repository next to the core and build the core once:

```bash
git clone https://github.com/open-theory-org/open-theory
git clone https://github.com/open-theory-org/open-theory-methods
(cd open-theory && lake build)
cd open-theory-methods      # run the commands in these READMEs from here
```

The scripts here find the core at `../open-theory`, or at `$OPENTHEORY_CORE`. The core finds this
repository at `../open-theory-methods`, or at `$OPENTHEORY_METHODS`: `ot certify`
(`../open-theory/interfaces/cli/ot`) loads its producers from here, and the core's conformance tests
run them at the commit pinned in its `.github/workflows/verify.yml`.

Paths such as `formal/…`, `specs/…`, `verifier/…` and `tests/…` in these READMEs are in the core
repository. Every producer has a manifest with its assurance level in the core's
[`catalog/methods/`](https://github.com/open-theory-org/open-theory/tree/main/catalog/methods), and
the core's CI rejects a file in `methods/` that has none.
