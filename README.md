# OrangeFox Action Builder
Compile custom OrangeFox Recovery for any supported device using GitHub Actions.

## Supported Branches
| Manifest branch | Lunch target |
|---|---|
| `14.1` | `twrp_<codename>-ap2a-eng` |
| `12.1` | `twrp_<codename>-eng` |

`16.0` can also be selected, but is untested.

## How to Use
1. Fork or use this repository.
2. Go to the **Actions** tab > select **OrangeFox - Build MIUI / HyperOS** (prebuilt kernel in the device tree) or **OrangeFox - Build AOSP** (separate kernel tree) > click **Run workflow**.
3. Fill in the workflow inputs:
   - **MANIFEST_BRANCH**: `14.1` or `12.1`
   - **DEVICE_TREE**: `https://github.com/<user>/<device_tree>`
   - **DEVICE_TREE_BRANCH**: leave empty to use `fox_<MANIFEST_BRANCH>`, e.g. `fox_12.1`
   - **DEVICE_PATH**: `device/<vendor>/<codename>`
   - **DEVICE_NAME**: `<codename>`
   - **BUILD_TARGET**: `recovery`, `boot` or `vendorboot`
   - **KERNEL_TREE**, **KERNEL_TREE_BRANCH**, **KERNEL_PATH**: AOSP workflow only
4. Click **Run workflow**. The finished recovery `.img` and flashable `.zip` will be published directly under **Releases**.

## Private Device Trees
The MIUI / HyperOS workflow can build from a private device tree. Add a read-only deploy key to the device tree repository and save its private key in this repository as the `DEVICE_TREE_KEY` secret. Build logs and releases are still as visible as this repository.

## Features
- Automatic workspace cleanup (`slimhub_actions` + `.repo` pruning) to prevent "out of disk space" errors on GitHub Actions runners.
- Uploads `OrangeFox*.img`, `OrangeFox*.zip`, and the built partition image directly to GitHub Releases.
