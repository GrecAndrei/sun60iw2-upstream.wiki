# Continuing on another machine

The port is not one repository: the workspace contains the reviewable source,
linked Linux integration worktrees, vendor reference checkouts, and a large
untracked `artifacts/` evidence directory. A clone of a single URL does not
reproduce it.

Use the canonical handoff guide in the source repository:

- [Continuation guide](https://github.com/GrecAndrei/sun60iw2-upstream/blob/wip/a733-powervr-offline/docs/guides/continuation.md)

It covers:

- Cloning every tracked repository and the active `wip/a733-powervr-offline`
  source branch.
- Reconstructing the current 7.2.9 integration tree and the proven 7.1.3
  fallback from the tracked WIP patch exports.
- Why the kernel worktrees cannot be pushed from their shallow clones.
- Copying the untracked `artifacts/` evidence and which parts are essential.
- Host toolchain, UART console, pinned SSH host key, SD-card identity checks,
  and the first-run validation commands.
- Known handoff limitations, including payload-specific hardware evidence.

Start with the repository's `AGENTS.md`, then `docs/status.md` (generated),
`docs/guides/workspace.md`, and `docs/development.md`.
