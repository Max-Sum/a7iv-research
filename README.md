# Sony A7 IV research notes

Reference notes for Sony A7 IV (`ILCE-7M4`, `CXD90057`, BIONZ XR) reverse engineering, peripheral register contracts, and camera hardware measurements.

## Topic files

| File | Scope |
| :--- | :--- |
| [cxd90057-hw.md](cxd90057-hw.md) | SoC MMIO blocks, GIC INTIDs, PCIe, GPIO, SCU, DMA, SPAcc, USB, WLAN, clocks, timers |
| [cp-display-gpe-vfxmix.md](cp-display-gpe-vfxmix.md) | CP display pipeline, GPE CMF ring, VPH, VFXMIX, MTG, OSD scanout, VFX MLUT |
| [ap-cp-ipc.md](ap-cp-ipc.md) | AP-CP PCIe DMA ring, UIPC QIDs, movie control commands, BK4 backup items |
| [storage-front.md](storage-front.md) | SD and CFexpress slots, SDHCI Auto-CMD23, Front sub-MCU SIO5 protocol, keys, dials, touch |
| [video-sensor-codec.md](video-sensor-codec.md) | IMX510 drive modes, HMAX and VMAX floors, ISP stripes, 5.7K to native 7K 30p 10-bit open gate, `StartVfx` stride, `libmpr`, `av-cam`, Imola2, playback, RTMD |
| [appfw-menu.md](appfw-menu.md) | `appFw.so` tables, PRM and BKID globals, HAITA rules, menu hooks, NTSC and PAL, LUT paths |

Create a new topic file when a subject does not fit these six.

## Address and source conventions

All addresses assume Sony A7 IV firmware `6.02` unless an entry states another version.

- `appFw.so` and `libmpr.so` addresses are ELF virtual addresses.
- `av-cam` offsets refer to `av-cam.image.bin`.
- CP addresses assume `CPAPP-B.BIN` loaded at `0x108000`.
- Kernel driver references cite Sony's GPL Linux `4.9.337` source archive for `ILCE-7M4` (`drivers/...` and `elpspacc/...`).

## Entry conventions

- Tag each claim with the firmware version and one or more evidence tags. Use `[6.02][measured]` for hardware measurements, `[6.02][emulated]` for QEMU or Unicorn runs, and `[6.02][static]` for disassembly or source inspection.
- Add `[upstream-candidate]` to `CXD90057` hardware contracts or fixes that also apply to `ILCE-6700`, intended for [AlphaPrism-dev/prism-research](https://github.com/AlphaPrism-dev/prism-research) or [AlphaPrism-dev/emulators](https://github.com/AlphaPrism-dev/emulators).
- Record exact addresses, register offsets, bitfields, INTIDs, QIDs, and verification steps.
- Never commit Sony firmware binaries, memory dumps, or bulk decompiled C dumps.

## Companion repositories

- [a7iv-experiments](https://github.com/Max-Sum/a7iv-experiments) holds RAM-patch experiments, offline Unicorn tests, and Ghidra recovery scripts.
- [AlphaPrism-dev/prism-research](https://github.com/AlphaPrism-dev/prism-research) documents `CXD90057` and `ILCE-6700` hardware contracts referenced here.

## License and disclaimer

MIT License. See [LICENSE](LICENSE).

This repository is an independent research project for interoperability and hardware study on personally owned equipment. It is not affiliated with, sponsored by, or endorsed by Sony Group Corporation. Sony, Alpha, and camera model names are trademarks of their respective owners. No Sony firmware binaries, memory dumps, or proprietary tables are distributed here. All information is provided as-is without warranty.
