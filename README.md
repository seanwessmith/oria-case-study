# Oria — AI workspace for project teams

> A sanitized case study of a discontinued product. The visuals and project data below are synthetic reconstructions; this repository contains no Oria source code, customer data, or production exports.

![Synthetic reconstruction of the Oria project workspace](assets/oria-workspace.svg)

Oria was an AI workspace built for architecture and project-delivery teams. It turned fragmented email, files, contacts, and integration data into a traceable view of project state, then gave users an agent that could retrieve evidence, explain what changed, and help draft follow-up work.

## The problem

Important project context rarely lives in one system. It is spread across inboxes, cloud drives, project-management tools, model files, and the memories of individual team members. Conventional search can find a document; it does not reliably explain what the document means for the project now.

Oria was designed around three requirements:

- **Unify messy evidence** without hiding where an answer came from.
- **Organize around projects and people**, not disconnected files or messages.
- **Combine AI reasoning with deterministic execution** for actions that needed to be reliable.

## What I built

I worked across product definition, customer discovery, interface design, application architecture, integrations, AI workflows, evaluation, and production operations.

The product included:

- onboarding that identified active projects from connected work data;
- project workspaces combining correspondence, files, contacts, decisions, and next actions;
- Google, Microsoft, Slack, Procore, and Autodesk Platform Services integration paths;
- a tool-using assistant that retrieved project evidence before answering or drafting;
- explicit attribution, trace, and quality gates for generated project intelligence;
- separate local and production runtimes with parity checks between them.

## System design

![Sanitized Oria system architecture](assets/oria-system.svg)

The browser application used React and TypeScript. Local development ran on Bun; production ran on Cloudflare Workers with D1-backed persistence. Imported evidence flowed through normalization, attribution, and project-intelligence stages before becoming available to retrieval tools and generated briefings.

The important architectural choice was not the model. It was the boundary between probabilistic interpretation and deterministic product behavior:

- AI proposed meaning, relationships, and drafts.
- Typed tools controlled retrieval and actions.
- Evidence references kept important claims inspectable.
- Runtime-parity and evaluation gates reduced differences between local and production behavior.

## Product decisions

### Evidence before fluency

Answers were expected to point back to project evidence. When the system could not support a claim, the desired behavior was to surface uncertainty rather than fill the gap with confident prose.

### Project context as a maintained system

Instead of treating retrieval as a one-off search, Oria maintained project attribution, people, files, and relationships as product state. This made context reusable across workspaces, briefings, and agent tools.

### Deterministic actions around an agent

The agent could reason about what to do, but permissions, validation, persistence, and external actions remained explicit application responsibilities.

### Privacy-aware observability

Analytics and traces were designed to measure product behavior without sending raw customer emails, notes, searches, document text, or chat content as event properties.

## Validation approach

Quality was evaluated at several layers:

- focused tests for ingestion, attribution, integrations, and agent tools;
- local/Cloudflare runtime-parity checks;
- database migration and schema checks;
- evidence-backed evaluation fixtures for project intelligence;
- production health, analytics, and release gates kept separate from feature completion.

## Outcome and lessons

Oria was shipped and iterated with architecture-domain input, but the product was ultimately discontinued. The work reinforced several principles I continue to use:

1. Agent quality depends as much on context contracts as model choice.
2. Enterprise AI needs provenance and lifecycle controls, not just a chat surface.
3. Integrations are product infrastructure; partial sync and stale state must be visible.
4. Reliable execution should stay deterministic even when reasoning is probabilistic.
5. A technically capable system still needs a narrow, urgent customer wedge.

## Repository boundary

This is a narrative portfolio artifact, not the original application repository. It intentionally has no open-source license and grants no license to the original Oria product code or assets.

