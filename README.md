# unofficial_devices — MistOS OTA manifests (husky)

OTA update manifests consumed by the in-ROM MistOS Updater.

- Branch: `17` (Android 17)
- Path: `GAPPS/husky.json` (one object under `response[]`)

Each release: upload the ROM zip to a direct-download host, then update
`GAPPS/husky.json` (filename, download URL, timestamp, md5, size). The updater
offers a build when its `timestamp` exceeds the device's `ro.build.date.utc`.
