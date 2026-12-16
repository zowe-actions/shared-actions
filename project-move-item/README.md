# Move Project Item

This action updates the Status field of an issue or pull request in a GitHub v2 project. It is designed to be used in workflows triggered by `issue` or `pull_request_target` events.

<br />

## Inputs

### `project-owner`

**Optional** - The organization that owns the GitHub project. Defaults to `zowe` if not specified.

### `project-number`

**Required** - The GitHub project number. This is the last part of the project URL.

### `project-token`

**Required** - GitHub token with access to read and write projects. We can use `ZOWE_ROBOT_TOKEN`.

### `item-status`

**Required** - The column name (aka Status field) to assign to the project item (e.g., "In Progress").

## `issue-url`

**Optional** - The GitHub issue or pull request URL. Defaults to the `issue.html_url` or `pull_request.html_url` property on GitHub event payload.

### `assign-author`

**Optional** - For pull requests, set to `true` to assign author to the PR so that the project can be viewed in "Group By: Assignee" mode. Assignee is only added if they are a team member (with write access) and no one else is assigned. Defaults to `false`.

<br />

## Outputs

### `itemId`

Item ID of the GitHub project card linked to the issue or pull request.

<br />

## Exported environment variables

None

<br />

## Pre-requisite

None

<br />

## Example usage

(this is a minimal set of inputs you need to provide)

```yaml
uses: zowe-actions/shared-actions/project-move-item@main
with:
  item-status:
  project-number:
  project-token:
```

<br />

## Using with `pull_request_target`

GitHub blocks `pull_request_target` by default in public repositories unless an
[Actions event policy](https://docs.github.com/actions/how-tos/administer/control-workflow-execution)
allows it. This action needs the trigger so fork PRs can be moved on the project board
(project tokens are not available to `pull_request` runs from forks).

This is only safe if the calling workflow never checks out or runs PR code. Keep it that way,
and scope the policy to the calling workflow file so other workflows stay blocked.

Create the policy (requires admin rights; see the
[REST API docs](https://docs.github.com/en/rest/actions/policies)). Replace `<owner>/<repo>`
and the workflow path, and add any other events the workflow uses (e.g. `issues`):

```sh
gh api -X POST repos/<owner>/<repo>/actions/policies \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  --input - <<'JSON'
{
  "name": "allow-pr-target-update-project",
  "enforcement": "active",
  "conditions": {
    "workflow_path": {
      "include": [".github/workflows/update-project.yml"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "restrict_action_events",
      "parameters": { "allowed_events": ["pull_request_target", "issues"] }
    }
  ]
}
JSON
```

To verify or remove the policy:

```sh
gh api repos/<owner>/<repo>/actions/policies -H "X-GitHub-Api-Version: 2026-03-10"
gh api -X DELETE repos/<owner>/<repo>/actions/policies/<policy_id> -H "X-GitHub-Api-Version: 2026-03-10"
```
