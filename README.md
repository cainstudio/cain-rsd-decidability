# RSD-1 — RSI decidability docket

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `rsd-rsi-decidability-2026-11-30`.

- OMEGA seal: **OMEGA-000000995** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_rsd_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
