# SGG Haptic TestLab

**English** · [Русский](docs/ru/README.md)

A Windows test bench for gamepad input and vibration. You can check buttons, sticks, triggers and rumble, then save an observation as JSON.

## License

SunGearGames’ own materials in this repository and the SGG Haptic TestLab builds published here are licensed under the [Stinger Royalty-Free EULA 1.0](https://github.com/romanilyin/stinger-licenses) ([full terms in English](https://github.com/romanilyin/stinger-licenses/blob/main/LICENSES/LicenseRef-Stinger-Royalty-Free-EULA-1.0.md)). You may use them as part of commercial end products, such as games and apps, without royalties. Keep the required notices and attribution. Do not redistribute or sell the licensed materials or their derivatives as standalone products. [Third-party materials](catalog/THIRD-PARTY-NOTICES.md) remain under their own licenses.

Required attribution: **SGG Haptic TestLab © 2026 ROMAN ILYIN.** Canonical repository: [romanilyin/sgg-haptic-base](https://github.com/romanilyin/sgg-haptic-base).

## Quick start

1. Download the Windows x64 ZIP from [Releases](https://github.com/romanilyin/sgg-haptic-base/releases), extract it, and run `Haptic-TestLab.exe`. No installer is needed. Bilingual builds let you switch between English and Russian in the app.
2. Open **All devices**, pick the controller and note the connection: USB, Bluetooth or wireless receiver. If your controller has an X/D switch, test each mode separately.
3. Open **Testing → Input tests** and choose a check. Use the mouse to operate the app; gamepad buttons and axes are only measured, not used as commands. Controls that do not appear are not necessarily broken: the current connection mode or driver might not expose them.
4. In the vibration test, start with a short pulse at low intensity. Mark whether you felt it. Only mark cues you actually tried. Press **Esc** to stop output.

**Input overview:** see both sticks, triggers and buttons together. Open a stick test to measure its resting position for two seconds or trace an edge sweep. If the controller is drawn with the wrong button layout, choose Xbox, PlayStation or Nintendo; this changes the display only, not the input mapping.

**DualSense sensors (Windows, USB):** under Input Check, open Gyro and Tilt or Touchpad. Hold the controller still for a gravity-based tilt estimate. Touchpad shows up to two live contacts. Bluetooth and other models are not supported by these checks yet.

**Joy-Con on Windows:** TestLab combines one connected left and one right Joy-Con automatically. With several candidates, choose the halves manually. The split command keeps them separate for the rest of the session. In Input testing, each half has its own pitch and roll. If a dial has no data, move that half’s stick or press a button once, then hold it steady.

Nintendo Switch 2 Pro USB support is experimental. It does not install a driver or imply Bluetooth support.

## Report a controller

1. In either testing tab, use **Save JSON** to include the input observations and vibration answers so far for the selected controller. Use **Mark input as checked** after you have verified the controls; partial observations can still be saved. If the device is new or misidentified, also enter the model printed on it.
2. [Open a controller report](https://github.com/romanilyin/sgg-haptic-base/issues/new?template=controller-report.yml) and **attach the `gamepad-*.json` from `ControllerReports`**. Include the connection, X/D mode if applicable, and what worked or failed. A mapping draft is not a controller report.
3. **Issues and attachments are public.** Check the file for personal information before uploading it. TestLab saves reports on your device; it does not upload them. We review observations before adding them to the public catalog.

[Report JSON Schema v1](schema/controller-report-v1.schema.json)

## Full catalog

[full.json](catalog/full.json) lists all catalogued VID:PID associations, from built-in SGG profiles, the generated SDL-derived index and reviewed additions. IDs can be shared by different devices or modes. A virtual device or a receiver does not identify a physical controller. A match does **not** prove that vibration works.

[Catalog manifest](catalog/manifest-v2.json) · [Catalog schema](schema/catalog-v1.schema.json) · [Manifest schema](schema/manifest-v2.schema.json) · [Third-party notices](catalog/THIRD-PARTY-NOTICES.md)

New TestLab builds fetch the stable file full.json via manifest v2. Publish the data and manifest together with a higher version; clients do not downgrade a cached catalog. The older manifest.json and catalog-2.json are kept for already distributed builds. catalog-2.json is a frozen compatibility snapshot, not another catalog.

## Observed on hardware

[observed-windows.json](catalog/observed-windows.json) contains reviewed summaries of real-device checks. Each result applies only to the recorded mode, connection and backend. “Not tested” does not mean “does not work.” These observations do not change app behavior or automatically verify devices.
