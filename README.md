# tokenwise

[![CI](https://github.com/cpibia/tokenwise/actions/workflows/ci.yml/badge.svg)](https://github.com/cpibia/tokenwise/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/cpibia/tokenwise)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-2f5be8)](#install)

**Spend tokens where the work needs them.** tokenwise is a Claude Code plugin that sizes every request before it runs and sets model and effort to match: a quick question goes to Haiku, a hard diagnosis to Opus at high effort, and a botched result is redone one level up.

<p align="center"><img src=".github/assets/session.svg" alt="Five requests in a session started on Opus: a quick question runs on Haiku, real work runs on Sonnet at high effort, a redo asks to move up to Opus" width="880"></p>

```
/plugin install tokenwise --marketplace cpibia/tokenwise
```

## Why

Most Claude Code users pick one model and leave it there. Then a "what day is it?" runs on the strongest model at the same effort as a production deploy, and a long session pays to re-read hundreds of thousands of tokens of context on every tool call.

tokenwise works on both levers:

- **the right model and effort for each request**, chosen by a small classifier call before the work starts;
- **a lighter context**, by offering `/clear` or `/compact` at the moments where dropping the history costs nothing: a new task, the next one after a finished task, or a return after the prompt cache has expired.

## What it looks like

A session started on Opus:

| You type | Tier | Runs on | Why |
| -------- | ---- | ------- | --- |
| "what day is it?" | 2 | Haiku · medium | a simple question on a small context |
| "add validation to the login form" | 5 | Sonnet · high | the first working request settles on its tier's level, lighter than Opus, no question asked |
| "which files did you touch?" | 2 | Haiku · medium | a light request moves down at once; Sonnet keeps its cache warm |
| "now add a test for it" | 5 | Sonnet · high | back to the model the session works on, its cache still warm |
| "it doesn't work, redo it" | 6 | asks for Opus · high | a redo runs one tier higher, and Opus is above the level the session settled on |

The status line shows the level whenever it differs from the session's own, and every decision is logged with its reason so you can check it.

## Install

At the prompt of a terminal session:

```
/plugin install tokenwise --marketplace cpibia/tokenwise
```

From a shell:

```
claude plugin install tokenwise --marketplace cpibia/tokenwise
```

In the desktop app, where `/plugin` does not run: click + next to the prompt box, then Plugins, Add marketplace with `cpibia/tokenwise`, then Add plugin.

To try it from a local clone without installing: `claude --plugin-dir /path/to/tokenwise`.

Requires a Claude Code release with plugin function hooks, and access to the models on the scale below.

## How it works

**Sizes every request.** A small classifier call places the request on an eight-tier scale, from small talk to the hardest open problems:

| Tier | Level | For |
| ---- | ----- | --- |
| 1 | Haiku 5.5 · low | chat, greetings, questions about the conversation |
| 2 | Haiku 5.5 · medium | look up one fact or run one command and report it |
| 3 | Sonnet 5.5 · medium | mechanical steps: commit and push, rename, run an existing script |
| 4 | Sonnet 5.5 · high | everyday work with a clear scope, looking something up on the web or in connected tools and reporting on it |
| 5 | Sonnet 5.5 · high | features, new scripts, deploys, production systems |
| 6 | Opus 5.5 · high | diagnosis, irreversible operations, long unattended work |
| 7 | Opus 5.5 · xhigh | very long autonomous work, intermittent defects, architecture, audits |
| 8 | Fable 5.2 · high | only when tier 7 has failed or the problem is exceptionally hard |

**Adjusts effort on its own.** On the model in use, effort follows the tier with no question asked, up or down at once: changing effort keeps the prompt cache, so there is nothing to wait for.

**Moves to a lighter model when it pays off.** The prompt cache belongs to one model, so the first call on another model writes the whole context instead of reading it. tokenwise weighs that write against what the next couple of requests save on the lighter model, from list prices and the calls and output a request of that tier makes on average. In practice a question or a single command (tiers 1 and 2) runs on Haiku at almost any context size; everyday work moves from Opus to Sonnet while the context is under about 45k tokens, a feature or a deploy under about 100k, and from Fable well beyond that; otherwise the model stays and only the effort comes down. The next request that needs more goes back to the model the session works on, without asking, and finds its cache still warm. A redo never moves to a lighter model.

**Asks before switching to a stronger model.** Going above the model the session works on mid-conversation makes Claude re-read everything without the prompt cache, so tokenwise proposes it and tells you what it costs. On the first working request of a session the switch is cheap: a lighter level, such as Sonnet on a session opened on Opus, is applied at once and becomes the model the session works on; a stronger one is recommended, and when that would be Sonnet it also offers Opus for the whole session, since a preparatory first step is often followed by heavier work.

**Escalates on rework.** When you say the last result is wrong or has to be redone, the redo runs at least one tier above the level that produced it. Repeating a failed attempt at the same level rarely fixes it; this is also the only way the scale reaches Fable for ordinary work.

**Respects "keep".** Answer a model question with the level in use and tokenwise stops proposing a stronger model for that session, except to redo failed work. Effort still follows the work, up to that model's ceiling.

**Offers a clean start.** When the context is above a threshold (120k tokens by default) and the request starts unrelated work or the next task after a finished one, or you come back after more than an hour and the cache has expired, it asks whether to clear or compact first. Either way your request is sent right after, in the lighter session.

**Sizes generic subagents.** `general-purpose`, `Explore`, `Plan` and `claude` subagents start without the conversation, so choosing their model costs nothing: tokenwise picks it from the brief, up to Opus · high. A model the session chose for a subagent is kept and only its effort is set. Subagent types that declare their own model are left alone.

**Keeps Claude informed.** When the model changes, the model name in the system prompt and in `Co-Authored-By` lines is corrected.

**Writes a journal.** Every decision is one line in `~/.claude/tokenwise/<date>.<session>.jsonl`, with the tier, the reason and the outcome, so you can check afterwards what it estimated and tune it.

## Commands

| Command | Effect |
| ------- | ------ |
| `/tokenwise` | shows whether it is on, the level in use and this session's journal for today |
| `/tokenwise off` / `on` | turns it off or on for this session |
| `/tokenwise reset` | back to the session's own model and effort |
| `/tokenwise eval seed` | writes up to 200 of your past requests from the journal to `~/.claude/tokenwise/eval.jsonl`, each with `"tier": null` for you to fill in |
| `/tokenwise eval` | runs the classifier on every labelled line of that file and reports how often it got the tier right, and in which direction it erred |
| `~ your request` | skips tokenwise for one request |

Picking a model with `/model` or an effort with `/effort` always wins: tokenwise drops its own choice as soon as it sees yours, and logs it as a sign the level was off.

## Options

In `/config`, under tokenwise:

| Option | Values | Default |
| ------ | ------ | ------- |
| Language | `auto`, `en`, `it` | `auto` follows the language Claude Code is set to |
| Classifier model | `sonnet`, `haiku` | `sonnet`; `haiku` costs about a twentieth and answers faster, at some cost in accuracy |
| Offer a clean start above | `off`, `80k`, `120k`, `160k` | `120k` |
| Your work and tools | free text, up to 1,000 characters | empty |

The last option is sent to the classifier with every request. A couple of lines such as "I build Laravel apps and deploy on Coolify; anything touching production or client data is serious work" make its estimates noticeably closer to how you work.

## Tips

- **Autonomous runs: one subagent per task.** tokenwise sizes the request you type, not the steps Claude takes on its own. When you hand over several tasks at once, ask Claude to give each task to a subagent: each one is then sized on its own brief, so an easy task runs on Haiku and a hard one on Opus.
- **Start sessions on Sonnet** if most of your work is everyday coding. tokenwise offers Opus when a request needs it, and on the first working request of a session the switch is cheap.
- **Read the journal** after a few days. A `reason` you disagree with is a misjudged tier; the "Your work and tools" option is the quickest way to correct it.
- **Measure before and after a change.** Label a few dozen requests once with `/tokenwise eval seed`, then run `/tokenwise eval` before and after editing "Your work and tools" or switching the classifier model. Below the label means work that may need redoing; above it means spend the work did not need. Seeded lines hold only the first 160 characters of each request and none of the conversation before it, so add `"previousReply"` to a line when the request only makes sense after the reply (a bare "yes", for example).

## What it saves

Measured on the author's own Claude Code use, over the same number of typed requests before and after installing it (774 each), at list prices and with the classifier calls included: the average cost per request fell by 47%. The two largest changes were that each model call re-read about half as much context, and that a request took a fifth fewer model calls.

That is one developer's mix of work, not a promise for yours. To run the same comparison on your own transcripts once you have a few hundred requests with tokenwise:

```
scripts/compare-usage.sh --requests 300
```

## What it costs

- **One classifier call per request you type and per generic subagent.** The instructions are about 2,000 characters, plus at most 1,500 characters of your request and 800 of the last reply: roughly 1,000 to 1,500 input tokens, and at most 300 output tokens. On Sonnet 5.5 at list prices that is about half a cent; on Haiku 5.5, a few hundredths of a cent. These figures come from the prompt's size, not from billing. On a subscription the calls count toward your usage limits.
- **A short wait before each request starts**, while the classifier answers: usually one or two seconds, never more than 20. If the call fails or times out, the request goes through unchanged.
- **No call at all** for bare confirmations ("ok", "go ahead", "sì, procedi") after substantial work: they continue at the level already set.

## Privacy

- **What is sent, and where.** For each request you type, the classifier call sends the request (first 1,500 characters), the end of the last reply (800 characters), a pending question if there is one, and your "Your work and tools" note. For a generic subagent it sends the subagent's description and brief. These calls go through Claude Code's own API client to Anthropic, the same destination as the rest of your session. Nothing is sent anywhere else.
- **What is stored, and where.** Only the local journal in `~/.claude/tokenwise/` (or under `$CLAUDE_CONFIG_DIR`). It is never uploaded.
- **What it changes.** The model and effort of your requests and of generic subagents, the model name in the system prompt and attribution lines, and, only after you choose it, a `/clear` or `/compact` followed by resending your request. It reads no files outside its journal and runs no shell commands.

## Limits

- **The plugin hook API is early access.** Claude Code's function hooks may change between releases, and tokenwise may need an update when they do.
- **Interactive sessions only.** In `claude -p` and other runs with nobody to ask, it does nothing.
- **One level per request you type.** It does not re-assess the steps Claude takes on its own; see the tip on subagents above.
- **Managed organizations.** Where an organization manages Claude Code, some hooks do not run for plugins a person installs. Model and effort still change; the model name in the system prompt may not be corrected.
- **The classifier is a language model.** It can misjudge a request. Between two tiers it is told to pick the higher one, since too little means work to redo. The journal is there to check it.
- **The tier scale is written for Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2.** When new models arrive, `TIERS` and the effort table in `hooks/tiers.ts` need updating. Tiers that use a model your plan does not include will not work.
- **The journal is never pruned.** One small file per session and day; each line holds the first 160 characters of a request and the working folder.

## Contributing

Bug reports, misjudged tiers and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). A journal line showing a request and the tier it got is the most useful report you can send. For security issues, see [SECURITY.md](SECURITY.md). Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

```
claude plugin validate .
claude plugin test .
```

The policy (`hooks/policy.ts`) is pure and covered by tests: tier escalation, the cost check behind every model switch, light requests on Haiku and the way back, the "keep" rule, fresh-start conditions, confirmation detection. `hooks/register.test.ts` plays the engine for a typed request and for the subagent path.

## License

[MIT](LICENSE) © 2026 Cristian Pibia
