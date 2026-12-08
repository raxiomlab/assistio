# What's new in 1.0.1

AssistIO 1.0.1 brings local models, one setup for every provider, safer native actions,
smarter approvals, apps you can export, and a more polished desktop and mobile experience.
Everything below is available to every user - there are no paid tiers.

## Watch the changelog

**English**

@video https://github.com/user-attachments/assets/db3f886d-c7db-4b4e-bc46-a5f0dc3e0b5c poster=https://github.com/raxiomlab/assistio/releases/download/v1.0.1/poster-en-play.png

**Português**

@video https://github.com/user-attachments/assets/d52fcabe-0177-444c-860a-b751b27b3657 poster=https://github.com/raxiomlab/assistio/releases/download/v1.0.1/poster-pt-play.png

## Run models on your own machine

- **Built-in local inference.** AssistIO can install and run models locally, with llama.cpp as the universal engine, so you can work without sending prompts to a cloud provider.
- **A curated model catalog.** Pick from a list of verified GGUF models, each with its quantizations exposed as variants of the same model, so you choose the size and quality that fit your hardware without hunting for loose files.
- **Recommendations that fit your machine.** The app inspects your hardware and suggests the right engine and model for it, including `basalt nvfp4` on Blackwell GPUs.
- **Benchmarks and auto-configuration.** Published backend results are visible in the app, and AssistIO can configure itself from them.

## One setup for every provider

- **A single "Add provider" flow** for cloud providers, local OpenAI-compatible endpoints and CLI agents - no more fragmented setup paths.
- **Provider and account sections, a model picker and per-server routing** in one place.
- **Per-server secrets.** In multi-server setups, credentials are scoped to the right server, and the card shows where the secret comes from.

## Native actions, with guardrails

The agent can now do more without falling back to raw shell commands:

- **Git and GitHub pull requests** through dedicated actions.
- **Database access** with an allowlist, limits and an audit trail.
- **Agent, settings and server-log actions**, including paginated log reading.
- **A catalog of what the agent can do**, grouped by area, so you can see the full surface.

## Approvals that only interrupt when needed

- **Optional auto-approval judge.** A small auxiliary model reviews low-risk requests and approves the harmless ones, with the reason recorded. Escalations that must stay human - vault access, email, multi-step sequences and path boundaries - always ask you.
- **More context when you are asked.** The confirmation dialog shows which conversation and which agent are requesting the action.
- **A clear outcome if you do not answer.** The dialog tells you what happens on timeout: auto-approve when it is safe, or expire without running.

## Apps that go further

- **A safer app runtime.** Apps and widgets run in a sandbox with explicit permissions and their own local storage, so they get what they need without reaching beyond it.
- **Standalone export.** Export an app as a single signed package that runs on its own, with the plugin actions it declares and a verifiable signature.

## Better on mobile

- **Freeze recovery.** A native watchdog and a safe boot mean the Android app recovers from a freeze instead of requiring a reinstall.
- **Diagnostics that reach support.** The APK sends its logs to your server, so problems can be investigated remotely.

## A cleaner desktop experience

- **A new bar and menu**, tabs that stay open, a grouped sidebar and workspace selection per server.
- **A server badge** on sidebar rows in multi-server setups, so you always know where a conversation lives.
- **HTML previews inside file cards**, opening inline.
- **Rich HTML panels** can live in the conversation or in the right dock, with a per-device preference.
- **Conversation identity**: give a conversation its own icon and title color; both are saved and follow you across devices.
- **File changes grouped by turn**, with whether they came from a tool or a script.
- **Creation provenance**: see which agent created a conversation or a task.
- **Alerts that follow you**: reminders show in the terminal and escalate to the operating system when the app is not in focus.
- **Cleaner shutdown**: closing the app waits for the current run to finish cleanly, with a safe fallback.

## Privacy and control

- **A sanitizer that learns.** Dictionary replacements now improve from your transcription corrections, so sensitive data is handled better over time.
- **Redaction before send** and the encrypted vault continue to apply to every provider, cloud or local.
- **Local inference keeps inference local.** When you run a model on your machine, prompts do not leave it.

## Faster and more reliable

- **Smoother long conversations**: fewer re-renders while streaming.
- **A lighter boot** and on-demand loading for optional pieces.
- **Faster update checks**, with cached results and a cooldown for forced checks.
- **Also fixed**: four-part version numbers in updates, blank screens when switching conversations, feedback when clearing history, and sidebar scrolling.

## Get 1.0.1

Download the build for your platform from the
[Releases](https://github.com/raxiomlab/assistio/releases) page. Windows, Linux, macOS and
Android are all built from the same engine.
