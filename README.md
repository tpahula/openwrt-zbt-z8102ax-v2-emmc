# OpenWrt for Zbtlink ZBT-Z8102AX V2 eMMC (`rf` partition variant)

Patches and prebuilt OpenWrt (with LuCI) firmware images for the **Zbtlink ZBT-Z8102AX V2 eMMC** (`MT7981B` + `MT7531` + 8 GB eMMC) variant whose calibration/MAC GPT partition is named **`rf`** instead of `factory`.

Based on upstream PR [openwrt/openwrt#26338](https://github.com/openwrt/openwrt/pull/26338) (commit `ab5f46438e94ea014442df4a988cedf023d36784`).

## Fixes compared to PR #26338

Tested on hardware with GPT layout: `gpt`, `u-boot-env`, `rf`, `fip`, `kernel`, `rootfs`.

1. **Calibration/MAC partition name `factory` → `rf`** (`mt7981b-zbtlink-zbt-z8102ax-v2-emmc.dts`, `11_fix_wifi_mac`)
   - Fixes Ethernet (`mtk_soc_eth`) staying stuck in `-EPROBE_DEFER` and WiFi (`mt798x-wmac`) failing with `eeprom load fail`.
2. **MT7531 switch polling mode** (`mt7981b-zbtlink-zbt-z8102ax-v2-emmc.dts`)
   - Removed `interrupts = <38>` / `interrupt-controller` to match vendor DTS (`mt7981-emmc-rfb-z8102ax.dts`).
3. **GPIO fixes** (`mt7981b-zbtlink-zbt-z8102ax-v2-emmc.dts`)
   - `pcie` export name fixed from `pcie_power` → `pcie` to match `03_gpio_switches`.
   - `sim1` (`pio 6`) & `sim2` (`pio 7`) changed to `GPIO_ACTIVE_HIGH` with `output = <1>` to match vendor DTS and `03_gpio_switches`.
   - `led_status_5g2` moved to `pio 13` and `button-wps` (`pio 0`) set to `GPIO_ACTIVE_HIGH` to match vendor DTS.
4. **Removed unused `u-boot,env` `nvmem-layout`** on `block-partition-env` to avoid `-22` probe error on boot.

## Contents

- `patches/0001-zbt-z8102ax-v2-emmc-openwrt-25.12.7.patch` — Full 8-file patch ported cleanly to **OpenWrt `v25.12.7`** (latest stable release).
- `patches/0001-zbt-z8102ax-v2-emmc-full.patch` — Full 8-file patch against OpenWrt `main` (PR #26338 + fixes).
- `patches/0002-zbt-z8102ax-v2-emmc-rf-fixes-on-pr26338.patch` — Incremental 2-file patch on top of PR #26338 (`ab5f46438e`).
- `firmware/25.12.7/` — Prebuilt **OpenWrt 25.12.7** LuCI firmware images (`squashfs-sysupgrade.bin`, `initramfs-kernel.bin`, manifest, `sha256sums`).
- `firmware/` — Prebuilt OpenWrt snapshot LuCI firmware images.
- `dts/mt7981b-zbtlink-zbt-z8102ax-v2-emmc.dts` — Final patched Device Tree source.

## Applying the patch

On **OpenWrt `v25.12.7`** (recommended stable release):

```bash
git clone --depth=1 --branch v25.12.7 https://github.com/openwrt/openwrt.git
cd openwrt
git apply /path/to/patches/0001-zbt-z8102ax-v2-emmc-openwrt-25.12.7.patch
```

On a fresh OpenWrt `main` checkout:

```bash
git apply patches/0001-zbt-z8102ax-v2-emmc-full.patch
```

Or on top of PR #26338 (`ab5f46438e`):

```bash
git apply patches/0002-zbt-z8102ax-v2-emmc-rf-fixes-on-pr26338.patch
```

## Flashing instructions

### Initial install (U-Boot recovery page)
1. Power down the router and hold the **reset** button.
2. Power up while holding reset for **10 seconds**, then release.
3. Open `http://192.168.1.1` in a browser and upload `openwrt-mediatek-filogic-zbtlink_zbt-z8102ax-v2-emmc-squashfs-sysupgrade.bin`.

### Upgrading from OpenWrt
- Upload `openwrt-mediatek-filogic-zbtlink_zbt-z8102ax-v2-emmc-squashfs-sysupgrade.bin` via LuCI (**System → Backup / Flash Firmware**).
