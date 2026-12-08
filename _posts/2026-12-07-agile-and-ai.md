---
title:  "Implications for Scrum in the World of AI"
published: false
description:  "An engineering leader's view of how Scrum is impacted by AI"
tags: ai, scrum, agile, softwareengineering, management, programming
canonical_url: https://stephenbobick.com/blog/scrum-and-ai/
---
*[Originally published at stephenbobick.com](https://stephenbobick.com/blog/scrum-and-ai/)*

## Context
With the ever increasing use of LLMs, and how they impact software development team practices, it is worth
evaluating established agile methods in this environment.  As a practioner of agile practices for
over twenty years, I've seen what works and where the challenges lie.  AI offers promise to smooth out wrinkles
and make agile development practices even more effective.  It also raises the question of whether a more drastic change is
the better route - instead of adapting agile practices to AI, should they replaced with a fundamentally different
methodology?

## Summary of Scrum and Related Agile Processes

Scrum in its original formulation came with a minimum set of lightweight rituals focused around sprints:

* A sprint planning meeting at the start of each sprint (originally split in two parts, lasting half a day)
* A sprint review meeting at the end of each sprint, where new functionality is demo'd to stakeholders
* A sprint retrospective meeting at the end of each sprint
* A daily standup

Some teams cut back on even this level of lightweight formality, for example planning meetings are typically done 
within an hour, not over multiple hours, and don't always include estimation, but more of a subjective team
feeling about overall scope.  Some teams have "no meeting days" and exclude a standup on that day or do it 
virtually.  Some teams actually implement a Kanban model using the basic meeting structure above with standups
offering a daily opportunity to reprioritize work.  Moreover XP practitioners have influenced sprint lengths, 
trimming them from 30 days to two weeks, and sometimes to one week.

## Agile Pain Points

### Work Definition and Breakdown

It is not uncommon for a team to start from a product specification with a lot of ambiguity and map that
to a set of one or more epics/features.  Teams take the top-level epic/feature as input and derive work items.
Often teams do this "just in time" as work progress.  This can lead to challenges:

* Risks and ambiguities can be discovered late.  
* Work breakdown evolves dynamically and organically from sprint to sprint.
* The burndown for feature work is incomplete, and it is hard to report status, and target a completion date
* Teams do not keep up with bookkeeping for the work in JIRA or a similar system.

AI can be used to address these challenges.  Some ideas:

* An author of a product specification or design document can leverage AI to get to a "just right" level of 
specification
* The team can leverage AI to break down stories into tasks
* AI can do the bookkeeping in JIRA (or other tool)

### Estimation

Estimation of work effort has been the bane of teams for decades.  Agile methodologies introduced techniques
to help, including:

* t-shirt sizing and fibonacci numbers as proxies for time-based estimates in days or weeks
* establishing predictability over accuracy
* breaking down items that exceed a size threshold 
* estimation by the team and people actually doing the work, often by consensus (voting, expressing confidence 
in an estimate).

Though these techniques have proven useful, they can be challenging to implement:

* estimates between teams are not comparable
* ICs often dislike the estimation meeting, at best thinking of it as a necessary evil
* Estimates are purely subjective
* sometimes teams forget to apply vacation or holidays in estimates

AI can help out with estimation by:

* Drive the estimation meeting for consistency and completeness
* Looking at past estimates of tasks as a basis for assigning a new estimate
* Analyze each work item, and ask questions to get to an estimate
* Break down larger work items into smaller ones that are easier to estimate, and identify where risk is (a
subtask with open questions or risk)

### Tool-wrangling

The [Agile Manifesto](https://agilemanifesto.org/) states that individuals and interactions are valued over processes
and tools.  I've heard purists argue that portable white boards with sticky notes are all that should be needed,
but in reality every team I have worked with has used software to track work times at different granularities.  A common
hierarchy is epics, stories, and tasks.  Often bugs/defects are represented as well, but separately.  And tech debt 
items often exist as epic-less stories or tasks.  Sprint planning, backlog grooming, and daily standup all involve
looking at sprint boards and updating these work items.  Roll up meetings across teams often involve reports
of status for the coarser items (e.g. features delivered quarterly represented in projects as epics).  And engineers are
expected to update stories and tasks as they work on them.  Some teams require work items to be referenced by
ID in code reviews.  There can be other bookkeeping requirements practiced by a team.

All this bookkeeping is tedious, and being perfectly consistent, up-to-date, and compliant with practices is 
nearly impossible, and a never ending struggle.  There is a huge opportunity to leverage AI to take over all
the bookkeeping challenges.  Imagine a skill for example that pushes a PR, ensures it is linked to a JIRA ticket,
and that the PR is filled-out completely according to a team standard.  Imagine integrating development workflows 
to make updates to a task or story as the work progresses.   

### Backlog grooming

Though this could fall under tool wrangling, I felt it worthy of calling out separately.  Agile
teams often struggle with keeping backlogs groomed.  The original formulation of Scrum describes a
backlog as a total-ordering of work items with guidelines about how fully-specified items are based
on the position in the backlog.  A backlog could be as simple as an Excel spreadsheet with the total
ordering of priority based on position in the spreadsheet. The top third of the backlog should contain 
enough detail for any item there to be considered during Sprint plan.  Items in the middle third of the backlog 
have enough detail for rough prioritization in the backlog, and when they move into the top third, detail is added.
The bottom third consists of vaguely specified items that may likely never get worked on, at least not for 
several sprints.

Most teams I've worked with have had to manage backlogs with different granularities and purpose.  There may
be a tech debt backlog, an emerging issues backlog, and a backlog with leftover items from sprint work that
were skipped to deliver a beta, private preview, MVP, or version one of feature.  These backlogs grow over time
and become unwieldy if not groomed regularly, and teams often are reluctant to delete items thinking they
eventually want to get to certain items, will need to, or just don't want to lose track in case they come up
again - for example a one-off bug causing a system to go down that hasn't recurred yet, but might.

Grooming meetings can take a full hour every week or two for a team.  Nobody likes to sit on these meetings. 
They are generally boring and detract from other work, but are still needed.

It seems AI offers a huge opportunity here.  Guided by a set of instructions, a skill could be used to automatically
make some grooming decisions, and interactively work with a team on the remaining ones.  The skill could drive the 
meeting, shortening it with automation, prompting about taking actions, then do the bookkeeping.  Imagine, for example, AI
automatically closing issues that have been open for a threshold (6 months), proposing actions for others, getting
information from the team before taking final action, and so on.

### Replacing Ceremonies?

A lot of my discussion so far has centered on keeping an existing process framework and optimizing it with AI tools.
An interesting consideration is around weather this is too constraining, and a team should consider a complete
overhaul in their practices.  Perhaps everything is up for grabs, and keeping the core Scrum/Kanban/Agile framework
is the wrong approach?  Teams should be on the lookout for when a ceremony or practice does not even make sense
at all anymore, and can be replaced with AI-assisted alternatives.  It will be interesting to see if a named new standard
evolves and is adopted by the wider software development community.

## Summary

## What I'd Do About It

Agile teams should look at their own agile practices and see where AI can be used to automate tasks, maintain 
consistency, and streamline ceremonies.  As a leader I'd encourage teams to do this, considering things like:

* Leveraging retrospectives to find AI approaches to address pain points (action items)
* Experimenting with ideas - can a new practice be brought in that uses AI?
* Thinking lean - does a practice not even make sense or have value anymore?

---
*Stephen Bobick is an engineering leader with over 15 years of management experience and over 15 years of hands-on software development. Connect with him on [LinkedIn](https://www.linkedin.com/in/stephen-bobick) | [More writing](https://stephenbobick.com/blog)*
