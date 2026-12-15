
+++
title = "Agentic AI for DevOps, SRE, and Platform Engineers Explained"
date = 2026-12-21T15:00:00+00:00
draft = false
+++

Within a few years, most of the work done in front of a screen, in any industry, will be done by agents. Not one agent. Hundreds of them, maybe thousands, running around the clock. Some of us already work that way. Most of us will. In this post, I'm going to focus on DevOps engineers, SREs, and platform engineers, since that's my world, and probably yours.


I'm not going to spend this post arguing whether that will happen. I think it's close to inevitable. Where you are right now matters only because it decides the path you'll take to get there. What I want to talk about is the question that follows. If agents do most of the work, **what's your job?**


It doesn't matter whether you're still a student or you've been doing this for twenty years. The questions are the same. What should I know? What experience should I have? What should I do? The answers are a bit different depending on where you're coming from, but not as different as you might think. Both the newcomers and the veterans are in trouble. They're just coming at it from opposite directions.

We'll start with how the job worked until now, then look at what changes when agents become the interface to everything, and when they start watching production on their own. After that, we'll get to what that means for you.

<!--more-->

{{< youtube AP3ZJ1B8Bnk >}}


## DevOps and Platform Engineering Before AI


Let's quickly go through how we got here.


There was a time when developers wrote code and threw it over the wall to operations. Ops ran it, without knowing much about it, and developers didn't care much about how it ran. When something broke, each side blamed the other. DevOps was supposed to fix that by removing the wall. **You build it, you run it.**

The problem was that running things is hard, and not every team can be an expert in Kubernetes, networking, databases, security, observability, and whatever else production needs. That's where platform engineering came in. A platform team builds services that other teams consume on their own, without opening tickets and waiting. In a way, platform engineering is what made DevOps work at scale. They're two sides of the same idea, and, for the rest of this post, I'll treat them as one.


So, the job, whatever we called it, looked roughly like this. We wrote infrastructure as code, pipelines, and manifests. We built platforms that others consumed through a CLI, an API, or a portal with a bunch of forms. When an alert fired at three in the morning, we glanced at dashboards someone designed months earlier, and then dug through metrics, logs, and traces, trying to figure out what was going on. Changes went through reviews and approvals. When something broke, we wrote a postmortem with action items for people.

Every single part of that is changing.


## AI Agents Are the New Interface



Think about how you interact with systems today. If you're already using agents like [Claude Code](https://claude.com/product/claude-code), [Codex](https://openai.com/codex), or [OpenCode](https://opencode.ai), you probably noticed that you open web UIs and type commands less and less. You tell an agent what you want. The agent figures out which commands to run, which APIs to call, which files to change. It does the work and reports back.


That makes the agent the interface. Not the web UI. Not the CLI. Not the portal we spent months building. People tell agents what they want, agents talk to platforms, and then they report back what happened.

If that's true, and I believe it is, platform engineering changes. We're building platforms for agents, not for people. The platform's primary user is now a process that reads schemas, calls APIs, and doesn't care how pretty the forms are. And we can't simply hope that process will behave, so the rules have to be enforced by the platform itself. And the agent doesn't talk to AWS, Azure, Google Cloud, or your own datacenter directly. The platform does. The agent never gets cloud credentials, so it can't go around the rules, even if it wanted to.


So, what does a platform built for agents need? It needs to tell agents what's possible, so that they discover what they can do instead of guessing. It needs to accept intent, what we want, rather than a sequence of steps describing how to get there. It needs to show what would happen before anything happens. It needs to refuse what shouldn't be done, no matter who's asking or how nicely. And it needs to keep making reality match that intent, long after the agent moved on to something else.


Now, let's give each of those needs its technical name. Discoverable APIs. Declarative desired state. Dry runs. Admission policies. Controllers that never stop reconciling. That's Kubernetes. We built all of that for people and for automation, long before agents showed up, and it turns out to be exactly what agents need. Whether an agent reaches the platform through MCP, a CLI, or raw API calls matters much less than whether the platform has those properties.

The same goes for everything else, not only for creating resources. Upgrades, migrations, scaling, dealing with issues. A person asks an agent, the agent talks to the platform, the work gets done, and the agent reports back. That person is no longer an operator. That person is a manager, and agents are the developers and the operators.

## Temporary UIs Replace Dashboards and Portals


What about UIs? There are two kinds in our world. The first kind is for doing things. Fill in a few fields, press a button, and a database gets created, an application gets deployed, a cluster gets upgraded. Those are on their way out. Why would I fill in a form when I can tell an agent what I want, and it calls the same API that form was calling? The forms in the portal we spent months building become something nobody opens.

The second kind is for seeing what's going on, and those don't disappear. They change, and I think this is one of the more interesting changes. If we're doing things right, we're not staring at dashboards all day. We get an alert when something's wrong. We might glance at a dashboard or two, but finding the cause usually means digging through metrics, traces, and logs with ad-hoc queries. Each query gives us a piece of the picture, scattered across different tools, and we put the whole picture together in our heads. Nobody builds a new view for every investigation. It would take longer than the investigation itself.


Agents dig the same way. They run ad-hoc queries too, only faster and more of them. What changes is what happens with the results. When the information an agent gathered becomes hard to digest as text, it can generate a UI designed specifically for that investigation. Not a generic dashboard. A page that puts together exactly what we found, in the context we built together. I go there, see what I need to see, maybe make a decision, and then go back to the agent to continue. **UIs become temporary.** They live as long as the problem they were made for, and they're thrown away once it's solved.

A few things make those temporary UIs useful rather than just pretty. Every panel should show the query behind it, so that I can take it and keep digging on my own. The most useful ones are not views but places where I act. Here are three possible fixes with their diffs. Pick one, or reject all of them. And temporary should not mean private. I don't think we'll have five people working on the same incident. One person with as many agents as needed is enough. But that person hands the incident over at the end of a shift, or brings in someone who has to decide whether to tell customers. They need to see the same picture, not a new one generated from scratch.

## AI SRE Agents in Production


Everything I described so far is about agents doing what we ask them to do. That's one side of the story. The other side is agents that nobody asked. They watch what's going on in production, notice that something is wrong, figure out why, and either propose a fix or apply it without waiting for anyone.

That's already happening, and the results are mixed. Agents are getting good at the investigation part: correlating signals, digging through logs, narrowing down where the problem might be. Fixing is a different story. Diagnosis is reading. Remediation is changing production, and the cost of being confidently wrong is very different.


So, how much should a watcher agent be allowed to do on its own? We already have a mechanism for questions like that, and it comes from SRE. Error budgets. If a service is within its error budget, the team can release faster and take more risk. If it's burning through it, releases freeze until reliability is back. In a way, **error budgets were always autonomy budgets.** They decided how much freedom a team had. With agents, the same idea gets finer and faster. While a service is healthy, watcher agents act on their own within their mandate. As the budget burns, they're reduced to proposing fixes, and, eventually, to only observing. No meeting to declare a freeze. The moment the burn rate changes, so does what agents are allowed to do.

## Managing Hundreds of AI Agents


Whether you run one agent or hundreds matters a lot, because it changes what you do.


With one agent, I'm sitting in front of it. I'm watching what it does, I'm correcting it, I'm making sure only things that should happen do happen. I'm micromanaging. In that mode, I'm a developer or an operator with power tools. Really good power tools, but I'm still the one holding them.


With hundreds of agents, that's no longer possible. I can't sit in front of all of them. My focus moves from supervising agents to making sure the system works. **I'm no longer an operator. I'm a tech lead, or a CTO.**


That does not mean I stop watching. What I watch changes. It's similar to moving from a monolith to microservices, or from a homelab server to thousands of servers in production. I can't observe thousands of servers the same way I observe one. I need to go to a higher level first. With agents, that means outcomes, SLOs, costs, how often agents escalate, how often their proposals get rejected, and what changed after I changed their instructions. I go down to a single agent and what it did only when something at the higher level tells me that something is off.


Once you're in that position, approvals become a problem. The obvious answer to "agents might do something bad" is "make them ask for approval". That does not work, and it never worked with people either. Imagine one person approving every operation done by a hundred people. That person would be overwhelmed in a day. Agents are faster than people, so that happens even sooner. When there are more approvals than anyone can really evaluate, people start approving mechanically, just to keep up. And then the approvals that truly matter get rubber-stamped along with everything else.

What both people and agents need is a mandate. A clear definition of what they can do on their own and what needs approval. That definition should come from risk. How easy is it to undo? How much can it break? And it should widen over time based on track record, the same way people earn more autonomy as they prove themselves.


Approvals are a scarce resource, and they should be treated like one. Here's a simple test. **If a gate approves everything, it's not a gate.** If nearly everything that goes through some approval gets approved, that gate is doing nothing except burying the decisions that matter. Either turn the rule into a policy the platform enforces automatically, or narrow it down to what really needs a person.

So, who's accountable when an agent screws up? The same people who were always accountable. Managers are supposed to be accountable for what their teams do. In theory, at least. In practice, often not. With agents, it's even clearer, and it depends on who started the work.


When a person gave an agent an intent, that person is accountable for the outcome first. They asked for it, and they accepted the result. But an agent can also do things nobody asked for. Ask it to clean up a test environment, and if it deletes production instead, that was not your intent. That's the harness: the instructions, the context, the tools, the permissions, the policies that let it happen. And when agents act on their own, with nobody giving them an intent, the harness and the mandate are all there is. Either the harness allowed it or the mandate was wrong. **Accountability belongs to whoever owns the harness.** Often, that's the same person who gives the intents. And, unlike with people, fixing the harness fixes the behavior. Every time.

That's where our jobs are going. We're becoming managers, and the work we do as managers is mostly about harnesses. Making agents better at their jobs, more aligned with how our organization works, more secure, and cheaper to run. When something goes wrong, the postmortem still matters, maybe more than ever. Except that its action items are no longer "Joe should be more careful". They're changes to the harness, so that no agent makes the same mistake again.

## AI Agents vs Human Teams


If you look at everything I said so far, you might notice something. Mandates, delegation, accountability, approvals that don't scale. None of that is new. **Running agents at scale is organization design.** And that's bad news for most of us. Software engineers rarely design organizations. We're on the receiving end of them. The CEO tells the CTO, the CTO tells the managers, the managers tell the leads, and, eventually, someone tells us what to do. Now we're the ones who have to decide who does what, what each of them is allowed to do on its own, how work and context get handed from one to another, when and to whom problems get escalated, how much each of them can spend, and when one should be replaced with another. The only consolation is that we've all been on the receiving end long enough to know what it feels like when it's done badly. Vague instructions, approvals that take forever, someone looking over our shoulder all the time. That's not a design skill, but it's a place to start.


To make it harder, not everything about organizations made of people applies to organizations made of agents. There are a few things that make agents different.

The first difference is that **agents are faster**. Much faster than people. Any process that depends on a person keeping up breaks sooner. We already talked about approvals, and the same goes for reviews. Agents produce more code and more changes than anyone can read, line by line. Review is moving away from reading everything, but not to reading nothing. We review the harness. We read the pull requests that touch something critical, carefully. And we don't have to find those ourselves. With the right harness, agents tell us which ones need a person, the same way risk decides what needs approval. For everything else, we demand evidence like tests, dry runs, and the effect on SLOs, and maybe sample some of it now and then.

Speed is also what most of the research on AI in software delivery ends up measuring. I won't walk you through it, since it's outdated by the time it's published. But the pattern has held for years, across very different tools. Teams ship more, and checking all that output becomes the bottleneck. You'll see headlines saying that AI causes more incidents. It does, but it also produces much more change, and more incidents from much more change can still be an improvement. What matters is how much each change hurts.

The second difference is that **agents amplify** whatever you already have. People push back on bad processes. They complain, they find workarounds, they escalate, and, eventually, some of them quit. Agents don't. They follow a bad process just as diligently as a good one, only much faster. That's why organizations with bad processes and practices get worse when they adopt agents, and those with good ones get better, especially those that keep adapting how they work.


The third difference is that **agents fail together**. Different agents get different instructions, so they don't do the same things. But they don't fail differently just because they do different things. Most of them run on the same few models, with the same blind spots, misreading the same ambiguous signal in the same way. They share skills, tools, and policies, and a bug in one of those reaches every agent that uses it, at the same time. And then there are model upgrades. Change one model version, and a thousand of your "employees" behave differently the next morning. There's no human equivalent. You can't swap everyone's brain on a Tuesday. A model upgrade is a fleet-wide deployment. Treat it like one, with canaries and a way back.

The fourth difference is that **agents trust what they read**. People get phished too, so the category is not new. The scale is. An agent that watches production reads logs, alerts, and tickets, and then acts. All of those are inputs someone outside might control. A carefully crafted log line is a prompt injection with production credentials behind it. And when a payload works on a model, it works on every agent running that model, not only on the one unlucky person who clicked a link. Identity, least privilege, and treating everything agents read as untrusted input are not side topics. They're a core part of the job.

The last difference is a good one: **agents are easy to correct**. When a person makes a mistake, you give feedback and hope it sticks. When an agent makes a mistake, you change the harness, and the behavior changes. That's the reason the harness is where our effort should go.

## Junior vs Senior Engineers with AI


Now, let's get back to people, since this is a post about our jobs, not about agents.

At the start, I said that newcomers and veterans are both in trouble, coming at it from opposite directions. Here's what I meant.


People without much experience don't know how to tame agents. They don't know what to ask, what to tell them, or how to notice when an agent is confidently wrong. And agents are always confident. So, they tend to accept whatever an agent produces. **Inexperienced people rubber-stamp.** We talked about rubber-stamping earlier, when approvals pile up faster than anyone can check them. This is different. Nobody is overwhelmed. They simply don't know what to look for.


Experienced engineers have the opposite problem. They know what to ask and they can smell when something is off. But they have trouble letting go. Of how they're used to working. Of the skills they spent years building. Of their pride. Of an identity built around being the person who knows Terraform, or Kubernetes, or the network, better than anyone else on the team. So they stay in front of a single agent, watching every move, doing the operator job with better tools. **Experienced people micromanage.**


The new job needs both: the judgment experienced people have, and the willingness to let go. **The ideal is an experienced person who's eager to adapt.** That was always true. Every shift, from physical servers to the cloud, from scripts to Kubernetes, rewarded the people who had the experience and didn't cling to how things used to be done. It's even truer now, since this shift is bigger and faster than any before it. So, if you're experienced, your job is to let go. If you're new, your job is to build judgment, fast. And each group has exactly what the other lacks, so you can learn a lot from each other.

## DevOps Skills for the AI Era


At the start, I said that, wherever you're coming from, it boils down to three questions. What should I know? What experience should I have? What should I do? Let's go through them, one by one.

What should you know? I think the big picture matters more now than ever. Agents can teach you almost anything, fast. They can explain any concept, any tool, any piece of code. But, for that to work, you need to know what to ask, and you can't ask about things you don't know exist. That means understanding the whole lifecycle at a high level: how code is written and why, version control, CI, delivery, infrastructure, networking, observability, security. Knowing something in depth is a bonus, but it matters less than it used to. Take languages. I don't know Rust, yet I had no problem instructing agents to write Rust in one of my projects. Coding is universal. The logic behind it is what matters, not the syntax of a specific language. **Go wide. Depth is a bonus.**

What experience should you have? That's where the big picture is not enough. Breadth tells you what to ask. Experience tells you when the answer is wrong. And experience is not the same as depth. You don't need to know one technology inside out. You need to have seen enough things break to smell when something is off. Agents give you depth almost for free, whenever you need it. Breadth and experience are on you, and experience you have to earn, and you earn it the same way we always did. Running real systems, watching them break, and fixing them. Except that now you do it with agents. **Build something real**, even if it's a homelab. Give agents real work and let them make mistakes where it's safe. Every time an agent is wrong and you catch it, you learn something no explanation would teach you. If you're experienced, your homework is the opposite. Start delegating more than feels comfortable, and watch what happens.

What should you do? **Work on the harness.** Define the instructions, the context, the policies, and the tests that make agents do the right thing without you watching. Giving clear instructions is becoming an ops skill, since a mandate is nothing more than a set of instructions. Define what agents may and may not do on their own, based on risk, and widen it as they prove themselves. Watch the system, not individual agents. Treat model upgrades like deployments and everything agents read as untrusted. And own the outcome, since that part is not going anywhere.


**You're not the operator anymore.** You're the one who designs the system that operates. It doesn't matter whether you're starting out or you've been doing this for decades. That's the job now, or it will be soon.

