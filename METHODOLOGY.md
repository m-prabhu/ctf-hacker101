# Methodology Notes

These are the habits I practiced across the Hacker101 CTF Web and Android
challenges.

## 1. Recon loop

- Enumerate pages, APIs, forms, scripts, assets, and headers before guessing.
- Read the application's own documentation: `robots.txt`, API specs, comments,
  bundled JavaScript, source maps, and mobile app resources.
- Probe with small, targeted requests; keep responses for comparison.
- Track every input that reaches a sensitive sink: database query, shell,
  filesystem path, template engine, HTTP client, or WebView loader.

## 2. Web checklist

### Authentication and sessions

- Compare login error messages for user-enumeration or boolean oracles.
- Test every HTTP method on every route; a login redirect on `GET` does not
  mean `POST`, `PUT`, or `PATCH` is protected.
- Inspect cookie formats. Base64, JSON, hashes of IDs, and client-controlled
  flags are not server-side session protection.
- Check how tokens behave across API versions and header names.

### Authorization and state

- Change object IDs on read, edit, delete, export, and analytics actions.
- Check hidden fields such as owner IDs, role flags, price fields, and status
  fields; the server must derive ownership from the authenticated session.
- Look for client-side-only admin checks and call the underlying endpoint.

### Injection and filesystem

- Use quotes, arithmetic, and boolean comparisons to characterize query
  behavior; escalate from error signals to data extraction.
- Treat every file path and filename as hostile: uploads, archive entries,
  template names, and "download" routes.
- Follow data from one subsystem into another: SQL results into shell
  commands, uploaded content into templates, stored text into admin pages.

### Server-side requests and routing

- Any URL-taking feature is an SSRF candidate; verify whether loopback and
  internal service names are reachable.
- Compare headers across endpoints to spot multiple backends or proxies with
  different normalization rules.

### API and GraphQL

- Read the spec, then test what the spec does not say: hidden parameters,
  undocumented fields, alternate verbs, and version drift.
- For GraphQL, walk nested relationships and test every mutation directly.

## 3. Android checklist

- Acquire and verify the APK; unpack it and inspect `AndroidManifest.xml`.
- Search DEX strings first for endpoints, headers, keys, and embedded secrets.
- Decompile with `jadx` to understand how constants are used.
- Review exported activities, deep links, intent filters, `WebView` settings,
  JavaScript bridges, and custom URL/hash construction.
- Treat any key, signature scheme, or obfuscated secret inside the client as
  recoverable and public.
- Reimplement small algorithms (encodings, state machines, bytecode) to
  understand what the client expects; use the server's own responses to verify.

## 4. Reporting mindset

For each finding, write down:

1. **Surface** - where the issue lives.
2. **Signal** - why it looked suspicious.
3. **Impact** - what an attacker could do and why it matters.
4. **Root cause** - the design or coding mistake.
5. **Fix** - the concrete control that removes the class of bug.

Good notes should let another engineer reproduce the reasoning without needing
a copy-pasted attack script or leaked secret.
