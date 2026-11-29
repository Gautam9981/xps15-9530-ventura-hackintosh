# Ventura boot freeze on a Dell XPS 15 9530

I’m trying to get Ventura to boot on my 2023 Dell XPS 15 9530. It hard-freezes during verbose boot, and I’d appreciate help narrowing down the cause.

## Hardware and OS

- Dell XPS 15 9530 (2023), BIOS 1.31
- Intel Core i7-13700H: 6 P-cores, 8 E-cores, 20 logical threads, Hyper-Threading enabled
- Intel Iris Xe iGPU: PCI 00:02.0, device ID 8086:A7A0
- NVIDIA RTX 4050 Max-Q: PCI 01:00.0, device ID 10DE:28A1, ACPI path `\_SB.PC00.PEG1.PEGP`
- Intel AX211 and 1920×1200 built-in display
- macOS Ventura 13.7.8, build 22H730
- OpenCore 1.0.8, booting from USB

## Freeze

- The last visible line is:
  ```text
  no external trust caches found (segment length is zero)
  ```
- The laptop hard-freezes without panic text.
- Caps Lock responds briefly, then stops.
- I don’t assume the last printed line is the cause.

## Boot observations

- ACPI injection log shows `ECUSBX`, `CpuPlugA`, and `DGPUOFF`; 19 AML tables loaded successfully.
- ACPICA reports unsupported module-level opcodes 0x7A, 0x7B, and 0x70. These have been non-fatal in my testing; no `AE_NOT_FOUND` errors remain.
- The log prints `pci (build 08:15:00 Jul 15 2025), flags 0xc0080`.
- AppleACPICPU enables ProcessorIds 0–19, matching the 20 logical CPUs. ProcessorIds 20–31 are disabled firmware padding entries with APIC ID 255.
- I have not collected an OpenCore log or UEFI memory map.

## EFI notes

- The public config at `EFI/OC/config.plist` has the SMBIOS serial, MLB, and UUID redacted. It is for review, not a ready-to-boot EFI; kext bundles and OpenCore binaries are omitted.
- Generate unique SMBIOS values locally before using the config.
- SMBIOS product: `MacBookPro16,1`.
- I’m not using WhateverGreen.
- Enabled kexts and versions:
  - Lilu 1.7.2
  - WhateverXe 0.8.5
  - VirtualSMC 1.3.8
  - SMCBatteryManager 1.3.8
  - CpuTopologyRebuild 2.0.2
  - AMFIAnchor 0.1.2
  - AMFIAnchorInjector 1.0.0
  - NVMeFix 1.1.3
  - VoodooI2C 2.9.1
  - VoodooI2CHID 1.0
  - VoodooPS2Controller 2.3.7
  - IntelBTPatcher 2.4.0
  - USBToolBox 1.2.0
  - UTBMap 1.1
- Relevant Kernel settings:
  - `ProvideCurrentCpuInfo=true`
  - `AppleXcpmCfgLock=true`
  - `DisableIoMapper=true`
  - `DisableRtcChecksum=true`
  - `XhciPortLimit=false`
- Current MAT-related Booter settings:
  - `EnableWriteUnprotector=false`
  - `SetupVirtualMap=false`
  - `RebuildAppleMemoryMap=true`
  - `DevirtualiseMmio=true`
- Other current settings are in the sanitized config.

## Tests already tried

Each test below left the freeze unchanged:

- CPUID spoof based on the XPS 13 Plus / i7-1360P project
- `ctrsmt=off`
- `cpus=1`
- CpuTopologyRebuild disabled
- WhateverXe, AMFIAnchor, and AMFIAnchorInjector disabled together
- Custom dGPU-off SSDT added; it loads, but runtime effectiveness is unproven
- `npci=0x2000` changed to `npci=0x3000`
- MAT-style Booter settings listed above
- MmioWhitelist entry for ECAM base `0xC0000000`

## ACPI and PCIe investigation

- NVIDIA device: `\_SB.PC00.PEG1.PEGP`, device ID `0x28A1`.
- Dell ACPI includes `CKNG()`, `_PS0`, `_PS3`, `PGOF`, and a vendor `_DSM`.
- `CKNG()` identifies this GPU generation as 0x15.
- The custom SSDT follows Dell’s native GPU power-management path and compiles and loads, but I have not confirmed its runtime effect.
- AWAC/RTC is low priority: the legacy RTC is present, with one contiguous I/O range at 0x70 of length 8.
- Linux `/proc/iomem` reports `0xFF000000–0xFFFFFFFF` as a PNP0C02 flash window; I found nothing relevant at `0xF9000000`.

## References

- [XPS 13 Plus Iris Xe Tahoe](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)
- [WhateverXe wiki](https://github.com/b00t0x/WhateverXe/wiki)
- I’ve also looked at an Etechbox EFI, but it is not public.

## Help requested

- Please help identify the most likely subsystem and recommend **one next experiment**.
- Keep evidence and hypotheses distinct; explain the exact change, what it tests, and how to interpret either result.
- Please don’t repeat the tests above or recommend blindly disabling PCIe devices, removing NVMeFix, downgrading the BIOS, or using the nullmoth NVIDIA driver.
