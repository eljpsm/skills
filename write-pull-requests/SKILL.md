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

1. In the checkout, look for `pull_request_template` (any case, `.md` or `.txt`)
   in `.github/`, then the root, then `docs/`, and for a
   `PULL_REQUEST_TEMPLATE/` directory in those places.

2. Otherwise ask GitHub, for the repository the pull request targets (the
   upstream of a fork, not your fork). This includes the owner's default from
   their `.github` repository:

   ```bash
   gh api graphql -f owner=OWNER -f name=REPO -f query='
     query($owner: String!, $name: String!) {
       repository(owner: $owner, name: $name) {
         pullRequestTemplates { filename body }
       }
     }'
   ```

With several templates, use the top-level one, as that is the one GitHub fills
in. With only a directory of templates, pick the one that fits the change.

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
match with `gh pr edit --body-file`. Start from the current body
(`gh pr view --json body`), and keep what others added, such as "Fixes #42".
Update the title too if it no longer fits.

## Primary references

- [GitHub Docs: About issue and pull request
  templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)
- [GitHub Docs: Creating a default community health
  file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [GitHub Docs: Creating a pull request template for your
  repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
- [GitHub CLI manual: gh pr create](https://cli.github.com/manual/gh_pr_create)
