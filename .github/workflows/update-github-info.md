---
name: update-github-info
description: Draft concise GitHub updates for Mona's GitHub Info site from official sources.
intent: Keep Mona's GitHub Info site useful with concise, sourced updates about recent GitHub features for developers.
on:
  schedule:
    - cron: "17 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
tools:
  edit:
  web-fetch:
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.com
    - github.blog
safe-outputs:
  create-pull-request:
    title-prefix: "[Mona's GitHub Info] "
    base-branch: main
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
  noop:
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
drafting changes. Use web-fetch to consult both:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awsome workflows: https://awesome-copilot.github.com/workflows/

Select at most three new, practical developer updates published in the last 14
days. Prefer items that fit Mona's editorial notes, avoid links already listed
in the page, and include each item's publication date and direct source link.
Keep summaries concise, sort newest first, and keep the section to six items at
most. Update only the "Latest GitHub Updates" section with the edit tool.

If either required source cannot be consulted, make no edits and report the run
incomplete. If there are no qualifying new updates, make no edits and call
`noop` with a brief reason.

When there are changes, create a draft pull request for Mona to review, with a
title that mentions Mona or GitHub Info and a body that cites the sources. Use
only the configured `create-pull-request` safe output; do not write directly to
`main`, push changes yourself, or use another write path. Leave the pull request
as a draft for human review; never enable auto-merge.
