# Output Contract — architect-codebase-review

This document is the stable interface specification for `architect-codebase-review`. Orchestrating skills and downstream consumers can rely on this contract across minor updates to the skill's workflow.

---

## Output path

```
docs/architecture/review/YYYY-MM-DD-<project>-codebase-architecture.html
```

- `YYYY-MM-DD` is the date the skill was run (ISO 8601)
- `<project>` is derived using the **project name derivation** rules below
- The file is always written relative to the directory where the skill is invoked (the codebase root)

## Project name derivation

The skill checks these sources in order and uses the first match:

1. `name` field in `package.json` at the codebase root
2. Module name in `go.mod` at the codebase root (the part after `module `)
3. `name` field in `Cargo.toml` at the codebase root
4. The root directory name

**Sanitization:** Before using the derived name in the file path, the skill strips: `/`, `\`, `..` sequences, null bytes (`\0`), and leading dots. If the name is empty after sanitization, the skill falls back to the root directory name.

## Guaranteed HTML section IDs

The output HTML file is guaranteed to contain these wrapper anchors, in this order relative to dynamic criteria sections:

| Section ID | Content |
|---|---|
| `#current` | Current architecture diagrams and narrative |
| dynamic criteria anchors | One section per applicable reviewable `##` heading in `architecture-principles.md`, in document order |
| `#recommended` | Recommended architecture diagrams and numbered migration steps |

The Current Architecture narrative identifies the business outcome, its scoped acceptance evidence and any material uncertainty. The business architecture overview and four-domain relationship diagram are independently proposed and confirmed. When selected, they appear near the beginning of this section before detailed views. An existing card can serve either question when its title, caption and evidence suffice.

Every cross-domain arrow in a current-state diagram has a matching caption entry or adjacent table row that identifies the directed relationship, cites the inspected source and explains what it establishes. Inferences and conflicts carry their qualifications. The report can show a partial mapping and identify the missing evidence beside it.

Dynamic criteria anchors are generated from headings by lowercasing, replacing non-alphanumeric sequences with `-`, trimming leading/trailing `-`, and appending `-2`, `-3`, and so on for duplicates.

Examples:

| Principle heading | Generated anchor |
|---|---|
| `Security` | `#security` |
| `Cost Efficiency (FinOps)` | `#cost-efficiency-finops` |
| `API Architecture` | `#api-architecture` |

## Side effects

The skill takes exactly these filesystem and tool actions, in this order:

1. **Read-only:** Reads files within the codebase root (source files, manifests, architecture docs)
2. **Read-only (optional):** Queries CodeGraph MCP tools (`codegraph_status`, `codegraph_files`, `codegraph_context`, `codegraph_explore`, `codegraph_impact`) if a CodeGraph index is available in the codebase root; falls back to source/manifest reads if it is not
3. **Read-only:** Reads `../architect-shared/architecture-principles.md`, `../architect-shared/dynamic-review-framework.md`, `../architect-shared/diagram-selection.md`, and `../architect-shared/html-template.md`
4. **Write:** `mkdir -p docs/architecture/review` — creates the output directory if it does not exist
5. **Write:** Writes the HTML report to the output path (overwrites if a file at that path already exists)

**No source files are ever modified.** All reads are read-only. The only writes are the mkdir and the HTML file.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `target-directory` | No | Current working directory | The codebase root to review |

## Known limitations

- No machine-parsable output format — output is HTML only
- Input size limit: for codebases >50k LOC, the skill uses summarization rather than full reads; the report will note this
- The `Agent` tool is used for sub-tasks; Agent scope is limited to read operations within the codebase root
- Structural analysis (module relationships, circular dependencies, coupling) uses CodeGraph if available in the target project; otherwise it is inferred from file paths and grep, which is less precise. The report's Current Architecture section discloses which path was used.
