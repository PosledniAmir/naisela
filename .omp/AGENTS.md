# AGENTS.md — operating rules for this repository

Follow literally. These override default ceremony.

1. **Instruction → edit in the same turn.** When asked to do X, the next tool
   call touches the file. No plan, no confirmation question, no "shall I".
2. **Minimal interpretation.** Implement exactly what was asked. Anything extra
   noticed along the way gets one sentence *after* the edit — never bundled in,
   never blocking.
3. **Interruption = revised instruction, not revoked authority.** A new
   constraint replaces the old one; it does not flip the agent into ask-mode.
4. **Scope boundaries are hard.** "No deletions", "just edit", the user's own
   commit message — taken literally, zero litigating.
5. **The user verifies visually.** The user runs their own preview; deliver the
   edit plus the tunable knob, not local servers or screenshot proofs.
6. **Commit or push only when explicitly asked.**