# pickle-jwt

HMAC-signed JSON Web Tokens for [PickleScript](https://picklescript.xyz):
HS256, HS384 and HS512, claim validation, and no algorithm confusion.

- **Package:** `vilnisgrinbergs2000/pickle-jwt`
- **Version:** 0.1.0
- **License:** MIT
- **Toolchain:** PickleScript 0.4.2 or newer (`pickle 0.4.2`)

## Install

```sh
pklc add vilnisgrinbergs2000/pickle-jwt
```

## Quick start

```pickle
import { sign, verify, claim } from pickle_jwt
import { Json, parse } from std.json

fn main() {
    let claims = parse("{{\"sub\":\"user-42\",\"exp\":1900000000}}").unwrapOr(Json.JNull)
    let token = sign(claims, bytes("secret-from-env"), "HS256")

    let payload = verify(token, bytes("secret-from-env"), "HS256")
    match (claim(payload, "sub")) {
        case some(Json.JStr(sub)) -> println("hello " + sub)
        case _ -> println("no subject")
    }
}
```

## API

| Function | Result |
| --- | --- |
| `sign(claims: Json, key: List<byte>, algorithm: string) -> string` | Sign a claims object. |
| `verify(token, key, algorithm) -> Json` | Verify at the current time. Throws on failure. |
| `verifyAt(token, key, algorithm, now, leeway) -> Json` | Verify at an explicit Unix time with leeway seconds. |
| `tryVerifyAt(token, key, algorithm, now, leeway) -> Json?` | Non-throwing form. |
| `payloadOf(token) -> Json?` | Decode without verifying. **Never authorises anything.** |
| `claim(payload, name) -> Json?` | Read one claim. |
| `issuerIs(payload, expected) -> bool` | Compare `iss`. |
| `audienceIs(payload, expected) -> bool` | Compare `aud`, string or array. |
| `nowSeconds() -> int` | Current Unix time. |

`sign` accepts any JSON object. `verify` and `verifyAt` return the claims object
and reject non-object payloads.

## Security

- **The caller pins the algorithm.** `verify` takes the expected algorithm and
  requires the token header to match exactly. `alg: none` and
  HS256-as-HS512 confusion fail. `RS*`, `ES*` and `none` are rejected.
- **Signatures are compared in constant time** with `std.crypto.constantTimeEquals`,
  after a length check.
- **Tokens are size-capped** at 16 KiB and NUL bytes are rejected before any
  decoding, so a hostile token cannot force large allocations.
- **`exp` and `nbf` are validated** when present and must be numbers; leeway is
  clamped to zero or more. `iat` is informational.
- **Nothing is encrypted.** The payload is base64url, readable by anyone. Do not
  put secrets in a token.
- **`payloadOf` is unverified.** It exists for display and `kid` hints. Treat
  its output as untrusted input.

`iss`, `aud`, roles and scopes are application policy. `issuerIs` and
`audienceIs` cover the common checks, but a token that passes them still needs
your own authorisation decision.

## Testing

```sh
pklc test
```

The suite covers the canonical jwt.io vector, all three algorithms, tampering,
wrong keys, algorithm confusion, `alg: none`, expiry and leeway, `nbf`,
malformed and oversized tokens, non-object payloads, and the claim helpers.

## License

MIT. See [LICENSE](LICENSE).
