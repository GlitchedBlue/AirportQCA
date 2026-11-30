# AirportQCA Wi-Fi for macOS Tahoe

This is a Wi-Fi-only fork of [Xtuber14/AirportQCA](https://github.com/Xtuber14/AirportQCA). It builds `AirportQCA.kext` for the Qualcomm Atheros QCA9377. This fork focuses on the v18 build that restored scanning and reconnection after sleep on the system below.

## How this fork was developed

This is a hobby project built with extensive AI assistance. No professional macOS or Hackintosh developer directed the fork's changes. The maintainer used AI guidance to investigate logs, write and revise code, and plan tests, then tested the resulting builds on their own hardware through trial and error.

## Tested system and results

| Item | Tested configuration |
| --- | --- |
| macOS | Tahoe 26.7.3, build `25G342`, `x86_64` |
| Host | OpenCore Hackintosh, Intel Core i5-11400F, SMBIOS `MacPro7,1` |
| Wi-Fi card | Qualcomm Atheros QCA9377, PCI `168c:0042`, subsystem `17aa:0901`, revision `0x31` |
| Driver build | `tahoe-native-mlme-v18`, UUID `A169D144-E137-3E73-A642-00630E1D6696` |
| Network discovery | 2.4 GHz and 5 GHz networks appeared in the native macOS Wi-Fi menu |
| Connection | WPA2-Personal on 5 GHz, channel 48, VHT80 in the recorded connection |
| Sleep and wake | Wi-Fi scanned and reconnected after wake. IORegistry recorded two successful sleep/wake cycles. |
| Internet performance | The maintainer observed no noticeable change after wake. No separate throughput benchmarks were recorded. |

On this machine, v17 stopped finding networks after wake. v18 routes the Skywalk interface's power callbacks through the controller's existing recovery path so that the radio can scan and reconnect after sleep. The [hardware report](docs/TAHOE_QCA9377_V18.md) documents the fix, firmware version and provenance, and the validation procedure.

The hardware tests cover one QCA9377 subsystem and one macOS build. The 2.4 GHz result covers discovery. WPA3, enterprise authentication, AirDrop, and Continuity are outside the tested scope.

## Build

The reproducible v18 build used Xcode 26.5 and the macOS 26.5 SDK. Build on macOS with a toolchain that includes the Kernel.framework headers, plus `make`, `xxd`, and Python 3. Run these commands from the repository root.

```sh
make -C kext -j4 QCA_SCAN_TEST=ath10k-join
dwarfdump --uuid build/AirportQCA.kext/Contents/MacOS/AirportQCA
PYTHONDONTWRITEBYTECODE=1 python3 tools/kextabi/validate.py \
  build/AirportQCA.kext/Contents/MacOS/AirportQCA
```

The default build creates `build/AirportQCA.kext` and checks its Mach-O header and plist. Run the ABI checker on the same macOS build you intend to boot. The [hardware report](docs/TAHOE_QCA9377_V18.md#build-and-verify) includes commands for the four host tests.

## Install and test with OpenCore

1. Keep a bootable copy of your current EFI. Copy the built `AirportQCA.kext` into `EFI/OC/Kexts/` on a separate test EFI.
2. In the test EFI's `config.plist`, use one enabled `Kernel > Add` entry with these paths.

   | Key | Value |
   | --- | --- |
   | `BundlePath` | `AirportQCA.kext` |
   | `ExecutablePath` | `Contents/MacOS/AirportQCA` |
   | `PlistPath` | `Contents/Info.plist` |
   | `Enabled` | `true` |

3. Boot the test EFI. Run `kmutil showloaded | grep AirportQCA` and compare the loaded UUID with the one you built.
4. Check that both bands appear in the Wi-Fi menu, connect to a WPA2-Personal network, and repeat the scan and reconnect check through two system sleep/wake cycles. Use the [post-wake diagnostic commands](docs/TAHOE_QCA9377_V18.md#repeat-the-opencore-hardware-test) to capture the result.

For compatibility reports, include the macOS version and build, the PCI and subsystem IDs, the loaded kext UUID, and the scan, connection, and wake results.

## Credits and licensing

- Xtuber14 and the AirportQCA contributors created the original QCA9377 macOS driver. This fork retains their Git history and source notices. [Original AirportQCA repository](https://github.com/Xtuber14/AirportQCA)
- The OpenIntelWireless contributors provided the AirportItlwm reference for macOS Wi-Fi integration. Copyright notices for inherited Apple80211 and Skywalk headers remain in their files. [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm)
- The Linux wireless and ath10k contributors provided the reference for Qualcomm firmware boot, DMA, WMI, and HTT. [Linux ath10k](https://wireless.docs.kernel.org/en/latest/en/users/drivers/ath10k.html)
- Qualcomm Atheros supplied the device firmware and board data, distributed through linux-firmware. The firmware retains its original terms and notices. [Firmware provenance](docs/TAHOE_QCA9377_V18.md#board-data-provenance) · [Qualcomm firmware license](firmware/ath10k/LICENSE.QualcommAtheros_ath10k)
- Apple XNU and IOKit are references for kernel integration. OpenCore and its contributors provide the bootloader and the reference for prelinked kext injection. [Apple XNU](https://github.com/apple-oss-distributions/xnu) · [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)

The fork retains the upstream [GNU GPL v3 license](LICENSE). Third-party notices remain with their respective files.
