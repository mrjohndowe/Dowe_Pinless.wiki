# Backup Recovery Codes

Enrollment creates ten single-use recovery codes for authenticator-loss scenarios.

## Safe handling

- Store all codes offline in a protected password manager or physically secured printed copy.
- Keep them separate from the computer they can help unlock.
- Treat each unused code as a password.
- Never include codes in screenshots, logs, source control, issues, or chat messages.
- Replace the complete set if any code may have been copied, exposed, or lost.

## Implemented behavior

- Codes are generated from cryptographically secure randomness.
- Only a salted SHA-256 verification value is stored.
- Normalization is applied before verification.
- Successful use consumes the code before success is returned.
- A consumed code cannot be reused.
- Re-enrollment replaces the previous recovery-code set.

During proof-of-concept testing, retain an independent Windows password and separate recovery administrator account even when recovery codes have been verified.

