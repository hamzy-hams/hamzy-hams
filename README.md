### hamzy-hams

Independent systems developer and researcher (a.k.a. **Hamas A. Rahman**), working in C/C++, Rust, and TypeScript. Focused on low-level performance, browser internals, cryptography/SSH libraries, and protocol tooling.

**Selected work**
- **[ra_prng (`ra_core v2`)](https://github.com/hamzy-hams/ra_prng)**: 2D addressable array-permutation PRNG in C11 with AVX2 SIMD kernels and Python bindings, designed around prefix-deferred state evolution and benchmarked against Philox, PCG, and xoshiro across statistical batteries and Monte Carlo workloads. ([Technical write-up](https://hamzy-hams.github.io/notes/ra-core-v2.html))
- **Upstream OSS**:
  - **Chromium (`chromium/src`)**: Blink Enterprise Policy code generation and 3-state managed preference forwarding from `runtime_enabled_features.json5` ([`crrev.com/c/8841245`](https://crrev.com/c/8841245), `refs/heads/main@{#1757276}`; [Technical write-up](https://hamzy-hams.github.io/notes/chromium-ref-enterprise-policy.html)).
  - **libssh**: Sticky PRNG failure propagation, secret zeroization, and fault-injection unit tests for `sntrup761x25519` post-quantum hybrid key exchange ([MR !947](https://gitlab.com/libssh/libssh-mirror/-/merge_requests/947); commits [`04de7b83`](https://github.com/libssh/libssh-mirror/commit/04de7b83e7d2953d8478bbc4afe8640e5056b543), [`c22f6401`](https://github.com/libssh/libssh-mirror/commit/c22f6401d870a2b2dda5bcc0f5a9b61ff89b404b)).

**Links**
[Website & Technical Notes](https://hamzy-hams.github.io) · [Email](mailto:nexthamas95@gmail.com) · [GitHub Sponsors](https://github.com/sponsors/hamzy-hams)
