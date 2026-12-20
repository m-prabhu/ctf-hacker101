# BugDB (GraphQL v1 and v2)

**Category:** Web / API - GraphQL authorization
**Difficulty:** Easy
**Challenge:** BugDB v1 and BugDB v2 (Hacker101 CTF)

## Surface

Both versions exposed a GraphQL endpoint with users and bug reports. The
GraphiQL interface hinted at a subset of the available data. Bug reports had
an `id`, `reporter`, `text`, and `private` field.

## Version 1 - nested relationship leaks private objects

Introspection revealed Relay-style connections: users connect to bugs, and
bugs connect back to reporters. The obvious bug listing did not show private
text, but walking the nested path from a user to their bugs returned the
private record's `text`. The field-level restriction was applied only in the
top-level query path, not in the nested resolver.

**Fix:** Authorization must be enforced per object and per field at the
resolver layer, regardless of how the object is reached.

## Version 2 - unprotected mutation changes visibility

The second version flattened the bug listing and added a `modifyBug`
mutation that accepted an object ID and a privacy boolean. Calling the
mutation without authentication or ownership checks changed another user's
private bug to public; re-querying the listing returned the record and its
text.

**Fix:** Mutations must authenticate the caller, authorize the action against
the specific object, validate input, and be covered by the same access
control policy as queries.

## Root cause

- Authorization logic was attached to specific query paths instead of the
  data-access layer.
- GraphQL's flexibility made it easy to reach the same data through an
  unexpected relationship.
- A new mutation was added without an ownership check.

## Fix

- Centralize authorization in resolvers or the data-access layer so every
  path and mutation applies the same rules.
- Write tests for nested traversal and for direct mutation calls.
- Consider disabling introspection in production where appropriate, but do
  not rely on it as the primary control.

## Takeaway

Hiding a field from the user interface does not protect it. For GraphQL,
enumerate the schema, walk every relationship, and test mutations directly.
