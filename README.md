# my-foundation

A personal [project-foundation](https://github.com/bhoudebert/project-foundation) preset for my own projects.
It sets reusable project preferences and adds a self-contained skill catalogue with a small skill policy.

Use [Foundation v0.15.0](https://github.com/bhoudebert/project-foundation/releases/tag/v0.15.0) or later for `install_foundation` and `license` in presets.
Foundation 0.14.0 and older reject these fields. On 0.14.0, use `mine@1.1.0` until you upgrade.

## What it contains

`foundation.json` is the whole preset:

- New projects use `main`, track the Foundation skill, allow agent PRs, enable Release Please
  and omit attribution trailers. Nix and spec-driven development are opt-in.
  Override these defaults for individual projects. New projects default to MIT.
  Review the license and holder before publishing. Visibility, CodeQL and stack stay project-specific.
  The original v1.0.0 tag has no preset defaults.
- `catalog.mode` is `replace`: the preset defines its own catalogue and does not inherit Foundation's built-in one.
  Projects keep working even if Foundation changes or removes its bundled catalogue.
- Every catalogue entry names a GitHub source, the upstream skill and a full 40-character commit `ref`,
  so installations are reproducible.

| Policy | Skills | Behaviour |
| --- | --- | --- |
| Required | `systematic-debugging`, `verification-before-completion`, `ponytail` | Installed by `skills sync`; `skills check` fails while one is missing |
| Recommended | `test-driven-development`, `gdpr-compliant`, `ui-ux-pro-max` | Suggested only, never installed automatically |
| Available | `frontend-design`, `react-best-practices`, `webapp-testing`, `pdf` | Listed in the catalogue, installed only on request |

No profiles are defined.

## Use it

The commands below assume the `project-foundation` CLI. Without it, run
`node <path-to-skill>/scripts/foundation.mjs` instead.

Register the preset once, then start a project from a tagged release:

```sh
project-foundation preset add mine github:bhoudebert/my-foundation
project-foundation init --preset mine
```

A tagged local checkout also resolves a released version. See below to test unpublished edits.
The project records a full snapshot in `.project-foundation.json`, so it does not need access to this repository later.

Install the three required skills and the local Foundation copy in the project (preview first, then apply):

```sh
project-foundation skills sync --agent claude-code
project-foundation skills sync --agent claude-code --apply
```

The `install_foundation` default adds Foundation to this explicit sync. The first install
resolves the stable channel. Further syncs preserve the installed revision. Set the project
answer to false to opt out. The independent `skill_in_repo` setting controls Git tracking.

Skills are copied to `.agents/skills/<id>`, which Codex, Gemini CLI and GitHub Copilot read.
`--agent claude-code` also adds relative links under `.claude/skills/`. Commit `skills-lock.json` and the skill folders.

Add an optional skill explicitly:

```sh
project-foundation skills add test-driven-development --agent claude-code --apply
```

Check the project at any time with `project-foundation skills check` and `project-foundation skills catalog`.

## Customize it

Edit `foundation.json`, then validate and preview:

```sh
project-foundation preset validate --target .
project-foundation preset preview --target .
```

- **Add a skill**: add an entry under `catalog.skills` with `source` (`owner/repo`), `skill` and `ref`
  (a reviewed full commit SHA). Read the skill's files at that commit before adding it: skills run with agent permissions.
- **Bump a skill**: change its `ref` after reviewing the upstream diff. Projects must accept the new revision
  explicitly with `--accept-source` on their next sync.
- **Change the policy**: move IDs between `skills.required` and `skills.recommended`.
  Use `skills.excluded` to hide a suggestion and `skills.forbidden` to block an ID.
- **Change conventions**: set answers in `defaults` (for example `"header_max": 80`), add agent rules in `instructions`,
  or override a generated file in `templates`.
- **Profiles**: add a `profiles` object when different kinds of projects need different text or skills.

From the preset root, copy your draft into an untagged directory to test unpublished edits:

```sh
scratch=$(mktemp -d)
mkdir "$scratch/preset" "$scratch/app"
cp foundation.json "$scratch/preset/"
project-foundation init --preset "$scratch/preset" --target "$scratch/app"
project-foundation skills sync --target "$scratch/app"
```

## Version it

Use Conventional Commits for the commits that land on main. For squash merges, keep the PR title.
Release Please chooses the highest applicable SemVer bump since the last release.

| Example | Effect from 1.0.0 |
| --- | --- |
| `fix(skills): correct a pinned revision` | Patch → 1.0.1 |
| `feat(preset): add optional defaults` | Minor → 1.1.0 |
| `feat(preset)!: remove a supported skill` | Major → 2.0.0 |
| `docs: explain setup` | No release on its own |

Mark incompatible changes with `!` or a `BREAKING CHANGE:` footer. Review the impact on existing projects.

1. The Preset workflow validates the preset and checks that its version matches the Release Please
   manifest and VERSION. The validation job has read-only access.
2. On main, Release Please opens or updates a release PR with the version files and changelog.
   Review the proposed version and merge that PR to publish.
3. The next run creates the matching `vX.Y.Z` tag and GitHub release. Check the release before
   sharing the pin. Avoid running `preset release --apply` alongside this workflow.

Allow GitHub Actions to create pull requests in Settings → Actions → General. The workflow uses
the built-in token. Check for pending run approvals. To retry, run Preset manually on main.

Use `--preset mine` for the latest stable tag or `--preset mine@1.0.0` for the original version.
Existing projects keep their snapshot. Run `project-foundation status --check-remote` and
preview `project-foundation upgrade --preset-only` before applying changes.
