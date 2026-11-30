# ci-shared

Shared GitHub Actions machinery for the `tsarna` repos. Public because
reusable workflows in a private repo on a user account cannot be called from
other repos.

## `ci-gate.yml` — the shared CI Success gate

One definition of "did CI pass", plus the Renovate → Devin handoff that only
makes sense when it didn't. Add it as the last job of a repo's `ci.yml`:

```yaml
  ci-success:
    name: CI Success
    if: always()
    needs: [build]              # every job that must pass
    permissions:
      actions: read             # read this run's job conclusions
      contents: read
      pull-requests: write      # marker comment + labels
      id-token: write           # OIDC -> AWS -> Devin key in SSM
    uses: tsarna/ci-shared/.github/workflows/ci-gate.yml@<sha> # v1.0.0
    with:
      needs: ${{ toJSON(needs) }}
```

Pinned by commit, not by tag. A moving tag would let anyone who can push a tag
here run code in every calling repo, each of which grants this workflow
`pull-requests: write` and an OIDC path to the Devin key — and zizmor reports
it as a HIGH finding. Renovate keeps the hash current from the trailing version
comment and automerges the bump once the calling repo's own CI is green.

A reusable workflow cannot see its caller's jobs, but it can be *handed* them:
`toJSON(needs)` is legal in `with:`. So the gate aggregates any repo's results
without knowing the job names — which is why `build`, `test` and `checks` all
work unchanged.

> **All four permissions are required, even with `handoff: false`.** GitHub
> checks statically that no job in a called workflow requests more than the
> caller grants, and fails the **entire run at startup** if one does — `if:`
> conditions are not considered, so the skipped handoff job still counts.
> Granting less does not disable the handoff; it stops the repo's CI from
> running at all.

Then require only **CI Success** in branch protection. Adding, renaming or
splitting a job no longer means editing the protection rule.

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `needs` | *(required)* | `${{ toJSON(needs) }}` from the caller |
| `allow_skipped` | `true` | a skipped job counts as success |
| `handoff` | `true` | open a Devin session on a red Renovate PR |
| `renovate_bot` | `tsarna-renovate[bot]` | only this author is eligible |
| `max_acu` | `5` | hard ACU ceiling for one session |
| `max_sessions_per_day` | `4` | cap across all repos, counted from Devin |
| `skill` | `renovate-ci-fix` | which skill under `skills/` the session follows |

An empty or missing `needs` fails the gate. A gate that passes because it was
handed nothing is worse than no gate at all.

## The Devin handoff

The `handoff` job is a **sibling** of the gate, never a dependency of it, so
nothing it does — including failing outright — can change the CI Success
conclusion.

It runs only when all of this holds:

- the gate saw a `failure` (not a cancellation);
- the event is a same-repo `pull_request` (so: not `push`, not `merge_group`,
  not a fork, and not reachable by a schedule);
- the PR is open *now* (re-read live, not from the event payload) and not a
  draft;
- the author is the Renovate app, and **every commit on the branch is both
  authored by the bot and carries a valid GitHub signature** — so a branch a
  person has started editing is left alone. The signature is the part that
  makes this a control: GitHub resolves authorship by *email*, so
  `git config user.email <id>+<slug>[bot]@users.noreply.github.com` alone makes
  the login read as the bot. Renovate's commits through the App are signed by
  GitHub (`verified: true`, `reason: valid`); a laptop push cannot produce that
  under the App's identity. A PR with more than 250 commits is skipped, because
  `/pulls/{n}/commits` cannot enumerate past that;
- the branch matches `^renovate/[A-Za-z0-9._/-]{1,200}$` and the head SHA is 40
  hex characters;
- no `devin-hold` label;
- no existing handoff for **this head SHA** — Renovate rebases its branches,
  so dedupe is per tree, not per PR. A rebase deserves a fresh look; a re-run
  of the same tree does not. Checked twice: first for the gate's
  `<!-- devin-ci-fix sha=… -->` comment, counting only comments by
  `github-actions[bot]` or an owner, member or collaborator; then in Devin's
  session list for a session tagged `sha-<head>`. The tag is set in the same
  request that creates the session, so a run that died before writing its
  comment is still caught. That run's comment is written then, a Slack notice
  says so, and no second session opens. The session list only reaches back
  seven days (below), so the second check does too: a head SHA that stays red
  for more than a week with its comment also missing gets a second session;
- the daily session cap has not been reached. This is counted from Devin's own
  session list, so it holds across repos. The list is filtered on the server to
  the `renovate-ci` tag and the last seven days, every page is read (up to ten
  pages of 200), and the tag and date are checked again on our side. It
  **fails closed**: if the list cannot be read, does not parse (including a
  missing `has_next_page`), or runs past ten pages, no session opens. It is still a time-of-check race — several PRs
  going red at once all read the same count — so the per-head-SHA dedupe, not
  the cap, is the tight bound.

Failing job names come from the Actions API (`checks / checks`, as the UI shows
them), not from a hand-maintained list, and are character-bounded before they
reach the prompt. The prompt itself carries only the repo, PR number, branch,
head SHA, failing job names, run URL, and a pointer to
[`skills/renovate-ci-fix/SKILL.md`](skills/renovate-ci-fix/SKILL.md) — which
lives here, in git, once, rather than being copied into every repo.

### Credentials

No GitHub secret anywhere. The job mints an OIDC token, exchanges it directly
with STS (`aws sts assume-role-with-web-identity` — no third-party action in
the credential path), and reads the Devin API key from SSM. The key's lifetime
is one shell step.

The IAM trust policy is conditioned on `job_workflow_ref`, so only **this
workflow file** can read that parameter, from any repo. Be clear about what
that is and is not:

- The `environment: devin` half carries **no authorization**. The environment
  has no protection rules, and GitHub auto-creates an unprotected one in any
  repo that names it. It only shapes the OIDC `sub` claim.
- The ref is matched against two patterns only: `@refs/tags/v*`, and a bare
  40-character commit hash (IAM `StringLike` supports `?`, so forty of them
  matches a hash exactly). A hash-pinned caller emits
  `…ci-gate.yml@<40 hex>` with no `refs/` prefix — measured, not assumed.
  **A branch is deliberately not matched**, so pushing one here and
  dispatching the preflight on it yields `AccessDenied` rather than the Devin
  key. Verified both ways.
- The residue: a token that can push a branch here can usually push a **tag**
  too, and `v*` tags are matched. A ruleset blocks moving or deleting existing
  tags, but creating a new one is still possible, so treat push access here as
  privileged — just no longer as equivalent to the key.
- Because of that narrowing, the preflight must be dispatched **from a tag**:
  `gh workflow run ci-gate.yml -R tsarna/ci-shared --ref v1.0.4`. From a branch
  it will fail at assume-role, which is the point.
- Fork PRs are kept out by GitHub refusing `id-token: write` to `pull_request`
  runs from forks. That is load-bearing: without it, a fork PR against a public
  caller could point `uses:` at a commit from its own unmerged PR ref.

The skill is fetched from the **same revision of this repo that the caller
pinned**, read out of the OIDC token's own `job_workflow_ref` claim — so
pinning the workflow pins the agent's instructions with it. Fetching `main`
would have left the one file the agent is told to obey verbatim mutable.

## Slack notices

Two halves, in two files, posting to the same private `#automation` channel
through an incoming webhook read from SSM.

**`ci-gate.yml` reports the trigger.** A handoff opened, already open (found
by its `sha-<head>` tag after an earlier run lost its comment), failed (session
creation returned an error), or declined — cap reached, session list unreadable
or too long, response shape moved. The declines matter
most: a handoff that silently does not happen is the failure nothing else
reports.

**`devin-notify.yml` reports the outcome.** It runs on `pull_request:
[labeled]`, filtered to the `devin-*` labels on a PR authored by the Renovate
app whose head branch is in **this same repository**. That last condition is
defence in depth, not the barrier. What it is for: this repository is public,
so anything may call this workflow, and on a fork PR the calling workflow file
comes from the PR's head — so whoever opened it picks `renovate_bot` and
`devin_bot`, and every other author condition becomes one they control.
Excluding forks takes that away. `ci-gate.yml`'s handoff job carries the same
check.

What it is *not*: a fork `pull_request` very probably cannot mint an OIDC token
in the first place — GitHub documents a read-only `GITHUB_TOKEN` and no secrets
for that case, though the docs stop short of saying whether `id-token: write`
is downgraded with the rest, and that has not been tested here. And if a fork
could get a token, this check would not stop it anyway, because the attacker
picks the ref: the trust policy accepts any `v*` tag and any branch-reachable
commit, so they would pin a version of the file from before the check existed.
**No fix to these files is retroactive.** What actually withdraws an old
version is renaming the SSM parameter it reads — see
[Turning it off](#turning-it-off).

It is a separate workflow file rather than a third job in `ci-gate.yml`
because a skipped job there would publish a second, skipped `CI Success` check
run against the same commit — and a required status check is evaluated on the
newest run bearing that name.

The sentence in that notice is written by the agent and posted by CI. The skill
tells the session to end its PR comment with

```
<!-- slack: pre-existing race in vinculum-bus eventbus.go:901; the pflag bump is untouched -->
```

and `devin-notify` lifts it out. Only comments by the Devin app
(`devin_bot`, default `devin-ai-integration[bot]`) or by the repository's
owner, members and collaborators are read, and the last such marker wins. A
maintainer can correct a summary by posting a marker of their own; a passer-by
cannot write the line that lands in the channel. The Devin login is shared by
every Devin session that can reach the repo, not only the handoff's, so a
marker another Devin session writes (one doing a review, say) is trusted too. The marker may start with `needs-human:`,
which the GitOps skill uses for its "real change, but must not be made
mechanically" outcome — otherwise indistinguishable from `devin-no-fix`.
No marker is not an error: the notice goes out with the PR title and says the
summary line was missing.

Why not have Devin post it directly? Because the sessions this gate opens
cannot. That claim is about a session created through the API by a service
user; it is not true of Devin in general. Devin's v3 API has no
session-completion trigger — the automation `event_type` enum has no session
event at all — and a session created by a **service user** has no Slack access:
the integration hangs off a linked user profile, which `bot_apk` has none of.
Measured, not assumed. A probe session reported `listing channels comes back
empty`, and after the app was invited to the channel, `C0CMJDNJRC0 resolves to
a channel that exists, but this session can't use it`. The `notifications.slack`
field on the create request is accepted and silently ignored (so is
`zzz_definitely_not_a_field` — that is how the ignoring was established).

Two routes the docs describe might give a session Slack access, and neither has
been tried here. One is creating the session as a linked human user
(`create_as_user_id`), which spends that person's identity on an automated
run. The other is a Devin Automation triggered by GitHub `check_run` or
`workflow_run`, configured with Slack channels; that moves the trigger, the
trust checks and the budget out of this repository. Either would still need a
"session finished" signal that the API does not have.

Doing it this way also keeps the webhook inside our own CI instead of handing it
to the vendor, costs no ACU, and cannot be skipped by a session that ran out of
budget or died.

Everything lifted out of a PR comment, and the PR title used in its place, is
downstream of repository content, dependency changelogs and test output, so it
is treated as text. `<`, `>` and `@` are stripped, which removes Slack's
explicit link and mention constructs (`<@U…>`, `<!channel>`, `<url|text>`).
That alone would not stop a bare URL, because Slack auto-links those with no
markup at all, so `://` is reduced to `//` as well: a URL arrives broken
instead of clickable, while the colon in the `file.go:901` reference the skills
ask for survives. A bare `host.tld` with no scheme may still auto-link in some
clients — closing that would mean stripping dots, which would take the file
references and chart versions with it, and the channel is private. Finally
non-printables are dropped and the result is cut to 240 characters.

Note also that a marker containing a `>` anywhere in its text is discarded
whole rather than truncated, and the notice then falls back to the PR title
and says the summary line was missing. The **last** marker in the thread is
the one that decides, valid or not — an earlier valid marker is not
resurrected to stand in for a malformed later one, because reporting a stale
summary under a fresh label is worse than reporting none. Both skills tell the
agent this.

A marker being *quoted* rather than used does not count, so "the format is
`` `<!-- slack: … -->` `` " in a maintainer's comment or a later Devin review
will not replace the real summary with `…`. Markers inside backticks or a
fenced block are ignored; inline code spans are otherwise left alone, because a
real marker may well contain one. Two cases are not covered and are not worth
the risk of covering: a four-space indented code block, and a bare
unbackticked mention. The second is barely reachable, since an unbackticked
`<!-- … -->` renders as nothing at all and so is no way to show anyone the
syntax. In either case a maintainer can correct the notice by posting a real
marker, since the last one wins.

Both files assume the same `gh-devin-handoff` role, so the IAM trust policy
names **both** workflow files in its `job_workflow_ref` condition. Adding a
third file here means adding it there too, or it fails at assume-role.

Each half is independently optional: while the SSM parameter is absent, both
log a line and carry on. Slack is a convenience, the PR comment is the record,
and a Slack outage must never turn into a red check or a lost handoff.

## Skills

| `skill:` | For |
|---|---|
| `renovate-ci-fix` (default) | code and test failures — Go, Python, TypeScript |
| `renovate-ci-fix-gitops` | a GitOps repository, where failures are deterministic configuration mismatches and anything merged deploys within seconds |

The split is not tidiness. The default skill's triage leans on re-running a
test to expose a flake and on "fix the code, not the pins"; neither means
anything when the failing command is `helm template`, which is deterministic,
and the fix is a values key the chart renamed. The hard rules differ too — one
forbids `t.Skip`, the other forbids changing a dashboard `uid`, because that
orphans a Grafana database row no API can remove. A single document covering
both would be mostly irrelevant to whichever case was live.

The value is validated against `^[a-z0-9][a-z0-9-]{0,63}$` and the resulting
URL is checked for a 200 before any session opens — an unvalidated name here
would be a path traversal that redirects the agent's instructions, and a
typo would hand it a 404 page to follow.

| | |
|---|---|
| Role | `arn:aws:iam::635166557291:role/gh-devin-handoff` |
| Key | `/awusoh02/apps/devin/api-key` (SecureString, `us-east-2`) |
| Org id | `/awusoh02/apps/devin/org-id` (String) |

The session API is `POST /v3/organizations/{org_id}/sessions`. A `cog_`
service-user key authorises **only** the org-scoped v3 routes: every `/v1/*`
endpoint answers `403 {"detail":"Unauthorized"}` for one, whichever endpoint it
is, so a 403 there is not a permissions problem to chase. The org id is on the
**Settings → Devin API** page in app.devin.ai, which is also where service
users and their keys are created.

The v3 schema has **no `idempotent` field** and **no `branch` field**. So the
per-head-SHA marker comment and the `sha-<head>` session tag are what stand
between a persistently red PR and one session per CI run, and the branch is
named in the prompt instead.

### Labels

Created in a repo on first use:

| Label | Meaning |
|---|---|
| `devin-in-progress` | a session is working on this PR |
| `devin-assisted` | fixed by a session |
| `devin-no-fix` | the failure is not caused by this update (pre-existing, flaky, or upstream) |
| `devin-failed` | caused by the update, but the session could not fix it |
| `devin-hold` | never hand this PR to Devin (set by hand) |

### This repo is public, so anyone can call the gate

That is fine, and deliberate — the `gate` job is generic and anyone is welcome
to it. What they cannot do is reach the Devin side, and it is worth being
precise about why, because one condition carries all of it.

A stranger calling `uses: tsarna/ci-shared/.github/workflows/ci-gate.yml@…`
produces an OIDC token whose **`job_workflow_ref` matches ours** — they are
running our file, so that condition cannot distinguish them. The only thing
that does is the `sub` condition, `repo:tsarna@630146/*` / `repo:tsarna/*`.
That makes it load-bearing: the two conditions are not redundant belt and
braces, they each stop a different attacker, and loosening `sub` toward
`repo:*` would hand the Devin key to anyone who pasted our `uses:` line.

Nothing else is exposed. Reusable workflows run on the **caller's** runners, so
a stranger's calls cost us no Actions minutes; they cannot create Devin
sessions without the key; and they cannot write to this repository. The
handoff and preflight jobs additionally refuse to run outside
`github.repository_owner == 'tsarna'`, so a stranger gets a clean skip rather
than a confusing `AccessDenied`, and cannot accidentally build a dependency on
our Devin pipeline.

## Turning it off

Per PR: add `devin-hold`. Per repo: `with: {handoff: false}`. Everywhere at
once: revoke the role's policy, or delete the SSM parameter — that is the only
real kill switch, and it stops new sessions only. **There is no kill switch for
a session already running**; stop that one in the Devin app.

Both markers are read only from trusted authors. A `<!-- devin-ci-fix sha=… -->`
counts only when `github-actions[bot]` or a maintainer wrote it, and a
`<!-- slack: … -->` only when Devin or a maintainer did. Anyone else who can
comment can neither suppress a handoff nor put words in the channel.

Note what that does and does not rest on. `renovate_bot` and `devin_bot` are
inputs, so the allowlist is chosen by whoever wrote the calling workflow — not
by this repository. For our own repos that is the same person; for a fork PR it
would be the contributor, which is why both credential-bearing jobs require the
PR's head to be in the same repository. Treat those two inputs as part of the
caller's trust boundary, and keep the same-repo check on any third job added
here.

### Withdrawing a version

**A fix to either workflow file is not retroactive, and merging it withdraws
nothing.** The trust policy accepts any `v*` tag and any branch-reachable
commit, and a tag is immutable, so the flawed text stays callable at its old
ref forever. Narrowing the policy to the supported refs would mean an IAM edit
on every release, racing the Renovate bumps that move the callers' hash pins.

So the revocation lever is the **SSM parameter name**. The grants name
parameters exactly rather than by prefix, precisely so that bumping a name in
IAM and in the current workflow leaves every older version reading something it
cannot read. `devin-notify` already treats an unreadable webhook as `no Slack
webhook configured; skipping notice`, so a withdrawn version degrades to a
logged no-op rather than a red check on somebody's PR. First use was
`automation-webhook` → `automation-webhook-2`, to withdraw the pre-v1.3
`devin-notify.yml`.

Two things this does not do. It does not rotate the credential — do that in
Slack separately if the old URL should stop working outright. And it does not
reach `ci-gate.yml`'s session path, which has never needed it: the same-repo
check is present in every version of that file.

The `devin` environment is **not** an approval gate. It exists to put
`:environment:devin` in the OIDC subject, which is what the role's trust policy
matches on; it carries no protection rules, and the calling repositories do not
declare it at all. Nothing in this pipeline waits for a human. Required
reviewers on the `devin` environment here is the one lever that would change
that, at the cost of the automation no longer being automatic.
