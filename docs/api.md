
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default maximum JSON nesting depth enforced when parsing JWT headers, payloads, and JWKS.
+ value DEFAULT_MAX_JSON_DEPTH (32)
// Default maximum JSON entries (object members + array items) enforced when parsing JWT headers and payloads.
+ value DEFAULT_MAX_JSON_ENTRIES (1024)
// Default maximum JWKS HTTP response body size (1 MiB) accepted by `JwksClient`.
+ value DEFAULT_MAX_JWKS_BYTES (1024 * 1024)
// Default maximum accepted compact JWT byte length (16 KiB). Set `Options.max_token_bytes` to `0` to disable this limit.
+ value DEFAULT_MAX_TOKEN_BYTES (16_384)
// Minimum RSA modulus size in bits per RFC 7518 section 3.3.
+ value MIN_RSA_BITS (2048)
```

## Enums for 'main'

```js
// The algorithms this package signs and verifies with.
+ enum Algorithm { hs256, hs384, hs512, rs256, rs384, rs512, ps256, ps384, ps512, es256, es384, es512, eddsa }
```

## Functions for 'main'

```js
// Parses a JWA algorithm name (case-sensitive per RFC 7518) into an `Algorithm`.
+ fn algorithm_from_name(name: local &[u8]) Algorithm !Error
// Returns the JWA name of `algorithm` (such as `"HS256"`, `"RS256"`, `"PS256"`, `"ES256"`, or `"EdDSA"`).
+ fn algorithm_name(algorithm: Algorithm) String
// Reads base64url, with or without the padding. Throws `syntax` when the text is not that.
+ fn base64url_decode(text: String) String !Error
// Decodes base64url bytes (with or without valid `=` padding) into a `String`.
+ fn base64url_decode_bytes(text: local &[u8]) String !Error
// Decodes base64url (with or without valid `=` padding) into `out` and returns the bytes written.
+ fn base64url_decode_in(text: local &[u8], out: local mut &[u8]) uint !Error
// Decodes base64url (with or without valid `=` padding) and writes the bytes to `out`.
+ fn base64url_decode_into(text: local &[u8], out: Writer) uint !StreamError
// Returns the maximum number of decoded bytes that `length` base64url characters can produce.
+ fn base64url_decoded_size(length: uint) uint
// Writes bytes the way a token writes them: base64url, without the `=` padding.
+ fn base64url_encode(data: String) String
// Encodes raw bytes as unpadded base64url and returns the resulting `String`.
+ fn base64url_encode_bytes(data: local &[u8]) String
// Writes `data` encoded as unpadded base64url (`-` and `_`, no `=`) into `out` and returns the number of bytes written.
+ fn base64url_encode_in(data: local &[u8], out: local mut &[u8]) uint
// Writes `data` encoded as unpadded base64url to `out` and returns the bytes written.
+ fn base64url_encode_into(data: local &[u8], out: Writer) uint !io:IoError
// Returns the exact number of unpadded base64url characters that encode `length` bytes.
+ fn base64url_encoded_size(length: uint) uint
// Reads a token, checks its signature, and returns what it says.
+ fn decode(token: String, secret: String, options: Options (.{})) Claims !Error
// Reads a token from raw bytes, checks its HMAC signature with `secret`, and returns `Claims`.
+ fn decode_bytes(token: local &[u8], secret: local &[u8], options: Options (.{})) Claims !Error
// Reads a token from raw bytes directly into `T`, checking it the way `decode_bytes` does.
+ fn decode_bytes_to[T](token: local &[u8], secret: local &[u8], options: Options (.{})) T !Error
// Checks a token from raw bytes with the secret its `kid` names in `secrets`.
+ fn decode_bytes_with_secrets(token: local &[u8], secrets: SecretSet, options: Options (.{})) Claims !Error
// Checks a token from raw bytes with the secret its `kid` names in `secrets` and decodes directly into `T`.
+ fn decode_bytes_with_secrets_to[T](token: local &[u8], secrets: SecretSet, options: Options (.{})) T !Error
// Reads the JOSE header of a token without verifying its signature.
+ fn decode_header(token: String, max_token_bytes: uint (DEFAULT_MAX_TOKEN_BYTES)) Header !Error
// Reads the JOSE header of a token from raw bytes without verifying its signature.
+ fn decode_header_bytes(token: local &[u8], max_token_bytes: uint (DEFAULT_MAX_TOKEN_BYTES)) Header !Error
// Reads a token into a class or struct of your own, checking it the way `decode` does.
+ fn decode_to[T](token: String, secret: String, options: Options (.{})) T !Error
// Reads what a token says without checking anything at all.
+ fn decode_unverified(token: String) Claims !Error
// Reads what a token says from raw bytes without checking its signature or claims.
+ fn decode_unverified_bytes(token: local &[u8], max_token_bytes: uint (DEFAULT_MAX_TOKEN_BYTES)) Claims !Error
// Reads a token's payload directly into `T` without checking its signature or claims.
+ fn decode_unverified_to[T](token: local &[u8], max_token_bytes: uint (DEFAULT_MAX_TOKEN_BYTES)) T !Error
// Checks a token with the secret its `kid` names in `secrets`, as `decode` checks it with one secret.
+ fn decode_with_secrets(token: String, secrets: SecretSet, options: Options (.{})) Claims !Error
// Checks a token with the secret its `kid` names in `secrets` and decodes directly into `T`.
+ fn decode_with_secrets_to[T](token: String, secrets: SecretSet, options: Options (.{})) T !Error
// Signs claims into a token.
+ fn encode(claims: Value, secret: String, algorithm: Algorithm (Algorithm.hs256), expires_in_seconds: uint (0), key_id: String ("")) String
// Signs claims into an HMAC token directly into caller-provided `out` and returns bytes written.
+ fn encode_in(claims: Value, secret: local &[u8], out: local mut &[u8], options: EncodeOptions (.{})) uint !Error
// Signs claims into an HMAC token and writes it to `out`, returning the bytes written.
+ fn encode_into(claims: Value, secret: local &[u8], out: Writer, options: EncodeOptions (.{})) uint !StreamError
// Signs a class or struct of your own into a token, as `json.from` would write it.
+ fn encode_of(claims: $T, secret: String, algorithm: Algorithm (Algorithm.hs256), expires_in_seconds: uint (0), key_id: String ("")) String
// Signs a class or struct of your own into an HMAC token directly into caller-provided `out` and returns bytes written.
+ fn encode_of_in(claims: $T, secret: local &[u8], out: local mut &[u8], options: EncodeOptions (.{})) uint !Error
// Signs a class or struct of your own into an HMAC token and writes it to `out`.
+ fn encode_of_into(claims: $T, secret: local &[u8], out: Writer, options: EncodeOptions (.{})) uint !StreamError
// Signs a class or struct of your own into a token with an HMAC secret and `EncodeOptions`.
+ fn encode_of_with(claims: $T, secret: local &[u8], options: EncodeOptions (.{})) String !Error
// Signs claims into a token with an HMAC secret and full `EncodeOptions`, returning `Error` instead of panicking on invalid inputs.
+ fn encode_with(claims: Value, secret: local &[u8], options: EncodeOptions (.{})) String !Error
// Computes the RFC 7638 JWK thumbprint of `jwk` using `hash` (default SHA-256) and returns it as unpadded base64url.
+ fn jwk_thumbprint(jwk: local &[u8], hash: HashAlgorithm (crypto.HashAlgorithm.sha256)) String !Error
// Computes the RFC 7638 JWK thumbprint of `jwk` directly into caller-provided `out` as unpadded base64url and returns the number of bytes written (43 for SHA-256, 64 for SHA-384, 86 for SHA-512).
+ fn jwk_thumbprint_in(jwk: local &[u8], out: local mut &[u8], hash: HashAlgorithm (crypto.HashAlgorithm.sha256)) uint !Error
// Imports a `crypto.PrivateKey` (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) from a private JWK JSON document.
+ fn private_key_from_jwk(jwk: local &[u8]) PrivateKey !Error
// Computes the RFC 7638 JWK thumbprint of a `crypto.PrivateKey` (default SHA-256).
+ fn private_key_thumbprint(key: PrivateKey, hash: HashAlgorithm (crypto.HashAlgorithm.sha256)) String !Error
// Exports a `crypto.PrivateKey` (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) as a private JWK JSON document (RFC 7517 / RFC 7518 / RFC 8037).
+ fn private_key_to_jwk(key: PrivateKey, key_id: String (""), algorithm: ?Algorithm (null), usage: String ("sig")) String !Error
// Imports a public key (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) from a JWK JSON document.
+ fn public_key_from_jwk(jwk: local &[u8]) PublicKey !Error
// Computes the RFC 7638 JWK thumbprint of a `crypto.PublicKey` (default SHA-256).
+ fn public_key_thumbprint(key: PublicKey, hash: HashAlgorithm (crypto.HashAlgorithm.sha256)) String !Error
// Exports a `crypto.PublicKey` (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) as a JWK JSON document (RFC 7517).
+ fn public_key_to_jwk(key: PublicKey, key_id: String (""), algorithm: ?Algorithm (null), usage: String ("sig")) String !Error
// Imports a symmetric secret from an `oct` JWK JSON document and returns its raw key bytes.
+ fn secret_from_jwk(jwk: local &[u8]) String !Error
// Computes the RFC 7638 `oct` JWK thumbprint of a symmetric HMAC `secret` (default SHA-256).
+ fn secret_thumbprint(secret: local &[u8], hash: HashAlgorithm (crypto.HashAlgorithm.sha256)) String !Error
// Exports a symmetric HMAC `secret` as an `oct` JWK JSON document (RFC 7517 / RFC 7518 §6.4).
+ fn secret_to_jwk(secret: local &[u8], key_id: String (""), algorithm: ?Algorithm (null), usage: String ("sig")) String !Error
// Signs claims into a token with a private key, for the RSA, ECDSA and EdDSA algorithms.
+ fn sign(claims: Value, key: PrivateKey, algorithm: Algorithm, expires_in_seconds: uint (0), key_id: String ("")) String !Error
// Signs claims with a private key and writes the resulting compact JWT to `out`.
+ fn sign_into(claims: Value, key: PrivateKey, out: Writer, options: SignOptions (.{})) uint !StreamError
// Signs a class or struct of your own into a token with a private key; see `sign`.
+ fn sign_of(claims: $T, key: PrivateKey, algorithm: Algorithm, expires_in_seconds: uint (0), key_id: String ("")) String !Error
// Signs a class or struct of your own with a private key and writes the resulting compact JWT to `out`.
+ fn sign_of_into(claims: $T, key: PrivateKey, out: Writer, options: SignOptions (.{})) uint !StreamError
// Signs a class or struct of your own into a token with a private key and full `SignOptions`.
+ fn sign_of_with(claims: $T, key: PrivateKey, options: SignOptions (.{})) String !Error
// Signs claims into a token with a private key and full `SignOptions`.
+ fn sign_with(claims: Value, key: PrivateKey, options: SignOptions (.{})) String !Error
// Reads a token, checks its signature with a public key, and returns what it says.
+ fn verify(token: String, key: PublicKey, options: Options) Claims !Error
// Reads a token from raw bytes, checks its asymmetric signature with `key`, and returns `Claims`.
+ fn verify_bytes(token: local &[u8], key: PublicKey, options: Options) Claims !Error
// Reads a token from raw bytes directly into `T`, checking it the way `verify_bytes` does.
+ fn verify_bytes_to[T](token: local &[u8], key: PublicKey, options: Options) T !Error
// Checks a token from raw bytes with the key its `kid` names in `keys`.
+ fn verify_bytes_with_keys(token: local &[u8], keys: KeySet, options: Options) Claims !Error
// Checks a token from raw bytes with the key its `kid` names in `keys` and decodes directly into `T`.
+ fn verify_bytes_with_keys_to[T](token: local &[u8], keys: KeySet, options: Options) T !Error
// Reads a token into a class or struct of your own, checking it the way `verify` does.
+ fn verify_to[T](token: String, key: PublicKey, options: Options) T !Error
// Checks a token with the key its `kid` names in `keys`, as `verify` checks it with one key.
+ fn verify_with_keys(token: String, keys: KeySet, options: Options) Claims !Error
// Checks a token with the key its `kid` names in `keys` and decodes directly into `T`.
+ fn verify_with_keys_to[T](token: String, keys: KeySet, options: Options) T !Error
```

## Classes for 'main'

```js
// What a token says.
+ class Claims {
    // `aud`: who the token is for; the first one when `aud` is a list.
    + audience: String
    // Every `aud` value: one for a plain `aud`, all of them for a list.
    + audiences: Array[String]
    // Everything the token says, the claims above included.
    + data: Value
    // `exp`: the second after which the token is no longer valid, or 0 when it never expires.
    + expires_at: uint
    // The decoded JOSE header of the token.
    + header: Header
    // `jti`: the id of the token.
    + id: String
    // `iat`: the second the token was made, or 0.
    + issued_at: uint
    // `iss`: who made the token.
    + issuer: String
    // `nbf`: the second before which the token is not valid yet, or 0.
    + not_before: uint
    // `sub`: who the token is about.
    + subject: String

    // Returns a claim as a bool, or false.
    + fn bool(name: String) bool
    // Returns a claim as a float, or 0.0.
    + fn float(name: String) float
    // Returns a claim by name, json null when it is not there.
    + fn get(name: String) Value
    // Returns whether the token says anything about this claim.
    + fn has(name: String) bool
    // Returns a claim as a number, or 0.
    + fn int(name: String) int
    // Returns whether the token is expired, allowing for `leeway_seconds` of clock difference.
    + fn is_expired(leeway_seconds: uint (0)) bool
    // Returns whether the token is expired at Unix timestamp `at_seconds`.
    + fn is_expired_at(at_seconds: uint, leeway_seconds: uint (0)) bool
    // Returns whether the token's `nbf` lies in the future, allowing for `leeway_seconds`.
    + fn is_not_yet_valid(leeway_seconds: uint (0)) bool
    // Returns whether the token's `nbf` lies after Unix timestamp `at_seconds`.
    + fn is_not_yet_valid_at(at_seconds: uint, leeway_seconds: uint (0)) bool
    // Returns whether the token is currently valid with respect to both `exp` and `nbf`.
    + fn is_valid_now(leeway_seconds: uint (0)) bool
    // Returns a claim as text, or "" when it is not there.
    + fn string(name: String) String
    // Returns a string-array claim (such as `roles` or `scopes`), or an empty array when absent.
    + fn strings(name: String) Array[String]
    // Reads the claims into a class or struct of your own, as `json.Value.to_type` does.
    + fn to_type[T]() T !Error
}
```

```js
// Settings for creating an HMAC-signed token with `encode_with`, `encode_of_with`, `encode_in`, and `encode_into`.
+ class EncodeOptions {
    // The HMAC algorithm to sign with (`hs256`, `hs384`, or `hs512`).
    + algorithm: Algorithm
    // Optional single `aud` claim to set on the payload.
    + audience: String
    // Optional `aud` list to set on the payload (takes precedence over `audience` when non-empty).
    + audiences: ?Array[String]
    // Optional JOSE header `cty` (content type).
    + cty: String
    // Lifetime in seconds from `now`. When above 0, sets `exp` and (unless `issued_at` is set) `iat`.
    + expires_in_seconds: uint
    // Optional extra JOSE header parameters. `alg` is always controlled by `algorithm`.
    + headers: ?Map[Value]
    // Optional `jti` claim to set on the payload.
    + id: String
    // When `true` and `issued_at` is null, sets `iat` to `now` even if `expires_in_seconds` is 0.
    + include_issued_at: bool
    // Optional explicit `iat` Unix timestamp in seconds.
    + issued_at: ?uint
    // Optional `iss` claim to set on the payload.
    + issuer: String
    // Optional JOSE header `kid` (key id).
    + key_id: String
    // Optional `nbf` offset in seconds from `now`.
    + not_before_in_seconds: ?uint
    // Optional fixed Unix timestamp in seconds instead of the system clock.
    + now_seconds: ?uint
    // Optional `sub` claim to set on the payload.
    + subject: String
    // JOSE header `typ`. Defaults to `"JWT"`; set to `""` to omit `typ`.
    + typ: String
}
```

```js
// Thrown when a token cannot be read or cannot be trusted.
+ union Error {
    syntax(String)
    signature(String)
    algorithm(String)
    expired(String)
    not_yet_valid(String)
    claim(String)
    key(String)
    fetch(String)

    + get message: String
    + fn to_string() String
}
```

```js
// The decoded JOSE header of a JWT.
+ class Header {
    // `alg`: the algorithm named by the token header.
    + alg: String
    // `crit`: critical header parameter names declared by the token.
    + crit: Array[String]
    // `cty`: the content type, or `""` when absent.
    + cty: String
    // Everything in the header JSON object.
    + data: Value
    // `jku`: the JWK Set URL, or `""` when absent.
    + jku: String
    // `kid`: the key identifier, or `""` when absent.
    + kid: String
    // `typ`: the token media type (such as `"JWT"`, `"at+jwt"`, or `"dpop+jwt"`), or `""`.
    + typ: String
    // `x5t`: the X.509 certificate SHA-1 thumbprint, or `""` when absent.
    + x5t: String
    // `x5t#S256`: the X.509 certificate SHA-256 thumbprint, or `""` when absent.
    + x5t_s256: String
    // `x5u`: the X.509 certificate chain URL, or `""` when absent.
    + x5u: String

    // Returns a header parameter as a bool, or `false` when absent or not a bool.
    + fn bool(name: String) bool
    // Returns a header parameter by name, or JSON null when absent.
    + fn get(name: String) Value
    // Returns whether the header contains a parameter with this name.
    + fn has(name: String) bool
    // Returns a header parameter as an integer, or `0` when absent or not a number.
    + fn int(name: String) int
    // Returns a header parameter as text, or `""` when absent or not a string.
    + fn string(name: String) String
}
```

```js
// Reusable high-throughput HMAC JWT signer that precomputes the HMAC key schedule and base64url header once and reuses internal scratch buffers across calls.
+ class HmacSigner {
    // Signs `claims` into a compact JWT using the precomputed key schedule and default header.
    + fn encode(claims: Value, expires_in_seconds: uint (0)) String !Error
    // Signs `claims` directly into caller-provided `out` and returns the number of bytes written.
    + fn encode_in(claims: Value, out: local mut &[u8], expires_in_seconds: uint (0)) uint !Error
    // Signs `claims` and writes the resulting compact JWT to `out`, returning bytes written.
    + fn encode_into(claims: Value, out: Writer, expires_in_seconds: uint (0)) uint !StreamError
    // Signs a class or struct of your own into a compact JWT using the precomputed key schedule.
    + fn encode_of(claims: $T, expires_in_seconds: uint (0)) String !Error
    // Signs a class or struct of your own directly into caller-provided `out` and returns bytes written.
    + fn encode_of_in(claims: $T, out: local mut &[u8], expires_in_seconds: uint (0)) uint !Error
    // Signs a class or struct of your own and writes the resulting compact JWT to `out`.
    + fn encode_of_into(claims: $T, out: Writer, expires_in_seconds: uint (0)) uint !StreamError
    // Signs `claims` with per-token `EncodeOptions` (whose `algorithm` must match this signer's algorithm).
    + fn encode_with(claims: Value, options: EncodeOptions (.{})) String !Error
    // Creates a reusable signer for `secret` and HMAC `algorithm`.
    + static fn new(secret: local &[u8], algorithm: Algorithm (Algorithm.hs256), key_id: String (""), typ: String ("JWT")) HmacSigner !Error
    // Computes the raw HMAC digest of `signing_input` into `out` using the precomputed key schedule and returns the digest size in bytes.
    + fn sign_raw_in(signing_input: local &[u8], out: local mut &[u8]) uint
}
```

```js
// Reusable high-throughput HMAC JWT verifier that precomputes the HMAC key schedule once and reuses an internal scratch buffer across verifications.
+ class HmacVerifier {
    // Verifies `token` with the verifier's configured `options` and returns `Claims`.
    + fn decode(token: local &[u8]) Claims !Error
    // Verifies `token` with the verifier's configured `options` and decodes directly into `T`.
    + fn decode_to[T](token: local &[u8]) T !Error
    // Verifies `token` with per-call `options` and decodes directly into `T`.
    + fn decode_to_with[T](token: local &[u8], options: Options) T !Error
    // Verifies `token` with per-call `options` and returns `Claims`.
    + fn decode_with(token: local &[u8], options: Options) Claims !Error
    // Creates a reusable verifier for `secret` and default `options`.
    + static fn new(secret: local &[u8], options: Options (.{})) HmacVerifier !Error
    // Checks a raw `signature` against `signing_input` in constant time using the precomputed primary HMAC key schedule without allocating.
    + fn verify_raw(signing_input: local &[u8], signature: local &[u8]) bool
}
```

```js
// Fetches, caches and refreshes a provider's JWKS document for verifying OAuth and OpenID Connect tokens.
+ class JwksClient {
    // The JWKS endpoint URL.
    ~ url: String

    // Releases the calling thread's cached key set for this client.
    + fn close() void
    // Invalidates the cached JWKS document so the next `keys` or `verify` call fetches fresh keys.
    + fn invalidate() void
    // Returns a `KeySet` copy from the cache when within TTL (or stale-while-revalidate window), or fetches a fresh copy with `refresh`. Concurrent callers coalesce onto a single HTTP fetch.
    + fn keys() KeySet !Error
    // Creates a client for the JWKS document at `url`. Nothing is fetched until `keys`, `refresh` or `verify` is called.
    + static fn new(url: String, options: JwksOptions (.{})) JwksClient
    // Fetches the JWKS document from `url`, parses it into a `KeySet` and updates the cache.
    + fn refresh() KeySet !Error
    // Verifies `token` against the JWKS keys, as `verify_with_keys` does.
    + fn verify(token: String, options: Options) Claims !Error
    // Verifies `token` from raw bytes against the JWKS keys and returns `Claims`.
    + fn verify_bytes(token: local &[u8], options: Options) Claims !Error
    // Reads a token from raw bytes directly into `T`, checking it the way `verify_bytes` does.
    + fn verify_bytes_to[T](token: local &[u8], options: Options) T !Error
    // Reads a token into a class or struct of your own, checking it the way `verify` does.
    + fn verify_to[T](token: String, options: Options) T !Error
}
```

```js
// Settings for `JwksClient`.
+ class JwksOptions {
    // How long a fetched key set is cached before `keys` and `verify` fetch a fresh copy, in seconds. Set to `0` to disable TTL caching.
    + cache_ttl_seconds: uint
    // Optional custom HTTP headers sent with JWKS requests (such as `User-Agent` or `Authorization`). Merged onto `http_options.headers` when both are set.
    + headers: ?Map[String]
    // Extra `valk.http.Options` for fetching the JWKS endpoint (such as custom TLS certificates or request headers). Distinct from `jwt.Options`.
    + http_options: ?Options
    // Upper bound in seconds when `respect_cache_control` is `true` (default `86_400`; `0` disables the upper clamp).
    + max_cache_ttl_seconds: uint
    // Maximum accepted JWKS HTTP response body size in bytes, or `0` to disable. Defaults to 1 MiB (`DEFAULT_MAX_JWKS_BYTES`).
    + max_response_bytes: uint
    // Lower bound in seconds when `respect_cache_control` is `true` (default `0`).
    + min_cache_ttl_seconds: uint
    // Minimum seconds between refreshes triggered by an unknown `kid` in `verify`, so tokens with bogus key ids cannot hammer the JWKS endpoint.
    + min_refresh_seconds: uint
    // When `true`, honors HTTP `Cache-Control` response directives (`max-age`, `s-maxage`, `no-cache`, `no-store`) clamped to `[min_cache_ttl_seconds, max_cache_ttl_seconds]`.
    + respect_cache_control: bool
    // Extra seconds past TTL during which cached keys may be served as fallback if a refresh fails (default `0`, disabled). When `respect_cache_control` is `true`, `Cache-Control: stale-if-error=N` overrides this value.
    + stale_if_error_seconds: uint
    // Extra seconds past TTL during which cached keys are served immediately while a background refresh runs asynchronously (default `0`, disabled). When `respect_cache_control` is `true`, `Cache-Control: stale-while-revalidate=N` overrides this value.
    + stale_while_revalidate_seconds: uint
    // Request timeout when fetching the JWKS document, in milliseconds. Ignored when `http_options` is set.
    + timeout_ms: uint
}
```

```js
// Public keys by key id, as an OAuth or OpenID Connect provider publishes them in a JWKS document, for `verify_with_keys`.
+ class KeySet {
    // Adds `key` under `key_id`, replacing a key with that id (without algorithm pinning).
    + fn add(key_id: String, key: PublicKey) void
    // Imports a single public JWK into the set and returns the key id it was stored under.
    + fn add_jwk(jwk: local &[u8], key_id: String ("")) String !Error
    // Adds `key` under `key_id` and pins it to `algorithm`, like a JWK with an `alg` field.
    + fn add_with_algorithm(key_id: String, key: PublicKey, algorithm: Algorithm) void
    // Returns the pinned algorithm name for `key_id` (e.g. `"RS256"`), or null if unrestricted.
    + fn algorithm_of(key_id: String) ?String
    // Removes all keys from the set.
    + fn clear() void
    // Returns an independent copy of this key set.
    + fn clone() KeySet
    // Reads a JWKS document, `{"keys": [...]}`.
    + static fn from_jwks(text: local &[u8]) KeySet !Error
    // Returns the key with id `key_id`, or null.
    + fn get(key_id: String) ?PublicKey
    // Returns whether the set holds a key with id `key_id`.
    + fn has(key_id: String) bool
    // Returns the ids of the keys in the set.
    + fn key_ids() Array[String]
    // The number of keys currently in the set.
    + get length: uint
    // Removes the key with id `key_id`. Returns `true` if a key was removed, `false` otherwise.
    + fn remove(key_id: String) bool
    // Exports all public keys in this set as a standard JWKS JSON document (`{"keys":[...]}`).
    + fn to_jwks() String !Error
}
```

```js
// Reusable asymmetric JWT signer (`RS*`, `PS*`, `ES*`, `EdDSA`) that validates key fit and precomputes the base64url header once and reuses internal scratch buffers across calls.
+ class KeySigner {
    // Creates a reusable signer for `key` and asymmetric `algorithm`.
    + static fn new(key: PrivateKey, algorithm: Algorithm, key_id: String (""), typ: String ("JWT"), allow_weak_rsa_keys: bool (false)) KeySigner !Error
    // Signs `claims` into a compact JWT using the precomputed header and reusable buffers.
    + fn sign(claims: Value, expires_in_seconds: uint (0)) String !Error
    // Signs `claims` and writes the resulting compact JWT to `out`, returning bytes written.
    + fn sign_into(claims: Value, out: Writer, expires_in_seconds: uint (0)) uint !StreamError
    // Signs a class or struct of your own into a compact JWT.
    + fn sign_of(claims: $T, expires_in_seconds: uint (0)) String !Error
    // Signs a class or struct of your own and writes the resulting compact JWT to `out`.
    + fn sign_of_into(claims: $T, out: Writer, expires_in_seconds: uint (0)) uint !StreamError
    // Signs `claims` with per-token `SignOptions` (whose `algorithm` must match this signer).
    + fn sign_with(claims: Value, options: SignOptions (.{})) String !Error
}
```

```js
// Reusable asymmetric JWT verifier (`RS*`, `PS*`, `ES*`, `EdDSA`) that validates key fit once and reuses an internal scratch buffer across verifications.
+ class KeyVerifier {
    // Creates a reusable verifier for `key` and default `options`.
    + static fn new(key: PublicKey, options: Options) KeyVerifier !Error
    // Verifies `token` with the verifier's configured `options` and returns `Claims`.
    + fn verify(token: local &[u8]) Claims !Error
    // Verifies `token` with the verifier's configured `options` and decodes directly into `T`.
    + fn verify_to[T](token: local &[u8]) T !Error
    // Verifies `token` with per-call `options` and decodes directly into `T`.
    + fn verify_to_with[T](token: local &[u8], options: Options) T !Error
    // Verifies `token` with per-call `options` and returns `Claims`.
    + fn verify_with(token: local &[u8], options: Options) Claims !Error
}
```

```js
// What a token has to satisfy to be accepted.
+ class Options {
    // The algorithm the token must be signed with (ignored when `algorithms` is set).
    + algorithm: Algorithm
    // Optional explicit allowlist of algorithms (for safe algorithm migration such as RS256 to ES256). Every entry must match the API kind (all HMAC for `decode`, all asymmetric for `verify`); mixing kinds or passing an empty list throws `algorithm`.
    + algorithms: ?Array[Algorithm]
    // Whether RSA keys smaller than 2048 bits are permitted. Defaults to `false` (enforcing RFC 7518 section 3.3).
    + allow_weak_rsa_keys: bool
    // Optional list of critical (`crit`) JOSE header extensions understood by the caller. When `null` (default), any token carrying `crit` is refused per RFC 7515 section 4.1.11.
    + allowed_crit: ?Array[String]
    // The audience the token must carry, or `""` to accept any. When `aud` is a list, the audience has to be one of its values.
    + audience: String
    // Optional list of accepted audiences. When non-empty, the token's `aud` must contain at least one entry from this list.
    + audiences: ?Array[String]
    // The JWT ID (`jti`) the token must carry, or `""` to accept any.
    + id: String
    // The issuer the token must carry, or `""` to accept any.
    + issuer: String
    // Optional list of accepted issuers. When non-empty, `iss` must equal one of these values.
    + issuers: ?Array[String]
    // How much clock difference to allow when checking `exp`, `nbf`, and `max_age_seconds`, in seconds.
    + leeway_seconds: uint
    // Maximum allowed token age in seconds based on `iat`, or `0` to disable. When set, `iat` is required and tokens whose `iat` is older than `max_age_seconds` (beyond leeway) are refused with `expired`, while tokens whose `iat` lies in the future (beyond leeway) are refused with `not_yet_valid`.
    + max_age_seconds: uint
    // Maximum accepted compact JWT byte length, or `0` to disable. Defaults to 16 KiB.
    + max_token_bytes: uint
    // Optional fixed Unix timestamp in seconds to validate time claims against instead of the system clock. Useful for deterministic testing and replay verification.
    + now_seconds: ?uint
    // Whether a token without at least one `aud` is refused.
    + require_audience: bool
    // Whether a token without `exp` is refused.
    + require_expiry: bool
    // Whether a token without a non-empty `jti` is refused.
    + require_id: bool
    // Whether a token without `iat` is refused.
    + require_issued_at: bool
    // Whether a token without a non-empty `iss` is refused.
    + require_issuer: bool
    // Whether a token without `nbf` is refused.
    + require_not_before: bool
    // Whether a token without a non-empty `sub` is refused.
    + require_subject: bool
    // Optional list of claim names that must be present and non-null in the payload.
    + required_claims: ?Array[String]
    // Required JOSE header `cty` value (matched ASCII case-insensitively), or `""` to accept any.
    + required_cty: String
    // Required JOSE header `typ` value (matched ASCII case-insensitively, e.g. `"at+jwt"` or `"dpop+jwt"`), or `""` to accept any.
    + required_type: String
    // The subject (`sub`) the token must carry, or `""` to accept any.
    + subject: String
    // Optional custom claim validation callback invoked after signature, header, and standard claim checks pass. Return `null` to accept, or an error message string to reject with `claim`.
    + validator: ?fn(Claims)(?String)
}
```

```js
// HMAC secrets by key id, for rotating the secret without refusing the tokens signed before.
+ class SecretSet {
    // Adds `secret` under `key_id`, replacing a secret with that id (without algorithm pinning).
    + fn add(key_id: String, secret: String) void
    // Imports a single `oct` JWK into the set and returns the key id it was stored under.
    + fn add_jwk(jwk: local &[u8], key_id: String ("")) String !Error
    // Adds `secret` under `key_id` and pins it to `algorithm`, like an `oct` JWK with an `alg` field.
    + fn add_with_algorithm(key_id: String, secret: String, algorithm: Algorithm) void
    // Returns the pinned algorithm name for `key_id` (e.g. `"HS256"`), or null if unrestricted.
    + fn algorithm_of(key_id: String) ?String
    // Removes all secrets from the set.
    + fn clear() void
    // Returns an independent copy of this secret set.
    + fn clone() SecretSet
    // Reads symmetric `oct` keys from a JWKS document, `{"keys": [...]}`.
    + static fn from_jwks(text: local &[u8]) SecretSet !Error
    // Returns the secret with id `key_id`, or null.
    + fn get(key_id: String) ?String
    // Returns whether the set holds a secret with id `key_id`.
    + fn has(key_id: String) bool
    // Returns the ids of the secrets in the set.
    + fn key_ids() Array[String]
    // The number of secrets currently in the set.
    + get length: uint
    // Removes the secret with id `key_id`. Returns `true` if one was removed, `false` otherwise.
    + fn remove(key_id: String) bool
    // Exports all secrets in this set as a JWKS JSON document containing `oct` keys.
    + fn to_jwks() String !Error
}
```

```js
// Settings for creating an asymmetrically signed token with `sign_with`, `sign_of_with`, `sign_into`, and `sign_of_into`.
+ class SignOptions {
    // The asymmetric algorithm to sign with (`rs*`, `ps*`, `es*`, or `eddsa`).
    + algorithm: Algorithm
    // Whether RSA keys smaller than 2048 bits are permitted. Defaults to `false`.
    + allow_weak_rsa_keys: bool
    // Optional single `aud` claim to set on the payload.
    + audience: String
    // Optional `aud` list to set on the payload (takes precedence over `audience` when non-empty).
    + audiences: ?Array[String]
    // Optional JOSE header `cty` (content type).
    + cty: String
    // Lifetime in seconds from `now`. When above 0, sets `exp` and (unless `issued_at` is set) `iat`.
    + expires_in_seconds: uint
    // Optional extra JOSE header parameters. `alg` is always controlled by `algorithm`.
    + headers: ?Map[Value]
    // Optional `jti` claim to set on the payload.
    + id: String
    // When `true` and `issued_at` is null, sets `iat` to `now` even if `expires_in_seconds` is 0.
    + include_issued_at: bool
    // Optional explicit `iat` Unix timestamp in seconds.
    + issued_at: ?uint
    // Optional `iss` claim to set on the payload.
    + issuer: String
    // Optional JOSE header `kid` (key id).
    + key_id: String
    // Optional `nbf` offset in seconds from `now`.
    + not_before_in_seconds: ?uint
    // Optional fixed Unix timestamp in seconds instead of the system clock.
    + now_seconds: ?uint
    // Optional `sub` claim to set on the payload.
    + subject: String
    // JOSE header `typ`. Defaults to `"JWT"`; set to `""` to omit `typ`.
    + typ: String
}
```

```js
// Thrown by streaming I/O APIs (`base64url_decode_into`, `encode_into`, `sign_into`) that can fail with either an `io.IoError` or a `jwt.Error`.
+ union StreamError {
    io(IoError)
    jwt(Error)

    // Returns true when the failure came from the underlying `io.Writer`.
    + get is_io: bool
    // Returns true when the failure is a `jwt.Error`.
    + get is_jwt: bool
    // Human-readable error message.
    + get message: String
    + fn to_string() String
}
```

```js
// Zero-copy view of the three base64url segments of a compact JWT/JWS token.
+ struct TokenView {
    // Base64url-encoded header segment.
    + header: &[u8]
    // Base64url-encoded payload segment.
    + payload: &[u8]
    // Base64url-encoded signature segment.
    + signature: &[u8]
    // Contiguous signing input (`header + "." + payload`).
    + signing_input: &[u8]

    // Splits `token` into its three dot-separated segments without allocating.
    + static fn parse(token: &[u8], max_token_bytes: uint (DEFAULT_MAX_TOKEN_BYTES)) TokenView !Error
}
```
