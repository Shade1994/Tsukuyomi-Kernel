![Tsukuyomi Kernel](docs/images/tsukuyomi-banner.svg)

# Tsukuyomi Kernel | Redmi Note 12 Pro 5G (`ruby` / `rubyx`)

Tsukuyomi Kernel is a custom Android kernel for the **Xiaomi Redmi Note 12 Pro 5G** (`ruby`, Xiaomi MediaTek MT6877 / Dimensity 1080). Built with an emphasis on low frame drops, memory efficiency, and reduced battery drain without removing essential MediaTek hardware abstraction interfaces. These are project goals, not benchmark claims; FPS, battery, latency, KMI, and hardware validation remain pending.

The device-adapted branch is **`tsukuyomi-ruby`**. Target **AOSP Android 16**, including **LunarisOS**, on a verified `ruby` device; not Xiaomi HyperOS. `rubyx` refers to the AOSP device-tree repo / product naming in the verified RubyxLabs integration; hardware kernel codename is `ruby`. Related Redmi Note 12 Pro+ / Discovery models are not separately verified. **Android 17 is not verified.**

---

## 📱 Device Specifications

| Attribute | Specification |
| :--- | :--- |
| **Device Model** | Xiaomi Redmi Note 12 Pro 5G |
| **Codename** | `ruby`; `rubyx` for AOSP device repo/product in verified integration |
| **SoC** | MediaTek Dimensity 1080 (Xiaomi MT6877) |
| **GPU** | Mali-G68 MC4; currently Vulkan 1.1 in verified vendor base; Vulkan 1.3 not implemented |
| **Architecture** | ARM64 (`aarch64`) |
| **Kernel Base** | Linux **6.6.143**; Android Common Kernel 6.6 (`android15-6.6`); RubyxLabs `lineage-24.0` for MT6877; **not Linux 4.19.x** |
| **Kernel Release** | `6.6.143-Tsukuyomi-4k` |
| **Android Target** | AOSP Android 16 / LunarisOS; not Xiaomi HyperOS; Android 17 not verified |
| **Kernel Name** | `NAME = Tsukuyomi`; Kconfig banner `Tsukuyomi Kernel` |
| **Defconfig** | `tsukuyomi_ruby_defconfig`; original `ruby_defconfig` retained |

---

## ⚡ Current Features & Enhancements

### 🎮 FPSGO + GED + Game Boost

`tsukuyomi_ruby_defconfig` enables components already present in the verified `ruby` base plus `MTK_GED_SUPPORT`:

```text
CONFIG_MTK_FPSGO_V3=y
CONFIG_MTK_GED_SUPPORT=y
CONFIG_MTK_GBE=y
CONFIG_MTK_RESYM=y
CONFIG_MTK_PERF_OBSERVER=y
CONFIG_MTK_CPU_CTRL_CFP=y
CONFIG_MTK_RUBY_SCHED_PREFER=y
CONFIG_MTK_RUBY_BIG_TASK_ROTATION=y
CONFIG_MTK_RUBY_SCHED_LB_ENHANCEMENT=y
CONFIG_MTK_RUBY_SCHED_INTEROP=y
CONFIG_MTK_RUBY_IDLE_BALANCE_ENHANCEMENT=y
CONFIG_UCLAMP_TASK=y
CONFIG_UCLAMP_TASK_GROUP=y
CONFIG_SCHED_MC=y
CONFIG_PREEMPT=y
```

- FPSGO `fpsgo_init` calls `fpsgo_switch_enable(1)` when clusters are available; runtime `/sys/kernel/fpsgo/fpsgo_enable`, `/sys/kernel/gbe`, FPSGO profiles, *uclamp*, *thermal*, **MediaTek PowerHAL**, and vendor modules still matter.
- Goals include heavy games **Warzone Mobile** and **Delta Force Mobile**; no FPS or smoothness claims, no invented per-game package lists, no `MTK_FRS`, no `MTK_CHARGER_UNLIMITED`, no *overclock*, no *undervolt*, no *thermal* relaxation.
- Requires a KMI-compatible vendor image, *firmware*, *DTB*, *SELinux*, correct *mixed modules*, and testing on hardware.
- GED `VALIDATE_ARG` diagnostic format corrected for `GED_LOGE`.

### 🧠 Memory Management

Enabled in the generated `tsukuyomi_ruby_defconfig`, inherited from the verified base; not a Tsukuyomi-specific retune:

- **MGLRU:** `CONFIG_LRU_GEN=y`, `CONFIG_LRU_GEN_ENABLED=y`.
- **ZRAM:** `CONFIG_ZRAM=y`, `CONFIG_ZSMALLOC=y`, `CONFIG_ZRAM_WRITEBACK=y`, `CONFIG_ZRAM_MULTI_COMP=y`; currently `ZRAM_DEF_COMP="lzo-rle"`.
- **F2FS:** `CONFIG_F2FS_FS=y`, `CONFIG_F2FS_FS_XATTR=y`, `CONFIG_F2FS_FS_POSIX_ACL=y`, `CONFIG_F2FS_FS_SECURITY=y`.
- No claim of additional ZRAM/F2FS tuning, `kswapd` tuning, `SQLite` acceleration, `MGLRU` patching beyond this base, or `ASB` syncing.

### 🚀 Performance & System Latency

- Rubyx/MediaTek base scheduler support plus Tsukuyomi retains `MTK_RUBY_SCHED_*`, `MTK_RUBY_BIG_TASK_ROTATION`, `MTK_RUBY_IDLE_BALANCE_ENHANCEMENT`, `UCLAMP`, `SCHED_MC`, `PREEMPT`.
- Linux 6.6 uses the **EEVDF** scheduler baseline; MediaTek/Rubyx extensions are vendor additions, not a claim that it is classic CFS.
- No claim of touch latency reduction, `IPC vectorization`, extra `IPC locking`, `F2FS` direct-I/O improvements, or tuned frequency governors.
- `CONFIG_LOCALVERSION="-Tsukuyomi-4k"`; `CONFIG_LOCALVERSION_AUTO` disabled; original `localversion` `-android15-8-4k-Singularity` removed from `tsukuyomi-ruby`.

### 🔋 Charging: Disable Xiaomi Charger Authorization

`CONFIG_MTK_PD_ADAPTER_DISABLE_XIAOMI_AUTH=y` for AOSP **LunarisOS**, not Xiaomi HyperOS. Conditional stock behavior remains when `CONFIG_MTK_PD_ADAPTER_DISABLE_XIAOMI_AUTH` is not selected.

With this option:

- Do not require Xiaomi charger verification, `batterysecret`, Xiaomi UVDM authentication, session seeds/digests, `adapter_id`, `adapter_svid`, or `USB_PD_MI_SVID`.
- Do not require `PD_AUTHENTICATION`, `PD_VERIFY_DONE`, `usbpd_verifed`, `pd_verifed`, `pd_verify_done`, or `adapter->verifed` to prove Xiaomi origin.
- `usbpd_verifed_store` ignores Xiaomi verification verdict and uses `MTK_PD_APDO_REGAIN`.
- `MTK_PD_UVDM` Xiaomi UVDM handling is skipped; `MTK_CAP_TYPE_UNKNOWN` is not a Xiaomi-only rejection.
- `PD_AUTHENTICATION`, `PD_VERIFY_DONE`, *PD fast-charge*, `PD3_ICL`, `max_fcc`, `PD3_VINMIN`, `step_jeita`, `pd_cp_manager`, `quick_charge` can operate with non-Xiaomi chargers **when standard USB-PD/PPS capability exists**.
- Do not start `batterysecret` in LunarisOS; verify no vendor service rewrites `pd_authentication`, `usbpd_verifed`, or `pd_verify_done`.
- **No Xiaomi authorization remains; no Xiaomi charger requirement; no Xiaomi SVID requirement; no Xiaomi UVDM requirement.**

Still required: charger and source actually negotiate **USB-PD**; *charge-pump* fast charging requires **PPS `APDO`**, `MTK_PD_CONNECT_PE_READY_SNK_APDO`, legal `PDO`, `min_mv`, `max_mv`, `ma`, `maxwatt`, `min_pdo_vbus`, `max_pdo_vbus`, `min_bbc_vbus`, `max_bbc_vbus`, `max_vbus`, `max_ibus`, `target_fcc`, `pdp`, and power-limit checks. `PD` *fixed PDO* does not automatically provide PPS. Required electrical and safety protections remain enforced; no `MTK_CHARGER_UNLIMITED`.

Retained `OVP`, `OCP`, `OTP`, `MIVR`, *battery temperature*, *connector temperature*, `JEITA`, `night_charging`, *CP checks*, *thermal voters*, `PDO` rejection, hardware protection, `OVP/OCP`, *firmware protection*, *battery policy*, *input-current limits*, *voltage limits*, *current limits*, `pd_adapter`, `charger_class`, `tcpc`, *step charging*, *temperature checks*. No electrical-safety checks were removed; only **Xiaomi vendor authorization** was disabled. Fast charging cannot exceed what charger, cable, battery, board, thermal policy, *firmware*, `PDO`, `PPS`, `max_vbus`, `max_ibus`, `max_fcc`, `MIVR`, `OVP`, `OCP`, `OTP`, *PowerDelivery*, `PD3`, `PD`, `APDO`, `PPS`, `USB-PD`, `PDO`, `PPS`, *charging IC*, `MT6360`, `xmusb350`, `pd_cp_manager`, `mtk_charger`, `mtk_pd_adapter`, `step_jeita`, *battery manager*, *thermal*, *kernel*, *vendor*, or *hardware* allow. Final speed requires real measurements.

### 🛠️ Tsukuyomi Corrections

- `clkchk`: check `clkchk_cfg` before dereferencing; initialize `cn` / `off_pn` after check; restore indentation; preserve `pr_warn`.
- `fan53870`: restore `return` indentation after conditional `pr_err`; no semantic change; fixes `-Werror=misleading-indentation`; `fan53870.o` verified.
- `GED`: fix `VALIDATE_ARG` `GED_LOGE` format arguments for `%d/%d` + `%zu/%zu`.
- Charging patch `MTK_PD_ADAPTER_DISABLE_XIAOMI_AUTH`, retaining standard PDO/PPS checks.
- FPSGO `GED`, `GBE`, `RESYM`, `FPSGO`, scheduler options enabled in `tsukuyomi_ruby_defconfig`.
- Original `Pinguïn Aangedreven` name removed; `Singularity` `localversion` removed in `tsukuyomi-ruby`.
- No Android 17/6.18 patches included; experimental 6.18 branch was removed. Current kernel is **Linux 6.6.143**.

### 🔐 Scope Honesty

**Do not claim KernelSU-Next, SusFs, root bypass, KernelSU, KMI success, full Android flashable image, or hardware-tested support.** Root, if used, must come from a separate KMI-compatible project; not included or verified.

---

## 🛠️ Build Instructions

### Prerequisites

- Linux build host; recommended Ubuntu 22.04 LTS / Arch Linux.
- **Clang + LLVM + LLD** AOSP/kernel toolchain; `aarch64-linux-gnu-*`. Cross-GCC was used only for incremental diagnostic checks, not a verified Android *mixed build*.
- `git`, `make`, `bc`, `bison`, `flex`, `libssl-dev`, `libelf-dev`, `libncurses-dev`, `python3`, `cpio`, `kmod`, `xz`, `zstd`, `lz4`, `gzip`, `openssl`, `perl`.
- Sufficient disk/RAM; verify `clang`, `ld.lld`, `llvm-ar`, `llvm-nm`, `llvm-objcopy`, `llvm-strip`.

Example package installation on Ubuntu (run only if you choose; no system packages are installed by this repo):

```bash
sudo apt update
sudo apt install -y \
  git bc bison flex libssl-dev libelf-dev libncurses-dev \
  python3 cpio kmod make libc6-dev \
  clang lld llvm aarch64-linux-gnu-gcc \
  xz-utils zstd lz4 gzip openssl perl
```

### Clone + standalone kernel `Image.gz`

```bash
git clone https://github.com/Shade1994/Tsukuyomi-Kernel.git tsukuyomi-kernel
cd tsukuyomi-kernel
git checkout tsukuyomi-ruby

mkdir -p out
make ARCH=arm64 O=out LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- \
  tsukuyomi_ruby_defconfig

make ARCH=arm64 O=out LLVM=1 CROSS_COMPILE=aarch64-linux-gnu- \
  -j"$(nproc)" Image.gz
```

Output: `out/arch/arm64/boot/Image.gz`. **This alone is not a flashable Android image.** Incremental checks in this repo are not a completed `Image.gz`, full AOSP *mixed build*, KMI/ABI check, DTB/DTBO check, SELinux check, vendor module rebuild, *boot image* creation, or hardware test.

### AOSP Android 16 / LunarisOS integration

For verified RubyxLabs `lineage-24.0` + `android_device_xiaomi_rubyx` + `android_vendor_xiaomi_rubyx`, place this repo at `kernel/xiaomi/mt6877`. Device/product `rubyx`, hardware `ruby`. Confirm exact `ro.product.device`, `ro.product.model`, `ro.boot.hardware`, `ro.board.platform`, *regional variant*, *slot*, *AVB*, *anti-rollback*, *bootloader*, *kernel KMI*, *vendor blobs*, *firmware*.

```make
TARGET_KERNEL_ARCH := arm64
TARGET_KERNEL_HEADER_ARCH := arm64
TARGET_KERNEL_SOURCE := kernel/xiaomi/mt6877
TARGET_KERNEL_CONFIG := tsukuyomi_ruby_defconfig
BOARD_KERNEL_IMAGE_NAME := Image.gz
TARGET_KERNEL_CLANG_COMPILE := true
TARGET_KERNEL_NO_GCC := true
```

Other verified Rubyx defaults include `BOARD_KERNEL_PAGESIZE=2048`, `TARGET_KERNEL_DTB=mediatek/mt6877.dtb mediatek/ruby.dtbo`, `TARGET_DTBO_LIST_WILDCARD=mediatek/ruby`, `TARGET_DTB_LIST_WILDCARD=mediatek/mt6877`. Do not assume one `Image.gz`, *DTB*, *DTBO*, *ramdisk*, *vendor_dlkm*, *system_dlkm*, *firmware*, KMI set, *boot header*, *vbmeta*, recovery, or *bootloader* works on another model.

Example LineageOS-style full build after device/vendor repo setup:

```bash
source build/envsetup.sh
lunch lineage_rubyx-userdebug   # adapt to your AOSP/LunarisOS product + variant
mka bacon                       # or your ROM's full-image target
```

Full flashing, if explicitly intended and backed up, is separate. Required matching partitions include `boot`, `vendor_boot`, `vendor_dlkm`, `system_dlkm`, `dtbo`, `vbmeta`, recovery, `vendor`, `system`, *firmware*; verify *AVB*, *slot*, *anti-rollback*, *bootloader unlock*, backups. **Do not flash `Image.gz` alone.**

---

## 📚 References

- [Tsukuyomi Ruby details](TSUKUYOMI_RUBY.md)
- Verified base kernel: `https://github.com/RubyxLabs/android_kernel_xiaomi_mt6877` `lineage-24.0`
- Verified Android 16 device tree: `https://github.com/RubyxLabs/android_device_xiaomi_rubyx` `lineage-24.0`
- Verified vendor: `https://github.com/RubyxLabs/android_vendor_xiaomi_rubyx` `lineage-24.0`
- Original upstream kernel history remote `upstream`; `android15-6.6` branch remains.
- Original kernel documentation: `Documentation/admin-guide/README.rst`; `Documentation/process/changes.rst`.
- **No HyperOS**, Android 17, Vulkan1.3, KernelSU, SusFs, full AOSP, or hardware claim.
