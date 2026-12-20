# Ticketastic: Live Instance

**Category:** Web - stored HTML injection, CSRF, SQL injection
**Difficulty:** Moderate
**Challenge:** Ticketastic: Live Instance (Hacker101 CTF)

## Surface

The application accepted support tickets with a title and body. An
administrative area listed pending tickets and let an administrator review
them. A live instance added an admin bot that visited submitted tickets.

## Signals

- Ticket content was rendered to an administrator, making every field a
  potential HTML/script injection point.
- Account creation used a GET route that changed server state and had no
  anti-CSRF token.
- Ticket viewing used a numeric `id` parameter in a database lookup.

## Findings

### 1. Stored content drove a privileged bot into creating an account

The admin bot rendered submitted ticket HTML. A ticket containing an element
that loaded an internal account-creation URL caused the bot's privileged
browser context to request that URL. Because account creation accepted GET
without CSRF protection, a new account was created for the tester. Logging in
with that account showed an administrative interface.

### 2. SQL injection in the ticket view

After authentication, the ticket view accepted an `id` value that was
interpolated into a SQL query. Comparing ordering and column counts revealed
three output columns. A UNION-style query extracted data from the users
table, including the administrator's password value.

## Root cause

- Untrusted ticket content was rendered to a privileged automated browser
  without output encoding.
- A state-changing account-creation action used GET and lacked CSRF
  protection.
- The ticket identifier reached SQL through raw string formatting.

## Fix

- HTML-encode all ticket fields before rendering; sanitize or disallow active
  content.
- Do not let a privileged bot session carry authority into untrusted pages;
  isolate the bot and use explicit allowlisted actions.
- Require POST plus anti-CSRF tokens for account creation and other state
  changes.
- Enforce admin-only authorization server-side.
- Use parameterized SQL queries and validate numeric identifiers.

## Takeaway

Contact forms and support queues are attack surfaces when humans or bots with
privileges view them. Look for internal-only URLs and GET-based actions that
become CSRF sinks, then test authenticated parameters such as ticket IDs for
injection.
