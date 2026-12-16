# Kotori downloads

Public test-release files for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## New Manus environment — refreshed preview build

**Kotori 1.0.8 preview** adds another safeguard after the reported send stall remained in v1.0.7: the client now returns from a pending send after 25 seconds even when `fetch` ignores `AbortController.abort()`, while preserving the draft and safe same-request-ID retry. Six targeted regression tests and `pnpm check` passed. Authenticated Production sends and physical-device retry behavior have not been verified, so this preview does not guarantee every send failure is resolved. Download the Android or Windows build from the [GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.8-preview); it includes `SHA256SUMS.txt`.

- Android: test APK signed with the standard Android Debug certificate; it is not a Google Play release. First install may require allowing APK installation from your browser or files app.
- Windows: unsigned x64 EXE. Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.
- The Kotori website and chat interface are public by URL; the admin page uses a separate protected password. Private API protection remains enabled; only the four API/WebSocket gateway paths are public.
- Client IP and country remain `UNKNOWN` because the ingress does not provide a verified, non-spoofable source. IP, CIDR, and country block rules do not apply to unknown values.
- No old accounts, access logs, or chat data were migrated. Production private Storage round-trip and real-device operation have not been verified; automated synthetic attachment tests passed.
- Earlier Releases remain available in GitHub history. v1.0.2 is a legacy build for the old API origin and is not compatible with this environment.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.8-preview-windows-x64.exe` | 11,744,256 bytes | `61e018ee61e4de65facbefb8659cb13a833f7492c4e66bf4969320fb2b270ccc` |
| `Kotori-1.0.8-preview-android-test.apk` | 77,353,218 bytes | `6f43f57a5f4b847297aff39af8f5963b4723cf9ea0e1dcd2246c19a7020e14c4` |
