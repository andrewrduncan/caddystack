# Vision

Caddystack is an agentic solution harness: it uses agents to help non-technical people turn business requirements, described in plain language, into automated workflows that agents and systems carry out. Source: [kickoff](../../raw/2026-12-05-kickoff.md).

## Who it is for

- **Business users** who know the process and want it automated, without writing code.
- **Builders and integrators** who extend the platform with new providers, backings and patterns.
- **Operators** who deploy and run workflows and need them observable, auditable and safe.

## Principles

1. **Plain language in, working workflow out.** The design-time agent does the translation and explains its choices back in plain language.
2. **Patterns over custom code.** Integration, decisions, human-in-the-loop and agent steps are reusable, configurable patterns. See [Flow patterns](flow-patterns.md).
3. **Code to the provider, never the backing.** Workflows depend on abstract capabilities. See [Providers](providers.md).
4. **Humans keep the decisions that matter.** Approval and escalation are built in, not bolted on.
5. **Runs anywhere.** Linux, macOS, Windows; local, cloud or hybrid.
6. **Open interchange.** JSON, XML, YAML, RPC and MCP are first-class.
7. **Customizable at every layer.** Users adjust workflows; developers add patterns and providers.

## Two roles for agents

| | Design time | Run time |
|---|---|---|
| Job | Interview the user, draft and refine the workflow | Perform steps that need judgment |
| Output | A workflow definition | Step results, decisions, artifacts |
| Human role | Reviews and approves the design | Approves gated steps, handles escalations |
