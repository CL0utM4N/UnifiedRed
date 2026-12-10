# UnifiedRed

Graphics acceleration for AMD's pre-Ryzen APUs (Stoney Ridge, Carrizo, Bristol Ridge) on macOS hackintoshes, with
the older GCN 2 APUs (Kaveri, Kabini, Mullins) in progress.

UnifiedRed is a [Lilu](https://github.com/acidanthera/Lilu) plugin. It adapts Apple's own Polaris graphics drivers to
these APUs, the same idea NootedRed uses for Vega iGPUs. macOS has never supported these chips, so without it you only
get the firmware framebuffer: no acceleration, no brightness, no external displays.

> **Experimental.** Pre-releases (latest **0.3.0**) are on the [Releases](https://github.com/CL0utM4N/UnifiedRed/releases)
> page. Expect the odd kernel panic or black screen, and don't run it on a machine you depend on.

*Formerly CarrizoRed.* Upgrading from CarrizoRed? See [Updating from CarrizoRed](#updating-from-carrizored).

## What works

| | |
|---|---|
| Built-in display | Works: Apple's display driver drives the panel |
| Metal acceleration | Works: the desktop, apps, vibrancy, icons and the Dock draw through the GPU |
| GPU clock scaling | Works: 400 MHz idle, up to the chip's top clock under load |
| Brightness | Works: slider and keys (needs `SSDT-PNLF` and BrightnessKeys, see setup) |
| HDMI | Works: detection, hot-plug and unplug (1080p60 tested). DisplayPort untested |
| Sleep and wake | Works on the test machines (needs FCHXHCIFix's `SSDT-FCHSLEEP`) |
| Video encode (VCE) | Works in current development builds, opt-in; not in a release yet |
| Video decode (UVD) | Not yet: video plays in software |
| HDMI audio | Not yet |

## Supported hardware

| APU family | Examples | Status |
|---|---|---|
| Stoney Ridge | A9-9410/9420/9425, A6-9220/9225, A4-9120, E2-9000/9010 | Works |
| Carrizo / Bristol Ridge | A8-7680, A10-9600P, A12-9800, A10-8700P, FX-8800P | Works (fewer machines tested) |
| Kaveri, Kabini, Mullins (GCN 2) | A8-7600, A6-7400K, A4-5000 | In progress: display works on Kaveri (see below) |

### Older APUs (GCN 2): in progress

Support for AMD's GCN 2 APUs (Kaveri, Kabini/Beema, Mullins) is being added to UnifiedRed, the same way: Apple's
Polaris drivers adapted with Lilu, no OpenCore Legacy Patcher and no changes to macOS. Current macOS still ships AMD's
init code, firmware and a shader compiler for these chips.

- **Kaveri (A6-7400K desktop):** **the display works** on Monterey through Apple's Polaris display driver, with
  UnifiedRed translating its DCE 11.2 register layout to Kaveri's DCE 8. Acceleration is next.
- **Kabini / Mullins:** not booting macOS yet on the test laptops. The blocker is the CPU side (Jaguar/Puma cores),
  not the GPU.

Details, measurements and the plan are in [docs/OLDER_APUS.md](docs/OLDER_APUS.md).

**Graphics memory:** the firmware must give the GPU (UMA frame buffer / carve-out) **at least 512 MB**, which is the
usual default. Machines with less, such as the Acer Aspire 3 A314-41 with 80 MB, boot to a black screen for now
([issue #4](https://github.com/CL0utM4N/UnifiedRed/issues/4)).

**Tested machines:**

| Machine | APU | macOS |
|---|---|---|
| ASUS VivoBook 15 D509BA | A9-9425 (Stoney) | Catalina – Sequoia |
| Dell Inspiron 3475 (all-in-one) | A6-9225 (Stoney) | Ventura, Tahoe |
| Acer Aspire E5-523 | E2-9010 (Stoney) | Ventura |
| HP 17-ak0xx | A6-9220 (Stoney) | Ventura |
| ASUS X555B | A9-9410 (Stoney) | Sequoia |
| MSI A78M-E35 V2 desktop | A8-7680 (Carrizo) | Monterey |
| A10-9600P laptop ([report](https://www.reddit.com/r/hackintosh/comments/1xvfyk1/unifiedred_on_amd_a109600p_bristol_ridge_and/)) | A10-9600P (Bristol Ridge) | Sequoia |

## macOS versions

| macOS | |
|---|---|
| Catalina 10.15 – Sequoia 15 | Works. **Sequoia is recommended** |
| Tahoe 26 | Works with graphical glitches; not recommended yet (it needs more than 512 MB of graphics memory) |

These CPUs (Excavator) have AVX2, so Ventura and later need no CPU workarounds beyond the usual AMD_Vanilla patches.

## Setup

This assumes you already have a working OpenCore setup for your machine, following the
[Dortania guide](https://dortania.github.io/OpenCore-Install-Guide/) for AMD (AMD_Vanilla patches included).

### 1. Add the kexts

1. Download `UnifiedRed-<version>-Release.zip` from [Releases](https://github.com/CL0utM4N/UnifiedRed/releases), and
   [Lilu](https://github.com/acidanthera/Lilu/releases) 1.7.2 or later.
2. Put `Lilu.kext` and `UnifiedRed.kext` in `EFI/OC/Kexts`.
3. Add both to `config.plist` → Kernel → Add, **Lilu first**.

### 2. Make Apple's driver match the iGPU

Apple's driver only loads for its own Polaris GPUs, so the iGPU has to present a Polaris device ID. In `config.plist`
→ DeviceProperties → Add, add an entry for the iGPU:

| Key | Type | Value |
|---|---|---|
| `device-id` | Data | `EF670000` |

The entry's name is the iGPU's PCI path: `PciRoot(0x0)/Pci(0x1,0x0)` on most machines, but `PciRoot(0x1)/Pci(0x1,0x0)` on
some (the Dell Inspiron 3475, for one). **If the path is wrong, OpenCore skips the entry silently and acceleration never
loads**, so check yours:

- **In macOS:** run [gfxutil](https://github.com/acidanthera/gfxutil) `-f VGA` (or `-f GFX0`). It prints the exact
  path to use.
- **Before macOS is installed:** boot a Linux live USB and run `cat /sys/bus/acpi/devices/PNP0A08:00/uid`. `0` means
  `PciRoot(0x0)`, `1` means `PciRoot(0x1)`.

### 3. USB (before you install macOS)

The APUs' USB 3 controller barely works under macOS (installing from a USB stick can take most of a day). Add
[FCHXHCIFix](https://github.com/CL0utM4N/FCHXHCIFix) to the EFI before installing. For sleep, also add its
`SSDT-FCHSLEEP`. Its README explains both.

### 4. Brightness (laptops and all-in-ones)

1. Add `SSDT-PNLF.aml` (attached to each release) to `EFI/OC/ACPI` and to `config.plist` → ACPI → Add.
2. Add [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys/releases) to Kernel → Add, after Lilu.

Without them there's no brightness control, and closing the lid on AC doesn't sleep the machine.

### 5. Boot arguments

None are required. For the first boots, `-v keepsyms=1 debug=0x100` helps: it shows the boot text and keeps a panic on
screen instead of rebooting.

| Argument | When to use it |
|---|---|
| `-crnoaccel` | Display only, no acceleration. Try this first if you get a black screen |
| `-croff` | Disable UnifiedRed entirely |
| `-crvideo -crvce` | Try hardware video encoding (development builds) |

Every other argument, mostly for troubleshooting, is in [docs/BOOT_ARGS.md](docs/BOOT_ARGS.md).

### 6. Check that it worked

- About This Mac names your Radeon (for example "AMD Radeon R5 Graphics") instead of showing "7 MB" of graphics.
- A log file appears at `/private/var/log/UnifiedRed-<time>.log` after each boot.
- If neither happens, the device ID entry didn't apply. Run
  `ioreg -lw0 -r -c IOPCIDevice | grep '"device-id" = <ef670000>'`: no output means the PCI path in step 2 is wrong.

For a complete working EFI to compare with, `scripts/build_efi_d509ba.py` builds the one used on the ASUS D509BA.

## Updating from CarrizoRed

1. Delete `CarrizoRed.kext` from `EFI/OC/Kexts` and add `UnifiedRed.kext`. Never load both.
2. In `config.plist` → Kernel → Add, change that entry's `BundlePath` to `UnifiedRed.kext` and its `ExecutablePath` to
   `Contents/MacOS/UnifiedRed`.

Boot arguments keep their `-cr…` names.

## Reporting problems

Open an [issue](https://github.com/CL0utM4N/UnifiedRed/issues) with your machine model, APU, macOS version, and:

- **The log:** `/private/var/log/UnifiedRed-<time>.log` from the boot that went wrong. It's written straight to disk,
  so it survives freezes. The Debug build (from the
  [CI builds](https://github.com/CL0utM4N/UnifiedRed/actions)) logs more.
- **After a panic:** the panic report from the next boot (Console → Crash Reports, or `/Library/Logs/DiagnosticReports`).
- **A black screen with no panic:** boot with `crpanicat=60`. UnifiedRed then panics on purpose 60 s in, with a
  "black box" report of the GPU's state, which you can read after the next boot.

## Known limitations

- **Less than 512 MB of graphics memory:** black screen ([issue #4](https://github.com/CL0utM4N/UnifiedRed/issues/4)).
- **Tahoe:** graphical glitches; Apple's driver runs out of the 512 MB.
- **Hardware video decoding:** not ready; video plays in software.
- **HDMI audio:** not done.
- **A warm restart** occasionally leaves the GPU unresponsive. Shut down fully instead.

## More information

- [docs/TECHNICAL.md](docs/TECHNICAL.md): how it works, per-version details, development status, building from source
- [docs/BOOT_ARGS.md](docs/BOOT_ARGS.md): every boot argument
- [docs/SLEEP.md](docs/SLEEP.md), [docs/VIDEO.md](docs/VIDEO.md): sleep and video in depth
- [docs/TEST_MACHINES.md](docs/TEST_MACHINES.md): the test machines and the bring-up log

## Credits

- acidanthera for Lilu, WhateverGreen, OpenCore and MacKernelSDK
- The Linux `amdgpu` developers: the primary hardware reference
- ChefKiss / NootInc for proving the approach with NootedRed and exploring it with LegacyRed
- The VoodooI2C team (AMD I²C/GPIO support) and the Dortania guides

## License

BSD-3-Clause, see [LICENSE](LICENSE). UnifiedRed builds on Lilu (BSD-3-Clause) and uses register definitions and
behaviour documented in Linux `amdgpu` (MIT). No code from NootedRed, LegacyRed or other projects under restrictive
licences is used, and no Apple binaries are included. The optional Stoney UVD firmware in `firmware/` is AMD's, under
its own licence (`firmware/LICENSE.amdgpu`).
