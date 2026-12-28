---
name: mstack-precedent
description: Use when deciding how something should work, before designing it yourself. Covers features, user flows, data models, access and permissions, APIs, settings, algorithms, architecture and naming. Also use when the user asks for best practice, names a product to copy, or asks why something was made up. Finds the established answer and copies it instead of deriving one from first principles.
---

# Someone has already solved this

Most of what we build is decades old: accounts, access, inboxes, queues, search, sharing, billing, markets, navigation. People already know how the good versions behave. An invented version costs three times: once to build, once for every person who has to learn it, and once when the owner finds it and has it removed.

## How to work

1. **Name the problem in the industry's words.** "Who can open this folder" is access control. "Don't run it twice" is idempotency. If you can't find the usual name, you have probably framed it too narrowly, so go up a level.
2. **Go and look.** Start with what this codebase already does. Then the product the user named, then the two or three best products in the category, then the standard or the library. For a research question, read the papers. What you remember about a product is not a look: open its docs, its interface or its source.
3. **Copy the behavior whole.** Take its defaults, names, order of steps and what it leaves out. When a good product lacks a step you were about to add, that is information, not a gap.
4. **Use the maintained library** when one fits, instead of writing your own.
5. **Depart only for a reason that is true of this product** and fits in one sentence. "Their users work alone and ours share a workspace" is a reason. "Ours is a special case" is not.

If the user named a product, that product is the spec. Match it first, then adapt.

## Write it down in one line

Put this in the plan or the PR:

`Follows: <product, standard or existing code> (<link or path>). Differs: <what and why, or nothing>.`

If you can't fill in the first half, you are inventing. Go back and look, or say plainly that you found no precedent and where you searched.

## Signs that you are inventing

- You coined a noun that people will have to learn.
- The design needs a paragraph before it makes sense.
- People have to do something that no similar product asks of them.
- You are weighing options by argument and haven't opened any of them.
- You added a setting because you couldn't decide.

## Where this goes wrong

- **Wrong neighbor.** A bank's approval chain is not a precedent for a notes app, and a huge company's architecture is not a precedent for a product with a few customers. Match the kind of product and its size.
- **Copying the look and missing the behavior.** The behavior is what people know.
- **Research as a stall.** An ordinary choice takes minutes. Find the answer, use it, move on.
- **The part that really is new.** Some of the work is what makes the product different. Study what is closest, then invent there, on purpose, and say so. Everything around it stays ordinary.
