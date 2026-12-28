---
name: mstack-speed
description: Read this at the start of any new idea, feature or product, and whenever the loop is getting slow. Use it before deciding how to prove a concept, before writing or running tests, before waiting on a long test run, build or CI job, before hardening something few people use yet, when a fix has failed twice or the work is going in circles, when removing a feature or cleaning up tests, and when asked to move faster or ship. Gets something real in front of people quickly, and keeps tests to the few that matter.
---

# Speed is the point

The most important part of building software is how fast you get from an idea to seeing it work. Until someone sees the real thing, every decision behind it is a guess. The number to shrink is the time until the next look. A team that gets ten looks in a day beats one that gets a single polished look in a week.

## Get to something they can see

- **Make the first thing visible.** A sketch on a canvas such as Napkin or Paper, a clickable page, or the real screen with realistic data. Pick whichever is quickest and still answers the question.
- **Know the question for this round.** "Do people get this without being told?" Build what answers it and leave the rest out.
- **Start with the part most likely to be wrong,** not with setup, accounts or settings.
- **Show it rough, and keep working while they look.** Don't save it up. Reactions to a rough version are worth more than your guesses about a finished one.
- **Keep a prototype out of the product's code.** When the idea wins, build it in properly and delete the prototype.

## Match the work to the stage

- **Nobody uses it yet:** prove the idea. No hardening, no scale work, no upgrade path, no test suite.
- **A few people use it:** ship small changes every day and fix what they run into. Protect sign-in, their data and their money.
- **Many people depend on it:** keep the pace and take smaller steps, each one easy to undo.

Once real people's data is in it, the ordinary security in `mstack-guardrails` applies at every stage. It is short, and it isn't what makes projects slow.

## Tests: few, fast and worth it

A test for everything kills the loop. Each one takes time to write, time on every run, and time again whenever the design changes, which early on is every day.

- **Write one when it guards something that would really hurt** and that you wouldn't notice by using the product: money, lost data, who can see what, messages going out to people, tricky logic with many cases, a bug that already came back once.
- **Skip the rest.** No tests that repeat the code, check wording or layout, mock everything around them, or cover something likely to change this week. Never add tests to look thorough or to reach a coverage number.
- **One test through the real path** beats ten on the pieces.
- **While you work, run only the tests your change touches.** The full suite is not part of the loop.
- **What must pass before a release should take a few minutes at most.** If it takes longer, making it shorter is real work. Do it.
- **Removing something needs no new tests.** Delete the feature and its tests together. Never add a test that it is gone: if someone brings it back, that will be a decision, not an accident.

### Prune the ones already there

A test earns its place by depending on what the software is meant to do. Delete the ones that depend on something else:

- **on the past:** they check that a deleted feature, name or screen is still gone
- **on the code:** they change whenever it does, because they read the source, repeat its logic, or check private details and the order of calls
- **on nothing:** they can't fail, because everything real is mocked or the language already guarantees it

Then delete the duplicates, the ones no run ever includes, the ones that guard nothing that would hurt, and any code that existed only for them. If one of these also covers something that matters, keep that part and rewrite it to check the result.

A failing test is not a reason to delete it. First find out whether it caught something.

## Ship first

- **Working beats perfect, and live beats finished.** Get it working, get it out, then let real use tell you what to fix. The order matters: most of what you would have perfected first turns out not to matter.
- **Decide what is holding it up.** Something that would lose data, expose someone, or stop the main thing from working holds a release. Everything else is the next release.
- **Small and live today** beats big and live next week. A small change is easier to check and easier to undo.
- **What keeps things from breaking** is small steps, using it yourself, watching it after it goes out, and a quick way back. A long test run is a poor substitute for any of them.
- **Never sit and wait.** While something builds or checks run, do the next piece.
- **Fix the slow step.** If starting the app, signing in or loading data costs you a minute every round, fix that first. You pay for it every time.

## What speed is not

- **Skipping the look.** Moving fast without looking is just guessing faster.
- **Breaking what people already rely on,** losing data, or going around the repo's release rules.
- **Careless work.** Rough means less of it, not worse. The part you show should work.
