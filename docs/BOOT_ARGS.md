# Boot arguments

All of UnifiedRed's boot arguments. You don't need any of them for a normal setup: every fix below is on by default,
and the README lists the few you might want. They're here for troubleshooting and development.

### Fixes (on by default; the flag turns one off)

| Argument | Turns off |
|---|---|
| `-crnovbios` | Injecting the VBIOS from the ACPI VFCT table as `ATY,bin_image` |
| `-crnopipes` | Limiting `AMD9500Controller` to the APU's 2–3 display pipes and line buffers |
| `-crnodiglimit` | Limiting it to 3 DIGs |
| `-crnoplllimit`, `-crnopllremap` | Limiting the PLL assigner to 2 PLLs / remapping Apple PLL 1 to `ATOM_PPLL0` |
| `-crnofblimit` | Limiting the framebuffer count to the display pipes (`CFG_FB_LIMIT`) |
| `-crnomcloc` | Forcing `CFG_NON_ZERO_MC_LOC` (VRAM base from `AtiAsicInfo::getFbLocationBase()`) |
| `-crnovramtest` | Reporting `ATIController::TestVRAM` as passed (the real result is still logged) |
| `-crnolbfix` | DCE 11.0's line-buffer size (0x6B0) in `LB_MEMORY_CTRL` instead of Apple's |
| `-crnoedppoweron` | The eDP panel POWER_ON transmitter action before Apple enables the eDP transmitter, and before the first AUX transaction after a wake |
| `-crnoassrsource` | When UnifiedRed enables ASSR in the eDP panel, don't also put the GPU's DP encoder in eDP panel mode (DP_DPHY_INTERNAL_CTRL = 1, as Linux DC does). The firmware sets it at boot; after a sleep it's 0 and the picture comes out as stripes |
| `-crnodispclk` | After a wake, don't set the display engine clock the way Linux's DC does on DCE 11.0 (VBIOS SetPixelClock with the DFS PLL and the VBIOS's default display clock; Apple's SetDCEClock path doesn't exist in these VBIOSes), so DPREFCLK and the DP DTO stay at their reset values |
| `-crnodppclk` | Don't send Apple's DP/eDP SetPixelClock calls to the VBIOS the way Linux's DC does (ucPpll = ATOM_PPLL_INVALID, no dividers, so the VBIOS programs the DP DTO); Apple passes its Polaris "no PLL" index 6, and after a sleep nothing set the DTO up, so a trained link stayed black |
| `-crnowakerestore` | Don't run Linux DC's resume steps after a wake: VBIOS EnableDispPowerGating INIT/DISABLE on both pipes, the VBIOS scratch and backlight PWM registers from before sleep, the eDP transmitter INIT with DC's parameters, the AUX engine reset |
| `-crwakeregrestore` | Experimental: after a wake, also copy the firmware's boot-time display registers back (display clocks and time bases, PLL bandgap, AUX pad calibration and PHY set-up, panel power pads, UNIPHY0 macro). Not what Linux does |
| `-crnoauxprobe` | Skip the diagnostic native AUX read of DPCD 0 (Linux DC's register sequence, bypassing the VBIOS AUX table) at boot and after a wake |
| `-crnosleeppause` | Keep reading GPU registers from UnifiedRed's watcher (disk log status, clock sampling, display checks, SMU mailbox) while the GPU sleeps; by default they pause from "will sleep" until the GPU is powered again, since a register read once Apple has powered the GPU down can stall the CPU |
| `-crnosleeppoweroff` | Don't power the eDP panel off before sleep (VBIOS POWER_OFF with the panel's parameters, right after Apple's DPCD 0x600 = 2), as Linux's DC does at suspend |
| `-crnowakefilter` | Don't cut the armed wake sources down at S3 entry. By default only the USB controllers, the lid and an ACPI power button (each by its `_PRW` GPE) stay armed, and PCIe WAKE# is off: macOS arms every `_PRW` device, and a PCIe port signalling as the machine goes down brought it straight back |
| `-crnowakeremap` | Leave the FCH's USB wake lines alone: by default the wake lines of FCH USB controllers that don't exist (SciMap sources 25 and 26 on Stoney) are moved off the shared USB GPE at S3 entry, since one of them fired as the machine went down |
| `-crnoehcid2` | Let the FCH EHCI (`1022:7908`) sleep in D3: by default it sleeps in D2, since AMD's EHCI doesn't signal PME properly from D3 (Linux works around the same erratum) |
| `-crnobacklight` | Brightness: don't complete AppleBacklight's panel set-up. On Monterey and later its `AppleIntelPanel::setDisplay` matches the panel to the `Default` entry, then fails storing the match and returns false, so the panel gets no `brightness` parameter (no slider, no keys); UnifiedRed stores it and reports success. Also stops it giving the panel driver a `Default` entry when it has none |
| `-crnoblupdate` | Brightness: don't latch the backlight PWM after Apple's VBIOS brightness call. DCE 11 double-buffers `BL_PWM_CNTL` behind `BL_PWM_GRP1_REG_LOCK`; the VBIOS changes the duty but nothing applies it, so the screen kept its brightness. UnifiedRed locks, rewrites, unlocks and waits, as Linux DC's `driver_set_backlight` does |
| `-crnodevinfo` | Don't record the iGPU as the built-in GPU in Lilu's shared `DeviceInfo`. Lilu recognises an AMD iGPU by its `device-id` property, which the Polaris spoof changes, so plugins looking for the built-in panel through it (BrightnessKeys: the brightness keys' ACPI notifications) found nothing |
| `-crnomacgpu` | HDMI: leave AGDP's board-id lookup and the iGPU's properties alone. By default AGDP's `board-id` is read as `board-ix`, so it uses its `Default` policy instead of the SMBIOS model's (which kept the external port's framebuffer from getting a display), and the iGPU gets `built-in` and `AAPL,slot-name` like a Mac's own GPU. The same idea as WhateverGreen's `agdpmod=pikera` |
| `-crnoddcfix` | HDMI: don't add the hardware I2C engine bit to DDC connectors' sense ids. Apple's `AtiBiosParser1` (ATOM object table rev 1.x, as on these APUs) reports the DDC line as line + 1 without bit `0x10`, and `BaffinHwI2cProxy` only uses the hardware I2C engine for `0x10 \| line`, so the EDID read never ran |
| `-crnoddcprep` | HDMI: don't set the DDC line up for the hardware I2C engine before Apple's EDID read (`DC_I2C_DDCn_SPEED`/`SETUP` and the `DC_GPIO_DDCn` mask, as Linux DC does); without it the read timed out |
| `-crnotmdsfix` | HDMI: leave Apple's TMDS (HDMI/DVI) transmitter and pixel clock calls as they are. UnifiedRed builds them as Linux DC does: the PHY clocked from the PLL the pixel clock actually went to (UnifiedRed remaps Apple's P2PLL to PPLL0, which DCE 11.0 uses), the HDMI connector object, not coherent, and the stream's encoder mode in SetPixelClock. Calls for the eDP panel aren't touched |
| `-crnobootdisp` | HDMI: don't run the display set-up Linux DC's `init_hw` does at boot and before each display enable: the VBIOS EnableDispPowerGating INIT/DISABLE on both pipes and the display engine clock (FirmwareInfo's default, 847 MHz on the A9-9425, through SetPixelClock's DFS). Apple sets that clock through SetDCEClock, which these VBIOSes don't have, so it stayed at the 100 MHz the firmware left: enough for the panel, not for 1080p, and the HDMI monitor stayed black |
| `-crnohpdfix` | HDMI: don't correct a hot-plug pin left waiting for the wrong edge. Each HPD pin interrupts only on connect or only on disconnect (`DC_HPD_INT_POLARITY`), and the driver has to flip it after each event, as Linux does; Apple's sometimes didn't after an unplug, so the next plug-in went unnoticed (Dell 3475). UnifiedRed checks the pins every 0.5 s and flips one that has been waiting for the state it's already in for 1 s |
| `-crnoehciwakefix` | At S3 entry, don't clear the FCH USB 2 hub's wake on connect, disconnect and over-current (EHCI config 0x84 bits 23:21; wake on a device's remote wake stays) or a stale EHCI PME_Status. With them set, the machine woke ~1 s after every S3 entry |
| `-crtps1restore` | Experimental: after a wake, copy LVTMA_PWRSEQ_CNTL, the UNIPHY link controls, TMDP_REG3/5 and DIG_FE_CNTL from the boot's link training (TPS1) back just before Apple's training. A boot-time copy, not what Linux does |
| `-crtmdprestore` | Experimental: after a wake, copy the UNIPHY macro registers' boot values back right after Apple's eDP transmitter ENABLE. A boot-time copy, not what Linux does |
| `-crnowakepowercycle` | After a wake, don't power-cycle the eDP panel the way Linux's DC does (VBIOS POWER_OFF and POWER_ON with the panel's transmitter parameters, 500 ms apart, then wait for HPD); use the all-zero POWER_ON instead |
| `-crnodcaux` | After a wake, don't prepare each VBIOS AUX transfer the way Linux's DC does (clear the AUX pads' calibration errors, force a recalibration, acknowledge the last transfer; once: receive window 1, LS reads off) |
| `-crauxhpd` | Experimental: put the HPD_ID learned from working AUX calls into byte 8 of Apple's VBIOS AUX parameters (put back after each call). Off by default: that byte is Apple's own DPCD address, and AUX works at boot whatever it holds |
| `-crnodpextclk` | Switching the DP PHY to the external reference clock (`DIG1TransmitterControl`) |
| `-crnolanecap` | Capping DP training at the lane count the firmware used for the eDP link |
| `-crnobpccap` | Capping the DP colour depth at the firmware's (encoder `ucBitPerColor`, `DP_PIXEL_FORMAT`) |
| `-crnoassr` | Re-enabling eDP ASSR in the panel (DPCD 0x10A) when Apple sets up the link |
| `-crnoihfix` | Mirroring Apple's IH interrupt enable (Tonga `IH_RB_CNTL.ENABLE_INTR`) into Carrizo/Stoney's `IH_CNTL` |
| `-crnoloadctl` | Setting `LoadAMDSupport` / `LoadController` on the iGPU when the graphics policy hasn't (needed for the controller to match) |
| `-crnoaccel` | The acceleration stack (AMDRadeonX4000, HWServices/CAIL); otherwise UnifiedRed requests it once the display is up |
| `-crnosdmafix` | Stoney: releasing Apple's second sDMA engine and starting sDMA0 alone |
| `-crnoppdummy` | Stoney/Carrizo: don't set `PP_PhmUseDummyBackEnd` (PowerPlay has no back end for these APUs; without the Dummy one, `initializePowerPlay` fails and the accelerator never powers up); also turns PowerPlay off |
| `-crnosoftpptable` | Stoney/Carrizo: don't hand PowerPlay the VBIOS's PowerPlayInfo table as `PP_PhmSoftPowerPlayTable` (HWLibs' own VBIOS lookup appears to fail on the APU, and PowerPlay then fails to initialise) |
| `-crnodirectucode` | Stoney/Carrizo: leave CAIL's `DisableCailLoadUcode` on (the default). UnifiedRed clears it so CAIL reserves its micro-engine VRAM block, which the SMU microcode loader extends and uses; with the flag on, nothing loads the microcode and the accelerator's power-up waits forever |
| `-crvideo` | Video (in development): have the SMU power UVD and VCE up with CAIL's UVD power gating off and route AppleGVA to the AMD decoder. On its own it refuses UVD and VCE sessions, so video stays in software; add `-crvce` and/or `-cruvd` to let sessions through |
| `-cruvd` | With `-crvideo`: let UVD (hardware decode) sessions through. **Not ready:** frames decode with glitches (see [VIDEO.md](VIDEO.md)); for development only |
| `-cruvdhevc` | With `-crvideo`: keep HEVC decode published to AppleGVA (withdrawn by default; Stoney can't decode the 10-bit aerial wallpapers) |
| `-crvce` | With `-crvideo`: let VCE (hardware encode) sessions through. Works in current builds on Stoney and Carrizo (screen recording, FaceTime-style encoding); off by default while it's tested |
| `-cruvdpanic` | With `-crvideo -cruvd`: panic with the black-box report 20 s after the first UVD session if its firmware hasn't reported |
| `-crnogva` | With `-crvideo`: leave AppleGVA's decoder choice alone (no `hwgva-id` board-id redirect) |
| `-crnosrcfix` | Don't apply the shader fix to the source of Metal's SDMA re-uploads (fixed shaders can then revert for some frames) |
| `-crnosdmawatch` | Don't read SDMA submissions at all (also turns the source fix off) |
| `-crnovmmcheck` | Leave Apple's `AMDHWVMM::endVMPTUpdate` in place (UnifiedRed's copy panics with the black-box report when the GPU's page-table updater has no SDMA channel, instead of an Apple page fault without one) |
| `-crmm` | Also power up the accelerator's UVD, VCE and SAMU engines. On the APU those blocks stay power-gated without a real PowerPlay back end, and programming them can hang the bus, so by default their power-up is skipped (the engines themselves stay) |
| `-crnosmuload` | Stoney: don't have the SMU load the RLC/CP/SDMA microcode (UnifiedRed builds the SMU's task table in VRAM from the images in HWLibs, as Linux `smu8_smumgr` does); direct register loading alone doesn't work on these APUs |
| `-crnoihmove` | With the accelerator: leave the interrupt ring in system memory, where the GPU can no longer reach it once VRAM is moved to GPU address 0 (an interrupt storm, and the accelerator's work never completes) |
| `-crnohwinfofix` | Don't fill the zero clocks (no memory clock on an APU, none from the Dummy PowerPlay back end) in the hardware info the Metal driver asks for; without them every Metal device creation fails |
| `-crnohwinfospoof` | Let the Metal driver's hardware info carry the real device ID (read from config space) instead of the spoofed Polaris one |
| `-crnosmureload` | Don't have the SMU reload the CP microcode when Apple's GPU hang recovery re-initialises the graphics engine (the reset wipes it, and direct loading doesn't work on Stoney) |
| `-crnoflipkick` | Don't deliver a display flip's completion when it has been missing for 250 ms (otherwise a lost completion freezes the screen while macOS keeps running) |
| `-cracceldefer` | Hold the accelerator stack back until the display controller has finished setting up, then re-match it (experimental; off by default) |
| `-crnoautopanic` | Don't panic with the black-box report when the accelerator hasn't loaded the GPU microcode by 120 s |
| `-crnohwlibswire` | Don't lock HWLibs' code in memory before patching it (some boots its patched code reverted to Apple's original before CAIL ran) |
| `-crnohwlibsrepatch` | Don't re-apply the HWLibs patches when they're found missing at `AMDHardware::setupCAIL` (only report it) |
| `-crnorbplusfix` | Stoney: don't turn RB+ blend optimisations off in the GPU's clear-state defaults (`SX_BLEND_OPT_CONTROL`). Stoney is the only GFX8 chip with RB+; Apple's Polaris Metal driver never programs its registers, so they keep whatever the clear state sets (only recorded then) |
| `-crnoscpatch` | Don't patch Apple's Metal shader compiler (`libSC.dylib`, in `MTLCompilerService`) to use its Stoney back end (`SCGfx81Info`, instruction set 0x1E) instead of the generic GFX 8.0 one it picks for every chip the Metal driver reports as VI |
| `-crnosmallprim` | Let Apple's Metal driver enable the small-primitive filter (`PA_SU_SMALL_PRIM_FILTER_CNTL`), a Polaris feature Stoney doesn't get from Mesa |
| `-crnowalkfence` | Keep the Metal driver's `PA_SC_MODE_CNTL_1` walk fence size 3 (Mesa uses 2 on 2-pipe chips such as Stoney) |
| `-crdcc` | Let Apple's Metal driver give textures delta colour compression (DCC); by default UnifiedRed turns it off |
| `-crnointerpfix` | Don't rewrite pixel shaders whose `v_interp_p1_f32` writes the VGPR it reads (wrong on Stoney's 16-bank LDS; Apple's compiler emits it) |
| `-crnointerpsubmit` | Run the interpolation fix once a second from a thread instead of at every submission (content drawn before it gets to a shader stays wrong; no VGPR raises) |
| `-crnointerpbump` | Don't give a shader more VGPRs when it has no free register for the fix (those hazards are left alone) |
| `-crnostallpanic` | Don't panic with the black-box report when the GPU stops executing commands for 10 s |
| `-crats` | Let CAIL turn on the iGPU's PCIe ATS, PRI and PASID capabilities (IOMMUv2 features; macOS has no AMD IOMMU driver to answer them), which UnifiedRed otherwise leaves off |
| `-crnoarbfix` | Leave Apple's Polaris memory-arbiter tweak (`MC_ARB_MISC2` `SEQ_RDY_POP_IDLE` / `POP_IDLE_REPLAY`) in `AMDBaffinHardware::powerUp`; on the APU the arbiter is shared with the CPU |
| `-crnorlcreset`, `-crrlcreset` | With direct microcode loading: when CAIL halts the RLC to load its microcode, `-crnorlcreset` leaves coarse-grain clock gating and power gating alone (otherwise both are turned off); `-crrlcreset` also soft-resets the RLC again (CAIL already does, before its RLC set-up) |
| `-crgating` | Keep CAIL's clock/power-gating settings: when the RLC starts (otherwise MGCG overrides forced, CP/RLC memory light sleep and CP power gating off) and after start-up (otherwise `Cail_Stoney_EnablePowerGating`, `Stoney_UpdateGfxPowerGating` and `Stoney_EnableCpPowerGating` do nothing). With CAIL's power gating the GPU hangs after idling |
| `-crnofbreloc` | With acceleration: leave the carve-out's GPU address window where the firmware put it (`0xF4_0000_0000` on the D509BA) instead of moving it to 0. Apple's accelerator assumes VRAM at GPU address 0; elsewhere its "VRAM" accesses land in physical RAM |
| `-crnopp`, `-crpp` | Force PowerPlay off / on. By default it is on with acceleration and the Dummy back end, and off otherwise (`CFG_NO_PP`; without PowerPlay the accelerator never powers up its engines) |
| `-crnocapsfix` | Stoney: 1 shader engine and the CAIL-reported CU count instead of Polaris 11's 2 SE / 8 CUs |
| `-crnovmfix` | Converting local GPU page-table entries to the carve-out's physical address (`MC_VM_FB_OFFSET << 22`) |

### HDMI

External HDMI works on the D509BA and the Dell Inspiron 3475 (Tahoe), 2026-11-06: detection, EDID, a picture at boot
and on hot-plug, and the desktop moving back to the panel on unplug. No boot arguments needed. Each step that was
missing, in the order they were found (each has its own off switch above):

1. **Port policy:** AGDP, Apple's graphics policy, looks the SMBIOS model up and applies its port policy, which keeps
   the external port off. UnifiedRed makes it use its `Default` policy (`-crnomacgpu`).
2. **DDC (EDID):** Apple's ATOM parser for these VBIOSes reports the DDC line without the hardware I2C engine bit, so
   no EDID was read (`-crnoddcfix`), and the DDC pads need setting up for the engine first, as Linux DC does
   (`-crnoddcprep`).
3. **TMDS transmitter:** Apple's calls clocked the PHY from a PLL DCE 11.0 doesn't use and set the wrong connector and
   encoder mode; UnifiedRed builds them as Linux DC does (`-crnotmdsfix`).
4. **Display engine clock and power gating:** with all of that, the monitor woke but stayed black: the display engine
   clock was still the firmware's 100 MHz, too slow for 1080p, and Apple has no way to set it on these VBIOSes (no
   SetDCEClock). HDMI first worked after a wake, whose restore sets the clock; UnifiedRed now does the same at boot and
   before every display enable (`-crnobootdisp`).
5. **Replug:** on the Dell, after an unplug Apple's driver sometimes left the hot-plug pin waiting for another unplug,
   so plugging back in did nothing; UnifiedRed points the pin at the next plug-in, as Linux does (`-crnohpdfix`).

Still to do: HDMI audio, and DisplayPort outputs on machines that have them.

### Diagnostics and experiments

| Argument | Effect |
|---|---|
| `-croff` | Disable the kext |
| `-crdbg` | Debug logging (DEBUG build) |
| `-crbeta` | Allow loading on macOS versions newer than Tahoe |
| `crpanicat=N` | Panic on purpose N s after the controller loads, with the black-box report (see the README's *Reporting problems*) |
| `-crdisplaydiag` | Keep the display sections (VBIOS calls, DPCD, register diff, pixels) in the black box on accelerated boots |
| `-crplatprobe` | Platform probe (from KaberiRed): every 250 ms prints the TSC/HPET/PM-timer drift, local APIC, ACPI and I/O APIC state, for early whole-machine freezes (the Kabini laptops). Read-only; the I/O ports are the HP test laptops' ([gcn2/TEST_MACHINES.md](gcn2/TEST_MACHINES.md)). `crprobepanic=N` panics from the probe at N s |
| `crsmustep=N` | Stop the SMU microcode load after step N (1 region written … 7 RLC started) and panic with the report |
| `crstopat=<stage>[#n]` | Stop on entering a traced stage (its n-th call) and panic with the report, e.g. `crstopat=pm4.start` |
| `-crnohwlibsprobe` | Skip the test write into HWLibs' code at `setupCAIL` (used to check whether patches can land) |
| `-crnotrace` | No bring-up stage tracing |
| `-crnowatch`, `-crnowatchdog` | No periodic watcher output / no watchdog panic for a traced call that hangs |
| `-crbreadcrumb` | Write the latest trace progress to the NVRAM variable `CR-progress` during start-up (for boots that end in a hard reset, where no panic report is written; it stops once Metal is drawing). Off by default since 0.1.0: each write is a forced flash write |
| `-crnoreglog`, `-crreglogall`, `-crreglogintsoff` | No register logging / log every access from probe / print interrupts-off lines directly |
| `-crnoatomlog` | Don't record VBIOS command-table calls for the black box |
| `-crnommio` | Skip the MMIO register probe |
| `-crnopcitrace` | Don't trace the iGPU's PCI power states and config-space writes |
| `-crkeepgpuon` | Refuse PCI power-down of the iGPU |
| `-crpipeguard` | Drop writes to, and read 0 from, display-pipe register blocks the APU doesn't have |
| `-crnoctl` | Keep `AMD9500Controller` from matching |
| `-crnoagpm`, `-crnoagdp` | Keep AGPM / AGDP (Apple's GPU power management / graphics policy) off |
| `-crnoints`, `-crnoih`, `-crnostormbreak` | Don't install display interrupts / keep the IH ring disabled / no IH storm breaker (it only trips when the handler is flooded with no new ring entries) |
| `-crnovramwrite` | Skip `ATIController::TestVRAM` entirely |
| `-crstutter`, `-crfeds`, `-crfbwrklp` | Keep Apple's `CFG_USE_STUTTER` / `CFG_USE_FEDS` / `CFG_USE_FBWRKLP` (forced off by default) |
| `-crnoaudio`, `-crnotcon` | Force `CFG_NO_AUDIO` on / `CFG_USE_TCON` off |
| `-crrestore` | Write the firmware's boot values back into pipe 0's processing chain and hold them (display bisect) |
| `-crnosclkdpm` | Don't start the SMU's graphics clock scaling |
| `crsclkmin=N`, `crsclkmax=N` | The lowest and highest clock level (defaults: level 2, 400 MHz, and the top level; on the A9-9425 levels 0–7 are 200–900 MHz) |
| `-crnoclkread` | Don't read the SMU's clock table into the report |
| `-crnodisklog` | Don't write the per-boot log `/private/var/log/UnifiedRed-<time>.log` (GPU, SMU and clock state every second, SMU messages, draw census, black-box reports; written straight to disk, so it survives a freeze) |
| `-crnocensus` | Don't record each distinct draw set-up in the disk log |
| `-crnomodel` | Leave the iGPU's `model` alone (by default it is named from the CPU brand string, e.g. "AMD Radeon R5 Graphics", or a `model` from DeviceProperties is kept) |
| `-crwakemark` | Keep the sleep and wake events in the NVRAM variable `CR-wake`, from "will sleep" until 30 s after the wake, with the CPU's sleep and resume (`IOCPUSleepKernel`) and the power manager's phases (`IOPMrootDomain::tracePoint`). For a wake that leaves nothing in the disk log; forced flash writes, at most 100 per sleep. See [SLEEP.md](SLEEP.md) |
| `-crehcidiag` | Test: the FCH EHCI controller (EHC1) right before S3 and right after the firmware returns: PCI PMCSR (PME_Status, PME_En, D-state) and USBCMD/USBSTS/PORTSC, in the disk log ("EHC1 before S3 ...") and the EHCI's hub and S-state configuration |
| `-crcapsprobe` | Test: the Caps Lock LED, set through the keyboard controller, shows how far a wake gets: blinks 1 s going to sleep; on in the wake trampoline (the first macOS code after the firmware); one off-and-on flash per resume step in `acpi_sleep_kernel` (the disk log names them at boot); on 3 s once `acpi_sleep_kernel` returns; off once `IOCPUSleepKernel` has started the CPUs. See [SLEEP.md](SLEEP.md) |
| `-crwakememcheck` | Test, with `-crcapsprobe`: checksums the memory the early wake code reads just before S3 and checks it again in the trampoline; the Caps Lock LED goes off if it all matches, or blinks the number of the group that changed. See [SLEEP.md](SLEEP.md) |
| `-crnosleepflush` | No cache flush before S3 (otherwise `pal_machine_sleep`, where Apple's ACPI code would flush, runs `wbinvd`: without it the CPU state saved for the wake can be lost, see [SLEEP.md](SLEEP.md)) |
| `-crtscsync` | Test: after the wake starts the other CPUs, move any CPU whose TSC is behind forward to the highest one (all CPUs read it together), and measure the difference once at boot. Logged as "TSC ..." in the disk log. See [SLEEP.md](SLEEP.md) |
| `-crnowakepanic` | No wake watchdogs (otherwise a wake that doesn't complete panics with the black-box report, so it lands in NVRAM) |
| `-crpreemptcheck` | Check work loop event sources, interest handlers and the IH handler for leaked preemption disables, and panic naming the one that leaks (instead of a later "thread_invoke: preemption_level" panic with no culprit). Off by default since 0.1.0 |
