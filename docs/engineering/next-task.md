## What it does

`next-task` finds one independently verifiable next child [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) under a living product requirements document (PRD). It checks what already exists and what users learned from the last delivery. It chooses only what is worth doing now, rather than turning the rest of the PRD into a backlog.

## When to reach for it

You invoke this by typing `/next-task` with the exact parent reference. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't run it on its own.

| What you need | What to use |
| --- | --- |
| One next outcome, based on the current code and feedback | `/next-task` |
| A known scope that you want to break down and estimate for budget or schedule | [`to-tickets`](./to-tickets.md) |

Choose `next-task` when user feedback could change the remaining scope. Groom one child, build and show it, then update the living PRD and any optional high-level plan before choosing again. You can cap time or spend without promising the full scope up front. See [the two agile routes](./ask-matt.md#two-agile-routes-estimate-known-work-or-learn-as-you-go).

## Prerequisites

You need a user-visible PRD parent on the project's configured tracker. The PRD is the source of truth for scope. A high-level plan is optional. If the repo has no tracker guidance, run [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) to record where work belongs.

## One child, as many passes as it takes

A child describes a result you can demonstrate or check on its own. A Ralph pass is a bounded step toward that result. For example, a child might let users download a saved report. One pass can drive the first working download with a test, and a later pass can check the required behavior when there is no saved report. Both passes still serve the same child and its acceptance criteria.

## Common questions

**Will running it create a ticket?**
Only if you authorize publishing. The skill checks for an existing child first. Without write authority it shows you a draft or points to the existing child.

**What if trying the last delivery changed what we want?**
Update the canonical PRD with the accepted feedback. Update the high-level plan too if the feedback changes it. Then invoke the skill again. It won't treat a comment as a new requirement or move on automatically.

## It's working if

- You get one draft or exact child reference, or a reason nothing is ready. You don't get a speculative list.
- You can say why this child makes sense now and how to tell when it is done, even if it takes multiple passes.
- The tracker shows no duplicate, and no planning or implementation starts from grooming alone.

## Where it fits

This is a manual step between reviewing the living PRD and planning or building one child. [to-spec](https://aihero.dev/skills-to-spec) helps put agreed requirements into a parent in the first place; [implement](https://aihero.dev/skills-implement) is a separate step once you decide to build the child. Use [ask-matt](https://aihero.dev/skills-ask-matt) to find the right flow.
