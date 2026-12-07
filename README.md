# coder-plugins

A Claude Code plugin marketplace hosting opinionated, language- and platform-specific authoring plugins.

## Install

```text
/plugin marketplace add sureserverman/coder-plugins
/plugin install <plugin>@coder-plugins        # e.g. git-github@coder-plugins
```

> **Authoring plugins for AI coding agents** (Claude Code, Cursor, Codex,
> OpenCode, Cowork, Hermes, OpenClaw) lives in the sibling
> [`agent-tooling`](https://github.com/sureserverman/agent-tooling) marketplace —
> `plugin-dev` and its six platform siblings moved there. Add it with
> `/plugin marketplace add sureserverman/agent-tooling`.

## Plugins

| Plugin | What you get |
|--------|--------------|
| [`planning`](https://github.com/sureserverman/staged-planning) | Moved to [staged-planning](https://github.com/sureserverman/staged-planning); this marketplace's `planning` entry is a redirect that installs it from there. Idea → validated design → staged plan → gated execution. Portfolio and compass moved to `vault-portfolio@obsidian-wiki`. |
| [`business`](./business) | Business-planning pipeline, sibling to `planning`: assess viability, revenue-model, deep cited market-research, compose a full business plan, launch, track, portfolio roll-up — over one project or a group of repos treated as one business project. |
| [`git-github`](./git-github) | Everyday git/GitHub ops: multi-model second opinions, gate audits, comment/workflow/README audits, repo-health sweeps, release tags. |
| [`rust-dev`](./rust-dev) | Deterministic Rust lane: Cargo manifest checks, house-rule candidate scan, stack report, audit runner, behind `rust-dev-validate` and `rust-dev-stack-report`. The house rules and gotchas live in the vault stack page `Portfolio/stacks/rust.md`, which vault-context adds to Rust sessions. |
| [`android-dev`](./android-dev) | Per-stage on-device verify gate, bundled multi-emulator + MCP + mock-server stack under `infrastructure/`, `/android-screenshots`. Owner rules for this stack (Gradle, signing, icons, store metadata) live in vault stack pages and reach a session through vault-context's session-start hook. |
| [`browser-extensions`](./browser-extensions) | An AMO compliance preflight for WebExtensions (Chrome, Firefox, Firefox for Android), with the `skills/amo-compliance-check/scripts/amo-check.py` linter. Owner rules for this stack live in the vault stack page `browser-extension` and reach a session through vault-context's session-start hook. |
| [`i18n`](./i18n) | Framework detection, hardcoded-string and catalog audits, placeholder/CLDR-plural-safe translation, new-locale scaffolding. |
| [`release-promo`](./release-promo) | Drafts release-announcement posts (Reddit, Show HN, Lobsters, TWIM, Fediverse) for the channels a project actually belongs on. Never autoposts. |
| [`infra-build`](./infra-build) | Registers a project with the `~/dev/infra` publishing pipelines: Debian `.deb`, macOS `.pkg`, multi-arch Docker images. Owner rules for the `deb/` and `mac/` layouts live in vault stack pages and reach a session through vault-context's session-start hook. |
| [`loadout`](./loadout) | Per-project + per-task plugin scoping: a sticky tech baseline layered with on-demand task overlays. |

Each plugin's directory has its own README documenting **every component it ships** — how it
fires, what arguments it takes, what it writes and where, and what it needs to exist first.
That is a contract, not a convention: [`docs/plugin-readme-contract.md`](./docs/plugin-readme-contract.md)
specifies it and `scripts/check-doc-coverage.py` enforces the mechanical half in CI, so a
plugin cannot gain a component while its README quietly stops describing what ships.

**New here, or want the plugins to compose?** [`docs/USAGE.md`](./docs/USAGE.md) walks the
flows that span plugins — idea → shipped feature; building an Android feature, a browser
extension, or a multilingual project; fanning work out to stack-matched experts; deciding
what to work on; the decisions register; shipping; the business pipeline; and how to avoid
enabling everything at once.

## Usage

Every plugin ships some mix of three component types, and each is used differently:

**Skills fire automatically.** Once a plugin is installed, its skills load when
the context matches — saying "plan this feature" activates `planning-projects`, touching a translation
catalog activates the `i18n` skills. You can also invoke a skill explicitly by
its namespaced name:

```text
/planning:brainstorming
/i18n:i18n-audit
/vault-portfolio:compass next
```

**Commands are explicit.** Slash commands run a defined workflow when you type
them:

```text
/promote-release           # survey the repo, draft posts per channel
/android-screenshots       # Play Store captures across emulator form factors
```

**Subagents are delegated.** Claude dispatches them on its own when a task
matches (e.g. `market-researcher` for competitor research), or you can ask
directly: "have the `market-researcher` agent research the market for this".

A typical end-to-end flow with the `planning` plugin:

```text
/plugin marketplace add sureserverman/staged-planning
/plugin install planning@staged-planning
"I want to add offline sync"    # brainstorming fires, validates a design
"plan it"                       # planning-projects writes a staged plan with gates
"execute the plan"              # executing-plans drives it to completion
```

Install only what a project needs — or install `loadout` and let its task
profiles enable and disable plugins per project.

## Contributing a new plugin

The fastest path is `plugin-dev`'s scaffolding (it lives in `agent-tooling`):

```text
/plugin marketplace add sureserverman/agent-tooling
/plugin install plugin-dev@agent-tooling
/create-plugin <new-plugin-name>
```

Manually:

1. Add a top-level directory shaped like this:

   ```text
   <plugin-name>/
   ├── .claude-plugin/
   │   └── plugin.json           # name, description, version
   ├── skills/
   ├── agents/
   └── commands/
   ```

2. Components (`skills/`, `commands/`, `agents/`, `hooks/`, `.mcp.json`) live at the **plugin root**, never inside `.claude-plugin/`.
3. Register the plugin in `.claude-plugin/marketplace.json` under `plugins` — match the existing entries' shape (`name`, `source`, `description`, `version`, `category`, `tags`, `strict`).
4. **Write `README.md` to [`docs/plugin-readme-contract.md`](./docs/plugin-readme-contract.md)** — every component documented with how it fires, its arguments, what it writes, and its prerequisites. `python3 scripts/check-doc-coverage.py` must exit 0; CI runs it on every push to `main` and every PR (that workflow is deliberately not path-filtered, so a new component type can never slip past it). Arriving documented is cheap, retrofitting is not.
5. Validate with the `plugin-validator` agent from `plugin-dev`.
6. For non-trivial additions, write a staged plan first (the `planning-projects` skill).

### Description budget

Every enabled plugin's skill/agent/command `description` frontmatter is injected
into model context at session start, whether or not the component is used, so
descriptions are a shared always-on cost. Keep each **≤ 300 characters**: lead
with the use case, then the 3–4 strongest trigger phrases. Don't add a
`commands/` wrapper whose description just duplicates a skill's — a skill is
already invocable as `/<plugin>:<skill>`, so the wrapper only doubles the cost.

`scripts/check-frontmatter-budget.py` enforces this (and rejects invalid-YAML
frontmatter — an unquoted description containing `: ` needs single-quoting).
Run it before opening a PR:

```bash
python3 scripts/check-frontmatter-budget.py --max 300   # exits non-zero on any violation
python3 scripts/check-frontmatter-budget.py --summary    # per-plugin injected vs dispatch-only chars
```

Two further levers keep the footprint down:

- **Dispatch-only components** (`disable-model-invocation: true`) ship and stay
  user-invocable but their descriptions aren't injected — for skills only ever reached
  through an orchestrator (release-promo's channel skills).
- **`capability-index.json`** (generated by `scripts/build-capability-index.py`, kept fresh
  in CI) maps every component to its on-disk path, so plan execution can
  resolve a skill or agent **from disk without its
  plugin being enabled** — Read-and-follow a skill, or inject an agent's body with its
  `model` pin. This lets a plugin stay agent-centric (a few big components) instead of many
  always-on skill descriptions.

CI runs it via `.github/workflows/validate-frontmatter-budget.yml`, on every push to `main` and every PR. That workflow is deliberately not path-filtered: its last step validates `capability-index.json`, which is derived from the whole tree, and a filter on component paths missed the inputs that decide `requires_enablement` — see the header comment for what that cost.
Rare, justified exceptions go in `scripts/frontmatter-budget-allow.txt` with a
reason.

## Running the tests

```bash
bash scripts/run-tests.sh          # every suite, then every validator
bash scripts/run-tests.sh --list   # print the suites it discovered, run nothing
```

That is the canonical invocation — use it rather than hand-writing a glob. Suites are
discovered by filename (`test-*.py`, `test-*.sh`) across the whole tree, and validators by
the `scripts/check-*.py` convention, so neither list has to be maintained by hand.
`scripts/tests/test-run-tests-discovery.py` fails if discovery and the tree ever disagree.
There is no pytest: suites are plain scripts run directly, and each exits non-zero on
failure.

A suite in a language the runner cannot execute is **flagged, not run** — it hard-fails the
runner by name rather than being silently skipped. Making it actually execute means adding
an interpreter to `run_one()`. The guarantee is "never silently skipped", not "runs
anything".

CI does not use the runner — it runs suites through per-workflow jobs in
`.github/workflows/`, most of them path-filtered so a change touching one area doesn't
re-run everything. A job whose check reads a TREE-DERIVED artifact is unfiltered instead,
because its inputs cannot be enumerated as paths without the filter becoming a lockstep
copy of the script's globs; those jobs say so in their headers. The runner is the local and
plan-authoring path.

## License

MIT unless a plugin's own LICENSE states otherwise; most plugins carry their own LICENSE file.
