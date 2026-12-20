# Cody's First Blog

**Category:** Web - PHP include, access control, stored code execution
**Difficulty:** Moderate
**Challenge:** Cody's First Blog (Hacker101 CTF)

## Surface

A small PHP blog rendered a post and accepted comments. A `page` query
parameter selected which PHP include to render. The HTML source contained a
commented link to an admin login page.

## Signals

- The commented admin link pointed at a login include, suggesting other admin
  includes might exist nearby.
- The `page` parameter changed which template was loaded, and malformed values
  produced include-related errors.
- Comment bodies were stored and later rendered in the blog page.

## Findings

### 1. PHP tags in a comment triggered a disclosure and stored code

Submitting a comment containing a PHP opening tag caused the application to
detect the tag and return sensitive data. More importantly, it showed that
comment bodies were stored without neutralizing PHP syntax and could later be
included and executed.

### 2. Admin include lacked authentication

The commented admin login page was not the only admin include. A second admin
include was reachable directly without authentication and rendered pending
comments, approval links, and administrative output. The link was hidden in a
comment, but the endpoint itself had no session check.

### 3. Weak URL validation plus PHP include led to source disclosure

The include selection logic rejected values containing a colon unless they
began with `http:`. Supplying a local HTTP URL pointing back at the site
caused PHP to include the site's own output. An approved comment containing
PHP file-read code was therefore re-executed during the include and disclosed
the application source.

## Root cause

- Authentication was missing on an administrative include.
- The include target was controlled by a query parameter and validated with a
  fragile string check instead of an allowlist.
- User-controlled comments could contain executable PHP, creating a stored
  code-execution path when included.
- The application allowed URL includes.

## Fix

- Replace dynamic includes with a static allowlist of template names.
- Require authentication and authorization on every admin include and action.
- Never execute user-supplied content as code; escape all comment output.
- Disable remote URL includes (`allow_url_include = Off`) and restrict file
  inclusion to a fixed directory.
- Remove commented debug/admin links from production HTML.

## Takeaway

Hidden links are not access control. When an include sink and stored content
meet, an LFI-style bug can become source disclosure or code execution. Test
both the direct admin path and the include parameter.
