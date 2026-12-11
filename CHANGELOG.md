# CHANGELOG

## [0.1.6] — 2026-12-10
- Removed the packaged icon image: the Claude directory accepts images in a plugin only from verified organizations.

## [0.1.5] — 2026-12-08
- Setup collects every answer it can find first (the repository, an earlier `.willgt/skills.yaml`, the conversation), shows them in one block, and asks only for the missing ones in one message.
- If a file the skills write is refused by another tool, they print the exact content and ask the person to save it, so no work is lost.
- `change-impact` always searches the code and tests for the touched names and paths when the specs give few or no links, and says which links came from specs and which from code.
- A protected test can be a plain test file path (with an optional test name), not only a spec-package AC id.
- "Tests written by someone other than the builder" now says what to do when one AI does everything: a separate helper session or subagent writes them, or the person approves the tests before the build. Record which in the pull request text.
- The base branch is detected (`origin/HEAD`, else `main`, else `master`, else ask) instead of assumed to be `main`.

## [0.1.4] — 2026-12-05
- Directory submission: the plugin now ships only Markdown, text, JSON, YAML and image files. The spec-package template checker script (`evals/check-templates.py`) is no longer shipped; the skill says to check each template field by field against the template check in `FORMAT.md`.
- The `ac.feature` template is now `templates/ac.feature.md` (Markdown, with the Gherkin in a fenced block). A project's own `ac.feature` stays a plain Gherkin file.
- README shows the right version.

## [0.1.3] — 2026-10-20
- Re-run setup phrase is now "reconfigure spec & impact".
- README: "Use it in Cursor" with tested results.

## [0.1.2] — 2026-10-20
- Directory display name: **Spec & Impact** (plugin id stays `willgt-skills`).
- Added `PRIVACY.md`.

## [0.1.1] — 2026-10-20
- Plugin icon added.
- Skills no longer pre-approve tools (`allowed-tools` removed); Claude asks before shell commands and file writes as usual.
- RUNNERS.md: Playwright runner described without a download-and-run command.

## [0.1.0] — 2026-10-20
- Initial public staging of change-impact, technical-design, and spec-package.
- Apache-2.0, Created by WillGT, Claude plugin marketplace manifests.
