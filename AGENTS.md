# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **documentation-only repository** — a community-curated "awesome list" of Model Context Protocol (MCP) servers. There is no application code, no package manager, no build system, and no automated test suite.

### Repository structure

- `README.md` — The main curated list (English), plus translations (`README-ja.md`, `README-ko.md`, `README-zh.md`, `README-zh_TW.md`, `README-pt_BR.md`, `README-th.md`, `README-fa-ir.md`)
- `CONTRIBUTING.md` — Contributor guidelines
- `.github/workflows/check-glama.yml` — The only CI workflow; validates PRs for correct emoji tags, `owner/repo` naming format, duplicate entries, GitHub-only URLs, and Glama listing links

### Development workflow

Contributing to this repo means editing `README.md` to add/remove/update MCP server entries. See `CONTRIBUTING.md` for formatting guidelines.

### Linting

Run `markdownlint` to check markdown formatting:

```sh
markdownlint README.md CONTRIBUTING.md
```

Note: The existing README has many expected lint warnings (long lines from URLs, mixed list styles) that are inherent to this type of curated-list format.

### CI validation

The CI workflow (`.github/workflows/check-glama.yml`) runs on `pull_request_target` events on GitHub. It validates:
1. Entries include a `glama.ai/mcp/servers` link
2. Entries use permitted emoji tags (see Legend section in README)
3. Entry names use `owner/repo` format
4. No duplicate GitHub URLs
5. Only GitHub-hosted URLs are accepted

This workflow cannot be run locally as-is (it uses `actions/github-script` with the GitHub API), but the validation logic (URL parsing, emoji checking, name format checking) can be tested locally with Node.js by reading `README.md` and applying the same regex patterns.

### Key gotchas

- There are no dependencies to install — no `package.json`, `requirements.txt`, etc.
- The `markdownlint-cli` npm package is installed globally for linting.
- Entries in `README.md` must maintain **alphabetical order** within each category section.
