# Dell XPS 15 9530 Hackintosh: Ventura boot freeze

This repository documents an unresolved early macOS boot freeze and provides a sanitized OpenCore configuration plus the ACPI tables used for troubleshooting. It is not a ready-to-boot EFI: kext bundles and OpenCore binaries are intentionally omitted.

## Hardware and OS

- Dell XPS 15 9530 (2023), BIOS 1.31
- Intel Core i7-13700H: 6 P-cores + 8 E-cores, 20 logical threads, Hyper-Threading enabled
- iGPU: Intel Iris Xe, PCI `00:02.0`, device ID `8086:A7A0`
- dGPU: NVIDIA RTX 4050 Max-Q, PCI `01:00.0`, device ID `10DE:28A1`, ACPI path `\\_SB.PC00.PEG1.PEGP`
- Intel AX211; 1920×1200 internal display
- macOS Ventura 13.7.8, build 22H730
- OpenCore 1.0.8; booting from USB

## Symptom

Verbose boot reaches:

```text
no external trust caches found (segment length is zero)
```

Then the laptop hard-freezes without panic text. Caps Lock responds briefly, then stops. The last printed line is not assumed to be causal.

## Current evidence

- ACPI injection log showed `ECUSBX`, `CpuPlugA`, and `DGPUOFF`; 19 AML tables loaded.
- ACPICA reports unsupported module-level executable opcodes 0x7A/0x7B/0x70; treated as non-fatal in this case. No remaining `AE_NOT_FOUND`.
- `pci (build 08:15:00 Jul 15 2025), flags 0xc0080` prints.
- AppleACPICPU enumerates ProcessorIds 0–19 enabled, matching 20 logical CPUs. ProcessorIds 20–31 are disabled firmware padding with APIC ID 255.
- The trust-cache line is not treated as the cause; further XNU execution may continue after it.
- No OpenCore log or UEFI memory map has yet been collected.

## OpenCore configuration notes

The sanitized `EFI/OC/config.plist` has serial/MLB redacted and SystemUUID zeroed. Generate unique SMBIOS values locally before using it; never copy identifiers from this public repository.

Relevant current settings:

- `ProvideCurrentCpuInfo = true`
- `AppleXcpmCfgLock = true`
- `DisableIoMapper = true`
- `DisableRtcChecksum = true`
- `XhciPortLimit = false`
- Booter: `AvoidRuntimeDefrag=true`, `DevirtualiseMmio=true`, `ProtectUefiServices=true`, `ProvideCustomSlide=true`, `EnableSafeModeSlide=true`, `RebuildAppleMemoryMap=true`, `SyncRuntimePermissions=true`, `EnableWriteUnprotector=false`, `SetupVirtualMap=false`, `ProtectMemoryRegions=false`, `ForceExitBootServices=false`, `DiscardHibernateMap=false`
- `SecureBootModel=Default`; `csr-active-config=03080000`
- SMBIOS product `MacBookPro16,1`
- Boot args: `-v debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware npci=0x3000`

Kexts enabled in the local config (binaries omitted): Lilu 1.7.2, WhateverXe 0.8.5, VirtualSMC 1.3.8, CpuTopologyRebuild 2.0.2, AMFIAnchor 0.1.2, AMFIAnchorInjector 1.0.0, NVMeFix 1.1.3, VoodooI2C 2.9.1, VoodooI2CHID 1.0, VoodooPS2Controller 2.3.7, IntelBTPatcher 2.4.0, USBToolBox 1.2.0, UTBMap 1.1, and SMCBatteryManager 1.3.8. WhateverGreen is not used.

## Experiments already performed

Do not recommend repeating these as new tests:

1. CPUID spoof derived from the XPS 13 Plus / i7-1360P repository: no change.
2. `ctrsmt=off`: no change.
3. `cpus=1`: no change.
4. CpuTopologyRebuild disabled: no change.
5. WhateverXe + AMFIAnchor + AMFIAnchorInjector disabled together: no change.
6. Custom dGPU-off SSDT loads; freeze unchanged; runtime effectiveness unproven.
7. `npci=0x2000` changed to `npci=0x3000`: no change.
8. Booter MAT-style settings tested; latest intended values shown above.
9. MmioWhitelist with ECAM base `0xC0000000` (confirmed by MCFG and reference repo): no change.
10. AWAC/RTC investigation is low priority: legacy RTC is present, `_CRS` is one IO range at 0x70 length 8.
11. `0xFF000000` appears as a flash window in Linux `/proc/iomem`; nothing relevant found at `0xF9000000`.

## ACPI and dGPU investigation

The NVIDIA device is `\\_SB.PC00.PEG1.PEGP`, device ID `0x28A1`. Dell ACPI includes `CKNG()`, `_PS0`, `_PS3`, `PGOF`, and a vendor `_DSM`; `CKNG()` identifies generation `0x15`. The custom SSDT follows the Dell native power-management path and compiles/loads, but runtime effect has not been proven. Do not suggest blindly disabling PCIe devices.

## Reference project

[XPS 13 Plus Iris Xe Tahoe](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) is relevant for its Raptor Lake hybrid CPU investigation but targets Tahoe and different hardware. Its documented E-core topology fix concerns a 4P+8E i7-1360P; its notes say the mismatch does not apply to 6P+8E systems such as this i7-13700H. Do not copy its EFI wholesale.

## Help requested

Please analyze evidence before proposing changes. Clearly distinguish sourced facts from hypotheses. Focus on early PCIe/resource/interrupt/firmware initialization and the XNU path around the last visible message. Propose exactly one next experiment at a time, with the exact change, subsystem tested, expected A/B outcomes, and interpretation. Do not repeat completed experiments. Do not suggest BIOS downgrade, removing NVMeFix, the nullmoth NVIDIA driver, or blindly disabling PCIe devices.
