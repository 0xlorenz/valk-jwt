# valk-jwt

Secure, pure-Valk JSON Web Tokens — strict algorithm enforcement, HMAC/RSA/ECDSA/EdDSA, JWKS caching, and low-allocation signers with zero OS dependencies.

**[Examples](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-jwt
```

## Quick start

```rust
use jwt
use valk.core

class Session {
    sub: String
    role: String
}

let secret = core.getenv("SESSION_SECRET") ! panic("SESSION_SECRET is not set")

// Sign a token valid for one hour
let token = jwt.encode_of(Session { sub: "user-1", role: "admin" }, secret, jwt.Algorithm.hs256, 3600)

// Verify signature, algorithm, and expiry (decode/encode also work with json.Value & Claims)
let session = jwt.decode_to[Session](token, secret) ! {
    if E is .expired : return "your session has ended"
    return "that token is not valid"
}
println(session.role)
```

For asymmetric keys (`RS256`–`RS512`, `PS256`–`PS512`, `ES256`–`ES512`, `EdDSA`), use `jwt.sign` / `jwt.verify` with `valk.crypto` keys; use `encode_with` / `sign_with` for custom headers (`typ`, `cty`, `nbf`, `jti`) and fallible error handling.

## Highlights

- **Strict algorithm security** — Expected algorithm(s) always come from the caller (refusing `alg: none` and downgrade attacks), signatures use constant-time comparison, and HMAC (`decode`) never accepts asymmetric keys (`verify`) or vice versa.
- **Hardened DoS defaults** — 16 KiB compact token cap (`max_token_bytes`), JSON depth 32 / 1,024-entry limits, minimum 2048-bit RSA keys per RFC 7518, and 1 MiB JWKS response cap.
- **Full JWA algorithm suite** — `HS256`/`HS384`/`HS512`, `RS256`–`RS512`, `PS256`–`PS512`, `ES256`–`ES512`, and `EdDSA`, plus `algorithms` allowlists for zero-downtime migrations.
- **Complete claim & header checks** — Typed `Error` variants (`signature`, `algorithm`, `expired`, `not_yet_valid`, `claim`, `syntax`, `key`, `fetch`), clock `leeway_seconds`, `max_age_seconds`, `aud`/`iss`/`sub`/`jti`/`typ`/`cty`/`crit`, custom `validator`, and injectable `now_seconds`.
- **Key rotation & JWK/JWKS** — `SecretSet` and `KeySet` for `kid`-based rotation, RSA/EC/OKP/oct JWK import & export, and RFC 7638 thumbprints (`jwk_thumbprint`).
- **Production `JwksClient`** — Thread-safe (`$atomic`) client with singleflight refresh coalescing, `ETag`/`Last-Modified` (`304`), `Cache-Control`, stale-while-revalidate, stale-if-error, and unknown-`kid` rate limiting.
- **Low-allocation hot paths** — Precomputed `HmacSigner`/`HmacVerifier` and `KeySigner`/`KeyVerifier`, zero-copy `TokenView.parse`, `*_bytes` verifiers, and `*_in`/`*_into` buffer encoders.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

`valk-jwt` pairs one-line helpers with reusable, zero-copy hot-path APIs:

| Task | Ergonomic API | High-Performance / Zero-Copy API |
| :--- | :--- | :--- |
| HMAC signing & verifying | `encode*`, `decode*` | Reusable `HmacSigner`, `HmacVerifier` (precomputed key schedule + scratch buffers) |
| Asymmetric signing & verifying | `sign*`, `verify*` | Reusable `KeySigner`, `KeyVerifier` |
| Byte-slice verification | `decode`, `verify`, `decode_header` | `TokenView.parse(bytes)`, `decode_bytes*`, `verify_bytes*`, `decode_header_bytes`, `decode_unverified_bytes` |
| Buffer-writing & Base64url | `encode`, `sign`, `jwk_thumbprint` | `encode_in`, `encode_of_in`, `encode_into`, `encode_of_into`, `sign_into`, `sign_of_into`, `jwk_thumbprint_in`, `base64url_*_in` / `_into` |

```rust
let signer = jwt.HmacSigner.new(secret, jwt.Algorithm.hs256, "2026-09") ! panic(E.message)
let verifier = jwt.HmacVerifier.new(secret, .{ algorithm: jwt.Algorithm.hs256 }) ! panic(E.message)

let token = signer.encode_of(Session { sub: "user-1", role: "admin" }, 3600) ! panic(E.message)
let session = verifier.decode_to[Session](token) ! panic(E.message)
```

</details>

<details>
<summary><strong>Verification options, errors, asymmetric keys, JWK & JWKS</strong></summary>

**Error variants** returned by `decode` and `verify`:

| Variant | Meaning |
| :--- | :--- |
| `signature` | Signature does not match token and secret/key |
| `algorithm` | Token algorithm is not allowed by caller options |
| `expired` | `exp` has passed or `iat` exceeds `max_age_seconds` |
| `not_yet_valid` | `nbf` (or `iat` with `max_age_seconds`) is in the future |
| `claim` | Required `exp`/`nbf`/`iat`/`aud`/`iss`/`sub`/`typ` missing, mismatched, or invalid type |
| `syntax` | Oversized token, malformed parts/base64url/JSON, or unsupported `crit` header |
| `key` | Empty secret, missing/unknown `kid`, incompatible key, or RSA key < 2048 bits |
| `fetch` | JWKS endpoint unreachable, non-2xx status, or exceeded `max_response_bytes` |

**Key `Options` fields**: `algorithm` / `algorithms`, `leeway_seconds`, `audience` / `audiences`, `issuer` / `issuers`, `subject`, `id`, `required_type`, `required_cty`, `allowed_crit`, `require_expiry` (and `require_issued_at`/`not_before`/`subject`/`issuer`/`audience`/`id`), `required_claims`, `validator` (`fn(Claims)(?String)`), `max_age_seconds`, `now_seconds`, `max_token_bytes` (`16_384`), `allow_weak_rsa_keys`.

**`Claims` & inspection**: `subject`, `issuer`, `audience`, `audiences`, `id`, `expires_at`, `not_before`, `issued_at`, `header`, typed getters (`string`, `int`, `float`, `bool`, `strings`, `get`, `has`), `is_valid_now()`, `data`, `to_type[T]()`. Use `decode_header` / `decode_unverified` only for untrusted routing before verifying.

```rust
// Asymmetric signing (valk.crypto) & JWKS verification
let priv = crypto.PrivateKey.from_pem(private_pem) ! panic("invalid key")
let token = jwt.sign(json.from(Map[String]{ "sub" => "user-1" }), priv, jwt.Algorithm.es256, 3600, "key-1") ! panic(E.message)
let claims = jwt.verify(token, pub_key, jwt.Options { algorithm: jwt.Algorithm.es256 }) ! panic(E.message)

// Secret rotation with SecretSet & OIDC verification with JwksClient
let secrets = jwt.SecretSet {}
secrets.add("2026-09", new_secret)
secrets.add("2026-06", old_secret)
let checked = jwt.decode_with_secrets(hmac_token, secrets) ! panic(E.message)

let jwks = jwt.JwksClient.new("https://accounts.google.com/.well-known/jwks.json", .{
    cache_ttl_seconds: 300
    stale_while_revalidate_seconds: 60
    stale_if_error_seconds: 300
    min_refresh_seconds: 10
})
let oidc = jwks.verify(id_token, jwt.Options { algorithm: jwt.Algorithm.rs256, issuer: "https://accounts.google.com" }) ! panic(E.message)

// JWK import/export & RFC 7638 thumbprints (also private_key_* and secret_*)
let jwk = jwt.public_key_to_jwk(pub_key, "key-1", jwt.Algorithm.es256) ! panic(E.message)
let thumbprint = jwt.jwk_thumbprint(jwk) ! panic(E.message)
```

</details>

## Development

```sh
make test     # Run the test suite
make example  # Build and run the example
make lint     # Lint with --deny-warnings
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
