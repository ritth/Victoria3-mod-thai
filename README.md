# Victoria 3 Thai Translate (1.15 fix)

Thai language mod for Victoria 3, updated to game version **1.15.\***.

Based on the Steam Workshop mod "แปลไทยเกม Victoria 3 [Thai Translate] by แปลไว้เล่นเอง"
(Workshop ID 3516385894, v1.13.8.1). All translation work belongs to its original author.
This repository only changes `.metadata/metadata.json` (name, version, `supported_game_version`).

## Install
1. Copy this folder to `Documents\Paradox Interactive\Victoria 3\mod\thai_fix`.
2. In Paradox Launcher: Playsets -> Add mods -> enable "Thai Translate 1.15 (fix)" and make that playset **active**.
3. Disable the original Workshop version in the same playset.
4. Set the game language to **English** (the mod overrides `l_english`; there is no separate Thai option).
5. Press Play in the launcher.

## Known issues
- `NotoSansThai-BoldItalic.ttf` is not included, so bold-italic text falls back to another font.
- Translation text is not updated for strings added after 1.13.8.
