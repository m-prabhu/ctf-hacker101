# Oauthbreaker

**Category:** Android - OAuth redirect handling, WebView bridge, obfuscated client secret
**Difficulty:** Moderate
**Challenge:** Oauthbreaker (Hacker101 CTF)

## Surface

The app implemented an OAuth-style flow with two activities:

- A launcher activity that opened an authorization URL in the browser.
- A callback activity that loaded a URI in a WebView and exposed a JavaScript
  interface to page scripts.

## Findings

### 1. Unvalidated OAuth redirect target leaked the token

The launcher accepted a redirect URI from a deep-link query parameter and
embedded it into the authorization URL. The authorization endpoint did not
validate the redirect target against an allowlist and placed the resulting
token into that target URL. Supplying an alternate redirect value caused the
authorization response to reveal the protected token directly.

**Fix:** validate redirect URIs with an exact server-side allowlist, require
per-request consent, bind tokens to a registered client, and use state/PKCE.

### 2. WebView loaded attacker-controlled content with JavaScript enabled

The callback activity accepted a `uri` query parameter from its intent and
loaded it in a WebView with JavaScript enabled. It also overrode SSL error
handling to proceed despite certificate errors.

**Fix:** restrict WebView navigation to trusted origins, avoid loading
attacker-controlled URLs, and never continue on TLS errors.

### 3. JavaScript bridge exposed a secret-computing method

The WebView registered a JavaScript interface with a method that computed a
hidden page path. The method decoded an embedded array with an index-based
normalization step and ran it as a small bytecode VM. Reimplementing that VM
from the decompiled Java produced the secret path, which could be fetched
directly from the service.

**Fix:** do not store secrets or secret paths in client logic, and do not
expose privileged JavaScript bridges to untrusted pages.

## Root cause

- Security decisions were made in client code and trusted by the server.
- The redirect allowlist was missing.
- The WebView bridge made a client-only secret available to any script loaded
  in that WebView.

## Takeaway

Combine source review with protocol testing. For Android OAuth/WebView apps,
inspect redirect handling, exported deep links, WebView settings, JavaScript
interfaces, and any obfuscated client logic.
