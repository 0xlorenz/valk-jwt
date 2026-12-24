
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

### DEFAULT_MAX_JSON_DEPTH

Default maximum JSON nesting depth enforced when parsing JWT headers, payloads, and JWKS.

### DEFAULT_MAX_JSON_ENTRIES

Default maximum JSON entries (object members + array items) enforced when parsing JWT headers
and payloads.

### DEFAULT_MAX_JWKS_BYTES

Default maximum JWKS HTTP response body size (1 MiB) accepted by `JwksClient`.

### DEFAULT_MAX_TOKEN_BYTES

Default maximum accepted compact JWT byte length (16 KiB). Set `Options.max_token_bytes`
to `0` to disable this limit.

### MIN_RSA_BITS

Minimum RSA modulus size in bits per RFC 7518 section 3.3.

## Enums for 'main'

```js
// The algorithms this package signs and verifies with.
+ enum Algorithm { hs256, hs384, hs512, rs256, rs384, rs512, ps256, ps384, ps512, es256, es384, es512, eddsa }
```

### Algorithm

The algorithms this package signs and verifies with.

The HMAC ones (`hs*`) sign and verify with one secret, through `encode` and `decode`. The
others sign with a private key and verify with its public key, through `sign` and
`verify`: RSA with PKCS#1 v1.5 (`rs*`) or PSS padding (`ps*`), ECDSA on P-256, P-384 and
P-521 (`es256`, `es384`, `es512`), and Ed25519 (`eddsa`).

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

### algorithm_from_name

Parses a JWA algorithm name (case-sensitive per RFC 7518) into an `Algorithm`.

Refuses `"none"` and any unknown or unsupported name with `algorithm`.

### algorithm_name

Returns the JWA name of `algorithm` (such as `"HS256"`, `"RS256"`, `"PS256"`, `"ES256"`,
or `"EdDSA"`).

### base64url_decode

Reads base64url, with or without the padding. Throws `syntax` when the text is not that.

### base64url_decode_bytes

Decodes base64url bytes (with or without valid `=` padding) into a `String`.

### base64url_decode_in

Decodes base64url (with or without valid `=` padding) into `out` and returns the bytes written.

Rejects standard base64 `+`/`/`, whitespace, line breaks, malformed padding, and non-canonical
trailing bits with `syntax`. Panics when `out.length < base64url_decoded_size(text.length)`
(or the exact decoded length of `text`).

### base64url_decode_into

Decodes base64url (with or without valid `=` padding) and writes the bytes to `out`.

Processes input in fixed 512-character blocks without heap allocation. Throws `StreamError.jwt`
on invalid base64url syntax and `StreamError.io` when `out` fails.

### base64url_decoded_size

Returns the maximum number of decoded bytes that `length` base64url characters can produce.

### base64url_encode

Writes bytes the way a token writes them: base64url, without the `=` padding.

Every part of a token is written this way, so a program that builds a header of its own, or
reads a key out of a JWK, needs the same encoding.

### base64url_encode_bytes

Encodes raw bytes as unpadded base64url and returns the resulting `String`.

### base64url_encode_in

Writes `data` encoded as unpadded base64url (`-` and `_`, no `=`) into `out` and returns the
number of bytes written.

Panics when `out.length < base64url_encoded_size(data.length)`.

### base64url_encode_into

Writes `data` encoded as unpadded base64url to `out` and returns the bytes written.

### base64url_encoded_size

Returns the exact number of unpadded base64url characters that encode `length` bytes.

### decode

Reads a token, checks its signature, and returns what it says.

The signature is checked against the algorithm the caller expects, not against the one the
token names: a token cannot choose how it is verified, which is the mistake `alg: none`
attacks are built on. `exp` and `nbf` are checked as well, and any audience, issuer, subject,
type, or age requirements configured on `options`.

```valk
let claims = jwt.decode(token, secret) ! {
    if E is .expired : return "your session has ended"
    return "that token is not valid"
}
```

This checks the HMAC algorithms, signed with a secret; tokens signed with a private key are
checked by `verify`. An `options.algorithm` of another kind throws `algorithm`, and an empty
secret throws `key`.

### decode_bytes

Reads a token from raw bytes, checks its HMAC signature with `secret`, and returns `Claims`.

Avoids copying or splitting the token string before verification.

### decode_bytes_to

Reads a token from raw bytes directly into `T`, checking it the way `decode_bytes` does.

### decode_bytes_with_secrets

Checks a token from raw bytes with the secret its `kid` names in `secrets`.

### decode_bytes_with_secrets_to

Checks a token from raw bytes with the secret its `kid` names in `secrets` and decodes
directly into `T`.

### decode_header

Reads the JOSE header of a token without verifying its signature.

Useful for inspecting `kid`, `alg`, `typ`, or custom routing parameters before selecting a
verification key. Nothing returned by this function may be trusted until the token is verified.
Enforces `max_token_bytes` (default 16 KiB; 0 disables) and 3-part compact JWT syntax.

### decode_header_bytes

Reads the JOSE header of a token from raw bytes without verifying its signature.

### decode_to

Reads a token into a class or struct of your own, checking it the way `decode` does.

Decodes the verified payload directly into `T` without materializing an intermediate
`json.Value` tree.

### decode_unverified

Reads what a token says without checking anything at all.

Nothing that comes out of this may be trusted: anyone can write a token. It is for looking at
a token you already refused, or for reading the `iss` of one before you know which secret to
check it with. Enforces `DEFAULT_MAX_TOKEN_BYTES` (16 KiB); use `decode_unverified_bytes` to
customize the limit.

### decode_unverified_bytes

Reads what a token says from raw bytes without checking its signature or claims.

Set `max_token_bytes` to `0` to disable the token size limit.

### decode_unverified_to

Reads a token's payload directly into `T` without checking its signature or claims.

Nothing returned by this function may be trusted until the token is verified.

### decode_with_secrets

Checks a token with the secret its `kid` names in `secrets`, as `decode` checks it with one
secret.

Throws `key` when the token has no `kid` or the set has no secret with it, and `algorithm`
when the secret is pinned to another algorithm.

### decode_with_secrets_to

Checks a token with the secret its `kid` names in `secrets` and decodes directly into `T`.

### encode

Signs claims into a token.

`expires_in_seconds` above 0 adds `exp` and `iat`, which is what a session token wants; a
token without `exp` is valid until the secret changes.

```valk
let token = jwt.encode(json.from(Map[String]{ "sub" => "user-1" }), secret, jwt.Algorithm.hs256, 3600)
```

`key_id` becomes the header's `kid`, so a server that rotates its secrets can tell which one
signed the token; see `SecretSet`.

Only the HMAC algorithms sign with a secret: another algorithm panics, those sign with a
private key through `sign`. An empty secret, claims that are not a JSON object, or an
overflowing expiry timestamp panic as well. Use `encode_with` for a fallible version returning
`String !Error`.

### encode_in

Signs claims into an HMAC token directly into caller-provided `out` and returns bytes written.

Throws `syntax` when `out` is too small to hold the encoded token, `algorithm` for a non-HMAC
algorithm, `key` for an empty secret, and `claim` for non-object claims or overflowing timestamps.

### encode_into

Signs claims into an HMAC token and writes it to `out`, returning the bytes written.

### encode_of

Signs a class or struct of your own into a token, as `json.from` would write it.

```valk
class Session {
    sub: String
    role: String
}

let token = jwt.encode_of(Session { sub: "user-1", role: "admin" }, secret, jwt.Algorithm.hs256, 3600)
```

### encode_of_in

Signs a class or struct of your own into an HMAC token directly into caller-provided `out`
and returns bytes written.

### encode_of_into

Signs a class or struct of your own into an HMAC token and writes it to `out`.

### encode_of_with

Signs a class or struct of your own into a token with an HMAC secret and `EncodeOptions`.

### encode_with

Signs claims into a token with an HMAC secret and full `EncodeOptions`, returning `Error`
instead of panicking on invalid inputs.

Throws `algorithm` for a non-HMAC algorithm, `key` for an empty secret, and `claim` when
`claims` is not a JSON object or a timestamp overflows.

### jwk_thumbprint

Computes the RFC 7638 JWK thumbprint of `jwk` using `hash` (default SHA-256) and returns it
as unpadded base64url.

Supports `RSA`, `EC`, `OKP`, and `oct` JWKs (both public and private — private/optional
members are ignored per RFC 7638). Throws `syntax` for invalid JSON or base64url and `key`
for unsupported `kty` or missing required members.

### jwk_thumbprint_in

Computes the RFC 7638 JWK thumbprint of `jwk` directly into caller-provided `out` as unpadded
base64url and returns the number of bytes written (43 for SHA-256, 64 for SHA-384, 86 for SHA-512).

### private_key_from_jwk

Imports a `crypto.PrivateKey` (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) from a private
JWK JSON document.

### private_key_thumbprint

Computes the RFC 7638 JWK thumbprint of a `crypto.PrivateKey` (default SHA-256).

### private_key_to_jwk

Exports a `crypto.PrivateKey` (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) as a private
JWK JSON document (RFC 7517 / RFC 7518 / RFC 8037).

### public_key_from_jwk

Imports a public key (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) from a JWK JSON document.

### public_key_thumbprint

Computes the RFC 7638 JWK thumbprint of a `crypto.PublicKey` (default SHA-256).

### public_key_to_jwk

Exports a `crypto.PublicKey` (`RSA`, `EC` P-256/P-384/P-521, or `OKP` Ed25519) as a JWK JSON
document (RFC 7517).

Optional `key_id` (`kid`), `algorithm` (`alg`), and `usage` (`use`, default `"sig"`) are
included when non-empty/set. Throws `algorithm` when `algorithm` is an HMAC algorithm or does
not fit `key`.

### secret_from_jwk

Imports a symmetric secret from an `oct` JWK JSON document and returns its raw key bytes.

### secret_thumbprint

Computes the RFC 7638 `oct` JWK thumbprint of a symmetric HMAC `secret` (default SHA-256).

### secret_to_jwk

Exports a symmetric HMAC `secret` as an `oct` JWK JSON document (RFC 7517 / RFC 7518 §6.4).

### sign

Signs claims into a token with a private key, for the RSA, ECDSA and EdDSA algorithms.

`key_id` becomes the header's `kid`, so a verifier that holds several keys, such as a
`KeySet`, can tell which one to use. Throws `algorithm` for an HMAC algorithm, which
`encode` signs with a secret, `key` when the key does not fit the algorithm (including RSA
keys smaller than 2048 bits), and `claim` when `claims` is not a JSON object or the expiry
overflows.

```valk
let key = crypto.PrivateKey.from_pem(pem) ! panic("not a key")
let token = jwt.sign(json.from(Map[String]{ "sub" => "user-1" }), key, jwt.Algorithm.es256, 3600, "key-2024") ! panic("%{E.message}")
```

### sign_into

Signs claims with a private key and writes the resulting compact JWT to `out`.

### sign_of

Signs a class or struct of your own into a token with a private key; see `sign`.

### sign_of_into

Signs a class or struct of your own with a private key and writes the resulting compact JWT to `out`.

### sign_of_with

Signs a class or struct of your own into a token with a private key and full `SignOptions`.

### sign_with

Signs claims into a token with a private key and full `SignOptions`.

### verify

Reads a token, checks its signature with a public key, and returns what it says.

For the RSA, ECDSA and EdDSA algorithms; `options.algorithm` (or `options.algorithms`) says
which algorithm the token must use, and the claims are checked as `decode` checks them. Throws
`algorithm` for an HMAC algorithm, which `decode` checks with a secret, and `key` when the key
does not fit the algorithm (including RSA keys smaller than 2048 bits unless
`options.allow_weak_rsa_keys` is set).

```valk
let key = crypto.PublicKey.from_pem(pem) ! panic("not a key")
let claims = jwt.verify(token, key, jwt.Options { algorithm: jwt.Algorithm.rs256 }) ! panic("%{E.message}")
```

### verify_bytes

Reads a token from raw bytes, checks its asymmetric signature with `key`, and returns `Claims`.

### verify_bytes_to

Reads a token from raw bytes directly into `T`, checking it the way `verify_bytes` does.

### verify_bytes_with_keys

Checks a token from raw bytes with the key its `kid` names in `keys`.

### verify_bytes_with_keys_to

Checks a token from raw bytes with the key its `kid` names in `keys` and decodes directly
into `T`.

### verify_to

Reads a token into a class or struct of your own, checking it the way `verify` does.

Decodes the verified payload directly into `T` without materializing an intermediate
`json.Value` tree.

### verify_with_keys

Checks a token with the key its `kid` names in `keys`, as `verify` checks it with one key.

Throws `key` when the token has no `kid` or the set has no key with it, and `algorithm`
when the key's JWK (or `add_with_algorithm`) is limited to another algorithm.

### verify_with_keys_to

Checks a token with the key its `kid` names in `keys` and decodes directly into `T`.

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

### Claims

What a token says.

The claims the standard names are read into their own fields; `data` holds the whole object,
including whatever else was put in it, and `header` holds the decoded JOSE header.

```valk
let claims = jwt.decode(token, secret) ! panic("%{E.message}")
println(claims.subject)                       // "sub"
println(claims.header.kid)                    // "kid"
println(claims.data["role"].string)           // a claim of your own
```

#### audience

`aud`: who the token is for; the first one when `aud` is a list.

#### audiences

Every `aud` value: one for a plain `aud`, all of them for a list.

#### data

Everything the token says, the claims above included.

#### expires_at

`exp`: the second after which the token is no longer valid, or 0 when it never expires.

#### header

The decoded JOSE header of the token.

#### id

`jti`: the id of the token.

#### issued_at

`iat`: the second the token was made, or 0.

#### issuer

`iss`: who made the token.

#### not_before

`nbf`: the second before which the token is not valid yet, or 0.

#### subject

`sub`: who the token is about.

#### bool

Returns a claim as a bool, or false.

#### float

Returns a claim as a float, or 0.0.

#### get

Returns a claim by name, json null when it is not there.

#### has

Returns whether the token says anything about this claim.

#### int

Returns a claim as a number, or 0.

#### is_expired

Returns whether the token is expired, allowing for `leeway_seconds` of clock difference.

#### is_expired_at

Returns whether the token is expired at Unix timestamp `at_seconds`.

#### is_not_yet_valid

Returns whether the token's `nbf` lies in the future, allowing for `leeway_seconds`.

#### is_not_yet_valid_at

Returns whether the token's `nbf` lies after Unix timestamp `at_seconds`.

#### is_valid_now

Returns whether the token is currently valid with respect to both `exp` and `nbf`.

#### string

Returns a claim as text, or "" when it is not there.

#### strings

Returns a string-array claim (such as `roles` or `scopes`), or an empty array when absent.

#### to_type

Reads the claims into a class or struct of your own, as `json.Value.to_type` does.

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

### EncodeOptions

Settings for creating an HMAC-signed token with `encode_with`, `encode_of_with`, `encode_in`,
and `encode_into`.

#### algorithm

The HMAC algorithm to sign with (`hs256`, `hs384`, or `hs512`).

#### audience

Optional single `aud` claim to set on the payload.

#### audiences

Optional `aud` list to set on the payload (takes precedence over `audience` when non-empty).

#### cty

Optional JOSE header `cty` (content type).

#### expires_in_seconds

Lifetime in seconds from `now`. When above 0, sets `exp` and (unless `issued_at` is set)
`iat`.

#### headers

Optional extra JOSE header parameters. `alg` is always controlled by `algorithm`.

#### id

Optional `jti` claim to set on the payload.

#### include_issued_at

When `true` and `issued_at` is null, sets `iat` to `now` even if `expires_in_seconds` is 0.

#### issued_at

Optional explicit `iat` Unix timestamp in seconds.

#### issuer

Optional `iss` claim to set on the payload.

#### key_id

Optional JOSE header `kid` (key id).

#### not_before_in_seconds

Optional `nbf` offset in seconds from `now`.

#### now_seconds

Optional fixed Unix timestamp in seconds instead of the system clock.

#### subject

Optional `sub` claim to set on the payload.

#### typ

JOSE header `typ`. Defaults to `"JWT"`; set to `""` to omit `typ`.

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

### Error

Thrown when a token cannot be read or cannot be trusted.

- `syntax`: the token is not three parts separated by dots, a part is not base64url without
  padding, the header or the claims are not a JSON object, or the header names `crit`
  extensions.
- `signature`: the signature does not belong to this token and this secret. A token that was
  changed by anyone reaches you as this.
- `algorithm`: the token was signed with another algorithm than the one asked for, `none`
  included.
- `expired`: `exp` has passed.
- `not_yet_valid`: `nbf` lies in the future.
- `claim`: a claim the caller asked for is missing or is not what it asked for, such as an
  audience or an issuer that does not match, or an `exp`, `nbf` or `iat` that is not a number.
- `key`: no key to check the token with: an empty secret, a `KeySet` without the token's `kid`, or a key that
  does not fit the algorithm, such as an EC key for RS256. Also thrown by `sign` for a key
  that cannot sign with the algorithm.
- `fetch`: a JWKS document could not be fetched from its URL, or the server answered with a
  non-2xx status.

Every one of these means the token must be refused; they are apart so that a program can
tell an expired session from a forged one.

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

### Header

The decoded JOSE header of a JWT.

Standard header parameters (`alg`, `typ`, `kid`, `cty`, `jku`, `x5u`, `x5t`, `x5t_s256`,
`crit`) are available directly, and `data` holds the complete header JSON object including
any custom parameters.

#### alg

`alg`: the algorithm named by the token header.

#### crit

`crit`: critical header parameter names declared by the token.

#### cty

`cty`: the content type, or `""` when absent.

#### data

Everything in the header JSON object.

#### jku

`jku`: the JWK Set URL, or `""` when absent.

#### kid

`kid`: the key identifier, or `""` when absent.

#### typ

`typ`: the token media type (such as `"JWT"`, `"at+jwt"`, or `"dpop+jwt"`), or `""`.

#### x5t

`x5t`: the X.509 certificate SHA-1 thumbprint, or `""` when absent.

#### x5t_s256

`x5t#S256`: the X.509 certificate SHA-256 thumbprint, or `""` when absent.

#### x5u

`x5u`: the X.509 certificate chain URL, or `""` when absent.

#### bool

Returns a header parameter as a bool, or `false` when absent or not a bool.

#### get

Returns a header parameter by name, or JSON null when absent.

#### has

Returns whether the header contains a parameter with this name.

#### int

Returns a header parameter as an integer, or `0` when absent or not a number.

#### string

Returns a header parameter as text, or `""` when absent or not a string.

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

### HmacSigner

Reusable high-throughput HMAC JWT signer that precomputes the HMAC key schedule and
base64url header once and reuses internal scratch buffers across calls.

Use `HmacSigner` on hot paths (such as issuing many tokens with the same secret) instead of
`jwt.encode`. Not shared across threads; create one per thread/worker.

#### encode

Signs `claims` into a compact JWT using the precomputed key schedule and default header.

#### encode_in

Signs `claims` directly into caller-provided `out` and returns the number of bytes written.

Throws `syntax` when `out` is too small for the token.

#### encode_into

Signs `claims` and writes the resulting compact JWT to `out`, returning bytes written.

#### encode_of

Signs a class or struct of your own into a compact JWT using the precomputed key schedule.

#### encode_of_in

Signs a class or struct of your own directly into caller-provided `out` and returns bytes written.

#### encode_of_into

Signs a class or struct of your own and writes the resulting compact JWT to `out`.

#### encode_with

Signs `claims` with per-token `EncodeOptions` (whose `algorithm` must match this signer's
algorithm).

#### new

Creates a reusable signer for `secret` and HMAC `algorithm`.

Throws `algorithm` for a non-HMAC algorithm and `key` for an empty secret.

#### sign_raw_in

Computes the raw HMAC digest of `signing_input` into `out` using the precomputed key
schedule and returns the digest size in bytes.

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

### HmacVerifier

Reusable high-throughput HMAC JWT verifier that precomputes the HMAC key schedule once and
reuses an internal scratch buffer across verifications.

Not shared across threads; create one per thread/worker.

#### decode

Verifies `token` with the verifier's configured `options` and returns `Claims`.

#### decode_to

Verifies `token` with the verifier's configured `options` and decodes directly into `T`.

#### decode_to_with

Verifies `token` with per-call `options` and decodes directly into `T`.

#### decode_with

Verifies `token` with per-call `options` and returns `Claims`.

#### new

Creates a reusable verifier for `secret` and default `options`.

Throws `algorithm` when `options` selects a non-HMAC algorithm (or an empty allowlist),
and `key` when `secret` is empty.

#### verify_raw

Checks a raw `signature` against `signing_input` in constant time using the precomputed
primary HMAC key schedule without allocating.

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

### JwksClient

Fetches, caches and refreshes a provider's JWKS document for verifying OAuth and OpenID
Connect tokens.

Keys are cached for `JwksOptions.cache_ttl_seconds` (or per `Cache-Control` when
`respect_cache_control` is enabled), with optional stale-while-revalidate, stale-if-error,
and conditional HTTP (`ETag` / `Last-Modified` / `304 Not Modified`) support. Concurrent
callers arriving during a cold start, cache expiry, or unknown-`kid` rotation coalesce onto a
single in-flight HTTP fetch so the JWKS endpoint is never stampeded.

A `JwksClient` is thread-safe (`$atomic`) and can be shared across both coroutines and
multi-worker `http.Server` threads.

```valk
let jwks = jwt.JwksClient.new("https://accounts.google.com/.well-known/jwks.json")
let claims = jwks.verify(token, jwt.Options { algorithm: jwt.Algorithm.rs256, issuer: "https://accounts.google.com" }) ! panic("%{E.message}")
```

#### url

The JWKS endpoint URL.

#### close

Releases the calling thread's cached key set for this client.

#### invalidate

Invalidates the cached JWKS document so the next `keys` or `verify` call fetches fresh keys.

#### keys

Returns a `KeySet` copy from the cache when within TTL (or stale-while-revalidate window),
or fetches a fresh copy with `refresh`. Concurrent callers coalesce onto a single HTTP fetch.

#### new

Creates a client for the JWKS document at `url`. Nothing is fetched until `keys`,
`refresh` or `verify` is called.

#### refresh

Fetches the JWKS document from `url`, parses it into a `KeySet` and updates the cache.

Concurrent calls while a fetch is already in flight coalesce onto that fetch. Throws
`fetch` when the HTTP request fails, exceeds `max_response_bytes`, or returns a non-2xx
status, and `syntax` when the response body is not a valid JWKS document. On failure, any
previously cached keys remain intact.

#### verify

Verifies `token` against the JWKS keys, as `verify_with_keys` does.

Validates token syntax, size limit, expected algorithm, and `kid` before issuing any HTTP
fetch. Uses the cached `KeySet` while fresh (or within `stale_while_revalidate_seconds`);
if the token's `kid` is missing from a cached set and `min_refresh_seconds` have elapsed
since the last fetch attempt, refreshes once (coalescing concurrent refreshes) and re-verifies.

#### verify_bytes

Verifies `token` from raw bytes against the JWKS keys and returns `Claims`.

#### verify_bytes_to

Reads a token from raw bytes directly into `T`, checking it the way `verify_bytes` does.

#### verify_to

Reads a token into a class or struct of your own, checking it the way `verify` does.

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

### JwksOptions

Settings for `JwksClient`.

#### cache_ttl_seconds

How long a fetched key set is cached before `keys` and `verify` fetch a fresh copy, in
seconds. Set to `0` to disable TTL caching.

#### headers

Optional custom HTTP headers sent with JWKS requests (such as `User-Agent` or
`Authorization`). Merged onto `http_options.headers` when both are set.

#### http_options

Extra `valk.http.Options` for fetching the JWKS endpoint (such as custom TLS certificates
or request headers). Distinct from `jwt.Options`.

#### max_cache_ttl_seconds

Upper bound in seconds when `respect_cache_control` is `true` (default `86_400`; `0`
disables the upper clamp).

#### max_response_bytes

Maximum accepted JWKS HTTP response body size in bytes, or `0` to disable. Defaults to
1 MiB (`DEFAULT_MAX_JWKS_BYTES`).

#### min_cache_ttl_seconds

Lower bound in seconds when `respect_cache_control` is `true` (default `0`).

#### min_refresh_seconds

Minimum seconds between refreshes triggered by an unknown `kid` in `verify`, so tokens
with bogus key ids cannot hammer the JWKS endpoint.

#### respect_cache_control

When `true`, honors HTTP `Cache-Control` response directives (`max-age`, `s-maxage`,
`no-cache`, `no-store`) clamped to `[min_cache_ttl_seconds, max_cache_ttl_seconds]`.

#### stale_if_error_seconds

Extra seconds past TTL during which cached keys may be served as fallback if a refresh
fails (default `0`, disabled). When `respect_cache_control` is `true`,
`Cache-Control: stale-if-error=N` overrides this value.

#### stale_while_revalidate_seconds

Extra seconds past TTL during which cached keys are served immediately while a background
refresh runs asynchronously (default `0`, disabled). When `respect_cache_control` is
`true`, `Cache-Control: stale-while-revalidate=N` overrides this value.

#### timeout_ms

Request timeout when fetching the JWKS document, in milliseconds. Ignored when
`http_options` is set.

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

### KeySet

Public keys by key id, as an OAuth or OpenID Connect provider publishes them in a JWKS
document, for `verify_with_keys`.

```valk
let keys = jwt.KeySet.from_jwks(jwks_text) ! panic("%{E.message}")
let claims = jwt.verify_with_keys(token, keys, jwt.Options { algorithm: jwt.Algorithm.rs256 }) ! panic("%{E.message}")
```

#### add

Adds `key` under `key_id`, replacing a key with that id (without algorithm pinning).

#### add_jwk

Imports a single public JWK into the set and returns the key id it was stored under.

Uses `key_id` when non-empty, otherwise the JWK's `kid`, and falls back to its RFC 7638
SHA-256 thumbprint. Preserves any `alg` pinning declared on the JWK.

#### add_with_algorithm

Adds `key` under `key_id` and pins it to `algorithm`, like a JWK with an `alg` field.

#### algorithm_of

Returns the pinned algorithm name for `key_id` (e.g. `"RS256"`), or null if unrestricted.

#### clear

Removes all keys from the set.

#### clone

Returns an independent copy of this key set.

#### from_jwks

Reads a JWKS document, `{"keys": [...]}`.

Keys without a `kid`, keys whose `use` is present and not `"sig"`, keys whose `key_ops`
is present and does not include `"verify"`, and keys of a type `crypto.PublicKey.from_jwk`
does not read are skipped so a document may list more than this package uses. Throws
`syntax` when the text is not a valid JWKS document.

#### get

Returns the key with id `key_id`, or null.

#### has

Returns whether the set holds a key with id `key_id`.

#### key_ids

Returns the ids of the keys in the set.

#### length

The number of keys currently in the set.

#### remove

Removes the key with id `key_id`. Returns `true` if a key was removed, `false` otherwise.

#### to_jwks

Exports all public keys in this set as a standard JWKS JSON document (`{"keys":[...]}`).

Each exported JWK carries `kid`, `use: "sig"`, and `alg` when pinned.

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

### KeySigner

Reusable asymmetric JWT signer (`RS*`, `PS*`, `ES*`, `EdDSA`) that validates key fit and
precomputes the base64url header once and reuses internal scratch buffers across calls.

Not shared across threads; create one per thread/worker.

#### new

Creates a reusable signer for `key` and asymmetric `algorithm`.

Throws `algorithm` for an HMAC algorithm and `key` when `key` does not fit `algorithm`
(including RSA keys smaller than 2048 bits unless `allow_weak_rsa_keys` is `true`).

#### sign

Signs `claims` into a compact JWT using the precomputed header and reusable buffers.

#### sign_into

Signs `claims` and writes the resulting compact JWT to `out`, returning bytes written.

#### sign_of

Signs a class or struct of your own into a compact JWT.

#### sign_of_into

Signs a class or struct of your own and writes the resulting compact JWT to `out`.

#### sign_with

Signs `claims` with per-token `SignOptions` (whose `algorithm` must match this signer).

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

### KeyVerifier

Reusable asymmetric JWT verifier (`RS*`, `PS*`, `ES*`, `EdDSA`) that validates key fit once
and reuses an internal scratch buffer across verifications.

Not shared across threads; create one per thread/worker.

#### new

Creates a reusable verifier for `key` and default `options`.

Throws `algorithm` when `options` selects an HMAC algorithm (or empty allowlist) and `key`
when `key` cannot verify any configured algorithm.

#### verify

Verifies `token` with the verifier's configured `options` and returns `Claims`.

#### verify_to

Verifies `token` with the verifier's configured `options` and decodes directly into `T`.

#### verify_to_with

Verifies `token` with per-call `options` and decodes directly into `T`.

#### verify_with

Verifies `token` with per-call `options` and returns `Claims`.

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

### Options

What a token has to satisfy to be accepted.

The algorithm is checked against what the caller expects rather than against what the token
says, which is what keeps a token from choosing how it is verified.

#### algorithm

The algorithm the token must be signed with (ignored when `algorithms` is set).

#### algorithms

Optional explicit allowlist of algorithms (for safe algorithm migration such as RS256 to
ES256). Every entry must match the API kind (all HMAC for `decode`, all asymmetric for
`verify`); mixing kinds or passing an empty list throws `algorithm`.

#### allow_weak_rsa_keys

Whether RSA keys smaller than 2048 bits are permitted. Defaults to `false` (enforcing
RFC 7518 section 3.3).

#### allowed_crit

Optional list of critical (`crit`) JOSE header extensions understood by the caller. When
`null` (default), any token carrying `crit` is refused per RFC 7515 section 4.1.11.

#### audience

The audience the token must carry, or `""` to accept any. When `aud` is a list, the
audience has to be one of its values.

#### audiences

Optional list of accepted audiences. When non-empty, the token's `aud` must contain at
least one entry from this list.

#### id

The JWT ID (`jti`) the token must carry, or `""` to accept any.

#### issuer

The issuer the token must carry, or `""` to accept any.

#### issuers

Optional list of accepted issuers. When non-empty, `iss` must equal one of these values.

#### leeway_seconds

How much clock difference to allow when checking `exp`, `nbf`, and `max_age_seconds`, in
seconds.

#### max_age_seconds

Maximum allowed token age in seconds based on `iat`, or `0` to disable. When set, `iat`
is required and tokens whose `iat` is older than `max_age_seconds` (beyond leeway) are
refused with `expired`, while tokens whose `iat` lies in the future (beyond leeway) are
refused with `not_yet_valid`.

#### max_token_bytes

Maximum accepted compact JWT byte length, or `0` to disable. Defaults to 16 KiB.

#### now_seconds

Optional fixed Unix timestamp in seconds to validate time claims against instead of the
system clock. Useful for deterministic testing and replay verification.

#### require_audience

Whether a token without at least one `aud` is refused.

#### require_expiry

Whether a token without `exp` is refused.

#### require_id

Whether a token without a non-empty `jti` is refused.

#### require_issued_at

Whether a token without `iat` is refused.

#### require_issuer

Whether a token without a non-empty `iss` is refused.

#### require_not_before

Whether a token without `nbf` is refused.

#### require_subject

Whether a token without a non-empty `sub` is refused.

#### required_claims

Optional list of claim names that must be present and non-null in the payload.

#### required_cty

Required JOSE header `cty` value (matched ASCII case-insensitively), or `""` to accept any.

#### required_type

Required JOSE header `typ` value (matched ASCII case-insensitively, e.g. `"at+jwt"` or
`"dpop+jwt"`), or `""` to accept any.

#### subject

The subject (`sub`) the token must carry, or `""` to accept any.

#### validator

Optional custom claim validation callback invoked after signature, header, and standard
claim checks pass. Return `null` to accept, or an error message string to reject with `claim`.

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

### SecretSet

HMAC secrets by key id, for rotating the secret without refusing the tokens signed before.

Sign new tokens with the newest secret and its id (the `key_id` of `encode`), and keep the
older secrets in the set until the tokens they signed have expired, then retire them with
`remove`.

```valk
let secrets = jwt.SecretSet {}
secrets.add("2026-09", new_secret)
secrets.add("2026-06", old_secret)
let token = jwt.encode(claims, new_secret, jwt.Algorithm.hs256, 3600, "2026-09")
let checked = jwt.decode_with_secrets(token, secrets) ! panic("%{E.message}")
```

#### add

Adds `secret` under `key_id`, replacing a secret with that id (without algorithm pinning).

#### add_jwk

Imports a single `oct` JWK into the set and returns the key id it was stored under.

Uses `key_id` when non-empty, otherwise the JWK's `kid`, and falls back to its RFC 7638
SHA-256 thumbprint. Preserves any `alg` pinning declared on the JWK.

#### add_with_algorithm

Adds `secret` under `key_id` and pins it to `algorithm`, like an `oct` JWK with an `alg` field.

#### algorithm_of

Returns the pinned algorithm name for `key_id` (e.g. `"HS256"`), or null if unrestricted.

#### clear

Removes all secrets from the set.

#### clone

Returns an independent copy of this secret set.

#### from_jwks

Reads symmetric `oct` keys from a JWKS document, `{"keys": [...]}`.

Skips keys without a `kid`, non-`oct` keys, keys whose `use` is present and not `"sig"`,
keys whose `key_ops` is present and does not include `"verify"`, and keys with invalid `k`.

#### get

Returns the secret with id `key_id`, or null.

#### has

Returns whether the set holds a secret with id `key_id`.

#### key_ids

Returns the ids of the secrets in the set.

#### length

The number of secrets currently in the set.

#### remove

Removes the secret with id `key_id`. Returns `true` if one was removed, `false` otherwise.

#### to_jwks

Exports all secrets in this set as a JWKS JSON document containing `oct` keys.

Warning: the output contains raw symmetric secret material; handle accordingly.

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

### SignOptions

Settings for creating an asymmetrically signed token with `sign_with`, `sign_of_with`,
`sign_into`, and `sign_of_into`.

#### algorithm

The asymmetric algorithm to sign with (`rs*`, `ps*`, `es*`, or `eddsa`).

#### allow_weak_rsa_keys

Whether RSA keys smaller than 2048 bits are permitted. Defaults to `false`.

#### audience

Optional single `aud` claim to set on the payload.

#### audiences

Optional `aud` list to set on the payload (takes precedence over `audience` when non-empty).

#### cty

Optional JOSE header `cty` (content type).

#### expires_in_seconds

Lifetime in seconds from `now`. When above 0, sets `exp` and (unless `issued_at` is set)
`iat`.

#### headers

Optional extra JOSE header parameters. `alg` is always controlled by `algorithm`.

#### id

Optional `jti` claim to set on the payload.

#### include_issued_at

When `true` and `issued_at` is null, sets `iat` to `now` even if `expires_in_seconds` is 0.

#### issued_at

Optional explicit `iat` Unix timestamp in seconds.

#### issuer

Optional `iss` claim to set on the payload.

#### key_id

Optional JOSE header `kid` (key id).

#### not_before_in_seconds

Optional `nbf` offset in seconds from `now`.

#### now_seconds

Optional fixed Unix timestamp in seconds instead of the system clock.

#### subject

Optional `sub` claim to set on the payload.

#### typ

JOSE header `typ`. Defaults to `"JWT"`; set to `""` to omit `typ`.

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

### StreamError

Thrown by streaming I/O APIs (`base64url_decode_into`, `encode_into`, `sign_into`) that can
fail with either an `io.IoError` or a `jwt.Error`.

#### is_io

Returns true when the failure came from the underlying `io.Writer`.

#### is_jwt

Returns true when the failure is a `jwt.Error`.

#### message

Human-readable error message.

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

### TokenView

Zero-copy view of the three base64url segments of a compact JWT/JWS token.

References slices of the original token buffer without allocating.

#### header

Base64url-encoded header segment.

#### payload

Base64url-encoded payload segment.

#### signature

Base64url-encoded signature segment.

#### signing_input

Contiguous signing input (`header + "." + payload`).

#### parse

Splits `token` into its three dot-separated segments without allocating.

Throws `syntax` when `max_token_bytes > 0` and `token.length > max_token_bytes`, or when
`token` does not contain exactly three segments separated by two `.` bytes.
