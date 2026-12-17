# CP display, GPE, VPH, and VFXMIX

CP OSD rendering, GPE CMF ring, VPH scanout, VFXMIX composition, MTG timing, and hardware VFX MLUT on the Sony A7 IV.

## Shared CXD90057 display layout

- `[6.02][static]` All 34 display, MTG, VFXMIX, and GPE INTIDs and MMIO bases match `ILCE-6700`.
- `[6.02][emulated]` Enabling `cp-vph-sync-frame` halves unit-2 sync inputs 24 and 25 to 29.97 Hz (`33.37 ms`) while keeping `VPH_PNL` and `VFC2` at 59.94 Hz. That lets the 7-step `4170 us` `RTG2` timer chain finish every frame, sets `BEAppManager` output init flag `[0x1209980]` to `1`, and activates the real CP GPE and VFXMIX OSD pipeline.

## CP GPE CMF ring

- `[6.02][emulated][upstream-candidate]` Runtime CP OSD rendering submits commands through the GPE CMF descriptor ring rather than the init FIFO. Without CMF ring handling, completion thread `0x4E0330` waits in `wai_flg(0x45, 0x01111000)` until a 5000 ms timeout and deadlocks on semaphore `0x606F`.
- `[6.02][emulated][upstream-candidate]` Each GPE unit maps four CMF ring registers. `+0x70` is the ring physical base, `+0x74` low 16 bits plus 1 is the entry count, `+0x78` takes a doorbell count on write and returns the pending count on read, and `+0x80` bit 0 enables the ring and resets tail and pending count.
- `[6.02][static][upstream-candidate]` Each 8-byte ring descriptor holds `d0` and `d1`. Command length in 32-bit words is `(d0 & 0x3FFFFFFF) + 1`, and command physical address is `(d1 & 0x3FFFFFFF) << 2`.
- `[6.02][static][upstream-candidate]` Sprite command word lengths follow the 16-entry table at CP `0x4E05C0`. Type `0xE` with register `0` and `val & 1` sets `PE_SYNC` in status `+0x14` and raises `INTID 0x7B + 2 * unit`. Type `0xD` word `0xD000` sets `SP_SYNC`.
- `[6.02][emulated][upstream-candidate]` Modeling the CMF ring in `a6700-cpgpe.c` completes 246 or more CMF PE-unit syncs (`INTID 0x7B` and `0x7D`) during boot and menu navigation, closing the unmodeled `+0x78` doorbell gap noted in `AlphaPrism-dev/prism-research` `E9503`.

## VDF OSD pin flow, VPH callbacks, and VFXMIX

- `[6.02][static]` `VdfOsdPinManager` at `0xF4B988` (vtable `0xBC5810`) handles `0x1000/0x0102` on `0x90590818` through `0x637294` and `0x1EA628`. It routes `0x2001/0xF01A` via table `0xBC5CF0` to Panel `0x90590819`, EVF `0x9059081A`, HDMI `0x9059081B`, `0x9059081C`, and `0x905908DD`, and adds the sent queue count to pin pool `0x10AD018` refcount at `+0x14`.
- `[6.02][static]` `SubsystemDevPanel` at `0x10A4200` on `0x90590819` replies `0xF01E` for `Notify Time`, which sets `[0x1FFECE8]` to `2`, and then runs `0x2001/0x0501` in `DevCmdUpdateOsdPin` at `0x1221608`.
- `[6.02][static]` `DevCmdUpdateOsdPin` reads `osd_mode` at `0xF5D928 + 0x5C` from backup prop `0x590041`. Modes `0` and `1` use VFXMIX in state `0x12` and park in state `0x21` waiting on trigger `0x39` from `P_VfxmixCb` at `0x1EA214`, passing `param_6 = 0` so `P_UpdOsdCb` stays unregistered. Mode `2` uses direct OSD in state `0x11` and parks in state `0x20` waiting on trigger `8` from `P_UpdOsdCb` at `0x1E5E38`.
- `[6.02][static]` Sibling VFXMIX executor objects store their callback pointer at `+0x2C`. Panel `0x12218B4` stores `0x1EA215` for `P_VfxmixCb`, EVF `0x12217F8` stores `0x1E9FB5` for `E_VfxmixCb`, and HDMI `0x122185C` stores `0x1EA1D9` for `H_VfxmixCb`.
- `[6.02][emulated][upstream-candidate]` Three VFXMIX units sit at `0xF5540000`, `0xF5550000`, and `0xF5560000`, each `0x2000` bytes wide. Unit `ch` uses a two-stage interrupt chain:
  1. MTG register `0xF5410940 + ch * 0x10` runs on the 54 MHz MTG clock with bit 31 as enable and bits 0 to 21 as period minus 1. Each tick raises edge GIC `INTID 0xEF + ch`, whose handler `0xA92186` starts AIF ports `+0x200` for R0, `+0x280` for R1, and `+0x380` for W0 by setting bit 0 and busy bit 31 at `+0x204`, `+0x284`, and `+0x384`.
  2. When W0 finishes, hardware clears the active and busy bits, sets write-1-to-clear status register `+0x0000` bits 0, 4, and 12 (bit 12 is `0x1000` for W0), and raises level GIC `INTID 0x76 + ch` masked by `+0x0008`. ISR `0xA91FF4` pops callback queue `0x146452C + ch * 0x30` and calls `P_VfxmixCb`, which posts `0xF01B` and lets `0x6371AA` send `Notify Comp` `0x101` to `0x9080003B` and set `[0x1FFECE8]` to `3`.
- `[6.02][static]` After boot, VPH task `0x4C2960` drains `case 0x20` OSD and `case 0x22` YUV messages from queue `0x906605A9` only on event flag `0x40` bits `0x100`, `0x200`, and `0x400`. Timer Unit 2 at `0xF4850000` Compare Ch 0 on `INTID 0x2A` invokes callback `0x4C255C`, which sets those bits while advancing slice index `0x14648C8` through 8 steps of `4170 us` in NTSC or `5000 us` in PAL.
- `[6.02][static]` VPH Panel and EVF OSD callback records sit at `0x1C8CA30 + (ch - 2) * 0x18`, with pending byte at `+0x0D`, token at `+0x0E`, and callback pointer at `+0x10`, kicking AIF port `0xEC` at `0xF42A1480`. HDMI OSD sits at `0x1C8BE40` and `0x14648BC`, kicking AIF port `0xEA` at `0xF42A1380`. Address `0x1C8E080` at `0x1C8D898 + 0x7E8` with stride `0xB20` and helper `0xABC692` is the YUV `case 0x22` callback slot, not OSD.
- `[6.02][static][emulated][upstream-candidate]` VPH status interrupt block `0xF42A00A0..0xF42A00AB` maps `+0xA0` status RO, `+0xA4` W1C clear, and `+0xA8` enable RW driving CP level GIC `INTID 0xA0` (SPI 128). Handler `0xAC3E46` maps `+0xA0` bits 4 to 7 into event flag `0x40` bits `0x10000` to `0x80000`. External hardware event producers asserting `+0xA0` bits 4 to 7 and pixel blending inside VFXMIX W0 remain open.
- `[6.02][emulated][upstream-candidate]` End-to-end QEMU verification with `cp-adc=on`, `cp-vph-sync-frame=on`, `cp-disp-latch=on`, `cp-vout-ready=on`, and `cp-gpe=sync` completes over 1,000 59.94 Hz `VFXMIX0` transfers (`intst=0x00001011`, `inten=0x00001011`, raising `INTID 0x76`), drives `OsdPinIF` `[0x1FFECE8]` from `2` to `3` (`Notify Comp`), eliminates `osal_valloc_msg_wait err=-1023` OOM floods (27,978+ lines to `0`) and `ADC_DEBUG` spam (`0`), and sustains responsive `PLAY`, `MENU`, and dial navigation (`rep_shooting` to `rep_playback` `dlg_dbl019` to `rep_menu` `scr7001_1003` to `scr7139_0013`). This closes the `VFXMIX` interrupt, status, and Panel-path unknowns in `AlphaPrism-dev/prism-research` `E9480` section 8 and `E9621` and addresses the post-first-OSD-GO stall in `ILCE-6700` `E9883` and `F31-H38`.

## Hardware 3D-LUT in VFX MLUT

- `[6.02][measured]` CXD90057 contains a 17x17x17 RGB hardware 3D-LUT engine driven by CP Task 160 on `QID 0x02AE085A`, AP target `0x92AE085A`, DMAC-5, and IRQ `0x17F`. Stock 6.02 disables it with factory byte `0x0143C9F5`.
- `[6.02][measured]` DMM `0x62A` holds a 48,000-byte LUT table of 12,000 words followed at offset `0xBB80` by a 124-byte non-uniform grid table of 31 words for `MLUT+0x400`. Stock DMA builders sit at CP `0x0049BE95` and `0x00A64CA9`.
- `[6.02][measured]` Per-VSYNC MLUT routing hooks sit at CP `0xA9520A`, `0xA97E7A`, and `0xA97EA0` across outputs `Out0` to `Out3`. Hardware verification measured an identity LUT luminance slope of `0.996` and an ASTIA direct-output MAE of `0.43%`.
