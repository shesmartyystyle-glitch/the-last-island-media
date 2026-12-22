# Live map data (read by the island website)
- `state.json` — real follower count (`population`), jobs, milestones, current vote. Updated by the comment routine.
- `citizens.json` — verified citizens: `id` TLI-<home>, `h` = sha256("tli:" + lowercase username) hex, `name` ONLY with the citizen's consent (else null), `job`, `home`, `since`.
- A citizen joins by commenting `JOIN <JOB> [HOME] [NAME OK]` on Instagram; the comment comes from their own account, so no password or code is needed.
- Leaving: commenting `LEAVE` (or a DM) removes the entry.
