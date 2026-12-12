# BIT library

Offline library files for BIT (빛), the Blackout Intelligence
Terminal: a free offline survival app for Canada. BIT downloads these files itself when you press Download.
You can also open them with any ZIM reader, such as [Kiwix](https://kiwix.org).

## Survival field manuals

`bit-survival-manuals_2026-12.zim` (1.06 GB), in the
[survival-manuals-2026-12 release](../../releases/tag/survival-manuals-2026-12).

- 488 US military manuals on survival, first aid and medicine, water, sanitation, cold weather, mountains,
  navigation, shelter, signals, and chemical, biological, radiological and nuclear (CBRN) protection.
- The newest edition of each manual, with full-text search.
- Images re-encoded as AVIF to make the file smaller.
- SHA-256: `81ae76ce8c49fe2c221ba0b31ae39aedf9a0180b0b945b1d112c0b926b7e484f`

### Credit

This file is a subset of the **[T.REX ARMS Field Manual Vault](https://www.trex-arms.com/field-manual-vault)**.
T.REX ARMS chose, reflowed and cross-linked the manuals. Thank you for making the vault free.
The manuals are works of the U.S. Department of Defense and are in the public domain.

If you are T.REX ARMS and want changes or want this file taken down, please open an issue.

### How it was made

The scripts that choose the manuals and re-encode the images are in BIT's `tools/vault` folder.
They read the vault ZIM (`field-manual-vault_eng_2026-11.zim`) and write this file.

These manuals are for reference. They are not medical advice.
