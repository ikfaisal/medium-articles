# I Was Losing My LLM Budget Mid-Session. So I Built a Menu Bar Widget.

**Our org already had a gateway and a dashboard. I needed the numbers in front of me — not one tab switch away.**

---

You're deep in a Claude session. You've been going back and forth for twenty minutes, you're close to something, and then the CLI stops and prints a budget exhausted message. Cold stop. No warning. Just done.

That happened to me enough times that I stopped accepting it as normal and started thinking about what to do about it.

---

## The Setup: A Shared Gateway, a Weekly Budget

At Vivanti, we run an internal LLM API gateway. You get a single API key, access to Claude, GPT, Gemini, and DeepSeek through one endpoint, and a weekly spend budget that resets on Monday. It's a genuinely good setup — one key, multiple models, controlled costs, no individual billing accounts to manage.

There's a dashboard too. It shows your spend by day, by model, by call. The data is all there.

The problem wasn't the data.

---

## The Real Problem: Surprise Cutoffs

The dashboard tells you what you spent. It doesn't tell you what you're about to spend, and it certainly doesn't interrupt you while you're working to let you know you're getting close.

The first signal that your budget is nearly gone is the error message. And that message arrives at the worst possible moment — mid-session, mid-thought, after you've already built up the context that just got wiped.

Checking the dashboard would have helped, technically. But checking the dashboard meant stopping what I was doing, opening a browser, navigating to the right page, reading a number, and then switching back. That's four or five context switches to answer one question: how much do I have left?

In practice, I just didn't check. I'd forget until the error reminded me.

---

## The Fix: Poll the Gateway, Show It Always

The gateway exposes a `/spend/logs/v2` endpoint — paginated per-call records for the current week, each one with the model, token counts, and cost. Exactly the data I needed, available programmatically.

So I built a small Python poller that hits the endpoint every 5 minutes, pulls any new records since the last sync, and writes them to a local SQLite database. Deduplication is handled by `request_id` — each call from the gateway has one, and `INSERT OR IGNORE` with a unique index on that column means reruns are always safe. The poller runs as a macOS LaunchAgent in the background, starting at login, logging errors to `/tmp` if anything goes wrong.

The gateway doesn't always have `/spend/logs/v2` enabled — it's a LiteLLM admin setting. So there's a fallback: `/key/info` returns the total spend for the current billing period. The poller stores the last-seen total, computes the delta on each run, and logs that as a single aggregate entry. Same SQLite table, same Swift reader, just less granular.

A native Swift menu bar app reads that SQLite database every 30 seconds. It shows the cost today, total tokens, and a budget arc — a small circular indicator that fills as the week's spend grows toward the weekly limit. When you're at 20%, it's violet. When you're at 70%, it's amber. When you're close, it's red.

The number is always there, in the corner of the screen, without me having to do anything.

---

## Why Not Just Use the Dashboard?

The dashboard is good. This isn't a criticism of it.

But there's a real difference between data you can access and data that's in front of you.

The clearest example I can give: I was working through a tricky refactor in Claude Code, a long back-and-forth where I'd been building up context across a dozen turns. Claude had just produced something I actually wanted to look at carefully, and I was about to ask a follow-up — and it stopped. Budget exhausted. The session was over. The context was gone. Starting over with a fresh session meant re-explaining the whole thing from scratch.

I knew the dashboard existed. I knew where to find it. It just didn't occur to me to check it while I was in the middle of something. Checking felt like a task, and tasks have friction, and when you're focused, friction means you skip them.

The widget removes that decision entirely. The number is just there in the corner of the screen, the same way the clock is. You don't decide to check the time — you glance at it when it's relevant. When the arc starts looking amber, I notice it before I get cut off. I wrap up the session, switch to a cheaper model, or decide the next thing can wait until Monday. The budget becomes something I manage instead of something that surprises me.

---

## The Part That Was Worth Building

The widget took a weekend. The polling logic is about 200 lines of Python. The Swift app is simple — a popover with three tabs: today's stats, a 7-day bar chart, and a settings screen for the weekly budget. Nothing fancy.

What made it worth building wasn't the code. It was the change in how I work. I'm no longer guessing where I stand. I'm not getting cut off mid-session. I don't have to interrupt what I'm doing to go check a dashboard I'll probably forget to look at anyway.

The gateway and the budget were already there. The dashboard was already there. The only thing missing was a number I could see without breaking my flow.

Sometimes the useful tool is the small one that removes the last bit of friction between you and information you already had access to.
