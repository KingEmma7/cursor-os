<div align="center">

# Cursor OS

**Give Cursor your project's conventions, commands and review workflows.**

<img src="https://raw.githubusercontent.com/KingEmma7/cursor-os/main/demo/hero.svg" alt="Two side-by-side transcripts of the same feature request. Without Cursor OS, the model guesses at the project's router, data-access, and dependency conventions and claims completion without running checks. With Cursor OS, it reads the engineering contract first and reports verified command output." width="100%">

[Interactive demo](https://kingemma7.github.io/cursor-os/) · [Quick start](#quick-start) · [How it works](#how-cursor-os-works) · [CLI reference](#cli-reference)

[![CI](https://github.com/KingEmma7/cursor-os/actions/workflows/ci.yml/badge.svg)](https://github.com/KingEmma7/cursor-os/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/cursor-os)](https://www.npmjs.com/package/cursor-os)
[![node](https://img.shields.io/node/v/cursor-os)](https://github.com/KingEmma7/cursor-os/blob/main/package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/KingEmma7/cursor-os/blob/main/LICENSE)

</div>

> The comparison above is illustrative. Each failure it shows is a pattern that occurs when a model works without project context, but the transcript is written, not recorded, and the counts are not measured.

> **Unofficial project.** Cursor OS is a community-maintained installable layer for Cursor. It is not affiliated with, endorsed by, or maintained by Cursor or Anysphere.

## Quick start

Use Node.js 20 or newer. The quick start works with the
[npm package](https://www.npmjs.com/package/cursor-os). Run `npx cursor-os --help`
to see whether your version also supports [detection and managed updates](#detection-and-managed-updates).

### 1. Preview and install

Run these commands from the root of the project you want Cursor to understand.
Review the proposed files before installing.

```bash
npx cursor-os init --dry-run
npx cursor-os init
```

The installer skips existing project files and writes its version marker in
`.cursor/`. It adds no runtime dependencies. An initial check reports any
placeholders that still need project details.

### 2. Localize the project

In Cursor, open an Agent chat and paste the contents of
`prompts/localize-cursor-os.md`. With the Cursor CLI installed you can also run

```bash
agent -p "$(cat prompts/localize-cursor-os.md)"
```

Review the diff. Check that the commands, conventions and architecture match
your project. Keep a `TODO` where the repository provides no answer.

### 3. Verify

```bash
npx cursor-os doctor
```

`doctor` checks for expected files and remaining placeholders. It cannot verify
that a documented command works. Run the project's own checks as well.

Older versions report missing `frontend.mdc` or `debugging.mdc` files as
errors even when localization intentionally removed them. Versions with
managed updates recognize these rules as optional.

### 4. Use the workflow prompts

These are not loaded automatically. Paste one into chat when you want that workflow.

| Prompt | When |
| --- | --- |
| `prompts/plan-feature.md` | Before writing code for a non-trivial feature |
| `prompts/implement-change.md` | When executing an agreed plan |
| `prompts/debug-regression.md` | When something is broken and the cause is unknown |
| `prompts/verify-work.md` | After a change is claimed complete |
| `prompts/review-pr.md` | Before merging |
| `prompts/update-repo-memory.md` | After a significant structural change |

---

## The problem

When you open a project in Cursor and ask it to build a feature, the model has no idea:

- What the project is or who it's for.
- What your stack, routing, or data layer looks like.
- What your naming conventions, error-handling patterns, or test setup are.
- What architectural decisions were made last month and why.

So you re-explain your codebase in every session. The model guesses at your patterns. It invents approaches that don't fit. You spend time correcting output instead of shipping.

## How Cursor OS works

Cursor OS installs rules, project notes and on-demand prompts in your repository.

```
AGENTS.md              # Engineering contract — auto-loaded by Cursor
.cursor/
  rules/               # Persistent behavior rules (always-on or opt-in)
  skills/              # Reusable multi-step workflows
  agents/              # The verifier — a skeptical review agent
docs/
  repo-memory.md       # Durable project facts
  quality-rubric.md    # Completion gate
  decision-log.md      # Append-only architecture decisions
prompts/
  localize-cursor-os.md    # The localization prompt (run once after install)
  plan-feature.md          # Plan a feature before coding
  implement-change.md      # Build with discipline
  debug-regression.md      # Find root causes
  review-pr.md             # Review changes before merging
  verify-work.md           # Independent verification pass
  update-repo-memory.md    # Keep memory current after big changes
```

The installer copies these files. The localization prompt fills them in for your project.

## Why localization is the step that matters

Installing gives you the structure. The files still contain `TODO` placeholders, so Cursor
reads them but learns nothing specific about your project.

Localization is what changes that. Cursor inspects the repository, replaces the
placeholders with facts it can verify from your code and configuration, tunes or deletes
the rules that do not fit, and creates `docs/architecture.md` where the project warrants
it. [`examples/localization-example.md`](https://github.com/KingEmma7/cursor-os/blob/main/examples/localization-example.md) walks through a
concrete before and after.

An unlocalized install provides very little. It is not an optional step.

## Designed for existing projects

Run `npx cursor-os init --dry-run` in an existing project to see what would
change. The installer adds missing files, preserves existing template files
and refreshes its own version marker. [Managed updates](#detection-and-managed-updates)
can also refresh files when the installer can verify ownership.

## How to know it is working

After localization:

- `AGENTS.md` has real content in the "Project context" section — no `TODO` markers.
- `docs/repo-memory.md` has your actual stack, commands, and conventions filled in.
- When you paste `prompts/plan-feature.md` into Cursor and describe a feature, the plan references your actual architecture and patterns without you explaining them.
- When you paste `prompts/implement-change.md`, Cursor follows your conventions without being told.

Check the installation state of any project:

```bash
npx cursor-os doctor --target /path/to/your-project
```

Example output:

```
Cursor OS vX.Y.Z — doctor
Target: /path/to/your-project

  ok       .cursor/agents/verifier.md
  ok       .cursor/rules/core.mdc
  ok       .cursor/rules/frontend.mdc
  ok       .cursor/skills/implementation-loop/SKILL.md
  ok       AGENTS.md
        note: 4 TODO placeholder(s) remain — run prompts/localize-cursor-os.md
  ok       docs/quality-rubric.md
  ok       docs/repo-memory.md
        note: 10 TODO placeholder(s) remain — run prompts/localize-cursor-os.md
  ok       prompts/localize-cursor-os.md
  ok       .cursor/.cursor-os-version
```

Abbreviated; `doctor` lists every installed file. The `note:` lines flag unfilled TODO placeholders in `AGENTS.md` and `docs/repo-memory.md`, which localization resolves. Once it does, `doctor` reports "installed and localized".

When the installed version differs from the CLI, `doctor` reports the drift.
Review `init --dry-run` before adding missing files.

## What Cursor loads automatically vs. what you paste

**Automatic** — `AGENTS.md` and any rule with `alwaysApply: true` load on every session. Rules with a `description` are pulled in when Cursor judges them relevant; rules with `globs` attach when matching files are in context. Skills surface when their `description` matches the task.

**Manual** — files in `prompts/` are not auto-loaded. Copy the relevant prompt into Cursor chat when you want that workflow.

This separation is intentional: standards are always on; workflows are on-demand.

## Typical workflow

```
prompts/localize-cursor-os.md   (once after install)
       ↓
prompts/plan-feature.md → prompts/implement-change.md
       ↓
prompts/verify-work.md → prompts/review-pr.md
```

See the [prompts guide](https://github.com/KingEmma7/cursor-os/blob/main/template/prompts/README.md) (installs as `prompts/README.md`) for when to use each prompt.

## When not to use the full workflow

- **One-off, trivial changes** — for a tiny fix, just ask Cursor directly. The prompts add structure for non-trivial work.
- **Exploratory prototyping** — before you know what you're building, the planning prompts may feel like overhead. Use them once the direction is clearer.
- **Teams with a mature process** — if you already have strong conventions enforced elsewhere, you may only want a subset of what Cursor OS provides (e.g., just `AGENTS.md` and `docs/repo-memory.md`).

## Cursor OS vs. custom instruction packs

Custom instruction sets or system-prompt files (sometimes called "behavioral guideline packs") tell Cursor how to behave generically. Cursor OS does something different: it tells Cursor about *this* project specifically. The two are complementary. Cursor OS files live in the repo, travel with the code, and get updated as the project evolves.

## Detection and managed updates

If `npx cursor-os --help` lists `detect` and `--update`, use that CLI.
From your project's root, inspect the project and preview any changes.

```bash
npx cursor-os detect --format json
npx cursor-os init --update --dry-run
```

If your version lacks those options, you can try them from a separate
checkout. Run these commands from the project you want to inspect.

```bash
git clone https://github.com/KingEmma7/cursor-os.git ~/cursor-os
node ~/cursor-os/scripts/init.mjs detect --format json
node ~/cursor-os/scripts/init.mjs init --update --dry-run
```

Detection reads root manifests and configuration files. It reports its
evidence and warnings without writing to the project. See
[why detection stays read-only](https://github.com/KingEmma7/cursor-os/blob/main/docs/decision-log.md#L5-L24)
for the alternatives and tradeoffs.

### What an update can change

Review the plan before rerunning the same command without `--dry-run`. The
installer records a digest for each template file it writes in
`.cursor/.cursor-os-manifest.json`. Only files whose contents still match
that record can be refreshed. A pre-existing `AGENTS.md` stays unmanaged,
even if identical to the template. Files installed before the manifest was
introduced also stay unmanaged. Review those changes manually.

An update can remove an unchanged managed file if the new template no
longer includes it. The preview lists those files under `Would remove`.
Locally edited files stay in place.

The [upgrade tests](https://github.com/KingEmma7/cursor-os/blob/main/scripts/upgrade-smoke-test.mjs) exercise pre-existing
files, custom edits, intentionally pruned rules and damaged manifests.

Maintainers can use the [release checklist](https://github.com/KingEmma7/cursor-os/blob/main/RELEASE_CHECKLIST.md) to verify
the package before publishing.

## CLI reference

Run `npx cursor-os --help` for your installed version. This reference
includes detection and managed updates.

```
npx cursor-os <command> [target] [options]

Commands:
  init      Install Cursor OS into the target directory
  doctor    Check whether Cursor OS is installed in the target directory
  detect    Report project stack signals without modifying files

Options:
  -n, --dry-run     Preview changes without writing anything (init only)
  -u, --update      Refresh only managed files whose contents still match (init only)
  -t, --target DIR  Use DIR as the target directory
      --format TYPE Output text or json (detect only; default: text)
  -v, --version     Print version and exit
  -h, --help        Show this help
```

Running the CLI without a command prints help and writes nothing.

The target directory must already exist, or be creatable as a single new level under an existing parent; a mistyped multi-level `--target` is rejected rather than created. Use `--target ./init` for a directory named like a command or `--target ./-example` for one starting with a dash.

Requires Node.js 20 or newer.

`detect` reads only root manifests, lockfiles, dependency names, and well-known config
markers. JSON output uses a versioned schema and includes evidence for each signal plus
non-fatal warnings for malformed manifests or competing lockfiles.

## Programmatic API

The package exports `install` and `doctor`. Both accept a target directory.

```js
import { doctor, install } from "cursor-os";

const target = process.cwd();
const plan = install({ target, dryRun: true });
const health = doctor({ target });
```

Versions with the `detect` command also export the read-only
`detect({ target })` function from `cursor-os`.

## What gets installed

```
AGENTS.md
.cursor/
  rules/
    core.mdc           # Always-on behavior and contract reference
    frontend.mdc       # Opt-in: UI/component conventions
    debugging.mdc      # Opt-in: debugging discipline
  skills/
    implementation-loop/SKILL.md
    debugging-loop/SKILL.md
  agents/
    verifier.md        # Read-only skeptical reviewer
docs/
  repo-memory.md
  quality-rubric.md
  decision-log.md
prompts/
  README.md
  localize-cursor-os.md
  plan-feature.md
  implement-change.md
  debug-regression.md
  review-pr.md
  verify-work.md
  update-repo-memory.md
```

## The layers

| Layer | Lives in | What it does |
| --- | --- | --- |
| Contract | `AGENTS.md` | Project identity, stack, commands, engineering standards |
| Rules | `.cursor/rules/*.mdc` | Persistent Cursor behavior; `core.mdc` is always-on |
| Memory | `docs/` | Durable facts, quality gate, decision history |
| Skills | `.cursor/skills/*/SKILL.md` | Multi-step workflows Cursor can invoke |
| Agents | `.cursor/agents/*.md` | The verifier — runs on demand |
| Prompts | `prompts/*.md` | Commands you paste in for specific workflows |

## Roadmap

- `v0.1` — installable operating layer: contract, rules, skills, verifier, docs, prompts, installer, doctor command. ✅
- `v0.2` — npm publishing (`npx cursor-os init`), safer CLI defaults, post-install health check, version-drift detection. ✅
- `v0.3` — read-only project detection, deterministic JSON, managed updates and localization preset signals. See the [changelog](https://github.com/KingEmma7/cursor-os/blob/main/CHANGELOG.md).
- Next — opt-in interactive localization using the detected profile, with explicit review before edits.

## The demo

The comparison at the top of this README is an animated SVG, so it plays on GitHub with
nothing to install. An interactive version lives in [`demo/`](https://github.com/KingEmma7/cursor-os/tree/main/demo) and is published at
<https://kingemma7.github.io/cursor-os/>. It adds playback controls, a scrubber, speed
selection, and a chrome-free mode for screen recording.

To run it locally, open `demo/index.html` in a browser. It is a single file with no build
step; the only external request is a webfont, and the page degrades cleanly without it.

`demo/hero.svg` is plain SVG with CSS keyframes and no external references, which is what
allows GitHub to render it inline. Edit it directly to change the scenario.

## Contributing

See [CONTRIBUTING.md](https://github.com/KingEmma7/cursor-os/blob/main/CONTRIBUTING.md). The bar for adding a file is high: it should improve agent behavior in a concrete way without duplicating an existing layer.

For support and security reporting, see [SUPPORT.md](https://github.com/KingEmma7/cursor-os/blob/main/SUPPORT.md) and [SECURITY.md](https://github.com/KingEmma7/cursor-os/blob/main/SECURITY.md).

## License

[MIT](https://github.com/KingEmma7/cursor-os/blob/main/LICENSE)
