---
name: mstack-ui
description: Read this before changing anything a person sees or clicks, in any repo. It applies to every page, component, dialog, menu, empty state, label, email and game screen, including small tweaks and requests like "this looks bad" or "fix it on my phone", and again while looking at the rendered result before showing it to anyone. Keeps screens uncluttered, consistent, quick to load and true to the product's own components.
---

# UI that won't get sent back

If the repo has its own design guide or design system, that is binding. This is how to think in any repo.

## Before you build

- **Get a picture up early.** While the direction is open, show a sketch or a rough working screen within the first round, then polish the one that wins.
- **Open two things:** the closest screen in this product, and the best outside example of the same job. Linear and Mobbin are good places to start.
- **Use the product's real components.** A new composer, table or menu that looks almost like ours is a defect.
- **Decide what the person came to do.** That is the most prominent thing on the screen, with one main action.
- **Find it a home that already exists.** A spot in a current row, menu or panel beats a new row, banner, card or page.

## What good looks like

- **Everything earns its place.** For each word, icon and number, ask what the person does with it. If the answer is nothing, it goes.
- **Show it, don't explain it.** No helper sentences, no narration, no subtitle that repeats the title. If it needs explaining, change the design.
- **Content first.** Little chrome, content high on the screen, space used to group things instead of boxes and lines.
- **Human things.** Names, faces and real logos. Never ids, hashes, raw errors or our internal words.
- **The value is the control.** People change a thing where they see it.
- **Nothing jumps.** No flash, no reload of what is already there, no layout shift. Update at once and reconcile in the background.
- **Siblings match.** Same height, radius, alignment and icon treatment.
- **It holds up.** None, one, two hundred, very long names, a phone, light and dark.
- **Approved work stays approved.** Don't restyle it in passing. If the task means changing it, show the change.

## Look at it

Rendering it is not looking at it. Use realistic data, open the page at real size, and click through it as the person would. Put it beside your reference. Write down the three worst things and fix them, then look again. Stop when what is left is only a matter of taste.

**Then time it.** A picture can't show that the page took nine seconds to appear. Measure how long until a person can use it, with as much data as a real account has, on a cold first visit and again after a click, on an ordinary connection. As a guide, a click should respond in about a tenth of a second and a page should be usable in about one. Past two and a half seconds is slow by the usual web standard. Ask whether someone could use this all day, and fix it before showing it if they couldn't.

Most of what gets sent back is visible to anyone who looks for ten seconds: misaligned, crowded, repeated, too many buttons, empty where it should help. Find those first. Then send the picture, or a video if it moves.
