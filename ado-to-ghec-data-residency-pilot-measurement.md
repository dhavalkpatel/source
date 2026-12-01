# Measuring the Pilot Migration

A short way to tell whether the pilot worked. Fill in one scorecard per repo, roll
them up, then decide. Commands are in the
[technical runbook](./ado-to-ghec-data-residency-migration-plan.md); full pass
conditions are in the
[pilot success criteria](./ado-to-ghec-data-residency-migration-plan.md#repository-pilot-success-criteria).
Agree the targets below before the pilot starts and do not change them after.

## 1. Before you start

- Pick 5-10 repos from at least 2 teams, mixing small, large, LFS and busy-PR repos.
- Per repo, record from ADO: `git ls-remote` output (all refs and SHAs), repo size, LFS
  object count, PR counts (open / completed / abandoned), branch policies, who has access.
- Keep one timeline log and write timestamps as things happen.
- Check the self-hosted Linux agent is online; it must stay up through sync and cutover.

## 2. What to measure

**Git and LFS:** after cutover, save the same `git ls-remote` and LFS count from GitHub
and diff against the "before" record. Same list = done. No deeper verification.

**Terms.** A *validate-only* run checks the repo against ELM limits without copying
anything. If it passes, you `resume` it into the real migration within 24h, otherwise
it expires and you validate again. *Days from start to cutover* is the time a full
migration spends syncing before you cut over; ELM cancels it at 21 days and pausing
does not extend that. A *failed* run stopped with an error; a *suspended* run was
paused (by you or by ELM) and needs a resume or a fix.

**ELM run** (from `az devops migrations` status and the timeline log; "done" means
stage `Migrated`, since `Succeeded` can describe a single phase):

| Measure | Target |
|---|---|
| Validate-only run | Passes with no failures; each failure fixed and re-run (400 MB file, 2 GB push, 255-byte ref name) |
| Validate-only run promoted within 24h | Yes (`resume`) |
| Time in each stage and queue wait between repos | Record, for wave sizing |
| Days from start to cutover | 7 days or less (ELM hard limit is 21) |
| Runs that end `Failed` or `Suspended` | 0 unexplained; keep the error text |
| Failures accepted at review (`--accept-failures`) | 0, or each justified |
| Abandon with `--remove-read-only` rehearsed once | Source write restored |
| Target repo private, correct name, in the residency region | Yes |

**Cutover window** = the time developers cannot push, from the moment the ADO source
goes read-only until the repo is usable on GitHub.

| Measure | Target |
|---|---|
| Source read-only time | 30 min or less |
| Time until developers can push to GitHub | 60 min or less |

**What ELM does not give you for free** (the docs say what ELM migrates and what it
does not; these are the items you must confirm or handle yourself. See
[what ELM migrates and its limits](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/overview?view=azure-devops),
[post-migration steps](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/post-migration?view=azure-devops),
[pipeline rewiring](https://learn.microsoft.com/en-us/cli/azure/devops/migrations/pipelines?view=azure-cli-latest),
[IdP team sync](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/managing-team-memberships-with-identity-provider-groups)
and [ELM concepts on GitHub](https://docs.github.com/en/enterprise-cloud@latest/migrations/elm/about-live-migrations)):

| Area | Measure | Target |
|---|---|---|
| PRs | Counts per state match; open PRs and ~10 samples per category keep title, author, comments, links | No gaps |
| Access | Each role can do what it should; people who should not get in cannot | All pass |
| Rulesets | Converted policies block direct push, require review and checks | Match intent |
| CI | Retained Azure Pipelines run is green from the new repo (`--pipelines-verified` set) | Green |
| Developers | Can clone, push, open and merge a PR without help | Most on day 1 |
| Support | Pilot tickets by severity | 0 critical/high open |
| Hypercare | Business days with no unresolved critical/high defect | 5 |
| Effort | Engineer hours per repo | Record, for wave sizing |

## 3. Per-repo scorecard

```
Repo:                      Team:            Size/LFS/PRs:
Migration start:           Cutover done:    Hypercare ended:

Git refs + LFS before=after  [ pass / fail ]  notes:
ELM validate-only clean      [ pass / fail ]  fixes needed:
ELM final stage = Migrated   [ yes / no ]     days to cutover:
Read-only (min):             Can push on GitHub after (min):
PR reconciliation            [ pass / fail ]
Access (allow + deny)        [ pass / fail ]
Rulesets work                [ pass / fail ]
Pipeline run green           [ pass / fail / n/a ]
Open defects (crit/high):    Dev feedback (1-5):

Overall: [ green / amber / red ]   Blocker, if any:
```

**Red** = Git diff, access or PR failure. **Amber** = a missed time target or a fixable
defect. **Green** = everything else.

## 4. Developer survey (2 minutes)

Scale 1-5: (1) getting access was easy, (2) clone and push worked, (3) my PRs and
history look complete, (4) builds behaved as before. Free text: what confused or
blocked you?

## 5. Roll-up and decision

| Item | Result |
|---|---|
| Repos migrated / planned | |
| Green / amber / red | |
| Validation failures by type; failed or suspended runs | |
| Median and longest read-only / push-blocked time | |
| Open critical/high defects | |
| Average dev score | |
| Engineer hours per repo | |
| Top 3 issues and fixes | |

- **Proceed to waves:** no red repos, hypercare clean, times within target (or the
  overrun is understood and fixed).
- **Fix and retest:** any red, repeated amber, or ELM failures not yet understood.
- **Stop and rethink:** unexplained Git diff, or access that cannot be made correct.

Record the decision and date, then use the measured timings and effort to size wave 1.
