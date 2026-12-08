---
title:  "Implications for Agile in the World of AI"
description:  "An engineering leader's view of how Agile is impacted by AI"
image: /images/stephen-bobick.jpg
---
## Implications for Agile in the World of AI

## Context

LLMs are changing how software teams work, so it's worth re-examining established agile methods in that light.
As an agile practitioner for over fifteen years, I've seen what works and where the challenges lie.  AI offers promise
to smooth out wrinkles and make agile development practices even more effective.  It also raises the question of 
whether a more drastic change is the better route - instead of adapting agile practices to AI, should they be replaced
with a fundamentally different methodology?

My view for now: AI should take over agile's bookkeeping, while we protect the conversations that build shared 
understanding. Whether the ceremonies themselves survive is a more open question, and I'll come back to it.

## Scrum in Brief

Scrum organizes work into short sprints, now typically one to two weeks, built around four lightweight rituals: 
sprint planning, a daily standup, a sprint review where new functionality is demoed, and a retrospective. Many teams 
trim even this, shortening planning, skipping estimation, or running Kanban-style with standups as the daily chance 
to reprioritize. Across my years as an engineer and a manager, I've rarely seen a team run it by the book.

## Agile Pain Points

### Work Definition and Breakdown

It is not uncommon for a team to start from a product specification with a lot of ambiguity and map that
to a set of one or more epics/features.  Teams take the top-level epic/feature as input and derive work items.
Often teams do this "just in time" as work progresses.  This can lead to challenges:

* Risks and ambiguities can be discovered late.  
* Work breakdown evolves dynamically and organically from sprint to sprint.
* The burndown for feature work is incomplete, and it is hard to report status or target a completion date
* Teams do not keep up with bookkeeping for the work in Jira or a similar system.

AI can be used to address these challenges.  Some ideas:

* An author of a product specification or design document can leverage AI to get to a "just right" level of 
specification
* The team can leverage AI to break down stories into tasks
* AI can do the bookkeeping in Jira (or other tool)

### Estimation

Estimation of work effort has been the bane of teams for decades.  Agile methodologies introduced techniques
to help, including:

* t-shirt sizing and Fibonacci numbers as proxies for time-based estimates in days or weeks
* establishing predictability over accuracy
* breaking down items that exceed a size threshold 
* estimation by the team and people actually doing the work, often by consensus (voting, expressing confidence 
in an estimate).

Though these techniques have proven useful, they can be challenging to implement:

* Estimates between teams are not comparable
* Individual contributors often dislike the estimation meeting, at best thinking of it as a necessary evil
* Estimates are purely subjective
* Sometimes teams forget to apply vacation or holidays in estimates

AI can help out with estimation by:

* Driving the estimation meeting for consistency and completeness
* Looking at past estimates of tasks as a basis for assigning a new estimate
* Analyzing each work item, and asking questions to get to an estimate
* Breaking down larger work items into smaller ones that are easier to estimate, and identifying where the risk lies (a
subtask with open questions)

### Tool-wrangling

The [Agile Manifesto](https://agilemanifesto.org/) states that individuals and interactions are valued over processes
and tools.  I've heard purists argue that portable white boards with sticky notes are all that should be needed,
but in reality every team I have worked with has used software to track work items at different granularities.  A common
hierarchy is epics, stories, and tasks.  Often bugs/defects are represented as well, but separately.  And tech debt 
items often exist as epic-less stories or tasks.  Sprint planning, backlog grooming, and daily standup all involve
looking at sprint boards and updating these work items.  Roll-up meetings across teams often involve reports
of status for the coarser items (e.g. features delivered quarterly represented in projects as epics).  And engineers are
expected to update stories and tasks as they work on them.  Some teams require work items to be referenced by
ID in code reviews.  There can be other bookkeeping requirements practiced by a team.

All this bookkeeping is tedious, and being perfectly consistent, up-to-date, and compliant with practices is 
nearly impossible, and a never-ending struggle.  AI can take over much of this bookkeeping.  For example, imagine a set of reusable agent instructions that pushes a PR, ensures it is
linked to a Jira ticket, and that the PR is filled out completely according to a team standard.  Imagine integrating 
development workflows to make updates to a task or story as the work progresses.   

### Backlog grooming

Though this could fall under tool-wrangling, I felt it worthy of calling out separately. Agile teams often struggle 
to keep backlogs groomed. Scrum's original idea was a single, totally ordered list in which detail increases toward 
the top: items near the top are ready for sprint planning, while those near the bottom are vague and may never be 
worked on.

Most teams I've worked with have had to manage backlogs with different granularities and purpose.  There may
be a tech debt backlog, an emerging issues backlog, and a backlog with leftover items from sprint work that
were skipped to deliver a beta, private preview, MVP, or version one of a feature.  These backlogs grow over time
and become unwieldy if not groomed regularly, and teams often are reluctant to delete items thinking they
eventually want to get to certain items, will need to, or just don't want to lose track in case they come up
again - for example a one-off bug causing a system to go down that hasn't recurred yet, but might.

Grooming meetings can take a full hour every week or two for a team.  Nobody likes to sit through these meetings. 
They are generally boring and detract from other work, but are still needed.

AI looks like a strong fit here.  Guided by a set of instructions, an AI agent could automatically make some grooming decisions, 
and interactively work with a team on the remaining ones.  The AI agent could drive the 
meeting, shortening it with automation, prompting about taking actions, then do the bookkeeping.  Imagine, for example, AI
automatically closing issues that have been open for a threshold (6 months), proposing actions for others, getting
information from the team before taking final action, and so on.

## Replacing Ceremonies?

So far I've argued for keeping the framework and automating around it. But that may be too conservative. Perhaps 
everything is up for grabs, and keeping the core Scrum/Kanban/Agile framework is the wrong approach. Teams should 
watch for ceremonies or practices that no longer make sense at all and can be replaced with AI-assisted alternatives. 
It will be interesting to see whether a named new standard emerges and is adopted by the wider software development 
community.

## Where This Can Go Wrong

Automation has costs. An agent that closes stale backlog items may close one that mattered. Estimates based on past 
data inherit that data's biases. And if an agent updates Jira incorrectly, someone still has to be accountable for it.
I'd keep a human review step on anything that changes the team's source of truth.

## What I'd Do About It

Execution challenges remain, and AI agents offer a real chance to take on much of that burden.
As a leader, I'd encourage teams to start small and let their own pain points guide them:

* **Use retrospectives to find candidates.** Ask which recurring chores an AI agent could take over, and make the 
best ideas action items.
* **Run a one-sprint experiment.** For example, have an agent pre-sort stale backlog items before grooming, or draft
 task breakdowns before planning, then compare the time spent and the quality of the results.
* **Think lean.** If a practice no longer has value, consider dropping it instead of automating it.

Whatever a team tries, I'd keep the humans in the conversations that build shared understanding, and let AI handle the administrative work around them.

---
*Stephen Bobick is an engineering leader in Bellevue, WA, with over 15 years of management experience and over 15 years of hands-on software development. Connect with him on [LinkedIn](https://www.linkedin.com/in/stephen-bobick) | [More writing](https://stephenbobick.com/blog)*
