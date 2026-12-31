# REST equivalents for `gh pr`

`gh api` fills `{owner}` and `{repo}` from the current clone. `<N>` is the PR number.

| Instead of | Use |
|---|---|
| `gh pr view` (current branch) | `gh api "repos/{owner}/{repo}/pulls?state=open&head=<owner>:<branch>" --jq '.[0].number'` |
| `gh pr view <N>` | `gh api repos/{owner}/{repo}/pulls/<N>` (author is `.user.login`) |
| `gh pr diff <N>` | `gh api repos/{owner}/{repo}/pulls/<N> -H "Accept: application/vnd.github.diff"` |
| `gh pr create` | `gh api repos/{owner}/{repo}/pulls -f title=... -f head=<branch> -f base=<base> -F body=@<file>` |
| `gh pr edit --add-reviewer` | `gh api repos/{owner}/{repo}/pulls/<N>/requested_reviewers -f "reviewers[]=<login>"` |
| `gh pr checkout <N> --worktree <path>` | `git fetch origin <head-branch> && git worktree add <path> <head-branch>` |
| `gh pr checks` | `gh api repos/{owner}/{repo}/commits/<sha>/check-runs --jq '.check_runs[] \| [.name,.status,.conclusion] \| @tsv'` and `gh api repos/{owner}/{repo}/commits/<sha>/status` |
| `gh pr merge <N> --squash` | `gh api -X PUT repos/{owner}/{repo}/pulls/<N>/merge -f merge_method=squash -f commit_title="<title>" -f sha=<head-sha>` |

**Required review** (`reviewDecision`): treat it as `REVIEW_REQUIRED` when `gh api repos/{owner}/{repo}/rules/branches/<base>` has a `pull_request` rule with `required_approving_review_count` above 0, or `gh api repos/{owner}/{repo}/branches/<base>/protection` sets it, and `pulls/<N>/reviews` has too few approvals. A 404 `Branch not protected` means no classic protection. On any other error, ask the user.

**Screenshots** (`--attach`): there is no REST upload. Leave them out of the PR body and give them to the user directly.
