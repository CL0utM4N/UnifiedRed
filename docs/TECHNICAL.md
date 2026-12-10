# How UnifiedRed works

The technical side: what had to change in Apple's drivers for these APUs, per-macOS-version notes, development status, building and the source layout. For setting it up, see the [README](../README.md).

## What had to be adapted

The display needed fixes for the differences between DCE 11.0 (these APUs) and DCE 11.2 (Polaris):
- 2–3 display pipes instead of 6;
- the APU's PLLs and DIGs;
- the line-buffer size;
- the eDP link (one lane, 6 bpc, panel power-on, external reference clock, and re-enabling ASSR in the panel);
- the interrupt handler's enable bit, which sits in a different register on Carrizo/Stoney than on Polaris.

The accelerator so far needed:
- one sDMA engine instead of two, and one shader engine;
- PowerPlay's Dummy back end, with the VBIOS PowerPlay table;
- **an SMU microcode loader** (a port of Linux's `smu8_smumgr`): on these APUs only the SMU can load the RLC, CP and
  SDMA microcode, and Apple's PowerPlay has no SMU8 code. It's reloaded after Apple's GPU hang recovery too;
- the APU's VRAM window moved to GPU address 0, with APU page-table addresses;
- the interrupt ring moved into VRAM (the display driver addressed it through a range the VRAM move covers);
- the hardware description given to the Metal driver: the spoofed device ID instead of Stoney's real one;
- graphics power gating kept off (nothing drives the SMU's save/restore jobs under the Dummy back end, and the GPU
  hung on its next command after powering down);
- lost display-flip completions delivered by UnifiedRed (otherwise one lost completion freezes the screen);
- the video engines left off unless `-crvideo` powers them through the SMU.

And Metal needed:
- the compiled pixel shaders fixed for Stoney's 16-bank LDS: `v_interp_p1_f32` must not write the VGPR it reads, and
  Apple's shader compiler (even its own Stoney back end, after clearing the shader caches: about 47% of shaders) does
  that for the last component of an attribute. UnifiedRed rewrites those shaders in GPU memory as each command buffer
  is submitted, before the GPU runs them. When the broken result is part of a register block (an image coordinate),
  the whole block moves to fresh registers. Shaders up to 512 KB are handled (Sonoma's lock screen shader is 144 KB);
- the fixes kept from being undone: Metal's driver re-uploads its shader heap with SDMA copies from a staging copy
  holding the original code, which could land after the fix and make some frames draw unfixed (the random flat-colour
  images, like the old blue folder icons). UnifiedRed reads the SDMA command buffers at submission and applies the same
  fix to each copy's source, so the GPU copies in fixed code;
- the small-primitive filter off, the 2-pipe walk fence and no delta colour compression (Polaris settings Mesa doesn't
  use on Stoney), and the Metal compiler switched to its Stoney back end (patched in the dyld shared cache);
- the GPU and CPU named after the APU in About This Mac.

## macOS versions in detail

| macOS | Support |
|---|---|
| Sequoia 15 | **Works.** Development target; every hook found by symbol |
| Sonoma 14 | **Works.** Its AMD init library (HWLibs) ships stripped, so UnifiedRed finds the 46 functions it hooks by byte signatures checked against the 14.8.9 KDK ([`kern_sigs.hpp`](../UnifiedRed/kern_sigs.hpp)); Metal patches at Sonoma's offsets |
| Ventura 13 | **Works.** HWLibs is stripped and compiled differently: functions matched by the constants they use (45 of 46), safety checks accept Ventura's register allocation, Metal patches at Ventura's offsets |
| Monterey 12 | **Works** (12.7.6). HWLibs functions matched by their constants (41 of 46) from the installed system's kexts (no Monterey KDK exists), the hardware capability fields at Monterey's offsets, safety checks accept its register allocation, Metal patches at its offsets. Needs the xHCI reset patch's `Limit` at 2048 for USB 3 (see FCHXHCIFix) |
| Big Sur 11 | **Works** (11.7.11). Its HWLibs keeps its symbols, so every hook is found by name; the accelerator and command-buffer layouts differ (capability fields as Monterey, submission info, a vtable slot) and the Metal patches sit at Big Sur's offsets |
| Catalina 10.15 | **Works** (10.15.7). HWLibs keeps its symbols (Polaris loads `AMDRadeonX4000HWLibs` unless the subsystem is Apple's); the accelerator's engine slots, capability fields and command-buffer layout, and CAIL's flags and SMU buffer fields, sit at Catalina's offsets. Its scheduler has one queue per engine and priority, so UnifiedRed creates three extra queues instead of four (the second SDMA engine is folded into the first). Metal: the shader compiler (`libSC.dylib` in AMDShared.bundle) and the Metal driver are separate files there, patched through `cs_validate_range`. The xHCI reset patch matches (`MinKernel` 19.0.0) |
| Tahoe 26 | **Works, with graphical glitches; not recommended yet** (26.7.2 on the Dell Inspiron 3475). The Metal patches match Tahoe's cache and the shader fix handles its shaders, but Tahoe needs more graphics memory than these APUs' usual 512 MB: Apple's driver logs `AMD ERROR! Failed to allocate size:… There is … free memory remaining` (up to 1,749 times in one session) when the carve-out is full or too fragmented, and desktop widgets draw broken while an app is open. Unless the firmware gives the GPU at least 1 GB, stay on Sequoia or earlier for now; if you run Tahoe anyway, expect more glitches. See *Graphics memory on Tahoe* |

Each version's Metal shader-compiler patches are matched against that version's own dyld shared cache.

**Graphics memory on Tahoe.** The "VRAM" of these APUs is a block of system RAM the firmware reserves at boot (UMA
frame buffer, usually 512 MB, sometimes settable in the BIOS). Apple's driver sizes its video-memory heaps from that
block (`AMDVIHWMemory::getHWMemorySize` reads `CONFIG_MEMSIZE`), and the failures come from
`AMDHWMemory::allocateLargeBlocks` when no free piece is large enough. The "fixed-free" figure in the message is a second
heap over the same range, not spare memory. The block can't be grown or moved after boot: the display engine scans out
of it and the CPU reaches it through a fixed aperture. The way forward is to have Apple's driver place more of its
allocations in ordinary system memory, which on an APU is the same RAM at the same speed; that is not done yet.

## Development status

| Area | State |
|---|---|
| Display (built-in eDP panel) | Works |
| Metal acceleration | Works on Catalina through Sequoia; the desktop renders correctly |
| Stoney's 16-bank LDS shader fix | Works: every hazardous shader fixed in recent sessions (none skipped), fixes no longer undone by Metal's re-uploads |
| Random glitches (flat-colour images, login avatar, blue folder icons) | Fixed: Metal's SDMA shader re-uploads were undoing the shader fix. Folder icons drawn wrong by older builds stay in macOS's icon cache until it is cleared |
| Lock screen (Sonoma) | Renders; the animated wallpaper is slow (10-bit 4K HEVC on the CPU; Stoney's UVD can't decode 10-bit). A still wallpaper avoids it |
| GPU clock scaling | Works, on by default, up to the chip's top level. It stays at the top level more than it should; being looked at |
| Freezes with clock scaling | Fixed: UnifiedRed's own interrupt-storm breaker was tripping on real interrupt bursts at higher clocks |
| OpenGL | Expected to work, untested: Apple's AMD GL driver compiles through the same `libSC` UnifiedRed patches for Stoney (its `ATIRadeonX4000SCLib` wraps it), and the shader fix works on every submission whatever the API |
| Video encode (VCE) | Works in current builds with `-crvideo -crvce` (Stoney and Carrizo), through a GART bridge that gives VCE physical addresses; not in a release yet |
| Video decode (UVD) | In progress: frames decode but with glitches; compared register by register against Linux on the same machine ([VIDEO.md](VIDEO.md)) |
| Sleep/wake | Done: works on the D509BA and the Dell (Tahoe), with USB 2 and USB 3 keyboard wake. Sonoma to retest; lid sleep on AC works with `SSDT-PNLF`; see [docs/SLEEP.md](SLEEP.md) |
| Carrizo / Bristol Ridge | Works: desktop A8-7680 (Carrizo) on Monterey, with VCE encode; A10-9600P (Bristol Ridge) on Sequoia from a user report |
| Tahoe graphics memory | Open: Tahoe can fill the 512 MB carve-out (see *Graphics memory on Tahoe*) |
| Small carve-outs (under 512 MB) | Open: with an 80 MB carve-out (Acer Aspire 3 A314-41, issue #4) acceleration now starts (the NDRV reservation shrinks to fit), but there is no room left to draw the desktop. Same fix as Tahoe: Apple's driver needs to place allocations in system memory |
| Brightness | Done: slider and keys, through Apple's AppleBacklight and AMD framebuffer (setup in the README) |
| External displays (HDMI) | Done: the D509BA and the Dell (Tahoe), at boot and on hot-plug |
| HDMI audio | Next |
| GPU occasionally not responding after a warm restart | Open (power off fully) |

**Testing:** every boot writes `/private/var/log/UnifiedRed-<time>.log`: GPU, SMU and clock state every second, all SMU
messages, a census of draw set-ups and the black-box report, written straight to disk so it survives a freeze. Copy
these files off after a few boots and attach them to an issue; no NVRAM dumps or forced panics needed.

HWLibs patches not taking at boot turned out to be Lilu's trampoline buffer running out; UnifiedRed builds its own
trampolines.

Each fix is documented in the code, in [docs/TEST_MACHINES.md](TEST_MACHINES.md) and in
[docs/APPLE_KEXTS.md](APPLE_KEXTS.md).

## Targets

| APU family | Examples | PCI ID | GFX | Display | Status |
|---|---|---|---|---|---|
| Stoney Ridge | A9-9410/9420/9425, A6-9220/9225, A4-9120, E2-9000/9010 | 1002:98E4 | gfx810 | DCE 11.0, 2 pipes | Display and Metal working (A9-9410, A9-9425, A6-9220, A6-9225, E2-9010) |
| Carrizo / Bristol Ridge | A12-9800, A10-9700, A10-9600P, FX-9800P, A10-8700P, A8-7680 | 1002:9870, 9874–9877 | gfx801 | DCE 11.0, 3 pipes | Display and Metal working (A8-7680, A10-9600P) |

Older GCN 2 APUs (Kaveri, Kabini, Beema/Mullins) are planned, in this kext and the same way: Apple's Polaris drivers
adapted with Lilu, without OpenCore Legacy Patcher or changes to the system. Every macOS release since Monterey still
has AMD's init code and firmware for these chips and a GFX7 shader compiler. Most of the display and accelerator
registers are at the same offsets as on Polaris. Nothing is implemented yet; the first step is a test machine that
boots macOS. See [docs/OLDER_APUS.md](OLDER_APUS.md).

**macOS:** Catalina through Sequoia work (see *macOS versions in detail* above); Tahoe works with glitches and isn't recommended yet
with 512 MB of graphics memory.
Excavator CPUs have AVX2, so Ventura and later run without CPU hacks (AMD_Vanilla patches are still needed).

**Why this family:** macOS never had drivers for these APUs, and removed its GCN 1–3 dGPU drivers in Ventura, but it
still ships Polaris (GFX8, DCE 11.2). Carrizo-class APUs are the closest to Polaris: the same GFX8 family (GCN 3 vs
Polaris's GCN 4, with nearly the same instruction set) and a close relative of its display engine (DCE 11.0 vs 11.2). Apple's still-shipping kexts are the base, and Apple's copy of AMD's CAIL init
library contains Carrizo and Stoney support (it's shared AMD code).

## Building

Requires macOS with the Xcode command-line tools:

```sh
bash scripts/bootstrap.sh   # fetches Lilu.kext (SDK) and MacKernelSDK
make DEBUG=1                # build/Debug/UnifiedRed.kext
make                        # build/Release/UnifiedRed.kext
```

No Mac? Push to GitHub: [`.github/workflows/build.yml`](../.github/workflows/build.yml) builds UnifiedRed (Debug and Release) and the
XHCIProbe diagnostic on a macOS runner, and uploads them with a debug `Lilu.kext` as one workflow artifact.
Development for this project is done entirely on Windows this way.

## Layout

```
UnifiedRed/
  kern_start.cpp   Lilu plugin configuration / entry point
  kern_cr.*        Driver logic: device detection, display and accelerator patches, tracing, black box
  kern_asic.hpp    Device IDs and register offsets (from Linux amdgpu headers)
  kern_vbios.*     VBIOS from the ACPI VFCT table → "ATY,bin_image" (read first by AMDSupport)
  kern_sigs.hpp    Byte signatures for the HWLibs functions on Sonoma and Ventura (stripped there)
  kern_platprobe.* Platform probe for early boot freezes (-crplatprobe, from KaberiRed)
  kern_info.c      kmod_info declaration
  Info.plist.in    Bundle template (filled in by the Makefile)
tools/XHCIProbe/   Diagnostic kext for that controller (state, interrupts, link states)
docs/
  ROADMAP.md               Phase plan
  TEST_MACHINES.md         Test hardware and the boot-by-boot bring-up log
  SLEEP.md                 Sleep and wake: what S3 resets, UnifiedRed's resume steps, open issues
  APPLE_KEXTS.md           Getting Apple's AMD kexts from a KDK on Windows, and what's inside them
  CARRIZO_VS_POLARIS.md    Where Linux amdgpu treats Carrizo differently from Polaris
  DCE11_REGISTER_DIFF.md   DCE 11.0 vs 11.2 display register diff (full data in docs/data/)
  OLDER_APUS.md            GCN 2 APUs (Kaveri, Kabini, Mullins): the plan and the measurements behind it
  PHASE0.md                Hardware / environment / reverse-engineering checklist
  opencore/                SSDTs and the USB map for the D509BA
  gcn2/                    From KaberiRed: Kabini vs Bonaire, Monterey's GCN 2 kexts, the Kabini test laptops
scripts/
  bootstrap.sh             Fetch Lilu + MacKernelSDK (macOS / CI)
  build_efi_d509ba.py      Build the D509BA's OpenCore EFI (and test variants)
  extract_kdk.py           Extract files from a KDK .dmg/.pkg without a Mac
  macho.py                 Minimal Mach-O reader (sections, symbols, disassembly)
  siggen.py                Signatures for HWLibs functions, checked against stripped builds (Sonoma)
  featmatch.py, addrsigs.py  Match functions across recompiled builds by their constants; signatures from those (Ventura)
  dce_regdiff.py           Diff two Linux DCE register header sets
  fetch_macos.py           Files from Apple's macOS installer over HTTP range requests (no Mac, no KDK)
  machotool.py, match_functions.py  Mach-O symbols/disassembly CLI; name functions in a stripped build
  dmpstore.py              Decode an NVRAM dump: CR-progress and AAPL,PanicInfo
  build_efi_hp.py          OpenCore EFI for the HP Kabini test laptops
  collect_linux_info*.sh   Reference data from a Linux live session (the _gcn2 one for Kabini/Kaveri)
```
