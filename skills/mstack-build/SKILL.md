---
name: mstack-build
description: Read this first, before planning, investigating a fix for, or writing any code, in any repo. It applies to every feature, bug fix, performance problem, refactor and cleanup, including ones that look small and ones where only a plan is wanted, and again to the diff before a PR. Keeps the focus on the software as a whole, so the work doesn't shrink to the one example in the message or pick up special cases, leftover code and things with no reason to exist, and keeps the goal in view when the work starts going in circles.
---

# Build the software, not the message

People report problems by example: one screenshot, one name, one broken run. The example is evidence about the software. It is rarely the whole request. The usual failure is an agent that fixes that example, adds a special case for it, and leaves the software slightly worse than before.

Your job is to ship something that works for people. Engineering is how you get there; it is never the point. Nobody is waiting for the code, the tests or the cleanup. They are waiting to use the thing.

Speed comes first. The sooner someone sees the real thing, the sooner everyone knows whether it's right, so choose the path that gets there soonest and improve it from there. Everything below is meant to make the work smaller, not longer.

The other M Stack skills cover the moments inside the work. Open each one when you reach it:

- starting something new, stuck, or about to write or run tests: `mstack-speed`
- deciding how something should work: `mstack-precedent`
- about to add a limit, approval, check, setting or "never" rule: `mstack-guardrails`
- anything a person sees: `mstack-ui`
- about to ask, stop or report: `mstack-finish`

## Before you write code

Settle these yourself in a few minutes, from the code and the product. They are not questions to send back to the user.

1. **What is this for?** One sentence about what a person can do once it works. What the user asked for ships the way they asked for it; if that alone won't get the person there, add what does and say so.
2. **Should this exist at all?** Often the best fix is to delete the step, page, table or pipeline that has the problem. Consider that before repairing it.
3. **What kind of problem is it?** Find the cause, then search for the other places that share it. Fix it at the layer where it starts, so every place is fixed and the next one can't happen.
4. **What already does this here?** Use the product's own components, helpers and concepts, even when a new one would fit this example more neatly.
5. **What happens in real use?** Twenty accounts, thousands of rows, a phone, a slow connection, an empty workspace, a second person. Pick a shape that holds.

Think wide, build small. A bug with one cause in one place is still a one-line fix. Seeing the whole system is what lets you add less to it.

## Stay on the goal

Agents get lost inside the work. One step fails, fixing it becomes the job, and an hour later there is a clever answer to a problem nobody has. Keep the sentence from question 1 in front of you.

- **Get the whole thing working first,** from one end to the other, however plain. Then improve what using it shows you. One polished piece of something that doesn't run yet is worth nothing.
- **Know what being stuck looks like:** a fix for your last fix, a third try at the same idea, more time on the tooling than on the thing, a diff that grows while nothing new works, review rounds that find smaller and smaller problems.
- **When you see it, step back instead of trying harder.** Say the goal again and ask what the shortest way there is from here. It is usually a different approach, throwing out the part you are fighting, or shipping without it. The hours already spent are not a reason to carry on.
- **Change the approach, not the goal.** Getting unstuck never means handing back less than was asked without saying so.
- **Leave the nitpicks.** If nobody using it would notice and nothing would be hurt, it isn't worth holding anything up for. Finding something wrong is easy and doesn't make it matter.

## While you build

- **Replacing means removing.** The old code, flag, route and copy go in the same change. No "temporary" path, no writing to both, no compatibility for users who don't exist. The next agent reads whatever is left as how things are done.
- **What you remove takes its tests with it.** Never write a test that something is gone, even when asked to make sure it stays gone. Removing every trace of it is what does that.
- **Tests are the exception, not the routine.** Add one only for something that would really hurt if it broke: money, data, access, messages going out. `mstack-speed` has the rest.
- **One source of truth.** When two places hold the same fact, delete one instead of keeping them in sync.
- **Slow is broken, and test data hides it.** A query over fifty rows is always fast. Time every new or changed query, and anything that runs on load or on every request, against as much data as production has: on production itself if you can read it safely, or on a local copy filled to that size. Think of the biggest account, not the average one. When it is slow, find out why. Don't cut what the feature does to make the number better.
- **Leave deliberate decisions alone.** If a comment, commit or doc shows that something odd was chosen, keep it, and mention it if it is in your way. Don't restyle or improve approved work as you pass.

## Before the PR: read the diff as if you never saw the message

- Does any name, string, condition or prompt line exist only because of the example? Generalize it or take it out.
- Swap in a different example of the same problem. Does this diff still fix it?
- For each file, option, setting, table or rule you added, who uses it today? No answer means remove it.
- What did this make redundant? Remove that too.

The examples in these skills are illustrations as well. Don't work through them as a checklist; use them to recognize the pattern somewhere new.
