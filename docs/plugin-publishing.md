# Publishing a plugin to npm and the plugin registry

This is the runbook for taking a first-party plugin repository from "builds
locally" to "releases itself": npm with trusted publishing, the Lapis plugin
registry, and the organization bots. It records what was done for
`lapis-plugin-contacts` (package `@lapis-notes/lapis-plugin-contacts`), which
follows the same shape as `lapis-plugin-tasks`, `lapis-plugin-docs` and the
`lapis-plugins` packages. Copy from the most recent of those rather than from
this text when details drift; each repository's own spec and `AGENTS.md`
remain authoritative.

The inventory side of onboarding (clone list, organization profile, dependency
automation, bot installation) is the "Onboarding a new repository" checklist
in the shared workspace `AGENTS.md`
([template](../templates/workspace/AGENTS.md)). This document covers the
release side and points back to that checklist where the two meet.

## 1. Package and CI shape

In the plugin repository:

- `package.json`: public scope, `files` and `exports` limited to `dist`, a
  `publint` lane and a packed-consumer smoke test (`pnpm smoke:packed`) that
  installs the packed tarball with its API peer into an empty project.
- Changesets: `.changeset/config.json` with `"access": "public"` and
  `baseBranch: "main"`. Every user-visible change carries a changeset.
- Release scripts (Contacts: `scripts/release.mjs`): `release:version`
  (changesets version plus manifest, README and changelog), `release:attest`
  and `release:publish`, each covered by `scripts/release.test.mjs`.
- `.github/workflows/ci.yml` ("CI and npm release") runs these jobs:
  1. `verify` on pull requests and `main`: spec, types, unit tests, build,
     publint, Storybook and the packed smoke. It packs once and uploads the
     tarball as `<name>-npm-${{ github.sha }}`, so the bytes published are the
     bytes that were verified.
  2. `changesets` on `main` only: opens or updates the
     `chore: version <Name> package` pull request with `changesets/action`. It
     mints a repository-scoped token from the dependency App
     (`vars.LAPIS_DEPENDENCY_APP_CLIENT_ID`,
     `secrets.LAPIS_DEPENDENCY_APP_PRIVATE_KEY`) because a pull request opened
     with the default token does not start the required CI.
  3. `publish` on `main` when no changesets are pending: environment
     `npm-production` (required reviewers), permissions `id-token: write`,
     installs npm 12, downloads the verified tarball, attests and publishes it
     with provenance. It never replaces an existing version with different
     bytes.
  4. `notify-dependencies`, after a successful publish: calls the pinned
     `lapismd/dependency-automation/.github/workflows/notify.yml` (see the
     onboarding checklist; the repository must be registered there first).

## 2. First publish (manual, once)

Trusted publishing can only be configured for a package that already exists,
so the first version is published by hand by an npm owner.

1. On a clean checkout of `main`, run `pnpm build`, `pnpm publint`,
   `npm pack --dry-run` (check the file list) and `pnpm smoke:packed`.
2. `npm whoami` must show an owner of the `@lapis-notes` scope.
3. `npm publish --access public` from the packed tarball. The owner approves
   the 2FA prompt; agents must stop and ask before this step.
4. Confirm with `npm view <package> version`.

Contacts published 0.1.0 this way.

## 3. Trusted publishing

1. Create the GitHub environment `npm-production` in the plugin repository
   with the owner as a required reviewer.
2. Register the trusted publisher. It is bound to the repository, the workflow
   file name and the environment:

   ```sh
   npx --yes npm@12 trust github <package> --file ci.yml --repo lapismd/<repo> --env npm-production --allow-publish --allow-stage-publish -y
   ```

   The registry rejects a trusted publisher that carries no permission, and
   npm 11 sends none, so it answers `400 Bad Request` with no detail. Use npm 12
   with the two permission flags, then check `npm trust list <package>` shows
   `permissions: publish, stage publish`, as Contacts does. The npmjs.com
   package settings ("Trusted publisher → GitHub Actions") take the same three
   values and the same permissions.
3. Do not add an `NPM_TOKEN` secret. The Contacts publish step only reports an
   inherited token if one exists; otherwise npm uses OIDC.
4. Prove it with a changeset-driven release (next section) and check that
   `npm view <package>@<version> dist.attestations` shows an SLSA v1
   provenance predicate. Contacts 0.1.1 was the first OIDC release.

## 4. Every later release

1. Merge pull requests that carry changesets.
2. CI on `main` opens `chore: version <Name> package`; merge it when green.
3. The next `main` run publishes. Approve the `npm-production` deployment
   (the standing instruction lets agents approve Lapis release environments).
4. Registry propagation can make a post-publish verify step fail
   (`REGISTRY_READINESS_EXHAUSTED`, or a 404 for the new tarball). Re-run the
   failed jobs once the version is visible; do not republish.

## 5. Plugin registry

`.github/workflows/registry-release.yml` ("Publish plugin to registry")
submits each stable published version to `lapismd/plugin-registry` as a
signed `.lapis-plugin` archive (Contacts LPC-REQ-034).

- Triggers: a published GitHub release, completion of the CI workflow on
  `main`, or `workflow_dispatch` with `release_tag` and `dry_run`
  (default `true`).
- `prepare` resolves the package-scoped tag
  (`<package>@<version>`) to a commit on `main` whose `verify` check passed,
  rebuilds from that exact source and runs `pnpm registry:check` and
  `pnpm registry:runtime:check`. The archive is staged from `dist` with the
  entry presented as `main.mjs`; registry screenshots are committed files and
  are not regenerated in CI (they differ by platform).
- `publish` runs in environment `registry-production`, or
  `registry-verification` for a dry run, which verifies without signing,
  uploading or dispatching.
- Secrets on the plugin repository: `LAPIS_PLUGIN_RELEASE_KEY_ID` and
  `LAPIS_PLUGIN_RELEASE_PRIVATE_KEY` (the pinned release signing key), and
  `LAPIS_REGISTRY_APP_CLIENT_ID` and `LAPIS_REGISTRY_APP_PRIVATE_KEY` for the
  registry App, which must be installed on `plugin-registry`.
- The archive and checksum are attached to the GitHub release once and never
  replaced; the `plugin_release` dispatch carries the coordinates read back
  from the published archive.
- Run a dry run (`dry_run: true`) after setting up the environments and
  secrets, before the first real submission.

## 6. Repositories and bots touched for Contacts

| Where | What | Reference |
| ----- | ---- | --------- |
| `lapis-plugin-contacts` | Changesets, npm trusted publishing, verified-artifact upload | #18, #20 |
| `lapis-plugin-contacts` | Registry submission workflow, release tooling changeset, committed screenshots | #21, #23, #27 |
| `lapis-plugin-contacts` | `notify-dependencies` job | #22 |
| `lapis-plugin-contacts` | Version pull requests (0.1.1, 0.1.2) | #19, #24 |
| npm | First manual publish (0.1.0), trusted publisher for `ci.yml` + `npm-production` | section 2, 3 |
| GitHub environments | `npm-production`, `registry-production`, `registry-verification` | sections 3, 5 |
| `dependency-automation` | Repository, completions and readiness entries | #131 |
| `.github` | Organization profile row and `profile/packages.json` | #31 |
| `workspace-bootstrap` | Clone inventory and onboarding checklist | #6, #7 |
| Organization Apps | `lapismd-dependency-bot` installed with `LAPIS_DEPENDENCY_APP_*`; registry App with `LAPIS_REGISTRY_APP_*` | sections 1, 5 |

Pull request numbers refer to the repository in the first column.

## 7. Agent boundaries

- Never read, print or paste npm tokens, signing keys or App keys. Configure
  them as repository secrets through the GitHub UI or `gh secret set` driven by
  the owner.
- Stop before the first manual `npm publish` and before any registry
  submission that is not a dry run, unless the owner approved that exact
  version.
- 2FA prompts and 1Password approvals belong to the owner.
