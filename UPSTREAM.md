# Upstream pins

| Component | Repository | Pin |
| --- | --- | --- |
| App | likelikeslike/ViPER4Android | tag 2.1.2, commit 99dcea9bb001e9b756659bce1702be92e1234e4a |
| Driver | likelikeslike/ViPERFX_RE | tag v2.1.2, commit 997a6e97e65543965fac4c90a91f4ad11bda7ed1 |
| DSP | likelikeslike/ViPERDSP | commit f515736383586c6cc62990a517b8d1b809b92d03 |

The ViPERDSP commit is the one ViPERFX_RE v2.1.2 points to through its
submodule.

App APK: `prebuilts/ViPER4Android-2.1.2.apk`

SHA-256: `e53c3b9d6594e74961e66997a1b8b54736dfc0748f283a2ad47a384e8d3d9bae`

## Bumping

1. Pick a matching app and ViPERFX_RE release. They share a version and a
   parameter protocol; never mix versions.
2. Replace the APK in `prebuilts/` and update the APK path in `Android.bp`, plus
   `VERSION_CODE` and `VERSION_NAME` in `libv4a_re/Android.bp`.
3. Replace `libv4a_re/src` with the `src` directory from the ViPERFX_RE tag.
4. Replace `libv4a_re/ViPERDSP` with the ViPERDSP commit pinned by that
   ViPERFX_RE tag.
5. Update this file, then build and flash.

The driver in this repo is the legacy (non-AIDL) variant from ViPERFX_RE. The
AIDL driver source is not published in ViPERFX_RE at v2.1.2 and is not used by
this package.

## Why these pins

- ViPER4Android 2.1.2 is the current stable app release.
- ViPERFX_RE v2.1.2 is the matching driver release and uses ViPERDSP as a
  submodule.
- The app repository's `main` branch and the ViPERFX_RE `dev` branch were two
  commits ahead of the 2.1.2 tags when this package was updated. The tags are
  the tested pair, so they are pinned here.
