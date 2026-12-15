# configs/bionicle-lomn — BIONICLE: The Legend of Mata Nui (PC/Windows, 2001) on the ROG Ally X

Per-file destinations for the LOMN-Beta keeper install at `C:\Users\steva\Games\LOMN-Beta\`.

| File | Destination on the Ally X | Notes |
| --- | --- | --- |
| `Bionicle.ini` | `C:\Users\steva\Games\LOMN-Beta\Bionicle.ini` | Shipped default of the LOMN-Beta v1.5 build, SHA-256 `1e261cfc0b46335427e71ba7115853c1a70b4c81994eddc889042a412869036c`. `[GraphicsOptions]` ResolutionW/H 640x480, Windowed=1, 32-bit, fog/particles/shadows; `[Misc]` language 0 (English), volumes; `[Cheat]` section present in the release. The game can rewrite this file on exit. On the Ally X set `Windowed=0` for borderless fullscreen (verified 1920x1080, no caption). |
| `dgVoodoo.conf` | `C:\Users\steva\Games\LOMN-Beta\dgVoodoo.conf` | Working window configuration on the Ally X: `AppControlledScreenMode=true` + `CenterAppWindow=true` make the game window match the dgVoodoo backbuffer (1152x864 → 1178x924 window) centered in the work area; `FullScreenMode=false`, DirectX `Resolution=h:1152, v:864`. |

Related folders:

- `steam-input/` - Steam Input configuration for the Ally X controller (`configset_bionicle_lomn_allyx.vdf`) plus its README with the mapping, apply steps and the community-sharing workflow.

Related artifacts:

- Vanilla preservation install (untouched): `C:\Program Files (x86)\LEGO Media\LEGO Bionicle` (520 files, 874,080,541 bytes).
- Save data: `C:\Users\steva\AppData\Roaming\LOMN-Beta\data` (redirected by the v1.5 patch).
- Upstream fix layers (never bundled): [LOMN-Beta releases](https://github.com/TheLegendOfMataNui/LOMN-Beta/releases/) · [LOMN-REBUILT releases](https://github.com/TheLegendOfMataNui/LOMN-REBUILT/releases/) · [Launcher](https://github.com/TheLegendOfMataNui/Launcher/releases/) · [BioMedia Project page](https://www.maskofdestiny.com/biomediaproject/games/legend-of-mata-nui).
