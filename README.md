# my-foundation

A personal [project-foundation](https://github.com/bhoudebert/project-foundation) preset for my own projects.
It sets reusable project preferences and adds a self-contained skill catalogue with a small skill policy.

Tested with project-foundation 0.13.0.

## What it contains

`foundation.json` is the whole preset:

- New projects use `main`, track the Foundation skill, allow agent PRs, enable Release Please
  and omit attribution trailers. Nix and spec-driven development are opt-in.
  Override these defaults for individual projects. Visibility, CodeQL, stack and licensing stay project-specific.
  These defaults apply to this checkout and the next release. Published v1.0.0 has an empty defaults object.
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
project-foundation init --preset mine@1.0.0
```

A tagged local checkout also resolves a released version. See below to test unpublished edits.
The project records a full snapshot in `.project-foundation.json`, so it does not need access to this repository later.

Install the required skills in the project (preview first, then apply):

```sh
project-foundation skills sync --agent claude-code
project-foundation skills sync --agent claude-code --apply
```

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

The preset follows semantic versioning:

- **patch**: wording fixes, skill `ref` bumps that keep the same behaviour;
- **minor**: new available or recommended skills, new optional defaults;
- **major**: a new required skill, a removed skill, or a changed default that projects must review.

Commit your changes, then preview and create the release from a clean working tree:

```sh
project-foundation preset release minor
project-foundation preset release minor --apply
git push origin main --follow-tags
```

`--apply` bumps `version` in `foundation.json`, commits it and creates an annotated local tag `vX.Y.Z`.
Never move a tag that has been pushed. Projects update with `project-foundation status --check-remote`
and `project-foundation upgrade --preset-only`, then review `skills sync`.
