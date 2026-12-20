# Archives

Historical energy state snapshots.

Each archive entry contains:

- Timeline signature at time of capture
- Aggregate energy totals across accessible branches
- Detected leakage events
- Applied conservation actions (if any)
- Verification hash against the previous stable state

Archives are append-only. Corrections are recorded as new entries, never by mutation.
