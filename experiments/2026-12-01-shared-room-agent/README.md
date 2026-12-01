# Experiment: a coding agent in a shared chat room (and why I stopped)

**Date:** 2026-12-01
**Agent:** Claude Code did the research and set-up; the bot was [OpenClaw](https://github.com/openclaw/openclaw) on Matrix, running open-weight models (GLM, with DeepSeek as the fallback) through OpenRouter
**Result:** shelved after a bit over four months, two runs into the part that was meant to show whether it was worth having

This is the third of these in a row (after the [Dependabot agent](../2026-11-12-dependabot-review-agent/) and the [issue reproducer](../2026-11-23-issue-reproducer-agent/)), and this time I stopped before building much of anything new, which I think is progress.

The idea started as "Claude Tag, but for Matrix". Chatops assistants were looking useful in other teams, but the polished ones are all Slack-first, and Canonical is on Matrix. Bridging through Slack didn't work out, so if we wanted one we'd have to run it ourselves. I also wanted the running bot to use open-weight models through OpenRouter rather than a closed vendor's API, even though I was building it with Claude Code.

## What got built

Mostly configuration and measurement, rather than code:

* In July, a spike with [baibot](https://github.com/etkecc/baibot). The Matrix side worked fine, but the answers weren't good enough to be worth asking for.
* A test of how reliably open-weight models call tools, which was good enough to carry on, with conditions.
* At the end of August, an ecosystem refresh turned up OpenClaw, which my July research had missed entirely. It had a Matrix channel, OpenRouter support with tool calling, and an in-room approval step with a named list of approvers, so a spike showed the pieces fitting together in a day. End-to-end encryption worked, approvals included, and almost everything survived a restart (apart from an approval that was still pending).
* Gates for multiple users in a room, and for a mention that sits unanswered for a day. A mention survived 26 hours, and what eventually loses messages is volume, not time.
* A model bake-off in October, which picked GLM-5.3 Flash, but mostly showed that a clear rule in the system prompt about what the bot should refuse matters more than which model you use. Then a fair amount of work making OpenClaw's own prompt and memory behave: a room configuration with an allow list of tools, memory writes off, and local embeddings. A plain answer took a median of 4.6 seconds.

By November most of the chatops ideas had gone. Review and CI notifications would only duplicate what the team already gets by email, I can already file an issue from a conversation with my own Matrix client, and a scheduled digest wasn't convincing. One idea was left: using a shared room to build things together. The claim was that a room adds something over each of us running our own coding agent and sharing the result as a PR, because it moves the shared part of the work earlier:

1. The thread is the spec: the task starts from a discussion everyone can see, not from a prompt one person rewrote.
2. Someone else can steer the agent mid-task ("there's already a helper for that"), before a PR exists.
3. One person can start something and another can carry it on in their day, with the state in the room.

I time-boxed that to the middle of December, with shelving as the expected outcome. The first phase was me alone: can the bot run freely inside a sandbox, with pushing a branch to my fork as the only thing that needs approval? The second phase, only if the first passed, was a session with two or three teammates.

## What happened

The sandbox part worked, entirely through configuration (after the upgrade to the latest OpenClaw quietly opened the chat rooms up, and I had to lock them down again). Inside the sandbox the bot could run anything. The push to my fork went through a wrapper that needed my approval in the room, and that held: at one point the bot asked to run a command on the host to debug the wrapper, I said no, and it went back through the gate.

I ran it on two real `charmlibs` issues. The first produced a branch that needed a few style fixes by hand, and it's now a draft PR. The second produced a branch in about 15 minutes for 67 cents, with the unit tests passing. I'd asked it to post the API it was planning in the thread before writing it, and it didn't. I steered it once, with three points, and it acted on two of them.

Both of those are fine results for a coding agent. The problem is that they aren't results for a *shared* coding agent. All of the steering was mine, and I can steer my own agent in my own terminal. The one step that would have given anyone else an early look (posting the planned API first) was the step the bot skipped. And each run finished in about 15 minutes, which is less time than it takes for someone else on a team spread across timezones to notice there's something to look at.

## What I learnt

### Check the claim against what you already have

When I wrote the three advantages down, each one already had a home. An issue is a written, shared spec that anyone can read before work starts. A draft PR is the early look, and review comments are the steering. A pushed branch is the handover, and anyone can pick it up with their own agent. The only genuinely new thing is two people steering the same run at the same time, and that needs two people online together during a 15-minute task. For a team of seven working mostly asynchronously, that will be rare. I should have tried to name a real task where two of us would want to steer the same run at the same time, before setting anything up. I couldn't have.

### Earlier isn't the same as cheaper

The reason this looked attractive is that review is where our time goes at the moment. But a room doesn't reduce review: it produces PRs at the same rate, and they still get reviewed at the end. Moving a correction from a review comment to a chat message only helps if someone is there to make it, and it adds a bot account, a policy sign-off, a room and a sandbox to keep running.

### Scope down sooner

Most of the four months went on getting the chat loop trustworthy (model choice, refusals, memory, restarts), for features that I then dropped in one sitting because the team already had them some other way. The narrowing should have come first.

### The pieces that are worth keeping

"Run freely in a sandbox, approve only the push" is a good shape for an agent with access to real repositories, and it can be done entirely with configuration now, at least in OpenClaw. A clear refusal rule in the prompt also mattered more than the choice of model, which I suspect is true well beyond chat bots.

## What's next

Nothing. The VM is gone and the second run's branch went with it. If someone on the team wants to try this with a real case where two people want to steer the same run at the same time, I've kept notes on the configuration, but I don't expect to come back to it.
