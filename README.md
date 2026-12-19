# SGG Haptic TestLab distribution

Windows preview builds: [Releases](https://github.com/romanilyin/sgg-haptic-base/releases).

## Сообщить о геймпаде / Report a controller

1. В TestLab откройте «Все устройства» и выберите геймпад. Если модель не распознана, укажите название с корпуса.
2. Если проверяли вибрацию, отметьте результаты и нажмите «Сохранить отчёт (JSON)». Если нужны только сведения о модели, нажмите «Сохранить профиль (JSON)».
3. [Создайте отчёт](https://github.com/romanilyin/sgg-haptic-base/issues/new?template=controller-report.yml) и **сразу приложите** файл `gamepad-*.json` из `ControllerReports`. Укажите подключение (USB, Bluetooth или приёмник) и режим X/D, если есть. Для разных режимов сохраните отдельные отчёты.

Select the device, save its profile or test report, and attach the JSON when opening the issue. [Report JSON Schema v1](schema/controller-report-v1.schema.json). A mapping draft is not a device report.

**Issues and attachments are public.** Check the file before attaching it; do not include personal data or serial numbers. TestLab saves reports only when requested, on your device. Reports are reviewed before adding entries and are not copied as-is into the catalog.

## Catalog

The [manifest](catalog/manifest.json) points to the full VID:PID catalog used by TestLab: built-in SGG profiles, the generated SDL-derived index, and reviewed additions. See [third-party notices](catalog/THIRD-PARTY-NOTICES.md) for source revisions and licenses.

An ID can be shared by different devices or modes. Virtual devices and receivers are not physical controller identifications. A match does not prove that vibration works.

[Windows compatibility observations](catalog/compatibility-windows.json) are separate, reviewed summaries of actual tests. Each result applies only to its tested mode, transport and backend. They are not raw reports and do not control the app or mark other devices as verified.

[Catalog schema](schema/catalog-v1.schema.json) · [Manifest schema](schema/manifest-v1.schema.json). The manifest carries the schema, version and SHA-256 of the referenced snapshot. Published snapshots are not modified in place; corrections use a new version.
