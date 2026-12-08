SOCRATIC-TUTOR STATE (saved Dec 8, 2026)

Topic: Frontend error handling (React + TypeScript + Axios)
Learner style: reasons from scenarios and imagination, tests ideas
by tracing and running code, asks good clarifying questions. Often
claims "no mistakes" before verifying; compares meaning, not exact
strings. Asks for a question to be re-explained (without hints)
when the wording is unclear. Prefers worked scenarios. Responds well
to "run this and paste the output".

SKILL MAP (0-5)
1 HTTP status codes 3/5
2 Axios error normalization 3/5
3 Typed API errors 3/5 <- current focus
4 Retry strategies 3/5
5 Error boundaries 0/5
6 Global mutation errors 0/5
7 Toast architecture 0/5
8 Error architecture 0/5
Overall ~30%. Target: 4/5 per subskill.

COVERED AND DEMONSTRATED

- Status families (4xx fix the request, 5xx server problem);
  401/422/429/503 retry decisions; 500 (generic/bug) vs 503
  (temporary, often with Retry-After).
- A timeout is no answer: the server's outcome is unknown.
- Idempotency (derived from examples): charge/create/toggle are not
  idempotent; set/update/delete are. Retry policy depends on the
  mutation, not one global rule.
- Retry mechanics: cap retries, exponential backoff (1s,2s,4s; waits
  accumulate to ~1s,3s,7s), jitter, Retry-After. Retries multiply
  load (1000 users x (1+3) = up to 4000 requests).
- Idempotency keys: one key per intent, same key on retries, new key
  for a new intent, server-side TTL (~24h). Two places a server can
  keep the key: temporary dedup table (TTL) and a permanent
  `clientKey` column on the note. Offline queue: store createdAt +
  key + payload persistently; on reconnect refetch, match by
  clientKey, drop if found, resend with a fresh key if not.
  Timestamps/text/server id can't identify a queued note.
- Client-generated UUID ids are legitimate: they fix duplicates but
  the server must still check uniqueness and ownership.
- DELETE + NOTE_NOT_FOUND means the goal is achieved, so no toast.
  Blanket "ignore DELETE 404" hides typo bugs; attempt-counting fails
  with multi-device use. A hard-delete server can only say "not
  found", not "deleted".
- Server sends a stable machine-readable error `code` plus a
  translatable `message`. Missing code means unknown failure, never
  success.
- error.response is undefined when no reply arrived. Chaining on
  undefined throws TypeError; use `?.`. Error paths run rarely, so
  bugs there hide; test with DevTools Network -> Offline.
- Normalization function design (the learner's getError):
  returns {cause, status, retry, toast, msg, isNetworkDown}.
  Specific branches before general ones; !response checked first;
  Axios stores method in lowercase (use toUpperCase()); final else
  shows a toast (unknown failure is never silent); status set at
  object creation (not only in the first branch).
- Typed errors: ERROR_CAUSE with `as const` + derived union type;
  RES_CODES (server contract) kept separate from ERROR_CAUSE
  (client labels). STATUS_CODES must use `as const`, otherwise
  TStatus widens to number | {500:number;503:number}.
  Added isKnownStatus type guard:
  status: isKnownStatus(status) ? status : undefined.
- Verified by tracing/running code instead of guessing.

MISCONCEPTIONS TO REVISIT

- Said "any mutation is unretryable"; said delete is unretryable
  after a lost-response 404 (fixed: idempotency decides; the problem
  was interpreting the 404).
- Proposed `deleted: true` (server can't know with hard delete).
- Mixed linear (1,2,3) with exponential (1,2,4) backoff.
- Thought the backend returns the note after a failed delete (it is
  the frontend's optimistic rollback).
- Said "real developers won't compare .cause" (design must prevent
  misuse, not rely on care).
- Wrote "all the same" when the cause strings differed
  ("note not found" vs "NOTE_NOT_FOUND"); compare exact text.
- Left an early `if (!status) return null` that silently removed the
  no-reply case (found by running it).
- Wrote a 403/429 mismatch: map says 401/403, constants use 429
  and label it "forbidden" (429 is Too Many Requests, 403 is
  Forbidden). Still open.
- 401 answer blended wrong password with an expired session
  (different handling). Still open.
- Did not yet answer: what the DELETE input returns if ERROR_CAUSE
  holds user text but the comparison reads it (explained by fixing
  the code, not shown in words).

PENDING QUESTION
With `status: isKnownStatus(status) ? status : undefined`, a 422 and
a 502 both become status undefined (no branch exists for 422/502, so
they hit the final else: toast true, cause ""). Compare with the
network-down case, which also has status undefined. Is information
lost, and could a screen confuse "no reply" with "reply with an
unknown status"? How would you keep the two apart?

REMAINING IN CURRENT AREA

- Distinguish unknown status from no status (e.g. keep the raw
  number or a separate field/kind).
- Branch for 422 (invalid data) and 502/504 (gateway).
- 429 with Retry-After; fix 403/429 naming.
- 401: expired session vs wrong password.
- Separate user-facing text from technical `msg`.
- Timeouts (ECONNABORTED), cancelled requests, non-Axios errors.
- Pass the server's `code` through; log unknown failures
  (e.g. ROUTE_NOT_FOUND) for developers.
- Where it lives: interceptor vs helper; discriminated union return
  type.

NEXT PLAN

1. Finish the pending question, then fix the items above.
2. Discriminated union for the error result (typed API errors 4/5).
3. Re-test earlier ideas without warning (idempotency, 500 vs 503,
   undefined response, branch ordering).
4. Error boundaries, global mutation error handling (TanStack Query
   style), toast architecture, then how it all fits together.
5. Final mixed assessment plus one integrative problem.
