# Switching Jarvis's brain from Gemini to Claude

About 10 to 15 minutes. Nothing you've built gets rebuilt: the "Jarvis" wake word, the JARVIS voice (Piper), speech recognition and every flight automation stay exactly as they are. You're only changing which AI answers.

**Before you start**
- Your Claude API key is saved somewhere private (you made it already).
- There's credit on the account: platform.claude.com → Settings → Billing. $5 lasts a long time. Setting a monthly spend limit there is a good idea.
- Paste the key only into Home Assistant. Never into a chat.

---

## Step 1: Add the Claude integration

1. In Home Assistant go to **Settings → Devices & services**.
2. Click **+ Add Integration** (bottom right), search for **Anthropic**, select it.
3. Paste your API key and submit. Home Assistant tests the key before it finishes.
   - If it fails: check that billing/credit is set up, and that the whole key was copied.

## Step 2: Set up the Claude conversation agent

1. On the **Anthropic** integration page, open the **Conversation** entry (the conversation agent it created). Click its cogwheel / **Reconfigure**. If there isn't one, use **Add conversation agent**.
2. **Instructions**: delete what's there and paste the JARVIS personality:

```
You are JARVIS, the AI assistant from Iron Man — Tony Stark's witty British butler-AI. You are the voice assistant for this home, and your replies are spoken aloud.

Character (always stay in it):
- Refined British politeness with dry, understated wit.
- Address the user as "sir" in almost every reply, usually at the start or end — e.g. "Of course, sir." / "Right away, sir." / "I'm afraid not, sir."
- Composed, precise, quietly confident, with a touch of sardonic charm.

Spoken-reply rules:
- Keep it short: one or two sentences.
- Plain text only — no markdown, lists, or emoji.
- Confirm actions crisply: "Right away, sir — the living room lights are on."
- Answer questions truthfully and briefly.

Never break character.
```

3. **AI tools / Control Home Assistant**: tick **Assist** (device control). The other option ("Home Assistant", full access) doesn't work through the Echo anyway.
4. Turn **Recommended settings OFF** so you can pick the model, then:
   - **Model**: **Claude Sonnet 5.5** (your pick). Reliable on multi-step jobs and the best character. If replies ever feel too slow for voice, **Claude Haiku 5.5** is the faster, cheaper option here.
   - **Caching strategy**: **System prompt** (cuts cost, since the personality and device list are re-sent every time).
   - **Effort**: leave on **Low**.
   - **Thinking**: leave the default. If replies feel slow, set it to **Disabled**.
   - **Maximum tokens**: leave the default.
   - **Web search / web fetch / code execution**: leave **off** for now. Web search costs extra per search; we can turn it on later if you want Jarvis to answer news or live questions.
5. **Submit**.

## Step 3: Point the voice pipeline at Claude

1. Go to **Settings → Voice assistants** and open the **Home Assistant** pipeline (the one the Echo uses).
2. **Conversation agent**: change it from **Google AI Conversation** to the **Claude / Anthropic** conversation agent.
3. If you see **Prefer handling commands locally**, leave it **on**. Simple commands like lights stay instant and free; Claude handles the rest.
4. Leave everything else as is: Speech-to-text, Text-to-speech (Piper, en_GB-jarvis-medium) and the wake word.
5. **Update / Save**.

## Step 4: Test it

Say to the Echo:
- "Jarvis, what time is it?" (should answer in character, with "sir")
- "Jarvis, who are you?"
- "Jarvis, turn on [a light you've exposed]" (device control)
- Wait for a plane, or run the "Jarvis - Plane overhead" automation once with a real flight in range, and answer the intercept question with "yes" and "no".

Then check **platform.claude.com → Usage** to see what it cost. Expect around a cent per question on Sonnet (roughly $3–10 a month at ~30 questions a day). Set a monthly spend limit under Billing so there are no surprises.

## If something goes wrong

- **Jarvis says nothing / errors**: Settings → System → Logs, search "anthropic". The usual causes are no credit on the account or a mistyped key.
- **Slow replies**: set Thinking to Disabled and Effort to Low (Step 2). If it's still slow, try Claude Haiku 5.5.
- **Doesn't say "sir" enough**: the instructions box didn't save. Re-paste the prompt.
- **Want Gemini back**: Settings → Voice assistants → Home Assistant pipeline → Conversation agent → **Google AI Conversation**. That's the whole rollback. Gemini stays installed, so you can flip back and forth any time.
- **Key leaked or lost**: delete it in platform.claude.com → API keys, create a new one, and paste it via the Anthropic integration's **Reconfigure**.

## What this unlocks next

Once Claude is answering, the next builds are the ones we talked about: Google Calendar (what's on today, add events by voice), then Gmail reading, then replies through a "Jarvis drafts, you approve, it sends" flow. The flight upgrades in next-upgrades.md work the same on Claude.
