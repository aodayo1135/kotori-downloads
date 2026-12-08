# Kotori downloads

Public test-release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — refreshed preview build

**Kotori 1.0.3 preview** is built for the new API origin and refreshed with the production dependency security updates. Download the Android or Windows build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.3-preview). The release includes `SHA256SUMS.txt`.

- Android: test APK signed with the standard Android Debug certificate. It is not a Google Play release. First install may require allowing APK installation from your browser or files app.
- Windows: unsigned x64 EXE. Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.
- The Kotori website and `/admin` management page require Owner access. The management page also requires its separate admin password. The client API remains exposed only through the four documented API and realtime gateway paths.
- Client IP and country remain `UNKNOWN` because the current ingress does not provide a verified, non-spoofable source. IP, CIDR and country block rules do not apply to unknown values.
- Old accounts, access logs and chat data were not migrated. The previous [v1.0.2 release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.2) remains a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.3-preview-windows-x64.exe` | 11,740,160 bytes | `57b3df8b82786d0f57bbbe3f1cf4e13d37361ff59d2b6881d533e93c250441af` |
| `Kotori-1.0.3-preview-android-test.apk` | 77,336,834 bytes | `eaa096f3dacd40a8aa04fbfde5a02655a1abe1f410851a7a74a9068ac93fe2da` |
