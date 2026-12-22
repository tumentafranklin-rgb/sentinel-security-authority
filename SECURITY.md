# Security Policy

## Scope

Sentinel Security Authority is a DevSecOps portfolio lab.

It demonstrates deterministic release policies,
cryptographic risk exception verification, revocation,
expiration enforcement and exact vulnerability matching.

## Security requirements

- Never commit private signing keys or credentials.
- Never bypass mandatory vulnerability policy.
- Never authorize CRITICAL vulnerability exceptions.
- Never authorize HIGH findings with available fixes.
- Never treat AI recommendations as release authorization.
- Never trust application-supplied approval identities
  without independent verification.

## Vulnerability reporting

Do not disclose credentials, private keys or sensitive
vulnerability evidence in public GitHub issues.

## Limitations

This repository is not an accredited production
security authority.

Production release authorization remains disabled.

The application and security authority repositories
are administered by the same account.
