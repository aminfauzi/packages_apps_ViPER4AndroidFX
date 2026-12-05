# ViPER4Android

ViPER4Android 2.1.2 packaged for AOSP-based ROMs, with the ViPERFX_RE legacy
driver and the ViPERDSP engine built from source.

## Migration

This repository was renamed from `android_packages_apps_ViPER4AndroidFX` to
`android_packages_apps_ViPER4Android`, and the Soong module from
`ViPER4AndroidFX` to `ViPER4Android`. The old GitHub URL redirects, but
manifests should use the new name and path.

## Integration

1. Clone this repo to `packages/apps/ViPER4Android`.

2. Add the package to your device tree:

```Makefile
# ViPER4Android
PRODUCT_PACKAGES += \
    ViPER4Android
```

3. Add these entries to your device tree's `audio_effects.xml`:

```Xml
    <library name="v4a_re" path="libv4a_re.so"/>
    <effect name="v4a_standard_re" library="v4a_re" uuid="90380da3-8536-4744-a6a3-5731970e640f"/>
```

The module installs the app to `/system_ext/priv-app` and adds the
`MODIFY_AUDIO_ROUTING` privapp allowlist automatically. That permission is what
per-app mode uses on Android 14+ to read real audio session IDs without root.
Global mode is available in the app settings and does not need it.

This repository packages the legacy (non-AIDL) audio effect driver. It fits
devices whose vendor audio HAL exposes a HIDL effects factory, such as
`android.hardware.audio.effect@7.0`. Devices with an AIDL effects factory
(`android.hardware.audio.effect.IFactory`) need the AIDL driver instead.

## Components

- `prebuilts/ViPER4Android-2.1.2.apk`: official app release, shipped presigned.
- `libv4a_re`: ViPERFX_RE 2.1.2 legacy driver.
- `libv4a_re/ViPERDSP`: ViPERDSP engine, vendored from the commit pinned by
  ViPERFX_RE 2.1.2.

The app and the driver are a matched pair. Do not update one without the other.
See `UPSTREAM.md` for the exact commits and the bump procedure.

## Modes

- Per-app mode, the default, creates one effect per active audio session. It
  processes audio while an app plays and releases the effect when the session
  ends. On Android 14+ it needs `MODIFY_AUDIO_ROUTING`, which this package
  grants through the privapp allowlist.
- Global mode creates one effect on session 0, so it stays active for all
  output. It is the equivalent of the old always-on behavior and is opt-in in
  the app settings.

## Credits

- [llsl](https://github.com/likelikeslike) for ViPER4Android 2.x, ViPERFX_RE
  and ViPERDSP
- [Iscle](https://github.com/iscle) and
  [Martmists](https://github.com/Martmists-GH) for the original reverse
  engineering
- [Thomas W.](https://github.com/pittvandewitt) and
  [Iscle](https://github.com/iscle) for the original application
- [WSTxda](https://github.com/WSTxda) for the previous ViPER4Android FX
  redesign that this package shipped before 2.1.2
- [Project Material](https://t.me/projectmaterial) for components used in the
  previous redesign

## Licensing

- `libv4a_re` and ViPERDSP: GPL-2.0. See `libv4a_re/LICENSE`.
- The app: GPL-3.0. See `prebuilts/LICENSE.ViPER4Android`.
- Upstream sources: https://github.com/likelikeslike/ViPER4Android and
  https://github.com/likelikeslike/ViPERFX_RE
