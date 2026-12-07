# Azure DevOps to GHEC with Data Residency: Technical Migration Plan

**High-level technical plan for the pilot - work in progress.**

Scope: Azure DevOps **Services Git** repositories to an approved GHE.com enterprise.
Server/TFVC conversion is a separate prerequisite. **Phase 1 is repository migration**:
move code, branches, tags and supported PR history; retain Azure Pipelines for builds
and Azure Boards as the work-item system of record. Pipeline rewiring and Boards links
are integration work required for a working repository cutover, not pipeline conversion
or a Boards migration. Consider Terraform policy as code for target governance.
GitHub Actions conversion and ADO decommissioning are later decisions.

The target is a UK organization within the Group GHE.com enterprise (Proxima).
For each pilot repository, record the source ADO organization/project/repository,
owner, critical dependencies, target GHE.com organization/name and classification.
The ADO project has no direct GitHub equivalent; do not assume one project must become
a team or one ADO organization must become one GitHub organization. Agree naming,
ownership and shared-repository access with Group and application owners. A project
prefix in the repository name is one option, subject to collision and length checks;
it is not an approved naming standard.

This runbook covers the repository pilot only. Run stages 0-7 in rehearsal and
for the pilot; stage 8 covers recovery and pilot closure. Commands are templates
for an approved change, not an unattended
script. No commands in this document have been run against the production estate.

**Current readiness:** Terraform policy as code and the target user access model
have **not yet been created**. Consider the governance approach and agree the
applicable controls and access with Group and entity owners. Repository-specific
settings and grants can only be applied after ELM creates the target repository.

| Responsibility | Phase 1 owner |
|---|---|
| Enterprise and governance | Group/GitHub platform: organizations, policies, identity and approved app access. |
| ADO and connectivity | Azure platform: Linux ELM agent, network, pipeline/Boards integration and service connections. |
| Execution and coordination | Migration engineer: validation, sync, cutover and evidence; programme lead: pilot scheduling, risks and communications. |
| Repository acceptance | Product or partner team: ownership, dependency checks, developer and CI tests, and sign-off; security/IAM reviews access and exceptions. |

## Stage 0 - Operator setup and execution inputs

### Tools, authentication and isolation

Linux is required for the **ELM migration agent**, not the operator workstation:

| Component | Operating system requirement |
|---|---|
| Operator workstation running CLI and verification commands | **Windows** with PowerShell |
| Self-hosted Azure Pipelines agent executing ELM jobs | **Linux required**; Windows/macOS agents are unsupported |

The operator does not need a Linux workstation or WSL. Ask the platform team to
provide and maintain a separate approved Linux VM or other Linux host for the agent.
Windows alone, without a Linux agent, is a blocker for ELM.

On Windows, install approved Git for Windows (including Git Credential Manager),
Azure CLI **2.92.0+**, the `azure-devops` extension (Microsoft's prerequisite states
1.0.11+), and GitHub CLI; install Git LFS if LFS evidence is needed. The operator
examples below use **PowerShell 7**; no Bash, `jq` or WSL is required. The Linux
agent setup is separately labelled. Use approved encrypted storage and restricted
Windows ACLs for `WORK_ROOT`; record versions and verify installed command help.

**Authentication separation:** the generated `migrations create` CLI reference specifies
interactive GitHub **device flow** with no migration PAT or service connection, while
Microsoft's prerequisite and start guides describe PAT-based setup with differing scopes
and fields. These sources conflict. Before the pilot, verify the installed CLI help,
actual GHE.com authentication flow and required ELM app/permissions with Microsoft and
the enterprise owners; do not assume either approach works or union token scopes. If a
PAT is required for the selected supported flow, the credential owner stores it in the
approved secure location and applies the verified scopes and expiry. Entra SCIM and
retained Azure Pipelines have separate credentials; never use a GitHub.com target.

Use approved encrypted storage outside source repositories, one new directory per attempt.
Replace every example value before running. Keep subsequent blocks in the same PowerShell session;
on failure, stop and investigate rather than continuing to the next stage.

```powershell
$ErrorActionPreference = 'Stop'
function Invoke-Checked([scriptblock] $Command) {
    & $Command
    if ($LASTEXITCODE -ne 0) { throw "Command failed with exit code $LASTEXITCODE" }
}
$ADO_ORG = 'https://dev.azure.com/your-org'
$ADO_PROJECT = 'Payments'
$SOURCE_REPO = 'checkout'
$GHE_HOST = 'your-enterprise.ghe.com'
$TARGET_ORG = 'payments'
$TARGET_REPO = 'checkout'
$TARGET_URL = "https://$GHE_HOST/$TARGET_ORG/$TARGET_REPO"
$TENANT_ID = 'your-entra-tenant-guid'
$AGENT_POOL = 'elm-linux'
$WORK_ROOT = 'C:\Approved\Encrypted\Migration'
$RUN_ID = (Get-Date).ToUniversalTime().ToString('yyyyMMddTHHmmssfffZ')
$REPO_DIR = Join-Path $WORK_ROOT $TARGET_REPO
if (-not (Test-Path -LiteralPath $WORK_ROOT -PathType Container)) {
    throw 'Create and secure WORK_ROOT before starting.'
}
if (-not (Test-Path -LiteralPath $REPO_DIR)) {
    New-Item -ItemType Directory -Path $REPO_DIR | Out-Null
}
$WORKDIR = Join-Path $REPO_DIR $RUN_ID
New-Item -ItemType Directory -Path $WORKDIR | Out-Null
$EVIDENCE = Join-Path $WORKDIR 'evidence'
New-Item -ItemType Directory -Path $EVIDENCE | Out-Null

Invoke-Checked { az login --tenant $TENANT_ID --allow-no-subscriptions } | Out-Null
Invoke-Checked { gh auth login --hostname $GHE_HOST --web --git-protocol https }
Invoke-Checked { gh auth setup-git --hostname $GHE_HOST }
Invoke-Checked { az version } | Set-Content -Encoding utf8 "$EVIDENCE/az-version.json"
Invoke-Checked { az extension show --name azure-devops } | Set-Content -Encoding utf8 "$EVIDENCE/ado-extension.json"
Invoke-Checked { git --version } | Set-Content -Encoding utf8 "$EVIDENCE/git-version.txt"
Invoke-Checked { gh --version } | Set-Content -Encoding utf8 "$EVIDENCE/gh-version.txt"
Invoke-Checked { az devops migrations create --help } | Set-Content -Encoding utf8 "$EVIDENCE/elm-create-help.txt"
Invoke-Checked { gh api --hostname $GHE_HOST user } | Set-Content -Encoding utf8 "$EVIDENCE/operator.json"
```

Configure approved ADO Git authentication separately, for example Git Credential Manager
with Entra. `az login` alone does not configure Git authentication. Check Git LFS
with `git lfs version` where applicable. Never embed credentials in URLs, enable
shell tracing around authentication, or put secrets in evidence.

**Gate:** approved region/host, toolchain, accounts, outage budget, operator permissions,
retention and recovery owner recorded. Data residency approval must include agents,
runners, archives, logs and external services, not only repository storage.

## Stage 1 - Discover dependencies and prepare source data

Resolve stable repository identity and capture the primary pipeline/policy inventory:

```powershell
Invoke-Checked { az repos show --org $ADO_ORG --project $ADO_PROJECT --repository $SOURCE_REPO --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/source-repo.json"
$source = Get-Content -Raw "$EVIDENCE/source-repo.json" | ConvertFrom-Json
$RID = $source.id
$SOURCE_URL = $source.remoteUrl
$PROJECT_ID = $source.project.id
if (-not $RID -or -not $SOURCE_URL -or -not $PROJECT_ID) {
    throw 'Source repository response is missing an ID, URL or project ID.'
}
Invoke-Checked { az repos policy list --org $ADO_ORG --project $ADO_PROJECT --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/project-policies.json"
Invoke-Checked { az pipelines list --org $ADO_ORG --project $ADO_PROJECT --repository $RID --repository-type tfsgit --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/primary-pipelines.json"
```

Primary-pipeline discovery misses resource/template/checkout dependencies. Search YAML,
Classic releases, shared templates and consumers for the source URL/GUID as well.

| Evidence to capture | Technical method / required interpretation |
|---|---|
| PRs, all states | `az repos pr list` with `--repository "$RID" --status all --top 200 --skip N`, explicit org/project and `--detect false`. Repeat N=0,200,... until a short page; retain every page and check duplicate IDs |
| PR detail/history | Per-PR metadata, reviewers, work-item links and REST `GET /{project}/_apis/git/repositories/{repoId}/pullRequests/{prId}/threads?api-version=7.1`; paginate where supported |
| Source ACLs | Git security namespace `2e9eb7ed-3c0a-47d4-87c1-0ffdd275fd87`; query `GET /_apis/accesscontrollists/{namespaceId}` with `api-version=7.1`, `includeExtendedInfo=true` and `recurse=true` |
| ACL scope and inheritance | Query `repoV2`, `repoV2/{projectId}` and `repoV2/{projectId}/{repoId}` separately; URL-encode tokens. Export namespace action definitions, branch ACLs, source descriptors and transitive memberships; do not infer effective rights from group names |
| Git/LFS/dependencies | Branches, tags, LFS use, submodule URLs and pinned commits; identify downstream clones and package consumers |
| Non-Git assets | YAML/Classic releases, environments, variable/secret names, secure-file references, service connections, Boards, tests, wikis, feeds, hooks/apps and reports; no secret values |

Current ELM validation checks include historical files over 400 MB, push packs over
2 GB and ref names over 255 bytes. Tool validation is authoritative for the tested version.
If remediation rewrites history, preserve the original, obtain approval and create a
new baseline **before** migration. A Git clone does not back up PRs, LFS or settings.

ELM migrates supported open and historical PRs. Do not routinely close or recreate
them; document exceptions and agree any manual
recreation with the product owner after reviewing the migration result. Likewise,
a Git mirror alone does not migrate PR history or repository configuration.

**Gate:** owned dependency/disposition list, supported PR scope/exclusions and restore
evidence. ELM covers Git/LFS, supported PR history and branch-policy conversion, not pipeline
definitions, work items, tests, wikis, packages or the approved authorization model.
Abandoned PRs with deleted branches require an explicit archival disposition.

## Stage 2 - Configure GHE.com, Entra and target authorization

### Enterprise and network configuration

1. Confirm the Group-provided GHE.com enterprise, region and target organization; reserve the
   target name but **do not create the repository**. ELM creates it.
2. Set an approved safe initial visibility and organization base permission **none**; restrict repository
   creation, apps, tokens and privileged owners. Configure audit export and licensed scanning.
   Enterprise-wide read for owner-approved internal repositories is under consideration,
   with private exceptions. It is not yet approved: keep sensitive/unclassified
   repositories private throughout migration.
3. Configure outbound HTTPS/DNS/proxy access from operator/agent/runner hosts to ADO,
   Entra, the GHE.com web/API hosts and required LFS/object-storage endpoints. Obtain the
   current endpoint allowlist; do not assume one wildcard or HTTP 200 proves Git/LFS access.
4. Configure the ELM app/enterprise authorization required by the supported deployment
   path. Ensure the source operator has **Enterprise Live Migrations: Manage Migrations**.

### Policy as code to consider

**Status: not yet created.** Consider Terraform with the GitHub provider to manage
the target governance baseline. Group and the platform team should agree whether
and when to use it, and verify provider features, authentication and the GHE.com
API endpoint. The pilot does not depend on Terraform policy as code being in place;
the applicable security controls still need to be agreed and verified.

| Scope | Policy-as-code responsibilities |
|---|---|
| Enterprise / organization | Approved repository visibility and creation rules, base permission `none`, application and token restrictions, audit and security settings where supported. Coordinate enterprise-wide changes with Group. |
| Organization / enterprise rulesets | Approved branch and tag targets, pull-request reviews, required checks and restrictions on direct pushes, force pushes or deletion. Define eligible bypass actors and scope explicitly. |
| Repository-specific | Approved visibility, team grants and repository-specific settings or properties, applied after ELM creates the repository. Manage `CODEOWNERS` and any other required repository files through a reviewed change. |

If Terraform policy as code is selected, consider the following:

1. **Agree ownership and scope.** Record Group and entity approvals, the pilot
   repositories and branches covered, security settings, exception owners and
   the ADO branch-policy intent that must be preserved. Confirm which existing
   enterprise controls apply and which settings the entity can manage.
2. **Prepare the workflow.** Version the policy and approved access manifest;
   protect the governance repository and Terraform state, use a scoped approved
   automation identity, and keep credentials out of code, logs and evidence.
   Validate configuration and generate a plan for review in a pull request.
   Apply only the reviewed plan after the required approvals; retain the policy
   revision, plan, approval, apply result and owner as audit evidence.
3. **Apply the baseline safely.** Inventory existing policies first and coordinate
   any import or adoption into state; do not overwrite Group settings. Apply
   organization or enterprise rulesets only to their approved targets. A ruleset
   applies to a new ELM repository only when its organization, repository and
   branch targets match. Property-based targeting may not apply until the property
   is set and verified; it must not leave the repository unprotected at release.
4. **Rehearse ELM compatibility.** Review how active rulesets affect migration
   writes and migrated ADO branch policies on the actual GHE.com tenant. If a
   bypass is necessary, approve only the supported migration actor and minimum
   scope, record its expiry, and remove and verify it after migration. Do not
   assume a bypass is required or works without testing. Evaluate mode can help
   rehearsal but **does not enforce** a policy.
5. **Reconcile after creation.** ELM creates the target, so repository-level
   configuration cannot be applied beforehand. Review provider support and adopt
   or import existing resources where needed; never recreate or replace the ELM
   repository as a shortcut. Apply repository-specific policy and team grants via
   the approved code workflow after final sync. Inspect ELM-created rulesets and
   reconcile overlaps: inherited and repository rules can combine, so verify their
   effective behavior instead of assuming they are identical to the desired state.
6. **Verify and monitor.** Before releasing users, read back effective visibility,
   rulesets, enforcement, branch targets, bypasses and team grants; test the
   required review, push and ADO check behavior in stage 7. Configure a scheduled
   read-only drift check and alert/owner for differences. Plan or apply success
   alone is not proof of enforcement.

Regardless of the management approach, agree applicable controls and owners with
Group; verify required controls on each pilot repository before user release.

### Identity and group configuration

**Status: target users, teams, roles and access assignments are not yet established.**
GitHub's built-in repository roles already exist; the outstanding work is to agree
how they will be used and create the required user, group, team and access assignments.

Before the pilot:

1. Agree the role catalogue, visibility and private-exception criteria with Group,
   security and repository owners; document who approves and reviews access.
2. Confirm the enterprise identity setup and provision the required pilot users.
   Create approved Entra groups and GitHub teams, link them, and test membership
   and joiner/mover/leaver changes.
3. Approve an access matrix for each pilot repository. Internal read access remains
   a proposal until approved; keep sensitive or unclassified repositories private.
   Prepare repository-specific team grants for application after ELM creates the
   target and final synchronization completes.

In Entra, configure the supported **EMU** SAML/OIDC integration, not the personal-account
GitHub application. Set SCIM tenant URL to
`https://api.SUBDOMAIN.ghe.com/scim/v2/enterprises/SUBDOMAIN` and use the separately
vaulted setup-user provisioning credential with documented `scim:enterprise` scope.

Assign a small test population; provision on demand; verify provisioning logs and
managed-account IDs. Configure alerts, accidental-deletion protection and audited recovery.
Test joiner, mover, suspension and group removal, including sessions/tokens and sync delay.

Use **Entra security group -> GitHub team -> repository role**. For each mapping record:
`source descriptor | Entra object GUID | GitHub external-group ID | team slug | repo role |
business owner | approval | review/expiry`. Names/emails alone do not prove a mapping.

| Need | GitHub role / REST permission |
|---|---|
| View / triage | Read / `pull`; Triage / `triage` |
| Contribute | Write / `push`, with protected-branch controls |
| Routine maintenance | Maintain / `maintain`, after capability review |
| Sensitive administration | Admin / `admin` only as a reviewed, scoped exception |

Design target roles first and use ADO access only as evidence. Choose keep/merge/split/retire
per ADO group based on duties and ACL evidence. Do not copy administrator grants automatically.
ADO denies need redesign: GitHub permissions are
additive across base/team/direct/owner paths. Internal visibility broadens reading.

Entra-linked teams require flat security-group membership, not Microsoft 365/nested
groups; cannot be parent/child teams or have assigned team maintainers. A team links to
one IdP group; a group can back several teams. Manage membership through Entra and
repository grants through GitHub. Prepare teams now; apply grants after final sync.

**Gate:** exact ID mappings and approved access matrix; positive/negative tests with
non-admin users. Provisioning is not authorization. Historical mannequin reclamation
is a separate PR/comment-attribution task; it does not rewrite Git commit authors or
grant access. Account for departed identities without reprovisioning them for access.

## Stage 3 - Prepare the Linux agent and start ELM

The platform team registers a dedicated/restricted self-hosted **Linux** Azure Pipelines
agent in `AGENT_POOL`. This is the mandatory Linux component; the operator remains on Windows.
Use an approved agent-registration credential, restrict queue access and test Git/LFS
authentication. Size disk for source/target/LFS/evidence copies plus transfer headroom;
measure the first rehearsal instead of assuming a fixed disk multiplier or throughput.
Download the approved Linux agent package through ADO Agent pools -> New agent. The platform
administrator, not the Windows operator, works on the **Linux agent host in a separate
administration session** and unpacks it into an access-restricted
directory owned by the pre-provisioned `elmagent` account. Register interactively, supplying
the organization, approved registration authentication, `elm-linux` pool and unique agent
name; do not put registration secrets in arguments or transcript logs.

```bash
cd /opt/azagent/elm-01
./config.sh
sudo ./svc.sh install elmagent
sudo ./svc.sh start
sudo ./svc.sh status
```

Keep the agent online throughout initial copy, incremental synchronization and final
cutover, not just while CLI commands run. Confirm **Online** in ADO and test service restart recovery.
The operator returns to PowerShell on Windows for the remaining commands.

Create a validate-only migration. This is a **state-changing** command with interactive
GitHub device authentication **if the verified CLI flow supports it**; use the approved
managed account for the correct enterprise. Stop if the tenant or installed help requires
a different flow and obtain the supported procedure before proceeding.

```powershell
Invoke-Checked { az devops migrations create --org $ADO_ORG --repository-id $RID --target-repository $TARGET_URL --agent-pool $AGENT_POOL --validate-only --detect false }
Invoke-Checked { az devops migrations status --org $ADO_ORG --repository-id $RID --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/validation-status.json"
```

Leave device-authentication prompts visible; do not capture device codes in evidence.
Inspect the saved status response: `status`, `stage`, `validationIssues`, `errorMessage` and
the migration/attempt identifier. Do not skip validation policies. If Boards integration
is selected, install/approve its app first and add `--enable-boards-github-connection`
**to the create command**; it is off by default.

After validation succeeds, promote the **same migration** within 24 hours:

```powershell
Invoke-Checked { az devops migrations resume --org $ADO_ORG --repository-id $RID --migration --detect false }
Invoke-Checked { az devops migrations status --org $ADO_ORG --repository-id $RID --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/sync-status.json"
```

If validation expired, revalidate the existing attempt with `migrations resume` using
`--validate-only` instead of `--migration`, confirm fresh success, then promote; do not
replay `create` against an existing attempt. Keep developers on ADO and target authoring/
deployment automation restricted. Monitor last successful sync, pending/failed items,
agent health and elapsed time. Jobs are serialized per repository, typically 30-60 minutes
apart. Complete cutover within **21 days of initial sync starting**; pause does not reset it.

**State gate:** `Succeeded` can describe only a completed phase. Repository completion
requires terminal `stage: Migrated` with the successful terminal status reported by the
version (`Completed` or `Succeeded`), plus independent stage-6 validation.

## Stage 4 - Rewire retained Azure Pipelines and Boards

Repository-first does not mean pipeline connectivity can wait. The Azure platform team
and GitHub enterprise owners must confirm the currently supported **GHE.com** service
connection, authentication, required app installation, repository scope and network
access. Do not assume the standard GitHub.com app or connection works on GHE.com.
Authorize only approved pipelines; keep credentials in the service connection, not
migration manifests. This connection is separate from ELM migration authentication.

Before a production cutover, test the actual GHE.com connection with representative
self-hosted and Microsoft-hosted agents, including required OS and push/pull use cases.
Confirm enterprise IP allow-list and network restrictions; hosted agent addresses may
change. If any required path fails, agree an approved alternative or hold that repository.
Retain Azure Boards as the work-item system of record: confirm the supported Boards
connection/app for GHE.com and verify an `AB#<work-item-id>` PR link with the team.
Confirm the app names, installation steps and service-connection type on the actual
tenant before relying on them.

For the pilot, select explicit pipeline IDs from stage 1 rather than blanket discovery:

```powershell
$PIPE_SC_ID = 'approved-project-service-connection-guid'
$PIPELINE_IDS = @('42', '43') # Replace with reviewed definition IDs.
Invoke-Checked { az devops migrations pipelines submit --org $ADO_ORG --repository-id $RID --pipeline-ids @PIPELINE_IDS --service-connection-id $PIPE_SC_ID --detect false }
Invoke-Checked { az devops migrations pipelines list --org $ADO_ORG --repository-id $RID --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/rewiring-status.json"
```

- `pipelines list` reports **already enrolled** pipelines; an empty result is not dependency discovery.
- For multi-repo dependencies, add repeatable
  `--repository-mapping SOURCE_REPO_GUID=TARGET_OWNER/TARGET_REPO` to `pipelines submit`.
  The mapping does not migrate that dependency; its target must be ready.
- Automatic enrollment is optional: create-time `--enable-auto-discover-pipelines`
  requires `--pipeline-service-connection-id`; without the connection, discovery may enroll nothing.
- Compare original/cloned definitions, triggers, service connections, multi-checkout,
  templates, artifact publication, environment approvals and schedules. Disable duplicate
  production triggers/releases; run controlled, non-deploying validation first.
- Test required-check identity and pending/failed/successful check behavior on a test PR.
  Prove `AB#` traceability through the supported Boards connection, or record an approved
  alternative before release.

**Gate:** test as much as possible before cutover, including a representative rehearsal.
Rewiring does not convert pipeline definitions to Actions. Do not acknowledge pipeline
verification until the required checks for that acknowledgment pass. Some final target
builds/PR tests may only be possible after cutover: keep normal target authoring and
production releases restricted until those checks and stage 7 sign-off pass.

## Stage 5 - Controlled cutover

Before issuing cutover: approve the outage window, notify developers, push required local
work, suspend conflicting releases, verify backups and healthy sync, and restrict target
writes. Record UTC start time and a named recovery commander. Capture the final source
record in stage 6 only after source write/PR mutation restrictions are effective.
If source read access will be lost after cutover, arrange an approved freeze first
and run the stage-6 source-record command before `cutover now`.

```powershell
Invoke-Checked { az devops migrations cutover now --org $ADO_ORG --repository-id $RID --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/cutover-request.json"
Invoke-Checked { az devops migrations cutover review --org $ADO_ORG --repository-id $RID --detect false -o json } |
    Set-Content -Encoding utf8 "$EVIDENCE/cutover-review.json"
```

`cutover now` can proceed automatically when no approval is needed; it is not a harmless
preview. Inspect failed/blocked/pending/unprocessed items and
`requiresPipelineVerificationAcknowledgment`. Any unexplained loss blocks this plan.
Do not pass a failure-acceptance count just to advance the migration.

Only when the provider requests pipeline acknowledgment, zero required items are missing,
and stage-4 tests passed:

```powershell
Invoke-Checked { az devops migrations cutover approve --org $ADO_ORG --repository-id $RID --pipelines-verified --detect false }
```

Read status again until terminal `Migrated`; command return alone is not completion.
If deferred scheduling is required, use `cutover set --date` with explicit UTC/offset
and recheck readiness at execution time. Keep target users blocked until stages 6-7 pass.
The provider's typical sub-30-minute cutover is not a guaranteed outage duration.

## Stage 6 - Independently verify migrated data

### Git and LFS

After source writes are frozen, capture the source branch/tag names and SHAs from
Windows. If source access will not be available after cutover, take this record
after the freeze and before cutover, and confirm no further source changes occurred.

```powershell
$sourceRefs = @(Invoke-Checked { git ls-remote --heads --tags $SOURCE_URL })
if ($sourceRefs.Count -eq 0) { throw 'No source refs returned; review the source inventory separately.' }
$sourceRefs | Set-Content -Encoding utf8 "$EVIDENCE/source-refs.txt"
```

After final synchronization, but before normal GitHub writes, capture and compare
the target record. Investigate differences or approved exclusions. This is a
before/after record, not a full Git object integrity or historical LFS audit.

```powershell
$sourceRefs = @(Get-Content "$EVIDENCE/source-refs.txt")
$targetRefs = @(Invoke-Checked { git ls-remote --heads --tags $TARGET_URL })
if ($targetRefs.Count -eq 0) { throw 'No target refs returned; investigate before release.' }
$targetRefs | Set-Content -Encoding utf8 "$EVIDENCE/target-refs.txt"
$differences = @(Compare-Object -ReferenceObject $sourceRefs -DifferenceObject $targetRefs -CaseSensitive)
if ($differences.Count -gt 0) {
    $differences | Format-Table | Out-String | Set-Content -Encoding utf8 "$EVIDENCE/ref-differences.txt"
    throw 'Branch/tag records differ; investigate before release.'
}
```

For an intentionally empty source repository, use a separately approved check rather
than treating the command's stop as a pass. For LFS repositories, record the source
and target counts using the agreed pilot method and test representative LFS checkout
from the target; document any mismatch.
Confirm required submodules and dependencies resolve. Ref equality and sampled LFS
checks do not prove every historical object or collaboration record is available.

### PRs and traceability

Repeat the stage-1 paginated PR export against frozen source. Capture all target pages:

```powershell
Invoke-Checked { gh api --hostname $GHE_HOST --paginate --slurp "repos/$TARGET_ORG/$TARGET_REPO/pulls?state=all&per_page=100" } |
    Set-Content -Encoding utf8 "$EVIDENCE/target-pr-pages.json"
```

Build `source PR ID -> target PR number -> state -> exclusion/reconciliation result`
from provider mappings/logs and verified content; do not assume IDs are preserved or use
title-only matches. Reconcile all expected PRs, then inspect every open PR and representative
merged/eligible abandoned cases for comments/threads, attachments, reviewers, branch
intent and work-item links. Required inaccessible original-host content is a failed test.

**Gate:** source/target records and PR reconciliation reviewed, with item-level
exceptions approved. No normal developer writes until the agreed checks are accepted.

## Stage 7 - Apply access, enforce policies and release users

After final sync, reconcile the ELM-created repository against the agreed controls
and access matrix. Apply repository-specific settings and team grants through the
approved management process; use the stage-2 policy-as-code workflow if selected.
Remove any temporary migration bypass and verify that required rulesets are active
and target the repository.

Read back actual state with a sufficiently privileged audit identity:

```powershell
Invoke-Checked { gh api --hostname $GHE_HOST "orgs/$TARGET_ORG" } |
    Set-Content -Encoding utf8 "$EVIDENCE/target-org.json"
Invoke-Checked { gh api --hostname $GHE_HOST "repos/$TARGET_ORG/$TARGET_REPO" } |
    Set-Content -Encoding utf8 "$EVIDENCE/target-repo.json"
Invoke-Checked { gh api --hostname $GHE_HOST --paginate --slurp "repos/$TARGET_ORG/$TARGET_REPO/teams?per_page=100" } |
    Set-Content -Encoding utf8 "$EVIDENCE/target-team-pages.json"
Invoke-Checked { gh api --hostname $GHE_HOST --paginate --slurp "repos/$TARGET_ORG/$TARGET_REPO/collaborators?affiliation=direct&per_page=100" } |
    Set-Content -Encoding utf8 "$EVIDENCE/target-direct-pages.json"
Invoke-Checked { gh api --hostname $GHE_HOST --paginate --slurp "repos/$TARGET_ORG/$TARGET_REPO/rulesets?includes_parents=true&per_page=100" } |
    Set-Content -Encoding utf8 "$EVIDENCE/target-ruleset-pages.json"
```

Check `default_repository_permission`, visibility, default branch, direct/team/owner/app
paths, IdP group links and synchronized membership. A 403/ambiguous 404 is unresolved,
not proof of no access. Query each ruleset's details and bypass actors; recreate manual
path-review/CODEOWNERS controls and confirm retained check names have become active.

With real non-admin accounts, test allowed read/contribution and denied access; verify
blocked direct/force pushes/deletion where required, review count/stale reviews,
CODEOWNERS, missing/failed checks and bypass restrictions. Use disposable refs/test PRs
approved for the rehearsal; `git push --dry-run` alone does not prove server enforcement.

Only after application/platform sign-off: release target authoring, record the authority
timestamp, update remotes and run developer clone/PR/merge/build and controlled release/
rollback tests. Keep ADO read-only. Complete historical attribution with reviewed identity
mappings; never rewrite commit authors merely to change display names.

## Stage 8 - Recovery and pilot closure

**Before cutover:** inspect status, repair the root cause, then use supported pause/resume.
Neither restarts the 21-day clock:

```powershell
Invoke-Checked { az devops migrations pause --org $ADO_ORG --repository-id $RID --detect false }
```

Resume only after investigation with `migrations resume` in the intended mode. Before
any destructive recovery export provider status/history, pipeline mappings and target data.

**Pre-write rollback:** lock target authoring, prove no legitimate target changes, obtain
incident/change approval and use the rehearsed provider procedure. The current CLI exposes
the following emergency action; it changes source write state and must not run routinely:

```powershell
Invoke-Checked { az devops migrations abandon --org $ADO_ORG --repository-id $RID --remove-read-only --detect false }
```

Keep interactive confirmation; recheck source ACLs/CI and announce restored authority.
Current generated reference says abandonment retains the record/rewiring data, while older
how-to text differs: preserve your own evidence and inspect actual state before any new attempt.
Never delete/recreate a target as an automatic retry.

**After target writes:** freeze both authoring paths, preserve Git/LFS and PR/comment/
deployment changes, then choose forward recovery or explicit reconciliation. There is
no assumed reverse sync; force-mirroring Git cannot restore collaboration/release state.

Retain source read-only and legal records for the approved interval. Monitor audit,
access, CI/release and integration errors through hypercare; revoke temporary migration
access, sanitize expired local copies and hand off support/backup/access review. Do not
remove ADO projects/licenses while Boards, feeds, pipelines or retention still need them.
Keep each attempt's IDs, manifests, tests, timestamps, remaining work and sign-off; re-read
provider state on resumption rather than replaying completed actions.

## Official technical references

- ELM generated CLI reference: [migration/authentication](https://learn.microsoft.com/en-us/cli/azure/devops/migrations?view=azure-cli-latest),
  [cutover](https://learn.microsoft.com/en-us/cli/azure/devops/migrations/cutover?view=azure-cli-latest),
  [pipeline rewiring](https://learn.microsoft.com/en-us/cli/azure/devops/migrations/pipelines?view=azure-cli-latest).
- ELM procedures: [scope/limits](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/overview?view=azure-devops),
  [start](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/start-migration?view=azure-devops),
  [monitor/recovery/capacity](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/monitor-migration?view=azure-devops),
  [post-migration](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/post-migration?view=azure-devops).
- Identity/access: [Entra EMU provisioning](https://learn.microsoft.com/en-us/entra/identity/saas-apps/github-enterprise-managed-user-provisioning-tutorial),
  [IdP-linked teams](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/managing-team-memberships-with-identity-provider-groups),
  [ADO ACL query](https://learn.microsoft.com/en-us/rest/api/azure/devops/security/access-control-lists/query?view=azure-devops-rest-7.1).
- Destination: [residency storage/transfer scope](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-storage-of-your-data-with-data-residency),
  [features/endpoints](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/feature-overview-for-github-enterprise-cloud-with-data-residency).
- Policy as code: [organization rulesets](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization),
  [enterprise rulesets](https://docs.github.com/en/enterprise-cloud@latest/admin/enforcing-policies/enforcing-policies-for-your-enterprise/enforcing-policies-for-code-governance),
  [GitHub Terraform provider](https://github.com/integrations/terraform-provider-github).
- Windows tooling: [install Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows)
  and [ELM prerequisites and Linux agent](https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/prerequisites?view=azure-devops).

Prefer the current generated CLI contract and verify installed help where how-to pages
conflict. Rehearse on the actual GHE.com host; these templates are not evidence of live
migration compatibility. Final readiness remains a measured pilot decision.

## Repository-pilot success criteria

Select representative repositories covering active work, large history, LFS where
used, PR history, protected branches, complex access and a critical retained
CI/dependency integration. Untested production scenarios remain uncertified.

Approve scope, exclusions, accounts and pilot targets before running. Record source
read-only time and total authoring interruption, including final sync, checks and
access release. Agree recovery arrangements and cutover windows with each team;
the provider's typical timing is not a committed target.

| Test | Pass condition / evidence |
|---|---|
| Destination | Approved host/org/region; private/approved visibility; no unintended disclosure |
| Git | Source and target branch/tag records match, or differences have an approved explanation; expected history can be inspected |
| LFS/dependencies | Where applicable, record agreed counts and test representative LFS checkout; pinned submodules and package/template dependencies resolve |
| PRs | Complete item reconciliation; zero unexplained omissions. All open PRs plus up to 10 available examples per historical category pass supported metadata/comment/attachment/link checks |
| Identity/access | Active users provisioned; attribution accounted for without wrong mappings; actual access matches owner-approved matrix; positive/negative non-admin tests pass |
| Governance approach | Agreed controls and access verified; temporary bypass removed. If policy as code is selected, verify the approved code and drift-check process |
| Protections | Required review/CODEOWNERS/check/bypass/push/delete tests pass, including merge blocked by missing/failed checks |
| CI/releases | All agreed critical build/test/release and integration cases pass from GitHub source; no duplicate deployment authority |
| Developer use | At least two non-admin developers per team complete clean clone/checkout and PR workflow without migration-team intervention |
| Cutover/recovery | No ungoverned dual writes; agreed window and recovery arrangements tested and recorded |
| Security/evidence | No leaked credentials or unresolved critical/high migration-induced security findings; temporary access cleaned up and complete evidence/support ownership |
| Stability | At least 5 business days after final pilot cutover with zero unresolved critical/high migration defects or migration-caused blocked critical releases |

**GO:** application/platform sign-off, IAM/security approval of their controls and independent
evidence review; record the pilot outcome and agree next steps separately.
**NO-GO:** any missing required data, unauthorized access, mandatory control/critical delivery
failure, missed budget, residency/credential incident or unsafe recovery. Fix and retest;
do not hide failures in averages. Noncritical exceptions require an owner and expiry.
