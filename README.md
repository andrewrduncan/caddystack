# Caddystack

> An agentic solution harness that turns business requirements, written in plain language, into automated, agent-driven workflows.

Named with a nod to *Caddyshack*. A caddy carries the bag, knows the course and advises the player, but the player still takes the shot. Caddystack does the same for business users: agents handle the technical work of designing, wiring and running a workflow, and people stay in charge of the decisions that matter.

**Status:** pre-alpha, design phase. Nothing is built yet. This repo currently holds the project's overview and its [LLM Wiki](wiki/index.md), where features, architecture and technology choices are being worked out before the harness and tools are built.

---

## The problem

Organizations know what they want automated, but turning "when a new vendor invoice arrives, check it against the PO, flag anything over 5% and get a manager to approve it" into a working system takes developers, integration work and a lot of glue code. Every workflow rebuilds the same pieces: connecting to systems, branching on decisions, pausing for human approval, handling errors.

## What Caddystack does

1. **Takes requirements in human speak.** A non-technical user describes the process they want. Agents ask clarifying questions and turn the description into a structured workflow definition.
2. **Builds the workflow from repeatable patterns.** Integrations, decision points, human-in-the-loop steps and agent capabilities are built-in patterns that can be configured and chained, not custom code.
3. **Runs on any backend through providers.** Every capability a workflow uses goes through a provider abstraction, so the same workflow can run against a local database today and Databricks or Salesforce tomorrow without changing.
4. **Stays customizable.** Developers can add patterns, providers and tools; business users can adjust workflows without touching code.

## Core concepts

### Providers

A **provider** is an abstract contract for a category of capability. It defines everything a workflow might want to do with that capability, and says nothing about how it is done. Concrete **backings** implement the contract for a specific technology.

| Provider | What it abstracts | Example backings |
|---|---|---|
| `DatabaseProvider` | Query, insert, update, delete, schema, transactions | SQLite, PostgreSQL, SQL Server, Databricks, Salesforce, Snowflake |
| `StorageProvider` | Files and blobs: read, write, list, move, metadata | Local filesystem, S3, Azure Blob, SharePoint, Google Drive |
| `AgentProvider` | Running an LLM agent with tools, context and memory | Claude, other hosted models, local models |
| `MessagingProvider` | Sending and receiving notifications | Email, Slack, Teams, SMS |
| `HumanTaskProvider` | Asking a person to approve, decide or supply input | Web inbox, Slack/Teams approvals, email links |
| `SecretsProvider` | Credentials and keys | OS keychain, environment, Vault, cloud key stores |
| `EventProvider` | Triggers and queues | Schedules, webhooks, file watchers, message queues |

Workflow code only ever talks to the provider. Swapping the backing is configuration, not a rewrite. The full list is still being defined: see [Providers](wiki/concepts/providers.md).

### Flow patterns

Workflows are assembled from a small set of built-in, composable patterns:

- **Integration**: read from or write to an external system through a provider.
- **Decision point**: branch on a rule, an expression or an agent's judgment.
- **Human in the loop**: pause, ask a person, and resume with their answer, with timeouts and escalation.
- **Agent capability**: hand a step to an agent with a goal, tools and guardrails.
- **Transform**: map, filter, validate and reshape data between steps.

See [Flow patterns](wiki/concepts/flow-patterns.md).

### Agents building agent workflows

Caddystack uses agents at two levels:

- **Design time**: agents interview the user, draft the workflow, pick patterns and providers, and explain what they built in plain language.
- **Run time**: agents carry out steps inside the workflow where judgment is needed.

## Technology goals

- **Runs anywhere**: Linux, macOS and Windows, local or cloud.
- **Proper object-oriented design**: providers, patterns and backings are real interfaces and classes, with inheritance and composition where it helps.
- **Parsed logic**: workflow definitions, rules and expressions can be written as data or a small DSL and parsed and evaluated at run time.
- **Standard interchange**: JSON, XML, YAML, RPC (gRPC, JSON-RPC), REST and MCP are first-class.

The language and framework choice is still open. See [Technology stack decision](wiki/decisions/0001-technology-stack.md).

## Repository layout

```
README.md            this overview
CLAUDE.md            rules for agents that maintain the wiki
raw/                 source material: meeting notes, transcripts, research (never edited)
wiki/
  index.md           catalog of every wiki page
  log.md             append-only record of wiki changes
  concepts/          the ideas Caddystack is built on
  decisions/         architecture decision records (ADRs)
  topics/            features, open questions, research notes
```

## The LLM Wiki

Design knowledge for this project lives in an **LLM Wiki**: a set of markdown pages that agents (and people) keep up to date as decisions are made. Source material goes into `raw/` untouched; agents read it and update the pages in `wiki/`, keeping `wiki/index.md` and `wiki/log.md` current. The rules are in [CLAUDE.md](CLAUDE.md). Start at the [wiki index](wiki/index.md).

## Roadmap

- [x] Project overview and LLM Wiki
- [ ] Feature inventory
- [ ] Architecture: runtime, workflow model, provider model
- [ ] Technology stack decision
- [ ] Provider contracts, first draft
- [ ] Workflow definition format and parser
- [ ] Harness MVP: one workflow end to end with local backings
- [ ] Design-time agent: requirements to workflow
