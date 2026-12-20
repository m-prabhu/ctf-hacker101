# Postbook

**Category:** Web - authentication, IDOR, mass assignment, session forgery
**Difficulty:** Easy (7 findings)
**Challenge:** Postbook (Hacker101 CTF)

## Surface

A small PHP social network with sign-up, sign-in, a post timeline, post
create/view/edit/delete actions, and a profile page. Authentication was
tracked with a client-side cookie.

## Findings

### 1. Weak credentials

A demo account used a trivially guessable username and password. It logged in
successfully and displayed the first finding. Default and weak credentials
remain a reliable initial test.

### 2. IDOR on private post viewing

The timeline only showed public posts, but the view endpoint accepted any
numeric post ID. Requesting an unlisted ID displayed another user's private
post.

### 3. Hidden ownership field tampering (mass assignment)

The create-post form contained a hidden `user_id` field. Changing it to
another user's ID caused the server to store the post under that identity.
Ownership must come from the session, never from the request body.

### 4. Non-sequential object enumeration

A protected post had an ID far outside the visible range. Guessing only from
the displayed timeline would miss it; systematic ID probing or hint-guided
arithmetic located it.

### 5. Edit IDOR

The edit endpoint rendered another user's post for editing, and the save
request succeeded. Authorization must be checked on both the form render and
the state-changing submission.

### 6. Cookie forgery

The authentication cookie was the MD5 hash of the numeric user ID. Replacing
it with the hash of the admin's ID logged the session in as admin. A weak
hash of an identifier is not a session token.

### 7. Delete IDOR through hashed IDs

Delete links used MD5 hashes of post IDs. As a normal user, supplying the
hash of another post's ID deleted that post. Hashing an identifier does not
create an authorization boundary.

## Root cause

- Object ownership and role checks were missing or applied inconsistently.
- The server trusted client-supplied user and post identifiers.
- Authentication state was stored in a predictable, unsalted hash of a user
  ID rather than a server-side session token.
- State-changing actions used GET requests without anti-CSRF protection.

## Fix

- Apply ownership and role checks on every read, edit, delete, and render
  path.
- Derive the acting user ID from a server-side session.
- Use random, high-entropy session identifiers with HttpOnly, Secure, and
  SameSite attributes.
- Use POST plus anti-CSRF tokens for destructive actions.
- Test negative cases: another user's object ID, another user's hidden
  fields, and another user's session state.

## Takeaway

Every user-controlled identifier is an authorization test case. Hashing,
hiding, or Base64-encoding an ID does not make it a security control.
