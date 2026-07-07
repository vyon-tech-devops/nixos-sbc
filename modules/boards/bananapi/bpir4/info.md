# SinoVoip BananaPi R4

## Status

The board uses the **frank-w vendor** Linux kernel (`BPI-Router-Linux`, branch `7.1-main`) built with frank-w's own `mt7988a_bpi-r4_defconfig`.  This is exposed as `linuxPackages_7_1_bananaPiR4` (alias `linuxPackages_latest_bananaPiR4`) and carries `extraMeta.vendorKernel = true`.  The `structuredExtraConfig` in `pkgs/bananaPiR4/default.nix` only layers NixOS-side modules (btrfs/EROFS, the netfilter/NFT/IP-set matrix, initrd prerequisites) on top of frank-w's defconfig — the same pattern the working `bpi-r4-linux-6.12.17` branch uses.

The board boots with this configuration on hardware (verified: SD-card image reaches a usable NixOS, WAN port comes up, DHCP succeeds).  See **Firmware** below for the u-boot pin that was required.

An earlier attempt (commit `ea08d46`) switched to the **upstream** `linux_7_1` from nixpkgs with a hand-written `structuredExtraConfig`; the frank-w vendor kernel + defconfig is used instead because the upstream generic arm64 `defconfig` does not build the MT7988 boot-critical drivers built-in, and reconstructing that `=y` set by hand was less reliable than reusing frank-w's curated defconfig.


## Firmware

**u-boot and ATF are deliberately pinned to older versions** because the nixpkgs defaults (on the pin that provides `linux_7_1`) regress MT7988 boot — the board shows no LED activity and no serial output, i.e. it fails at or before ATF bl2 / u-boot, before the kernel runs.

| Component | Pinned value | nixpkgs default on this pin |
|---|---|---|
| u-boot | `2025.07` (denx release) | `2026.04` |
| ATF (`arm-trusted-firmware`, mtk-openwrt) | `2.12.0-mtk` @ `e0907706` (2025-03-12) — same as nixpkgs default | `2.12.0-mtk` @ `e0907706` |

The regression is **u-boot 2026.04**, not ATF and not the kernel:

- `bpi-r4-linux-6.12.17` (old pin → u-boot 2025.01 + ATF 2.10 + frank-w 6.12 kernel) **boots**.
- The 7.1 branch on the current pin (u-boot 2026.04 + ATF 2.12 + frank-w 7.1 kernel) did **not** boot — no LED, no serial output (fails before the kernel runs).
- **nakato/nixos-sbc main boots on hardware** with ATF `2.12.0-mtk` (`e0907706` — identical to the failing branch) + u-boot `2025.07` + the older `net.h` MAC patch.  This exonerates ATF 2.12 and isolates the regression to u-boot 2026.04 (and/or its rewritten `net-common.h` MAC patch).

Because `linux_7_1` does not exist on the old nixpkgs pin, the pin cannot simply be reverted; u-boot is source-pinned to the proven 2025.07 release within the current pin instead.  ATF is left at the nixpkgs default (2.12.0-mtk).  Re-evaluate u-boot 2026.04+ when upstream settles on MT7988; the failing MAC patch will need porting to `net-common.h` at that point.

The MAC-address u-boot patch (`mt7988-persistent-mac-from-cpu-uid.patch`) is the older `net.h` / `board_init` variant (identical to nakato main and the 6.12 branch), which applies to u-boot ≤ 2025.x.


The project maintainer currently does not have access to the hardware.


## Issues

### Clocks

Kernel param `clk_ignore_unused=1` is set as if linux shuts down unknown clocks the device stops functioning.  This means the hardware is in a state where linux doesn't know about clocks it needs to manage to keep the system stable.

This was documented against the earlier non-upstream kernels and is **unverified on 7.1**.  The param is deliberately kept until a hardware boot confirms it can be dropped.


### PCIe

Upstream Linux 7.1 includes a device-tree fix for the MT7988 PCIe T-PHY node address (`arm64: dts: mediatek: mt7988a: Fix PCI-Express T-PHY node address`), which previously prevented the PCIe root from appearing.  Whether the bpi-r4's four PCIe root ports now enumerate reliably on 7.1 is **unverified on hardware**.


### Module loads at boot

As referenced in the pull that added support:

> Often the mtk_soc module will fail to load during boot. A simple sudo rmmod mtk_eth / sudo modprobe mtk_eth will fix this.


### FS Resizing

As referenced in the pull that added support:

> Sometimes the SD card wont resize itself. I tried the script from this repository and the original script from nixpkgs, I had intermittent issues regardless of the script. I don't think this is a code issue with the boot script.


### MAC Addresses

Ethernet MAC are set as Locally Administered and are generated from a device-unique CPU ID.

WiFi has not been looked into due to lack of hardware.  If you have hardwardware with wifi, get in touch.
