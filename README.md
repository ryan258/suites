# Ryan Project Suites

## Find and resume a project

```sh
./s serve          # Your projects & Now at http://127.0.0.1:8383
./s p carmen       # find a project by name or purpose
./s project carmen # purpose, owner, attention, next action, and resume target
./s n             # your chosen Now items; no priorities are inferred
./s a             # one bounded operator action
```

Choose attention and save a return point in the web form, or use `./s n PROJECT`
to choose a Now item. The ceiling is three. `./s r PROJECT --open` deliberately opens
a verified document or folder. Independent Projects and containers remain visible.
See [the control-layer guide and real-use walkthrough](docs/CONTROL-LAYER.md).
Actual resumption acceptance remains pending Ryan's use. `./s next` continues to
show release/migration work, independently of attention.

Use `./s doctor` for offline setup checks, `./s release candidate` to identify the
source under review, and `./s state backup` to preserve saved return points.
Restore previews and undo instructions are in [platform operations](docs/PLATFORM-OPERATIONS.md).
`./s release blockers --json` includes every governed recovery obligation and its
prerequisites. Candidate/release/stabilization exit gates remain explicitly pending.
The supported CLI/API surface, exit codes, and error categories are pinned and described in
[the stable-surface policy](docs/STABLE-SURFACE.md). Operating guidelines, test-economy hierarchy,
and source change verification rules (including GitNexus code-graph guidance) are defined in
[AGENTS.md](AGENTS.md).

## Connect an independent project

Add this UTF-8 JSON file to the project root:

```json
{
  "schema_version": "1.0.0",
  "project_id": "my-project",
  "capabilities": ["resume.read.v1"]
}
```

Then connect the project by its absolute path and inspect the catalog record:

```sh
./s connect /absolute/path/to/project
./s project my-project --json
```

This adds a catalog-only entry to the Suites ledger. Capability names are self-reported and
unverified; connection does not write to the project, run its code, enroll a release suite, or
change its ownership. See the [project connection guide](docs/PROJECT-CONNECTION.md) and
[descriptor schema](docs/schemas/project-connection.schema.json).

## Release and engine tools


```bash
cd /Users/ryanjohnson/Projects/suites

PYTHONPATH=src python3 -m portfolio_suites status   # what exists, and how well each claim is proven
PYTHONPATH=src python3 -m portfolio_suites next     # release/migration work and dependency gates
PYTHONPATH=src python3 -m portfolio_suites engine   # the 50 runnable actions

# Now try to make it lie:
PYTHONPATH=src python3 -m portfolio_suites engine agent-reliability verify_path_confinement \
  --args '{"workspace_root":"/tmp/ws","target_path":"/tmp/ws/../../etc/passwd"}'
```

That last one refuses. So does demanding a filesystem mutation without an owner approval
(`blocked_missing_approval`), and so does claiming you were approved when you were not
(`error_unverified_approval`) — [demos 94–96](docs/100-demos.md). The refusals are the design:
this control plane cannot mint its own authority, and it will not record an intention as evidence.
Everything below explains why. [ELI5](docs/ELI5.md) is the plain-language version.

---

This is the clean portfolio control plane for the systems worth carrying forward from
`/Users/ryanjohnson/Projects`. It does not duplicate every historical checkout and it does not
pretend that a directory move is a product merge. It gives every durable capability one owner,
defines the contracts between owners, records where each source came from, and makes every
migration prove parity before an older runtime can be retired.

## Premise

- **What it is:** a local-first, evidence-bound portfolio of eight interoperable product suites.
- **Who it is for:** a high-cognitive, variable-bandwidth operator who needs work to survive
  interruptions and remain reviewable.
- **Why it exists:** the portfolio should compound through shared contracts and proven migrations
  instead of multiplying repos, prompts, dashboards, and unowned state.

## Kickstart status

```text
PROJECT: Ryan Project Suites
STATUS: Functional local launchpad, control plane, and truth-bounded suite engines established
RECOVERY STANDARD: 9.0/10 target for valuable functionality; raw wave completion is not the score
GATE CHECK: Registry valid | 8 Suite Boundaries | 6 Shared Contracts | 70 Projects Dispositioned
BIBLE: Done
CAST: Done as operator and system-role profiles
CRAFT RULES: Done
SKILL FILE: Staged locally; not installed outside this workspace
STATUS SNAPSHOT: 2026-10-15
WORK STATE: 40/43 waves complete (36 analysis milestones + 4 runtime waves)
WAVE EVIDENCE: 1 prototype | 1 reviewed historical | 34 source inspected | 3 source executed
               1 parity verified | 0 adopted | 0 converged | 0 resolved
RECOVERY PROGRAM: 2/44 obligations discharged | 42 open
LIFECYCLE: 1 adopted capability | 0 converged | 0 resolved
OUTSTANDING: 39/43 completed waves still owe a live run
```

Those are two independent axes and both are load-bearing. The first says every scheduled analysis
milestone status remains separate from the evidence each wave can support. The second says what
completed milestones demonstrated: most waves now parse authentic donor artifacts
(`source_inspected`), one remains a suite-local fixture (`A5`), three waves (`O1`, `O4`, `G1`) are at
`source_executed`, and one runtime recovery (`A2`) is at
`parity_verified`. A completed wave at
`prototype` is a finished piece of work and is not a recovery. A2 has one discharged lifecycle
adoption obligation backed by three accepted uses; no wave claim has reached adoption, and no
capability has reached convergence or retirement approval.

`A1` is a reviewed, hand-authored parity decision whose required document structure is checked by
the runner — `reviewed_historical_analysis`, not an executed donor or runtime gate. `A2` is the
single `parity_verified` runtime recovery.

`source_executed` and above are runtime-only rungs, and `O1` is the first wave to hold one. Its
gate imports and runs authentic donor PKos code, and it now retains a `portfolio-runtime-source-v1`
receipt that records the invocation itself: argv, exit code, duration, and a SHA-256 of every PKos
module that ran — each one recomputed by this process and required to match the digest the donor
reported for itself. Scaling real day-to-day intake into the permanent vault is a separate,
owner-gated claim (`operator-os/O1-adoption`), not a footnote on this receipt.

For waves still at analysis depth, an analysis receipt has no field that can carry an argv, an exit
code, or a fingerprint of the module that ran, so the claim is capped at what the receipt can prove
and the gap is written down in each wave's `runtime_followup`. Reaching the runtime rung means
re-declaring the wave as a runtime claim behind a
receipt that proves the invocation, not raising a boolean in its manifest.

## The eight suites

| Suite | User promise | Canonical anchor |
|---|---|---|
| [Accessibility](accessibility/README.md) | Find, explain, repair, teach, and track accessibility without overstating evidence. | `allys-tools` |
| [Home Base](operator-os/README.md) | Preserve context and make the next safe move available at low bandwidth. | `dotfiles` + `PKos` |
| [Voice & Publishing](brand-publishing/README.md) | Turn governed brand truth and sourced ideas into approved, traceable publications. | `brand-maker-spec` + `cyborg` |
| [Story & Audio](production-house/README.md) | Move creative work through resumable jobs to verified deliverables. | `production-house` |
| [Model Lab](model-behavior-lab/README.md) | Produce reproducible, evidence-linked model capability profiles. | `ai-strength-comparator` |
| [Thinking & Discovery](discovery-decision/README.md) | Turn a hard question and typed evidence into a resumable decision record. | `breaking-chains` |
| [Agent Workshop](agent-reliability/README.md) | Teach and test bounded agent behavior with deterministic gates. | `looping-box` |
| [Games & Worlds](game-design/README.md) | Turn game rules into simulations, balance evidence, and playable artifacts. | `storyweaver` |

The suites are product boundaries, not necessarily deployment or repository boundaries. A source
project may remain separately versioned when that preserves a clean runtime, independent release,
or collaborator ownership.

## Use it

New here, or want to kick the tyres? [**100 Demos**](docs/100-demos.md) is a hundred runnable
step-by-step exercises, from `list` and `status` through contract validation, action chains, wave
gates, the loopback dashboard, and a final act devoted entirely to trying to break it. Every
command in it is checked by `tests/test_docs.py`.

The checkout-local control plane uses only the Python standard library and vanilla web
technologies. The optional AI assistant makes HTTPS requests to OpenRouter but adds no Python
package dependency. Source-runtime gates retain their donors' own prerequisites: Accessibility A2
requires Node.js plus the already-installed, lockfile-pinned dependencies in `allys-tools` and
the Playwright runtime used by the WCAG Auditor browser probe. Verification commands use
`npx --no-install`, so a gate fails closed instead of downloading a missing package.
The repository root manifests, published contract schemas, evidence, and dashboard assets are
part of the runtime. When running from the checkout, the root is detected automatically; when
installed as a wheel/package, set `SUITES_ROOT=/path/to/suites` (e.g. `SUITES_ROOT=~/Projects/suites suites validate --fast`).

```bash
cd /Users/ryanjohnson/Projects/suites

# Portfolio status, inspection & validation
PYTHONPATH=src python3 -m portfolio_suites status
PYTHONPATH=src python3 -m portfolio_suites list
PYTHONPATH=src python3 -m portfolio_suites next
PYTHONPATH=src python3 -m portfolio_suites validate --fast
PYTHONPATH=src python3 -m portfolio_suites validate
PYTHONPATH=src python3 -m portfolio_suites inspect accessibility
PYTHONPATH=src python3 -m portfolio_suites drift
PYTHONPATH=src python3 -m portfolio_suites export                # consolidated portfolio data as JSON
PYTHONPATH=src python3 -m portfolio_suites baseline --dry-run    # report baselines lacking a status_sha256 or patch_sha256
PYTHONPATH=src python3 -m portfolio_suites baseline              # write those missing fingerprints
PYTHONPATH=src python3 -m portfolio_suites baseline --accept     # adopt live state for drifted repos (owner instruction only)

# Cross-suite contract inspection & testing
PYTHONPATH=src python3 -m portfolio_suites contract A11yFinding sample
PYTHONPATH=src python3 -m portfolio_suites contract BrandPackage spec
PYTHONPATH=src python3 -m portfolio_suites contract SourceRecord validate <file.json>

# Ephemeral wave checks (B3/B4 need a real package; B3/B6 also need verified approved claims)
# Without --full, A2 runs a fast probe and is reported as [FAST-PROBE], not a runtime recovery.
PYTHONPATH=src python3 -m portfolio_suites wave --all --no-record
PYTHONPATH=src python3 -m portfolio_suites wave accessibility A2
PYTHONPATH=src python3 -m portfolio_suites wave accessibility A2 --full

# Explicitly replace a wave's evidence artifact after reviewing its runner
# Runtime evidence requires an explicit full-depth request; --record never selects depth.
PYTHONPATH=src python3 -m portfolio_suites wave accessibility A2 --record --full

# Run the suite engines directly (Toolbench surface)
PYTHONPATH=src python3 -m portfolio_suites engine                       # list all 50 actions
PYTHONPATH=src python3 -m portfolio_suites engine accessibility          # list one suite's actions
PYTHONPATH=src python3 -m portfolio_suites engine accessibility audit_html_snippet \
  --args '{"html_content": "<img src=hero.png>"}'

# Chain engine actions: one action's output becomes a later action's argument.
# Steps reference earlier output as {"$from": <step>} with optional "path" to select part of it.
# The browser replays only the transitive dependency closure and redacts one-time secrets from its tray.
PYTHONPATH=src python3 -m portfolio_suites chain my-chain.json
PYTHONPATH=src python3 -m portfolio_suites chain my-chain.json --quiet

# Credential-free AI configuration check, then explicitly provider-assisted guidance
PYTHONPATH=src python3 -m portfolio_suites ai --status --json
PYTHONPATH=src python3 -m portfolio_suites ai --suite accessibility --role reviewer \
  "Review this proposed finding for evidence gaps"

# Launch the local web dashboard (Toolbench runs/chains actions; AI credentials stay server-side)
./start.sh                                              # default port 8383 (or ./start.sh <port>)
PYTHONPATH=src python3 -m portfolio_suites serve --port 8383

# Run complete test suite
PYTHONPATH=src python3 -m unittest discover -s tests -v

# Optional always-on pre-commit gate (fast registry validation + checked docs commands)
git config core.hooksPath .githooks

# Opt-in packaging gate: builds a real wheel, installs it, drives the console script.
# Needs an interpreter satisfying the requires-python floor in pyproject.toml.
SUITES_WHEEL_SMOKE=1 python3 -m unittest tests.test_wheel_smoke
```

### Free OpenRouter assistant

The AI surface is deliberately optional and free-first. Copy [`.env.example`](.env.example) to the
gitignored `.env`, add your own `OPENROUTER_API_KEY`, and leave
`OPENROUTER_ALLOW_PAID_MODELS=false`. `OPENROUTER_API_KEY` is pinned to `openrouter.ai`. A local
proxy or other OpenAI-compatible host needs all three of `OPENROUTER_BASE_URL`,
`OPENROUTER_ALLOW_CUSTOM_ENDPOINT=true`, and a separately named `OPENROUTER_CUSTOM_ENDPOINT_API_KEY`;
if the custom key is exported in the process environment, export the destination and opt-in
alongside it. The official OpenRouter key is never sent to another origin. Every role then routes
through `openrouter/free`; a configured
paid slug is replaced with the free router unless the operator explicitly changes that policy.
OpenRouter chooses among the free models available for the request, so model identity, capacity,
and rate limits can vary. “Free” is a routing/cost policy, not an uptime guarantee. See the
[OpenRouter free-model router documentation](https://openrouter.ai/docs/guides/routing/routers/free-router)
and [rate-limit FAQ](https://openrouter.ai/docs/faq).

The browser receives configuration status and provider output, never the API key. Project material
is not collected automatically: only the prompt and context the operator explicitly supplies are
sent. Local secret-pattern checks reject obvious credentials and private keys before transport.
Every response is labeled `model_assisted`, names the resolved model, and requires human review;
it cannot satisfy deterministic gates, create retained evidence, approve a release, or authorize a
filesystem mutation.

### Operator OS engine actions

The Operator OS engine exposes four JARVIS handlers: bounded secret auditing, content-addressed ZIP
backup, conflict-refusing additive Markdown sync, and reversible cache rotation. Every handler has
a dry-run or read-only path. Active filesystem changes require an approval issued outside this
repository, bound to the exact action and canonical parameter digest through
`PORTFOLIO_OPERATOR_APPROVAL_STORE`, and consumed exactly once. The CLI, API, and dashboard cannot
mint that authority. Successful mutation receipts include concrete recovery instructions.

Toolbench exports and replays only the dependency steps required by the pending action. `$from`
references are rebased after pruning unrelated history, invalid or forward references fail during
preflight, and approval/API-token arguments are replaced with a redaction marker before a successful
result enters the browser tray. A redacted secret-bearing step cannot be replayed; the operator must
provide fresh one-time authority.

`validate` checks the entire current top-level directory inventory, nested Git-marker inventory,
suite membership, source paths, ownership, contracts, and migration waves. It re-reads the retained
receipt of every wave that declares a recovery claim — prototypes included — against that claim's
evidence basis and receipt spec, so a receipt cannot drift out of agreement with its claim and still
report green. Only the promotion rules are reserved for completed waves. Source-tree drift is
reported without modifying any source repository.

## Operating rules

1. One user promise and one canonical owner per capability.
2. Source repos remain untouched until a named migration wave begins.
3. Nothing is retired because it looks duplicate; parity, provenance, dirty state, and ownership
   are checked first.
4. Every cross-suite artifact uses a versioned contract in `contracts/`.
5. AI-generated judgments remain labeled. Deterministic, manual, and provider-backed evidence do
   not collapse into one confidence claim.
6. A receipt's status names what its gate performed, not what its wave intends to achieve. Reading a
   donor's files is reported as reading them, never as discovery, unification, parity,
   consolidation, or retirement.
7. Publication, deployment, staging, commits, destructive cleanup, and collaborator-owned changes
   remain owner-controlled.
8. “Complete” means the suite completion criteria are evidenced, not that a scaffold exists.
9. The [9/10 recovery standard](docs/RECOVERY-STANDARD.md) governs promotion, adoption, convergence,
   and intentional non-port outcomes; wave counts are scheduling metrics, not the recovery score.

See [the project bible](docs/PROJECT-BIBLE.md), [the review](docs/PORTFOLIO-REVIEW-2026-08-19.md),
[the migration program](docs/MIGRATION-PROGRAM.md), [the institution roadmap](docs/ROADMAP.md),
and the [recovery standard](docs/RECOVERY-STANDARD.md).
