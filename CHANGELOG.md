# Changelog

All notable changes to this package are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
semantic versioning.

## [0.1.0] - 2026-12-29

First release. Targets PickleScript 0.4.2.

### Added

- HS256, HS384 and HS512 signing and verification with the caller-pinned
  algorithm.
- Constant-time signature comparison via `std.crypto.constantTimeEquals`.
- `exp` and `nbf` validation with explicit time and leeway (`verifyAt`), plus a
  non-throwing `tryVerifyAt`.
- `payloadOf` unverified decode for display and key-id hints.
- `claim`, `issuerIs` and `audienceIs` helpers, with array audiences supported.
- Token size cap (16 KiB) and NUL rejection before decoding.
- 20 tests, including the canonical jwt.io vector, tampering, algorithm
  confusion, `alg: none`, expiry and leeway, malformed and oversized tokens.

[0.1.0]: https://github.com/pickle-foundation/pickle-jwt/releases/tag/v0.1.0
