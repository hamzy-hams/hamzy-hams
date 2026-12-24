### Hamas A. Rahman

PRNG hobbyist here. I spend most of my time taking algorithms apart to see how they actually behave, testing mathematical hunches, and exploring number-theory rabbit holes like the Collatz conjecture. I usually prototype ideas and experiments in Python, then bring them down to C, C++, or Rust when performance or hardware constraints matter.

**Current research**
- **[RA-PRNG (`ra_core`)](https://github.com/hamzy-hams/ra_prng)**: A family of deterministic 2D-addressable `(key, addr)` pseudorandom number generators built from first-principles permutation and state-mixing experiments, with C11/SIMD implementations and Python bindings. ([Technical write-up](https://hamzy-hams.github.io/notes/ra-core-v2.html))

**Selected upstream patches (merged)**
- **[Wasmtime / Cranelift (`riscv64` backend)](https://github.com/bytecodealliance/wasmtime/pulls?q=is%3Apr+author%3Ahamzy-hams+is%3Amerged)**: Fixed `VLEN >= 256` lane-tail leakage in RVV `swizzle`/`shuffle` ([`#15685`](https://github.com/bytecodealliance/wasmtime/pull/15685)), added `vxrm` CSR rounding-mode tracking for RVV fixed-point ops ([`#15699`](https://github.com/bytecodealliance/wasmtime/pull/15699)), and implemented full `i8..i128` checked integer add/sub/mul overflow lowering in ISLE ([`#15703`](https://github.com/bytecodealliance/wasmtime/pull/15703), [`#15715`](https://github.com/bytecodealliance/wasmtime/pull/15715)).
- **[Chromium (`chromium/src` Blink)](https://crrev.com/c/8841245)**: Code-generated plumbing, 3-state managed preference forwarding, and presubmit validation connecting Enterprise Policies to `runtime_enabled_features.json5` (`refs/heads/main@{#1757276}`; [Technical write-up](https://hamzy-hams.github.io/notes/chromium-ref-enterprise-policy.html)).
- **[libssh (`sntrup761x25519` post-quantum KEX)](https://gitlab.com/libssh/libssh-mirror/-/merge_requests/947)**: Sticky PRNG failure propagation across multi-draw `sntrup761` keygen/encapsulation, secret zeroization on RNG fault, and cmocka fault-injection tests ([`04de7b83`](https://github.com/libssh/libssh-mirror/commit/04de7b83e7d2953d8478bbc4afe8640e5056b543), [`c22f6401`](https://github.com/libssh/libssh-mirror/commit/c22f6401d870a2b2dda5bcc0f5a9b61ff89b404b)).

**Links**
[Website & Technical Notes](https://hamzy-hams.github.io) · [Email](mailto:nexthamas95@gmail.com) · [GitHub Sponsors](https://github.com/sponsors/hamzy-hams)
