# e420m-division-of-labour-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Specialists holding two primitives each versus generalists — the content exception.

| | |
|---|---|
| OMEGA seal | OMEGA-000000575 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:01:19Z |
| Merkle root | `9c715c95bf4b3c0e881dc3ffdba1695920b1a4b4d5219170e742a07375f11c03` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DIVISION_OF_LABOUR_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e420m-division-of-labour-2026-11-27/`.

## Contents

- `E420M_ANALYSIS.json`
- `E420M_DEVIATIONS.json`
- `E420M_EXTERNAL_REVIEW_STATUS.json`
- `E420M_FINAL_REPORT.md`
- `E420M_LIMITATIONS.md`
- `E420M_MANIFEST.json`
- `E420M_MEMORY_EXPORT.json`
- `E420M_NEXT_PLAN.md`
- `E420M_OMEGA_SEAL.json`
- `E420M_PREREGISTRATION.json`
- `E420M_PREREGISTRATION_FREEZE.json`
- `E420M_PUBKEY.pem`
- `E420M_PUBLIC_SUMMARY.md`
- `E420M_ROWS.json`
- `E420M_ROWS.jsonl`
- `E420M_RUN_REPORT.json`
- `E420M_SEALED.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e420m_offline.py`
