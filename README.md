# BIONICLE: The Legend of Mata Nui PC Preservation (2001)

Working preservation and playability restoration for **BIONICLE: The Legend of Mata Nui** (2001, Windows, Saffire / LEGO Interactive), a cancelled game preserved through leaked prototype builds, tested on the ROG Ally X.

- Portfolio guide: https://www.anthonylzq.dev/preservation/bionicle-lomn/
- Archive.org item: https://archive.org/details/bionicle-lomn-pc-preservation-pack

## Contents

- `preservation-guides/bionicle-lomn.md` - the working configuration: verified builds with SHA-256, install, the community-patched keeper, window and fullscreen fixes, Steam Input and the full problem/fix table.
- `preservation-guides/steam-layouts/` - the final Steam Input layout (.vdf) for the ROG Ally X.
- `configs/bionicle-lomn/` - shipped ini, dgVoodoo window config and per-file destinations in its own README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Verified sources

- Final Build (2001-10-23): `LEGO_Bionicle_PC_10_23_01.zip`, SHA-256 `ae4d2bc07327d8bdbacfd8486bc1e513d63ff3bc80f7555f7700db5fe86da897`.
- Alpha 0.006: `LEGO_Bionicle_PC_A0_006.zip`, SHA-256 `6da4e88f5f77e2c3a1ed4e6f669f135f2d994bce7f7b7074c1eb0542504cdd85`.

## Executables

Executables are never distributed: the playable build comes from the community project (LOMN-Beta / LOMN-REBUILT) and can be regenerated with `make` from its source repo, as the guide explains.
