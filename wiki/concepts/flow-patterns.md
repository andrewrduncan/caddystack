# Flow patterns

Workflows are built by configuring and chaining a small set of built-in patterns. Each pattern is a reusable step type with a defined configuration, inputs, outputs and error behavior. Patterns use [providers](providers.md) to do their work. Source: [kickoff](../../raw/2026-12-05-kickoff.md).

## Core patterns (draft)

| Pattern | Does | Uses |
|---|---|---|
| **Trigger** | Starts a run: schedule, webhook, file arrival, message, manual | `EventProvider` |
| **Integration** | Reads from or writes to an external system | Any provider |
| **Transform** | Maps, filters, validates and reshapes data | Expression engine |
| **Decision point** | Branches on a rule, an expression or an agent's judgment | Expression engine, `AgentProvider` |
| **Human in the loop** | Pauses for approval or input, with timeout, reminders and escalation, then resumes | `HumanTaskProvider` |
| **Agent capability** | Gives an agent a goal, tools and guardrails, and returns a structured result | `AgentProvider` |
| **Parallel / join** | Runs branches at once and waits for all, any or N | Runtime |
| **Loop / map** | Repeats a step over a collection | Runtime |
| **Sub-workflow** | Calls another workflow as a step | Runtime |
| **Error handling** | Retry, fallback, compensate, alert | Runtime, `MessagingProvider` |

## Chaining

- Each step's output is typed data available to later steps.
- Steps reference earlier outputs through expressions (the "parsed logic" requirement).
- Long-running runs (waiting days for an approval) must survive restarts, so run state is persisted. **Open:** durable execution model.

## Workflow definition

A workflow is stored as data (JSON or YAML, possibly with a small DSL for expressions), so the design-time agent can write it, people can read it and it can be versioned. **Open:** exact format; see [open questions](../topics/open-questions.md).
