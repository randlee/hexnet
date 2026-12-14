# Design: hexnet-reviewer, its HTML report, and repo context in `.sc/hexnet/`

Status: Proposed (draft). Ported from Hexide's design doc (`docs/design/hexide-reviewer.md` at commit 23d8b21 on 12 Dec 2026), with the names and terms changed for .NET. Names marked *(proposed)* are the owner's to decide. Implemented in this port: `plugins/hexnet/` (fragments, the two agent templates and their registry, the `hexnet-reviewing` skill with its sc-compose report templates, render script, example and tests).


## 1. The hexnet-reviewer agent

It is read-only and lives in this repository. It reviews one scope, which can be assemblies, paths, a PR or a plan, at one revision.

**Reads, in this order:**
1. the repo's `.sc/hexnet/` (section 3);
2. this repository's README defaults and the guidelines that apply;
3. the code at the given revision.

**Returns** exactly one fenced `json` block, with nothing outside it. Schema *(`hexnet-review/2`, the same schema as `hexide-review/2`)*:

```json
{
  "schema": "hexnet-review/2",
  "repo": "owner/name",
  "revision": "<commit sha>",
  "scope": ["src/Example"],
  "context_read": [".sc/hexnet/context.md", ".sc/hexnet/exception.yaml"],
  "findings": [
    {
      "id": "F1",
      "kind": "violation | simplification | extensibility | question",
      "rule": "default 7 | guideline:deterministic-tests | ...",
      "file": "src/Example/Runner.cs",
      "line": 389,
      "evidence": "the code, quoted exactly",
      "why": "in Hexnet's standard terms",
      "fix": "the smallest change that fixes it",
      "exceptions_considered": ["X3"],
      "confidence": "high | medium | low"
    }
  ],
  "exceptions_applied": [{"id": "X3", "suppressed": "what it would have reported"}],
  "not_checked": ["what was out of reach, and why"]
}
```

**Rules for the reviewer:**
- An empty `findings` list is a valid result.
- A finding that proposes deleting something needs evidence that nothing uses it, checked across the consuming repositories named in `.sc/hexnet/context.md`, not only this repository. Unused inside a library or framework repo doesn't mean dead.
- A `simplification` finding is the first check from the architect role: code that needn't exist, guards against what a dependency already prevents, or a limit met by moving code elsewhere.
- No finding without a file, a line and quoted evidence. Every exception it applies is listed, so a suppression is never silent.

## 2. The HTML report

This follows the pattern plan-anchor and judge-jev already use: sc-compose templates render a series of XHTML panels and a page. See judge-jev's `templates/quality-panels/` (#152) and plan-anchor's `references/html-reporting-guidelines.md`.

- **Templates (in this repo):**
  - `finding-panel.xhtml.j2`, one panel per finding;
  - `summary-panel.xhtml.j2`, with counts by kind and rule, the exceptions applied, and what wasn't checked;
  - `report-page.xhtml.j2`.

  A small render script *(proposed `hexnet_report.py`)* takes the review JSON and renders it with sc-compose. Every panel must parse as well-formed XHTML.
- **Where reports go:** the `reports_dir` key in `.sc/hexnet/settings.yaml` *(proposed)*, relative to `.sc/`'s parent. The default is `site/reports/hexnet` *(proposed)*, the same shape as plan-anchor's `.sc/plan-anchor/settings.yaml`.
- **Naming and sources:**
  - Each report is named `YYYYMMDD-HHMMSS-review-<subject>`, with `-2`, `-3` added on a clash.
  - The review JSON is saved beside the page, in `<name>/sources/`.
  - The report is added as the newest entry in `<reports_dir>/index.html`.
- **Wording:**
  - The header carries the title, "Generated: … UTC", the revision and the scope.
  - Agent text is labelled "written by the hexnet-reviewer agent".
  - Each panel has a "Copy JSON" and a "Copy Context" button.
  - The page ends with the reply line "Reply e.g.: accept F1-F4, reject F5, change F6 to: <text>".
- **Test:** render a fixed review JSON, check it is well-formed, and check every finding has a panel. No model call is needed.

## 3. Repo context in `.sc/hexnet/`

Everything for Hexnet in a repository lives in one folder, `.sc/hexnet/`: the report settings (section 2) and the repo context. There is no separate `.hexnet/` folder. It is read by both the architect and hexnet-reviewer before they look at code. It is data, not code, and the owner or the architect writes it. Files *(proposed names)*:

- **`.sc/hexnet/context.md`:** what the repository is, its layers and assemblies, who consumes it outside the repository (named repositories), and what deliberately exists for those consumers. Example: "Example.Core is a framework; its assemblies are used by consuming repositories, not only inside this repo."
- **`.sc/hexnet/exception.yaml`:** one entry per rule or exception:

  ```yaml
  - id: X1
    applies_to: src/Example.Db.Sqlite
    rule: minimal (default 13)
    statement: Do not remove src/Example.Db.Sqlite, even though nothing in this repository references it.
    reason: It will be used by template consumers and integrated into Example.Core more thoroughly in the future.
    source: owner decision, 2026-12-01
  ```

  An exception without `reason` and `source` is invalid. The reviewer quotes the id whenever it suppresses a finding.

How it fits with the defaults: a repo-level exception is the "departure, stated with its reason" that the README already allows (The defaults). It lives in one place per repository.

## 4. Agents: composed from one source, not copied

| Agent | Role |
|---|---|
| `hexnet-design-architect` | The standing architect across leads and repos ([template](../../plugins/hexnet/agents/hexnet-design-architect.md.j2)) |
| `hexnet-reviewer` | Read-only review that returns fenced JSON, plus the HTML report (sections 1 and 2) |

**No copying.**
- Text the agents share lives once, as fragments in `plugins/hexnet/fragments/`:
  - the Hexnet definition line;
  - the first check ("does this need to exist?");
  - the `.sc/hexnet/` reading rule;
  - the growth checks and the review rules.
- Each agent file is an sc-compose `.j2` template that includes the fragments it needs and adds only its own role text.
- The rendered agents under `plugins/hexnet/agents/` are committed build output of the templates, regenerated by `scripts/render-hexnet-agents.py` at the marketplace version; a test and CI fail if they differ from a fresh render.
- The test: render each agent from its template, then check that every shared fragment appears exactly once and unchanged.
- Hexnet's fragments start as a copy of Hexide's and will diverge (owner, 12 Dec 2026: Hexnet and Hexide will diverge).
- Not carried over from Hexide's design: its section 4 also covers the hexide-bd agents (`hexide-bd-architect`, `hexide-bd-reviewer`), which include Hexide's fragments at a pinned version and are pulled when a wheel is built. Hexnet has no bd counterpart, so that material is left out on purpose.

## 5. Open for the owner

1. **Names:** the schema id, `.sc/hexnet/settings.yaml` with `reports_dir`, the default report folder, the `.sc/hexnet/` file names, the render script, and the fragments folder.
2. **Installation:** hexnet-reviewer, its templates and the fragments live here. Answered for Claude Code only: the repository is a plugin marketplace (`/plugin marketplace add randlee/hexnet`, then `/plugin install hexnet@hexnet`). Whether other repositories get them another way is still open (plugin: https://github.com/randlee/hexnet/issues/10).
