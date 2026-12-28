---
name: mstack-guardrails
description: Use before adding anything that can stop, limit, warn, ask or refuse, such as an approval, permission, confirmation, allowlist, cap, quota, required field, setup step, off-by-default flag, or a "never do X" line in a prompt. Also use when reviewing a diff for these, when a person or agent is being blocked by our own software, and when asked to find and remove friction, guardrails or made-up security.
---

# Don't invent rules

Each restriction sounds responsible on its own, so agents keep adding them. Nobody asked, no comparable product has them, and the owner finds out weeks later when one stops real work, then pays again to have it removed. A guard against something that doesn't happen is a bug that hits only legitimate people.

## The test

A restriction goes in only if at least one of these is true:

- The user, or a written rule in the repo, asks for it.
- It is ordinary: comparable products that people use every day stop you at the same point. Name one.
- A law, a contract or an outside platform requires it.
- The harm has already happened here. Point to it.

"It could be abused", "to be safe" and "just in case" don't count. If nothing on the list is true, leave it out. Don't add it as an option either, and don't ask the user whether they want it.

Quiet restrictions count too: a cap that cuts results without saying so, a feature shipped switched off, an instruction telling an agent to give up early, an error that sends a person to do something the software could have done.

## What stays

Real security has decades of precedent. Do it properly and without ceremony: sign-in, checking on the server that this person may touch this record, keeping one customer's data away from another's, hashed or encrypted credentials, secrets kept out of code, logs and replies, safe handling of input, verified webhooks, rate limits on sign-in and public endpoints. Removing friction never means weakening these.

Four kinds of action deserve one confirmation, or better, an undo: deleting people's data, sending or publishing to people outside, spending money, and changing who has access. Ask once, at the moment it happens, showing exactly what will happen. After the yes, it goes through.

## What to do instead of blocking

Take the first one that works:

1. Make it just work: infer it, pick the sensible default, do the setup for them.
2. Make it easy to change or undo.
3. Say what happened afterward.
4. Ask once, at the moment.
5. Block, only for something that passes the test.

For example, a bot that made people choose a project before it would answer should pick the likely one and switch if corrected. A saved key that worked only with addresses on a list nobody knew about should simply work, as it does everywhere else.

## Finding and removing them

1. **Search for the whole class,** not the one that was reported: refusals, limit constants, approval states, confirmation dialogs, required setup, "ask an admin", and "never" or "must not" lines in prompts.
2. **For each one,** find out who hits it, whether a comparable product would stop them there, and why it was added (blame, docs, decision notes).
3. **Sort them.** Remove what fails the test. Keep what passes. Ask about one only if a person on the team clearly chose it, or if it protects data, money or access and you can't tell whether it is needed.
4. **Remove the concept, not just the check:** the setting, state, copy, tests, docs and prompt lines. A gentler version of the same guard is still the guard.
5. **Report one short list:** what is gone, what stayed and why.

If a rule written in the repo is itself what gets in the way, follow it, and tell the user once which line it is.
