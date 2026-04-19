# Contrabass Domain Context

## Project Overview

**Contrabass** is a Go-based project-level orchestrator for AI coding agents.
It manages work (issues/tasks), not agents — implementing the pattern where:
1. Issues are created in a tracker
2. An orchestrator loop polls, claims, and dispatches them to agents
3. Agents execute work in isolated workspaces
4. Results are reported back and issues are updated

## Core Domain Model

### Issue States

```
Unclaimed → Claimed → Running → Released
                ↓
           RetryQueued (on failure, re-queues with backoff)
```

### Local Board States (Internal Tracker)

```
todo → in_progress → retry → done
```

**Mapping to Orchestrator States:**
- `todo` → `Unclaimed`
- `in_progress` → `Claimed` / `Running`
- `retry` → `RetryQueued`
- `done` → `Released`

### Components

| Component | Responsibility |
|-----------|---------------|
| **Orchestrator** | Main loop: poll → claim → dispatch → monitor → retry |
| **Tracker** | Adapter for issue sources (Linear, GitHub, Internal JSON) |
| **AgentRunner** | Adapter for agent runtimes (Codex, OpenCode, OMX, OMC) |
| **WorkspaceManager** | Git worktree creation/cleanup under `workspaces/<issue-id>/` |
| **Hub** | Pub/sub event distribution to TUI/Dashboard |

### Key Interfaces

```go
// Tracker: issue source
type Tracker interface {
    FetchIssues(ctx) ([]Issue, error)
    ClaimIssue(ctx, issueID) error
    ReleaseIssue(ctx, issueID) error
    UpdateIssueState(ctx, issueID, state) error
    PostComment(ctx, issueID, body) error
}

// AgentRunner: agent execution
type AgentRunner interface {
    Start(ctx, issue, workspace, prompt) (*AgentProcess, error)
    Stop(proc) error
    Close() error
}
```

### Agent Loop (Orchestrator.Run)

```
for {
    select {
    case <-ctx.Done():     // graceful shutdown
    case <-ticker.C:       // poll interval
        runCycle()
    case signal := <-runSignals:
        handleRunSignal(signal)
    }
}

func runCycle() {
    1. reconcileRunning()      // clean up dead processes
    2. detectStalledRuns()     // timeout stuck agents
    3. FetchIssues()           // get from tracker
    4. dispatchReadyBackoff()  // retry queued issues
    5. dispatchUnclaimedIssues()  // claim new work
}
```

### Local Board Storage

```
.contrabass/
  board/
    manifest.json           # schema version, prefix, next number
    issues/
      CB-1.json            # issue definition
      CB-2.json
    comments/
      CB-1.jsonl           # append-only activity log
```

### Workflow File Format

```yaml
---
max_concurrency: 3
poll_interval_ms: 5000
tracker:
  type: internal        # or: linear, github
agent:
  type: codex          # or: opencode, omx, omc
codex:
  binary_path: codex app-server
---
# Prompt Template

Issue: {{ issue.title }}
{{ issue.description }}
```

### Template Bindings

- `{{ issue.title }}`
- `{{ issue.description }}`
- `{{ issue.url }}`
- `{{ issue.id }}`
- `{{ issue.identifier }}`

## Key Design Decisions

1. **Git Worktree Workspaces**: Each issue gets isolated git worktree to avoid conflicts
2. **Atomic JSON Writes**: Local board uses `writeJSONAtomic()` for safe concurrent access
3. **Exponential Backoff**: Failed runs retry with jittered delays
4. **Event Streaming**: Hub pub/sub distributes events to TUI and Dashboard via SSE
5. **JSONL for Comments**: Append-only comment log for audit trail

## Terminology

| Term | Definition |
|------|------------|
| **Claim** | Atomically reserve an issue for execution |
| **Dispatch** | Launch agent in workspace with rendered prompt |
| **Stall** | Agent stuck with no events for stall_timeout_ms |
| **Backoff** | Retry scheduling with exponential delay |
| **Worktree** | Git worktree for isolated workspace per issue |
