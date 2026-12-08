# Controlled compiler comparison

DMD 2.111.0/2.112.1/2.113.0 and LDC 1.41.0/1.42.0/1.43.0 run with DUB
1.40.0 on Linux x86-64. The published frontend floor remains 2.111.0; this is
not a new release or support promise. Normal develop checks stay separate.

At source base 9053dc0ece7e428eb2c85414f18e2beff60136fc, all six compilers
pass eight stages: actual unit discovery, enabled release-unit compilation
and execution, both existing compile-negative gates, debug/release external
consumers and ordinary release build. Forty-eight stage outcomes pass;
source/dependency/toolchain identities and command/exit logs are retained in
`evidence/compiler-matrix/2026-12-08/`. No production source changes.

The legacy negative harnesses require executables named dmd/ldc2. The runner
creates private per-cell aliases to the exact selected compiler; system tools,
activation scripts and global DUB registrations remain unchanged. Version,
frontend/backend and DUB checks precede stages. Failed stages stay failures;
normal discovery is not replaced by a debug/release build without -unittest.
The broader comparison also runs on PRs while establishing this baseline,
plus manual/weekly checks. Existing fast checks remain in ci.yml. This is
not a rerun of research cost/reference corpora or a performance qualification.
