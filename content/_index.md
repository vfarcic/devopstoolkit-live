+++
archetype = "home"
title = ""
+++

# Latest Posts

<a href="/security/one-commit-made-claude-code-leak-my-secrets-openappa-blocked-it"><img src="/security/one-commit-made-claude-code-leak-my-secrets-openappa-blocked-it/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [One Commit Made Claude Code Leak My Secrets. OpenAPPA Blocked It.](/security/one-commit-made-claude-code-leak-my-secrets-openappa-blocked-it)

One sentence in a Git commit message was enough to make Claude Code leak secrets: its auto mode pasted a file of credentials into a public GitHub issue, after blocking the same request a minute earlier. This post puts the two ways of keeping AI agents in check side by side: a model judging every action, with Claude Code's auto mode, and rules decided in advance, with OpenAPPA, an open-source policy engine for agents, running inside Archestra.

**[Full article >>](/security/one-commit-made-claude-code-leak-my-secrets-openappa-blocked-it)**

---


<a href="/ai/i-expected-open-weight-coding-models-to-be-cheaper-they-cost-2x-more"><img src="/ai/i-expected-open-weight-coding-models-to-be-cheaper-they-cost-2x-more/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [I Expected Open-Weight Coding Models to Be Cheaper. They Cost 2x More](/ai/i-expected-open-weight-coding-models-to-be-cheaper-they-cost-2x-more)

Open-weight models have a reputation for being cheaper alternatives to proprietary AI, but are they actually? This post puts four models head-to-head on real, unsolved issues in a real Rust codebase: GPT-6 Astra and GPT-6.1 Sol from OpenAI, against Kimi K3.1 Pro and GLM-5.3 from the open-weight side. The results challenge almost every assumption going in. Both open-weight models cost more than twice as much per task as Sol, despite listing at the same price or less per token. The reason: they burn far more tokens, take three to four times longer per step, and pay significantly more for cache reads, which is where nearly all coding agent tokens actually land.

**[Full article >>](/ai/i-expected-open-weight-coding-models-to-be-cheaper-they-cost-2x-more)**

---



<a href="/ci-cd/i-moved-my-ai-agents-ci-from-github-actions-to-rwx-nearly-3x-faster"><img src="/ci-cd/i-moved-my-ai-agents-ci-from-github-actions-to-rwx-nearly-3x-faster/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [I Moved My AI Agents' CI From GitHub Actions to RWX. Nearly 3x Faster](/ci-cd/i-moved-my-ai-agents-ci-from-github-actions-to-rwx-nearly-3x-faster)

After AI agents pushed a development server to load averages of 60–80 on 16 cores and left pull requests waiting over 20 minutes for CI, the search was on for a better setup. This post puts RWX — a platform for faster CI and remote agent sandboxes — through a real two-week test on a Rust project with over 8,000 tests and hundreds of CI runs, measuring it against GitHub Actions and local execution with hard numbers from OpenTelemetry traces.

**[Full article >>](/ci-cd/i-moved-my-ai-agents-ci-from-github-actions-to-rwx-nearly-3x-faster)**

---




<a href="/observability/agent-observability-41-problems-my-ai-agents-never-told-me-about"><img src="/observability/agent-observability-41-problems-my-ai-agents-never-told-me-about/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [Agent Observability: 41 Problems My AI Agents Never Told Me About](/observability/agent-observability-41-problems-my-ai-agents-never-told-me-about)

Running a single AI agent is easy to supervise — you're right there, watching every step. But what happens when you're running dozens of agents around the clock, mostly unsupervised? This post tackles the observability challenges that emerge when you scale from one agent to a fleet, using real data from a production project built entirely by AI agents.

**[Full article >>](/observability/agent-observability-41-problems-my-ai-agents-never-told-me-about)**

---





<a href="/devops/ai-agents-in-kubernetes-without-laptop-credentials-feat-kaop"><img src="/devops/ai-agents-in-kubernetes-without-laptop-credentials-feat-kaop/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [AI Agents in Kubernetes Without Laptop Credentials (feat. KAOP)](/devops/ai-agents-in-kubernetes-without-laptop-credentials-feat-kaop)

Running AI agents on your laptop works fine for one person — but what happens when you need proper access controls, approval workflows, and audit trails across a whole team? This post puts Komodor's Agentic Operations Platform (KAOP) to the test by fixing the same Kubernetes incident four different ways: with Claude Code alone, with Claude Code routing through KAOP, via a scheduled agent with no one at a keyboard, and through a Slack mention. Each approach reveals something new about what changes — and what doesn't — when you put a platform between your agents and your clusters.

**[Full article >>](/devops/ai-agents-in-kubernetes-without-laptop-credentials-feat-kaop)**

---






<a href="/development/how-i-manage-ai-agents-at-scale-prompting-is-no-longer-the-problem"><img src="/development/how-i-manage-ai-agents-at-scale-prompting-is-no-longer-the-problem/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [How I Manage AI Agents at Scale (Prompting Is No Longer the Problem)](/development/how-i-manage-ai-agents-at-scale-prompting-is-no-longer-the-problem)

As AI agents take on more work and autonomy, the challenge shifts away from writing better prompts and toward something far more familiar: management. This post explores how the principles behind human organizational structure — who knows what, who decides what, and who keeps the plan — apply directly to teams of AI agents. From a single agent that needed approval at every step to a multi-layered system of dispatchers, orchestrators, and specialized workers, the key insight is that context boundaries matter more than job titles. Keeping each agent's context focused, using fresh perspectives for code review, and recording decisions as durable artifacts rather than conversation history are what make large agent teams actually reliable.

**[Full article >>](/development/how-i-manage-ai-agents-at-scale-prompting-is-no-longer-the-problem)**

---







<a href="/bedtime/the-true-origin-of-kubernetes-and-why-google-gave-it-away"><img src="/bedtime/the-true-origin-of-kubernetes-and-why-google-gave-it-away/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [The True Origin of Kubernetes (And Why Google Gave It Away)](/bedtime/the-true-origin-of-kubernetes-and-why-google-gave-it-away)

Before Kubernetes, servers had names, engineers had nightmares, and Google had a secret. This is the story of how a scheduling system nobody outside Google had ever seen became the infrastructure standard the entire industry runs on — and why Google handed it away for free.

**[Full article >>](/bedtime/the-true-origin-of-kubernetes-and-why-google-gave-it-away)**

---







<a href="/development/how-i-manage-45-ai-agents-across-3-machines"><img src="/development/how-i-manage-45-ai-agents-across-3-machines/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [How I Manage 45 AI Agents Across 3 Machines](/development/how-i-manage-45-ai-agents-across-3-machines)

Managing a fleet of 45 AI coding agents across three machines sounds overwhelming — but the real challenge isn't getting agents to do the work; it's being able to see what they're doing. This post traces the full journey from babysitting a single agent in manual mode to running parallel teams across a laptop, a mini PC, and a cloud server, producing in hours what would otherwise take a week or two.

**[Full article >>](/development/how-i-manage-45-ai-agents-across-3-machines)**

---








<a href="/ai/how-i-run-ai-agents-in-the-cloud-without-leaving-claude-code-with-aether"><img src="/ai/how-i-run-ai-agents-in-the-cloud-without-leaving-claude-code-with-aether/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [How I Run AI Agents in the Cloud Without Leaving Claude Code (with Aether)](/ai/how-i-run-ai-agents-in-the-cloud-without-leaving-claude-code-with-aether)

Running AI agents at scale doesn't require buying bigger hardware — it requires smarter resource allocation. In this post, the focus is on a hybrid approach: keeping a dedicated local machine for steady-state agent work, then renting cloud machines (via Aether) to handle the overflow. Using Agent Deck to manage a fleet of agents locally, the demo shows how a single prompt can spin up nine agents across a PRD and multiple issues, and how another prompt can dispatch ten more tasks to remote microVMs — all from the same client agent, without ever touching a web dashboard.

**[Full article >>](/ai/how-i-run-ai-agents-in-the-cloud-without-leaving-claude-code-with-aether)**

---








<a href="/ai/ai-pentesting-found-real-kubernetes-exploits-in-3-hours"><img src="/ai/ai-pentesting-found-real-kubernetes-exploits-in-3-hours/thumbnail.jpg" style="width:50%; float:right; padding: 10px"></a>

## [AI Pentesting Found Real Kubernetes Exploits in 3 Hours for $2](/ai/ai-pentesting-found-real-kubernetes-exploits-in-3-hours)

Security testing that once took weeks and thousands of dollars now takes a few hours and costs under two dollars — and in this post, you'll see exactly how. Using an open-source AI penetration testing tool called Shannon, a real Kubernetes-hosted application gets attacked, exploited, and fully reported on while the developer barely lifts a finger. The tool reads source code and attacks the live app simultaneously, and critically, it only reports what it could actually exploit — no noise, no false positives to chase down.

**[Full article >>](/ai/ai-pentesting-found-real-kubernetes-exploits-in-3-hours)**

---
