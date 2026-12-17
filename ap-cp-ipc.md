# AP-CP IPC and BK4 backup

AP-CP PCIe DMA link, UIPC QIDs, movie control commands, and BK4 backup items on the Sony A7 IV.

## PCIe DMA ring geometry

- `[6.02][emulated]` The A7 IV `pcie-if` link uses 64-byte ring slots with 64-bit tail and flag words at `+0xFFF0` and `+0xFFE0` of `0x10000`-byte pages. The AP ring base is `0x4_04C00000` and the CP ring base is `0x04C80000`.
- `[6.02][emulated]` AP PCIe address prefixes `0x0_`, `0x4_`, and `0x8_` map into 32-bit CP space by masking the low 32 bits. CP DMAC accesses AP DRAM by adding `0x4_00000000` to the low 32-bit address.
- `[6.02][emulated]` Under AP MTTCG, `a7m4_gen` requires a 16-slot per-queue bank-B pull table instead of a single global pull slot, plus `smp_wmb()` between `a7m4_link_apply_write` and `a6700_pciedma_complete` so guest vCPUs observe inbound DMA writes before completion status or IRQ delivery.
- `[6.02][emulated]` Co-simulation runs without `cp-stub=on` or A6700 `0x4_03F80000` ring observation. Real CP `P18.3` drives AP `P17.4` directly via `a7m4_link_bell0()`, holding `P17.4` high on the initial boot bell and emitting `0-1-0` edges on subsequent ch-0 bells, paired with full CP `READ_REQ` handling and bounded PCIe DMA transfers.

## UIPC QIDs

| QID | Side | Role | Evidence |
| :--- | :--- | :--- | :--- |
| `0x8028017C` | AP | `mcmn_drv.ko` Front media event receiver | `[6.02][emulated]` |
| `0x802802E2` | AP | Multi-terminal and LANC serial RX receiver | `[6.02][static]` |
| `0x80550122` | AP | `InfraMovieEncoder` queue forwarded by `InfraAvbbcIf::Main` | `[6.02][static]` |
| `0x809005C5` | AP | `udate` RTC update receiver | `[6.02][emulated]` |
| `0x80920871` | AP | Power and battery telemetry receiver | `[6.02][static]` |
| `0x809208FD` | AP | `UPM_DFS` queue | `[6.02][emulated]` |
| `0x82C40153` | AP | `SetRMDATAHold` request sender to CP `0x902808C1` | `[6.02][static]` |
| `0x82C408AE` | AP | Front live state-block (`0x00F537A8`) push target | `[6.02][static]` |
| `0x901502C7` | CP | Front state-machine and CA event queue | `[6.02][emulated]` |
| `0x90280132` | CP | Sync Front key and power query handler (`0x4FEB20`) | `[6.02][static]` |
| `0x902804B6` | CP | Front RX board daemon queue (`0x50321C`) | `[6.02][emulated]` |
| `0x902804B7` | CP | Front TX packet queue from `0x50321C` to `0x697DFC` | `[6.02][static]` |
| `0x902808C1` | CP | `SetRMDATAHold` receiver | `[6.02][static]` |
| `0x90590818` | CP | `VdfOsdPinManager` input queue | `[6.02][emulated]` |
| `0x90590819` | CP | `SubsystemDevPanel` queue for object `0x10A4200` | `[6.02][emulated]` |
| `0x9059081A` | CP | `SubsystemDevEvf` queue | `[6.02][static]` |
| `0x9059081B` | CP | `SubsystemDevHdmi` queue | `[6.02][static]` |
| `0x906605A9` | CP | VPH display driver queue for `0x20` OSD and `0x22` YUV | `[6.02][static]` |
| `0x9080003B` | CP | `OsdPinIF` completion reply queue for `Notify Time` and `Notify Comp` | `[6.02][emulated]` |
| `0x9281074E` | CP | `OsdTransfer` destination | `[6.02][emulated]` |
| `0x92AE085A` | CP | Task 160 VFX MLUT queue, CP local `0x02AE085A` | `[6.02][measured]` |

## AP-to-CP movie control commands

- `[6.02][static]` `CMD 0x4000` is `SetMovieFormat`, a 20-byte message built at `appFw.so` `0x35F8DF8`. CP intercepts `0x4000` at `0x30448A`, `0x3044F8`, `0x7D50FA`, and `0xA21E3A` for NTSC `sysfr = 0` and PAL `sysfr = 1`.
- `[6.02][static]` `CMD 0x40A2` is `SetAPSCMode`, encoded by `set_apsc_mode_i` at `appFw.so` `0x35E5474`. `0` for ON encodes to `2`, `2` for OFF encodes to `0`, and `1` for AUTO encodes to `1`, `2`, or `0` from `w1`. Batch dispatch runs at `0x35EE7C8` and `0x35EDD8C`, and single dispatch runs at `0x359F74C` through `0x35F86C0`.
- `[6.02][static]` `CMD 0x40A3` is `SetImagerFrameSize`, sent by `0x35A1D8C` and `0x35F2DBC` with payload `[x0+8]` equal to `0` for FULL or `1` for APSC.
- `[6.02][static]` `set_setting_load` at `appFw.so` `0x35A19F4` and `0x35F3E14` reloads CP settings with `mode1 = 0x00` on playback exit and `mode1 = 0x04` on `MR1` to `MR3` recall.
- `[6.02][measured]` During a Still-to-Movie transition, `enter_rec_movie_mode_proc` sends `CMD 0x4063` with `CMD 0x40A2` before `CMD 0x4000`.
- `[6.02][measured]` Picture Profile and ISP sync commands use `CMD 0x4010` for DRO, `CMD 0x4029` for PP min and max ISO bounds where `20` is ISO 800 and `41` is ISO 102400, and `CMD 0x402F` for Creative Look.

## Backup items

| Backup ID | Value on A7 IV 6.02 | Role |
| :--- | :--- | :--- |
| `0x0F0029` | `bRam0140C8A1 = 0x00` | Bonobo watchdog timeout default `120` frames (`0x78`) |
| `0x170000` | `bRam013F6E1E = 0x03` | Bonobo watchdog fatal-reset mode |
| `0x280003` | `0x5103E80C` | Front supply threshold `0x51`, battery fault debounce `12` ticks |
| `0x280004` | `mode = 0x01`, `0xC4` | Selects Front Mode 1 CRC16 and `pkt[0x05]` fault threshold `0xC4` |
| `0x28001F` | `0x03` | Enables 3-RM independent media mode across `RM1`, `RM2`, and `RM3` |
| `0x280028` | `714, 815, 879, 906` | Main battery voltage ADC bar thresholds |
| `0x280029` | `30, 40, 60, 86` | InfoLithium percentage bar thresholds |
| `0x590041` | `0` or `1` | Selects VDF `osd_mode`; `0` or `1` uses VFXMIX and `2` uses direct OSD |
| `0x7B0018`, `0x7B0019` | `640`, `480` | VGA touch calibration multipliers loaded at CP `0x1484D3E` and `0x1484D46` |
| `0xFA0009` | `0x8_09108000` | `BONOBO.BIN` CP preload address `0x09108000` |
| `0xFA0018` | `0x03E21068` | Front boot-info RAM pointer for power-off elapsed-time delta |
