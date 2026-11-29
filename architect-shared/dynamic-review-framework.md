# Dynamic Review Framework

Use this framework during extraction and evaluation. The principles document supplies the evaluation criteria.

## Inputs

- Review type: `design` or `codebase`
- Structured evidence summary produced by the public skill workflow
- Full text of `architecture-principles.md`

## Collect evidence before releasing raw inputs

For a claim that supports a major finding, key diagram edge, or migration recommendation, retain its object, statement, and scope in the working summary. Include environment, time, version, role, or path when it limits the conclusion. Record **what kind of claim it is** (design intent, implementation fact, runtime observation) separately from **how well it is supported** (supported, inferred, conflicted, unknown). Label reviewer proposals as recommendations.

Attach a source anchor and what it establishes: file and section for prose, path and symbol or line for code, environment and record location for observations. Preserve both source anchors when they conflict and identify the affected decision. Attach unknowns to a specific object, relationship, or question, naming the missing evidence. Continue with the supported parts of the review.

Use these perspectives as questions while reading. The report sections still come from the principles file.

| Perspective | What the reviewer should establish |
|---|---|
| Business | Who needs which outcome, who is accountable, and which rules or value stages determine success? Approval authority, an approved record, and a completed signature each require distinct evidence. |
| Application | Which component owns the responsibility? Which entry point, wiring, contract, or call site establishes its interface and collaboration? Co-listed services are candidates for investigation. |
| Data | How is a logical object identified and how does its lifecycle end? Separate reads, write permissions, ownership, and consistency responsibility. Explain mappings from physical tables to business concepts. |
| Technology | Which platform hosts each runtime unit and which communication boundaries does it cross? Attribute configured topology and observed state to the corresponding environments and records. |

For a small CLI, a sentence on its user, goal, and application boundary may suffice. For multiple applications, trace one consequential outcome through the relevant perspectives. Investigate a particular entry point, branch, state change, or result only as far as the review decision requires and the allowed sources support.

### Business outcomes in a codebase review

Start with a result that matters to a beneficiary. Read the brief, role mandate or acceptance record that defines the deliverable and what counts as success in this project or exercise. Trace the relevant entry point, contract or state transition. A run record can establish what happened on a particular occasion. If business documentation is missing, describe the visible action and qualify any inferred purpose.

Carry the following into the business narrative at a level of detail proportionate to the question:

- Name the beneficiary, deliverable and acceptance boundary. Describe a capability in terms of what participants can accomplish. Show value stages through the outputs handed from one stage to the next. Include an individual procedure step when it explains a rule or handoff.
- Separate the actor who performs an action, the role authorized to decide, and the role accountable for the outcome. Identify the source for each consequential responsibility. Attach a missing fact to the specific decision and name what would settle it.
- Identify the business object, the change that marks completion, the evidence for it and any exception that affects the conclusion. For example, a confirmation write can record who reviewed a revision. A mandate can establish accountability for its quality. A run and result can establish execution and its outcome.

Retain that account, its source anchors and its open questions in the report even if the reader declines optional views. During summarization retain each cross-domain assertion with the scoped identities of both endpoints, its verb, and the evidence for that particular relationship. Reuse that association wherever a finding depends on the edge.

## Derive Review Sections

1. Treat each `##` heading in `architecture-principles.md` as a candidate section.
2. A candidate section includes all content from that `##` heading until the next `##` heading.
3. If the section contains `**Review role:** Reference only`, do not evaluate it and do not create a report section for it.
4. If the section contains `**Review role:** Evaluation`, evaluate it.
5. If `Review role` is missing, evaluate it.
6. If the section contains `**Applies to:** design`, evaluate it only for design reviews.
7. If the section contains `**Applies to:** codebase`, evaluate it only for codebase reviews.
8. If the section contains `**Applies to:** design, codebase`, evaluate it for both.
9. If `Applies to` is missing, evaluate it for both.
10. If `Applies to` contains an unrecognized value, evaluate it for both and include a warning in the report generation notes.

If no reviewable sections remain after filtering, halt with:

`ERROR: No reviewable sections found in architecture-principles.md. Check Review role and Applies to markers. Stopping.`

## Evaluate Sections

Evaluate each applicable section in the order it appears in `architecture-principles.md`.

For each section:

1. Use the section heading as the report section title.
2. Use the section content as criteria. Treat bullets under `Check for`, `Signals of violation`, `Signals of concern`, `Impact`, examples, and explanatory paragraphs as evaluation guidance.
3. Compare criteria against the scoped claims in the evidence summary. Keep qualifications and counterevidence with the findings they affect.
4. Produce findings classified as:
   - `Strength` — a well-made architectural decision
   - `Concern` — a potential issue worth addressing
   - `Risk` — a significant architectural problem
5. Prefer specific evidence from the reviewed spec or codebase over generic best-practice statements.
6. Do not invent findings when there is no evidence. If the section applies but there are no material findings, emit one neutral finding:

```html
<div class="finding strength">
  <span class="badge badge-strength">No material findings</span>
  <div class="finding-text">
    <strong>No material findings</strong>
    <p>The available evidence did not reveal notable strengths, concerns, or risks for this area.</p>
  </div>
</div>
```

Use this neutral block only when a section applies and the review has enough evidence to say there were no material findings. If the input lacks enough evidence for an important section, use a Concern describing the missing evidence instead.

## Generate Anchors

Create section IDs from headings:

1. Lowercase the heading.
2. Replace any sequence of non-alphanumeric characters with a single hyphen.
3. Trim leading and trailing hyphens.
4. If the resulting ID is empty, use `section`.
5. If an ID duplicates an earlier ID, append `-2`, `-3`, and so on.

Examples:

| Heading | Anchor |
|---|---|
| Security | `security` |
| Cost Efficiency (FinOps) | `cost-efficiency-finops` |
| API Architecture | `api-architecture` |
| Architecture Fitness Metrics | `architecture-fitness-metrics` |

## Generate Report Sections

For every evaluated section, create:

```html
<section id="{generated-anchor}">
  <h2>{Section heading}</h2>
  <div class="findings">
    {finding blocks}
  </div>
</section>
```

Each finding block must use the structure defined in `html-template.md`.

## Generate Navigation

Add one nav link for each evaluated section:

```html
<a href="#{generated-anchor}">{Section heading}</a>
```

Design review navigation order:

1. `#summary`
2. `#diagrams`
3. dynamic criteria sections in principles order
4. `#recommendations`

Codebase review navigation order:

1. `#current`
2. dynamic criteria sections in principles order
3. `#recommended`

## Synthesize Recommendations

Recommendations must synthesize across all evaluated criteria sections, not only the original Architecture/Security/Scalability/Reliability domains.

Prioritize:

1. Risks that threaten correctness, security, operability, or delivery.
2. Concerns that unlock multiple quality attributes.
3. Missing decisions that block implementation or safe operation.
4. Strengths that should be preserved during refactoring or implementation.

Tie each priority recommendation to its finding and describe a verifiable scenario: the triggering condition, expected response, and what the reader can observe. When the sources leave a threshold open, identify the observation that would inform the decision.

## Context Release

After evaluation, discard the full text of `architecture-principles.md` and `dynamic-review-framework.md` from active context. Carry forward only:

- evaluated section headings
- generated anchors
- warnings
- classified findings per section with scoped evidence, source anchors, and relevant counterevidence
- synthesized recommendation inputs
