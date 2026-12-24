# valk-jwt

JSON Web Tokens for [Valk](https://valk-lang.dev): signing, and verifying that refuses everything
it should. Purely written in Valk, with no os-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-jwt
```

## Example

```rust
use jwt
use valk.core

class Session {
    sub: String
    role: String
}

let secret = core.getenv("SESSION_SECRET") ! panic("SESSION_SECRET is not set")

// A token for an hour
let token = jwt.encode_of(Session { sub: "user-1", role: "admin" }, secret, jwt.Algorithm.hs256, 3600)

// Reading one, which checks the signature, the algorithm and the time
let session = jwt.decode_to[Session](token, secret) ! {
    if E is .expired : return "your session has ended"
    return "that token is not valid"
}
println(session.role)
```

`jwt.encode` and `jwt.decode` do the same with a `json.Value` and a `Claims`, for claims that are
not a fixed shape. For custom headers (`typ`, `cty`, custom JOSE parameters), `nbf`, `jti`, or
fallible error handling without panics, use `jwt.encode_with` / `jwt.encode_of_with` with
`EncodeOptions` and `jwt.sign_with` / `jwt.sign_of_with` with `SignOptions`.

## What it checks

`decode` and `verify` refuse a token unless all of this holds, and say which check failed:

| variant | meaning |
| --- | --- |
| `signature` | the signature does not belong to this token and this secret/key |
| `algorithm` | the token was signed with another algorithm than the one(s) expected |
| `expired` | `exp` has passed, or `iat` exceeds `max_age_seconds` |
| `not_yet_valid` | `nbf` (or `iat` when `max_age_seconds` is set) lies in the future |
| `claim` | a required claim (`exp`, `nbf`, `iat`, `aud`, `iss`, `sub`, `typ`) is missing, mismatched, or has an invalid RFC 7519 type |
| `syntax` | oversized token, not three parts, invalid unpadded base64url, non-object or overly complex JSON, or an unsupported `crit` header |
| `key` | empty secret, missing `kid`, unknown key id, or a key that does not fit the algorithm (including RSA keys smaller than 2048 bits) |
| `fetch` | a JWKS endpoint could not be reached, returned a non-2xx status, or exceeded `max_response_bytes` |

**The algorithm is taken from the caller, not from the token.** A token that says
`{"alg":"none"}`, or that was re-signed with a weaker algorithm, is refused with `algorithm`
rather than believed. Signatures are compared in constant time.

Built-in safety defaults protect untrusted inputs:
- Compact tokens are capped at 16 KiB (`Options.max_token_bytes`, `0` disables).
- JWT header and payload JSON parsing enforces depth 32 and 1,024 entries.
- RSA keys must be at least 2048 bits per RFC 7518 (`Options.allow_weak_rsa_keys` overrides).
- JWKS responses default to a 1 MiB limit (`JwksOptions.max_response_bytes`), and `KeySet.from_jwks`
  filters out keys whose `use` is not `"sig"` or whose `key_ops` does not include `"verify"`.

## Options

```rust
jwt.decode(token, secret, .{
    algorithm: jwt.Algorithm.hs512      // expected algorithm (or use `algorithms` allowlist)
    leeway_seconds: 30                  // clock skew leeway for exp, nbf, and max_age_seconds
    audience: "the-api"                 // aud must match this (or use `audiences` list)
    issuer: "the-login-service"         // iss must match this (or use `issuers` list)
    subject: "user-1"                   // sub must match this
    id: "jti-123"                       // jti must match this
    required_type: "at+jwt"             // header typ check (ASCII case-insensitive)
    required_cty: "application/json"    // header cty check (ASCII case-insensitive)
    allowed_crit: null                  // critical header extensions understood by caller (RFC 7515)
    require_expiry: true                // refuse tokens without exp (also require_issued_at/not_before/subject/issuer/audience/id)
    required_claims: null               // custom claim names that must be present and non-null
    validator: null                     // custom fn(Claims)(?String) check (return error msg to reject)
    max_age_seconds: 900                // reject tokens whose iat is older than 15m or in the future
    now_seconds: null                   // injectable clock for deterministic tests/replay
    max_token_bytes: 16_384             // DoS cap on compact token bytes (0 disables)
}) ! panic("%{E.message}")
```

For safe algorithm migration (e.g., rolling from `RS256` to `ES256` without ever mixing HMAC and
asymmetric algorithms), pass `algorithms: Array[jwt.Algorithm]{ jwt.Algorithm.rs256, jwt.Algorithm.es256 }`.

## Claims & Header

```rust
claims.subject          // sub
claims.issuer           // iss
claims.audience         // aud; the first one when aud is a list
claims.audiences        // every aud value
claims.id               // jti
claims.expires_at       // exp, in seconds since the epoch
claims.not_before       // nbf
claims.issued_at        // iat
claims.header           // decoded JOSE Header (alg, typ, kid, cty, jku, x5u, x5t, x5t_s256, crit, data)
claims.string("role")   // a claim of your own; also int, float, bool, strings, get and has
claims.is_valid_now()   // also is_expired, is_expired_at, is_not_yet_valid, is_not_yet_valid_at
claims.data             // the whole object as a json.Value
claims.to_type[T]() !>  // read into a class of your own
```

`jwt.decode_header(token)` inspects the JOSE header without verifying the signature, useful for
key or tenant routing. `jwt.decode_unverified(token)` and `jwt.decode_unverified_to[T](token)`
read claims without verifying the signature. Nothing returned by these functions may be trusted
until verified. Use `jwt.algorithm_name` and `jwt.algorithm_from_name` to convert between
`Algorithm` values and RFC 7518 JWA strings.

## High-Performance Safe APIs

Alongside the simple `encode`/`decode`/`sign`/`verify` helpers, `valk-jwt` provides safe
low-allocation APIs for hot paths:

- **Reusable signers & verifiers**: `HmacSigner` / `HmacVerifier` precompute the HMAC key schedule
  once and reuse scratch buffers; `KeySigner` / `KeyVerifier` do the same for RSA, ECDSA, and EdDSA:
  ```rust
  let signer = jwt.HmacSigner.new(secret, jwt.Algorithm.hs256, "2026-09") ! panic("%{E.message}")
  let verifier = jwt.HmacVerifier.new(secret, .{ algorithm: jwt.Algorithm.hs256 }) ! panic("%{E.message}")

  let token = signer.encode_of(Session { sub: "user-1", role: "admin" }, 3600) ! panic("%{E.message}")
  let session = verifier.decode_to[Session](token) ! panic("%{E.message}")
  ```
- **Zero-copy token views & byte-slice inputs**: `TokenView.parse(bytes)`, `decode_bytes`,
  `decode_bytes_to[T]`, `verify_bytes`, `verify_bytes_to[T]`, `decode_header_bytes`,
  `decode_unverified_bytes`, `decode_bytes_with_secrets`, and `verify_bytes_with_keys`.
- **Buffer-writing & streaming**: `encode_in`, `encode_of_in`, `encode_into`, `encode_of_into`,
  `sign_into`, `sign_of_into`, `jwk_thumbprint_in`, plus single-pass base64url helpers
  `base64url_encoded_size`, `base64url_decoded_size`, `base64url_encode_in`, `base64url_decode_in`,
  `base64url_encode_into`, and `base64url_decode_into`.

## JWK Import, Export & RFC 7638 Thumbprints

Convert RSA, EC (`P-256`, `P-384`, `P-521`), OKP (`Ed25519`), and symmetric (`oct`) keys to and
from JWK/JWKS JSON, and compute RFC 7638 thumbprints:

```rust
let jwk = jwt.public_key_to_jwk(public, "key-1", jwt.Algorithm.es256) ! panic("%{E.message}")
let thumbprint = jwt.jwk_thumbprint(jwk) ! panic("%{E.message}") // also public_key_thumbprint, private_key_thumbprint, secret_thumbprint
let imported = jwt.public_key_from_jwk(jwk) ! panic("%{E.message}")

// Private keys and symmetric secrets are supported too:
// private_key_to_jwk, private_key_from_jwk, secret_to_jwk, secret_from_jwk
// KeySet.to_jwks, KeySet.add_jwk, SecretSet.from_jwks, SecretSet.to_jwks, SecretSet.add_jwk
```

## Algorithms & Key Rotation

`HS256`, `HS384` and `HS512`: the secret that signs is the secret that verifies, which suits a
program that signs its own sessions. These go through `encode` / `encode_with` and `decode` (or
`HmacSigner` / `HmacVerifier`).

Keep the secret out of the source and out of the repository: read it from the environment or
from a file the program is given. A secret shorter than the hash it feeds (32 bytes for HS256)
weakens the signature.

To rotate secrets without refusing active tokens, give each secret an id with `SecretSet` (`add`,
`add_with_algorithm`, `add_jwk`, `from_jwks`, `to_jwks`, `get`, `has`, `remove`, `clear`, `length`,
`key_ids`, `clone`):

```rust
let secrets = jwt.SecretSet {}
secrets.add("2026-09", new_secret)
secrets.add("2026-06", old_secret)

let token = jwt.encode(claims, new_secret, jwt.Algorithm.hs256, 3600, "2026-09")
let checked = jwt.decode_with_secrets(token, secrets) ! panic("%{E.message}")
secrets.remove("2026-06") // retire old secret after its tokens expire
```

`RS256` to `RS512`, `PS256` to `PS512`, `ES256` to `ES512` and `EdDSA`: a private key signs and
its public key verifies, through `sign` / `sign_with` and `verify`, with the keys of `valk.crypto`:

```rust
use jwt
use valk.json
use valk.crypto

let private = crypto.PrivateKey.from_pem(private_pem) ! panic("not a private key")
let token = jwt.sign(json.from(Map[String]{ "sub" => "user-1" }), private, jwt.Algorithm.es256, 3600, "key-1") ! panic("%{E.message}")

let public = crypto.PublicKey.from_pem(public_pem) ! panic("not a public key")
let claims = jwt.verify(token, public, jwt.Options { algorithm: jwt.Algorithm.es256 }) ! panic("%{E.message}")
```

A token from an OAuth or OpenID Connect provider is checked with the keys it publishes as a JWKS
document; `verify_with_keys` and `verify_with_keys_to[T]` pick the key the token's `kid` names
(`KeySet` supports `from_jwks`, `add`, `add_with_algorithm`, `get`, `has`, `remove`, `clear`,
`length`, `key_ids`):

```rust
let keys = jwt.KeySet.from_jwks(jwks_text) ! panic("%{E.message}")
let claims = jwt.verify_with_keys(token, keys, jwt.Options { algorithm: jwt.Algorithm.rs256, issuer: "https://accounts.google.com" }) ! panic("%{E.message}")
```

`JwksClient` is thread-safe (`$atomic`, safe to share across coroutines and multi-worker
`http.Server` threads), coalesces concurrent refreshes (singleflight), validates token syntax and
algorithm before issuing any network request, rate-limits unknown-`kid` refreshes, supports
conditional HTTP (`ETag` / `Last-Modified` / `304 Not Modified`), stale-while-revalidate,
stale-if-error, custom HTTP headers, and HTTP `Cache-Control` directives:

```rust
let jwks = jwt.JwksClient.new("https://accounts.google.com/.well-known/jwks.json", .{
    cache_ttl_seconds: 300              // cache duration in seconds (default 300)
    stale_while_revalidate_seconds: 60  // serve stale while refreshing asynchronously
    stale_if_error_seconds: 300         // fall back to cached keys if refresh fails
    min_refresh_seconds: 10             // cooldown between unknown-kid refreshes (default 10)
    max_response_bytes: 1048576         // max JWKS response size in bytes (default 1 MiB)
    respect_cache_control: true         // honor Cache-Control directives (clamped)
    headers: .{ "User-Agent" => "my-app/1.0" }
})
let claims = jwks.verify(token, jwt.Options { algorithm: jwt.Algorithm.rs256, issuer: "https://accounts.google.com" }) ! panic("%{E.message}")
```

A secret and a key never stand in for each other: `decode` refuses the key algorithms and
`verify` the HMAC ones, which rules out the attack where a public key is used as an HMAC secret.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation.

## License

[MIT](LICENSE).
