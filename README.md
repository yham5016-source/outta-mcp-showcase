# Outta MCP

**An agent ran 20 checks yesterday. One file changed overnight. Which checks should it run again?**

I built Outta MCP so an agent can answer that question when it resumes work. Instead of relying on a chat message that says “tests passed,” it can ask whether the evidence behind each result still holds. I use it with Hermes Agent.

[Watch the 12-second demo](#one-checkpoint-three-decisions) · [See the proposed Grok experiment](#what-id-test-with-grok)

## One checkpoint, three decisions

![Outta CLI replay: a price check goes from pending to reusable to stale when the price changes](demo.gif)

[Download the MP4](https://github.com/yham5016-source/outta-mcp-showcase/raw/refs/heads/main/demo.mp4) · [Inspect the final frame](status.png)

Imagine an agent preparing a product catalog. Every price must be positive. The agent has already checked the catalog once, but a file might have changed while it was away.

| What happened | Outta reports | What the agent should do |
| --- | --- | --- |
| The price is `12`. No check has run. | `PENDING` | Run the check. |
| The verifier exits successfully. The declared inputs are unchanged. | `PASS` | Reuse the result for this checkpoint. |
| The price changes to `-3`. | `STALE` | Run the check again. |

The distinction matters: **stale does not mean failed**. Outta identified the old evidence as stale before the verifier ran again. In this example, the separate rerun then rejected the negative price.

The replay shows selected fields from actual Outta CLI output in an isolated workspace with sample data. It is a formatted replay, not a recording of an agent session.

## What I'd test with Grok

**Can Grok finish a task with fewer repeated checks without missing a regression?** This is a proposed experiment. I haven’t run it with Grok yet.

I’d pause a coding agent after it verifies a change, then resume it from identical snapshots in two conditions: **Grok with its usual tools** and **the same setup with Outta checkpoints**. I’d keep the model version, task, prompt and budget fixed.

| While the agent is paused | What a good recovery looks like |
| --- | --- |
| Nothing changes | Avoid repeating verified work. |
| A shared dependency changes | Recheck every affected result, even in files nobody edited. |
| A dependency is missing from the checkpoint’s input list | Catch the regression despite a misleading `PASS`. |

I’d run an independent test suite after each attempt and compare missed regressions and completed tasks **before** counting repeated tool calls and tokens. Skipping a check that would have caught a bug is not a saving.

The feedback I’d want to give the Grok team is a reproducible failure case: the smallest change that made the agent trust stale evidence, the tool response it saw, and the test that caught the mistake.

## How it fits into an agent workflow

```text
Agent  ── status request ──>  Outta MCP  ──>  Checkpoint records
  ^                              │                    +
  └──── status + reuse decision ─┘            Declared inputs
```

The agent requests a checkpoint by name. Outta checks the recorded evidence against the declared inputs. The agent decides whether to continue or run a verifier and record a fresh result.

For example, an agent can call `status` with `{"checkpoint":"demo/price"}`. If `valid_to_skip` is `false`, the old result is not enough to proceed.

## Scope

A checkpoint is only as useful as its verifier and input list. A positive price check says nothing about currency, inventory, or whether the catalog was published. A dependency left out of the input list can also make a result look reusable when it isn't.

This repository is a public demonstration. The implementation and operational records remain private.