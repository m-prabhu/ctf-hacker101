# XSS Playground by zseano

**Category:** Web - hidden API endpoint and client-side trust
**Difficulty:** Moderate
**Challenge:** XSS Playground by zseano (Hacker101 CTF)

## Surface

A faux social profile page loaded several scripts, including a custom
JavaScript file that implemented profile editing, email retrieval, comments,
and reporting. Some page functionality appeared disabled or returned an
access-denied message.

## Signals

- The custom JavaScript referenced API actions that were not obvious from the
  rendered UI.
- Requests to one API action included a hardcoded custom header value.
- The client-side script treated that header as if it represented protection.

## Findings

### 1. Hidden API actions were exposed in client JavaScript

Reading the custom script revealed an API endpoint and action names for
retrieving profile data, including an email lookup. Hidden endpoints found in
client code should always be tested directly.

### 2. Static header was used as an authorization secret

The script sent a hardcoded custom header on protected requests. The value
was readable directly from the public JavaScript bundle. Calling the API
action directly with the same header returned the protected email and
sensitive data, even though the UI claimed access was forbidden.

The response also showed a protocol-handling difference on the endpoint, so
testing with different HTTP behavior helped confirm the real response.

## Root cause

- The application treated a value embedded in client-side code as an
  authorization secret.
- Authorization was enforced in the UI rather than server-side sessions and
  permissions.

## Fix

- Enforce authentication and authorization on the server using sessions or
  short-lived tokens bound to the user.
- Never embed secrets or static "protection" headers in client JavaScript.
- Remove reliance on hidden endpoints or UI gates.
- Log and rate-limit access to sensitive API actions.

## Takeaway

JavaScript bundles are a map of hidden functionality. Read custom scripts and
API references, decode any hardcoded values, and call the underlying endpoint
directly rather than trusting what the UI claims is blocked.
