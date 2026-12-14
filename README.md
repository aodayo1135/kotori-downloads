# Kotori downloads

Public test-release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — refreshed preview build

**Kotori 1.0.5 preview** includes the refreshed shared client UI and the current API/admin fixes. Download the Android or Windows build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.5-preview). The release includes `SHA256SUMS.txt`.

- Android: test APK signed with the standard Android Debug certificate; it is not a Google Play release. First install may require allowing APK installation from your browser or files app.
- Windows: unsigned x64 EXE. Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.
- The Kotori website and `/admin` management page require Owner access. The management page also requires its separate admin password. The client API remains exposed only through the four documented API and realtime gateway paths.
- Client IP and country remain `UNKNOWN` because the current ingress does not provide a verified, non-spoofable source. IP, CIDR and country block rules do not apply to unknown values.
- Old accounts, access logs and chat data were not migrated. The previous [v1.0.2 release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.2) remains a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.5-preview-windows-x64.exe` | 11,741,696 bytes | `3a0ae6216eb9ea0852be7e25e669f711f9f6c672faaccd2313029a882eb27359` |
| `Kotori-1.0.5-preview-android-test.apk` | 77,340,886 bytes | `bdb6274f30140241b11f3b021d342d5a94b21b26110dbbdbdded08eb541f1a38` |
