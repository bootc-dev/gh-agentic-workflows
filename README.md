# gh-agentic-workflows

[GitHub Agentic Workflows](https://github.com/github/gh-aw) is generic tooling
that compiles markdown defining agent tasks into GitHub Actions. It is very flexible,
not defining any specific workflow (though there are reference examples upstream).

This repository serves as a place for workflows deployed in the bootc-dev GitHub
organization.

There is a collection of things like CI failure analysis, as well as an agent
review step for pull requests. The "issue to PR" drafter and fix agents are
disabled; see "Disabled: drafter and fix" below.

## Reusing this pipeline in your own repo

Rather than forking this whole repo (see "Adapting to your project" below), you can
install it as a gh-aw package: `gh aw add bootc-dev/gh-agentic-workflows@<tag>` reads
this repo's `aw.yml` manifest and pulls in `review.md`, compiling it fresh against your
repo, and copies `merge.yml`, `install-labels.yml`,
and `upgrade.yml` over verbatim. `queue-triage.md` and `ci-triage.md` are deliberately
*not* in that manifest's `includes:` list — they're optional add-ons, not part of the
core pipeline — so add either one explicitly by its full path, e.g.
`gh aw add bootc-dev/gh-agentic-workflows/.github/workflows/ci-triage.md`. The installed
`.md` files reference the pipeline's bot identity through repo variables/secrets rather
than hardcoding it, so before anything will actually trigger you still need to:

- Register your own GitHub App and configure `GH_AW_APP_CLIENT_ID`, `GH_AW_APP_PRIVATE_KEY`,
  and `GH_AW_APP_BOT_SLUG` (see "Repository setup checklist" below).
- Run the `install-labels.yml` workflow (or `scripts/install-labels.js`) to create the
  required labels.

See "Repository setup checklist" below for the full details on each of these steps.

## Overview

This repository provides reusable workflows. Its pipeline reviews pull requests and
mechanically merges approved ones:

```text
PR (agent/*, same repository)
        |
opened/synchronized; gh-aw activated and authorized
        v
    review.md
   /         \
agent/fixme   agent/lgtm --> merge.yml --> merge
(a human fixes it)
```

`review.md` does not review every PR: it handles only opened or synchronized,
same-repository PRs whose head branch starts with `agent/`, after gh-aw's activation and
authorization gates pass. `agent/fixme` asks a human to address the review; `agent/lgtm`
sends the PR to `merge.yml` for mechanical merging. Its CI failure analysis covers normal
pull-request and merge-queue runs. The canonical authored workflow definitions are
[`review.md`](.github/workflows/review.md),
[`merge.yml`](.github/workflows/merge.yml), [`ci-triage.md`](.github/workflows/ci-triage.md),
and [`queue-triage.md`](.github/workflows/queue-triage.md). The `.md` files are the
canonical gh-aw sources; their matching `.lock.yml` files are generated artifacts.

### Disabled: drafter and fix

`drafter.md` (issue to draft PR on `agent/code`) and `fix.md` (follow-up commits on
`agent/fixme`) are removed, along with their lock files, and `aw.yml` no longer ships
them. Both pushed agent-written commits to branches of the target repository itself,
where same-repository `pull_request` workflows run with that repository's secrets before
any human has reviewed the commit. They stay off until agent pull requests come from a
separate sandbox organization (tracker#2111 slice 2), so that nothing an agent writes
runs with the target repository's secrets. Their sources remain in git history.

The read-only flows stay: `review.md`, `ci-triage.md` and `queue-triage.md` push no
branches, and their agent jobs get only read permissions. Write tokens exist only in
gh-aw's own jobs around the agent, which apply its requests through fixed handlers
(labels, a review or comment, a workflow rerun) without running anything it wrote, and in
label jobs that never see agent output. Note that `review.md`'s `agent/lgtm` label alone
starts `merge.yml`, so its verdict on a PR's content does lead to a merge once required
checks pass. A consumer repository that installed an earlier
release keeps its own copies of `drafter.md`/`fix.md` and their lock files until someone
deletes them there.

## Design notes and gotchas

A few things here are non-obvious and were hard-won getting this to actually work:

- **`github-app:` is safe at the `safe-outputs:` root — that's specific to how gh-aw
  handles App auth.** gh-aw mints the App installation token only inside the trusted
  safe-outputs job (after the untrusted agent job has already finished), so declaring
  `github-app:` once at the `safe-outputs:` root applies to every handler below it
  without ever reaching the agent job's sandbox. This is *not* generally true of a raw
  token string: the earlier version of this repo used a PAT
  (`GH_AW_CI_TRIGGER_TOKEN` via `github-token: ...`), which had to be nested under each
  individual safe-output key (e.g. `add-labels: github-token: ...`) instead of the root,
  precisely because a root-level plain `github-token:` leaks into the untrusted agent
  job's environment. `github-app:` doesn't have that problem, so it belongs at the root.
- **`label_command:` plus a custom top-level `if:` drops the label match.** gh-aw's
  `label_command:` trigger is the natural-looking choice for "run when label X is
  applied," but combining it with a custom top-level `if:` (needed here to also check
  the `agent/*` branch prefix) silently drops the trigger's own label-name condition —
  the workflow ends up firing on *any* label change. The disabled `fix.md` worked around
  this with a plain `pull_request: types: [labeled]` trigger and an explicit
  `if: github.event.label.name == 'agent/fixme'` check instead.
- **Draft PRs need an explicit "ready" step.** Agent PRs may be drafts, and
  `gh pr merge` refuses drafts outright. `merge.yml` calls `gh pr ready` before
  `gh pr merge`.
- **Plain workflows don't get gh-aw's fork guard for free.** gh-aw workflows come with
  an automatic fork-origin guard; a plain Actions workflow like `merge.yml` does not.
  If your repository could ever receive fork pull requests — which matters even for
  private repos, since GitHub still hands secrets to fork-originated `pull_request` runs
  — add an explicit check yourself, e.g.
  `github.event.pull_request.head.repo.id == github.repository_id`. `merge.yml` in this
  repo already includes it; keep it if you adapt the file.
- **A GitHub App bot actor always fails gh-aw's default role check.** gh-aw's
  `pre_activation` job gates every run on `on.roles` (default `admin`, `maintainer`,
  `write`), checked via `GET /repos/{owner}/{repo}/collaborators/{username}/permission`.
  A GitHub App installation isn't a collaborator in that ACL model — its access comes
  from the installation grant, not collaborator status — so that endpoint always reports
  `none` for an App bot actor, and the check always fails. Since `review.md` triggers on
  `pull_request` events that can be authored by the shared App bot itself, it needs
  `on.bots: ["${{ vars.GH_AW_APP_BOT_SLUG }}"]` to bypass the
  role check for that specific identity — `bots:`/`trusted-users:` values are passed
  through into the compiled workflow verbatim, so a GitHub Actions expression there
  resolves at runtime just like it would in any other field, letting the bot identity
  live entirely in a repo variable instead of being hardcoded in the `.md` sources. The
  failure mode when this is misconfigured is deceptive: the `pre_activation` job
  reports success (it did its job, correctly gating the run off) while everything
  downstream silently never runs — the overall run conclusion looks fine, so you have to
  check job-level status, not run-level status, to notice it.
- **Pin the gh-aw compiler and the agent's model.** gh-aw's CLI auto-upgrades by default,
  and an upgrade once shipped a compiler whose AI-credits pricing table had fallen out of
  sync with Anthropic's current model line — agents started failing with errors like
  `<model> has no AI credits pricing`. The fix: pin the extension to a known-good version
  (the pinned version lives in `.github/aw/gh-aw-version`, used by both `ci.yml` and `just
  setup` — run `just setup` locally to install it) and set
  `engine.model` explicitly in each `.md` file's frontmatter to an exact dated model ID
  (e.g. `claude-sonnet-4-5-20250929`) instead of a floating alias, then recompile. If
  workflows that were working suddenly start failing with a pricing-lookup error, this is
  almost certainly why.
- **A per-workflow `agent/*-working` label is added and removed via frontmatter
  `jobs:`, not safe-outputs.** `review.md` carries `agent/review-working` on the PR for
  the duration of a run (the disabled drafter and fix agents had their own), using two custom
  jobs declared directly in each `.md` file's `jobs:` block: `add_working_label`
  (depends on `pre_activation`, which gh-aw's compiler automatically threads into
  `activation`'s own dependencies, so `agent` transitively waits for it) adds the
  label, and `remove_working_label` removes it, gated on `needs.pre_activation.outputs.activated
  == 'true'` so a run only clears the label it actually set (not another workflow's,
  and not one it never added because its own activation gate failed). The labels are
  per-workflow rather than shared: `review.md` and `fix.md` both used to add/remove a
  single `agent/working` label on the same PR, and a run whose real work was skipped
  could still unconditionally strip the *other* workflow's still-in-progress signal —
  confirmed live, where `fix.md`'s cleanup removed the label 11 seconds after
  `review.md` set it, while `review.md`'s agent job kept running several more minutes.
  safe-outputs handlers only run when the agent job succeeds, which can't guarantee
  cleanup on failure or timeout — a plain job with `if: always()` (further gated as
  above) can.

### Trusting the pipeline's own bot

gh-aw filters GitHub content an agent reads by *integrity*: on a public repo, anything
not authored by an `OWNER`/`MEMBER`/`COLLABORATOR` (or a first-party bot like Dependabot)
defaults to below the `approved` threshold and is silently dropped before the agent sees
it — see [gh-aw's integrity filtering docs](https://github.github.io/gh-aw/reference/integrity/).
Pull requests get a pass (any non-fork PR on a public repo counts as `approved`
regardless of author), but plain *issues* don't — including the issues our own App bot
files (e.g. [#26](https://github.com/bootc-dev/gh-agentic-workflows/issues/26)), which
the agent would otherwise see as an empty body. The gh-aw workflows list the bot in
`tools.github.trusted-users` so its own output is treated as trusted input:

```yaml
tools:
  github:
    min-integrity: approved
    trusted-users: ["${{ vars.GH_AW_APP_BOT_SLUG }}"]
```

## Repository setup checklist

1. Create eight labels: `agent/code`, `agent/fixme`, `agent/lgtm`, `agent/drafter-working`,
   `agent/review-working`, `agent/fix-working`, `agent/workflow-edits-allowed`,
   `agent/flake-tracker`. `agent/code`, `agent/drafter-working`, `agent/fix-working` and
   `agent/workflow-edits-allowed` belong to the disabled drafter and fix agents and do
   nothing on their own; the installer still creates them. The
   `agent/*-working` labels just need to exist; their color is cosmetic (see "a per-workflow
   `agent/*-working` label is added and removed via frontmatter `jobs:`" above).
   `agent/flake-tracker` is only needed for merge-queue CI failure analysis (see
   "Overview" above).

   The easiest way is to run the included install script via the **Install Labels** workflow
   in the Actions tab, or manually via:

   ```bash
   gh label create "agent/code" --color 0E8A16 \
     --description "Triggers the drafter agent"
   gh label create "agent/fixme" --color D93F0B \
     --description "Reviewer agent found issues that need fixing"
   gh label create "agent/lgtm" --color 0E8A16 \
     --description "Reviewer agent approved; ready to auto-merge"
   gh label create "agent/drafter-working" --color FBCA04 \
     --description "The drafter agent is actively working on this issue"
   gh label create "agent/review-working" --color FBCA04 \
     --description "The review agent is actively working on this PR"
   gh label create "agent/fix-working" --color FBCA04 \
     --description "The fix agent is actively working on this PR"
   gh label create "agent/workflow-edits-allowed" --color 5319E7 \
     --description "Pre-authorizes agent runs to edit protected files without the request_review gate"
   gh label create "agent/flake-tracker" --color 1D76DB \
     --description "Marks the CI flake tracker issue the merge queue analyzer maintains"
   ```

   See [`scripts/README.md`](scripts/README.md) for more installation options.
2. Register a GitHub App to act as the pipeline's bot identity (this must be a real App,
   not the default `GITHUB_TOKEN`, which cannot trigger subsequent workflows):
   - Go to Settings → Developer settings → GitHub Apps → New GitHub App.
   - Grant repository permissions: Actions (Read & Write), Contents (Read & Write),
     Issues (Read & Write), Pull requests (Read & Write), Workflows (Read & Write).
     Metadata (Read) is auto-granted.
     Workflows is easy to miss since nothing in this repo's own `permissions:` blocks
     needs it — it's only required because `upgrade.yml` pushes commits that touch
     `.github/workflows/*`, which GitHub rejects from an App token without it.
   - Set the webhook to inactive — it isn't needed, since this App is only used to mint
     API tokens for Actions, not to receive events.
   - Set installability to "Only on this account".
   - After creating it, capture the **Client ID** (not the numeric App ID) from the
     App's General settings page.
   - Generate and download a private key from the same page.
   - Install the App on this specific repository.
   - Store the credentials on the repo: `gh variable set GH_AW_APP_CLIENT_ID --body
     "<client-id>"` (a non-secret repo variable) and `gh secret set
     GH_AW_APP_PRIVATE_KEY < path/to/key.pem` (a secret).
   - Also set `gh variable set GH_AW_APP_BOT_SLUG --body "<your-app-slug>[bot]"` to the
     App's actual bot actor name. The `.md` files read this variable (via
     `bots:`/`trusted-users:` fields set to `${{ vars.GH_AW_APP_BOT_SLUG }}`) instead of
     hardcoding an identity, so swapping bots later is just a variable update — no
     workflow edits or recompiling required. Without it, `review.md`'s
     `pre_activation` job will always reject the shared App bot's role check and
     silently no-op forever (see "Design notes and gotchas" above), and agents won't be
     able to read content the bot itself files (see "Trusting the
     pipeline's own bot" above).

   (The App used for this specific demo instance is `bootc-bot`; the steps above are
   written generically so you can register your own App if adapting this repo.)
3. Make sure the workflows compile cleanly from the `.md` files (see below) — run `just
   setup && just compile` after any workflow edit (see "Design notes and gotchas" above
   for why the extension version must stay pinned).
4. If the target branch has a GitHub merge-queue ruleset, enable "Allow auto-merge" in
   the repo's settings. `merge.yml` enqueues PRs via `gh pr merge` rather than merging
   them directly on such branches (merging becomes async: the queue runs its own checks
   and merges later, possibly batched with other PRs), and `gh` refuses to do that at
   all unless auto-merge is allowed. Note the queue also always uses its own configured
   merge method and generates its own commit message once it actually merges — the
   `--squash`/custom-subject handling in `merge.yml` only takes effect on branches
   without a merge queue.

## Troubleshooting and operations

**Addressing `agent/fixme`.** With `fix.md` disabled, nothing acts on `agent/fixme`; a PR
carrying it waits on a human. Either:

- Push a fix commit to the branch yourself, then apply `agent/lgtm` directly once you're
  confident it's ready — this goes straight to `merge.yml`.
- Or just close the PR if it's not worth pursuing further.

Applying `agent/lgtm` by hand is the only way to get a fresh judgment on a
manually-pushed commit. `review.md` refuses to
activate unless the actor that triggered its `synchronize`/`labeled` event matches the
PR's original author, even for a repo admin; this is deliberate (it stops a human from
smuggling commits onto a bot-authored branch to inherit the bot's `min-integrity:
approved`/`trusted-users` treatment — see "Trusting the pipeline's own bot" above). So a
human push to an `agent/*` branch will never cause `review.md` to re-review it, no matter
who pushes it or what role they have; `merge.yml` has no such check (it's a plain
mechanical workflow gated only by the `agent/lgtm` label, not an agent job), which is
exactly why applying that label by hand is the supported path, not a workaround.

## Adapting to your project

Copy `.github/workflows/review.md` and `merge.yml`. Recompile the Markdown
sources to generate their `.lock.yml` counterparts.

Safe to edit: the prompt bodies under each `---` frontmatter block — the task
description, validation instructions, and review criteria are all plain English and
should be tailored to your repo's conventions and tooling.

Leave alone unless you know what you're changing: the `on:`/`if:` triggers, the
`safe-outputs:` blocks and their token scoping, and the `agent/fixme`/`agent/lgtm`
label names. If you do rename a label, update it consistently across
`review.md` and `merge.yml` — the pipeline depends on both agreeing on
the same names.

After editing any `.md` file, recompile with:

```
just setup && just compile
```

(see the `justfile` at the repo root).

## Roadmap

This repo is proven as a single-repo demo; the next phase is rolling it out as the
standard pipeline across `bootc-dev`'s other active repos. Roughly in order:

- [x] **Stop Renovate from bumping compiled `.lock.yml` files directly.** Renovate's
      `github-actions` manager currently treats `*.lock.yml` like a hand-authored
      workflow and rewrites action SHAs in place (see
      [#50](https://github.com/bootc-dev/gh-agentic-workflows/pull/50)) — including
      bumping `github/gh-aw-actions` straight past the version pinned in
      `.github/aw/gh-aw-version`, which desyncs the lock files from what `gh aw compile`
      would actually produce and fails `check-drift`. Fixed in two parts: Renovate gets
      `ignorePaths` for `.github/workflows/*.lock.yml` (and, preemptively, the other
      compiler-owned pin file, `.github/aw/actions-lock.json`, even though no manager
      currently targets it) so it stops touching compiler output entirely, and
      [`upgrade.yml`](.github/workflows/upgrade.yml) — shipped as part of this same
      package, like `merge.yml` — takes over that job instead: weekly, it self-upgrades
      the `gh-aw` CLI, updates `.github/aw/gh-aw-version` and
      `.github/aw/actions-lock.json` to match, recompiles everything, and opens a PR.
      This runs as a plain, non-agentic scheduled workflow (no LLM involved, nothing to
      review beyond `check-drift` passing) — deliberately not routed through Renovate's
      `postUpgradeTasks`, since that would need org-wide admin config for a single
      repo's need and `gh`/`gh aw` aren't available in Renovate's runner anyway. (`gh aw
      upgrade` also has a `--org` mode to trigger this fleet-wide from one place; not
      needed yet since every consumer gets its own `upgrade.yml` on install, but worth
      knowing about for a one-off global sweep, e.g. reacting to a security advisory.)
- [ ] **Keep cutting `v0.x.0` releases for now rather than committing to a `v1`
      stability contract.** Per semver's pre-1.0 convention, a `0.x` minor bump is where
      breaking changes are expected to land, so each notable change to this pipeline
      gets its own `v0.x.0` tag rather than piling up as `v0.1.x` patches. Consumers pin
      `gh aw add bootc-dev/gh-agentic-workflows@v0.x.0` to an exact tag (frozen forever
      per gh-aw's versioning model, so this is safe even without a stability guarantee)
      instead of tracking a moving major ref. Revisit cutting `v1` — and documenting,
      ideally in "Adapting to your project" above, exactly which frontmatter/label
      surface is load-bearing versus safe to diverge on — once the pipeline has proven
      itself across a couple of real consumers.
- [ ] **Decide the bot-identity model org-wide**: one GitHub App installed into every
      consuming repo, versus one App registration per repo. The former means less
      operational toil (one set of credentials to rotate) but a more centralized blast
      radius if compromised.
- [ ] **Preserve AIC metadata on submitted PR reviews.** Drafter and fixer comments
      include a generated footer with the workflow run and agent/threat-detection AIC,
      but reviews submitted by `review.md` currently contain no equivalent metadata.
      Determine whether the fix belongs in gh-aw's `submit_pull_request_review` safe
      output and add durable run/AIC attribution so monthly reports can recover usage
      after Actions artifacts expire.
- [ ] **Render monthly report summaries from JSON in a client-side web app.** Add a
      stable summary JSON output, then move presentation into client-side rendering;
      tables, charts, and other visualization options can be evaluated later without
      choosing a design now.
- [x] **Commit immutable weekly canonical history.** A plain Monday UTC workflow collects
      the preceding complete ISO week as `history/YYYY-WW.json`, opens a PR, and enables
      auto-merge once required branch protections are satisfied.
      It does not run gh-aw or an AI agent; the retained-artifact and optional bot-comment
      AIC evidence is collected as ordinary GitHub metadata. Monthly Markdown remains a
      human-reviewed interpretation of period snapshots.
- [ ] **Pilot on one low-traffic repo** via `gh aw add` (not copy-paste), with
      `merge.yml` initially disabled or manual, watching reviewer/fixer judgment quality
      for a couple of weeks before enabling auto-merge — following gh-aw's own "safe
      rollout" ladder (report-only → staged → full writes). See the
      [`onboard-repo`](.agents/skills/onboard-repo/SKILL.md) skill for the concrete
      step-by-step.
- [ ] **Fold the Renovate fixes into the shared `bootc-dev/infra` config** once proven on
      a second repo, so every future consumer inherits the `.lock.yml`/`gh-aw-version`
      handling for free instead of rediscovering it.
- [ ] **Wider rollout** to the rest of the active `bootc-dev` repos (`bootc`, `bcvk`,
      `bink`, `bootc-operator`, …), each getting its own pilot window. Metadata-only
      repos (`.project`, `community`) are out of scope — the pipeline assumes a code+CI
      repo shape.
- [ ] **Revisit `queue-triage.md`** for repos with a real merge queue and real flake
      history — `bootc` is the most likely candidate.

## Files

Workflow sources live under `.github/workflows/`; see "Overview" above for the canonical
definitions. Matching `*.lock.yml` files are generated artifacts checked into the repo.
[`upgrade.yml`](.github/workflows/upgrade.yml) is a separate, plain maintenance workflow:
weekly, it self-upgrades the `gh-aw` CLI, refreshes `.github/aw/gh-aw-version` and
`.github/aw/actions-lock.json` to match, recompiles every `.md` workflow, and opens a PR
with the result — see the Roadmap entry below for why this exists.
[`.agents/skills/onboard-repo/`](.agents/skills/onboard-repo/SKILL.md) is an
opencode-compatible agent skill: the operational runbook for piloting this pipeline on a
new consumer repo, referenced from the Roadmap items below.
[`monthly-org-history`](.agents/skills/monthly-org-history/SKILL.md) and
[`scripts/org-history.js`](scripts/org-history.js) collect deterministic period snapshots
and guide a human-reviewed monthly history report. [`weekly-history.yml`](.github/workflows/weekly-history.yml)
is a separate plain workflow that commits immutable ISO-week JSON evidence as
`history/YYYY-WW.json`; it does not invoke gh-aw or an AI agent.

## Prior art

This is a sibling demo to [cgwalters/merge-queue-like-bors](https://github.com/cgwalters/merge-queue-like-bors):
same spirit of solving a real GitHub Actions automation gap with a minimal,
well-documented, standalone workflow instead of reaching for a heavyweight external tool.

It builds directly on [gh-aw](https://github.com/github/gh-aw) (GitHub Agentic
Workflows), which provides the underlying agent execution model, sandboxing, and
safe-outputs used by `review.md` and the triage workflows.

It's also an exploration of the same category of problem that
[fullsend](https://github.com/fullsend-ai/fullsend) addresses — autonomous
triage/implement/review/merge pipelines for Git-hosted projects — using a much smaller
surface area: a few gh-aw Markdown workflows and one plain Actions workflow, rather than
a dedicated platform. It's not a replacement for fullsend; it's a worked example of how
far you can get with the primitives GitHub already gives you, and the platform quirks you
run into along the way.

This is a demo/reference implementation, not a hardened product. There's no dashboard,
no multi-repo support, and the iteration cap and validation steps are intentionally
simple.

## Side note on AI

This repository was built and tested with [OpenCode](https://opencode.ai)-coordinated
agents: one drafting the workflows, another reviewing the first's work, and the pipeline
itself then exercised end to end against real issues and PRs. It's a fittingly
self-referential demo — the artifact is a pipeline of AI agents drafting, reviewing, and
fixing code, and it was built the same way.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option.
