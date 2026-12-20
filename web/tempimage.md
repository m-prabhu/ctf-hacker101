# TempImage

**Category:** Web - insecure file upload, magic-byte bypass, path traversal
**Difficulty:** Moderate
**Challenge:** TempImage (Hacker101 CTF)

## Surface

An image upload page posted a multipart form containing a file field and a
hidden `filename` field. A small client-side script copied the chosen file's
name into that hidden field. Successful uploads redirected to a file under
the upload directory.

## Signals

- The server trusted a separate client-supplied filename field.
- Upload errors printed filesystem paths and PHP warnings.
- The upload directory was inside the web root.

## Findings

### 1. Path traversal in the filename leaked error output

Supplying a parent-directory sequence in the filename field caused the move
operation to fail and printed detailed warnings, including sensitive data.
The verbose error path was itself a finding.

### 2. Image validation checked only the file header

The server used an image-size check to decide whether a file was a PNG. A
polyglot file beginning with a valid PNG header and followed by PHP code
passed that check because image magic bytes were all it inspected.

### 3. Traversal write into an executable directory produced a shell

The destination path concatenated the upload directory, a hash, and the
attacker-controlled filename. By supplying a traversal sequence, the
uploaded polyglot was written outside the upload directory into the
application web root, where PHP execution was enabled. Requesting the file
executed commands as the web server user and allowed source and environment
disclosure.

Files uploaded directly into the upload directory were served as static
content, so the traversal step was essential to reach an executable location.

## Root cause

- A user-controlled filename was used in a filesystem path without
  canonicalization or `basename`-style cleanup.
- File-type validation relied only on magic bytes.
- Uploaded files were stored under the web root and could execute.
- Detailed errors exposed internal paths and sensitive values.

## Fix

- Generate random server-side filenames and derive the extension from a
  strict allowlist.
- Canonicalize the final path and verify it stays inside the upload
  directory.
- Store uploads outside the web root, or serve them from a dedicated domain
  with script execution disabled.
- Validate file content and re-encode images when possible; never trust only
  a magic-byte check.
- Disable verbose error output in production.

## Takeaway

"Only PNGs accepted" often means "only the first bytes are checked." Combine
a content-validation bypass with a path-handling flaw and check whether any
reachable directory executes uploaded files.
