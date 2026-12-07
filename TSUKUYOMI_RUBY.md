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

## Tsukuyomi: FPSGO + GED para juegos (AOSP Android 16 / LunarisOS)

El defconfig `tsukuyomi_ruby_defconfig` conserva lo que la base `ruby` ya trae y añade `CONFIG_MTK_GED_SUPPORT=y`. Ya estaban habilitados:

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

Objetivo declarado: juegos pesados como **Warzone Mobile** y **Delta Force Mobile**. Esto habilita componentes *kernel* FPSGO/GED/Game Boost Engine; **no** añade boosts per-app por sí mismo. Requiere userspace **MediaTek PowerHAL/FPSGO** de LunarisOS, `vendor modules`, *DTB*, *firmware*, *thermal* y *SELinux*. Verificar en el dispositivo `/sys/kernel/fpsgo`, `/sys/kernel/gbe`, *FPSGO* logs, *GPU/CPU* freqs, *uclamp*, *frame pacing*, *thermal throttling*, `logcat`, `dmesg`. Confirmar nombres de paquete reales y *profile* para Warzone/Delta Force; no se inventan package lists. No `MTK_FRS`, no `MTK_CHARGER_UNLIMITED`, no *overclock*, no *undervolt*, no *thermal* relajado. No se promete FPS sin prueba A/B reproducible.

Corrección de compilación en `drivers/gpu/mediatek/ged/src/ged_main.c`: macro `VALIDATE_ARG` ahora pone `%d/%d` + `%zu/%zu` en el formato `GED_LOGE`, en vez de pasar `%d/%d...` como segundo argumento con `-Wformat-extra-args`. Validación local: `checkpatch`, Kconfig, `ged_main.o`, FPSGO/GBE, `mtk_charger.o`, `pd_cp_manager.o`; no build AOSP ni hardware.

## Carga rápida sin cargadores Xiaomi — `CONFIG_MTK_PD_ADAPTER_DISABLE_XIAOMI_AUTH`

El defconfig activa `CONFIG_MTK_PD_ADAPTER_DISABLE_XIAOMI_AUTH=y`. No depende de HyperOS ni `batterysecret`; para **AOSP LunarisOS** no iniciar `batterysecret`. No se usa `MTK_CHARGER_UNLIMITED`.

Con esta opción:

- `POWER_SUPPLY_PROP_PD_AUTHENTICATION` / `PD_AUTHENTICATION` no bloquea por fallo Xiaomi; `info->pd_verifed=1`.
- `POWER_SUPPLY_PROP_PD_VERIFY_DONE` / `PD_VERIFY_DONE` no bloquea; `info->pd_verify_done=1`.
- `usbpd_verifed` (`usbpd_verifed_store`) ignora veredicto `0`/`1` Xiaomi; `adapter_dev->verifed=1`; llama `MTK_PD_APDO_REGAIN`.
- `MTK_CAP_TYPE_UNKNOWN` no causa rechazo por sí misma; con config `PD_AUTHENTICATION=0` no bloquea; la reevaluación PD/PPS verificada es `usbpd_verifed_store -> MTK_PD_APDO_REGAIN`.
- `USB_PD_MI_SVID` Xiaomi **no es necesario**: *quick-charge*, `PD3_ICL`, `max_fcc`, `PD3_VINMIN`, PD dispatch, `step_jeita`, `pd_cp_manager` pueden operar con *vendor* no Xiaomi.
- `MTK_PD_UVDM` (UVDM Xiaomi) no se procesa; no se solicita `USBPD_UVDM_SESSION_SEED`, `USBPD_UVDM_AUTHENTICATION`, `USBPD_UVDM_REVERSE_AUTHEN`, `USBPD_UVDM_10A_AUTHEN`, `adapter_id`, `adapter_svid`, `pdo2`, digests ni *charger version*.
- `MTK_PD_APDO_REGAIN` sigue exigiendo `MTK_PD_CONNECT_PE_READY_SNK_APDO`; `pdm` sigue exigiendo *APDO legal*: `MTK_PD_APDO`, `min_mv`, `max_mv`, `ma`, `maxwatt`, `min_pdo_vbus`, `max_pdo_vbus`, `min_bbc_vbus`, `max_bbc_vbus`, `max_vbus`, `max_ibus`, `target_fcc`, `pdp`, *power limit*.
- No se salta `OVP`, `OCP`, `OTP`, `MIVR`, *battery temp*, *connector temp*, *JEITA*, `night_charging`, *CP checks*, *thermal voters*, *PDO rejection*, *electrical safety*, *firmware/protection hardware*.

Si un cargador no negocia USB-PD/PPS con `APDO`, no hay PPS que activar. Si negocia `PD`, *fixed PDO* puede usar `mtk_charger` PD, pero *charge pump* `pd_cp_manager` requiere `APDO`. Si el hardware Xiaomi exige autenticación independiente del kernel, probar con `batterysecret` no iniciado; confirmar que el resto de vendor no reescriba `pd_authentication`, `usbpd_verifed`, `pd_verify_done`. Probar cargador USB-PD/PPS no Xiaomi con *backup*, `PD_AUTHENTICATION`, `usbpd_verifed`, `PD_VERIFY_DONE`, `PD_TYPE`, `PDO`, `VBUS`, `IBUS`, *temperatura*, *voltaje/corriente*; construir KMI-compatible *modules* para LunarisOS. No flashear sin backup.

Scope Android 16 `ruby`; no verifica HyperOS. No verifica Android 17.
