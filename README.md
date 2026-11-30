# QCA9377 Wi-Fi for macOS Tahoe

This fork builds `AirportQCA.kext` for native Wi-Fi on the Qualcomm Atheros QCA9377. On the tested OpenCore system, macOS discovered networks on both bands, connected over 5 GHz, and recovered Wi-Fi after system sleep. [Original Xtuber14/AirportQCA project](https://github.com/Xtuber14/AirportQCA)

## How this fork was developed

This is a hobby project built with extensive AI assistance. No professional macOS or Hackintosh developer directed the fork's changes. The maintainer used AI guidance to investigate logs, write and revise code, and plan tests, then tested the resulting builds on their own hardware through trial and error.

## Tested system and network compatibility

| Item | Tested configuration |
| --- | --- |
| macOS | Tahoe 26.7.3, build `25G342`, `x86_64` |
| Host | OpenCore Hackintosh, Intel Core i5-11400F, SMBIOS `MacPro7,1` |
| Wi-Fi card | Qualcomm Atheros QCA9377, PCI `168c:0042`, subsystem `17aa:0901`, revision `0x31` |
| Network discovery | 2.4 GHz and 5 GHz networks appeared in the native macOS Wi-Fi menu |
| Router and security | WPA2-Personal infrastructure network on 5 GHz, channel 48, 80 MHz. Router make, model, and firmware were not recorded. |
| Default route | macOS used Wi-Fi (`en1` on the test system) for its default route |
| Sleep and wake | Wi-Fi scanned and reconnected after wake. IORegistry recorded two successful sleep/wake cycles. |
| Internet performance | The maintainer observed no noticeable change after wake. No separate throughput benchmarks were recorded. |

The Wi-Fi driver uses Skywalk power callbacks to restore the radio after sleep. The [compatibility report](docs/QCA9377_WIFI_COMPATIBILITY.md) records the firmware, test evidence, and reproduction steps.

The hardware tests cover one macOS build, one QCA9377 subsystem, and one WPA2-Personal network. The 2.4 GHz result covers discovery. Other router models, WPA3, and enterprise authentication remain unverified.

## Build

The tested build used Xcode 26.5 and the macOS 26.5 SDK. Build on macOS with a toolchain that includes the Kernel.framework headers, plus `make`, `xxd`, and Python 3. Run these commands from the repository root.

```sh
make -C kext -j4 QCA_SCAN_TEST=ath10k-join
dwarfdump --uuid build/AirportQCA.kext/Contents/MacOS/AirportQCA
PYTHONDONTWRITEBYTECODE=1 python3 tools/kextabi/validate.py \
  build/AirportQCA.kext/Contents/MacOS/AirportQCA
```

The default build creates `build/AirportQCA.kext` and checks its Mach-O header and plist. Run the ABI checker on the same macOS build you intend to boot. The [compatibility report](docs/QCA9377_WIFI_COMPATIBILITY.md#build-and-verify) includes commands for the four host tests.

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
4. Check that both bands appear in the Wi-Fi menu, connect to a WPA2-Personal network, and repeat the scan and reconnect check through two system sleep/wake cycles. Use the [post-wake diagnostic commands](docs/QCA9377_WIFI_COMPATIBILITY.md#repeat-the-opencore-hardware-test) to capture the result.

For compatibility reports, include the macOS version and build, PCI and subsystem IDs, loaded kext UUID, router model and firmware if known, security mode, band, channel, default-route interface, and scan, connection, and wake results.

## Credits and licensing

- Xtuber14 and the AirportQCA contributors created the original QCA9377 macOS driver. This fork retains their Git history and source notices. [Original AirportQCA repository](https://github.com/Xtuber14/AirportQCA)
- The OpenIntelWireless contributors provided the AirportItlwm reference for macOS Wi-Fi integration. Copyright notices for inherited Apple80211 and Skywalk headers remain in their files. [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm)
- The Linux wireless and ath10k contributors provided the reference for Qualcomm firmware boot, DMA, WMI, and HTT. [Linux ath10k](https://wireless.docs.kernel.org/en/latest/en/users/drivers/ath10k.html)
- Qualcomm Atheros supplied the device firmware and board data, distributed through linux-firmware. The firmware retains its original terms and notices. [Firmware provenance](docs/QCA9377_WIFI_COMPATIBILITY.md#board-data-provenance) · [Qualcomm firmware license](firmware/ath10k/LICENSE.QualcommAtheros_ath10k)
- Apple XNU and IOKit are references for kernel integration. OpenCore and its contributors provide the bootloader and the reference for prelinked kext injection. [Apple XNU](https://github.com/apple-oss-distributions/xnu) · [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)

The fork retains the upstream [GNU GPL v3 license](LICENSE). Third-party notices remain with their respective files.
