---
name: write-issues
description: Write short, simple GitHub issues, shaped by the repository's issue templates, and file one only after the user explicitly approves it. Use when drafting, writing or opening a GitHub issue, or when tempted to file one for a bug or task found while working.
license: MIT
metadata:
  author: Elijah Passmore
---

# Write issues

**Create an issue only when the user has explicitly said yes to that exact
issue.** Drafting one is fine. An earlier "go ahead", a request to fix
something, or finding a bug is not permission to file. Issues outlast the
conversation and clutter the user's own repositories. On someone else's
repository they cost maintainers time and speak for the user. **Never file in a
repository the user does not own unless they name it and ask.**

Be sure the issue should exist at all:

- Search open and closed issues for duplicates, with
  `gh issue list --state all --search "<words>"`.
- Check that it is actionable.
- Check that it would not be better as a comment on an existing issue or pull
  request, or as doing the fix.

KISS: keep it simple, stupid. Less is more. Say what is needed or what broke,
and leave the how to the pull request.

## Keep private content from elsewhere out

**Keep private content from elsewhere out.** Anything from this repository is
fine to mention. Don't bring in details from other private places: names of
private repositories and organizations, links, file paths, code, logs or data.
People who can see this issue may not be able to see where those came from, and
edit history keeps earlier text after an edit. When the issue involves something
private elsewhere, describe it in generic terms, such as "a repository with no
templates of its own".

## Find the template

`gh issue create --body` or `--body-file` skips the repository's templates, so
look them up first. Ask GitHub, for the repository the issue goes to. This
includes the owner's defaults from their `.github` repository, and needs no
checkout:

```bash
gh api graphql -f owner=OWNER -f name=REPO -f query='
  query($owner: String!, $name: String!) {
    repository(owner: $owner, name: $name) {
      issueTemplates { name about title body type { name } }
      issueTypes(first: 25) { nodes { name } }
    }
  }'
```

This returns Markdown templates only, never YAML issue forms. If it returns
none, read `.github/ISSUE_TEMPLATE/*.yml` or `*.yaml` in the repository, then in
the owner's `.github` repository. Write a form's body as `### <label>` sections
in form order, following each field's description.

Pick the template that fits. **Fill it in, follow the rules in its comments, and
keep its headings. Keep its comments unless it says to delete them. Delete any
optional section left empty, with its comment.**

With no template, use a short body in the same spirit:

- Work: "What & why" (max 2 sentences), "Done when" (checkboxes you can verify),
  and optional "Notes".
- Bug: "What happened", "Expected", "Steps", and "Where".

## Type and labels

If the template sets a type, pass `gh issue create --type <name>`. gh resolves
the name only after creating the issue, so a wrong name leaves an untyped issue
and an error. Check the name is in `issueTypes` first. Add only labels the
repository already has.

## Confirm, then create

Show the exact repository, title, type and body. Create the issue only after the
user says yes, then give them its link.

## Keep it current

When what's needed changes, edit the body to describe it as it is now, within
the template's limits. Don't add to the old one. Progress, findings and
discussion go in comments, not the body.

## Primary references

- [GitHub Docs: About issue and pull request
  templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)
- [GitHub Docs: Syntax for issue
  forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
- [GitHub Docs: Creating a default community health
  file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [GitHub CLI manual: gh issue
  create](https://cli.github.com/manual/gh_issue_create)
