# Y2FuIHlvdSByZWNvbj8/ (File Dropper)

**Category:** Web - file upload blacklist bypass, path traversal, RCE
**Difficulty:** Moderate
**Challenge:** Y2FuIHlvdSByZWNvbj8/ (Hacker101 CTF)

## Surface

The root page was a "File Dropper" upload form with two inputs: a text field
for a filename and a file upload field. Uploaded files were not listed or
linked, so the storage location had to be inferred.

## Signals

- Validation applied to a separate client-controlled filename field.
- Direct PHP files were not accepted, suggesting a blacklist.
- The application stored files somewhere and returned a success message but
  did not expose a file browser.

## Findings

### 1. Extension blacklist bypass

The blacklist checked the submitted `filename` field for a blocked PHP
extension. Alternate extensions that the web server still mapped to PHP were
accepted, so the content could execute as code.

### 2. Path traversal wrote the file into the web root

The same filename field was concatenated into the destination path. Using
parent-directory traversal moved the uploaded file from the upload directory
into the public web root. Requesting the uploaded file then executed code as
the web server user.

### 3. Post-exploitation reconnaissance

With command execution, enumerating parent directories revealed an internal
flags file and application source. Reading that file completed the challenge.

## Root cause

- A blacklist was applied to a client-controlled filename field rather than
  to server-side content handling.
- The filename was used in a filesystem path without `basename` or path
  canonicalization.
- Uploaded files were stored under the web root and could execute.
- Alternate executable extensions were not blocked or handled safely.

## Fix

- Use a strict allowlist of non-executable extensions.
- Generate random server-side filenames and discard the client filename.
- Canonicalize the destination and verify it remains inside the intended
  directory.
- Store uploads outside the web root and disable script execution there.
- Serve uploaded files with safe content types and download headers.

## Takeaway

When an upload form has a separate filename field, test it independently from
the actual file part. That field often drives both validation and the save
path; try alternate executable extensions and traversal sequences.
