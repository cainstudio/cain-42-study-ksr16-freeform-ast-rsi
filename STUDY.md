# ksr16-freeform-ast-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001623 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T02:45:07Z |
| Merkle root | `e993fd4774557726771a709d1d78a9287a1b8f6b8f113f92151ac12576f24459` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr16-freeform-ast-rsi-2026-12-02/`.

## Contents

- `CAIN42_BOUNDED_RSI_PREPRINT.md`
- `CAIN42_BOUNDED_RSI_PREPRINT.tex`
- `KSR16_ADVERSARIAL_REPORT.json`
- `KSR16_AST_GP_RESULTS.json`
- `KSR16_COST_LEDGER.json`
- `KSR16_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR16_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR16_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR16_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr16.py`
- `KSR16_FAILURE_REGISTER.json`
- `KSR16_FORMAL_ORACLES_RESULTS.json`
- `KSR16_FREEZE.json`
- `KSR16_HYPOTHESIS_REGISTER.json`
- `KSR16_PREREGISTRATION.json`
- `KSR16_REPORT.json`
- `KSR16_REPORT.md`
- `KSR16_REPO_EVOLVE_RESULTS.json`
- `KSR16_TAMPER_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr16_offline.py`
