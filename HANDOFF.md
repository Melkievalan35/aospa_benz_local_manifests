# HANDOFF: AOSPA calcite for OnePlus Nord CE4 (benz)

Last updated: 2027-01-01. Builds cleanly and boots to the launcher in the AndVM app. Not tested on a phone.
Everything is pushed. Dated sections at the end are the newest.

## Build on a new server

Needs 64-bit Linux, about 500 GB of disk, ideally 64 GB of RAM, the usual Android build packages, `repo` and `git-lfs`.
Not yet tested from an empty checkout.

```bash
git lfs install
mkdir -p ~/aospa && cd ~/aospa
repo init -u https://github.com/AOSPA/manifest -b calcite --depth=1
git clone https://github.com/Melkievalan35/aospa_benz_local_manifests .repo/local_manifests
repo sync -c -j8 --no-tags
(cd vendor/oneplus/benz && git lfs pull)
device/oneplus/benz/patches/apply.sh   # again after every repo sync
source build/envsetup.sh && lunch aospa_benz-userdebug && m otapackage > build.log 2>&1
```

Zip: `out/target/product/benz/aospa_benz-ota.zip`. On failure: `grep -n -A15 "FAILED:" build.log`.
The kernel is prebuilt in `device/oneplus/benz-kernel`, so it does not need compiling.

## Status

| Phase | State |
|---|---|
| Prep: missing repos, LFS radio images | Done |
| Kernel prebuilts (`device/oneplus/benz-kernel`) | Done: 5.15.227, all 24 external modules, 5 DTBs, 8 overlays |
| Phase 1: tree adaptation | Done: Soong and Kati pass |
| Phase 2: lunch / bootimage | Done: `m bootimage` rc 0 (14:28 UTC) |
| Phase 3: OTA zip | Done (15:15 UTC): `out/target/product/benz/aospa_benz-ota.zip`, 3.14 GB, sha256 `d70fbc7ed5ff9b6b5fa777d703914d608e9c3078badf3a19685650703024c6bc` |
| Clean rebuild | Done (15:44 UTC), no errors, same checks pass. sha256 `8747f1eb57946c4030dadca79e35605b8b0cb79b6ef82f728f5e59b1dbfb5089`. |

## AOSPA facts

- The vendor tree is `vendor/aospa`; the product makefile is `vendor/aospa/target/product/aospa-target.mk`.
- AOSPA has no inline kernel build. It consumes prebuilts from `KERNEL_PREBUILT_DIR`.
- AOSPA has no `bacon` target. `vendor/aospa/build.sh` runs `m otapackage`; the zip is `out/target/product/benz/aospa_benz-ota.zip`, copied to `aospa-<version>.zip`.
- Sepolicy: `hardware/oplus/sepolicy/{common,qti}` plus the ported crow policy in the device tree.
- `vendor.lineage.health` and `vendor.lineage.touch` are kept on purpose: AOSPA's Oplus devices use them too.

## Files changed

**Manifest**: `.repo/local_manifests/benz-kalama-hals.xml` (new) adds Lineage `lineage-24.0-caf-sm8550` display, agm, args, primary-hal and pal at AOSPA paths, plus crDroid `packages/resources/apps` for LunarisDolby. AOSPA's vauxite-8550 branches were tried first and dropped: no Oplus UDFPS or speaker protection. `hardware/qcom/gps` was dropped too (benz ships GNSS blobs).

**device/oneplus/benz**
- `aospa_benz.mk` (renamed from `lineage_benz.mk`), `AndroidProducts.mk`: AOSPA product.
- `device.mk`: AOSPA QTI components, HAL paths, prebuilt kernel, Oplus overlays; LiveDisplay removed (no AOSPA interface).
- `BoardConfig.mk`: inline kernel, WiFi and RIL flags removed (provided by AOSPA); platform, partitions and AVB untouched.
- `overlay-aospa/` (renamed from `overlay-lineage/`): lineage-sdk and Settings overlays removed, `max_depth_blur_radius` removed (resources absent in AOSPA).
- `vintf/device_framework_matrix.xml` (new): allows `vendor.lineage.touch`.
- `xbl_config_arb_check/` (new, from LineageOS hardware_qcom-caf_common): OTA anti-rollback check. Keep it, it protects against bricking.
- `build-kernel.sh` (new): builds the kernel prebuilts.
- `dedupe-vendor.py` (new): see below. `extract-files.py`: matching imports and `_vendor` suffixes.
- `lineage.dependencies`, `crdroid.dependencies` removed (in git history).

**vendor/oneplus/benz**
- `Android.bp`, `benz-vendor.mk`: edited only by `dedupe-vendor.py`. It drops 85 modules and 21 copy rules AOSPA already ships in `vendor/qcom/common`, and suffixes 104 vendor libs with `_vendor`. Rerun it after any re-extract.
- `radio/*.img`: LFS pointers replaced by real files; all 24 SHA-1s match.

**hardware/oplus**
- `interfaces/lineage/touch/` (new, from LineageOS): AIDL needed by `vendor.lineage.touch-service.oplus`.

## Kernel

```bash
cd ~/aospa && JOBS=20 nice -n 10 device/oneplus/benz/build-kernel.sh all > ../benz-kernel-build/kernel.log 2>&1
```

Steps are `config kernel modules dtbs package`; all have run cleanly.
The host tools and output live in `~/benz-kernel-build/`.

## Resolved errors

| Error | Fix |
|---|---|
| Radio images were LFS pointers | `git lfs pull` in `vendor/oneplus/benz` |
| SM8550 HAL repos missing | Local manifest above |
| Same lib in benz and `vendor/qcom/common` | `dedupe-vendor.py` |
| Namespaces `commonsys*/display`, `dataservices` do not exist | Removed from the benz imports; they are in the root namespace |
| `hardware/qcom-caf/sm8550` namespace in `hardware/qcom/display/qmaa` | Import removed (local edit, `repo sync` will revert it) |
| Undefined `android_hardware_qtiaudio_config_defaults`, `qti_*_kernel_headers` | `vendor/qcom/opensource/benz-compat/Android.bp` (new) |
| Lineage audio HAL features silently off without `AUDIO_FEATURE_*` mapping | `qtiaudio` Soong variables set in `device.mk` |
| `vendor.qti.hardware.fm@1.0` partition mismatch, then duplicate ninja rule | benz prebuilt dropped by `dedupe-vendor.py`; AOSPA's source build provides the vendor variant |
| `libgps.utils` undefined for `vendor/qcom/common/vendor/gps-legacy` | Folder is for kernels <= 5.4; skipped with a `.find-ignore` file (local, untracked). benz keeps its matched GNSS blobs instead of AOSPA's source HAL |
| Only modules named in `modules.load` were installed (would not boot: no qcom_scm, pinctrl, UFS PHY) | `BoardConfig.mk` ships every module and loads the listed ones |
| `generated_kernel_headers`, `qti_*_kernel_headers` | `kernel_headers` aliases written to `benz-kernel/Android.bp` by `build-kernel.sh package` |
| CneApp symlink name | Uses AOSPA's `CneApp.libvndfwk_detect_jni.qti_symlink` |
| `oplus-fwk-vibrator-lib` needs a `frameworks/base` visibility patch from op12's fork | Disabled in `hardware/oplus/oplus-fwk/Android.bp`; nothing here uses it |
| `oplus-fwk` packages not allowed in boot jars | Patterns added to `build/soong/scripts/check_boot_jars/package_allowed_list.txt` |
| AOSPA `sepolicy_vndr` has no `crow` policy (silently ignored) | Ported from LineageOS to `device/oneplus/benz/sepolicy/vendor`, minus what AOSPA already defines |
| Generic QTI display colour configs overrode the benz ones | Filtered in `device.mk` |
| `vendor.display.color@1.4-1.7` packaged twice | `dedupe-vendor.py` |
| `OplusEuicc` requires missing `EuiccPolicy` | Disabled in `hardware/oplus/packages/Euicc/Android.bp`; benz does not install it |
| `sigaction` redefined in HALs using kernel headers | `build-kernel.sh` cleans signal.h/eventpoll.h with bionic's `clean_header.py`; same applied to `benz-kernel` |
| Duplicate vendor AIDs | benz `config.fs` removed (in git history); AOSPA's `device/qcom/common/config*.fs` covers it. Differences: `xtwifi-client` loses its file capabilities, THALES_WEAVER id is 2916 (no such blob on benz) |
| `unknown type vendor_hal_perf_default` | Duplicate `hal_client_domain` line dropped from benz `hal_perf_default.te` |
| Duplicate system properties | benz display values win (filter in `device.mk`); AOSPA wins for `qcom_parser` and `enable_hwc_vds` in system_ext; `crow` added to the qdss_sw list in `vendor/qcom/opensource/usb/vendor_product.mk` (repo sync reverts) |
| `scsi/ufs/ioctl.h` not found | `ufsbsg.ufsframework=bsg` in `BoardConfig.mk` |
| `unknown type hal_lineage_touch_default` | Touch HAL types and services added in benz `sepolicy/vendor/generic/{hal_lineage_touch.te,service_contexts}` |
| `Failed to find abl.img` | vendor `Android.mk` used LineageOS's `add-radio-file-sha1-checked` (silently ignored in AOSPA); `dedupe-vendor.py` checks the sums and converts it to `add-radio-file` |
| VINTF: duplicate `qccsyshal` | benz `vintf/framework_manifest.xml` removed; `device/qcom/common` already adds the same entry. Offline `checkvintf` reports COMPATIBLE |

**Decision (user, 31 Dec):** ROM-only OTA, no firmware images. `BoardConfigVendor.mk` include commented out in `BoardConfig.mk`. Both slots need CPH2613 16.0.5.1301-level firmware before flashing.

## GitHub (branch `calcite`, remote `melkie`, github.com/Melkievalan35)

- `aospa_device_oneplus_benz`, `aospa_device_oneplus_benz-kernel`, `aospa_benz_local_manifests` (public)
- `aospa_vendor_oneplus_benz`, `aospa_hardware_oplus` (public forks). Push the vendor repo with `GIT_LFS_SKIP_PUSH=1`: its LFS files live on TheMuppets' server.
- Edits in other repos: `device/oneplus/benz/patches/apply.sh`, rerun after `repo sync`.

## Open questions

- `sound_trigger.primary.crow` is left out: no st-hal source is synced. LineageOS has `android_vendor_qcom_opensource_audio-hal_st-hal` (lineage-24.0) if hotword offload is wanted.

## 2027-01-01: first VM boot (AndVM) and media service fix
- User booted the ROM in the AndVM app: system_server, SystemUI and setup wizard start; WelcomeActivity hung (black screen) waiting for `media.player`.
- Cause: `mediaserver_dynamic.rc` defaults to `mediaserver32`, absent on this 64-bit-only build. benz does not use the common `media` component, which sets the property.
- Fix: `ro.mediaserver.64b.enable=true` in `device/oneplus/benz/properties/vendor.prop` (committed as 62f4268 and pushed).
- Rebuilt: `out/target/product/benz/aospa_benz-ota.zip`, sha256 `d7554de8a68c2cb143b7558064f4d3097155fd14f5489361c2716b6bab780b95`; payload hash, avb chain, checkvintf and 15 partitions all pass. Not booted yet.
- Both 2026-12-31 zips have this bug: do not flash them.
- Seen only in the VM so far: `workloadclassifier` crash (BackgroundServiceStartNotAllowedException), it was waiting for the perf HAL.
- If a real phone hangs early: `post-fs` waits for `vendor.all.modules.ready`, set by `vendor_modprobe.sh`; that never happens if the first module (`adsp_loader_dlkm`) fails to load.

## 2027-01-01: second VM log and Dolby SELinux fix
- AndVM with zip `d7554de8…` completed setup and reached the launcher (log evidence).
- Found by static check: `vendor.dolby.hardware.dms@2.0-service` and `vendor.dolby.media.c2@1.0-service` had no SELinux label, so init could not start them when enforcing. aospa-op12's hardware/oplus dropped those rules.
- Fix in `device/oneplus/benz/sepolicy/vendor/generic` (attributes, hal_dms.te, hal_dms_default.te, hwservice.te, hwservice_contexts, file_contexts). Committed as 40c7fd5 and pushed.
- Current zip sha256 `117258d03864a9842f2c8968ff5410e4f427e9a7a8b4dbb2fdf8a9a7ca53042b`; payload, avb, checkvintf, 15 partitions pass. Not booted on a phone. All earlier zips are superseded.
- Left alone: `iop@2.0` (disabled in rc) and `copyDcsOlog` have no transition; no contexts for `vendor.qti.qesdhal::IQesdhal` and `vendor.qti.hardware.wifi.wifilearner::IWifiStats`.
- Clean rebuild 2027-01-01 passed all checks: sha256 `a4187e88df4817ffc254765f279235bdd75bd3ea44bc5cebfee69f2143e9ddda`.

## 2027-01-01: fastbootd and flashing folder
- Recovery had no `fastbootd`; added to `device/oneplus/benz/device.mk` and rebuilt. Committed and pushed: Dolby rules 40c7fd5, fastbootd 1bf8f65.
- Current zip sha256 `099ebed917211fb02dc61819259555e407316411331aabba801c28741f1f2ba9`. Supersedes `a4187e88…`.
- Flashing: 16.0.5.1301 firmware goes to the other slot from our fastbootd. Not tried on a phone. Do not flash it over newer firmware.
