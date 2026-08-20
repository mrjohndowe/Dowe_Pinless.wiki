# Architecture

The authoritative architecture documentation is maintained in [`docs/Architecture.md`](https://github.com/mrjohndowe/Dowe_Pinless/blob/main/docs/Architecture.md).

## Components

- The V2 Credential Provider DLL owns the LogonUI tile and short-lived input.
- A versioned, fixed-size local named-pipe protocol carries bounded validation requests.
- A LocalSystem service decrypts the enrolled seed, validates TOTP or recovery input, and updates persistent security state.
- The enrollment utility creates the TOTP seed, emits an `otpauth://` enrollment payload, creates recovery codes, and verifies enrollment.

## Authentication boundary

A Windows Credential Provider gathers and serializes credentials; it is not an LSA authentication package. Validating a TOTP does not produce a Windows password, Windows Hello private key, or logon token. The current proof of concept therefore validates Dowe Pinless input but intentionally leaves final sign-in to a built-in Windows provider.

## Local security boundary

The provider does not receive stored seeds or recovery hashes. The service performs validation and returns only a result value. Sensitive values must never enter logs, telemetry, diagnostics, or crash reports.

