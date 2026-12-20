# H1 Thermostat

**Category:** Android - hardcoded secrets and client-side MAC key
**Difficulty:** Easy
**Challenge:** H1 Thermostat (Hacker101 CTF)

## Surface

The challenge served an Android APK. After the app was built and downloaded,
the UI displayed a thermostat and sent temperature commands to a server. A
request class built a JSON command, Base64-encoded it, and attached custom
headers before sending the request.

## Recon

1. Triggered the on-demand APK build and downloaded the package.
2. Unpacked the APK and searched DEX strings for flag-like values, header
   names, and URLs.
3. Decompiled the APK with `jadx` to understand how the constants were used.

## Findings

### 1. Plaintext header secret

The request class placed a literal secret value into a custom request
header. Dynamic interception of a request would also reveal this value.

### 2. Derivation key for the MAC header

The same class computed a custom MAC value over the encoded payload using a
hardcoded key string. The header value itself was Base64-encoded digest
output, so it was not reversible; however, the key used to compute it was a
literal in the decompiled code. Both secrets were therefore recoverable from
the APK alone.

## Root cause

- Secret values were compiled into the client application.
- The app used a custom `MD5(key || payload)`-style construction instead of a
  standard server-keyed MAC, and sent a static header as if it were
  authentication.

Any value shipped to a client is attacker-readable. Static analysis is
enough; no emulator is required to recover literals from an APK.

## Fix

- Never embed secrets, API keys, or flag values in client code.
- Authenticate and authorize requests on the server with short-lived,
  user-bound tokens.
- If message integrity is required, use HMAC-SHA256 with a server-held key
  (or an authenticated transport/signing scheme). Avoid custom MD5
  constructions.
- Treat all client-supplied headers as untrusted input.

## Takeaway

For Android challenges and real apps, start with `unzip`, `strings`, and
source/DEX inspection. Then decompile to see whether recovered strings are
plain headers, keys, endpoints, or signing material.
