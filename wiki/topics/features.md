# Feature inventory

Candidate features, gathered before they are organized and prioritized. Nothing here is committed yet.

## Design time

- Conversational requirements capture: the agent interviews the user in plain language.
- Requirements to workflow: draft a workflow definition from the conversation.
- Plain-language explanation of any workflow, and a visual view of it.
- Validation: missing inputs, unreachable steps, providers without backings.
- Simulation / dry run with sample or mocked data.
- Templates and a pattern library.

## Run time

- Workflow engine with durable, resumable runs.
- Triggers: schedule, webhook, file, message, manual.
- Human task inbox with approvals, reminders and escalation.
- Retries, error handling and compensation.
- Versioning of workflows and running in-flight runs on their original version.

## Providers and extensibility

- Provider contracts and capability declarations ([Providers](../concepts/providers.md)).
- Backing plug-in model and SDK.
- Connection and secrets management.
- MCP: consume MCP servers as tools; expose workflows as MCP tools.

## Operations and governance

- Tracing and audit log of every step, provider call and agent decision.
- Cost tracking for agent and provider usage.
- Roles and permissions.
- Guardrails: data access limits, approval requirements, policy checks.
- Deploys on Linux, macOS, Windows; local, container and cloud.

## Interfaces

- CLI
- Web UI for business users
- API (REST and RPC)
