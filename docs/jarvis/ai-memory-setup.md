# Giving Jarvis a long-term memory with AI Memory

About 25 minutes. Do this **after** the Claude switch (claude-migration.md).

**What you get**
- Jarvis remembers what you tell him across conversations, days and weeks later.
- He finds memories **by meaning**: tell him "I'm allergic to peanuts", and later "what should I avoid eating?" still finds it.
- He saves lasting facts on his own, keeps short dated notes of plans and decisions, and can forget things on request.
- Room for about 1,000 memories (adjustable).

**The pieces**
- **AI Memory**, a free community integration from the Home Assistant Marketplace (by Riscue). Memories are stored in a small database on Home Assistant (`/config/ai_memory.db`), included in your normal backups.
- **Ollama**, running on the QNAP in Container Station, with **all-minilm**, a tiny (~45 MB) model that turns sentences into "meaning fingerprints". It only works when Jarvis saves or searches a memory, not on every question.

**Honest limits**
- Jarvis only knows a memory when he **searches** for it. The instructions in Part C push him to search first; if he still forgets, we strengthen them.
- Your TS-453A has an older low-power processor. A model this small should be fine, and current Ollama has a basic mode for older chips, but Part A includes a test. If Ollama won't run, Part E is a fallback that needs nothing extra (it matches words rather than meaning).
- Personal memories are tied to the AI that saved them. They stay visible across Claude models, but if you switch the voice brain back to Gemini, Gemini won't see the personal ones.
- Anyone who talks to Jarvis can ask what he remembers. Keep secrets out of it.

---

## Part A: Run Ollama on the NAS (about 10 minutes)

1. **Check free memory.** In the QNAP web page, open **Resource Monitor**. You want about **1 GB of RAM free** beside the Home Assistant VM.
2. **Note the NAS's IP address** (the one you type to open the QNAP web page, e.g. 192.168.0.x). You'll need it in Part B. Use the NAS's own address, not homeassistant.local.
3. Open **App Center**, install **Container Station** if it isn't already, and open it.
4. In Container Station choose **Applications → Create** (it may say "Create Application" or "docker compose"). Name it `ollama` and paste:

```yaml
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama:/root/.ollama
    environment:
      - OLLAMA_KEEP_ALIVE=24h
    mem_limit: 1g
volumes:
  ollama:
```

5. **Create**, and wait for it to download and start (a few minutes the first time).
6. **Test:** on a device at home, open `http://<NAS-IP>:11434`. It should say **"Ollama is running"**.
   - Container keeps restarting, or its log shows "illegal instruction": the chip isn't supported. Skip to Part E.

Never port-forward 11434 on your router. Ollama has no password, so keep it on the home network only.

## Part B: Install AI Memory (about 5 minutes)

1. **Settings → Marketplace**, search **AI Memory** (by **Riscue**). **Download**, then **restart Home Assistant**.
2. **Settings → Devices & services → + Add Integration**, search **AI Memory**.
3. Setup screens:
   - **Max entries**: leave at 1000.
   - **Embedding engine**: **ollama**.
   - **URL**: `http://<NAS-IP>:11434`
   - **Model**: **all-minilm** (pick it from the list or type it). It downloads automatically; give it a minute or two.
   - "Cannot connect": recheck the Part A test and the IP address.

## Part C: Give Jarvis the memory tools (about 5 minutes)

1. **Settings → Devices & services → Anthropic** → the **Conversation** agent's cogwheel / **Reconfigure**.
2. Under **AI tools / Control Home Assistant**, keep **Assist** ticked and also tick **Memory Management**.
3. In **Instructions**, add this to the **end** of the JARVIS personality (keep everything already there):

```
Today is {{ now().strftime('%A, %d %B %Y') }}.

Memory:
- You have a long-term memory with search, save and delete tools.
- Before answering anything about sir, his family, his plans, his preferences, or anything discussed before, search your memory first.
- When sir tells you something lasting about himself, his family, his home, his preferences or his plans, save it without being asked, then confirm in a few words, e.g. "Noted, sir."
- When a conversation reaches a decision or a plan worth recalling later, save a one-line dated note of it.
- Never save passwords, codes, PINs, card numbers or other secrets, even if asked. Politely decline.
- If a memory is out of date or wrong, delete it and save the corrected version.
```

4. **Submit**.

## Part D: Test it

1. "Jarvis, remember that I'm allergic to peanuts." → "Noted, sir."
2. Wait a few minutes so the conversation ends, then: "Jarvis, what should I avoid eating?" → should mention peanuts. This is the meaning search working.
3. "Jarvis, remember my mum's birthday is May 14th." Later: "When is my mother's birthday?"
4. Mention something in passing ("Jarvis, I'm flying to Toronto next Friday") and check later whether he saved it on his own.
5. "Jarvis, forget that I'm allergic to peanuts." (It was a test.)

To see what's stored: **Developer tools → States**, search `sensor.ai_memory`. Its attributes show how many memories there are and how they're filed.

**Speed check:** answers that use memory should only be a second or so slower. If they're much slower, Ollama on the NAS is the bottleneck: try Part E, or later move Ollama to a faster machine.

## Part E: Fallback if Ollama won't run on the NAS

**Settings → Devices & services → AI Memory → Configure**, and switch the embedding engine to **tfidf**. It needs nothing extra and always works, but it matches words, not meaning ("peanuts" finds "peanut allergy", but "what should I avoid eating?" may not).

Decide on the engine early. Memories saved under one engine don't search well under another.

## If something goes wrong

- **AI Memory stuck on "Retrying setup"**: Home Assistant can't reach Ollama. Check that the container is running and the Part A test passes.
- **He says "noted" but can't find it later**: Memory Management didn't stay ticked (Part C step 2), or he isn't searching. Add to the instructions: "Always search memory before saying you don't know something about sir."
- **He saves too much trivia**: add "Only save things sir would expect you to remember next month."
- **Start over**: stop Home Assistant, delete `/config/ai_memory.db` (and its `-wal`/`-shm` files). This erases all memories.
