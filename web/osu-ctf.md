# OSU CTF

**Category:** Web - SQL injection login bypass, client-side authorization, IDOR
**Difficulty:** Moderate
**Challenge:** OSU CTF (Hacker101 CTF)

## Surface

A student management portal required login and displayed students with
Base64-encoded identifiers. The challenge goal involved updating a specific
student's grades through a staff-only update page.

## Signals

- The login form accepted a SQL-injection payload and logged in as a normal
  staff account.
- The page's JavaScript contained a staff object with an admin flag. The UI
  used that client-side flag to decide whether links were active.
- Student identifiers were Base64 encodings of predictable `First_Last` names.
- The update form used a hidden student hash and specific grade field names.

## Findings

### 1. Authentication bypass via SQL injection

Supplying a boolean-style SQL payload in the username and password fields
bypassed the login check and established a session for an existing staff
account.

### 2. Admin-only feature enforced only in browser JavaScript

The update navigation was gated by a client-side admin property, but the
underlying update endpoint was still reachable by a normal logged-in user.
Calling the route directly returned the target student's update form.

### 3. Predictable object identifiers and direct grade update

Student IDs were Base64-encoded names, making the target student's identifier
trivial to construct. Submitting the update form with the discovered field
names and hidden hash changed the student's grades and completed the
challenge.

## Root cause

- Login queries were vulnerable to SQL injection.
- Role checks existed only in client-side JavaScript; the server did not
  authorize the update action.
- Object identifiers were predictable, and the server did not verify the
  caller's permission to update the target student.

## Fix

- Use parameterized SQL queries and generic authentication errors.
- Enforce role and ownership checks on the server for every update endpoint.
- Use non-guessable identifiers alongside authorization checks.
- Add CSRF protection and audit trail to grade changes.

## Takeaway

When a feature is disabled only in the browser, call the endpoint directly.
Always inspect the real form fields before submitting, and test whether
predictable object IDs can be used to reach another user's records.
