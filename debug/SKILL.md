---
name: debug
description: Find and fix a bug through disciplined hypothesis-testing instead of trial-and-error. Invoke when something is broken, failing, crashing, or behaving unexpectedly and the cause is unknown.
---

# Debug

Fix the actual cause, cheaply. The failure mode of debugging is expensive flailing —
this protocol prevents it.

**Reproduce first.** Get a reliable, minimal way to trigger the bug before changing
anything. If you can't reproduce it, that's the first problem to solve — don't fix by
guessing. Capture the exact error text and the conditions that produce it.

**One hypothesis at a time.** State the single most likely cause in one sentence, then
design the smallest probe that confirms or kills it — a log line, a breakpoint, a
one-off test, a narrowed input. Read only the code slice implicated by the current
hypothesis; don't read the whole subsystem preemptively.

**Respect the evidence.** A symptom that pattern-matches a known bug may have a
different cause here — verify before acting. Change one thing per probe so you know
what moved the needle. **If the same hypothesis fails twice, stop repeating it** — the
model is wrong; form a different one. Escalating the same fix (retry, restart, bump a
version) without new evidence is the trap.

**Fix minimally.** Once the cause is confirmed, make the smallest change that
addresses it — not a surrounding refactor. Remove any debug scaffolding (temp logs,
probes) you added.

**Verify the fix, not the edit.** Re-run the original reproduction and confirm the bug
is gone; run the nearby tests to confirm you didn't break something adjacent. "Done"
means observed working, not "change applied."

**Report.** Lead with the root cause in one sentence, then the fix and how you
verified it. If you found the cause but the fix is risky or out of scope, say so
instead of applying it silently.
