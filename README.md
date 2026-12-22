# Outta MCP

**When an AI agent resumes a task, which checks can it safely skip?**

I built Outta MCP to address two opposite problems: agents can repeat work that was already verified, or trust an earlier success after the underlying data has changed. Outta gives the agent a way to ask whether a specific result still applies.

![Outta CLI replay: a price check goes from pending to reusable to stale when the price changes](demo.gif)

[Download the MP4](https://github.com/yham5016-source/outta-mcp-showcase/raw/refs/heads/main/demo.mp4) · [Inspect the final frame](status.png)

## One checkpoint, three decisions

Imagine an agent preparing a product catalog. Every price must be positive. The agent has already checked the catalog once, but a file might have changed while it was away.

| What happened | Outta reports | What the agent should do |
| --- | --- | --- |
| The price is `12`. No check has run. | `PENDING` | Run the check. |
| The verifier exits successfully. The declared inputs are unchanged. | `PASS` | Reuse the result for this checkpoint. |
| The price changes to `-3`. | `STALE` | Run the check again. |

The distinction matters: **stale does not mean failed**. Outta identified the old evidence as stale before the verifier ran again. In this example, the separate rerun then rejected the negative price.

The replay shows selected fields from actual Outta CLI output in an isolated workspace with sample data. It is a formatted replay, not a recording of an agent session.

## How it fits into an agent workflow

```text
Agent  ── status request ──>  Outta MCP  ──>  Checkpoint records
  ^                              │                    +
  └──── status + reuse decision ─┘            Declared inputs
```

I use the MCP interface with Hermes Agent. The agent requests a checkpoint by name. Outta checks the recorded evidence against the declared inputs. The agent decides whether to continue or run a verifier and record a fresh result.

For example, an agent can call `status` with `{"checkpoint":"demo/price"}`. If `valid_to_skip` is `false`, the old result is not enough to proceed.

## Scope

A checkpoint is only as useful as its verifier and input list. A positive price check says nothing about currency, inventory, or whether the catalog was published. A dependency left out of the input list can also make a result look reusable when it isn't.

This repository is a public demonstration. The implementation and operational records remain private.
