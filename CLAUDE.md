# CLAUDE.md

EdgeTX setup for a RadioMaster TX16S MK3 (board `tx16smk3`). See [README.md](README.md) for the contents, the Default model's arming logic and BattLED.

## Conventions

- Switch positions: say **forward** (Sx0, away from the pilot) / **backward** (Sx2, toward the pilot), never up/down.
- Edit only the model the user names. By default that is `model2.yml` (Default). Never change Ares or other models unless asked.
- Python is not installed. Use PowerShell (`Expand-Archive`, `Select-String`) or Git Bash (`sha256sum`, `sed`, `od`) to handle `.etx` and `.yml` files.
- Extract `.etx` files (zip: `RADIO/radio.yml`, `MODELS/modelN.yml`, `MODELS/labels.yml`, `MODELS/*.txt`) into the scratchpad, never into the project folder.
- Written `.yml` files: UTF-8 without BOM, LF line endings.

## The radio (SD card on D:)

- Connect by USB and choose **USB Storage (SD)**. D: is the radio when `D:\edgetx.sdcard.version`, `D:\MODELS` and `D:\RADIO` exist.
- Firmware: EdgeTX **2.12.4**.
- Owner registration ID: see `ownerRegistrationID` in `D:\RADIO\radio.yml`. It is blanked in the repo because the repo is public; never write it into tracked files, and never write a blank ID to the radio.
- Sounds: `D:\SOUNDS\en\*.wav`. Local copy in `sd/` (git-ignored).
- **Always back up before changing D:**: copy `D:\MODELS\` and `D:\RADIO\radio.yml` to
  `C:\Users\Rob\Proton Drive\r.westland\My files\Modelbouw\Edge-TX\TX16S-MK3 Backups\<yyyyMMdd-HHmm>\` and check the file count and size.
- Eject D: when done (see `.claude/skills/deploy/SKILL.md`, step 8).
- `/deploy` merges `TX16S-MK3.etx` onto the radio (backup, 3-way merge against git tag `deployed`, Lua scripts, eject).

### Models on the radio (2026-12-20)

| File | Name | Receiver no. (`mod0id`) | Source |
|---|---|---|---|
| `model1.yml` | Ares | 4 | `TX16S-MK3.etx` |
| `model2.yml` | Default | 4 | `TX16S-MK3.etx` |
| `model3.yml` | AR Wing Pro | 3 | `v13.etx` (copied 2026-12-20) |

`model3.yml` (AR Wing Pro) is **not** in `TX16S-MK3.etx`. `/deploy` will not delete it (it never deletes files from D:), but the repo does not track it yet.

## Older configs

- `v13.etx` (project root, not committed: it contains the real registration IDs): older EdgeTX 2.12.1 config for the same board, with 8 models:
  model1 ZOHD dart XL, model2 Teufelchen!, model3 AR Wing Pro, model4 Blitz, model5 Windwurf 3.2, model6 Hai 4, model7 Inside F5J, model8 Big Lift.
- `v22.etx` is not in the project; the only copy is in `C:\Users\Rob\Proton Drive\r.westland\My files\Modelbouw\Edge-TX\RadioMaster TX16 MK3.backup\`.

## Copying a model from an older `.etx` to the radio

This is how AR Wing Pro was copied on 2026-12-20 (backup `TX16S-MK3 Backups\20261220-1036\`):

1. Extract the `.etx` into the scratchpad and find the model by its `header: name:`.
2. Check D: is the radio, then back it up (see above).
3. Check compatibility:
   - same `board`; an older `semver` (2.12.1 → 2.12.4) is fine, the radio upgrades it on load;
   - every `PLAY_TRACK` sound exists in `D:\SOUNDS\en\`;
   - `bitmap` and any Lua scripts it uses exist on D:;
   - `modelRegistrationID` matches the radio's owner ID;
   - its receiver number (`header: modelId: 0: val`) does not clash with another model's.
4. Copy the file byte-for-byte to the first free `D:\MODELS\modelN.yml` (don't renumber or overwrite existing models), and verify the hash.
5. Append an entry to `D:\MODELS\labels.yml` (no blank lines), e.g.:
   ```yaml
     model3.yml:
       hash: "0000000000000000"
       name: "AR Wing Pro"
       mod0id: 3
       mod0type: 5
       labels: ""
       bitmap: ""
       lastopen: 0
   ```
   The radio recomputes the hash itself. The 1-byte `MODELS/*.txt` marker files are not needed.
6. Eject D:.

### AR Wing Pro (model3) notes

Different setup from the Default model: arming on **L9** (ELRS arming mode Switch, trigger L9), internal CRSF 16 channels, receiver number **3** (bind with Model Match), flight modes set via override on CH6 (L30–L36, with voice callouts), special functions on SB, SD, SG, SH, low-battery warning on L24. Bench-test with the prop removed before flying.
