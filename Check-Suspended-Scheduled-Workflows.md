## Purpose

GitHub automatically disables scheduled workflows (cron) in repositories that have had no commit activity for 60 days. This silently stops data exports and crawls without any notification.

This workflow runs weekly across the entire `CultureCreates` organisation to detect any scheduled workflow that has been auto-suspended by GitHub. When a suspended workflow is found, it is automatically re-enabled. The workflow then exits with failure so GitHub sends an email notification to repository watchers — making them aware that a suspension occurred, even though it has already been fixed. The email links directly back to the run where the summary and artifact provide the full details.


## Workflow File
[https://github.com/culturecreates/tech-support-tickets/blob/main/.github/workflows/check-suspended-workflows.yml](https://github.com/culturecreates/tech-support-tickets/blob/main/.github/workflows/check-suspended-workflows.yml)

## Required Secret
The workflow needs an organisation-level PAT stored as a repository secret:

Secret Name | Scope Required | Purpose
-- | -- | --
ORG_PAT | repo | Read repos and workflow states across the org


The default GITHUB_TOKEN cannot read other repositories in the organisation, so a PAT belonging to an org member is required. Set it under Settings → Secrets and variables → Actions in the host repo.


---
 
## What It Does
 
1. **Fetches all repositories** in the `culturecreates` org via the GitHub API (paginated, handles orgs with more than 100 repos)
2. **Fetches all workflows** for each repo
3. **Filters to scheduled workflows only** — reads the raw workflow `.yml` file and checks for a `schedule:` trigger, skipping any workflow that does not use cron
4. **Checks the workflow state** — GitHub sets the state to `disabled_inactivity` when it auto-suspends a scheduled workflow
5. **Re-enables suspended workflows** automatically via the GitHub API (`PUT /actions/workflows/{id}/enable`)
6. **Fetches the last run timestamp** for each cron workflow
7. **Writes a GitHub Actions summary** — visible directly in the Actions tab, no download needed
8. **Uploads a JSON artifact** — retained for 90 days, consumable by downstream tools (e.g. Nebula/Databus)
9. **Exits with failure (`exit 1`)** if any suspended workflows were found — even if they were successfully re-enabled — so GitHub sends an email notification to watchers
---
 
## Exit Behaviour

| Outcome | Exit Code | Run Status | Email Sent |
|---------|-----------|------------|------------|
| All scheduled workflows are active | `0` | ✅ Success | No |
| One or more workflows were suspended (re-enabled or not) | `1` | ❌ Failure | Yes |
 
The failure exit is intentional. Re-enabling a suspended workflow fixes the immediate problem, but the team still needs to know it happened — since it indicates a repo has had no commit activity for an extended period. The email notification links back to this run where the full context is available.
 
> The JSON artifact is always uploaded regardless of the exit code (`if: always()`), so the report is available even on a failed run.

---

### Actions Summary (inline, no download needed)
 
| Repo | Workflow | Status | Last Run |
|------|----------|--------|----------|
| my-repo | Export to Artsdata | Active | 2026-04-07T03:00:00Z |
| another-repo | Crawl Events | SUSPENDED | 2025-10-01T03:00:00Z |
 
### JSON Artifact
 
```json
{
  "generated_at": "2026-04-14T09:00:00Z",
  "organisation": "culturecreates",
  "repos": [
    {
      "repo": "another-repo",
      "workflow": "Crawl Events",
      "workflow_id": "12345678",
      "path": ".github/workflows/crawl.yml",
      "state": "disabled_inactivity",
      "reenable_status": "re-enabled",
      "last_run": "2025-10-01T03:00:00Z",
      "url": "https://github.com/culturecreates/another-repo/actions/workflows/crawl.yml"
    }
  ]
}
```


