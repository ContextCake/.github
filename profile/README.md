<p align="center">
  <a href="https://contextcake.com">
    <img src="https://raw.githubusercontent.com/ContextCake/.github/main/profile/contextcake-og.png" alt="ContextCake - conflicts surfaced, not hidden." width="920">
  </a>
</p>

<h1 align="center">ContextCake</h1>

<p align="center">
  Federated team knowledge with cascading layer precedence for AI agents.
</p>

<p align="center">
  <a href="https://contextcake.com">Website</a>
  ·
  <a href="https://contextcake.com/demo/">Demo</a>
  ·
  <a href="https://contextcake.com/docs/">Docs</a>
  ·
  <a href="https://contextcake.com/packs/">Packs</a>
  ·
  <a href="https://github.com/ContextCake/context-cake">Open source engine</a>
</p>

## What We Build

ContextCake gives AI tools one resolved view of company policy, team decisions, and local judgment without flattening the sources that made those answers trustworthy.

Knowledge stays where teams already keep it: separate repos, bundles, and external graphs. ContextCake resolves that stack at read time, section by section, so agents can see what won, what was inherited, and where layers disagree.

## The Core Model

| Layer | Scope | What It Carries |
| --- | --- | --- |
| Personal | Only you | Drafts, notes, overrides, local judgment |
| Team | Team members | Runbooks, decisions, project practice |
| Company | Everyone | Canonical policy, standards, shared context |

Higher layers win per section. Lower layers are still retained as provenance or surfaced conflicts instead of being silently dropped.

## Current Surfaces

| Surface | Link | Purpose |
| --- | --- | --- |
| ContextCake engine | [github.com/ContextCake/context-cake](https://github.com/ContextCake/context-cake) | Dependency-free Node engine, MCP server, resolver, ingest, and write path |
| Website and docs | [contextcake.com](https://contextcake.com) | Product overview, docs, demo, and release surfaces |
| Demo | [contextcake.com/demo](https://contextcake.com/demo/) | Public walkthrough of cascade resolution |
| Console preview | [contextcake-console.pages.dev](https://contextcake-console.pages.dev) | Application UI for reading the resolved cascade |
| Packs | [contextcake.com/packs](https://contextcake.com/packs/) | Profession-specific workflow bundles built on the ContextCake model |

## Why It Matters

- Agents can distinguish policy from practice from personal overrides before they act.
- Conflicts carry source, layer, and date instead of disappearing into a clean-looking answer.
- Access control follows repo membership, so teams do not need a second permission system.
- The open-source engine stays small, auditable, and dependency-free at the root.

## For Builders

Start with the open-source engine:

```bash
gh repo clone ContextCake/context-cake
cd context-cake
npm test
node mcp-server.mjs --manifest layers.json
```

ContextCake is for teams that want AI context to be precise, candid, and inspectable.
