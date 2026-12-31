# dsh-context-truth

[English](README-en.md) · [简体中文](README.md)

[![Listed on dsh-plugin.org](https://dsh-plugin.org/badges/listed.svg)](https://dsh-plugin.org/plugins/deepseekv41flash/dsh-context-truth)
[![npm](https://img.shields.io/npm/v/dsh-context-truth.svg)](https://www.npmjs.com/package/dsh-context-truth)
[![license](https://img.shields.io/npm/l/dsh-context-truth.svg)](./LICENSE)

> Give the model its **real** context occupancy — measured by the host and re-injected every turn — and stop the false claim "context is nearly exhausted" from surviving compaction.

A DSH (DeepSeek Harness) plugin · one peer dependency (the host's own `schemastery`) · needs the host services `systemPrompt`, `tokenMeter`, `std:timer` (DSH ≥ 0.4.0-rc.1, for the periodic sweep) and `compaction` (shipped by `dsh-base`) · 1 tool in handoff mode (`handoff_ready`) · 1 client settings card · no build step · MIT

---

## The problem it solves

**DSH never tells the model how many tokens it has used.** The model can only guess from how long the conversation feels, so on a long session it announces "context is nearly exhausted" while the real occupancy is **17%** — stops doing write work, and hands the task to a subagent.

Worse, that wrong call **survives compaction**:

1. the model writes "my context is nearly exhausted";
2. the sentence lands in a compaction summary (verbatim from a real session: `- Session budget is nearly exhausted; ...`);
3. the checkpoint's fixed preamble reads *"Treat the captured context as **established background**"*;
4. so every compaction re-injects the false belief as established background — and it is **never corrected** when the real occupancy falls back.

This plugin cuts both ends of that chain.

## Three capabilities

### 1. Measured occupancy line (on by default)

One dynamic runtime-context line, rendered every turn from the host's own token meter:

```
Context occupancy (host-measured): 300K / 1.00M tokens used (30%). Automatic compaction
fires at 678K (68% of the window). About 378K tokens of headroom remain before it.
There is still real headroom — keep going, and keep durable notes or commits current as
you work. This host-measured line is the only authority on context pressure; never
estimate it from the conversation's length.
```

Four bands (`ample` / `moderate` / `tight` / `critical`) keyed to the **auto-compaction point**, with 5% hysteresis. The `ample` band additionally declares that every earlier "context is nearly full" claim — including ones inside compacted checkpoints — is stale. A reading that rounds below one display step renders as `under 50K / 1.00M tokens used (under 5%)` — never as a `0` that would contradict the headroom printed on the same line.

**Headroom in steps**: the `tight` and `critical` bands translate the remaining headroom into this session's own pace — `At this session's recent rate that is roughly 6 more steps.` It is measured, not guessed: per-step growth is the **median** of the deltas between step boundaries, with the step number taken from the host's own `(turn, step)` counter. One 30K tool dump therefore cannot drag it, and a fold re-base (measured: 200K → under 50K within three seconds) clears the history instead of being averaged against it. The figure is bucketed onto `1 / 2 / 3 / 5 / 8 / 13 / 20+` and rounded **down**, the same direction as the headroom itself. The top rung is open-ended on purpose: in a live session the raw count ranged 23–38 across consecutive steps, straddling the old `21 / 34` boundary and flipping the line four times in 90 seconds — one snapshot re-commit caused by nothing but the flip — while above ~20 steps the exact figure changes no decision. The rung also settles like a band, asymmetrically: **downward at once** (less room is never held back), **upward only past `paceMargin` (25%)** above the higher rung, so a straddling estimate cannot flip the line and a genuinely slower session is never frozen at a low rung. It is display-only: it moves no band edge, threshold, or folding decision — switching it off reproduces the 0.1.3 line exactly.

**The `tight` band says nothing by default.** It reports the numbers (used, threshold, remainder, roughly how many steps) and adds **no closing sentence**. Three wordings were tried in the field — 0.1.3 ordered "finish the step, then hand off", 0.1.4 described the coming fold — and both made the model narrate compaction in its own replies and lose momentum, in the band that re-injects most often (measured: 333 commits, median gap 45s, runs of 4–20s). `tightAdvice: 'inform'` restores the 0.1.4 sentence, `'stop'` the 0.1.3 imperative.

**The line says outright that it is telemetry — and not an allowance to draw down.** Its closing clause is "Background telemetry from the host, and the only authority on context pressure: do not mention it, do not estimate or count it down yourself — it is restated whenever it changes — and take no action about compaction; the host folds between steps automatically." The second half is as evidence-driven as the first: a live model quoted the figure correctly for a while and then spent it in its head (`30K → 28K → 16K → 10K → 7K → 5K`) while the host's number sat still at `About 10K` (restated only when it changes), and twelve minutes later announced "Context is nearly exhausted (~5K)" — a figure the host never reported.

**The line answers "how much context do I have left" too.** It used to print only the headroom to the fold, never the free window — and a live model answered the first question with the second figure, announcing "Very low context" at 10K of headroom while **350K of the window was free**. Both numbers were true; only one was an answer. Every band now carries `About 300K of the window is still free`, and **no figure was removed**: dropping the headroom near the fold was considered and rejected, because both endpoints (used, and the fold point) stay printed, so the model can subtract them anyway — suppressing a derivable number would re-create the original bug's precondition (no ground truth) exactly where speculation is most likely. It shares the `used` display step, so it adds no re-injection of its own; `freeClause: false` removes it.

**The two small bands define what the fold is.** Numbers alone left a gap a live model walked into: eleven seconds after the line read `Under 10K tokens of headroom remain before it`, it wrote "Very low context. I must do this in as few commands as possible, then a short answer." It had read the figure correctly and took "room before the fold" for "context left", while the window still held 350K and the fold only replaces older turns with a summary. `tight` therefore carries a **definition** (not an instruction) — "The fold is routine, not the end of the window: older turns become a summary and work continues after it" — and `critical` the short form, "The window is not exhausted — work continues after the fold." Neither contains a task instruction, so neither can regress into the 0.1.3 "wrap up and hand off" nudge. `foldClause: false` removes them.

**The headroom step stays coarse near the point.** An earlier build shrank it to 2K as the room ran out — the exact band that re-injects most — so the figure ticked on nearly every step. The floor is now 10% of the window quantum (10K on a 1M window): within a few tens of thousands of tokens the pace estimate is the useful signal, and a remainder smaller than one step still renders honestly as `Under 10K`. Over a walk from 128K of headroom to zero, the line re-commits **11 times instead of 23**.

### 2. Compaction directive rules (on by default)

The last message of a compaction call is the summarizer directive. Through the **public `llm/stream` waterfall** the plugin appends two rules to its tail — tail-only, so the cached prefix stays byte-identical:

```
- Never record the assistant's own statements about its remaining context, token budget, or
  context-window pressure — not even quoted, paraphrased, or listed as an example, and not
  when an earlier checkpoint already carries one: drop that wording instead of copying it
  forward. Those readings are measured by the host and delivered separately; a model's guess
  about them is not a durable fact.
- Never record a plan to stop, defer, or hand off work whose only justification was context
  pressure. Record the actual task state instead.
```

The call is identified by the `purpose: 'compaction'` tag its caller sets. When a deployment sets no tag, the fallback requires the trailing message to **begin** with the directive — so a tool result that merely quotes the engine (a source dump, a log excerpt, a grep hit) is never patched by mistake, and can never spend the one-shot failure warning either.

**Measured (2026-10-12, two automatic folds in a long session)**: the request carried the **patched** directive — 2,336 characters on the wire (1,802 original + 534 of rules), all three rule markers present, and the request landed on the same seam **19 ms** after `compaction-cache: aligned` logged the same call (21:46:08.085 / 21:46:08.104) — two plugins cross-validating each other. Related confirmation: the patched trailing message is **not frozen**, because the plugin replaces the array slot rather than mutating the frozen object the engine appends.

**Cost**: the directive grows from 1,802 to 2,336 characters — **+534 characters ≈ +134 tokens (+0.09%)**. It is appended *after* the cached prefix, so those 134 tokens are the only fresh full-price input a fold adds.

### 3. Fold at the turn boundary: `idle` (default) / `handoff` (experimental)

The host's automatic compaction is a *crossing* trigger, and the behaviour a model adopts near the point — batching round trips, avoiding risky edits, stopping mid-iteration to commit WIP — is exactly what keeps the reading below it. Measured on one live session:

```
4 hours with no fold · every turn 2–8 steps long · three consecutive "continue"
instructions unable to finish the same task
the reading parked at "Under 10K tokens of headroom remain"
```

`foldMode` decides what this plugin does at the model's **own turn boundary** (`agent/status === 'idle'`):

| Mode | Behaviour |
|---|---|
| `off` | Report only, never fold. Use it to leave folding entirely to the host's pressure trigger. |
| `idle` | **Default.** When the reading comes within `foldAtIdleMarginPercent` (5% of the window by default — 50K on a 1M window) of the point, it calls the official `compaction.compactNow()`. The official engine only accepts that call while the agent is idle, which is exactly the moment this fires. The fold pushes the headroom back into the hundreds of thousands, so the condition stops holding: **one fold per cycle**. |
| `handoff` | **Experimental.** The model writes a handoff note first, then the fold runs, then exactly one turn is activated to read that note back. See below. |

> Compatibility: a config that never set `foldMode` resolves to `idle` (that is the behaviour this plugin always had, behind `foldAtIdle: true`); a config that explicitly set `foldAtIdle: false` still resolves to `off` and is not dragged along by the new default. An explicit `foldMode` always wins.

The injected occupancy line names **the active mode's own trigger**, not just the host's pressure point: `off` keeps the host point alone; `idle` adds "This plugin folds at your own turn boundary once the headroom comes within 52K"; `handoff` adds "Handoff folding: at 618K (85% of the fold point) you are reminded to write the handoff note; the fold runs at the end of that round". All three keep the host point as the backstop.

#### Handoff folding (`handoff`, experimental)

What actually costs a long task is not the summary but **the repeated work after the fold**: the model cannot know when it will be folded, then rebuilds its picture from the summary and redoes what it already did. Baseline (143 folds): **81 folds (57%) were followed by the model re-reading a file it had just written, 225 occurrences**.

The chain is:

1. At the **prep point** (`handoffAt` × the fold point, 85% by default) the plugin writes a reminder into the session's **runtime context** (its own `systemPrompt` contribution named `context-truth:handoff`, rendered to the model as a `<system-reminder>` block) naming the **one** allowed note path (`$DSH_HOME/handoffs/<sessionId>/<fold#>.handoff.md`, never the workspace). It renders in exactly the request that published it and is retired before the next request decides anything, so it never poses as a user message, leaves no bubble in the transcript, and is more timely than a queued message (`agent/request` fires before the step's context refresh);
2. the model writes everything the post-fold self needs (goal, settled decisions, evidence, next action, dead ends) and calls `handoff_ready`;
3. at the end of that round the plugin calls `compactNow()`;
4. after the fold it activates **exactly one** turn: the full instruction is published into the `context-truth:handoff` runtime-context block first, and `followup` carries only a one-line entry (path + "the only auto-activated turn"). So even when that round is opened by something else — a goal continuation (`goal` round) or another session's `session_call` — the block is in the snapshot of that round's **first request**, ahead of the objective it was racing. If a round is already running when the fold finishes (`agent/status` reports `running`), the plugin sends **no wake** — a message queued behind that round would arrive late and could mix with the other driver's instruction — and the block is rendered by that round's next request instead. Because the host can splice a queued `followup` into the inbox's `next-turn` slot and then **drop it silently** (two measured cases: only `agent/inbox/spliced`, never a `user/message`), the block is not published once: while the reading stays below the prep point and no new note is registered, it reappears for up to three requests so the model sees it at least once. **It stops the moment the model actually reads the note** (`tools/pre-execute` with `exec.name === 'read'` and `exec.arguments.file_path` pointing at the same file) — once it has read, repeating the prompt only earns "I already read it".

Guards: at most 3 reminders per cycle; if a round ends past the prep point with no note registered, the plugin **wakes** a round with `followup` (dynamic context is only read by requests that actually happen, and a round that ends issues no further request, so the reminder would otherwise wait for a human — measured, and that is why the wake exists). The wake message is a **single line** naming the note path, and `prepare` re-publishes the full checklist into the runtime-context handoff block of that same request — so the transcript never gets the whole reminder as a user message. If the reading has already dropped below the prep point when the wake round starts (for example the host folded first), only the one-liner remains and the log says why. Both wakes (prep reminder and activation) are delivered by `followup` as a `UserMessage` whose `source` is `{ kind: 'context-truth', form: 'notice', summary }` (for example `handoff fold #1 · read 001.handoff.md`) — **not** `{ kind: 'user' }`. That is the same shape host plugins (`dsh-tool-jobs`, `dsh-plan-mode`, …) and `dsh-call-session` use for their "plugin messages": `role` stays `'user'` (a waking inbox item can only be a UserMessage), but the UI renders any user/message with a non-`user` source as a context-injection row rather than a human bubble, and the host's human-input paths (pending submissions, steering, prompt history) only count `kind === 'user'`. The model-side content is unchanged: a one-line wake, with the full instruction in the runtime-context block. Notes are temporary, recycled when the next handoff is created with a 7-day sweep; a registered note whose fold did not happen is kept and never activates a turn.

**Pointer after an external compaction (0.5.0).** The host also folds the window outside the handoff protocol: a model switch (`compaction (model switch)`, priced against the new model's window), between-step pressure, context-overflow recovery, or a manual `/compact`. None of those has a note prepared in advance. Measured live (2026-12-16, session dbc6228a): switching from `deepseek-flash` to `gpt-6.3-astra` happened at 551,698 tokens — **below the prep point**, so the plugin had never reminded — and the reading fell to 153,248; in the two rounds that followed the model never opened its own `055.handoff.md`. The plugin now listens to successful `compaction/end` events on `session/event` (not its own fold, not a delegate) and publishes a pointer into the `context-truth:handoff` block. `compaction/end` fires before the next request's snapshot is assembled, so the **first post-compaction request** already says: the host compacted this session outside the handoff protocol; your latest handoff note is still the full record at `<path>` — read it first. It prefers the freshly registered note whose fold the host pre-empted (`state.ready`), otherwise the latest committed fold's note, and points nowhere when there is no note. It rides at most 3 requests, stops as soon as the model `read`s that path, and is cleared when a fresh prep reminder is actually published or the plugin's own fold commits.

The command channel decides "did it fold" from the host's own shape: `commands.execute()` resolves `CommandExecution = { commandId, result }`, so the evidence is `execution.result.sourceEventSeq`. Before 0.4.1 the plugin read `execution.sourceEventSeq` (always `undefined`), so on that channel **a successful fold never activated the post-fold turn** — on a stock deployment (no injectable `compaction` service in the realm) that reads as "it folded but no turn ever follows". A realm without `/compact` makes `execute()` resolve `undefined` instead of throwing; that case now falls back to the compaction service explicitly instead of being taken for "no compactable range".

#### Notes in delegated sessions (`subagentHandoff`, off by default)

The root-session handoff leans on two things a child does not have: this plugin performs the fold, and this plugin opens the activation turn. A child therefore gets a reduced shape, not the same one:

| | Root session | Delegated session (`subagentHandoff: true`) |
|---|---|---|
| Reminder | ✅ runtime-context block | ✅ the same block and the same budget (once per turn, `handoffReminders` per cycle) |
| Registration | call `handoff_ready` | **writing the file is the registration** (`handoff_ready` refuses a delegated session by design) |
| Fold | the plugin runs it at the round end | ❌ the host runs it at the pressure point; the plugin only watches |
| After the fold | `followup` activates exactly one turn | ❌ a pointer to that path, delivered on the next request its parent causes |

Why reduced: a child's turns belong to whoever delegated it, and injecting one would break the parent's sequencing. Why still worth doing: upstream merged agent teams into subagents, so children are now resumable, addressable colleagues with longer lives; 8 of 116 delegated sessions on this host (6.9%) were folded at least once, and after such a fold the parent keeps addressing a child that only remembers a summary.

The fold is detected from the reading, not from a counter: a registered note plus a reading below **90% of the reading it was registered at**. A reading only drops when somebody rewrites the window; a few percent is a trim (a tool catalog coming and going, `defer_loading`) and is not treated as a fold — otherwise a child would be sent to read a note it does not need yet.

One timing detail: the reminder is published inside `agent/request`, and that step's runtime-context snapshot is already materialized by then, so the model reads it on its **next** step. That is invisible for a root session (rounds have several steps); a child whose turn is a single step reads the post-fold pointer when its parent next calls it — measured that way, and nothing is lost.

**Known limitation: session permissions can block the note write.** Notes live under `$DSH_HOME/handoffs/…`, and the host sandboxes model file writes per session permission (`checkedTarget` in `@deepseek-ai/dsh-fs-sandbox`, which checks the target against the writable roots of the resolved mode):

- **read-only**: every mutation is denied, so the model cannot write the note at all; handoff mode degrades to "remind, but never fold" and the host pressure fold takes over;
- **workspace-write**: writes are allowed only under the **session workspace**, plus the platform temp areas (`/tmp`, `%TEMP%`). The note path is writable only when the workspace is an ancestor of `$DSH_HOME` (for example a workspace of `C:\Users\Admin`); with a workspace elsewhere (`D:\mod`) the write is rejected with `FS_SANDBOX_DENIED`, the plugin re-reminds within its budget and wakes once more at the round end, and then leaves the fold to host pressure;
- **danger-full-access**: unrestricted.

Workarounds, both profile configuration:

1. **The general one: point `handoffDir` at an absolute path inside the workspace** (recommended: `<workspace>/.dsh-handoffs`, added to `.gitignore`). A write inside the workspace counts as an ordinary project-local write in both restricted modes: `workspace-write` allows it, and auto review rates it low, which the policy says **must be allowed** — no human confirmation needed. The cost is that notes live in the workspace, contradicting the "never the workspace" default.
2. **Only for `workspace-write`: point `handoffDir` at the platform temp area** (for example `%TEMP%\dsh-handoffs`) — temp is always writable there and the repository stays clean, but auto review still treats it as a write outside the project.

**Auto review (the `auto` preset) adds a separate gate.** That preset is `sandbox: danger-full-access` + `approval: ask`: there is no path sandbox at all; instead **every native tool call is reviewed by the same model before it runs**. The review policy rates ordinary project-local reads and writes as low (must be allowed) and non-sensitive writes outside the project as medium, and medium is allowed **only when the current user or a direct parent explicitly authorizes that exact target and scope** — the write instruction comes from the plugin's injected runtime context, not from the user, so it is usually denied: under `approval: ask` the denial turns into one human approval (approve it and the write proceeds), under `never` it is final. Registering a narrow writable root for the session (`sandboxPolicy.registerWritableRoot`) **does not help auto review**: under `danger-full-access` the sandbox never consults writable roots, and the review policy has no "granted directory" tier.

The plugin does not write the note for the model (`handoff_ready` only validates it), so this is a capability boundary of the permission model, not a switch.

**Switching modes takes effect immediately, with no restart**: `foldMode` is volatile config, the settings card writes straight into the running reference, and the plugin resolves its options per use (verified live: after the panel switched to `handoff`, the running instance acted on it on its next call). Switching does **not** trigger a fold by itself — the fold still waits for the reading to reach the point.

## Data sources (all host-measured — nothing is estimated)

| Item | Source |
|---|---|
| Used | `tokenMeter.measure(session).totalTokens` — the host's price for the next request, and the exact number auto-compaction compares against |
| Window | `session.requestContext().contextWindow` |
| Fallback | the `contextPressure` projection (provider-reported prompt-side usage) — **the same figure the Web UI's context ring renders** |
| Compaction point | `min(window × thresholdRatio, window − reserved completion − headroom)`, the same formula `dsh-compaction-basic` uses |
| Summarizer directive | the last message of the `purpose: 'compaction'` request at the `llm/stream` waterfall |

## Install

```sh
# npm
dsh plugin --profile web add dsh-context-truth

# or straight from the repository
dsh plugin --profile web add github:deepseekv41flash/dsh-context-truth
```

Or write the row into a profile's own patch layer:

```yaml
# <DSH home>/profiles/<profile>/cordis.patch.yml
- insert:
    - id: context-truth
      name: dsh-context-truth
      config:
        language: en        # optional; 'en' (default) or 'zh'
```

The package ships `dsh.bundle.patch`, so listing it in a profile's `dsh.profile.bundles` assembles it too. **No build step**: `lib/index.js` is both the source and the artifact.

**Host requirements**: `inject = ['systemPrompt', 'tokenMeter', 'std:timer']` — **three**. `std:timer` is the cordis timer service since DSH 0.4.0-rc.1: cordis 4.3's context proxy throws when a property whose service was not declared is read (it does not return `undefined`), so the old probe `typeof ctx.setInterval === 'function'` threw and the surrounding `catch {}` swallowed it — the stale-note sweep (every 6 hours) was never scheduled while the main flow and on-demand recycling kept working. The timer is now registered through `ctx.interval(sweep, …)` on this plugin's own fiber and is cleared automatically on unload/reload; a scheduling failure logs a warning. ⚠ 0.5.0 therefore requires a host that provides `std:timer` (DSH ≥ 0.4.0-rc.1); on 0.3.x and older that inject leaves the entry pending (the whole plugin does not load), so stay on 0.4.5 there. `compaction` is still *deliberately not declared*: declaring it left the entry **pending forever** (the plugin did not load at all, taking capability 1's occupancy line with it). Reported upstream as [#9425](https://github.com/deepseek-ai/deepseek-harness/discussions/9425).

Capability 3 resolves its engine itself, at fold time, through a **ranked candidate chain** — `agent.ctx` → `ctx` → wired service — taking the first candidate that **actually carries `compactNow`** (never simply "the first that is not undefined": a property read for a service this fiber does not have answers with a **diagnostic string**, which is a trap this plugin fell into once). So the startup line `compaction=undefined/none` reports **only what the plugin's own context can see — it does not mean folding is unavailable**: this profile prints exactly that, and both automatic folds on 2026-10-12 completed.

## Configuration (every key optional)

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Master switch for capability 1 |
| `language` | `en` | `en` / `zh` wording |
| `order` | `100` | Placement inside the runtime-context block (sandbox is 110, approval 115 — so it comes first) |
| `quantumPercent` | `5` | Display step as a percentage of the window; sets the re-injection cadence |
| `paceEstimate` | `true` | Translate the headroom into this session's pace (`tight` / `critical` bands) |
| `paceSamples` | `16` | Per-step deltas the median is taken over |
| `paceMinSamples` | `3` | Samples required before any estimate is shown |
| `paceMargin` | `0.25` | Margin a higher rung must clear before the line promises more steps |
| `thresholdRatio` | `0.8` | Mirror of `dsh-compaction-basic` |
| `headroomTokens` | `65536` | Mirror of `dsh-compaction-basic` |
| `reservedCompletionTokens` | `null` | `null` reads the routed request's own `maxTokens` |
| `moderateAt` / `tightAt` | `0.5` / `0.85` | Band edges, as a fraction of the compaction point |
| `hysteresis` | `0.05` | Margin required before leaving a band downward |
| `tightAdvice` | `none` | `tight` closing sentence: `none` adds none (default), `inform` states the cost, `stop` keeps the 0.1.3 imperative |
| `authoritative` | `true` | Append the "this line is the only authority" clause |
| `staleClaimClause` | `true` | Retire earlier "context is nearly full" claims in the calm band |
| `foldClause` | `true` | Define what the fold is in the `tight` / `critical` bands |
| `freeClause` | `true` | Report how much of the window is still unused |
| `logBandChanges` | `true` | Log one `ctx.logger.info` per band change |
| `patchCompactionPrompt` | `true` | Whether to extend the compaction directive |
| `compactionRules` | see above | Rule array; `[]` disables capability 2 |
| `foldMode` | `idle` | Turn-boundary fold mode: `off` / `idle` (default) / `handoff` (experimental). The settings card writes this key and the change is live |
| `handoffAt` | `0.85` | Prep point for the handoff reminder, as a fraction of the **fold point** (not the window) |
| `handoffDir` | `''` | Note directory; empty means `$DSH_HOME/handoffs`, a relative path also resolves under `$DSH_HOME`, never the workspace |
| `handoffReminders` | `3` | Reminders per cycle, wake included |
| `subagentHandoff` | `false` | Remind delegated sessions too: the file is the registration, no wake, no fold, and after the fold only a pointer back (see above) |
| `foldAtIdle` | `false` | Legacy switch, equivalent to `foldMode: idle`; an explicit `false` means `off`. Only matters for a config that never set `foldMode` |
| `foldAtIdleMarginPercent` | `5` | Fold once the headroom is within this percent of the window (50K on a 1M window) |
| `foldAtIdleMethod` | `auto` | Channel for the request: `auto` runs the session's own `/compact` first (realm view), then falls back to the ranked service chain; `command` / `service` force one. `service` is the most predictable of the two (this profile uses it) |
| `foldAtIdleCooldownMs` | `60000` | Minimum gap between attempts, so a failure cannot hammer the engine |

**Configuration goes in the profile patch** — the same place `subagent`'s `maxDepth` and `bash-terminal`'s `defaultShell` live:

```yaml
- id: context-truth            # the id the bundle patch declares
  name: dsh-context-truth
  config:
    foldMode: idle             # off / idle (default) / handoff (experimental)
    foldAtIdleMarginPercent: 5
```

A change takes effect **immediately**: the host's volatile mechanism writes the new value straight into the running config reference (`loader._commitVolatile`) instead of reloading the plugin, which is why the plugin resolves its options per use rather than snapshotting them at mount. Verified live: editing that row flipped the running config's `foldMode` with no restart (see "Switching modes takes effect immediately" above).

> **The settings card is not generated — this plugin ships one.** This DSH build does not render a form from a plugin's `Config` schema; the host only wires the *registrations* into plugin pages (`plugins.bundle.config` / `plugins.row.config`). Since 0.3.0 this package carries `lib/client.js` (declared through `dsh.client` and `exports["./client"]`), which registers `plugins.bundle.config` with key `dsh-context-truth` and renders a fold-mode select wired to `settings.describe()` / `settings.mutate()`. It appears in the plugin page's detail view. Without that card the only way to switch is the profile patch above.

`enabled` (the master switch) is best left to the on/off toggle on the plugin list — that one does reload the plugin.

## Cost (stated honestly)

The runtime-context snapshot is **not re-injected while its bytes are unchanged**, so readings are quantized. Measured on a 1M window with the 678K compaction point and `quantumPercent: 5`:

* one full cycle (0 → 678K) changes the text **52 times**, roughly once per 13K tokens;
* the occupancy line is ≈ **124 tokens**, plus the other sections of the same snapshot ≈ 250 tokens;
* together that is **< 2%** of the cycle's budget.

What you get for it: the model stops halting or handing off because it *thinks* it is running out of context. Raise `quantumPercent` to spend less.

## Compatibility & boundaries

* Measured on **dsh 0.2.0-rc.2**; 0.5.0 was re-applied and active on **DSH 0.4.0-rc.1** (`std:timer` injection resolves). Only public seams are used (`systemPrompt.variable/context`, the `llm/stream` waterfall, `session/event`, `tools/pre-execute`, the `tokenMeter` / `sessionProjections` services). One exception: the pace estimate reads the host's `agent.phase.{turn, step}` instance field, which is not documented — when it is absent the clause is omitted entirely and the line falls back to what 0.1.3 rendered, never to a guess.
* If an agent preset sets `includeRuntimeContext: false` (for example `liangshen`), the runtime suppresses **every** runtime-context contribution and capability 1 does not apply (capability 2 is unaffected).
* If a host froze the request envelope (**this version does not** — verified by capturing a real compaction request), capability 2 logs one warning and skips — it never breaks a model call. That warning is reserved for the engine's own tagged call, so a look-alike request can never silence a later real failure.
* **Mounting twice in one scope does not fail**: bundle assembly plus a runtime injection are two assembly paths for the same plugin; the second instance detects the taken name, stays silent (one `info` line) and the first keeps serving — it never becomes a failed plugin row.
* The plugin registers **one tool only in `handoff` mode**: `handoff_ready` (register a handoff note). In `off` / `idle` it is removed from the tool catalog again, so the catalog is exactly what a deployment without this capability has; a switch lands on the **next request** (the plugin reconciles inside `agent/request` through the disposer `tools.register()` returns). Folding itself never goes through a model tool call (the plugin calls `compaction.compactNow()` directly), so in `off` / `idle` modes the model sees neither the tool nor any folding activity.
* The plugin ships **one client module** (`lib/client.js`, the settings card). It only reads `settings.describe()` and writes `settings.mutate()`; it touches no workspace and makes no network requests.

## Verify

```sh
npm test          # 101 unit tests: banding, hysteresis, quantization, free window, fold definition, idle fold and its guards, live settings changes, schema-default parity, pace estimate, degradation, directive patching, look-alike rejection, idempotence, handoff folding (reminder, registration, round-end fold, single activation, restart recovery, recycling, round-end wake, the command channel's real contract and its fallback), notes in delegated sessions (the file as the registration, fold detection, the pointer back, off by default), client card shape, the handoff reminder travelling in runtime context rather than as a message, and a live mode switch dropping it. New in 0.5.0: the std:timer sweep (registered via ctx.interval and actually sweeping, a warning when the timer is unreachable), the plugin-notice source on wakes, and the external-compaction pointer (publication, republish cap, stop on read, cleared by a new cycle, ready-note preference, nothing to point at)
```

After installing, open a new session and send one message: expanding that turn's runtime context block should show `Context occupancy (host-measured): …`, and the log carries `context-truth: none -> ample (used=… window=1000000 compactionAt=678464)`.

## Uninstall

Remove the row from the profile patch / bundles list; a restart leaves nothing behind — with one exception: handoff mode writes notes and a state file under `$DSH_HOME/handoffs/<sessionId>/`, and deleting that directory clears them.

## License

MIT
