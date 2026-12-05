# Verification

Three Lean modules preserve explicit finite mathematical propositions: weight-one and weight-twelve counts in binary vectors of length twelve; modular resolvent and cipher-station closure; arithmetic identities and a zero-divisor witness in ZMod 144. The historical Master Verification Report records a 997/997 build for UGCRingBridge and permitted axioms propext and Quot.sound for that module; no fresh independent build or axiom audit performed here. F2_12_closure separately uses native_decide. The broader external-corpus ring-grammar interpretation is a research hypothesis, not proved by these finite arithmetic identities.

From a disposable checkout at the pinned revision with Lean 4.14.0 and locked Mathlib dependencies: `lake build`; `lake env lean AlienMath/F2_12_closure.lean`; `lake env lean AlienMath/Z144Resolution.lean`; `lake env lean AlienMath/UGCRingBridge.lean`. Paths and toolchain inspected; commands not run in this task.

Historical README lists missing scan and decode files. The tracked tree does not contain scripts/batch_scan.py, scripts/requirements.txt, UGC_SCAN_RESULT.md, ugc_modular_comparison.csv or the referenced full decode files. These are unresolved provenance gaps, not recovered artifacts. No historical text removed.

[AlienMath/F2_12_closure.lean](AlienMath/F2_12_closure.lean) · [AlienMath/Z144Resolution.lean](AlienMath/Z144Resolution.lean) · [AlienMath/UGCRingBridge.lean](AlienMath/UGCRingBridge.lean) · [AlienMath.lean](AlienMath.lean) · [lakefile.toml](lakefile.toml) · [lake-manifest.json](lake-manifest.json) · [lean-toolchain](lean-toolchain) · [MASTER_VERIFICATION_REPORT.md](MASTER_VERIFICATION_REPORT.md) · [HARDENING_ARTIFACT.md](HARDENING_ARTIFACT.md) · [PRIMARY_SOURCE_CITATIONS.md](PRIMARY_SOURCE_CITATIONS.md) · [CROSS_TRADITIONAL_RESEARCH.md](CROSS_TRADITIONAL_RESEARCH.md) · [ADVERSARIAL_AUDIT_PROTOCOL.md](ADVERSARIAL_AUDIT_PROTOCOL.md)

Source snapshot: `4b43b1f88617fd06f4d85c4577e4bc6978d94993`. Repository-reported historical results, not a fresh build. Original README and all evidence remain preserved.
