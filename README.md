# SGG Haptic TestLab distribution

Windows preview builds: [Releases](https://github.com/romanilyin/sgg-haptic-base/releases).

## Сообщить о геймпаде / Report a controller

1. В TestLab откройте «Все устройства» и выберите геймпад. Если модель не распознана, укажите название с корпуса.
2. Если проверяли вибрацию, отметьте результаты и нажмите «Сохранить отчёт (JSON)». Если нужны только сведения о модели, нажмите «Сохранить профиль (JSON)».
3. [Создайте отчёт](https://github.com/romanilyin/sgg-haptic-base/issues/new?template=controller-report.yml) и **сразу приложите** файл `gamepad-*.json` из `ControllerReports`. Укажите подключение (USB, Bluetooth или приёмник) и режим X/D, если есть. Для разных режимов сохраните отдельные отчёты.

Select the device, save its profile or test report, and attach the JSON when opening the issue. [Report JSON Schema v1](schema/controller-report-v1.schema.json). A mapping draft is not a device report.

**Issues and attachments are public.** Check the file before attaching it; do not include personal data or serial numbers. TestLab saves reports only when requested, on your device. Reports are reviewed before adding entries and are not copied as-is into the catalog.

## Full catalog

[full.json](catalog/full.json) contains all VID:PID entries used by TestLab: built-in SGG profiles, the generated SDL-derived index, and reviewed additions. An ID can be shared by different devices or modes. Virtual devices and receivers do not identify a physical controller. A match does **not** prove that vibration works.

[Catalog manifest](catalog/manifest.json) · [Catalog schema](schema/catalog-v1.schema.json) · [Manifest schema](schema/manifest-v1.schema.json) · [Third-party notices](catalog/THIRD-PARTY-NOTICES.md)

The manifest and numbered snapshots are the TestLab update endpoints; full.json mirrors the current snapshot for direct browsing and download. Published files are never replaced in place. To correct or roll back the data, publish a new, higher-numbered snapshot; clients do not downgrade a cached catalog.

## Observed on hardware

[observed-windows.json](catalog/observed-windows.json) are reviewed summaries of real-device checks. Each result applies only to the recorded mode, connection and backend. “Not tested” does not mean “does not work.” The observations do not change app behavior or automatically verify devices.
