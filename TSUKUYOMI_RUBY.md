# Tsukuyomi Kernel para Redmi Note 12 Pro 5G (`ruby`)

## Objetivo y alcance

- Dispositivo: **Xiaomi Redmi Note 12 Pro 5G**, codename de kernel/Xiaomi **`ruby`**.
- SoC: **Xiaomi MT6877 / MediaTek Dimensity 1080**, arquitectura **ARM64**.
- Base del kernel: [RubyxLabs `android_kernel_xiaomi_mt6877`](https://github.com/RubyxLabs/android_kernel_xiaomi_mt6877), rama **`lineage-24.0`**, kernel **Linux 6.6.143** preparado para MT6877 y `ruby`.
- Android 16: el proyecto base usa `lineage-24.0`; su device tree compatible es [RubyxLabs `android_device_xiaomi_rubyx`](https://github.com/RubyxLabs/android_device_xiaomi_rubyx), rama `lineage-24.0`, producto `lineage_rubyx`, dispositivo `rubyx`.
- Vendor/proprietary: [RubyxLabs `android_vendor_xiaomi_rubyx`](https://github.com/RubyxLabs/android_vendor_xiaomi_rubyx), rama `lineage-24.0`, u otra fuente legal de *blobs* para **tu variante regional**.

Los renombrados Tsukuyomi cambian `NAME`, Kconfig, README y el defconfig; no cambian por sí solos la compatibilidad de drivers ni añaden device tree, vendor blobs, `roomservice`, SELinux, HALs ni *firmware*.

## Defconfig

Este repo añade `arch/arm64/configs/tsukuyomi_ruby_defconfig`, copiado de `ruby_defconfig`, con:

```text
CONFIG_LOCALVERSION="-Tsukuyomi-4k"
# CONFIG_LOCALVERSION_AUTO is not set
```

`ruby_defconfig` y `ruby_user_defconfig` originales se conservan. Con la versión actual, `uname -r` empezaría por `6.6.143-Tsukuyomi-4k`, pero esto no equivale a haber arrancado el dispositivo.

### Integración AOSP

Con el árbol Android completo, coloca este repo en `kernel/xiaomi/mt6877`. En `BoardConfig.mk`, conserva la base MT6877 y cambia al menos:

```make
TARGET_KERNEL_ARCH := arm64
TARGET_KERNEL_HEADER_ARCH := arm64
TARGET_KERNEL_SOURCE := kernel/xiaomi/mt6877
TARGET_KERNEL_CONFIG := tsukuyomi_ruby_defconfig
BOARD_KERNEL_IMAGE_NAME := Image.gz
TARGET_KERNEL_CLANG_COMPILE := true
TARGET_KERNEL_NO_GCC := true
```

El proyecto RubyxLabs Android 16 tiene por defecto `TARGET_KERNEL_CONFIG := ruby_defconfig`. Hay que cambiarlo a `tsukuyomi_ruby_defconfig`, o simplemente no aplicar este rename si quieres conservar `ruby_defconfig`. No uses este patch sobre un kernel vendor incompatible sin comparar sus patches.

Para el flujo Android 16 LineageOS-compatible indicado por el proyecto base:

```bash
source build/envsetup.sh
lunch lineage_rubyx-userdebug   # adapta producto/variante a tu AOSP
mka bacon                       # o el target de imagen de tu ROM
```

Antes de construir, verifica contra la ROM Android 16 que uses:

- `TARGET_KERNEL_CLANG_VERSION` y toolchain AOSP,
- `BOARD_KERNEL_PAGESIZE`, `BOARD_MKBOOTIMG_ARGS`, versión de *boot image*,
- `TARGET_KERNEL_DTB`, `TARGET_DTBO_LIST_WILDCARD`, `TARGET_DTB_LIST_WILDCARD`,
- `BOARD_KERNEL_CMDLINE`, `BOARD_KERNEL_BASE`, *vendor_dlkm/system_dlkm*,
- *modules* (`modules.list`, `modules.load`, *extra symbols*, KMI),
- VINTF, SELinux, fstab, *firmware*, `init`, recovery y *bootloader*.

## Compilación independiente (solo para diagnóstico, no una imagen flasheable)

Requisitos típicos: `clang`, `lld`, `llvm`, `flex`, `bison`, `bc`, `libssl-dev`, `libelf-dev`, `cpio`, `kmod`, y `aarch64-linux-gnu-*`. Producción recomendada: usar el toolchain Clang/LLVM incluido por la ROM Android, no `gcc`, salvo que la variante vendor documente `TARGET_KERNEL_NO_GCC=false`.

```bash
mkdir -p out
make ARCH=arm64 LLVM=1 O=out tsukuyomi_ruby_defconfig
make ARCH=arm64 LLVM=1 O=out -j"$(nproc)" Image.gz
```

Salida: `out/arch/arm64/boot/Image.gz`. Esta imagen por sí sola **no** incluye `mt6877.dtb`, `ruby.dtbo`, *vendor modules*, *ramdisk*, *firmware* ni *boot header* correctos. No flashear `boot`, `vendor_boot`, `vendor_dlkm`, `system_dlkm`, `dtbo`, `vbmeta` ni recovery sin backup, sin conocer el *bootloader* y con la variante exacta del dispositivo; verificar `ro.product.device`, `ro.product.model`, `ro.boot.hardware`, `ro.board.platform`, *slot*, *AVB* y *anti-rollback*.

## Android 16 vs Android 17

### Android 16

La base `RubyxLabs lineage-24.0` es el punto de partida verificado en la fuente para Android 16 + kernel 6.6 + `ruby_defconfig` + `Image.gz`. **No se ha arrancado ni flasheado en hardware**, ni se ha completado una build AOSP completa.

### Android 17

**No está verificado ni garantizado.** Android 17 publica GKI `android17-6.18`, mientras esta base es Android 16 / kernel 6.6. Un cambio de `CONFIG_LOCALVERSION`, `NAME`, Kconfig o defconfig no añade soporte a Android 17.

Para Android 17 hace falta comprobar, para `ruby`, la documentación de la ROM y vendor BSP:

- si Android 17 permite reutilizar kernel 6.6/GKI `android15-6.6`, o exige `android17-6.18` / otro KMI;
- disponibilidad de kernel vendor MT6877 para Android 17, *device tree*, *vendor blobs*, HALs, SEPolicy, VINTF;
- *patches* de seguridad y Android obligatorios, `clang`, KMI y símbolos de *modules*;
- drivers Xiaomi/MediaTek, *display*, *touch*, *camera*, *sensor*, *audio*, *modem*, *GPU*, *Wi-Fi/Bluetooth*, *charging*, *storage* y *power*;
- build completa + arranque + `logcat`, `dmesg`, `/proc/config.gz`, `uname -r`, `lsmod`, CTS/VTS/KMI/SELinux y pruebas por hardware.

Una referencia encontrada es [`deuspato/kernel_samsung_a34x_6.18`](https://github.com/deuspato/kernel_samsung_a34x_6.18): Samsung A34x, kernel 6.18 `android17`, marcado **WIP**. Sirve como pista para un futuro rebase a Android 17, **no** como base `ruby` lista. Una inspección inicial no encuentra referencias `mt6877`; verificar su plataforma real antes de reutilizar *patches*. No mezclar cambios de otra plataforma con `ruby` sin comparar *dtsi*, PMIC, *display*, *touch*, *audio*, *camera*, *firmware* y *defconfig*.

### Una imagen para Android 16 y Android 17

No asumir que el mismo `Image.gz`, *vendor modules*, *DTB*, *ramdisk*, KMI ni *firmware* arrancan ambas versiones. Android 16 y Android 17 requieren validación separada por ROM, kernel KMI, vendor image y *bootloader*; en la práctica se suelen mantener ramas o builds separados.
