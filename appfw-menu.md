# appFw and menu

`appFw.so` tables, PRM and BKID globals, HAITA rules, menu hooks, NTSC/PAL handling, and LUT storage paths on Sony A7 IV firmware `6.02`. All addresses are `appFw.so` ELF VAs.

## Binary structure and static tables

- `[6.02][static]` `appFw.so` contains `338,748` functions, `4,234` Itanium C++ typeinfo records, `3,931` vtables, and `33,941` vtable slots.
- `[6.02][static]` The menu state reader dispatch table starts at `0x510D408` with `4,230` `.text` pointers, dispatched by `0x1C9F054` up to index `0x1086`.
- `[6.02][static]` The parameter reset and callback pointer-to-member table spans `0x58866B8` to `0x58C7648` with `16,633` `{ptr, adj=0}` entries.
- `[6.02][static]` The static menu and `CameraSetting` data tree spans `0x51600D0` to `0x54AD1E8`.
- `[6.02][static]` The PRM dirty and dependency flag table starts at `0x55676C0` with `15,233` dirty bytes and `34,324` dependency flags in `.bss`.
- `[6.02][static]` The `UE_PRM` name table starts at `0x575DFE0` with `3,341` entries covering `0x0` to `0xD0C`.

## Key PRMs and live globals

| Name | Getter or table | Global VA | Values | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| `PRM 0x5AA` `setting_super_35mm` | `0x28F5290`, enum `0x5784830` | `0x7FEC918` | `0` ON, `1` AUTO, `2` OFF | `[6.02][static]` |
| `PRM 0x5AA` inhibit metadata | `0x28F52A4` | `0x7FEC920` | `+0x14` leaf, `+0x15` ON, `+0x16` AUTO, `+0x17` OFF | `[6.02][static]` |
| `PRM 0xE4` `imager_frame_size` | `0x28EB458`, enum `0x5773548` | `0x7FD7D80` | `0` FULL, `1` APSC | `[6.02][static]` |
| `PRM 0x31E` `lens_size` | `0x27E7CDC`, enum `0x5768350` | `0x7FE5838` | `0` APSC, `1` FULL | `[6.02][static]` |
| `PRM 0x52C` file format | `0x28F3EE0` | `0x7FEAED0` | `6` HS 4K, `7` S 4K, `8` S HD, `9` S-I 4K | `[6.02][static]` |
| `PRM 0x52F` HS 4K rate | `0x28F3F58` | `0x7FEAF48` | `0` 60p, `1` 50p, `2` 30p, `3` 25p, `4` 24p | `[6.02][static]` |
| `PRM 0x530` S 4K rate | `0x28F3F80` | `0x7FEAF70` | `0` 60p, `1` 50p, `2` 30p, `3` 25p, `4` 24p | `[6.02][static]` |
| `PRM 0x5A7` proxy | `0x28F5218` | `0x7FEC8B0` | proxy enable state | `[6.02][static]` |
| `still_movie_switch` | direct global | `0x8002328` | `0` Still, `1` Movie or S&Q | `[6.02][measured]` |
| `direct_rec` | direct global | `0x7FE28D8` | `0` Direct Rec active, `1` off | `[6.02][measured]` |
| `exposure_mode` | `0x2909CC8` | `0x8002E68` | Movie exposure mask `0x83E0` | `[6.02][measured]` |

- `[6.02][static]` `PRM 0x5AA` UI inhibit wrappers sit at `0x1C7B214` to `0x1C7B2F0`. Custom-key toggle `toggle_super_35mm` sits at `0x2598470`, and `set_super_35mm` sits at `0x25C9F90`.

## HAITA `UE_PRM 0x065` fan-out hazard

- `[6.02][static]` `UE_PRM 0x065` at `0x575E308` (`PRM_HAITA_model_diff_apsc_restriction_imager_frame_rate_in_file_format_4k`) fans out to 16 `PRM_HAITA_*` rules plus `UE_PRM 0x7DD` for HDMI 4K. Clearing it globally also unlocks `XAVC S-I 4K` at `0x810` and `0x811`, `S&Q` at `0x80D` and `0x82B`, Timelapse at `0x813` to `0x815` and `0x82C` to `0x82E`, Auto Framing at `0x3D2`, `0x3D3`, and `0x3D6`, and HDMI 4K60, which crashes CP when no full-frame 60p/50p datapath is armed.

## Menu hooks and LUT storage sharing

- `[6.02][measured]` Runtime menu factory registration runs at `0x17379B0` and `0x1C15C18`. Dynamic menus can register there without editing UXC archives. Selecting any stock File Format in menu `34` calls `0x1CD2F40`.
- `[6.02][measured]` Bytes `0x4B95C59` to `0x4B95C78` store `/usr/data/lut/AAA\0` and share the trailing `AAA\0` at `0x4B95C67` with `0x1869A84` for `ux::core::ID::genID("AAA")` as the first UX layer ID. Modifying that string breaks UX layer IDs. Persistent LUT storage keeps the string intact and places a `data/lut` symlink to `/cert/lut` inside `dev/nflasha15`.

## NTSC and PAL

- `[6.02][static]` `appFw.so` reads the NTSC/PAL setting through getter `0x290A420`, which loads `0x8003548` where `0` is NTSC and `1` is PAL. It has 58 callers, and most copy the value on mode start.
- `[6.02][measured]` Forcing `0x290A420` to return PAL on an NTSC body exposes only 25p, 50p, and 100p menu entries and allows PAL playback. Actual 50 Hz sensor clocking under this patch is unmeasured.
- `[6.02][static]` CP selects 60 Hz or 50 Hz drive records from its own region byte at drive-parameter object `+0xC`, so a 50p recording on an NTSC body may still clock at 59.94 Hz.
- `[6.02][static]` XAVC S 4K menu `0x530` starts at `0x40579F0`, with the frame-rate enum at row offset `0x34`. `0x1CD71B8` submits the rate, and stock region confirmations call `0x276C4B4` at `0x21D5D84` and `0x21D5FFC`.
- `[6.02][measured]` `appFw.so` `0x2E2A29C` and `0x2E2A32C` reject clips whose frame rate belongs to the other region. Patching both branches lets an NTSC body play PAL clips with normal speed and audio.
- `[6.02][measured]` Selecting 50p with `fpsswitch_v1` landed on PAL 25p and reverted all 36 RAM sites to stock. RAM boot hooks do not survive that region switch.
- `[6.02][measured]` A body set to PAL refuses to play 29.97p clips.

## Shooting preview MENU gate

- `[6.02][static]` `appFw.so` `prm_op_is_delay_movie_recording_0192ede8` at `0x0192EDE8` checks `g_prm_input_status_key_tact_lock_0804b6d8` at `0x0804B6D8` before allowing `MENU` on `scr0132_0001`. When `KEY_TACT_LOCK` (Shutter S1 on CP `P17.13`) is latched to `1`, shooting preview blocks `MENU` just as real hardware does during a half-press. Playback (`0x01BA60DC`) and `dlg_dbl019` (`0x01B364B4`) do not check `0x0804B6D8`.
