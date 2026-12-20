# Hackyholidays CTF

**Category:** Web - multi-app chain, IDOR, client-side trust, templates, mass assignment
**Difficulty:** Moderate (12 findings)
**Challenge:** Hackyholidays CTF (Hacker101 CTF)

## Surface

A holiday-themed site linked to multiple small applications under one host,
including a people rating app, shop, login page, diary, mail generator,
forum, quiz, signup manager, recon page, and attack console.

## Signals

- `robots.txt` disclosed an unusual path and extra metadata.
- One page loaded a local bundled script instead of a CDN copy; the file had
  extra logic appended to it.
- Several mini-apps encoded object identifiers or session data as Base64 JSON.
- Error messages, source links, and client-side validation differed between
  apps.

## Findings by pattern

### Hidden paths and client-side logic

- A robots file exposed a hidden route.
- The local script appended string fragments to DOM attributes to build a
  hidden value and the next route. All client-delivered code should be treated
  as public; obfuscation is not secrecy.

### Identifier and session tampering

- An app accepted Base64-encoded JSON object IDs. Changing the encoded ID
  accessed an unlisted record.
- A session-listing endpoint returned encoded session objects containing
  another user's identifier; that identifier could then be used on a user
  lookup endpoint.
- A login cookie was simply Base64 JSON with an `admin` boolean. Re-encoding
  it with the elevated value unlocked an admin-only file.
- A password-protected archive used a weak, guessable password.

### Input validation and template issues

- A diary template selector filtered a dangerous filename string naively.
  Duplicating and interleaving the filtered fragment caused the filter to
  miss it while the filesystem still resolved the intended template.
- A mail preview accepted template markup and structured preview data.
  Nesting a template directive inside a data value caused server-side
  rendering of a restricted template.
- A signup form trusted client-side validation and accepted scientific
  notation/out-of-range values. A mass-assignment field let the client mark
  the account as an administrator.
- Source code and a README distributed in a public archive revealed the
  default credentials and the intended admin flag logic.

### Weak credentials, SQL injection, and SSRF chains

- A forum login used predictable credentials, and an exposed database admin
  panel contained password hashes.
- A quiz name field was SQL-injectable; boolean-style extraction recovered
  the admin password.
- A recon album endpoint was SQL-injectable and could be steered into a
  server-side request to an internal API. The chain exposed privileged
  credentials for the attack console.

### Integrity checks without a server-side secret

- The attack console accepted a payload containing a target and a hash. The
  hash was a plain MD5 over a recovered static salt plus the target address.
  Once the salt was known, a payload could be forged for a different target.
- A loopback target was blocked, but a wildcard-style address reached the
  intended completion flow. Integrity checks must use a server-side keyed
  MAC and must validate the target against an allowlist.

## Root cause

- Client-supplied identifiers, cookies, and form fields were trusted as
  authorization decisions.
- Multiple small apps repeated weak validation patterns: blacklist filtering,
  client-side enforcement, mass assignment, and unsafe template composition.
- Static/signature checks used recoverable secrets and weak hash
  constructions.

## Fix

- Enforce authorization server-side for every object operation.
- Use opaque server-side sessions and signed, high-entropy tokens.
- Use allowlists, canonicalize paths, and render untrusted data as data, never
  as executable templates.
- Derive roles and ownership from the server, not hidden form fields.
- Use HMAC-SHA256 with a server-side key for integrity; never ship signing
  secrets in client apps.
- Keep configuration, source archives, and database tools private.

## Takeaway

This challenge rewards breadth: small flaws in many apps combine into a
chain. Consistently check what the client controls, what the server trusts,
and where two components disagree about validation.
