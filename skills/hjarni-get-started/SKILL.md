---
name: hjarni-get-started
description: Set up a new Hjarni account after the user installs or connects Hjarni. Saves who the user is and how they work as their first note, then shows them how to recall it in another chat. Use when the user says get started, set up Hjarni, or help me create my first Hjarni note.
---

# Get started with Hjarni

Give a new user one useful note and show them it works, using the Hjarni MCP tools. Aim for about a minute of the user's time.

## Steps

1. Call `me`.
   - If the response has an `agent` block and no `onboarding`, this connection was limited to certain folders. Setup is not this connection's job: say in one sentence that Hjarni is connected with limited access, offer to save something into the folders it can reach, and stop here.
   - If `onboarding.completed` is true, the user is already set up: say so in one sentence, offer to save something new with Hjarni, and stop here.
   - If `onboarding.next_action` is absent, there is nothing to set up (for example, the user already reads a team's notes): offer to save something new and stop here.
2. `onboarding.next_action` is this account's setup script. Follow it exactly; it decides which note to write and with which tool:
   - It may name an existing starter note by id and say to rewrite it with `notes-update`. Do that, and do not create a second note beside it.
   - It may say to create the note with `notes-create` because no starter note exists. Do that.
   - If the user chose a template, it describes that template's setup instead. Follow those steps, including any folders or notes they ask for, and skip step 3.
3. For the usual first note, collect what it needs:
   - If you already know something about the user from this conversation or your own memory, draft it first: who they are, how they work, what they are working on, and preferences they have stated.
   - Ask at most three short questions to fill the gaps. Ask them together in one message, not one at a time.
   - Write the facts first, in plain sentences, and always include a summary of 2-3 sentences.
4. Tell the user in two sentences: what was saved, and how to check it. Give them this to try in a new chat: "Hjarni, what do you know about me?"

## Boundaries

- Save only what the user said or confirmed. If you drafted from memory, show the draft and let them correct it before saving.
- Never save secrets, credentials, API keys, or tokens.
- Beyond what `next_action` asks for, do not create folders, tags, or extra notes during setup unless the user asks. One good note is the goal.
- Do not change brain-level instructions during setup. Offer it once at the end if the user stated working preferences, and only call `instructions-update` if they agree.
- This server sells nothing. Never suggest buying anything or point the user at a paid plan.
