# Azure DevOps to GHEC with Data Residency: Delivery Plan

The idea is to move from Azure DevOps Services to GitHub Enterprise Cloud with data
residency in manageable stages, using **Enterprise Live Migrations (ELM)** for repositories.
We do not need to move repositories, pipelines and every other ADO service together.

Teams can move their code first, keep using Azure Pipelines or Boards, and tackle the
rest when it makes sense for them. The important part is keeping track of what has moved,
what still depends on ADO and where to pick things up next.

This is the delivery plan. Commands and configuration are in the separate
[technical runbook](./ado-to-ghec-data-residency-migration-plan.md).

## 1. Get a clear picture of what we have

Start with the actual ADO estate rather than assuming every project needs the same move.

- List repositories, active teams, important branches, PR history, large files and
  shared libraries. Separate active code from abandoned, duplicate or archive-only repos.
- Look beyond the primary build pipeline. Include release pipelines, shared templates,
  package feeds, service connections, scheduled jobs and repositories used by other teams.
- Include Boards, Test Plans, wikis, attachments, dashboards and integrations. These
  should not disappear from the plan just because the first move is repositories only.
- Look at real permissions: direct access, inherited groups, administrative rights,
  branch restrictions, contractors and service accounts.
- Note sensitive data, retention needs and any records that must remain available.
  Inventory secret names and dependencies, not secret values.

For each item, decide whether to move it, keep it connected to ADO, replace it, archive it
or retire it. Flag Azure DevOps Server and TFVC separately; they need preparation before
joining this Services-based migration.

## 2. Prepare the GitHub home

Set up the destination early so teams can try the real environment before moving code.

- Confirm the GHE.com enterprise, residency region, subscription and naming approach.
- Decide how repositories will be grouped into GitHub organizations. An ADO project
  does not automatically need its own GitHub organization.
- Plan private visibility, repository naming, security defaults, audit logging and the
  tools developers will use.
- Check network access for migration agents, builds, package downloads and deployments.
  Include the Linux ELM agent and enough capacity to keep migrations running.
- Check which integrations and features work on GHE.com. Do not assume everything
  supported on GitHub.com behaves the same way.
- Include storage, licenses, build capacity, support and temporary ADO/GitHub overlap
  in the cost picture.

Residency also needs a look at runners, logs, backups and third-party apps. Choosing a
repository region alone does not settle the location of every data flow.

## 3. Sort out users, groups and permissions

Use the move to simplify access rather than copying the mess into a new platform.

- Connect the enterprise-managed user setup to Entra and work through employees,
  contractors, service identities and people who have already left.
- Map ADO identities to the right managed accounts. Similar names or email addresses
  are useful clues, but should not be the only basis for a match.
- Review each source group and decide whether to keep, merge, split or retire it.
  A broad project-administrator group is usually worth breaking down by actual duties.
- Build around Entra security groups, GitHub teams and repository roles. Keep day-to-day
  contribution separate from repository administration and enterprise administration.
- Review direct grants and inherited access together. A lower team role does not cancel
  higher access from another route, and ADO denies need a deliberate redesign.
- Try the access model with a few real users, including someone who should not have access.
  Check what happens when someone joins, changes teams or leaves.

Treat historical PR/comment attribution separately from current access. We may want to
preserve someone's contribution history without giving them access to the new repository.

## 4. Get repositories ready for the move

Work through awkward repositories before putting them into a busy migration window.

- Identify large histories, Git LFS content, unusual refs, submodules, signed tags and
  repositories with dependencies on each other.
- Review branch policies, required reviewers, build checks and bypass permissions.
  Note what needs adjustment rather than assuming the target controls will be identical.
- Understand which PR history ELM can bring across and what needs to stay available
  elsewhere, especially unsupported historical cases.
- Find old repository URLs in templates, scripts, documentation, package consumers and
  developer tooling.
- Keep recoverable source copies and required metadata. Any history cleanup needs care,
  because it can change commit IDs, signatures and links used by other systems.
- Rehearse in a controlled destination and work through interruption, restart and
  recovery scenarios before using the same approach on important repositories.

Use that rehearsal to get realistic timings and identify manual steps. Avoid booking a
large wave based only on repository count.

## 5. Start with a repository pilot

Pick a small but useful mix of repositories, not just the easiest or least-used ones.
Include active development, PR history, branch protection, a build/release dependency
and examples of larger history or LFS where those exist.

Walk through the full experience: initial copy, ongoing synchronization, the short
source read-only period, final checks and developers starting work from GitHub.
Keep an eye on how much coordination the move actually needs.

Use the pilot to find practical friction: confusing account setup, unexpected access,
broken links, inactive build checks, missing dependencies or developer-tool changes.
Update the sequence and team guidance before repeating it more widely.

## 6. Move repositories in sensible waves

Group repositories around dependencies and team availability. Shared templates, libraries
and submodules may need to move together or in a particular order.

- Start ELM synchronization while teams continue working in ADO. Keep GitHub from
  becoming a second place for normal writes or accidental deployments during this period.
- Keep batches small enough to handle sync issues, reviews and support without rushing.
  ELM has a bounded migration window; it is not a permanent mirroring service.
- Coordinate the cutover with normal release activity. Tell developers when source
  writes will pause and what to do with local work.
- Finish synchronization, compare the moved content, review permissions and reconnect
  the delivery paths before asking everyone to switch.
- Make GitHub the clear home for new work. Update remotes, links and team instructions,
  and leave the old source read-only rather than allowing both sides to drift.

If a repository needs more work, hold it back instead of pushing the whole batch through.
Keep a clear note of the current attempt and outstanding issues so the next session starts
from the real state, not from scratch.

## 7. Let teams move pipelines at their own pace

A repository move does not have to become an immediate CI/CD rewrite.

For teams staying on Azure Pipelines, plan the connection to the GHE.com repository,
including PR checks, shared templates, multi-repository builds and release dependencies.
ELM can help rewire supported pipelines, but that is not a conversion to GitHub Actions.

For teams moving to Actions, plan that as a separate piece of work:

- Review build and release behavior, including schedules, triggers, test reporting,
  artifacts, approvals and deployment rollback.
- Replace unsupported tasks and review shared templates rather than treating converted
  workflow files as finished.
- Plan runners, network access, environments, secrets, service identities and cloud
  authentication for the new setup.
- Run controlled comparisons without letting both platforms deploy the same release.
  Switch production delivery deliberately, then retire the old path when it is no longer needed.

Start this assessment alongside repository discovery. Pipeline conversion can happen
later, but the build and release path used after repository cutover cannot be left broken.

## 8. Work through the rest of ADO

Give the remaining services their own plan instead of assuming they move with Git.

- **Boards:** keep it connected or plan a separate work-item move. Think about fields,
  hierarchy, attachments, queries, reports and links back to code.
- **Tests:** decide what happens to test plans, cases, results and historical release
  evidence. Some records may be better retained than forced into a different tool.
- **Wikis and documentation:** include images, attachments, rendered navigation, old
  links and permissions, not just the repository behind the pages.
- **Packages and artifacts:** work through feeds, versions, upstreams, signatures,
  retention and every consumer that restores or publishes packages.
- **Apps and integrations:** update hooks, scanners, bots, analytics, notifications,
  deployment tools and anything still calling an old ADO URL.

Keeping some services in ADO long term is fine. Make that an explicit choice, including
the ongoing access, support and cost, rather than an unfinished migration nobody remembers.

## 9. Help teams settle in and keep track of progress

Stay close to the first teams after each move. Deal with login issues, unexpected
permissions, build failures, missing links and questions about the new workflow.
Keep short team guides for remotes, PRs, reviews, releases and getting help.

Maintain a simple record for each repository and its related work:

- Where it came from and where it lives now.
- What has already moved and when.
- Which pipeline, feed, board or integration still uses ADO.
- Any known issues, temporary arrangements and the people to contact.
- The last checked migration state and the next thing to do.

Before resuming paused work, check what changed in both platforms. Do not rerun a completed
move or overwrite new GitHub work just because an old checklist is incomplete.
Recovery after people have started writing in GitHub is different from stopping an
initial copy; do not assume changes can simply be synchronized back to ADO.

## 10. Wind down ADO gradually

Keep moved source repositories read-only and easy to trace back to their GitHub location
for the agreed retention period. Preserve records needed for audits, legal holds or
historical investigations.

Before removing a project, agent, service connection or license, check for remaining
pipeline runs, package consumers, scheduled jobs, Boards usage and external links.
Clean up temporary migration access and expired working copies, and hand routine support,
monitoring, backups and access reviews over to the normal platform teams.

The end state may be GitHub for everything, or GitHub for code with a few ADO services
still in use. The plan should reflect what teams actually need, rather than treating
deleting ADO as the goal.
