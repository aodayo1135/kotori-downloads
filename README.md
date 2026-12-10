# Kotori downloads

Public test-release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — refreshed preview build

**Kotori 1.0.4 preview** is built for the new API origin and refreshed with the production dependency security updates. Download the Android or Windows build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.4-preview). The release includes `SHA256SUMS.txt`.

- Android: test APK signed with the standard Android Debug certificate. It is not a Google Play release. First install may require allowing APK installation from your browser or files app.
- Windows: unsigned x64 EXE. Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.
- The Kotori website and `/admin` management page require Owner access. The management page also requires its separate admin password. The client API remains exposed only through the four documented API and realtime gateway paths.
- Client IP and country remain `UNKNOWN` because the current ingress does not provide a verified, non-spoofable source. IP, CIDR and country block rules do not apply to unknown values.
- Old accounts, access logs and chat data were not migrated. The previous [v1.0.2 release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.2) remains a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.4-preview-windows-x64.exe` | 11,740,160 bytes | `bf68b9f6cd11897108bf140e4f3515fd449bde7f80d28490c579860d7e0aa16c` |
| `Kotori-1.0.4-preview-android-test.apk` | 77,336,834 bytes | `46f2a4688cb7dcdf648953f3fd949a45efd8d2e68155181b65c816ae2acb08d9` |
