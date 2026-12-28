# Local Manifests — CostumofXun (LineageOS 24.0 Enhanced, `xun`)

Manifest lokal untuk membangun edisi **Tablet Enhanced** Xiaomi Redmi Pad SE (`xun`, SM6225) di atas **Base Bersih Vanilla** milik [`utrcepu`](https://github.com/utrcepu/local_manifests).

## Prinsip Isolasi
- Seluruh repo Base Bersih (`xun`, `xun-kernel`, `vendor`, `sepolicy`, dan 9 fork `lineage-24.0-xun`) tetap diambil langsung dari `utrcepu/*` tanpa duplikasi.
- Seluruh tambahan Enhanced berada di organisasi `CostumofXun/*`:
  - [android_device_xiaomi_xun-extra](https://github.com/CostumofXun/android_device_xiaomi_xun-extra) (`device/xiaomi/xun-extra`, `soong_namespace` terpisah)
  - [packages_apps_LMOFreeform](https://github.com/CostumofXun/packages_apps_LMOFreeform) (`packages/apps/LMOFreeform`)

## Cara Build
```bash
mkdir -p lineage-24.0/.repo/local_manifests && cd lineage-24.0
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
curl -fsSL https://raw.githubusercontent.com/CostumofXun/local_manifests/lineage-24.0/xun-enhanced.xml \
  -o .repo/local_manifests/xun-enhanced.xml
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune -j4
bash device/xiaomi/xun-extra/prebuilt/FossifyGallery/fetch_fossify.sh
source build/envsetup.sh
lunch lineage_xun_enhanced-cp2a-userdebug
m bacon -j6
```

Untuk build Base Bersih kembali dalam tree yang sama:
```bash
lunch lineage_xun-cp2a-userdebug
m installclean && m bacon -j6
```
