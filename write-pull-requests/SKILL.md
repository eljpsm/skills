---
name: write-pull-requests
description: Write short, simple pull request titles and descriptions, shaped by the repository's pull request template. Use when opening a pull request, or writing or updating a pull request's title or description.
license: MIT
metadata:
  author: Elijah Passmore
---

# Write pull requests

KISS: keep it simple, stupid. Less is more. Let the code say the complexities. A
pull request's title and description are the overview and an entry point, not a
place to dump everything.

## Keep private content out

**Never put private content in a pull request's title, description or
comments.** That covers names of private repositories and organizations, links,
file paths, code, logs and data. Pull requests are often public, and their edit
history keeps earlier text after an edit. When a check involved something
private, describe it in generic terms, such as "a repository with no templates
of its own".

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

**If there is a template, fill it in, follow its guidance, and delete its
comments.** Otherwise write a *plain title and a short description* of what
changed and why.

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
