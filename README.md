# Kotori downloads

Public test-release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — refreshed preview build

**Kotori 1.0.7 preview** focuses on reliable message sending: it keeps the draft when the response is uncertain, stops stalled requests after 25 seconds, and safely retries with the same request ID to avoid duplicate messages. Download the Android or Windows build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.7-preview). The release includes `SHA256SUMS.txt`.

- Android: test APK signed with the standard Android Debug certificate; it is not a Google Play release. First install may require allowing APK installation from your browser or files app.
- Windows: unsigned x64 EXE. Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.
- The Kotori website and chat interface are public by URL; the admin page uses a separate protected password. Private API protection remains enabled; only the four API/WebSocket gateway paths are public.
- Client IP and country remain `UNKNOWN` because the ingress does not provide a verified, non-spoofable source. IP, CIDR, and country block rules do not apply to unknown values.
- No old accounts, access logs, or chat data were migrated. Production private Storage round-trip and real-device operation have not been verified; automated synthetic attachment tests passed.
- Earlier Releases remain available in GitHub history. v1.0.2 is a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.7-preview-windows-x64.exe` | 11,744,768 bytes | `8a01765e261cbc728b539e53eb68b36e41fb798965c39f4c60f7bd9fd79a2b3c` |
| `Kotori-1.0.7-preview-android-test.apk` | 77,352,306 bytes | `8d3460cb813a1bdc527e4fe131eb180e9e054f9815f84f2cd8c9fd3ee469009d` |
