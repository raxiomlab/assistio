# Tools, MCP & plugins

An agent is only as useful as what it is allowed to do. AssistIO gives you several
layers of capability - and you stay in charge of all of them.

## Tools

Tools are the built-in actions the agent can take: read a file, run a command, search
the web, move things around, and so on. Every tool is governed:

- **Approval** - sensitive actions ask before they run. See [Tool approvals](tool-approvals.md).
- **Governance** - you can **disable any tool permanently**, and there is a full audit trail of who changed what, and when.

You decide the boundary. The agent works inside it.

## Native actions, without raw shell

1.0.1 adds first-class actions for work that used to fall back to shell commands:

- **Git and GitHub pull requests** - operate repositories and pull requests through dedicated actions.
- **Database access** - query and update through an allowlist, with limits and an audit trail.
- **Agent and settings actions**, plus **paginated server-log reading**.

These actions are still tools, so the same approval and governance rules apply.

## A catalog you can audit

The **capability catalog** groups everything the agent can do by area and origin, so you
can open it and see the full surface instead of guessing. It is the quickest way to
answer "can the agent do this, and where does it come from?".

## MCP servers

**MCP (Model Context Protocol)** is an open way to plug new capabilities into the
agent. Connect an MCP server and the agent gains new tools - for example, a database,
a design tool, or a company API - without AssistIO changing.

This means AssistIO is **extensible without being modified**: the capabilities come
from servers you choose to connect.

## Custom plugins

You can build your own tools **at runtime, with no coding**. A plugin is a small,
declared capability - it can call an API, run a prompt, or compose other capabilities -
that then appears to the agent as a normal, governable tool.

- Create plugins from a guided flow, not from a code editor.
- Reference stored credentials by name, never by value, so secrets stay hidden.

## External agents

If you already use a CLI agent, you can connect it and **browse its sessions** from
AssistIO. Sessions are listed in one place, and you can resume the one you need instead
of hunting through terminal history.

## Bring your own setup

You can **import your configuration from other tools** - agents, prompts and even
conversations - so switching to AssistIO does not mean rebuilding everything by hand.

## Custom agents

A **custom agent** bundles a personality, its own instructions and its own set of
permitted tools. Create a specialist that only ever uses the tools it genuinely needs,
and keep the risky ones off the table for it.

You can also see the **history of changes** to an agent's configuration, so you know
what changed and when.
