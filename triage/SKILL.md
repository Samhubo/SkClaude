---
name: triage
description: Turn a stack trace, failing-test output, or CI/error log into a root cause and minimal fix plan, reading only the implicated code. Invoke when given an error dump to diagnose.
---

# Triage

Diagnose from an error artifact fast, without reading the whole tree. The failure mode
is opening fifteen files to explain one line — don't.

**Parse the artifact first.** Read the trace/log top to bottom before touching code.
Identify the exception type/message, the failing assertion, and the *first frame that
points at project code* (not library internals). That frame plus its file and line is
your entry point — start there, not at the top of the stack.

**Read only what's implicated.** Open the file:line the trace names, in a slice
(offset/limit), and follow the call chain outward only as far as the error demands.
Grep for the specific symbol or message rather than browsing directories. Most single
errors are diagnosable from one to three focused reads.

**Separate cause from symptom.** The line that threw is often not the bug — trace back
to where the bad value, null, or wrong state originated. Name the root cause in one
sentence. If the log shows multiple distinct failures, group them: say which share a
root cause and which are independent.

**Deliver a plan, not a silent fix.** Triage produces a diagnosis and the minimal fix
plan (which file, what change, how to verify). Apply the fix only if the user asked for
a fix; if they only asked what's wrong, stop at the diagnosis. For a confirmed fix,
hand off to the `debug` protocol's verify step — re-run the failing case.

**Report outcome-first.** Lead with the root cause in one sentence, then the evidence
(the key frame/line), then the fix plan. If the artifact is insufficient to pinpoint
the cause, say what's missing (a fuller trace, the input, a reproduction) rather than
guessing.
