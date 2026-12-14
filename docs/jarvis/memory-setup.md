# Giving Jarvis a long-term memory

About 10 minutes. Do this **after** the Claude switch (claude-migration.md). It also works on Gemini, but Claude is better at deciding what's worth remembering.

**What you get**
- "Jarvis, remember that my mum's birthday is May 14th." Next week, in a new conversation: "When's my mum's birthday?" → "The 14th of May, sir."
- Jarvis saves lasting facts on his own when you mention them (your preferences, family, home, plans), not only when you say "remember".
- He keeps short dated notes about conversations worth recalling ("Sunday: sir set up the Claude brain and planned the Gmail build").
- "Jarvis, what do you remember about me?" and "Jarvis, forget that…" both work.

**How it works**
We use **Memory**, a free community integration in the Home Assistant Marketplace (by jayzuccarelli, tested with Claude). Each memory is a small text file stored on your Home Assistant box in `/config/memory`. A short index of what Jarvis knows is sent to Claude with every question, and he opens the full note only when he needs it. No database, nothing extra to run.

**Honest limits**
- He remembers what he **saves**, not every word of every conversation. Think a good butler's notebook, not a recording.
- It's built for dozens of facts, up to roughly a hundred or so. If it ever outgrows that, there's a bigger "semantic search" memory we can upgrade to.
- Anyone who talks to Jarvis can ask what he remembers. Don't tell him anything you wouldn't want a houseguest to hear.
- Memories live on your NAS, but the index goes to Claude with each question (same as everything else Jarvis knows).

---

## Step 1: Install Memory

1. **Settings → Marketplace**, search **Memory**. Pick the one by **jayzuccarelli** ("Home Assistant's Assist remembers things between conversations").
2. **Download**, then **restart Home Assistant** (Settings → three dots top right → Restart).

## Step 2: Add the integration

1. **Settings → Devices & services → + Add Integration**, search **Memory**, select it.
2. Leave the storage path as the default (`/config/memory`) and **Submit**.

## Step 3: Give Jarvis's brain the memory tools

1. **Settings → Devices & services → Anthropic** → the **Conversation** agent's cogwheel / **Reconfigure**.
2. Under **AI tools / Control Home Assistant**, keep **Assist** ticked and also tick **Memory**.
   - Don't see Memory? Turn **Recommended settings** off, or expand **Advanced options**.
3. Don't submit yet: go to Step 4 in the same screen.

## Step 4: Teach Jarvis how to use his memory

In the same screen, in **Instructions**, add this to the **end** of the JARVIS personality (keep everything already there):

```
Today is {{ now().strftime('%A, %d %B %Y') }}.

Memory:
- You have a long-term memory. When sir tells you something lasting about himself, his family, his home, his preferences or his plans, save it without being asked, and confirm in a few words, e.g. "Noted, sir."
- When a conversation reaches a decision, a plan, or anything worth recalling later, save a short note with today's date.
- Before answering questions about sir, his past requests, or earlier conversations, check your memories first.
- If a memory is out of date or wrong, update or delete it.
- If sir asks what you remember, summarise it briefly.
- Never save passwords, codes, card numbers, or other secrets.
```

Then **Submit**.

## Step 5: Test it

1. "Jarvis, remember that my favourite drink is [something]." → should confirm ("Noted, sir.").
2. Wait a few minutes so the conversation ends, then: "Jarvis, what's my favourite drink?" → should know.
3. Mention something in passing, e.g. "Jarvis, I'm flying to Toronto next Friday." → check later whether he saved it on his own.
4. "Jarvis, what do you remember about me?"
5. "Jarvis, forget my favourite drink." → then ask again; he shouldn't know.

To see what's stored: **Developer tools → States**, search `sensor.memory_index`; its **content** attribute lists every memory. To read or hand-edit the actual notes, use the File editor or Studio Code Server add-on and open `/config/memory`.

## If something goes wrong

- **He says he'll remember but forgets in a new conversation**: the Memory box in Step 3 didn't stay ticked, or the integration wasn't added (Step 2). Check `sensor.memory_index` exists.
- **He never saves things on his own**: the Step 4 instructions didn't save. Re-paste them.
- **He saves too much trivia**: add a line to the instructions: "Only save things sir would expect you to remember next week."
- **Wipe a bad memory**: "Jarvis, forget …", or delete its file in `/config/memory`.

## Next: background jobs that use the memory

Once memory, Calendar and Gmail are in, a morning-briefing automation can use all three: "Good morning, sir. Two meetings today, one email from the bank worth your attention, and it's your mum's birthday on Thursday."
