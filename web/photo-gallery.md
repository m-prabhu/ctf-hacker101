# Photo Gallery

**Category:** Web - SQL injection, arbitrary file read, command injection
**Difficulty:** Moderate
**Challenge:** Photo Gallery (Hacker101 CTF)

## Surface

A gallery listed photo albums and served images through a query parameter.
The page also reported storage usage, implying server-side file or directory
operations.

## Signals

- Supplying a decimal value in the image ID returned a valid image.
- Supplying a boolean expression changed between a normal image response and
  a not-found response.
- A single quote produced a database error, confirming injection.

## Findings

### 1. SQL injection and arbitrary file read

The image lookup interpolated the `id` parameter directly into a SQL query.
Using a UNION-style query allowed selection of arbitrary filenames. The
application then read the selected file and returned it as the image body.
This disclosed the application source and deployment configuration.

### 2. Source review revealed a second-order command injection

The source showed that photo filenames from the database were interpolated
into a shell command used to calculate directory usage. The database also
allowed stacked statements. Updating another photo's filename to include
shell metacharacters caused the index page to execute arbitrary commands
when it calculated storage usage.

### 3. From command execution to environment disclosure

The command's output was redirected to a file that could be read through the
arbitrary-file-read primitive. Reading the output exposed process
environment variables, including challenge data.

## Root cause

- Raw string formatting in the SQL lookup enabled injection and stacked
  statements.
- Filenames loaded from the database were trusted as shell command input.
- A file-read sink turned SQL injection into source disclosure and then into
  output retrieval for the command injection.

## Fix

- Use parameterized queries for every SQL statement.
- Disable multi-statement execution and run the database account with least
  privilege.
- Never interpolate user or database strings into shell commands; use argument
  arrays and avoid `shell=True`-style APIs.
- Validate filenames against a strict allowlist and serve files from a
  dedicated storage layer.
- Keep secrets out of process environment variables where possible and
  restrict file-read paths to a known directory.

## Takeaway

Injection bugs chain. A SQL injection that only looks like data access became
arbitrary file read, source disclosure, and then command injection through a
second-order sink.
