# Dot

**Dot is my personal AI assistant.** It is a chat on my phone that hands real work on my Mac to Claude Code workers, checks every risky step, and asks me to tap Approve before anything hard to undo happens.

I designed it and I am the only developer. I use it every day.

> **This repo is a showcase.** It holds documentation and pictures only. The source code is private, and the screenshots below are demo data, not my real jobs or chats.

## Why I built it

I wanted an assistant that can actually do things on my machine: research, builds, reminders, changes to my own projects. But an assistant that can act on a real computer is only useful if I can trust what it will not do.

So the main design question was not "what can it do?" but "what must it never do without me?" Dot is built around that: the rules live in code, not in a prompt that a model can talk its way around.

## How a request flows

```mermaid
flowchart TD
    A["You, on your phone<br/>ask in chat"] --> B["Dot front desk<br/>answer, remind or start a job"]
    B --> C["Worker in its own git worktree<br/>a Claude Code process with a guard hook"]
    C --> D{"Guard and checker<br/>risky steps are reviewed"}
    D -- "denied: never runs" --> C
    D -- "hard to undo" --> E["Your approval<br/>signed, single-use tap on your phone"]
    D -- "safe" --> C
    E --> C
    C --> F["Report<br/>what changed, what ran, what needs you"]
```

1. I ask in the chat on my phone.
2. The front desk decides what the request is: just answer it, set a reminder, or start a job.
3. A job runs as a Claude Code worker in its own git worktree, so my main checkout is never touched.
4. Before each risky tool call, a guard hook and a checker model decide: allow it, hold it for my tap, or refuse it.
5. Anything hard to undo waits for my approval on my phone.
6. When the job ends I get a report: what changed, what ran, and what needs me.

## The main parts

- **Chat.** The front desk. It answers, sets reminders, or turns a request into a job with a plan.
- **Jobs with plans.** Each job has a plan whose steps tick off, a git worktree, a job lifecycle, restart recovery, pause and resume when usage limits hit, and a report at the end. Up to three workers run at once.
- **Approvals.** Hard-to-undo steps arrive as phone notifications with Approve and Deny. Each tap is signed and works once.
- **Routines and schedules.** Recurring work such as a morning summary or a daily report, with the recent runs shown.
- **Reminders.** Asked for in chat, delivered to the phone.
- **Shared memory.** One memory that Dot and my other assistants read and write.
- **Specialists.** Focused helpers that Dot can hand a kind of work to.
- **Model routing.** Rule-based routing across Haiku, Sonnet and Opus by task type and complexity, with prompt caching.

## Safety design

The safety rules are enforced in code, in layers:

- **Workers cannot push to main, deploy or spend money without my tap.** Those steps stop and wait for an approval on my phone.
- **Risky steps are reviewed.** A guard hook runs before every worker tool call, policy rules apply, and a checker model reviews what the rules do not settle.
- **Denied steps never run.** A refusal is final; the worker carries on with the rest or reports what it could not do.
- **Production is off limits.** Workers have no production access at all: no deploys, no live-database writes, no pushes to main.
- **Approvals are signed and single-use.** An old approval cannot be replayed for a different step.
- **One job, one worktree.** Code changes happen on a job branch in a separate git worktree.

## Screenshots (demo data)

These are from the demo version of the screens, labelled DEMO DATA. The invoice app, job numbers and approvals are made up.

| Chat | Job plan and guard activity |
| --- | --- |
| <img src="docs/images/dot-chat-hands-work-to-worker-demo.jpg" alt="Dot chat screen with demo data: a request to add dark mode to an invoice app is handed to a worker, shown as a job card with plan steps" width="320"> | <img src="docs/images/dot-job-plan-and-guard-activity-demo.jpg" alt="Dot job screen with demo data: a five-step plan ticking off, and a guard activity list showing edits allowed, a git push that asks me, and a production deploy marked never" width="320"> |

| Approval card | Routines |
| --- | --- |
| <img src="docs/images/dot-approval-card-demo.jpg" alt="Dot approvals screen with demo data: a git push held for my tap with Approve and Deny buttons, plus an approved and a denied request below it" width="320"> | <img src="docs/images/dot-routines-demo.jpg" alt="Dot routines screen with demo data: three scheduled routines, a morning summary, a daily report and a paused weekly backup check" width="320"> |

## Tech stack

Python, a JavaScript PWA for the phone, SQLite, Claude Code, the Anthropic API, MCP, Git worktrees, and Tailscale to reach it from my phone.

## What I did

I am the designer and sole developer: the front desk, the job runner, the guard hook and checker, the approval flow, the schedules and reminders, the shared memory, and the phone app.

Numbers from my own use, as of late November 2026: 520+ jobs run and 496 completed, 649 automated tests, and 77% of input tokens served from the prompt cache over about 1,100 API calls.

## Honest status

Dot is a personal tool, not a product. It runs on my own Mac for my own work, and it is not for sale or open for sign-ups. The source is private; this repo shows what it does and how it is built.

## More

- My work: [prateekverma.in](https://prateekverma.in)
- Other projects: [Spendly](https://github.com/Pvk1294/Spendly), [QuietApply](https://github.com/Pvk1294/quietapply)

*The source is private, and the pictures are demo data.*
