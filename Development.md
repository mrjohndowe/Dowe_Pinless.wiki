# Development

## Solution layout

- `src/Common` — TOTP, secure storage, IPC, and shared security primitives
- `src/Service` — LocalSystem validation service and request handling
- `src/CredentialProvider` — V2 Windows Credential Provider DLL and tile
- `src/Enrollment` — enrollment and validation utility
- `installer` — explicit installation and removal scripts
- `docs` — authoritative architecture and operational documentation

## Build target

Use Visual Studio 18 with the Desktop development with C++ workload, MSVC v145, and a Windows 10/11 SDK. Build `DowePinless.sln` using `Release|x64`.

## Development rules

- Work in a disposable VM and preserve an independent recovery route.
- Keep built-in Windows credential providers enabled.
- Do not log TOTP seeds, entered codes, recovery codes, hashes, DPAPI blobs, QR payloads, or raw IPC messages.
- Test malformed input, clock drift, replay, recovery-code reuse, account authorization, service failure, upgrades, rollback, and uninstall.
- Fail closed: internal errors must never produce successful validation.

## Commit convention

The release workflow derives changelog entries from Conventional Commits. Examples:

- `feat: render enrollment QR codes`
- `fix: reject malformed IPC requests`
- `docs: clarify break-glass recovery`
- `security: bind pipe clients to accounts`

