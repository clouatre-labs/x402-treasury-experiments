# AGENTS.md

## Project overview

<!-- One paragraph: what this repo does, who uses it, primary language/framework. -->
<!-- Example: "Rust MCP server for code structure analysis using tree-sitter" -->

## Stack & Commands

<!-- Fill in: language/runtime, package manager, key frameworks -->

```
# build:  <fill in>
# test:   <fill in>
# lint:   <fill in>
# format: <fill in>
```

## Labels and Milestones
- Label each issue and PR with its Conventional Commits type (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `perf`) plus any domain label
- Milestones are theme-based with a due date; close a milestone when its last issue closes; carry-over work moves to the current quarter milestone (e.g. `Q4 2026`)

## Development standards

- GPG sign and DCO sign-off: `git commit -S --signoff` (every commit)
- Treat all repositories as public; no secrets, API keys, credentials, or PII
- Actions pinned to SHA (not tags); actionlint recommended for local workflow validation
- Training data is stale: verify APIs and versions against installed packages or docs

## Testing

- One happy path and one edge case per behavior; no redundant variations
- AAA pattern (Arrange, Act, Assert); keep each test focused and short

## Design references

<!-- Link internal docs the AI agent should read before implementing:
- ARCHITECTURE.md (if it exists)
- Any API spec or data model doc
-->

## Do not

- Add dependencies without justification in the PR description
- Implement features not specified in the assigned issue
- Modify files outside the scope of the assigned issue
<!-- Add project-specific constraints here -->

## Issues and pull requests

Before writing an issue or PR body, run `gh repo view --json issueTemplates,pullRequestTemplates` and fill in every heading of the matching template. Templates are inherited from [clouatre-labs/.github](https://github.com/clouatre-labs/.github), so this repo has no copies.
