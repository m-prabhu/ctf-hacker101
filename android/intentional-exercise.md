# Intentional Exercise

**Category:** Android - exported deep link and client-side signing secret
**Difficulty:** Easy
**Challenge:** Intentional Exercise (Hacker101 CTF)

## Surface

The Android app consisted of a single exported activity containing a WebView.
Its manifest declared browsable deep-link intent filters for a custom host.
The activity built a URL from the incoming deep-link URI and loaded it in the
WebView.

## Recon

1. Downloaded and decompiled the APK.
2. Reviewed the manifest for exported components and intent filters.
3. Read the activity source to reconstruct the URL and hash construction.
4. Probed the service root to discover routes that were linked from an
   unsigned page.

## Findings

### 1. Deep-link path became a server route

The activity stripped the scheme and host from the incoming URI and appended
the remaining path to a fixed server prefix. If the caller used a deep link
with a path, that path directly influenced the URL loaded by the WebView.

### 2. Client-side signature with a hardcoded key

The activity computed a SHA-256 digest over a hardcoded key followed by the
attacker-controlled path/query string, then appended the hex digest as a
`hash` parameter. Because the key was embedded in the APK, the same digest
could be recomputed for any chosen path.

### 3. Route discovery and forged request

An unsigned landing route returned a link to a protected path. Recomputing
the digest for that path with the extracted key produced a valid signed URL,
which returned the protected response. Reproducing the app's exact query
string construction was important for matching the server's expected digest.

## Root cause

- A signing key was stored in the client.
- The client computed an integrity "signature" over a URL path using a
  simple prefix hash construction.
- An exported browsable activity allowed external input to drive the WebView.

## Fix

- Do not ship signing keys in a client app. Authenticate users server-side
  with sessions or short-lived tokens.
- If integrity protection is required, use HMAC-SHA256 with a server-only key.
- Restrict deep-link handling with an allowlist and validate all inputs on
  the server.
- Prefer Android App Links with domain verification and explicit handling of
  untrusted URIs.

## Takeaway

Decompile exported activities and reconstruct URL/signature logic from the
source. Any secret used by the client to "sign" requests can be extracted and
replayed.
