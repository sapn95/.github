# What the CI workflows have in common

Every public repository here builds something different — Swift, Python, Node,
shell, a Homebrew tap — so the *commands* in CI are never going to match. What
should match is the frame around them: the triggers, the permissions, the
timeouts and the hygiene jobs. Those have nothing to do with the language, and
a repository that quietly omits one is not simpler, it is just less protected.

This file is that frame. `pfadi`, `git-tidy` and `browser-in-a-box` are the
worked examples; when this document and those repositories disagree, they are
the ones that ran.

## There is no pre-commit framework, on purpose

The checks that decide whether a change lands are the ones in
`.github/workflows/`. There is no `.pre-commit-config.yaml`, no husky, no
lint-staged, and no second list of the same commands in a hook config.

A hook config is a copy of CI that nobody re-runs when CI changes. It goes out
of step within a month, and then it fails locally on rules CI does not have, or
passes locally on rules CI does. It also cannot be trusted for anything that
matters, because a contributor can skip it with `--no-verify` and a fork never
had it installed at all.

Run the commands from the README's **Development** section before you push. CI
runs the same ones, and CI is the one that counts.

## Every workflow

**File and name.** One concern per file: `ci.yml`, `release.yml`,
`codeql.yml`. The `name:` is lower case and matches the filename — `ci`, not
`CI`. Job ids are lower case too, and a job that is not obvious carries a
`name:` in words: `name: lint workflows`.

**Triggers, in this order.**

```yaml
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:
```

`workflow_dispatch` is not optional. A pull request opened by a workflow using
`GITHUB_TOKEN` does not trigger `pull_request` runs, and dispatch is the
documented way to run the required checks on such a branch anyway. Add a weekly
`schedule:` where an upstream release can break the build without anyone
pushing — a new Swift, a new base image, a rebuilt upstream container.

**Least privilege at the top of the file.**

```yaml
permissions:
  contents: read
```

Always present, always at workflow level, always read-only there. A job that
genuinely needs to write says so in its own `permissions:` block, and only for
what it writes. A missing top-level block does not mean "no permissions", it
means whatever the repository default happens to be, which is not a decision
anybody made.

**Concurrency.**

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

Superseded runs on the same ref are wasted minutes. The exception is any job
that writes — a release, a tap update: same group, but
`cancel-in-progress: false`, because a run cancelled between writing and pushing
leaves a mess that nobody asked for.

**A timeout on every job.** `timeout-minutes:` is per job, and a job without one
inherits GitHub's six-hour default; a hung test then holds the queue for the
rest of the afternoon. Ten minutes for lint, twenty for a build, and raise it
when a real run gets close rather than pre-emptively.

**No `---` document start.** GitHub's own workflow and issue-form examples do
not carry one, and neither do most of these repositories. The yamllint config
disables the rule rather than leaving it at a warning nobody acts on.

**Action versions.** Major-version tags, one version per action across all
repositories: `actions/checkout@v7`, `actions/setup-node@v7`,
`actions/upload-artifact@v7`. Third-party actions are pinned more tightly
(`raven-actions/actionlint@v2.2.0`), because their major tag is not a promise
from anybody in particular. Dependabot bumps them; that is what the
`github-actions` ecosystem entry is for.

**`persist-credentials: false` on checkout** in any job that runs repository
code without needing to push. `actions/checkout` writes the job token into
`.git/config` by default, and `pull_request` runs code from strangers.

## The jobs a repository should have

Whatever the language, four things get checked. How is up to the repository;
whether is not.

1. **Format and lint.** Non-negotiable and separate from the tests, so a
   formatting failure reads as a formatting failure. Run the formatter in check
   mode, never in write mode, in CI.

   Where a repository has one script that runs everything — `npm run gate`,
   `make check` — that script stays the local one-word command, and CI still
   lists the steps individually. Each check is defined once either way; what
   the workflow adds is a checks list where the red one names itself instead of
   being a log to go and read. The release workflow is the exception and calls
   the whole script, because there is nothing to diagnose at a glance there.
2. **Tests, with a floor under the coverage.** A coverage number that is
   reported but not enforced is a number that goes down. The floor lives in the
   repository (a script, a config, a threshold flag), not in the workflow.
3. **The workflows themselves.** `actionlint`, `yamllint` and
   `markdownlint-cli2`, in one job called `workflows`. It costs about a minute
   and catches the class of mistake that is otherwise found by pushing.

   Two settings on the actionlint step, the same in every repository, because a
   linter configured differently per repository is not one linter:

   ```yaml
   env:
     # Advisory below a warning: SC2016 fires on every `${{ }}` inside a
     # single-quoted shell string, and nobody was going to act on those.
     SHELLCHECK_OPTS: --severity=warning
   with:
     # Only where a workflow uses `concurrency.queue`, which is a documented
     # key that actionlint's schema does not know. One token, no spaces: the
     # action hands `flags` to actionlint without a shell parsing it, so a
     # quoted pattern arrives split into pieces.
     flags: -ignore unexpected.key.+queue
   ```

4. **A secret scan.** `gitleaks`, with `fetch-depth: 0` so it sees the history
   and not just the tip. Several of these projects handle credentials for real
   accounts; this is the cheapest guard there is against one ending up in a
   fixture.

Repository-specific gates sit alongside those, not instead of them: a smoke
test that starts the MCP server and validates its tool schemas offline, a check
that the README's mermaid diagrams still parse, a packaging step that proves the
artefact is launchable.

**Soft gates should be rare and labelled.** `continue-on-error: true` turns a
check into a notification. It is defensible for `npm audit`, where the finding
is usually in a transitive dependency with no reachable path, and it needs a
comment saying why. Anywhere else, either the check matters and blocks, or it
does not belong in CI.

## Release workflows

Same frame, plus:

- A `guard` job first, which fails fast when the tag, the version in the
  manifest and the changelog entry disagree. Everything else `needs:` it.
- Build jobs per platform, then one `publish` job that consumes their artefacts.
- `permissions:` raised only inside the jobs that publish.
- `concurrency` with `cancel-in-progress: false`.
- Anything pushed to another repository (the Homebrew tap) is pulled by that
  repository on a schedule rather than pushed from here. A workflow may write to
  its own repository with the token it is handed, so the tap updating itself
  needs no secret at all; the alternative is a personal access token in every
  project, each of which expires separately.

## Dependency updates

**Dependabot does them.** It is GitHub's own, it needs no app installed, and
every repository here carries the same `.github/dependabot.yml` — one grouped
pull request per ecosystem per week, for the ecosystems that repository actually
has and no others. An entry for something the repository does not use is a
promise about nothing.

**Every update merges itself once the checks are green — majors included.**
That is `.github/workflows/dependabot-auto-merge.yml`, the same file
everywhere. Two things may differ: the quotes around the cron line, where the
repository's formatter wants single ones, and the trigger in `tokendealer`.

- It runs on `pull_request_target`, so the version on `main` decides, and a push
  to a Dependabot branch cannot change the rules it is judged by. That is safe
  only because the workflow never checks out or runs anything from the pull
  request. `tokendealer` stays on `pull_request`: its CI runs zizmor, which
  rejects the other trigger.
- The checks are the gate, whatever the semver level is (decided 2026-08-26:
  every major the workflow ever held back was merged by a person whose whole
  contribution was pressing the button after the checks had answered). A pull
  request that genuinely needs a person first gets the `no-automerge` label,
  and nothing touches it while the label is on. The label is read again right
  before the merge, so it also holds a pull request that is already waiting.
- What "green" means is GitHub's rollup for the exact commit: the pull request
  must be mergeable, and every check that is not the auto-merge job itself
  must have passed or been skipped. At least one such check must have reported:
  an empty list is not green. Check names are never written into the
  file — that is how the copies of it stop being one file — and counting the
  rollup also covers the repository without branch protection (the tap).
- Every commit on the branch must be authored by `dependabot[bot]` **and** carry
  a valid signature whose committer is GitHub's `web-flow` or Dependabot.
  Anyone with push access can set a commit's email and sign with their own key;
  nobody else can sign as GitHub. The merge then uses `--match-head-commit`, so
  anything pushed while the checks ran aborts it instead of riding in.
- A daily sweep merges every open Dependabot pull request that passes the same
  vetting, for the runs where the checks finished after the poll gave up.

Branch protection requires the checks but **not** an up-to-date branch. A
Dependabot branch cannot be brought up to date automatically — a
`GITHUB_TOKEN` push triggers no workflow runs, and Dependabot ignores rebase
commands from bots — so a strict rule parks the second grouped update of the
week until Dependabot's next weekly run. The post-merge `ci` run on `main` is
the check on the combined result.

It is deliberately **not** a reusable workflow pulled from this repository. A
workflow that merges to `main` on its own should not take its definition from
somewhere else, or compromising one repository would compromise all of them.
A dozen copies of a file that is verified in one place is the cheaper risk.

### Why there is a `renovate.json` in repositories that do not use Renovate

The Renovate app is installed on this account for **every** repository, and the
only thing keeping it quiet is an account-wide **Silent** setting on the Mend
dashboard. Silent means Renovate runs but opens no pull requests and no issues —
which is exactly what an app that was never installed looks like, and the
mistake is easy to make twice.

That setting is one click from being changed, and the click would wake Renovate
on repositories where Dependabot already does the work: two bots, one manifest,
the same pull request twice. So every Dependabot-only repository carries a
four-line `renovate.json` that says `"enabled": false`, with the reason in its
`description`. The decision lives in git, where changing it is a pull request.

`browser-in-a-box` is the one exception and its `renovate.json` is real. Three
versions there are pinned **inside the source** rather than in a manifest — the
kasmweb image tags, `GUEST_AGENT_VERSION`, the packer plugin — and only a regex
manager can follow those. Dependabot has none; it is not a matter of
configuration. Renovate keeps those three, Dependabot takes everything with a
manifest behind it, and the two do not overlap.

### The homelab repositories use Renovate instead

Decided 2026-11-21: `homelab-gitops`, `pi-fedora-iot-k3s`, `gpu-ucore`,
`aemtli`, `eso-proton-pass`, `budget` and `byge` move from Dependabot to
Renovate. Most of what they pin sits where Dependabot does not look: chart
versions and image tags inside Argo CD Applications, the k3s release in an
upgrade Plan, Quadlet `Image=` lines, container images inside shell scripts.
Renovate follows those with its Argo CD manager and regex managers, and one
bot per repository is simpler than two that split the files between them.

The behaviour stays what it was. One grouped pull request per manager per
week, a three-day release age, and every update merges itself once all
checks are green, majors included (`automerge`, `platformAutomerge: false`,
the repository's merge method). The `no-automerge` label still holds a pull
request: it is the repository's `stopUpdatingLabel`, and Renovate does not
touch a pull request that carries it. `homelab-gitops` keeps its stricter
rules, because a merge there is a deploy.

The move goes in two steps per repository: first `renovate.json`, with
Dependabot left in place, and once Renovate has opened its first pull request
there, `dependabot.yml` and `dependabot-auto-merge.yml` go. `headlamp` is a
plain mirror of its upstream with nothing of its own on `main`; it stays as
it is, and Renovate skips forks unless a fork asks for it.

None of this runs while the account is on Silent. Lifting Silent wakes
Renovate in every repository, and today many of the Dependabot repositories
do not carry the `"enabled": false` file described above. Either add it to
them first, or set the homelab repositories to Interactive one by one in the
Mend dashboard and leave the account on Silent.

## What is deliberately not standardised

The build commands, the runner OS, the language version, the test framework,
the schedule cadence, and how the coverage floor is enforced. Those follow the
project. Trying to unify them is how a shared workflow ends up with six inputs
and a conditional per repository.
