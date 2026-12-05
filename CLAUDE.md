# Caddystack: agent instructions

This repo is in its design phase. The main artifact is the **LLM Wiki** in `wiki/`. Read `README.md` for the project overview and `wiki/index.md` for the current state of the design.

## How the wiki works

- `raw/` holds source material: meeting notes, call transcripts, research, pasted documents. **Never edit files in `raw/`.** Add new ones named `YYYY-MM-DD-short-topic.md`.
- `wiki/` holds the maintained pages. Agents write and update them; people read and correct them.
- `wiki/index.md` lists every page with a one-line summary. Update it whenever a page is added, renamed or removed.
- `wiki/log.md` is append-only. Add one entry per change session: date, what was ingested or changed, which pages were touched.

## Page types

| Folder | Holds | Notes |
|---|---|---|
| `wiki/concepts/` | Core ideas: providers, flow patterns, workflow model | Describe what is, not history |
| `wiki/decisions/` | Architecture decision records, numbered `NNNN-title.md` | Status: Proposed, Accepted, Superseded. Never delete; supersede |
| `wiki/topics/` | Feature inventory, open questions, research | Can be messy; promote settled content to concepts or decisions |

## Page conventions

- Start each page with a `# Title`, then a one-paragraph summary.
- Link related pages with relative markdown links, e.g. `[Providers](../concepts/providers.md)`.
- Cite sources from `raw/` when a page records something a person said or decided.
- Mark anything undecided as **Open** and add it to `wiki/topics/open-questions.md`.
- When new information contradicts a page, update the page and note the change in `log.md`. Do not leave two versions of the truth.

## Workflows

- **Ingest**: when given new source material, save it to `raw/`, then update every affected wiki page, the index and the log.
- **Query**: answer from the wiki first; if the answer is worth keeping, file it as a page.
- **Lint**: on request, check for orphan pages, broken links, stale claims and open questions that have since been answered.
