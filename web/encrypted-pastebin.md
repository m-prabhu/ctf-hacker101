# Encrypted Pastebin

**Category:** Web - cryptography misuse, padding oracle, SQL injection
**Difficulty:** Hard
**Challenge:** Encrypted Pastebin (Hacker101 CTF)

## Surface

A pastebin accepted a title and body, then redirected to a link whose `post`
parameter contained an encrypted blob. The application advertised that the
encryption key was never stored in its database: all state lived in the
client-supplied ciphertext.

The blob used a custom Base64 alphabet. After decoding it, the data was an
IV followed by AES-CBC ciphertext blocks. The plaintext was a JSON document
describing the paste.

## Signals

- Invalid ciphertext produced verbose Python tracebacks.
- Different failure points produced distinct tracebacks: Base64/IV errors,
  padding errors, JSON/UTF-8 errors, and database errors.
- A padded JSON body has a predictable structure: a fixed prologue, a fixed
  hex-token region, and fixed JSON keys around an object ID.

## Findings

### 1. Verbose error handling created a padding oracle

Two families of responses were distinguishable:

- Bad padding produced a padding exception.
- Valid padding produced a normal application page or a different traceback.

That difference turned the decryption endpoint into a padding oracle. The
application was revealing *why* decryption failed.

### 2. Known plaintext reduced oracle work

The first plaintext block was a fixed JSON prefix, and a large middle section
was known to contain only lowercase hexadecimal characters. Instead of trying
all 256 byte values at every position, candidates could be limited to the
hexadecimal character set at the appropriate positions. This made decryption
of the embedded token practical while keeping request volume modest.

### 3. Fixed known blocks enabled a cheap single-block forgery

The first plaintext block and its IV were both known, which exposed the
intermediate value for that ciphertext block. By choosing a new IV, an
attacker could make a one-block ciphertext decrypt to a chosen JSON object.
The target object referenced an admin paste, and the response leaked the
paste title before the application failed on a missing field.

### 4. Oracle-assisted encryption led to SQL injection

Using the same oracle in the encrypt direction, an arbitrary multi-block JSON
document could be constructed block by block. Its ID field was interpolated
into a SQL query without parameterization. A UNION-based payload against a
tracking table exposed stored request headers, including an internal bot's
referrer containing the bot's own encrypted post link. Fetching that link
rendered the protected paste body.

## Root cause

- AES-CBC was used without authentication, and decryption failures were not
  normalized.
- Sensitive state and authorization decisions were stored in client-supplied
  ciphertext that the server treated as trusted.
- Decrypted attacker-controlled data reached a raw SQL string.
- The application ran with verbose debug tracebacks enabled.

## Fix

- Use authenticated encryption (AES-GCM or encrypt-then-MAC) and reject
  tampered ciphertext uniformly.
- Return one generic failure response; never expose exception classes or
  stack traces to users.
- Keep authoritative state and authorization on the server; do not trust
  client-supplied encrypted objects.
- Use parameterized SQL queries and least-privilege database accounts.
- Avoid logging sensitive headers such as referrers that contain tokens.

## Takeaway

Small differences in error output matter. Once an encryption failure becomes
observable, known plaintext structure can sharply reduce attack cost, and
oracle feedback can be used in both the decrypt and encrypt directions.
