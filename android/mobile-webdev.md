# Mobile Webdev

**Category:** Android - hardcoded HMAC key, forged uploads, zip-slip
**Difficulty:** Moderate
**Challenge:** Mobile Webdev (Hacker101 CTF)

## Surface

The app loaded an editable content page in a WebView and exposed an upload
endpoint that accepted ZIP archives. Uploads required an HMAC value. The APK
contained a signing-key string even though the in-app HMAC helper was left as
an unfinished stub.

## Findings

### 1. Error messages identified the signature scheme

Uploading without an HMAC returned "HMAC missing". Supplying a short value
returned a length error indicating the digest had to be 16 bytes (32 hex
nibbles). Supplying 32 hex characters returned a mismatch error, confirming
the expected digest size. That points to an MD5-sized HMAC.

### 2. The HMAC key was recoverable from the APK

The signing key string was present in the decompiled app. Testing candidate
combinations of key encoding (ASCII, hex-decoded, Base64) and message form
(raw file bytes, filename, hashes) identified the server's exact check:
HMAC-MD5 using the hex-decoded key over the raw ZIP bytes. With the key
extracted, any ZIP could be signed and accepted.

### 3. Archive extraction allowed path traversal

The server extracted the signed archive without sanitizing entry names.
Including entries with parent-directory segments triggered the application's
path-traversal detection response.

## Root cause

- A secret signing key was shipped inside the client app.
- The signature algorithm was weak and the server returned detailed error
  messages that helped reconstruct it.
- Archive extraction trusted attacker-controlled entry names.

## Fix

- Keep signing keys server-side; never embed them in mobile clients.
- Prefer short-lived, user-bound upload tokens over a global static key.
- Use HMAC-SHA256 with a rotated secret and generic error messages.
- Validate every archive entry: reject absolute paths, drive letters,
  symlinks, and parent-directory segments; canonicalize destinations and
  ensure they remain inside the extraction directory.
- Extract outside the web root with least privilege.

## Takeaway

Client-side secrets plus descriptive validation errors make signature
schemes recoverable. Once a signed upload is possible, test archive extraction
for path traversal and related filesystem flaws.
