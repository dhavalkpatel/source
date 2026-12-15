# Azure DevOps to GitHub Enterprise Cloud: Step-by-Step Migration

## Contents

- [Purpose and scope](#purpose-and-scope)
- [Who does what](#who-does-what)
- [Phase 1 - Obtain and verify the organization](#phase-1---obtain-and-verify-the-organization)
  - [Organization-wide policy baseline](#organization-wide-policy-baseline)
  - [Verify the organization at entity level](#verify-the-organization-at-entity-level)
  - [Inventory and classify the estate](#inventory-and-classify-the-estate)
  - [Prerequisites: clean up before migration](#prerequisites-clean-up-before-migration)
  - [Prepare people, teams and access](#prepare-people-teams-and-access)
  - [Option: owner-led access with read by default](#option-owner-led-access-with-read-by-default)
- [Phase 2 - Repository migration pilot](#phase-2---repository-migration-pilot)
  - [Repository migration agent](#repository-migration-agent)
  - [Prepare repositories and the pilot](#prepare-repositories-and-the-pilot)
  - [Migrate a repository](#migrate-a-repository)
  - [Keep Azure Pipelines working](#keep-azure-pipelines-working)
  - [Pipelines with multiple repositories](#pipelines-with-multiple-repositories)
  - [Validate and sign off the pilot](#validate-and-sign-off-the-pilot)
- [Phase 3 - Standard repository migration](#phase-3---standard-repository-migration)
- [Phase 4 - Pipeline migration](#phase-4---pipeline-migration)
  - [Runners for builds and deployments](#runners-for-builds-and-deployments)
  - [GitHub Actions runners on OpenShift](#set-up-github-actions-runners-on-openshift)
  - [Migrate pipelines to GitHub Actions](#migrate-pipelines-to-github-actions)
- [Risks and mitigations](#risks-and-mitigations)
- [Close out and hand over](#close-out-and-hand-over)
- [Further detail](#further-detail)

## Purpose and scope

This guide brings together the work to move from Azure DevOps (ADO) Services to
GitHub Enterprise Cloud with data residency (GHE.com). It covers repositories,
people and roles, runners, pipelines, testing and cutover.

The proposed approach is to **move repositories first**, while keeping Azure
Pipelines and Azure Boards connected where needed. Teams can then move pipelines
to GitHub Actions when their runners, workflows and release controls are ready.
Boards and other ADO services are separate decisions, not automatic migrations.

Use Enterprise Live Migrations (ELM) for the repository pilot, subject to
confirming its current support, permissions and behavior in the target enterprise.
ADO Server and TFVC need a separate preparation plan.

## Who does what

Responsibilities cover planning and communication; organization and access
governance; migration and cutover; runner and pipeline setup; security and residency;
and application testing and sign-off.

**Roles and named owners are yet to be decided.** Agree them, including backups,
before the pilot. Business ownership does not automatically grant GitHub
administrative access.

## Phase 1 - Obtain and verify the organization

Group provides the target organization within the approved GHE.com enterprise.
The entity verifies it is usable and governed correctly before the pilot.

1. Confirm the Group GHE.com enterprise, approved residency region and target
   organization. Agree organization and repository naming with Group and application
   owners; an ADO project does not automatically become a GitHub organization.
2. Confirm which policies Group owns and which settings the entity or repository owner
   can manage. Agree the change and exception process.
3. Confirm the identity model, licensing, support arrangements and approved apps.
4. Review where code, runner workspaces, build logs, artifacts, packages, backups and
   third-party integrations are stored or processed. Repository residency alone does
   not establish residency for every data flow.
5. Agree the pilot scope, measures, sign-off owners, retention and recovery approach.

### Organization-wide policy baseline

Before the pilot, the GitHub platform team should agree the following baseline with
Group and security:

| Area | Policies to agree |
|---|---|
| Repositories | Who can create, delete or transfer repositories, and which visibility settings are allowed. Set the organization base permission to **none** to protect private repositories. |
| Access | Approved teams and roles, external collaborators, privileged access and regular access reviews. |
| Code protection | Organization rulesets for required reviews, status checks and protected branches, with controlled exceptions. |
| Actions and runners | Allowed actions, runner groups, repository access to runners and workflow permissions. |
| Security | Approved apps and tokens, secret scanning, push protection and audit logging, where available. |
| Connectivity and residency | Network restrictions and approved locations for runner data, logs and artifacts. |

Confirm which controls Group already enforces at enterprise level and which the
organization is permitted to manage. Verify availability on the target GHE.com
enterprise and apply only approved, delegated settings. An organization ruleset
protects a repository only when its targets match; repository-specific visibility
and grants still need to be applied and checked after ELM creates the repository.

Test effective policies on pilot repositories, including private-access exceptions,
required checks and any temporary migration bypass. Remove and verify the bypass
after migration, before releasing users.

### Verify the organization at entity level

1. Confirm with Group the organization name and URL, enterprise and residency region,
   license allocation, ownership and delegated administrative permissions.
2. Verify entity users can sign in, approved identity groups and teams synchronize,
   and access requests and support routes work. Test an authorized and an unauthorized
   user, including the agreed contractor scenario.
3. Check effective inherited and organization policies, audit access, approved apps
   and network connectivity. Use a disposable test repository to verify visibility,
   team access, rules and a basic developer workflow.
4. Record gaps, owners and approvals; agree remediation with Group. Do not treat
   documentation or successful provisioning alone as proof that controls work.

### Inventory and classify the estate

For each application and repository, record:

- ADO organization, project and repository; target GitHub organization and name;
  business and technical owners; and active, dormant or obsolete status.
- Branches, tags, Git LFS, submodules, open and historical pull requests, repository
  size, branch policies and related repositories.
- Pipelines and release definitions, templates, schedules, agents, package feeds,
  service connections, deployment environments and external integrations.
- Current users, groups, inherited permissions, contractors and service accounts.
- Boards, test plans, wikis, audit evidence and retention or legal requirements.

Inventory secret **names and dependencies**, never their values. Review history for
secrets and sensitive data before migration. Decide what to **move, retain in ADO,
replace, archive or retire**, and record dependencies and owners for each decision.

#### Prerequisites: clean up before migration

Complete this review for each pilot or wave before scheduling its migration:

1. Ask repository and pipeline owners to identify unused, duplicate or obsolete
   repositories and pipelines. Do not assume infrequently used items are obsolete;
   check scheduled releases, shared templates and downstream consumers.
2. With owner approval, archive items that must be retained but are no longer active.
   Use the approved retention method: for example, keep a repository read-only or
   disabled in ADO, and preserve pipeline definitions and required run history before
   disabling unused pipelines and their triggers.
3. Check legal holds, audit requirements and the ability to recover archived items.
   Record the owner, archive location, retention period and decision in the inventory.
   Do not delete repositories, pipelines or history as part of this cleanup.
4. Hold items with unknown ownership or dependencies for review. Confirm the remaining
   active repositories and pipelines, owners and dependencies are ready for the wave.

### Prepare people, teams and access

Use existing ADO permissions as evidence, not as a permission model to copy. Confirm
the enterprise identity setup and provision pilot users. For the proposed managed-user
setup, use approved Entra security groups linked to GitHub teams; confirm the actual
setup and ownership with Group.

| Need | Starting access |
|---|---|
| Read an approved private repository | Read through an approved team. |
| Contribute code | Write on the repositories needed; branch rules still apply. |
| Manage issues and pull requests without writing code | Triage where required. |
| Maintain repository settings | Maintain only where the duties require it. |
| Administer a repository | Admin as a named, reviewed exception. |
| Manage an organization or enterprise | Organization or enterprise owner for a small, approved group. |
| Run automation | A separately owned app or machine identity with minimum necessary access. |

#### Option: owner-led access with read by default

Subject to Group and security approval, eligible enterprise members can read
repositories classified as **internal**. The repository owner decides who needs
additional access:

| People | Access |
|---|---|
| Eligible enterprise members | Read the internal repository by default; they cannot change code without additional access. |
| Contributors selected by the owner | Write access to contribute code, subject to branch rules. |
| Maintainers selected by the owner | Maintain access where repository-management duties require it. |

The owner records and approves these choices; the authorized identity or platform
team applies them through the agreed group and team process. Being the owner does
not automatically grant GitHub Admin access.

Agree who counts as an eligible enterprise member, including contractors and guests.
For sensitive or unclassified repositories, keep visibility private and grant read
access only to approved people or teams. Keep the organization base permission at
**none** so private repositories are not exposed to all organization members.

Record each repository's owner, classification, approved visibility, teams, roles,
approvers and review date. Permissions are additive: another team, direct grant,
administrator role or app may give someone more access than expected.

Enterprise-wide read access for **internal** repositories is a proposal, not an
approved default. Internal is not public, but can expose code across the enterprise.
Keep sensitive or unclassified repositories **private**, and confirm ELM can create
them safely before migration. Agree any wider visibility with Group, security and the
information owner.

Prepare teams and the access matrix before migration. ELM creates the target
repository; apply and verify repository-specific grants and settings after final sync.
Test both allowed and denied access, including joiners, movers and leavers. Treat
historical contribution attribution separately from present-day access.

**Phase 1 exit:** Group and entity owners approve the organization, verified access
and policies, residency and outstanding exceptions. Phase 2 completes the migration
agent and repository-specific preparations before the pilot starts.

## Phase 2 - Repository migration pilot

Move a representative set of repositories using ELM while retaining Azure Pipelines
and Boards where needed. Rewiring those integrations is part of repository cutover;
conversion to GitHub Actions is a separate Phase 4 activity.

### Repository migration agent

ELM needs a dedicated, self-hosted **Linux Azure Pipelines agent**. The Azure platform
team should provide a restricted agent pool, approved credentials, disk capacity and
network access to ADO, GHE.com and the required Git LFS endpoints. Keep the agent
online throughout synchronization and cutover.

Confirm the supported ELM authentication and permissions for the actual tenant and
installed tooling before the pilot. The ELM agent is for repository migration; it is
not automatically a GitHub Actions runner.

**Before the pilot:** the ELM agent must work and every pilot pipeline must have a
tested execution path. OpenShift runners are needed only before switching an Actions
pipeline to them, not for a repository-only move that retains Azure Pipelines.

### Prepare repositories and the pilot

1. Select **5-10 repositories from at least two teams**, including active work,
   pull request history, protected branches, pipeline dependencies and larger or
   LFS repositories where relevant. Include a pipeline that uses shared templates
   and checks out multiple repositories.
2. Record source branches and tags, LFS information, PR counts and key policies.
   Identify supported ELM PR history and document exclusions or manual work.
3. Review dependencies, source URLs, shared templates and consumers. Arrange source
   backups and access to required historical records.
4. Confirm the target name is available. **Do not pre-create the repository:** ELM
   creates it. Rehearse safe initial visibility and applicable rules on the target.
5. Translate the intent of branch policies into GitHub rules and reviews. Check
   inherited rules and any ELM-created rules together; approve and later remove
   any necessary migration bypass.
6. Agree the freeze window, developer communications, evidence, recovery owner and
   what will prevent release. Establish a baseline for time, access, builds and
   data checks before starting.

### Migrate a repository

1. Run ELM's validation and resolve blockers. Start the migration using the supported
   process and monitor the initial copy and ongoing synchronization.
2. Developers continue normal work in ADO while syncing. Restrict normal writes and
   deployments on the GitHub target so it does not become a second source of truth.
3. Prepare retained pipeline and Boards connections in parallel, and test the
   supported GHE.com authentication, network paths and integrations.
4. At the agreed window, notify the team, pause conflicting releases and make the
   ADO source read-only. Capture the final source baseline and complete cutover.
5. Confirm ELM reports the repository as migrated. Compare source and target
   branches and tags, check LFS and dependencies, and reconcile expected PRs and
   approved exclusions.
6. Apply approved visibility, team grants and repository settings. Verify branch
   rules, required reviews and checks; remove temporary bypasses.
7. Test the build path and developer access before releasing normal GitHub writes.
   Keep ADO read-only and clearly communicate that GitHub is now authoritative.

Do not accept unexplained missing data, unintended access or a broken critical build
to complete a wave. If cutover fails, follow the rehearsed recovery process. Once
people have written to GitHub, preserve changes on both sides and agree explicit
reconciliation; do not assume reverse synchronization is available.

### Keep Azure Pipelines working

For each pipeline staying in ADO:

1. Confirm the supported GHE.com connection, app or authentication method with
   the enterprise and Azure platform teams. Test it on the actual tenant rather than
   assuming GitHub.com integration works identically.
2. Reconnect the pipeline to the GitHub repository. Check shared templates,
   multi-repository checkout, triggers, schedules, artifacts and service connections.
   ELM may assist with supported rewiring; rewiring is **not** conversion to Actions.
3. Test PR triggers and status checks, checkout and any approved push-back using the
   required agent types. Test Microsoft-hosted agents separately; if they cannot reach
   GHE.com, agree a supported self-hosted alternative or hold the cutover.
4. Verify release approvals and run a controlled build and deployment test. Avoid
   duplicate production triggers or deployments during the transition.
5. Where Boards remains in ADO, verify the supported connection and a work-item link
   from a GitHub pull request.

#### Pipelines with multiple repositories

A pipeline may also check out shared templates, test code or other repositories.
ELM supports mappings from ADO repositories to their GitHub targets, but do not assume
it discovers or updates every reference inside YAML, scripts or templates.

1. Inventory all repository resources, templates and checkout steps, including branch
   or tag references and dependencies used by shared templates.
2. Decide which dependencies move to GitHub and which temporarily remain in ADO.
   Coordinate their migration order and confirm each required target is ready.
3. Choose automatic discovery or select pipeline definitions for ELM rewiring.
   Review the full inventory: discovery may miss pipelines that use a repository
   only as a resource, template or checkout.
4. Provide source-to-target mappings for migrated dependencies. Review and update
   references that ELM does not handle, and authorize access to both ADO and GitHub
   repositories as required.
5. Test template resolution, every checkout, PR triggers and the complete build.
   Keep the old pipeline available until the new path is verified, without allowing
   duplicate production deployments.

### Validate and sign off the pilot

Agree scorecard targets before the pilot. For each repository, check:

- The destination, residency and visibility are approved; access is correct.
- Branches and tags match the frozen source; LFS, dependencies and expected PR
  history are verified, with no unexplained omissions.
- Non-admin users can perform approved work and are denied inappropriate access;
  reviews, branch rules and required checks work.
- Retained Azure Pipelines build and report status; approved release and rollback
  paths work without duplicate deployments.
- Developers can clone, create and review a PR, and find help. Record interruption,
  defects, effort and recovery evidence.

Capture results and feedback in the [pilot scorecard](./ado-to-ghec-data-residency-pilot-measurement.md).
Resolve critical issues and complete the agreed observation period before Group,
security, platform and application owners make the go/no-go decision.

**Phase 2 exit:** pilot evidence and sign-offs are accepted, and the migration
approach is updated before scaling. Fix and retest failed criteria.

## Phase 3 - Standard repository migration

1. Group approved repositories into small waves by dependency, risk and team
   availability; schedule shared repositories and consumers in a suitable order.
2. Complete cleanup, ownership, access, source baselines and readiness checks for
   each wave. Notify teams and agree cutover and recovery windows.
3. Repeat the pilot's ELM synchronization, cutover, pipeline rewiring, verification
   and sign-off process for each repository. Keep Azure Pipelines and Boards working
   where they are retained.
4. Record the new location, remaining ADO dependencies, exceptions and contacts.
   Hold back repositories that fail checks; do not force the entire wave through.
5. Support each team through the agreed observation period and use measured results
   to adjust later waves.

**Phase 3 exit:** each in-scope repository is signed off or has an approved exception
and owner. ADO sources remain read-only for the agreed retention period.

## Phase 4 - Pipeline migration

Move selected Azure Pipelines to GitHub Actions separately, once their application,
runner service and release controls are ready. Teams may retain Azure Pipelines by
agreement; record the remaining dependency and its owner.

### Runners for builds and deployments

Inventory the existing Azure Pipelines agents by operating system, tools, network
access, capacity and the pipelines they serve. Choose an option per workload:

| Option | Approach | When to consider it |
|---|---|---|
| **1. Same as ADO** | Keep Azure Pipelines and its existing agents, or reuse suitable agent infrastructure for a separately installed GitHub Actions runner. | Lowest-change transition for workloads that need the current tools or network access. Existing machines still need maintenance and security review. |
| **2. Improved runner service** | Use GitHub-hosted runners where approved and available, or create an autoscaling, preferably ephemeral self-hosted runner service on suitable infrastructure. | Reduce persistent machine maintenance or improve scaling and isolation. Check residency, networking, costs, operating-system needs and service availability first. |
| **3. OpenShift containers** | Create container-based, self-hosted GitHub Actions runners on OpenShift, potentially using ARC and ephemeral runner scale sets. | Linux container workloads that benefit from an existing approved OpenShift platform. Requires cluster capacity, security and operational support. |

An Azure Pipelines agent is not a GitHub Actions runner; migrating a repository or
converting a pipeline does not transfer or register the agent. Do not remove the old
agent until all pipelines using it have moved or been retired. Check Windows, macOS,
special hardware and other non-Linux requirements separately; Linux OpenShift containers
are not a replacement for every workload.

For **option 1**, test the existing ADO pipeline and agent against the new GHE.com
repository. If moving the pipeline to Actions, provision and register a separate
GitHub Actions runner on suitable infrastructure; review isolation, capacity and
credentials before sharing a host.

For **option 2**, confirm the selected hosted runner or self-hosted design is supported
for the GHE.com enterprise and meets data-residency and network requirements. Agree
the runner image, tools, scaling limits, access, monitoring and support owner; test
representative builds and deployments before switching.

For **all options**, record the chosen execution path and owner for each pipeline,
and test access to repositories, packages, artifacts and deployment targets. Keep
production deployment authority on only one pipeline during migration.

### Set up GitHub Actions runners on OpenShift

The OpenShift and GitHub platform teams should:

1. Agree workload placement and residency, ownership, supported OpenShift version,
   capacity, availability, patching and the cost of the new runner service.
2. Evaluate **Actions Runner Controller (ARC)** and ephemeral runner scale sets for
   container-based Linux jobs. Confirm GitHub and Red Hat support for the selected
   OpenShift, ARC, image and security configuration; do not assume default Kubernetes
   settings work unchanged on OpenShift.
3. Prepare approved namespaces, runner groups and repository access. Separate workloads
   by trust level and limit who can submit jobs to runners that can reach sensitive
   systems. Prefer short-lived runners and clean workspaces between jobs.
4. Build and maintain approved runner images with the required tools, certificates
   and dependencies. Test OpenShift security constraints, non-root execution and
   permitted container build or service-container requirements with the platform
   and security teams; do not weaken cluster security as a shortcut.
5. Configure approved outbound access to the actual GHE.com endpoints, source
   repositories, registries, package feeds and deployment targets. Agree proxy,
   allow-list, DNS and certificate requirements.
6. Set up a scoped GitHub app or other supported runner authentication, secret
   management, credential rotation, log handling, monitoring, scaling limits and
   a named support owner. Do not embed credentials in images or workflow files.
7. Test a representative build, artifact transfer and controlled deployment, including
   runner cleanup, scaling, failure recovery and access restrictions.

### Migrate pipelines to GitHub Actions

Plan this separately for each application or pipeline group:

1. **Assess:** document existing build and release behavior, including triggers,
   shared templates, dependencies, approvals, environments, artifacts and rollback.
2. **Choose runners:** match OS, tooling, capacity and network needs to the approved
   runner service, including OpenShift where suitable.
3. **Convert:** evaluate GitHub Actions Importer for supported ADO pipelines and
   releases. Confirm GHE.com compatibility and limitations for the chosen version.
   Treat generated workflows as a starting point, not a finished migration; replace
   unsupported tasks and review reusable workflows and integrations manually.
4. **Configure:** set up scoped secrets and variables, service identities, approved
   cloud authentication, environments, deployment approvals and required checks.
   Recreate necessary configuration securely; do not copy secret values into code.
5. **Compare:** run representative builds and tests alongside the old pipeline.
   Compare results, artifacts and release behavior without allowing both systems
   to deploy the same production release.
6. **Switch:** agree a release window, make Actions the single deployment authority,
   test the controlled deployment and rollback path, and obtain pipeline-owner approval.
7. **Retire:** disable the old pipeline only after sign-off and the agreed observation
   period. Remove old agents, connections and credentials only after checking for
   other consumers and retention requirements.

**Phase 4 exit:** each selected pipeline has a tested runner, build and release path,
an owner and sign-off; retained Azure Pipelines have an explicit support plan.

## Risks and mitigations

| Phase | Risk | Mitigation |
|---|---|---|
| 1 | Group organization, permissions or policy decisions are delayed. | Agree owners and dates early; verify delegated access and escalate gaps before the pilot. |
| 1 | Incorrect access or residency exposes data. | Keep unclassified repositories private; test effective permissions and review all relevant data flows with security. |
| 2 | Missing Git, LFS or PR data; unexpected ELM behavior. | Rehearse on representative repositories, compare baselines and reconcile PRs; stop and investigate unexplained gaps. |
| 2 | Azure Pipelines cannot connect to GHE.com or a required agent. | Test connections and agent types early; agree a supported fallback or hold cutover. |
| 2-3 | Failed cutover or dual writes cause data loss. | Agree a freeze and recovery plan, keep one source of truth, and reconcile explicitly if GitHub writes have started. |
| 3 | Shared repositories, templates or consumers break across waves. | Inventory dependencies, coordinate migration order, map repositories and test every checkout. |
| 4 | Runner capacity, compatibility or residency is inadequate. | Test the chosen runner option, network, isolation and capacity before switching; retain the old path until sign-off. |
| 4 | Converted pipelines miss controls or deploy twice. | Review importer output, compare builds and approvals, and keep a single production deployment authority. |

Track each applicable risk with an owner, status and escalation route; review it
before each phase or wave.

## Close out and hand over

1. Keep ADO repositories read-only for the approved retention period and record their
   new GitHub locations.
2. Decide separately whether Boards, test plans, wikis, packages and integrations
   stay in ADO, move, or retire. Record the owner and ongoing cost of retained services.
3. Remove temporary migration access and expired working copies; review application
   credentials and confirm ongoing access reviews.
4. Hand over runner operations, monitoring, backups, incident support and documentation.
5. Before removing ADO projects, agents, service connections or licenses, verify that
   no remaining pipeline, package consumer, scheduled job, integration or retention
   obligation depends on them.

## Further detail

- [Delivery plan](./ado-to-ghec-data-residency-delivery-plan.md)
- [Roles and access proposal](./ado-to-ghec-data-residency-roles.md)
- [Pilot measurement](./ado-to-ghec-data-residency-pilot-measurement.md)
- [Technical migration plan](./ado-to-ghec-data-residency-migration-plan.md)
- [Delivery backlog](./ado-to-ghec-data-residency-backlog.md)
- [GitHub Actions Importer for Azure DevOps](https://docs.github.com/actions/migrating-to-github-actions/automated-migrations/migrating-from-azure-devops-with-github-actions-importer)
- [Red Hat guidance for ARC on OpenShift](https://developers.redhat.com/articles/2025/02/17/how-securely-deploy-github-arc-openshift)
