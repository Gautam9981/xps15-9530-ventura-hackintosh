# Ventura boot freeze on a Dell XPS 15 9530

I’m trying to get macOS Ventura 13.7.8 (22H730) to boot on a 2023 Dell XPS 15 9530. The laptop hard-freezes during verbose boot, and I’m looking for help narrowing down why.

The screen stops after:

```text
no external trust caches found (segment length is zero)
```

That may simply be the last line that made it to the screen, rather than the cause. Caps Lock responds for a short time, then stops. There’s no panic text.

## The machine

- Dell XPS 15 9530 (2023), BIOS 1.31
- Intel Core i7-13700H: 6 P-cores, 8 E-cores, 20 logical threads, Hyper-Threading enabled
- Intel Iris Xe iGPU at PCI 00:02.0 (8086:A7A0)
- NVIDIA RTX 4050 Max-Q at PCI 01:00.0 (10DE:28A1), ACPI path `\\_SB.PC00.PEG1.PEGP`
- Intel AX211; 1920×1200 built-in display
- OpenCore 1.0.8, booting from USB

## What I’ve seen so far

The boot log shows my injected ACPI tables (`ECUSBX`, `CpuPlugA`, and `DGPUOFF`) and says 19 AML tables loaded successfully. ACPICA prints several “Unsupported module-level executable opcode” warnings for 0x7A, 0x7B, and 0x70; those have been non-fatal in my testing, and there are no remaining `AE_NOT_FOUND` errors.

I also see:

```text
pci (build 08:15:00 Jul 15 2025), flags 0xc0080
```

AppleACPICPU enumerates ProcessorIds 0–19 as enabled, matching the laptop’s 20 logical CPUs. ProcessorIds 20–31 are disabled firmware padding entries with APIC ID 255.

I haven’t been able to collect an OpenCore log or a UEFI memory map yet. The config here is sanitized and is for review, not a ready-to-boot EFI: kext bundles and OpenCore binaries are not included.

## Current setup

The active SMBIOS is MacBookPro16,1. The public config has its SMBIOS serial, MLB, and UUID redacted; generate unique values locally before using it.

Enabled kexts and versions:

- Lilu 1.7.2
- WhateverXe 0.8.5
- VirtualSMC 1.3.8 and SMCBatteryManager 1.3.8
- CpuTopologyRebuild 2.0.2
- AMFIAnchor 0.1.2 and AMFIAnchorInjector 1.0.0
- NVMeFix 1.1.3
- VoodooI2C 2.9.1 and VoodooI2CHID 1.0
- VoodooPS2Controller 2.3.7
- IntelBTPatcher 2.4.0
- USBToolBox 1.2.0 and UTBMap 1.1

I’m not using WhateverGreen.

Relevant settings include `ProvideCurrentCpuInfo=true`, `AppleXcpmCfgLock=true`, `DisableIoMapper=true`, `DisableRtcChecksum=true`, and `XhciPortLimit=false`. The current MAT-related Booter settings are `EnableWriteUnprotector=false`, `SetupVirtualMap=false`, `RebuildAppleMemoryMap=true`, and `DevirtualiseMmio=true`. Other Booter settings are in the sanitized config.

## Tests I’ve already tried

These all left the freeze unchanged:

- CPUID spoof based on the XPS 13 Plus / i7-1360P project
- `ctrsmt=off`
- `cpus=1`
- Disabling CpuTopologyRebuild
- Disabling WhateverXe, AMFIAnchor, and AMFIAnchorInjector together
- Adding my custom dGPU-off SSDT (it loads, though I haven’t proven that its power-management method is effective at runtime)
- Changing `npci=0x2000` to `npci=0x3000`
- The current MAT-style Booter settings
- Adding ECAM base `0xC0000000` to MmioWhitelist

I also looked into AWAC/RTC and consider that a low priority: the legacy RTC is present, with one contiguous I/O resource at 0x70 of length 8. Linux reports `0xFF000000–0xFFFFFFFF` as a PNP0C02 flash window, and I haven’t found anything relevant at `0xF9000000`.

## ACPI and NVIDIA notes

The NVIDIA device is `\\_SB.PC00.PEG1.PEGP`, device ID `0x28A1`. Dell’s native ACPI includes `CKNG()`, `_PS0`, `_PS3`, `PGOF`, and a vendor `_DSM`; `CKNG()` identifies this GPU generation as 0x15. My custom SSDT follows Dell’s native power-management path and compiles and loads, but I haven’t confirmed its runtime effect.

## A reference I’ve been comparing against

The [XPS 13 Plus Iris Xe Tahoe project](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) is useful context for Raptor Lake hybrid CPUs, but it targets different hardware and Tahoe. Its documented E-core boot issue was on a 4P+8E i7-1360P. The project says that specific CPUID mismatch does not apply to 6P+8E CPUs like my i7-13700H, and my CPUID test did not change the freeze. I’m using it as a reference, not copying its EFI.

## What I’d appreciate help with

I suspect the freeze may involve early PCIe, resource, interrupt, or firmware initialization, but I don’t have evidence yet that identifies the subsystem. I’d appreciate a source-backed read of the available details and suggestions for the **single best next experiment**.

Please distinguish evidence from hypotheses, explain what each experiment would test, and tell me how to interpret either result. I’ve listed completed tests above so they aren’t suggested again. Please don’t recommend disabling PCIe devices blindly, removing NVMeFix, downgrading the BIOS, or using the nullmoth NVIDIA driver.
