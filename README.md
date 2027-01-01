# AOSPA calcite for OnePlus Nord CE4 (benz)

From the root of an AOSPA `calcite` checkout:

```bash
git clone https://github.com/Melkievalan35/aospa_benz_local_manifests .repo/local_manifests
repo sync -c -j8
(cd vendor/oneplus/benz && git lfs pull)
device/oneplus/benz/patches/apply.sh
source build/envsetup.sh && lunch aospa_benz-userdebug && m otapackage
```

Run `patches/apply.sh` again after every `repo sync`.
The OTA is ROM-only: flash OxygenOS 16.0.5.1301 firmware on both slots first.

See [HANDOFF.md](HANDOFF.md) for every change, resolved error and open question.
