---
layout: crate
crate: "ml_kem"
authors: ["Baris Erdem"]
maintainers: ["Baris Erdem <brserdem@proton.me>"]
licenses: ["GPL-3.0-only"]
websites: ["https://github.com/b-erdem/ml_kem_ada"]
tags: ["ml-kem",
"post-quantum",
"cryptography",
"spark",
"embedded",
"security",
"verified"]
version: "1.1.0"
short_description: "SPARK-proved ML-KEM (FIPS 203) lattice-based key encapsulation"
dependencies: [{crate: "gnat", version: ">=14.2.1"},
{crate: "sha3", version: "~1.0.1"}]
configuration_variables: [{name: 'parameter_set', type: 'Enum (ML_KEM_512, ML_KEM_768, ML_KEM_1024)', default: "ML_KEM_768"}]
configuration_values: []

---
SPARK-proved ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism)
with contracts for arithmetic, buffer bounds and serialization. See SECURITY.md
for the scope of the proof and target-specific assurance.

All three FIPS 203 parameter sets -- ML-KEM-512, ML-KEM-768, ML-KEM-1024
-- are supported and selected at build time via the `parameter_set`
crate configuration variable; default is ML-KEM-768 (NIST Category III).

Proof techniques are documented in PROOF_NOTES.md and reusable for similar
lattice / ARX cryptography.

Built on sha3_ada for SHA-3/SHAKE. Embedded deployments require an
application-specific stack budget, entropy source and side-channel review.
See SECURITY.md for evidence and limitations.


