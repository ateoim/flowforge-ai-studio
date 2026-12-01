# FlowForge case study

When an automation has branching, retries, and external dependencies, a successful run alone tells an implementation team very little about how it fails. FlowForge lets users build a workflow and inspect the behaviour of each node in the browser.

## Engineering decisions

- **Separate graph editing from execution.** The canvas produces a directed graph. The validator checks its topology, then Kahn's algorithm establishes execution order and identifies cycles.
- **Record branch and failure outcomes explicitly.** The executor distinguishes skipped nodes, failed nodes, and incomplete work. Exhausted retries create a dead-letter record with the failed node's input and attempt count. The execution trace makes that decision inspectable.
- **Use deterministic fixtures for the demo.** The template's Jira, Slack, Xero, and other actions use simulated results. The optional model endpoint can run live LLM nodes. Workflow state and run history are browser-local.

## Review the implementation

The [graph validator](../src/engine/dag.ts), [executor](../src/engine/executor.ts), and [executor tests](../src/engine/__tests__/executor.test.ts) show branch selection, fault injection, retry recovery, dead-letter routing, and cancellation.
