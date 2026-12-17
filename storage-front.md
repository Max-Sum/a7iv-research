# Storage and Front sub-MCU

SD and CFexpress slots, SDHCI behavior, eMMC staging, Front sub-MCU SIO5 protocol, keys, dials, ADC, and touch controller on the Sony A7 IV.

## Card slots, GPIOs, and VPG4 check

| Slot and device | Media channel | Detect source | Power and reset GPIOs | Backup IDs |
| :--- | :--- | :--- | :--- | :--- |
| Slot 1 CFexpress Type A `pcie_m0` | `RM1` (`0xB0`) | `GPIO 17.20` active low | `VDD` `GPIO 7.8`, `RST` `GPIO 6.3` | `0xF90853/54`, `0xF90A01/02`, `0xF90ACD/CE` |
| Slot 2 SD `mmc0` at `0xF10D2000` | `RM2` (`0x20`) | `SCU 0xF1388F44` bit 24 active low, WP bit 25 | `3.3V` `GPIO 11.1`, `1.8V` `GPIO 11.0`, `IO18V` `GPIO 7.2` | `0xF9043D..40`, `0xF90AD5/D6` |
| Slot 1 SD `mmc1` at `0xF10D4000` | `RM3` (`0x21`) | `SCU 0xF1388F44` bit 26 active low, WP bit 27 | `3.3V` `GPIO 12.1`, `1.8V` `GPIO 12.0`, `IO18V` `GPIO 7.7` | `0xF90441..44`, `0xF90AD7/D8` |

- `[6.02][static]` Slot 1 is a mutually exclusive combo slot for `RM1` and `RM3`. In `mcmn_drv.ko` `mcmnd_insmedia_checkinsertedmedia` at `0x11530`, asserting both `GPIO 17.20` and `SCU 0xF1388F44` bit 26 returns `0` for invalid.
- `[6.02][static]` PCIe `PERST#` control lives inside `GENERAL_SIGNAL_CTRL_OFF` at `phy+0x20380` (`PERSTN_MASK` bit 1 and `PERSTN_FW_ASSERT` bit 2) rather than a GPIO. `CLKREQ#`, `WAKE#`, overcurrent pins, and a physical card-door microswitch do not exist on A7 IV.
- `[6.02][static]` `libInfraMediaCommon.so` `mcmn_drv_nvme_vpgp4_setpgtype_impl` at `0x330D0` checks `negotiatedLinkWidth * linkSpeed > 7,999,999,999` bps. QEMU `nvme` defaults to Gen1 x1 (`2.5 Gbps`), which fails VPG4, whereas Gen3 x1 (`8.0 Gbps`) passes.
- `[6.02][measured]` Real A7 IV hardware with CFexpress in Slot 1 and SD in Slot 2 logs `[MCMND][RM] First Event From Front. 00010001, 00010001, 00000001`, `nvme0n1: p1`, and `[MMC0][SD] BUS MODE: SDR104`.

## SDHCI Auto-CMD23 and eMMC staging

- `[6.02][static]` A7 IV `mmc_drv.ko` at `0x29FE8` and `0x27900` enables ADMA2-32 in `HOSTCTL1` with `0x10` and sets `HOSTCTL2 |= 0x3000` for SDHCI v4 and 64-bit addressing. It writes 32-bit `blkcnt` to `+0x00` and never writes `+0x06`. At `0x21E88`, `mmc_drv.ko` requires SCR bit 33 for `CMD23` to allow `SDR104`, then selects `ACMD23` in `SDR104` with `TRNMOD` `0x2B` for writes and `0x3B` for reads, and `ACMD12` otherwise.
- `[6.02][static]` A7 IV `emmc.ko` on `0xF10D6000` runs SDHCI v3, writes 16-bit `blkcnt` to `+0x06`, never sets `ACMD12` or `ACMD23`, and issues manual `CMD23` at `0xEA20` with bit 31 set for Reliable Write.
- `[6.02][emulated][upstream-candidate]` Upstream QEMU `SDHC_TRNMOD_MASK` `0x0037` clears `SDHC_TRNS_ACMD23` `0x0008`. Without Auto-CMD23, `mmc_drv.ko` multi-block `CMD18` and `CMD25` transfers leave the SD card in `sendingdata`, downgrade `SDR104` to `SDR50`, and show an unmounted slot on OSD.
- `[6.02][static][upstream-candidate]` Spec-compliant SDHCI Auto-CMD23 requires gating bit 3 on `sd_spec_version >= 3`, decoding the 2-bit Auto-CMD field (`0x000C`) in both `sdhci_send_command` and `sdhci_end_transfer`, keeping `+0x00` separate from 16-bit `blkcnt` `+0x06` in v4, enforcing v3 SDMA exclusion, setting `ACMD12ERRSTS` and `ERRINTSTS` and aborting `CMD18`/`CMD25` on `CMD23` failure, and returning the `CMD23` R1 response in `RSPREG[3]`.
- `[6.02][emulated][upstream-candidate]` Disabling `crypt-window-wait` allows eMMC `CMD25` to run before DMA330 fills the `0xF8000000` staging window. When `AppBackupDaemon` writes `/setting/Backup.bin`, stale bytes corrupt `Backup.bin` and trigger a kernel Oops in `Overwrite_Data_SearchId` followed by `XRESET_REQ`.
- `[6.02][static][upstream-candidate]` Enabling `crypt-window-wait` preserves FIFO ordering. Earlier eMMC timeouts under `SMP=1` or `NOICOUNT=1` came from 100 ns polling with a 10 ms wall-clock deadline starving vCPUs. In `sdhci_do_adma`, stack-local descriptor state also drops partial progress if `dma_ready()` returns false mid-descriptor after writing blocks.
- `[6.02][emulated][upstream-candidate]` Checking `dma_ready()` once per ADMA descriptor before the block loop and waking ADMA directly from `a6700_crypt_window_write()` via `sdhci_kick_dma_ready()` with a 2 s deadline resolves both flaws. `SMP=1` without `-icount`, `SMP=4` standalone AP, and `SMP=4` co-simulation all complete with `crypt-window-wait=on` and zero `ADMA error` or `ALFReD Fatal Error`.
- `[6.02][emulated][upstream-candidate]` With spec-compliant Auto-CMD23 and decoupled v4 32-bit `blkcnt`, Slot 2 SD (`mmc0`, `/dev/mmca1`) and Slot 1 SD (`mmc1`, `/dev/mmcb1`) mount at `SDR104` with 350 IRQs and zero `sendingdata` stalls.
- `[6.02][emulated][upstream-candidate]` Pairing write-side `crypt-window-wait` with read-side crypt FIFO synchronization (`a6700_crypt_window_read` draining pending `SDHC_TRNS_READ` transfer timers via `sdhci_pump_read_dma` before reading `s->buf`) restores `SDHC_ADMA_DESCS_PER_DELAY = 5` without a one-shot ADMA workaround. Verified under 4-core AP MTTCG across all 10 eMMC partitions and persistent `/setting` writes surviving cold reboot.

## Front sub-MCU SIO5 protocol

- `[6.02][static]` With `Backup 0x280004` set to Mode 1, CP runs a 2D state machine from table `0x00BF140C` with states `0..4`, substates `0..4`, and events `0..4` over SIO channel 5 at `0xF100A000` and `INTID 0x1C1`. Every `33.37 ms` CamV frame, `SyncTask.cpp:99` at `0x44AE9C` calls `0x696BB6` and posts `ev = 4` to `0x901502C7`. That launches a full-duplex 2x128-byte transfer with `0x21` and `0x61` TX magic, `0x20` and `0x60` RX magic, and LE CRC16-CCITT `poly=0x1021` `init=0xFFFF` at `0x7E..0x7F` and `0xFE..0xFF`.
- `[6.02][static]` Four Front handshake GPIOs must idle low at `0`. These are `P17.16` on `INTID 0x130`, `P17.17` on `INTID 0x131`, `P5.5`, and `P11.26`. Driving `P17.16` high aborts `0x698270` with error `0x157`, and a separate 1-block `0x31`/`0x30` TLV channel at buffer offset `+0x100` runs only when `INTID 0x130` posts `ev = 0` to `0x6984B2`.
- `[6.02][static]` `cp_front_ipc_task_4b6` at `0x50321C` receives 256-byte frames on `0x902804B6`, parses them into staging struct `0x014B0E4A`, applies ACKs into `0x00F535F0` (`0x4FF738`), copies `0x1B8` bytes to live block `0x00F537A8` (`0xAF95B8`), pushes changes to AP `0x82C408AE`, and posts the next TX frame to `0x902804B7`.

| RX offset | Size | Role and required peer contract |
| :--- | ---: | :--- |
| `0x00`, `0x80` | 1, 1 | Half 0 and Half 1 magic: `0x20` and `0x60` normal, `0x40` bulk memory read |
| `0x02` | 1 | Media detect and hold: bits 4, 5, 6 are `RM1`, `RM2`, `RM3` `port_state`; bits 0, 1, 2 echo `tx[0x02]` `SetRMDATAHold` latches while `port_state` is `1` and auto-clear on removal |
| `0x03` | 1 | Control and LED ACK echoing `tx[0x03]` bits 7 and 0 |
| `0x04` | 1 | Supply ADC, must exceed `0x51` for normal supply |
| `0x05` | 1 | Battery/temp ADC; values `>= 0xC4` for more than 12 ticks latch battery fault when `pkt[0x62]` bit 0 is `0` |
| `0x06..0x0C` | 7 | RTC status `0x02` plus 6-byte binary non-BCD time `year-2000, mon, day, hr, min, sec`; must increment each second and ACK `tx[0x04..0x0A]` RTC writes |
| `0x15..0x1B` | 7 | Boot and power-off handshake echoing `tx[0x14..0x1A]` whenever `tx[0x13]` bit 0 is set |
| `0x1C..0x1D` | 2 | CAkey Front switch bitmask copied to `0x00F537C0` (`0x00F537BD = 1`) |
| `0x1E` | 1 | Power-off ACK setting bit 7 when `tx[0x1B]` bit 7 is set |
| `0x3B` | 1 | Power and grip flags: set bit 6 `0x40` for single-body (`state+0x138 = 0`), bits 5 to 4 `0x10` normal, bits 1 to 0 `0x03` battery auth (`0x53`) |
| `0x3D..0x3E` | 2 | Battery voltage ADC u16 LE compared against Backup `0x280028` thresholds `714, 815, 879, 906` |
| `0x3F..0x41` | 3 | InfoLithium Batt 1: `0x3F = 0x44` for valid plus percent mode, `0x40 = 0`, `0x41` percent `0..100` against Backup `0x280029` `30, 40, 60, 86` |
| `0x62` | 1 | External power bit 0 (`0x01` AC), Multi/LANC gate bit 2 (`0x04`) |
| `0x7E..0x7F`, `0xFE..0xFF` | 2, 2 | Half 0 and Half 1 LE CRC16-CCITT |

- `[6.02][static]` CP `0xAF7A26` and `0xAF7B28` send `{2, 0, 0, EnFlag, rm1, rm2, rm3}` to AP `0x8028017C`, where `rmN = (RemoveCnt << 4) | (port_state << 1) | hold`. CP increments 4-bit `RemoveCnt` on every `port_state` `1` to `0` transition, and AP `mcmnd_rm_getholdstatus` checks `(rmN & 3) == 3`.
- `[6.02][emulated]` Running `a7iv-qemu` with default `cp-camv-sync=on,cp-sio-window=on,cp-sio-xfer=on,cp-sio-peer-bonobo=on`, `bonobo.bin` preloaded at `0x09108000`, and zero CP RAM pokes boots `hw-dual` (CFexpress Slot 1 plus SD Slot 2) to `rep_shooting -> scr0132_0001` in 71.2 s. CP completes the `0x2B` handshake on exchange 2, ticks live UTC RTC in `0x00F537B0`, survives 2,000+ SIO5 exchanges without Bonobo `E62:03`, mounts `/dev/nvme0n1p1` and `/dev/mmca1` (`[-> 1] 37 min`, `[-> 2] 38 min`), and opens playback and main menu via pure SIO5 `PLAY` and `MENU`.
- `[6.02][emulated]` Single-card Slot 1 SD co-simulation (`hw-sd1`) boots in 70.2 s, logs `[MCMND][RM] First Event From Front. 00000001, 00000001, 00010001`, mounts `/dev/mmcb1` at `SDR104` (`[-> 1] 38 min`), keeps `GPIO 17.20 = 1` with `pcie_m0` link down, and rejects simultaneous `SD1` and `CFX` in `a7m4_pcie_hotplug_pre_plug`.

## Front switches, CP GPIO keys, ADC, and touch panel

| `pkt[0x1C..0x1D]` bit | Polarity | Idle | Pressed | `appFw.so` keycode |
| :--- | :--- | ---: | ---: | :--- |
| Bit 0 (`0x0001`) | active low | 1 | 0 | `0x0002` `UIBIZ_KEY_TACT_POWER` |
| Bit 1 (`0x0002`) | active high | 0 | 1 | `0x01F7` `UIBIZ_KEY_TACT_PLAY` |
| Bit 2 (`0x0004`) | active high | 0 | 1 | `0x01AB` `UIBIZ_KEY_TACT_MENU` |
| Bit 5 (`0x0020`) | active high | 0 | 1 | `0x70D5` `UIBIZ_KEY_UM_CONNECTOR_POWER` |
| Bit 9 (`0x0200`) | active low | 1 | 0 | `0x7094` `UIBIZ_KEY_TACT_FLASH_POPUP` |
| Bit 10 (`0x0400`) | active low | 1 | 0 | `0x70F2` `UIBIZ_KEY_BTLE_PWR_ON` |
| Bit 11 (`0x0800`) | active high | 0 | 1 | `0x71C8` `UIBIZ_KEY_PANEL_PWR_ON_CHECK` |

- `[6.02][static]` All seven Front switches live in `Backup-BB.bin` entries 28 to 34 (`src = 0x6000`), idle at `0x0601`, and scan every `10 ms` with debounce `1` in `cp_key_scan_eval` at `0x4C6298`. Periodic 30 Hz SIO5 delivery feeds `0x00F537C0` and `0x90280132` natively and removes any need for direct CP RAM writes to `0xF537C0`.
- `[6.02][static]` Active-low CP Port 17 shutter and AF pins are `17.6` (VG or Remote S1, `0xF000004`), `17.7` (AF-ON, `0x7090`), `17.13` (Shutter S1 `KEY_TACT_LOCK`, `0x01F1`), and `17.14` (Shutter S2 `KEY_TACT_CAP`, `0x00A7`), configured in `Backup 0xF90809` through `0xF90810`. Leaving these four pins low at reset causes CP `0x003D530C` to send four phantom key-press slots from `0x90040193` to `0x807A0020` during boot.
- `[6.02][emulated]` Active-low CP GPIO keys reset high on `7.18`, `7.20`, `11.20`, `17.6`, `17.7`, `17.9`, `17.10`, `17.11`, `17.12`, `17.13`, `17.14`, and `17.18`. Adding `17.6,17.7,17.13,17.14` to `A7M4_CP_KEYS_RESET_HIGH` removes all four phantom press slots and lets `MENU` open `scr7001_1003` directly from `scr0132_0001`.
- `[6.02][emulated]` CP `pbl_adc` unit 1 channels 4 and 5 read the mode dial and Still/Movie/S&Q collar. Setting channel 4 to `0x80` and channel 5 to `0x3FF` in Photo mode selects Intelligent Auto.
- `[6.02][emulated]` A FocalTech-compatible touch controller sits at I2C address `0x20` on CP `i2c0` at `0xF1012000` and `INTID 0x1AD`. It asserts edge interrupt `INTID 0x134`, returns a 13-byte burst from register `0x02` `TD_STATUS`, increments heartbeat register `0x91`, and reports raw coordinates `0..719` by `0..479`.
