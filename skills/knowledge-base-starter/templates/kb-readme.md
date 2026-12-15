# Knowledge base

This is a planning knowledge base that you and your coding agents share. It keeps the
context, decisions, and next steps for each area of work, so every session starts from what
the last one learned instead of from scratch.

Customize freely: rename, add, or drop sections. This file is yours.

## Why it helps when working with agents

An agent session starts with no memory of yesterday. Without a shared record, each session
re-discovers the same constraints and re-proposes approaches you already rejected. It also
loses the thread whenever work spans days or people. This knowledge base fixes that by giving
agents a small, predictable place to read before they act and to write after they decide.

- **Fewer repeated mistakes.** Rejected alternatives are written down, so agents don't keep
  re-suggesting them.
- **Cheaper context.** Agents read one area block and its active decisions, not every doc.
- **Clean handoffs.** The Next action line tells the next session, human or agent, exactly
  where to pick up.
- **Compounding.** Each session leaves the base a little better than it found it.

## The loop

```mermaid
flowchart TD
    A[Start a task in an area] --> B[Read first:<br/>area block in this README]
    B --> C[Read the area's<br/>Currently active decisions]
    C --> D[Search decisions.md for the<br/>change's key terms, superseded included]
    D --> E[Plan and do the work]
    E --> F{Made a non-obvious<br/>choice?}
    F -- yes --> G[Append a decision entry:<br/>Context, Decision,<br/>Rejected alternatives, Constraints]
    G --> E
    F -- no --> H{Work done for<br/>this session?}
    H -- no --> E
    H -- yes --> I[Append last:<br/>update the area's Next action and date]
    I --> J[(Knowledge base)]
    J -. next session reads it .-> B
```

Read-only tasks such as reviews, research, and questions still read first, but they only
*suggest* entries instead of writing them.

## What lives where

```text
<root>/
├── README.md              # this file: how it works + one block per area
├── templates/
│   └── plan.md            # starting point for a story or task plan
└── <area-name>/
    ├── decisions.md       # active list at top, then one entry per decision
    └── YYYY-MM-DD-<ticket>-<slug>.md   # plans and notes for this area
```

An **area** is one repo, service, or component, whichever unit you plan work in.

## Working with your agent

The steering block in your project's agent file (`AGENTS.md` or `CLAUDE.md`) tells agents
to follow the loop on their own. You can also ask directly:

- "Read the knowledge base for `<area-name>` and tell me where we left off."
- "Draft a plan for TICKET-123 using the plan template."
- "Record that as a decision." Or: "Don't record that."
- "Update the Next action for `<area-name>`."

## Writing entries that pay off later

- **One decision per entry.** If you can't state it in one or two sentences, split it.
- **Always fill in Rejected alternatives.** That field saves the most time later.
- **Supersede, don't delete.** Mark an old entry `superseded by D-N` and keep it, so the
  reasoning survives.
- **Keep the active list short.** It is what agents read first, so prune it.
- **Date the Next action.** A stale date is a signal in its own right.

## Areas

<!-- Copy the block below for each new area. -->

### <area-name>

- **Status:** <one line: where this area stands>
- **Next action:** <the single next step> (updated <YYYY-MM-DD>)
- **Decisions:** [<area-name>/decisions.md](<area-name>/decisions.md)
- **Entry doc:** <link to the current plan or main doc, or "none yet">
