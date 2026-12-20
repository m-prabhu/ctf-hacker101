# RTFM

**Category:** Web - API security, SSRF, path normalization, authorization
**Difficulty:** Moderate (8 findings)
**Challenge:** RTFM (Hacker101 CTF)

## Surface

The root page pointed to an API entry point. Unknown routes returned JSON.
The API had multiple versions, a published Swagger/OpenAPI document, user
registration and login, profile updates, posts, analytics routes, and an
admin listing endpoint.

## Signals

- Response headers differed between endpoints. One backend identified itself
  differently from the rest, hinting at a second service or proxy layer.
- The API documentation described one version while older and newer routes
  were still reachable.
- Different endpoints expected different authentication headers or token
  semantics.

## Findings

### 1. Public API documentation exposed secrets

The Swagger document was publicly readable and contained more than route
definitions: it also included internal data. The documentation should never
have been public or should never have contained secrets.

### 2. Verb and parameter discovery

Some operations did not respond to the obvious verb. Trying alternate HTTP
methods on a user resource revealed additional updatable fields. Error
messages differed between "no fields supplied" and validation failures,
making it possible to discover field names one at a time. A status endpoint
also returned extra diagnostic data when a hidden verbose-style parameter was
present.

### 3. Cross-version session confusion

A token issued by the older API version was accepted by a newer admin route
when supplied under the header name the newer API expected. The two API
versions shared token material but applied different authorization checks.
This allowed a normal account to reach an admin listing.

### 4. Authorization gap carried across versions

The newer API added an ownership check on a post endpoint, while the older
version remained vulnerable to an IDOR. A user could request another user's
post by ID through the old route. Security fixes must be applied consistently
to every supported version.

### 5. Path normalization mismatch

The frontend proxy and one backend normalized path separators differently.
A backslash-based path caused the backend to resolve a hidden analytics
segment even though the proxy saw a normal route. Comparing behavior and
headers across endpoints made the second backend visible.

### 6. SSRF to an internal-only endpoint

The profile update accepted an avatar URL and fetched it server-side. Direct
requests to a secrets-style endpoint were blocked based on the caller's IP
address, but the avatar fetcher ran from the server itself. Supplying a
loopback URL made the server request the restricted endpoint. The "not an
image" error echoed the beginning of the fetched response, acting as a
response oracle.

## Root cause

- Multiple API versions implemented authentication and authorization
  separately, with inconsistent token handling.
- Debug/config/status fields leaked sensitive details or secrets.
- Proxy and backend disagreed on path canonicalization.
- Server-side URL fetching allowed loopback and internal destinations, while
  sensitive routes trusted source IP instead of strong authentication.

## Fix

- Centralize authentication and authorization middleware and apply it to
  every API version and every route.
- Use parameterized, ownership-aware queries; test old versions after fixing
  new ones.
- Normalize and reject ambiguous path separators at the edge.
- Block private, loopback, and link-local destinations in outbound fetchers;
  use an explicit allowlist where possible.
- Require authentication and authorization for secrets endpoints rather than
  relying on IP allowlists.
- Keep API documentation and verbose diagnostics private.

## Takeaway

API version drift is a rich source of authorization bugs. Compare headers,
verbs, parameter names, and route behavior between versions, and treat
server-side fetchers as a bridge into internal-only services.
