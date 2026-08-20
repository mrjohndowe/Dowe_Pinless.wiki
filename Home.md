# Dowe Pinless

Dowe Pinless is an experimental Windows 10/11 V2 Credential Provider proof of concept for validating RFC 6238 TOTP values and single-use backup recovery codes.

The current provider validates a Dowe Pinless code through a LocalSystem service, then requires the user to complete sign-in with a built-in Windows provider. It does not yet perform TOTP-only interactive Windows logon.

> Do not install Dowe Pinless on a sole workstation or use it as the only recovery path. Develop and test in a disposable virtual machine with a snapshot, a separate administrator account, and a tested Windows password.

## Documentation

- [[Architecture]] — components, security boundary, cryptography, and the Windows logon limitation
- [[Operations]] — prerequisites, installation, enrollment, validation, recovery, and removal
- [[Security]] — implemented controls, known gaps, and production exit criteria
- [[Backup Recovery Codes|Backup-Recovery-Codes]] — generation, storage, use, and replacement
- [[Development]] — solution layout, build targets, testing priorities, and contribution conventions
- [[Changelog]] — notable project changes

The automated wiki workflow replaces this page with the current project `README.md` when publishing.

