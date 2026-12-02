# fogos local manifests

These overlays configure the Motorola fogos device and the source revisions used by the fogos-test-zone PenguinOS Celerity build.

- `01-device.xml` adds the device trees, kernel prebuilts, hardware dependencies, vendor blobs, and signing-key checkout.
- `02-source.xml` replaces selected Celerity source projects with fogos-test-zone forks.

## Set up the checkout

Use a GitHub account with access to the private fogos-test-zone repositories. For SSH, register your SSH key with GitHub.

```sh
git clone -b cnb git@github.com:fogos-test-zone/local_device_manifest.git .repo/local_manifests
repo sync -c
```

For HTTPS, configure Git to use your authenticated GitHub credentials. The following changes the device overlay remote to HTTPS as well.

```sh
gh auth login --hostname github.com --git-protocol https
gh auth setup-git --hostname github.com
git clone -b cnb https://github.com/fogos-test-zone/local_device_manifest.git .repo/local_manifests
sed -i 's|ssh://git@github.com/|https://github.com/|' .repo/local_manifests/01-device.xml
repo sync -c
```

For an existing checkout, back up its local manifests and install these two XML files in `.repo/local_manifests/`. Remove overlapping mappings from any existing `forks.xml` or Barista-generated `baristablend.xml` before syncing. If the build's Barista recipe regenerates conflicting entries, update that recipe to use the same repositories and branches as these overlays.

The Android checkout uses the fogos kernel prebuilts. The standalone Sedona kernel source is in [kernel_motorola_sm6375-6.1](https://github.com/fogos-test-zone/kernel_motorola_sm6375-6.1/tree/cnb).

## Build compatibility

`03-build-compat.xml` pins Settings and PenguinSystemUI to revisions compatible with the fogos framework fork. After syncing, apply the compatibility patches from the Android checkout root:

```sh
manifest_dir="$PWD/.repo/local_manifests"
git -C hardware/qcom/wlan am "$manifest_dir/patches/wlan.patch"
git -C vendor/qcom/common am "$manifest_dir/patches/gps.patch"
git -C vendor/qcom/opensource/softap am "$manifest_dir/patches/softap.patch"
```
