# Security

Dowe Pinless operates in a security-sensitive Windows sign-in path and remains experimental. It requires threat modeling, adversarial testing, code review, signed distribution, recovery drills, and independent security assessment before production use.

## Implemented proof-of-concept controls

- Machine-scope DPAPI protection for CNG-generated 160-bit TOTP seeds
- RFC 6238 HMAC-SHA-1, six-digit values, 30-second periods, and a one-step drift window
- Persisted rejection of previously accepted TOTP counters
- Ten single-use recovery codes stored as salted SHA-256 hashes
- Constant-time comparison for TOTP digits and recovery-code hashes
- Persisted per-account failed-attempt delay
- Bounded, versioned local named-pipe requests
- Built-in Windows credential providers remain enabled

## Known gaps

- Named-pipe client identity must be bound to the requested account.
- Stored records need authenticated framing, stronger ACL guarantees, rollback protection, and transactional updates.
- Production-safe event logging and redaction tests are not implemented.
- Domain, Microsoft Entra ID, time-change, accessibility, localization, upgrade, and recovery behavior require testing.
- The provider validates a factor but does not perform TOTP-only Windows logon.

Never disclose suspected vulnerabilities through public issues. A private reporting process must be established before external testing.

