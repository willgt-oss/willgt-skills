# SETUP — first-run config for Spec & Impact

**Requires first:** nothing (this file is the bootstrap). **Used by:** `change-impact`, `technical-design`, `spec-package`.

Before any of the three skills does real work, read **`.willgt/skills.yaml`** at the repository root. If that file is missing, run this setup once, write the file, then continue. Say **"reconfigure spec & impact"** to ask the questions again and overwrite the file.

Skills only **read** tracker references from this file. They never call a tracker API.

---

## File schema (`.willgt/skills.yaml`)

```yaml
version: 1
spec_root: spec/                 # Q1 where spec packages live
work_tracker: none               # Q2 none | file | github-issues | jira | linear | other:<name>
work_item_ref: ""                # Q2b how a feature is named there, e.g. "GH issue #", "PROJ-123", or a file path
approval: decisions-file         # Q3 decisions-file | pr-merge | tracker-status
decisions_file: DECISIONS.md     # Q3b if decisions-file
design_depth: standard           # Q4 light | standard | full
new_technology: ask-human        # Q5 ask-human (default) | allowed-list:<file>
test_runner: auto                # Q6 auto | playwright | jest | pytest | kotlin-test | maestro | other:<cmd>
```

Commit this file with the project so every agent sees the same answers.

---

## Step 0 — collect what is already known, then ask once

Do not ask a question whose answer you can already find. Before asking anything:

1. Read `.willgt/skills.yaml` if it exists (re-run case), then look at the repo: a `spec/` or similar folder (Q1), a `DECISIONS.md` (Q3), test config files such as `playwright.config.*`, `jest.config.*`, `pytest.ini` / `pyproject.toml`, `build.gradle*`, `.maestro/` (Q6), the issue tracker named in the git remote or in the README or contributing guide (Q2), and anything the person said earlier in the conversation.
2. Show every answer you found in **one block**, each with where it came from, and mark each question you could not answer as "missing".
3. Ask for the missing ones in **one message**, with the default in parentheses. The person may also correct a found answer in the same reply.
4. Only then write the file. If nothing is missing, ask nothing except "write this?".

The questions below are the list to fill, not a script to read out one by one.

---

## Questions (the list to fill; ask only the missing ones, all in one message)

Show the default in parentheses. Accept Enter for the default. Explain each in one line.

1. **Where should spec packages live?** (default `spec/`)  
   Directory under the repo root that holds feature packages (`PRD.md`, `screen.yaml`, AC, …).

2. **Where do you track features / work items?** (`none` / `file` / `github-issues` / `jira` / `linear` / `other:<name>`)  
   Skills only store a reference string; they do not call the tracker. If not `none`, also ask **Q2b**: how a feature is named there (e.g. `GH issue #`, `PROJ-123`, or a file path) → `work_item_ref`.

3. **What counts as "approved to design/build"?**  
   - `decisions-file` — a line in a decisions file (default `DECISIONS.md`; ask path → `decisions_file`)  
   - `pr-merge` — the PR that adds/updates the PRD is merged to the base branch (detected as below)  
   - `tracker-status` — a status on the work item named by `work_item_ref`

4. **How deep should technical design go?**  
   - `light` — one page: approach, data changes, API sketch, risks  
   - `standard` — full TRD template (Interfaces, Data, Failure)  
   - `full` — TRD + OpenAPI fragment + event schemas + decision records + reuse scan

5. **New libraries or services?**  
   - `ask-human` (default) — always stop and ask the human with options  
   - `allowed-list:<file>` — only names listed in that file may be added without asking

6. **Which test runner runs acceptance tests?** (`auto` by default)  
   `auto` | `playwright` | `jest` | `pytest` | `kotlin-test` | `maestro` | `other:<cmd>`

---

## After answers

1. Create `.willgt/` if needed.
2. Write `.willgt/skills.yaml` with `version: 1` and the six answers (plus Q2b / Q3b when applicable). If the write is refused (a guard or another tool blocks it), do not fail: print the exact file content in a code block, say the path, ask the person to save it, and carry on with the answers held in the conversation.
3. Tell the user the path and that they can re-run setup with **"reconfigure spec & impact"**.
4. Resume the original skill request using the new config.

---

## Defaults (Enter on every question)

```yaml
version: 1
spec_root: spec/
work_tracker: none
work_item_ref: ""
approval: decisions-file
decisions_file: DECISIONS.md
design_depth: standard
new_technology: ask-human
test_runner: auto
```

---

## Base branch

Wherever a skill says "the base branch", detect it; never assume `main`:

1. `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/` prefix);
2. else `main` if that branch exists;
3. else `master` if that branch exists;
4. else ask the person.

Say which branch you found when it matters (for example in a gate result).

---

## When a file write is refused

Any record a skill writes (`.willgt/skills.yaml`, impact records, decision records, reuse scans, spec-package files) can be refused by another tool, such as a guard or a permission rule. A refusal never loses work: print the exact file content in a code block, give the full path, ask the person to save it (or to allow the write and say so), and continue from the content held in the conversation. Do not retry the same write in a loop and do not write the content somewhere else without saying so.
