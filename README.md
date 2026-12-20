# Hacker101 CTF - Web & Android Field Notes

Original, sanitized write-ups from hands-on work in the authorized
Hacker101 CTF lab environment.

## Snapshot

- **20 fully completed challenges** across Web and Android
- **250+ points** on Hacker101 CTF
- Focus areas: **web application security, API logic, and Android static analysis**

## What this repository shows

I use CTF labs to practice the same loop I would use on a real application:

1. Map the attack surface and trust boundaries.
2. Read the application's own clues: HTML, JavaScript, error messages, headers,
   source files, APK resources, and API documentation.
3. Turn small signals into a reproducible finding.
4. Explain the **root cause** and the **defensive fix**, not just the payload.

Every note in this repository has been rewritten and sanitized. It contains no
flags, credentials, instance identifiers, session tokens, or ready-to-run
exploit chains.

## Skills practiced

| Area | Topics |
|---|---|
| Web access control | IDOR, broken object-level authorization, mass assignment, client-side-only admin checks |
| Authentication & sessions | SQL injection auth bypass, weak credential oracles, cookie forgery, cross-version token confusion |
| Injection | SQL injection (error, boolean, UNION), second-order command injection, template inclusion/injection |
| Server-side flaws | SSRF to internal services, path-normalization differences, file-upload and archive-extraction flaws |
| API security | Swagger/OpenAPI discovery, hidden verbs and parameters, GraphQL introspection and mutation authorization |
| Android | APK static analysis, manifest review, deep links, WebView hardening, JavaScript bridges, hardcoded secrets, client-side crypto |
| Tooling | `curl`, Python 3, `jadx`, APK/ZIP tooling, custom protocol and oracle scripts |

## Case studies

### Web

| Write-up | Core lesson |
|---|---|
| [Encrypted Pastebin](web/encrypted-pastebin.md) | Verbose crypto errors become an oracle; unauthenticated encrypted client state and forged ciphertext can lead to SQL injection |
| [RTFM](web/rtfm.md) | API version drift, inconsistent authentication, path normalization differences, and SSRF against internal-only routes |
| [Hackyholidays CTF](web/hackyholidays.md) | A chain of mini-apps: IDs and cookies are not access control, templates need isolation, and integrity checks need server-side keys |
| [Postbook](web/postbook.md) | Every object identifier needs an authorization check on every action |
| [Photo Gallery](web/photo-gallery.md) | Chaining SQL injection into file read, source review, and command injection |
| [BugDB (GraphQL)](web/bugdb-graphql.md) | Hiding a field in one query path does not protect it in nested resolvers or mutations |
| [Model E1337 (bonus deep dive)](web/model-e1337.md) | XXE source disclosure plus linear algebra against an affine PRNG |
| [Cody's First Blog](web/codys-first-blog.md) | PHP include abuse, missing admin auth, and stored PHP in comments |
| [TempImage](web/tempimage.md) | Upload validation bypass combined with filename path traversal |
| [Ticketastic: Live Instance](web/ticketastic-live-instance.md) | Stored HTML injection/CSRF against an admin bot, then SQL injection |
| [XSS Playground by zseano](web/xss-playground-zseano.md) | Hidden API action and a static client-side authorization header |
| [OSU CTF](web/osu-ctf.md) | Login SQLi bypass, client-side-only admin check, predictable object IDs |
| [Micro-CMS v2](web/micro-cms-v2.md) | SQL injection login oracle and missing POST authorization |
| [Y2FuIHlvdSByZWNvbj8/ (File Dropper)](web/y2fu-file-dropper.md) | Filename blacklist bypass plus traversal to executable web root |

### Android

| Write-up | Core lesson |
|---|---|
| [H1 Thermostat](android/h1-thermostat.md) | A client APK is attacker-readable: hardcoded headers and MAC keys are recoverable |
| [Intentional Exercise](android/intentional-exercise.md) | Exported deep links plus a client-side signing key allow forged URL signatures |
| [Oauthbreaker](android/oauthbreaker.md) | Redirect URI allowlisting and WebView JavaScript bridges must be treated as security boundaries |
| [Mobile Webdev](android/mobile-webdev.md) | A signing key shipped in the app enables forged uploads; archive extraction must validate entry paths |

## Reading guide

Each write-up follows the same short structure:

- **Surface** - what the app exposed
- **Signal** - what looked unusual
- **Finding** - the vulnerability class and root cause
- **Fix** - what the application should do instead
- **Takeaway** - a reusable methodology lesson

## Scope and ethics

All testing was performed only against the intentionally vulnerable,
authorized Hacker101 CTF lab instances. Nothing here targets real systems.
The goal of publishing these notes is to demonstrate defensive thinking and
responsible methodology.
