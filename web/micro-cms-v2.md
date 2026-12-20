# Micro-CMS v2

**Category:** Web - SQL injection, login oracle, missing method-level authorization
**Difficulty:** Moderate
**Challenge:** Micro-CMS v2 (Hacker101 CTF)

## Surface

A small CMS listed public pages and allowed administrators to create and edit
pages. The login form accepted a username and password. The changelog stated
that admin authentication had been added to protect page management.

## Signals

- A private page existed but was not listed publicly.
- The login form returned distinct messages for "unknown user" and "invalid
  password", and malformed SQL produced a different error.
- `GET` requests to edit routes redirected to login, showing an
  authentication check existed somewhere in the edit flow.

## Findings

### 1. SQL injection in login and boolean credential oracle

The username field was interpolated into a SQL query. A UNION-based payload
could make the password comparison succeed and establish an authenticated
session, exposing the private page.

The same query also had a blind boolean oracle: true conditions returned the
"invalid password" path while false conditions returned "unknown user".
Extracting the admin password character by character with a small Python
oracle completed the login finding.

### 2. Edit action authorized GET but not POST

Requesting the edit page with GET redirected unauthenticated users to the
login page. Sending a direct POST to the same edit route without a session
succeeded and returned sensitive data. The authorization check was applied to
one HTTP method or view path but not the state-changing handler.

## Root cause

- Raw SQL string formatting in the login lookup.
- Distinct error responses leaked whether a username existed and enabled a
  boolean oracle.
- Authorization was inconsistent across HTTP methods: the GET render path was
  protected, while the POST handler was not.

## Fix

- Use parameterized SQL queries for authentication.
- Return one generic error message and rate-limit login attempts.
- Apply authentication and authorization checks centrally to every method and
  every route that touches a protected resource.
- Add regression tests for direct POST requests, not just browser navigation.

## Takeaway

Test every verb independently. A redirect on GET is not proof that POST, PUT,
or PATCH is protected. Error-message differences often turn SQL injection
into a reliable blind extraction oracle.
