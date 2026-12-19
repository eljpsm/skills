---
name: write-pull-requests
description: Write short, plain pull request titles and descriptions. Use when opening a pull request, or writing or updating a pull request's title or description.
license: GPL-3.0-or-later
metadata:
  author: Elijah Passmore
---

# Write pull requests

The diff shows the details. The title and description only say what changed and
why.

## Find the template

Opening a pull request with `gh pr create --body` or `--body-file` skips the
repository's template, so look it up first:

1. In the checkout, look for `pull_request_template.md` (any case) in the root,
   `.github/` or `docs/`, or a `PULL_REQUEST_TEMPLATE/` directory in one of
   those.

2. Otherwise ask GitHub for the default, which may come from the owner's
   `.github` repository:

   ```bash
   gh api graphql -F owner=OWNER -F name=REPO -f query='
     query($owner: String!, $name: String!) {
       repository(owner: $owner, name: $name) {
         pullRequestTemplates { filename body }
       }
     }'
   ```

If there is a template, fill in its sections as briefly as the rules below and
delete its comments. Otherwise use the sections below.

## Title

Short and plain. Say what changes, as in "Add a retry to the upload step".

## Description

- **What & why**: at most 2 sentences. The problem, then the change.
- **Changes**: one bullet per user-visible change, grouped by file or area. At
  most 6 bullets. No paragraphs, nested bullets or walkthroughs of the diff.
- **Checks**: only what you ran or observed. Name the command or check and its
  result.
- **Not checked**: what still needs a live or manual test, and where. Omit the
  section if nothing does.

Use plain words, and name files and commands. Cut filler such as "improves",
"robust", "ensures" and "various". No sign-offs, emoji or "Generated with"
lines.

## Keep it current

When later pushes change what the pull request does, rewrite the description to
match with `gh pr edit --body-file`. Update the title too if it no longer fits.

## Primary references

- [GitHub Docs: Creating a pull request template for your
  repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
- [GitHub CLI manual: gh pr create](https://cli.github.com/manual/gh_pr_create)
