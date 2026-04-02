# Dev Notes — Bug Fixes

**Date:** 2 April 2026

---

## Backend Issues

### Issue 1 — SQL Query: Fetching Deleted Tasks & Incorrect Logical Operator Precedence

The SQL query was incorrectly fetching deleted tasks. Additionally, due to logical operator precedence, the query was producing incorrect output.

**Fix:** Rearranged parentheses to group `OR` conditions together, ensuring correct evaluation order:

```sql
-- Before (incorrect precedence)
a OR b AND c OR d

-- After (correct grouping)
(a OR b) AND (c OR d)
```

---

### Issue 2 — Invalid Status in Query Params Returns 500 Instead of 400

When an invalid status was passed via query params, the server was returning a `500 Internal Server Error`. This is incorrect behaviour — invalid client input should return a `400 Bad Request`.

**Fix:** Added proper input validation to detect invalid status values and return `400` status code accordingly.

---

## Frontend Issues

### Issue 1 — `useTask.jsx` (Line 23) & `TaskTable.jsx` (Line 2): Loading State Never Reset

In `useTask.jsx` at line 23, the loading state was never set back to `false` after the `useEffect` ran. This caused the loading state to remain `true` throughout the lifecycle.

In `TaskTable.jsx` at line 2, there is a condition that shows only the loading indicator when loading is `true` — meaning actual task data was never rendered.

**Fix:** Added `setLoading(false)` after the `useEffect` completes to correctly reset the loading state.

---

### Issue 2 — `useTask.js` (Line 21): Stale Error Not Cleared on Subsequent Requests

If an error was caught on the first request (line 21 in `useTask.js`), subsequent requests would still display the same stale error because the error state was never reset.

**Fix:** Added `setError(null)` at line 12 (before the request is made) to clear any previous error before each new fetch attempt.

---

### Issue 3 — `TaskTable.jsx` (Line 34): `toLowerCase()` Crashes When Status is `null`

If the `status` value was `null` or `undefined`, calling `.toLowerCase()` directly on it would throw a runtime error and crash the component.

**Fix:** Applied **Nullish Coalescing** (`??`) with optional chaining to safely handle `null`/`undefined` values:

```js
// Before (unsafe)
status.toLowerCase()

// After (safe)
task?.toLowerCase() ?? "Unknown"
```

If the left-hand side is `null` or `undefined`, it now falls back to `"Unknown"` instead of crashing.

---

*5 issues resolved — 2 backend, 3 frontend.*