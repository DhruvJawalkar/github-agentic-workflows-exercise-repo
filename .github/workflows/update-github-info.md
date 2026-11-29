---
name: update-github-info
description: Keep the GitHub Info page useful and current with official GitHub updates.
intent: Keep Mona's GitHub Info page accurate and practical by surfacing recent official GitHub updates for developers.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:body "gh-aw-workflow-id: update-github-info"'
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  model: gpt-5-mini
tools:
  edit: true
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    fallback-as-issue: false
    max: 1
    draft: true
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Use web fetch to retrieve all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select only recent, verifiable updates that help developers learn GitHub and fit the page's existing themes. Keep the summaries short and practical, preserve Mona's editorial guidance, and link each item to its original source. Do not invent details or repeat material already covered by the page.

Edit only `site/content/github-info.md`. If neither source has a relevant update that would improve the page, or the page already reflects the relevant updates, call `noop` with a brief reason. If a required file or source is unavailable, do not guess or open a PR; call `report_incomplete` with the missing data.

When you make a meaningful change, open one pull request through the configured safe output. Summarize the updates and source links in the PR description and ask Mona to review it. Never write directly to GitHub or create a branch/PR outside the safe output.
