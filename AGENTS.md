# Workspace bootstrap agent guide

This repository owns clone inventory, portable workspace guidance installation,
and conservative Jujutsu workspace cleanup. It does not own application source,
dependency installation, builds, publication, or deployment.

- Use Jujutsu and preserve unrelated work. Commit every verified slice.
- For pull requests, use the repository's established branch family, such as
  `automation/*`, `fix/*`, `chore/*`, or another owner-defined prefix. Do not
  introduce a generic agent-specific prefix such as `codex/*`; branch names
  must communicate repository ownership and change scope.
- Keep scripts POSIX `sh`; support macOS and Linux without Bash-only features.
- Bootstrap may clone and initialize colocated JJ repositories, but must never
  fetch, pull, reset, rewrite remotes, install dependencies, or overwrite
  differing root configuration.
- `update-guidance.sh` is the explicit exception for refreshing shared
  `AGENTS.md`: preview by default, require `--apply`, and back up existing content.
- Cleanup defaults to preview. Only direct sibling workspaces with exact native
  ancestry may be quarantined. Never infer squash-merge equivalence.
- Shared guidance tells agents to delete a workspace after its work is merged
  and the checkout is clean and contained in the fetched trunk.
- Quarantine preserves complete directories and workspace registrations.
  Permanent deletion requires an exact batch ID and explicit `--apply`.
- Run `./scripts/verify.sh` before committing. Keep workflow actions pinned.
- Do not add secrets, credential-bearing URLs, publishing, or deployment.
- Onboarding a new sibling repository touches several organization inventories;
  keep the checklist in `templates/workspace/AGENTS.md` current when one changes.
- `docs/plugin-publishing.md` is the runbook for publishing a plugin to npm and
  the plugin registry; the shared template links to it. Keep the two in step.
