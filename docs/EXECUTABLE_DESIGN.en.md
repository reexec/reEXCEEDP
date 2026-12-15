# Original Executable Design Notes (Pump It Up Exceed Portable, `ULKS-46042` v1.02)

This document accumulates confirmed structural facts about the original executable. Detailed evidence lives in the topic documents under `docs/analysis/`.

---

## 1. Executable Identity (**confirmed**, measured with `psp_disc.py inspect` when the project was created)

* Target executable: `PSP_GAME/SYSDIR/BOOT.BIN` (1,168,248 bytes, SHA-1 `f151b28cd1c09219134e9200b73926b2349a70e1`)
* Format: plain ELF, PRX (relocatable, e_type 0xFFA0)
* `e_entry`: `0x00000128`
* Lift base (`lift.json` `base`): `0x08804000`

## 2. Code Footprint and Static Recompilation (**unresolved**)

* Filled in by bootstrap phase B from `regenerate.py` and `tools/lift_audit.py` (functions, interior entries, `.text` coverage, jump tables, VFPU and invalid words).

## 3. Firmware Interfaces and Assets (**unresolved**)

* Filled in by bootstrap phase C from `tools/import_coverage.py` (libraries and NIDs, implemented/missing in repsp) and the first boot measurement.
* The asset layout (`USRDIR`) is summarized from `docs/analysis/disc-image.md`.
