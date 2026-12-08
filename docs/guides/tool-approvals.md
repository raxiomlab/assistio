# Tool approvals

The agent can do powerful things. Tool approvals are what keep that power supervised:
**you decide which actions actually run.**

## How approval works

When the agent wants to take a **sensitive action** - running a command, editing a
file, calling an external tool - it does not just do it. It surfaces the action and
waits for you. You can:

- **Approve** it, so it runs once.
- **Reject** it, so the agent has to take a different path.

You always see *what* is about to happen before it happens.

## Approval is per tool

Each tool can have its own policy. A safe, read-only tool might run without prompting,
while a destructive one always asks. You tune the boundary rather than accepting a
single all-or-nothing setting.

## Only interrupt when it matters

1.0.1 adds an **optional auto-approval judge**. A small auxiliary model reviews each
request and can approve the harmless ones automatically, recording the reason for the
decision. A few cases always stay human:

- vault and credential access;
- sending email;
- sequencing actions;
- crossing a path boundary.

You can turn the judge off and go back to approving everything yourself at any time.

## You see the context

The confirmation dialog now shows **which conversation and which agent** are requesting
the action. When several agents work in the background, you know exactly who is asking
and where.

## If you don't answer

The dialog declares the outcome up front:

- **Auto-approve on timeout** when the request is safe and the automation is on.
- **Expire** without running when the request is a hard escalation or the judge denied it.

There is no silent execution after a timeout.

## Visual diffs before edits

When the agent edits a file, you do not just see "file changed". You see a **diff** -
what was added and what was removed (`+12 -3`) - so you understand the change before
it is saved.

Combined with the **staleness guard** (the agent re-reads a file right before editing
it), this means it never overwrites work it has not seen.

## Tool governance

Beyond one-off approvals, you control the toolset itself:

- **Disable any tool permanently** if you never want it used.
- Inspect a **full audit trail** - who changed a tool's status, and when.
- Use the **capability catalog**, grouped by area, to see what the agent can do.

This is how you give an agent enough capability to be genuinely useful while keeping a
hard, auditable ceiling on what it can do.
