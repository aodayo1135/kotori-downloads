# Kotori downloads

Public release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — preview build

**Kotori 1.0.3 preview** is built for the new API origin. Download the Windows or Android test build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.3-preview). SHA-256 values are attached as `SHA256SUMS.txt` and recorded below.

- Android: test APK; Android v2 signing block detected and signed by the standard Android Debug certificate. This is not a Google Play release. First install may require allowing APK installation from your browser/files app.
- Windows: unsigned x64 EXE; Windows SmartScreen may show a warning. WebView2 is required (normally present on Windows 11).
- The website and management console remain Owner-only. The client API is exposed only through the documented API and realtime gateway paths; this preview is not a promise that Owner setup or all production storage/security checks are complete.
- Old accounts, access logs, and chat data were not migrated. The previous `v1.0.2` release remains a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.3-preview-windows-x64.exe` | 11,739,648 bytes | `ffbb11bc19fdd1c372287807a3a319f0e4109b3a9f7ba712d8040962dafdca5f` |
| `Kotori-1.0.3-preview-android-test.apk` | 77,336,714 bytes | `840ad5e5f4c659b0577584a81d996832ff8ccee361f139deb985eb69c64a2030` |

## Legacy release

The [Kotori 1.0.2 release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.2) remains available as a legacy build for the previous API origin. Do not treat it as compatible with the new Manus environment.
