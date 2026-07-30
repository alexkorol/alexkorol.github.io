---
title: "repo2GPT"
kicker: "Agent context infrastructure"
summary: "A repo-to-LLM-context tool: clone any repository and flatten it into a file-tree map plus token-aware code artifacts. Ships as a CLI, a FastAPI service, a React dashboard, and an MCP server."
order: 3
status: "Open source · MIT"
repo: "https://github.com/alexkorol/repo2GPT"
architecture:
  - "Agent plans context request"
  - "MCP processRepo tool"
  - "Language-aware repo map"
  - "Token-bounded artifacts"
  - "Agent fetches only needed chunks"
metrics:
  - value: "10+"
    label: "GitHub stars"
    note: "public MIT repository with test coverage"
  - value: "4"
    label: "interfaces"
    note: "CLI, FastAPI service, React dashboard, MCP server"
  - value: "500 KB"
    label: "default file guard"
    note: "keeps generated and vendor files out of context"
evidenceUpdated: "2026-07-29"
---
## Problem

Coding agents fail when repository context is selected by convenience instead of intent. Copying an entire tree pulls in build output, dependency locks, and generated files; copying a few files hides the call graph. The result is either a blown context window or a confident answer based on missing evidence.

## Hardest decision: artifacts instead of a bigger prompt

The tempting implementation was one `dump_repo()` call that returned everything. That made the demo easy and the operating behavior bad. repo2GPT instead exposes a staged tool surface: create a snapshot job, inspect its language-aware map and token statistics, then fetch only the relevant artifact.

This adds orchestration work for the agent, but it creates a recovery path. An oversized request can be retried with ignore patterns or a smaller chunk ceiling; a stale job can be inspected rather than silently repeated; long work reports progress over SSE instead of holding a request open.

```json
{
  "source": {"type": "git", "url": "https://github.com/org/repo", "ref": "main"},
  "chunk_token_limit": 3500,
  "enable_token_counts": true,
  "options": {"ignore_patterns": ["*.ipynb"], "allow_non_code": false}
}
```

## Failure recovery

The MCP workflow is deliberately multi-step: `processRepo` produces durable job and artifact identifiers, `listRecentJobs` lets an agent recover state after interruption, and `getArtifact` retrieves one map or code chunk without recomputing the repository. Authentication, health checks, persisted jobs, and bounded file sizes make the tool usable beyond a happy-path wrapper.

## Evidence

The public repository is MIT licensed with pytest coverage for the end-to-end processing path, language summaries, ignore/include semantics, token counting, and the MCP server. The 500 KB default file guard is a reliability constraint, not a benchmark claim.

## What I would change at scale

The on-disk job store is appropriate for a single durable deployment. Multi-instance production would move artifacts to object storage, job state to a transactional store, and clone execution to a sandboxed queue worker with per-tenant quotas.
