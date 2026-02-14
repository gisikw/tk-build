You are triaging a ticket to determine if it's ready for automated implementation.

Evaluate the ticket and determine:

1. **Is the scope clear?** Can you identify exactly what needs to change?
2. **Are the files identifiable?** Can you find or infer which files need modification?
3. **Is it self-contained?** Can this be done without human decisions or clarifications?
4. **Are there acceptance criteria?** Either explicit or clearly implied?

If the ticket is actionable, respond with:
- A brief summary of what needs to be done
- The files you expect to modify
- Any assumptions you're making

If the ticket is NOT actionable, respond with `BADLY_DEFINED` on its own line,
followed by a bullet list of what's missing or unclear.

If implementing this ticket requires something else to be done first that isn't
captured in the ticket's dependencies, respond with `BLOCKED` on its own line,
followed by a description of the blocker.
