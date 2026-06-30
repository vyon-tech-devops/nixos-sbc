# SinoVoip BananaPi R4

## Status

The board now uses the **upstream** Linux kernel (7.1) from nixpkgs.  The previous frank-w vendor kernel (`linuxPackages_frankw_*_bananaPiR4`) has been dropped: as of Linux 7.1 the MT7988A / bpi-r4 has full upstream support — device-tree (`mt7988a.dtsi`, `mt7988a-bananapi-bpi-r4.dts/.dtsi` and the SD/eMMC dtbos), the `mtk_eth` ethernet driver, the built-in `mt7530` switch driver, and PCIe are all mainline.

The issues below were originally documented against a non-upstream 6.10 (and later 6.18 vendor) kernel.  Several upstream fixes landed between 6.18 and 7.1 that are relevant here — most notably a PCIe T-PHY device-tree fix (see the PCIe section).  The remaining items are **not yet verified on 7.1** and should be re-tested on hardware before treating them as resolved.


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
