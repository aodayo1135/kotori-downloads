# Kotori downloads

Public preview builds for the Kotori lightweight chat client. Source code is maintained separately in the private `aodayo1135/kotori-chat` repository.

## Kotori 1.0.12 preview

Download the Android APK or Windows x64 EXE from the [v1.0.12-preview GitHub Release](https://github.com/aodayo1135/kotori-downloads/releases/tag/v1.0.12-preview). The release includes `SHA256SUMS.txt`.

This update addresses the four reported issues across the client and API: YouTube links now open in Kotori's in-app player rather than launching the default external browser; upload metadata stored as MySQL `TEXT` is decoded safely even when SQLx `Any` returns it as BLOB, fixing attachment-message responses and profile-image saves; and the earlier MySQL `SUM(size)` type mismatch fix is present in the current Production API (that server-side correction was already deployed in v1.0.11). The player endpoint validates 11-character video IDs and serves a restricted wrapper page.

Automated validation passed: `pnpm check`, 67 Vitest tests (1 skipped), 57 Rust tests, optimized Rust release build, Android APK build, and Windows x64 EXE build. The downloaded release artifacts matched their build-generated SHA-256 checksums; the APK archive integrity and Windows PE32+ x64 signature were verified. Production health and the new YouTube player route returned HTTP 200, and the Production homepage links to this release.

### Downloads

- **Android:** `Kotori-1.0.12-preview-android-test.apk` — 77,401,602 bytes. Test APK signed with the standard Android debug certificate; not a Google Play release. Your device may ask you to allow installation from the browser or file manager.
- **Windows:** `Kotori-1.0.12-preview-windows-x64.exe` — 11,750,912 bytes. Unsigned x64 executable; Windows SmartScreen may show a warning. WebView2 is required and is normally present on Windows 11.

### SHA-256

| File | Size | SHA-256 |
|---|---:|---|
| `Kotori-1.0.12-preview-windows-x64.exe` | 11,750,912 bytes | `c1e802a9133b70e0bcf0aa006d83b1ad0ea004d5a61fd4ce3d79edd0fc88a832` |
| `Kotori-1.0.12-preview-android-test.apk` | 77,401,602 bytes | `4255306b5e70a5692171500eaedd182254526dcadb7854244ba0fc6a2ac87240` |

### Verification notes and limitations

- Physical-device testing on Android and Windows has not been performed; automated build and binary-integrity checks are not a substitute for device testing.
- The Kotori website and chat interface are public by URL; the admin page uses a separate protected password. Private API protection remains enabled; only the four API/WebSocket gateway paths are public.
- Manus Support confirmed that WebDev does not publicly document guaranteed ingress-overwritten client-IP or country headers. Unless the exact headers and overwrite behavior are verified in the deployed container, forwarded values must not be trusted; IP and country can therefore remain `UNKNOWN`, and IP/CIDR/country block rules do not apply to unknown values.
- No old accounts, access logs, or chat data were migrated. Production private Storage round-trip and real-device operation have not been verified.
- Earlier Releases remain available in GitHub history. Older builds may point at a legacy API and are not recommended for this environment.
