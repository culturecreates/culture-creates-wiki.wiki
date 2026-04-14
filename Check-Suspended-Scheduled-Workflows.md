## Purpose

GitHub automatically disables scheduled workflows (cron) in repositories that have had no commit activity for 60 days. This silently stops data exports and crawls without any notification.

This workflow runs weekly across the entire CultureCreates organisation to detect any scheduled workflow that has been auto-suspended by GitHub, and fails loudly so the team is notified before data pipelines are affected.

## Workflow file
[https://github.com/culturecreates/tech-support-tickets/blob/main/.github/workflows/check-suspended-workflows.yml](https://github.com/culturecreates/tech-support-tickets/blob/main/.github/workflows/check-suspended-workflows.yml)

## Required Secret
The workflow needs an organisation-level PAT stored as a repository secret:
<div class="overflow-x-auto w-full px-2 mb-6">
Secret Name | Scope Required | Purpose
-- | -- | --
ORG_PAT | repo | Read repos and workflow states across the org

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"></p>

The default GITHUB_TOKEN cannot read other repositories in the organisation, so a PAT belonging to an org member is required. Set it under Settings → Secrets and variables → Actions in the host repo.


## What It Does
 
1. Pages through all repositories in the `culturecreates` org via the GitHub API.
2. For each repo, fetches all workflow definitions and reads the raw `.yml` file to confirm a `schedule:` trigger is present — only cron-based workflows are checked.
3. Reads the workflow `state` from the GitHub API. GitHub sets this to `disabled_inactivity` when it auto-suspends a scheduled workflow.
4. Fetches the timestamp of the last run for each cron workflow.
5. Produces a **GitHub Actions summary** visible directly in the Actions tab — no download needed.
6. Uploads a **`suspended_workflows_report.json`** artifact retained for 90 days.
7. **Exits with failure (`exit 1`) if any suspended workflow is found**, causing GitHub to mark the run as failed and send a notification to watchers.
 
## Exit Behaviour
 
| Outcome | Exit Code | Run Status |
|---------|-----------|------------|
| All scheduled workflows are active | `0` | Success |
| One or more workflows are suspended | `1` | Failed |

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
      "last_run": "2025-10-01T03:00:00Z",
      "url": "https://github.com/culturecreates/another-repo/actions/workflows/crawl.yml"
    }
  ]
}
```


