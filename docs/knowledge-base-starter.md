# Knowledge Base Starter

Give your coding agent a memory that lasts beyond one session.

`knowledge-base-starter` sets up a small planning knowledge base in your project and teaches
your agent to use it: read what was decided before starting, and write down what it decided
before stopping. Over time the knowledge base builds up, and each session starts where the
last one left off.

- **Takes about 2 minutes:** you answer up to three questions, approve once, and you're done.
- **You own the result:** it's plain Markdown in your repo, and you can edit it however you like.
- **Works with any agent and any OS:** Claude Code, Codex, or anything that reads skills or
  `AGENTS.md`. There are no scripts and no dependencies.

---

## The problem it solves

Agent sessions start with no memory of earlier ones. On any work that spans more than one
session, that causes the same problems again and again:

| Without a knowledge base | With one |
|---|---|
| You re-explain the same context every session | The agent reads the area's status and next action first |
| The agent proposes an approach you rejected last week | Rejected alternatives are written down, so the agent sees them |
| Decisions live in chat history and disappear | Decisions live in one file per area, kept in git |
| Handoffs between sessions or teammates lose the thread | A dated **Next action** line says exactly where to resume |
| The agent reads everything to find context | The agent reads one short block plus the active decisions |

---

## What happens when you install it

Installing it changes nothing in your projects. It only makes the skill available to your
agent. Nothing is written until you ask for it and approve it.

```mermaid
flowchart TD
    A[Install the skill] --> B[Ask your agent:<br/>'set up a knowledge base']
    B --> C[Agent asks up to 3 questions<br/>each has a default]
    C --> D[Agent shows ONE confirmation:<br/>location, file list, steering text]
    D -- you approve --> E[Agent writes the files]
    D -- you decline --> X[Nothing is written]
    E --> F[Agent self-checks<br/>and reports what it made]
    F --> G[From now on, the steering block<br/>keeps the loop running]
```

### 1. The questions

You can skip any question by accepting the default.

| Question | Default |
|---|---|
| Where should the knowledge base live? | A `knowledge/` folder in the current project |
| What's the first area called? | Your repo or project name |
| Which agent file gets the steering block? | The project's `AGENTS.md`, or `CLAUDE.md` if that's what the project already uses |

An **area** is whatever unit you plan work in: a repo, a service, or a component.

### 2. The confirmation

Before writing anything, the agent shows you everything in one message, something like:

```text
I'll create:
  knowledge/README.md                 (map + how the loop works)
  knowledge/my-service/decisions.md   (decision log, one example entry)
  knowledge/templates/plan.md         (plan template)
and append a marked block to AGENTS.md:
  <!-- knowledge-base:begin --> ... <!-- knowledge-base:end -->
Nothing existing will be overwritten. Proceed?
```

If any target file already exists, the agent shows you a diff and asks first. It never
overwrites a file silently.

### 3. What you get

```text
your-project/
├── AGENTS.md                         # + one marked steering block (appended, nothing removed)
└── knowledge/
    ├── README.md                     # how it works, the loop diagram, one block per area
    ├── templates/
    │   └── plan.md                   # starting point for story or task plans
    └── my-service/
        └── decisions.md              # active decisions list + entries
```

| File | What it's for |
|---|---|
| `README.md` | The map. One short block per area: **Status**, dated **Next action**, links. It also explains the loop for new teammates. |
| `<area>/decisions.md` | The decision log. A **Currently active decisions** list at the top, then one entry per decision: Context, Decision, Rejected alternatives, Constraints. |
| `templates/plan.md` | A plan skeleton with Goal, Context, Approach, Tasks, Verification and Open questions. Copy it for each story. |
| Steering block | A short set of instructions in your agent file that tells every future session to follow the loop. |

---

## How it works day to day

After setup you don't run the skill again. The steering block in your agent file drives the
loop on its own:

```mermaid
flowchart TD
    A[Start a task in an area] --> B[Read first:<br/>area block in knowledge/README.md]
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

**Guardrails in the steering block:**
- It only governs writes inside the knowledge base. It doesn't change what else your agent
  may edit.
- On read-only tasks (reviews, research, questions) the agent *suggests* entries instead of
  writing them.
- If you say "don't record that", it doesn't.

### Things to say to your agent

| You want to… | Say |
|---|---|
| Resume work | "Read the knowledge base for `my-service` and tell me where we left off." |
| Plan a story | "Draft a plan for TICKET-123 using the plan template." |
| Capture a choice | "Record that as a decision." |
| Skip one | "Don't record that." |
| Wrap up | "Update the Next action for `my-service`." |
| Add an area | "Add an area called `my-other-service` to my knowledge base." This runs the skill again; it only adds the new pieces and doesn't duplicate the steering block. |

### A typical first week

1. **Day 1:** run the setup. Delete the example decision entry once you've read it.
2. **First story:** ask for a plan from the template. Record one or two real decisions.
3. **Next session:** ask "where did we leave off?" and watch the agent pick up the Next
   action without being re-briefed.
4. **End of week:** prune the active decisions list and mark anything outdated as superseded.

---

## Install

The skill is one folder, `skills/knowledge-base-starter/`. Use whichever option fits your
setup.

**Claude Code (plugin marketplace):**
```text
/plugin marketplace add joelovasco/agent-skills
/plugin install agent-skills@agent-skills
```

**Claude Code or Codex (clone + installer, macOS/Linux, or Windows via Git Bash/WSL):**
```bash
git clone https://github.com/joelovasco/agent-skills.git
cd agent-skills
./install.sh knowledge-base-starter
```
Then restart your agent so it discovers the skill. Run `git pull` to update.

**Any agent, any OS (manual):** copy the `skills/knowledge-base-starter/` folder into your
agent's skills directory.

Then, in any project, ask: **"Set up a knowledge base for this project."**

---

## Customizing

Everything it writes is a starting point. Rename, add, or drop sections freely: add
frontmatter fields to the plan template, add a status vocabulary, or split decisions by
topic. The skill never upgrades or rewrites your copy, so your changes are safe.

## Removing it

- Delete the block between `<!-- knowledge-base:begin -->` and `<!-- knowledge-base:end -->`
  in your agent file.
- Delete the `knowledge/` folder (or keep it; it's just Markdown).
- Uninstall the skill with your installer, or delete the copied folder.

---

## FAQ

**Will it write files without asking?**
No. Setup needs your one-time approval. After that, the steering block writes only inside the
knowledge base, only during tasks that change things, and never when you say not to.

**Will a future version change my knowledge base?**
No. This is one-time scaffolding. Updating the skill never touches what it already wrote.

**Does it need a particular OS, shell, or agent?**
No. The agent writes the files with its own file tools. There are no scripts.

**Can a team share one knowledge base?**
Yes. Commit the `knowledge/` folder like any other docs. Decisions are short Markdown
entries, so they diff and review cleanly in pull requests.

**One knowledge base per repo, or one for everything?**
Either works. The default is per project. If you work across many repos, put the root in its
own folder or repo and add one area per repo.

**Is there a validator?**
No. The agent runs a short self-check after setup. Keeping it to plain files with no tooling
is deliberate.
