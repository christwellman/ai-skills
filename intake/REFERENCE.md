# intake: GitHub reference

Commands for the `intake` skill. Set these once per run:

```bash
HOST=github.com            # or the GHE host, e.g. wwwin-github.cisco.com
REPO=owner/name
R="$HOST/$REPO"            # gh issue / gh label take -R host/owner/repo
```

Get them from the git remote: `git remote get-url origin`.

**GHE gotcha:** `gh issue` and `gh label` need `-R $HOST/$REPO`. `gh api` needs `--hostname $HOST`. Without them, `gh` targets github.com and fails or hits the wrong repo.

## Labels

```bash
gh label list -R "$R" -L 200 | cut -f1
gh label create needs-clarification -R "$R" --color FBCA04 --description "Intake: clarifying before breakdown"
gh label create ready-for-agent     -R "$R" --color 0E8A16 --description "Agent-buildable; not started"
```

Create a missing label only after telling the user which ones are missing.

## Issues

```bash
gh issue list   -R "$R" --state all --search "<keywords>" --limit 20 --json number,title,state
gh issue create -R "$R" --title "<title>" --body-file "$BODY" --label needs-clarification
gh issue edit   <n> -R "$R" --body-file "$BODY"
gh issue edit   <n> -R "$R" --remove-label needs-clarification
gh issue comment <n> -R "$R" --body-file "$COMMENT"
```

## Native links

Both endpoints take the issue's database **id**, not its number. Get the id first:

```bash
id=$(gh api --hostname "$HOST" "repos/$REPO/issues/<child_number>" --jq .id)
```

Sub-issue (child under parent):

```bash
gh api --hostname "$HOST" -X POST "repos/$REPO/issues/<parent_number>/sub_issues" -F sub_issue_id="$id"
```

Blocked-by (child is blocked by blocker):

```bash
blocker_id=$(gh api --hostname "$HOST" "repos/$REPO/issues/<blocker_number>" --jq .id)
gh api --hostname "$HOST" -X POST "repos/$REPO/issues/<child_number>/dependencies/blocked_by" -F issue_id="$blocker_id"
```

Check a link: `GET` the same path. It returns a JSON array.

Availability: github.com, and GHE 3.20.15 (`wwwin-github.cisco.com`; GET on both paths verified 2026-12-17).

## Fallback (no native links)

Use this when a POST returns 404:

- Child body already starts with `**Parent:** #<n>`. Keep it.
- Child **Blocked by** section lists `#<n>` references. Keep it.
- Add a **Child tickets** section to the parent body, one task-list line per child: `- [ ] #<n> <title>`.
