# Kotori downloads

Public test-release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — refreshed preview build

**Kotori 1.0.6 preview** contains the refreshed client UI and the latest audited app/API/admin fixes. Download the Android or Windows build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.6-preview). The release includes `SHA256SUMS.txt`.

- Android: test APK signed with the standard Android Debug certificate; it is not a Google Play release. First install may require allowing APK installation from your browser or files app.
- Windows: unsigned x64 EXE. Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.
- The Kotori website and chat interface are public by URL; the admin page uses a separate protected password. Private API protection remains enabled; only the four API/WebSocket gateway paths are public.
- Client IP and country remain `UNKNOWN` because the ingress does not provide a verified, non-spoofable source. IP, CIDR, and country block rules do not apply to unknown values.
- No old accounts, access logs, or chat data were migrated. Production private Storage round-trip and real-device operation have not been verified; automated synthetic attachment tests passed.
- Earlier Releases remain available in GitHub history. v1.0.2 is a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.6-preview-windows-x64.exe` | 11,743,744 bytes | `dba46c5cd0c8eb45f6d6d98abe3bc6a31afa6c034023a0279d4596863f5f5643` |
| `Kotori-1.0.6-preview-android-test.apk` | 77,351,310 bytes | `1f13460e730afae76d0438d2941d56b2b3a9b184ea343967d4aaea9bfaa9fdb1` |
