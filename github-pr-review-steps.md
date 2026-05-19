# GitHub PR Review and Comment Export Steps

## 1) Install extensions
- Install **GitHub Pull Requests and Issues** in VS Code.
- Install **GitHub Copilot** / **Copilot Chat** if you want Copilot-assisted review suggestions.
- Install **GitHub CLI** (`gh`) for terminal-based export.

## 2) Create the PR through the GitHub PR extension
- Open the GitHub PR extension panel in VS Code.
- Select the current branch or create a new branch.
- Click `Create Pull Request`.
- Enter the PR title, description, target branch, and branch details.
- Submit the PR.
- After creation, the PR is associated with a PR number.

## 3) Comment behavior and submission
- PR comments are associated with the PR number once they are submitted.
- If you use `Add comment` directly on a diff line and it appears in the PR, it is usually already submitted.
- If you `Start review` or `Review changes`, comments are saved as a draft until you `Submit review`.
- Only submitted review comments are visible to `gh api .../pulls/<pr>/comments`.

### Correcting the workflow
- `before creating only if we submit for review, it generates comments` is not exactly right.
  - You can create a PR first, then add review comments anytime.
  - Comments are exported only after they are submitted to GitHub.
- `after submitting review (maybe copilot code review) comments gets generated in the comments section window` is correct for submitted review comments.
- If Copilot generates suggestions in the chat panel but they are not posted as GitHub review comments, those cannot be exported by the PR comments API.

## 4) How to confirm comments are submitted
- In VS Code, open the PR and refresh the PR view.
- If the comment appears in the PR conversation or file diff, it is submitted.
- If there is no `Submit review` button, the comment was likely posted immediately.
- If the comment is still in draft, you will see a pending review and need to submit it.

## 5) Export submitted PR review comments using GitHub CLI
### Fetch all PR review comments
```powershell
gh api repos/anaamika9090-tech/copilot-review-demo/pulls/1/comments --paginate
```

### Export to Excel-compatible CSV
```powershell
$raw = gh api repos/anaamika9090-tech/copilot-review-demo/pulls/1/comments --paginate | ConvertFrom-Json

$raw |
  ForEach-Object {
    [PSCustomObject]@{
      File    = [string]$($_.path)
      Line    = [string]$(if ($_.line) { $_.line } elseif ($_.position) { $_.position } else { '' })
      Author  = [string]$($_.user.login)
      Comment = [string]$_.body
      Created = [string]$_.created_at
    }
  } |
  Export-Csv -Path review-comments.csv -NoTypeInformation -Encoding UTF8
```

- This creates a CSV file with one row per submitted comment.
- The fields are: `File`, `Line`, `Author`, `Comment`, `Created`.
- Open `review-comments.csv` in Excel.

## 6) Notes about Copilot-generated comments
- If Copilot is showing comments only in the chat panel, those are not necessarily GitHub PR review comments.
- Only comments actually posted to the PR can be exported with `gh api .../pulls/<pr>/comments`.
- If you want Copilot suggestions to be exportable, make sure they are submitted as GitHub review comments on the PR.

## 7) Summary
- Yes, comments are associated with the PR number once submitted.
- Use the GitHub PR extension to create the PR and add comments.
- Use `gh api .../pulls/<pr>/comments` to fetch submitted PR review comments.
- Use the PowerShell export command above to create an Excel-compatible CSV.
