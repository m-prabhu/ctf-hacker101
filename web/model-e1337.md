# Model E1337 - Rolling Code Lock

**Category:** Web - XXE source disclosure and PRNG state recovery
**Difficulty:** Hard (bonus deep dive)
**Challenge:** Model E1337 - Rolling Code Lock (Hacker101 CTF)

## Surface

A web app simulated a rolling-code lock. An admin page referenced an XML
configuration endpoint. The application accepted XML through one route,
returned the stored configuration through another, and exposed an unlock
endpoint that compared a user-supplied numeric code against the next value
from a custom generator.

## Finding 1 - XXE exposed application source

The XML parser resolved external entities. By defining an entity whose system
identifier pointed at a local source file and placing it inside the
configuration element, the parsed file contents were stored and then returned
by the read-config endpoint. That disclosed the application source and the
generator implementation.

**Fix:** disable DTD and external entity resolution, use a hardened XML
parser, and never return raw parsed file contents.

## Finding 2 - failed unlock attempts leaked generator output

The unlock handler generated a 26-bit expected code, slept briefly, and
returned the expected code in its error message when the guess was wrong.
Each request advanced one global state by 26 steps.

The state was 64 bits and the update function was built from shifts, XORs,
a bitwise complement, and a per-nibble permutation XOR. Each of those
operations is linear or affine over GF(2), so the whole transition is an
affine map on 64 bits. Each leaked output bit is therefore one linear
equation in the unknown initial state.

Three wrong unlock attempts yielded 78 output bits. Using basis states, the
constant part of the affine map, and Gaussian elimination over GF(2), the
state was recovered and the next expected code was predicted. Submitting that
code unlocked the lock.

**Fix:**

- Never return the expected secret or code in an error response.
- Do not build a security-sensitive generator from simple bit operations.
- Use a cryptographically secure random number generator.
- Rate-limit unlock attempts and consider server-side challenge binding.

## Why it matters

The generator looked complicated, but "custom" did not mean unpredictable.
Recognizing the algebraic structure turned an enormous brute-force space into
a small linear system.

## Takeaway

When a failure response reveals secrets or expected values, treat it as an
oracle. Combine protocol leakage with the underlying math: affine state
machines fall to linear algebra, not brute force.
