# Sentinel Security Authority Trust Model

## Purpose

Provide a logically separated security governance
boundary for the Sentinel DevSecOps portfolio lab.

## Security principles

1. Default deny.
2. Least privilege.
3. Separation of duties.
4. Explicit and verifiable trust.
5. Immutable artifact identity.
6. Fail-closed security enforcement.
7. Auditable security decisions.

## Roles

### Application Developer

- Develops application code.
- Builds container artifacts.
- Submits vulnerability evidence.
- Requests risk exceptions.
- Cannot independently authorize release.

### Security Approver

- Reviews vulnerability evidence.
- Evaluates compensating controls.
- Signs narrowly scoped risk exceptions.
- Cannot approve their own requests.

### Release Authority

- Verifies artifact identity.
- Enforces mandatory security policy.
- Verifies signatures and trusted identities.
- Checks expiration and revocation.
- Denies release when mandatory controls fail.

## Mandatory policy

- CRITICAL findings cannot be exempted.
- HIGH findings with available fixes cannot be exempted.
- HIGH findings without reported fixes require review.
- Exceptions must be narrowly scoped and time limited.
- Invalid or missing evidence must prevent release.
- Private signing keys must never enter source control.
- AI-generated recommendations cannot authorize releases.

## Trust boundaries

Application-provided evidence is untrusted until verified.

A valid digital signature does not establish authorization
without an independently trusted signing identity.

A matching report hash establishes consistency, not
independent evidence authenticity.

## Portfolio limitations

Both repositories are controlled by the same account.

This implementation demonstrates logical separation,
not independently administered organizational authority.

Production release authorization remains disabled.
