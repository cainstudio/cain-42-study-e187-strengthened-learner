# e187-strengthened-learner-2026-11-24

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000144 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-24T17:27:56Z |
| Merkle root | `772ab7df5903bf3c5e5459fc1bec795343e63a4aea91bf10657f19013c0054f0` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e187-strengthened-learner-2026-11-24/`.

## Contents

- `ANALYSIS.json`
- `E187_REPORT.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `SALTS.json`
- `SIGNATURE.json`
- `raw_main.jsonl`
- `raw_rep.jsonl`
- `verify_e187_offline.py`
