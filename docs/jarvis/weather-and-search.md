# Fixing weather and web search for Jarvis (plus news rundowns)

About 10 minutes. Do this **after** the Claude switch (claude-migration.md).

**Why they fail today**
- **Weather:** Home Assistant knows your home location (Flightradar24 used it), but Jarvis can only use what's been **exposed** to him. Either no weather entity is exposed, or there's no weather integration at all. He also has no tool for forecasts ("tomorrow", "this weekend"), only current conditions.
- **Search:** On Gemini, Home Assistant only allows Google Search when device control is switched **off**, so Jarvis had to choose between controlling the house and searching. Claude's integration has its own web search that works alongside device control.

---

## Part A: Weather

### 1. Make sure there's a weather integration
**Settings → Devices & services**, look for **Met.no** (often called "Forecast Home"). It's normally added during Home Assistant setup.
- Not there? **+ Add Integration → Met.no**. It fills in your home location; **Submit**.
- Check that **Settings → System → General** shows your home location and the right unit system (°C, km).

### 2. Expose current weather to Jarvis
**Settings → Voice assistants → Expose** tab → **+ Expose entities** → tick **weather.forecast_home** (the name may differ slightly, e.g. weather.home) → **Expose**.

### 3. Add a forecast tool
Current conditions alone can't answer "will it rain tomorrow?". This script gives Jarvis the next 5 days and the next 12 hours.

**Settings → Automations & scenes → Scripts → + Add script → Create new script → ⋮ → Edit in YAML**, paste, **Save**:

```yaml
alias: Jarvis weather forecast
description: >-
  Get the weather forecast for home: the next 5 days and the next 12 hours.
  Use it for any question about the weather later today, tonight, tomorrow,
  this weekend or this week.
mode: single
sequence:
  - action: weather.get_forecasts
    target:
      entity_id: weather.forecast_home
    data:
      type: daily
    response_variable: daily
  - action: weather.get_forecasts
    target:
      entity_id: weather.forecast_home
    data:
      type: hourly
    response_variable: hourly
  - variables:
      result:
        daily: "{{ daily['weather.forecast_home'].forecast[:5] }}"
        hourly: "{{ hourly['weather.forecast_home'].forecast[:12] }}"
  - stop: Forecast retrieved
    response_variable: result
```

If your weather entity has a different name, change `weather.forecast_home` in all four places.

### 4. Expose the forecast script
**Settings → Voice assistants → Expose** tab → **+ Expose entities** → tick **script.jarvis_weather_forecast** → **Expose**.

---

## Part B: Web search

1. **Settings → Devices & services → Anthropic** → the **Conversation** agent's cogwheel / **Reconfigure**.
2. With **Recommended settings** off, turn on:
   - **Enable web search**
   - **Maximum web searches**: **3** (caps the cost of any single question)
   - **Include home location**: **on**, so "near me" searches use your area. This shares your general area with Anthropic's search.
   - **Code execution**: **on**. The integration recommends it with web search; it trims search results before Claude reads them.
3. Keep **Assist** and **Memory Management** ticked. **Submit**.

**Cost:** each search costs about a cent on top of the normal question cost. The Console's Usage page shows the real numbers.

## Part B2: News rundowns with follow-up questions

With web search on, Jarvis can brief you on world, Canadian or local news. These instructions make him search first, keep it to a spoken briefing, and handle follow-ups.

1. Same screen as Part B (the Claude conversation agent). In **Instructions**, add this to the **end** (keep everything already there):

```
News rundowns:
- When sir asks for a rundown, briefing or headlines (the world, Canada, or his city), search the web for today's news first. Never answer news questions from memory.
- Pick the 3 or 4 most interesting stories, most important first, one short sentence each, delivered like a briefing.
- For "my city" or "local" news, use sir's home location.
- Say so if a story is older than today.
- End with a question such as "Shall I go into any of these, sir?"
- For follow-up questions about those stories, answer from what you found, and search again if you need more detail.
- For news briefings, these rules replace the one-or-two-sentence limit.
```

2. **Submit**.

**How follow-ups work:** because the briefing ends with a question, the Echo should keep listening, so you can just say "tell me more about the second one" without "Jarvis". If it stops listening, say "Jarvis, …" within a few minutes; he still remembers the briefing during that time.

**Cost:** a rundown usually takes 1 to 3 searches, so about 1 to 3 cents. The 3-search cap from Part B keeps any single briefing cheap.

---

## Part C: Test

- "Jarvis, what's the weather like?" (current conditions)
- "Jarvis, will it rain tomorrow?" (forecast script)
- "Jarvis, what's the weather this weekend?"
- "Jarvis, search for the latest SpaceX launch." (web search)
- "Jarvis, who won the Canucks game last night?"
- "Jarvis, give me a rundown of what's happening in the world." Then, without saying "Jarvis": "Tell me more about the first one."
- "Jarvis, what's happening in Canada today?" and "Jarvis, any news in my city?"
- "Jarvis, turn on [a light]" (device control still works alongside search)

## If something goes wrong

- **"I don't have access to your location"** still: the weather entity isn't exposed (Part A step 2), or it's named differently from the script.
- **Forecast questions fail but current weather works:** the script isn't exposed (Part A step 4), or the entity name in it is wrong. Run the script from the Scripts page to see an error.
- **"I can't search the web"**: web search didn't stay on (Part B), or the conversation is still going to Gemini. Check the voice pipeline's conversation agent is Claude.
