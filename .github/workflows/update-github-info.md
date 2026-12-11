---
name: update-github-info
description: Find useful official GitHub updates and propose concise changes to the GitHub Info page.
intent: Keep Mona's GitHub Info page current with concise, practical, officially sourced guidance.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[update-github-info] "'
permissions:
  contents: read
  pull-requests: read
checkout: {}
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: 
  web-fetch: 
safe-outputs:
  create-pull-request:
    title-prefix: "[update-github-info] "
    reviewers: [mona]
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Updating GitHub Info

1. Read `notes/mona-notes.md` and `site/content/github-info.md` before drafting.
2. Use the web-fetch tool to read https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/.
3. Identify recent, verifiable developments that help developers learn GitHub faster. Add only useful information that is not already covered.
4. Update only `site/content/github-info.md`. Keep the page's existing structure and concise style, and cite the direct GitHub Blog, Changelog, or Awesome Copilot source for every new claim. Do not invent details or rely on unverified summaries.
5. If any required source or repository file is unavailable, do not make a partial update; call `report_incomplete` with the missing data. If there is no useful new information or the page needs no change, make no edits and call `noop` with a brief reason.
6. When the page has a meaningful update, open a pull request for Mona to review. Include a short summary and the official source links. Do not write directly to the default branch.
