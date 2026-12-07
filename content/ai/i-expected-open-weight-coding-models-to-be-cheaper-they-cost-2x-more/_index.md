
+++
title = "I Expected Open-Weight Coding Models to Be Cheaper. They Cost 2x More"
date = 2026-12-07T15:00:00+00:00
draft = false
+++

Open-weight models have a reputation. They're a bit behind the best proprietary models, and a lot cheaper. So I put two of the best of them against two OpenAI models, on real issues in a real repository, and asked three questions.


**Are they really cheaper? Are they really behind?** And if the answer to either is no, **why would you use them?**


The first answer surprised me. Both open-weight models **cost more than twice as much** as an OpenAI model that lists at the same price per token. One of them lists cheaper, and it still cost more. **Price per token is not price per task.** How many tokens a model burns, how long it works, and which line of the price list you actually pay decide the bill, and none of that is on the price page.

The second answer depends on who's grading. The open-weight models broke the build less often than both OpenAI models, and one of them was the only model that respected the project's architecture. Yet the AI judges still ranked it below both OpenAI models, and both were less often ready to merge. Meanwhile, OpenAI's most expensive model spent more than twice as much addressing review comments on one change as it did writing it.

By the end of this video, you'll know which of those reputations hold up, what these models really cost per task rather than per token, and when it makes sense to use them anyway.

<!--more-->

{{< youtube 7APOB-yiQBg >}}

## How I Compared Proprietary and Open-Weight Models

The rule behind the whole experiment is simple. Deterministic checks come first. A change that breaks something loses to one that doesn't, and AI judges only decide between equals.


The work comes from real, open issues in [Agent Deck](https://agent-deck.devopstoolkit.ai), my open-source workspace for running many coding agents side by side. I picked it because it's a hard test for a model. It's written in Rust, it has a desktop app, thousands of tests, strict CI, and detailed instructions for agents to follow.

I used open issues on purpose. Most of Agent Deck's existing code and tests were written by Claude, so using already solved issues, with their tests as the "correct answer", would favour whatever model wrote them. Instead, every model got the same unsolved issues with the same task text, all four started each issue from the same commit, and the project's own checks decided whether the work broke anything. A nice side effect is that every issue ended with the best pull request merged, so the experiment did real work too. Every one of those pull requests, merged or closed, is still on GitHub in the Agent Deck repository, if you want to check my work.


Every model ran inside the same coding agent, [OpenCode](https://opencode.ai), with the same version, the same plugins, the same instructions, and the same reasoning effort, set to high. Coding agents differ a lot, and I didn't want to compare the agents. Only the model changed.

And the agents never knew they were being compared. The worktrees and branches had random names, the script that picked the model lived outside the repository, and nothing in the task mentioned models. Each run stopped once its change was committed with the checks green. No pushing, no pull requests. Otherwise, a later run could find an earlier model's pull request on GitHub and copy it. Agents in this repo check GitHub all the time.


Each run was measured in a fixed order. First, **does it break anything?** That's CI, and nothing else. No AI opinions. CI can't tell you whether a new feature does what it should. A model that misunderstands the task writes tests that misunderstand it too, and they pass. What CI can tell you is that nothing the project already checks got broken. Second, **is it ready to merge?** That's the repository's own approver, an AI workflow running Claude Sonnet. Ready to merge means approved, with nothing left for me but the merge button. Anything else means I have to step in. Third, **what did it cost?** In dollars, not tokens, because tokens from different vendors aren't the same unit. Fourth, **how long did it take?** And only then, **which change is better?** That's for the judges: two AI models comparing two pull requests at a time, blind, on scope, fit with the codebase, tests, docs and clarity. A change that broke CI always loses to one that didn't, so the judges only decide between equals.

The judges are where most model comparisons go wrong, so they got the most care. Judges tend to prefer their own family, so I used two from different families, Claude Opus 5.5 and Gemini 4 Argon. Each judge saw each pair twice, with the order swapped, because judges also tend to prefer whatever they see first. That's four votes per pair, and the majority wins. That swap mattered. On one issue, Opus preferred whichever change it was shown first in four out of six pairs. Without the swap, those would have counted as wins.

## Tracing AI Coding Agents with Dash0


With four models working at the same time, for hours, I needed one place where I could observe everything: every run, every tool call, how many tokens of each type went in, what came out, and what it cost, without trusting anyone's summary. That matters more than it sounds, and we'll see why when we get to cost. And I needed to observe all of that without touching the agents. Agent Deck records every keystroke, click and scroll in an agent's pane as a human stepping in, so once the runs started, looking at them the usual way would have contaminated the data.

That's observability: traces and metrics, shipped to a backend through OpenTelemetry. OpenTelemetry mattered here because the data came from different places. Agent Deck, OpenCode and the judges each sent theirs in their own way.


I used [Dash0](https://dash0.com). It's great for observability in general, and even better for this job, for three reasons. It's **built on OpenTelemetry**, so everything landed in one place without translation: every run, every token count, and every judge's verdict next to the run it graded. It **ties every session to its branch and commit**, so each run joined straight to its pull request, and from there to CI and the approver. And it lets me **ask questions afterwards**, through its assistant, Agent0, which you'll see later, when one review round cost more than twice the change itself.


It's also how I watched the runs while they worked: which were still going, what each had spent so far, and how loaded the machine was, so I'd know all four models worked under the same conditions. They mostly did. During one issue, another of my agents was working on the same machine for a while, but all four models shared it, and the machine was rarely anywhere near full.

![](proprietary-vs-openweight-models-dash0-four-runs.png)

Dash0 also sponsors this video. If you run coding agents and want to know what they really cost you, the link is in the description. Now, the four models.

## GPT vs Kimi vs GLM


Four models, from three vendors. On the proprietary side, two from [OpenAI](https://openai.com): GPT-6 Astra, its top model, and GPT-6.1 Sol, its mid tier. On the open-weight side, Kimi K3.1 Pro from [Moonshot AI](https://www.moonshot.ai), and GLM-5.3 from [Z.ai](https://z.ai), the newest open-weight releases from both, with weights published on Hugging Face.


Here's how their list prices compare, with Sol as the baseline. Astra costs five times as much, for both input and output. Kimi costs exactly the same as Sol. And GLM is the cheapest of the four, about a third cheaper than Sol on input and less than half its price on output.

![](proprietary-vs-openweight-models-prices.png)


That's unexpectedly fucked up. I honestly expected open-weight models to be the cheap option. That's the whole story, right? Evil corporations squeeze every dollar out of us, and open models are the counterweight. Well, Moonshot sells its newest model at exactly the price OpenAI charges for its mid tier, and Z.ai isn't far below. Both are still much cheaper than Astra, OpenAI's top model. But **open-weight models no longer sell at budget prices**, at least not when you use them as a service. And since every vendor swears its newest model is the best, price is all we can compare so far. Whether any of them is worth it is what the rest of this video is about.


On paper, then, GLM wins. If it's anywhere close to the others in quality, it's a no-brainer. And Astra needs to be way ahead to justify five times the price.

You might be wondering where Claude or Gemini is. This isn't a comparison of every model out there. It's proprietary against open-weight, with a few representatives on each side. The frontier labs price their tiers about the same and leapfrog each other every couple of weeks, so OpenAI stands in for the proprietary side, while Claude and Gemini judge instead of competing. Just don't read OpenAI's numbers as Anthropic's or Google's. As you'll see, list prices don't predict what a task costs. What does carry over is the method: same agent, real issues, the project's own CI catching what broke, and dollars per task instead of dollars per token. Run it on your own repository with the models you're considering.

Why these two open-weight models and not others? I looked at DeepSeek, Qwen, MiMo, Mistral and a few more. The leaderboards disagree about which open-weight model leads, and most of their numbers are reported by the vendors themselves. That's exactly why I ran real work instead of quoting benchmarks.

Each model went through its own vendor's API, with a pay-as-you-go key. No subscriptions, no coding plans, and no third-party hosts. That's not how most people pay for coding agents, but it's the only way to get a bill that can be compared model to model and task by task. A subscription charges a flat price for a usage limit, and the vendor can route, throttle, or serve it differently, so it hides what each task cost. With API keys, the vendor serves its own model, and the bill is exactly what that vendor charges per token. So this is open-weight models as a service. Run the same weights on your own hardware, and the cost side works completely differently. The quality results should carry over, as long as it's the same weights at full precision, but the cost results won't. I'll come back to both, because they matter for the verdict.

I ran six issues. Each model did each issue once, all four at the same time on the same machine, except for one issue where each model ran three times, to see how much a model varies from run to run. Thirty-two implementations in total, eight per model. One run per issue can't separate models with statistical confidence, so read everything that follows as tendencies, not a leaderboard.

Let's start with the most basic question. Did the code break anything?

## Which AI Models Wrote Code That Works


Every single run finished, committed its change, and reported that every check passed. Thirty-two out of thirty-two. So, by their own account, all four models did all of the work.


Then CI ran. Kimi was green on seven out of eight. So was GLM. Astra was green on five. And Sol, on four. **Half of Sol's changes broke CI.**

![](proprietary-vs-openweight-models-ci.png)

Most of Sol's failures came from the one issue I ran three times per model, so that issue counts three times in those numbers. Kimi was green on all three runs. And it wasn't flaky CI. I re-ran one of the failures on its own, and it failed the same way.


The other failure is the one that matters later. On one issue, three of the four models broke an architectural rule the project enforces in CI: one part of the app reaching into code it isn't allowed to touch. Their own checks didn't run that rule, so they never saw it. GLM was the only one that kept it.

![](proprietary-vs-openweight-models-rule-broken.png)


So on not breaking things, the open-weight models came out ahead, Kimi and GLM tied, and GLM's no-brainer still holds. The proprietary models were faster to say "done", and more often wrong about it. And honestly, I went in expecting open-weight models to be cheaper and worse. I was ready to declare victory early: much cheaper, only slightly worse, done, go open-weight. So far, I've been wrong on both counts. They're not the bargain I expected, and they broke things less often than OpenAI's models did. My ego is being crushed. Still, not breaking anything isn't the same as being right, let alone good. Let's see what the approver and the judges thought.

## Which AI Models Wrote Code Worth Merging


In that repository, two review bots, Qodo and Greptile, review pull requests, and they commented on almost every one of the models'. So almost nothing came out clean on the first try, though a bot comment isn't always a real problem. Bots raise false alarms too. So each model got one more session on its own pull request: read the comments, fix what's real, answer what isn't, push, and go as many rounds with the bots as it chose. Then the approver took over. It won't look at a pull request while CI is red or a comment is still open. When it does look, it checks that every finding got a real answer and that the project's own rules were followed. The ideal ending is an approval, with nothing left for me but to merge. Anything else means I'd have to step in and tell the agent it isn't done. That's changes requested, or no ruling at all because a comment was left open.


Across the five issues where each model ran once, Sol ended up approved three times, Astra three times, Kimi twice, and GLM not once.

![](proprietary-vs-openweight-models-review.png)


So on being ready to merge, the board flips. Sol and Astra tie, with three approvals each, Kimi got two, and GLM, the model that kept CI green most often, got none. GLM's no-brainer is in real trouble, and my original guess is creeping back. Open-weight models might be worse after all, just not the way I expected. They don't break things. They just don't finish the job. My ego might survive this yet. Whether they're at least cheaper, we'll get to.


The review round also showed something I didn't expect. Some models stop after one pass. Others keep going until the bots have nothing left to say. Astra was the most persistent. On a tricky daemon bug, it fixed the comments, pushed, waited for the bots to review again, fixed the new findings, pushed again, and did that three times. Nobody told it to. **The review round cost more than twice the change itself**, and more than twelve times what Sol spent on the same round. Sol stopped after one pass, a bot found something new in its fix, and the approver never got to look at it.

![](proprietary-vs-openweight-models-review-round-cost.png)


So I asked Agent0, the assistant in Dash0, why. Every turn re-reads the whole conversation, and each push and CI wait made it longer, so the turns kept getting more expensive.

![](proprietary-vs-openweight-models-agent0.png)


On that daemon bug, the bots found something new in five of the seven fixes pushed, so "no open comments" was a moving target. **Only the models that kept going got approved.** Kimi and Astra did. Sol and GLM stopped after one pass, and didn't. So persistence isn't waste. It's what finishing the job costs. Astra just charged about three times what Kimi did for the same result.


Now the judges. Across all six issues, Astra came out on top, nine wins and six losses, just ahead of Sol with eight and seven. GLM was third, with six and seven, and Kimi last, with six and nine. GLM owes its third place to the issue with the architectural rule. It was the only working change there, so it beat the three that broke it.

![](proprietary-vs-openweight-models-judges.png)

But the judges were noisy. Seven of the thirty-six pairs ended two votes to two, and on two issues, Opus and Gemini split over GLM the same way every time: Opus for it, Gemini against. Take the judges as a signal, not a verdict.


So there's no single "best code". The proprietary models won more often with the judges and the approver, and the open-weight models broke CI less often. Astra came out on top with the judges, but only just ahead of Sol, and nowhere near far enough to justify five times the price. Which brings us to the reason most people look at open-weight models in the first place. Money.

## What Open-Weight Models Really Cost


Here's the total, every implementation and every review round, with Sol as the baseline. Kimi cost about twice as much. GLM, two and a half times. And Astra, about five times.

And those totals are a floor. For every pull request that didn't end up approved, the real bill is higher, because that's where I'd have to step in and send the agent back for more rounds.

Per token, Kimi charges exactly what Sol does, yet per task it cost twice as much. GLM is the cheapest per token of the three, yet it cost the most per task. Only against Astra are the open-weight models cheaper, by roughly two and a half to three times.

![](proprietary-vs-openweight-models-total-cost.png)


So how does a model that's cheaper per token end up more expensive per task? **Token volume and cache reads decide the bill.**


The first is volume. Kimi processed a third more tokens than Sol, and GLM twice as many. Both wrote about twice as much output, and GLM spent three and a half times as much on reasoning. They also took a lot longer. At the median, Kimi and GLM needed about three and a half times as long as either OpenAI model to finish an implementation. And not because they took more steps. Kimi took fewer steps than Sol, and GLM only about a third more. Each step just took two to four times as long. Time isn't on the vendor's bill, but it is on yours. That's three and a half times as long waiting for every change, and for every round you send it back for.

![](proprietary-vs-openweight-models-median-duration.png)


The second is less obvious, and it's the one I didn't see coming. Coding agents send the whole conversation back with every turn, so almost everything they send has been sent before. Between ninety-five and ninety-nine percent of every model's input tokens were cache reads, which are billed at a fraction of the input price. In this run of Sol's, it's ninety-seven percent. So the price on the vendor's page that matters isn't the input price. It's the cache-read price. Moonshot charges twice what Sol does for it, and Z.ai more than two and a half times.

![](proprietary-vs-openweight-models-cache-reads.png)


Put volume and cache together, and you get what each million input tokens actually cost. Compared to Sol, GLM paid about one and a half times as much, Kimi about 1.7 times, and Astra seven times. Astra lists at five times Sol for input and output, but ten times for cache reads, and that's where almost every token went. **Sol was cheaper per token than both open-weight models.** The list prices didn't say that. The traces did.

![](proprietary-vs-openweight-models-effective-rate.png)


If you want to measure this yourself, count tokens by type, uncached input, cache writes, cache reads and output, and multiply each by the vendor's price for that type. A single blended price per token hides exactly the difference that decided this comparison. That's what I did with every run's traces in Dash0.

And keep the scale in mind. Even the biggest difference per issue was about an hour of an engineer's time, and most were a fraction of that. Whether the work gets approved matters more than whether one model cost three times as much as another, and on that, the gap is wider than on cost.


And the bet we started with is off. GLM was the cheapest on paper, but per task, Sol was the cheapest of the four, and by a wide margin.

## Open-Weight Models Pros and Cons


Let's put it all together, from the open-weight side.


Starting with the downsides. They were **not cheaper per task**. Against OpenAI's mid tier, which lists at the same price or more, both cost twice as much or more, because they used more tokens and pay more for cache reads.

They're **much slower**. About three and a half times longer than either OpenAI model on the median implementation, and on two issues GLM needed about three times as long as both of them.

And their code was **less often ready to merge**. The approver signed off on Kimi twice and GLM never, against three times each for the OpenAI models. The judges agreed, ranking both open-weight models below both OpenAI models.


Now the upsides. Their changes **passed CI on the first try** more often, seven out of eight each, against five for Astra and four for Sol. When they said "done", CI more often agreed.

GLM was the only model that **respected the existing architecture**. Those are the decisions that are hardest to review and most expensive to get wrong.

And they're much **cheaper than the top tier**. Against Astra, both open-weight models cost between a third and less than half as much, and they passed CI on the first try more often. But that's the only price comparison they win, and Astra still did better with the approver and the judges. With a mid tier like Sol on the table, this one doesn't buy you much.

## Should You Use Open-Weight Models for Coding?


Back to what I expected going in: open-weight models almost as good as proprietary ones, and cheaper. Against OpenAI's top tier, the cheaper part held, and the almost-as-good part held on CI but not with the approver or the judges. Against OpenAI's mid tier, neither part held. Sol was cheaper, faster, and got approved more often. **A proprietary mid tier is what broke my expectation.** And it isn't even the cheap end. OpenAI and Anthropic both sell tiers below it, down to a twentieth of Sol's price, and I didn't test those. If one of them is good enough for your work, the open-weight models lose on price by even more. If it isn't, Sol was the cheapest model here that did the work well.

![](proprietary-vs-openweight-models-board.png)


So when does an open-weight model make sense for coding? Not to save money through someone's API, at least not with these models and these vendors. The obvious next thought is to host them yourself. I went through that in [Why Self-Hosting AI Models Is a Bad Idea](https://youtu.be/pWtDTkfNaUU), and the short version is that it pays off only when the hardware stays busy, which for models this size means many people using it all the time. And even then, self-hosting changes the price per token, not how many tokens a model needs, or how often its pull requests get approved. It closes the price gap, not the quality gap.


**The case for open-weight models is control, not cost.** Code that must not leave your network. Not depending on one vendor's prices, rate limits, and model retirements. Fine-tuning on your own code. A model version that never changes underneath you. All of that holds no matter what the tokens cost. Cost joins that list only for big organizations. With a hundred or more developers, GPUs you can actually get, and people who know how to run them, self-hosting can win on cost too, over years, not months, and only if the models and the prices hold still that long. Cheaper tokens still don't buy you better work, though. If none of it matters to you, a proprietary model's mid tier is likely the better deal today.

There are limits to all this. Six issues, one run per model per issue except one, one large and strict repository, one proprietary vendor and two of its tiers, one coding agent, one reasoning setting, and each model paid for through its own vendor's API at list price. Those last two matter the most. The cheapest host on OpenRouter sells the same GLM weights for a twentieth of Z.ai's input price, but only about a quarter of its cache-read price, and cache reads are what decide the bill here. It also serves them at lower precision, and I didn't test any of those hosts. And I didn't test subscriptions. They don't charge per token, so the cache-read effect disappears, and a model that burns twice the tokens just hits the plan's limit sooner. Coding plans for open-weight models have been priced aggressively, so a subscription could shrink the gap, or even flip it. So "not cheaper through the API" is supported. "Never cheaper" is not.


Which is why the numbers that should decide this for you are your own. Run your agents on your own work, trace every session, and compare what each finished task cost, not what each token costs. That's what Dash0 did for this experiment, and it's the part of it you can copy.

