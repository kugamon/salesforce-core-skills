# Contributing

This collection is maintained by Kugamon. Outside pull requests aren't accepted, but issues are welcome — and the most useful ones become eval cases.

## Reporting a problem or suggesting a skill

Open an [issue](https://github.com/kugamon/salesforce-core-skills/issues):

- **Bug report** — the template asks for the prompt, the org shape (managed-package-heavy? empty?) and what went wrong. Good reports are added to `evals/evals.json` and fixed against a live org.
- **Skill request** — for live-org admin and operations work the collection doesn't cover yet (see the README's [When to use this collection](README.md#when-to-use-this-collection-and-when-not-to) section; greenfield development topics belong in Salesforce's official library).

Never include secrets, org identifiers or customer data.

The MIT license lets you fork and adapt the skills for your own use.

## Maintainer notes

How Kugamon keeps the collection consistent and every skill behaviorally tested against a live org ([evals/](evals/)).

### Ground rules

1. **Read the house conventions first.** Skills follow a consistent shape: frontmatter (name matching the directory, `plugin: salesforce-core`, `argument-hint`, `metadata.version`, `metadata.minApiVersion`), a dispatch table, phased workflows, an execution-modes reference with the Tool-name mapping preamble, cross-skill handoffs, and per-skill README/CREDITS/LICENSE. Copy an existing skill's structure (sf-debug is a good model).
2. **Tool names are conventions, not literals.** Never hardcode a specific MCP server's tool names in workflow steps — write against the capability conventions documented in every skill's `references/execution-modes.md`.
3. **No fabrication, no vendor lock.** Skills must work against any Salesforce MCP server, handle managed-package orgs honestly (hidden bodies are N/A, never scored), and degrade predictably in headless runs.
4. **Validation must pass:** `python3 scripts/validate_skills.py` from the repo root — CI runs it on every push and pull request. New skills need an entry in `evals/evals.json` (a realistic prompt + expected behaviors).
5. **Scoring rubrics need evidence.** If your skill scores things, every deduction must be itemizable with line-level evidence. Validators must fail (nonzero exit) on critical findings and never print quality adjectives beside a FAILED verdict.

### Commit and PR titles

**Titles follow [Conventional Commits](https://www.conventionalcommits.org/)** (CI checks PR titles): `<type>(<scope>): <description>` where type is one of build, chore, ci, docs, feat, fix, perf, refactor, revert, style, test, and scope is usually a skill name. Examples: `feat(sf-orgdiff): add package-version comparison`, `fix(sf-apex): validator no longer scores managed bodies`, `docs: clarify headless approval rules`. Append `!` before the colon for breaking changes.

### Change checklist (also in the PR template)

- [ ] `scripts/validate_skills.py` passes locally
- [ ] New/changed skills keep the Tool-name mapping convention (no literal connector tool names in workflows)
- [ ] evals.json updated for new skills
- [ ] No secrets, org identifiers, or customer data anywhere (sample data must be synthetic)
- [ ] Version bumped in both manifests if behavior changed
- [ ] PR title follows Conventional Commits (CI enforces it)

### Releases (automated)

Merges to `main` that touch `plugins/**`, `sample-data/**`, `scripts/**`, or `evals/evals.json` trigger the release workflow. It reads the Conventional Commit titles since the last tag and decides:

| Commit types since last tag | Result |
| --- | --- |
| `feat` | minor bump (2.1.0 → 2.2.0) |
| `fix`, `perf`, `refactor` | patch bump (2.1.0 → 2.1.1) |
| `!` or `BREAKING CHANGE` in the body | major bump (2.1.0 → 3.0.0) |
| only `docs`, `chore`, `ci`, `style`, `test`, `build` | **no release** — they ride along in the next real one |

The workflow validates the repo, bumps both manifests, updates the changelog, tags, and publishes release notes grouped by type — so commit titles are the release notes. Write them for the person reading the release, not for yourself.

Preview without releasing: Actions → Release → Run workflow (dry run is the default), or locally:

```sh
python3 scripts/release_version.py --dry-run
```

## License

MIT — see [LICENSE](LICENSE). Portions of this project derive from MIT-licensed work with preserved attributions — keep CREDITS.md files accurate.
