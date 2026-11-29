# Diagram Selection Rules

## Core diagrams (always generated)

Both skills always generate these two diagrams regardless of project type:

- **System Context** — the system as a black box: who uses it, what it connects to
- **Component** — major internal components and their relationships

## Additional diagrams (propose when warranted)

After reading the design spec or codebase, identify which of these are warranted. Propose them in a single message with one-line reasons each. Wait for user confirmation before generating.

### Application diagram
**Propose when:** Multi-app architecture — client/server split, mobile + backend, micro-frontends, or a separate CLI + API.
**Skip when:** Single-application system with no distinct client layer.

### Data/information architecture
**Propose when:** Three or more distinct data entities exist, or data flows and transformations are central to the system.
**Skip when:** Trivial data model (1-2 entities), or data persistence is not a primary concern.

### Sequence diagram
**Propose when:** Async flows, event-driven patterns, multi-step authentication, or complex API interactions. Valuable when timing or order of operations matters.
**Skip when:** Only simple synchronous CRUD with no notable interaction sequences.

### Integration diagram
**Propose when:** The system integrates with one or more external APIs, third-party services, message queues, or webhooks.
**Skip when:** No external dependencies beyond a database.

### Deployment diagram
**Propose when:** Non-trivial deployment topology — cloud infrastructure, containers, multi-region, load balancing, or specific infrastructure requirements.
**Skip when:** Simple single-server or local-only deployment.

### Additional views for codebase reviews

Evaluate these two questions independently. In the existing proposal, name the question each warranted view would answer. Render only the selections the reader confirms. A core or detailed diagram can serve a selected view when its scope, title, caption and evidence answer the question. Place that card once, near the beginning of Current Architecture, ahead of detailed views.

| View | When to propose it | What the reader should see |
|---|---|---|
| **Business architecture overview** | Roles, rules, handoffs or successive deliverables affect a material outcome, and the sources establish meaningful business relationships. A simple goal for one actor usually fits in prose. | Use business terms for the beneficiary, result, relevant capabilities or value stages and the decisive rule or record. Label relationships such as who performs an activity or what a stage delivers. Attach missing accountability to its decision in the caption. |
| **Four-domain relationship diagram** | An important judgment depends on connecting objects across domains and at least one relevant relationship has evidence. If every candidate is speculative, explain the open question in prose. | Follow one outcome across the relevant business, application, data and technology objects. Show the supported subset. Identify a consequential missing domain or endpoint beside the graph, why it matters and the evidence needed to resolve it. |

## How to propose

Send exactly one message listing warranted diagrams with one-line reasons:

> "Based on the [spec/codebase], I'd also generate:
> - **Sequence diagram** — authentication flow has 5 async steps
> - **Integration diagram** — Stripe, SendGrid, and S3 are referenced
>
> Confirm, skip any, or add others?"

Wait for the user's response before generating any diagrams.

## Validate relationship semantics

For each cross-domain edge, key object repeated across views, or edge used to justify a risk or migration:

1. Identify each endpoint by responsibility and scope. Qualify shared names (for example, a business service and a component called Approval). Name the container expanded by a C4 component view. In a cross-process overview, distinguish deployable units from their internal components.
2. Read the edge as “source — verb → target.” Verify that an examined source supports that verb in that direction between those particular objects. A component reading a table supports a read edge. Ownership requires evidence of responsibility. A shared name or list position can suggest a candidate.
3. Keep established relationships visible. For unresolved mappings, name the candidate objects and the missing fact in the caption. If sources conflict, cite both. Label consequential inferences and explain their basis.
4. Make the diagram understandable in isolation. Use its title, legend, or caption to distinguish configured topology from an observation at a specific time in a specific environment. Attribute imports, calls, deployment, and health claims to the sources that establish them. In a proposed view label the change and cite the current-state finding that motivates it.

**Codebase reports, all current-state diagrams.** For every cross-domain arrow, including arrows in core and reused diagrams, provide a matching caption entry or adjacent table row. Repeat the two named endpoints and directed verb, or use an edge label that uniquely identifies its entry. Use consistent domain-qualified names across views. Specify the project, revision or environment where it affects the assertion.

In that entry, cite an inspected source location and say exactly what it establishes about this edge. For example, for “confirmation endpoint → supports → review of a case revision,” cite the acceptance clause for the purpose and the handler for the exact revision it confirms. Other verbs, such as *writes*, *represents*, *executes on* and *persists in*, require evidence for their own direction and scope. Label consequential inference on the graph or in its keyed entry and explain the reasoning. For a conflict, cite both accounts and their scopes beside the graph and explain which conclusion remains open. Keep unresolved candidates in the caption with the missing fact and a way to resolve it.
