# STATE.md

The running log of the owner's Jarvis setup: what exists, what changed, and what is half finished. Claude and Codex
both append here (rules in `AGENTS.md`). This is separate from `CHANGELOG.md`, which is upstream hassmic's log of
user-visible changes to the software.

## Entry format

Newest first. Copy this block:

```
## YYYY-MM-DD: <short title> (<Codex|Claude>)

- **What:** what changed and why.
- **Home Assistant touched:** entity ids, automation/script aliases, helpers, integration settings; or "none".
- **Repository:** files changed, commit or PR.
- **Tested:** how (silently), and the result.
- **Half finished:** what is left or broken; or "nothing".
```

---

## 2026-12-14: Agent handoff files added (Claude)

- **What:** added `AGENTS.md` (rules for Codex and other agents), this `STATE.md`, and copied the Jarvis setup notes
  from the project's shared folder into `docs/jarvis/`. Added a pointer to both at the top of `CLAUDE.md`.
- **Home Assistant touched:** none.
- **Repository:** `AGENTS.md`, `STATE.md`, `docs/jarvis/`, `CLAUDE.md`.
- **Tested:** documentation only.
- **Half finished:** the "Status" column in the baseline below is from the notes, not checked against the live Home
  Assistant. The next agent with `HA_URL`/`HA_TOKEN` should confirm each row (see the entity ids listed) and correct
  it here.

## 2026-12-13: Baseline, what exists today (from the setup notes)

Reconstructed from the notes in `docs/jarvis/`, written 2026-12-13. "Written" means a guide with paste-ready YAML
exists; whether the owner has applied it is not recorded.

| Piece | Guide | Status | Home Assistant parts |
| --- | --- | --- | --- |
| Echo Dot 2 as satellite with "Jarvis" wake word | `jarvis.json` | Live | `assist_satellite.echo_dot_2_28096c_assist_satellite`; microWakeWord model `jarvis` (cutoff 0.97) |
| Voice pipeline | `claude-migration.md` | Live | Pipeline "Home Assistant": Piper `en_GB-jarvis-medium`, prefer local commands on |
| Brain switched Gemini -> Claude | `claude-migration.md` | Written | Anthropic integration, conversation agent (Claude Sonnet 5.5, caching: system prompt, Assist tool); JARVIS prompt; Google AI Conversation kept for rollback |
| Plane overhead alert with intercept yes/no | `flight-upgrades.md` | Live (earlier version); upgrade written | Automation "Jarvis - Plane overhead" (event `flightradar24_entry`, quiet hours 08:00-22:20); media `media-source://media_source/local/tactical_alert.wav` (the WAV is in the project's shared folder, not in git) |
| Altitude filter for plane alerts | `next-upgrades.md` A, `flight-upgrades.md` | Written, optional | Template condition on the same automation (500-15000 ft) |
| "Where is the nearest plane?" | `flight-upgrades.md` step 2 | Written | Automation "Jarvis - Nearest plane"; `sensor.flightradar24_current_in_area` |
| "Scan the skies" / sitrep | `next-upgrades.md` B | Written | Automation "Jarvis - Sky report"; same sensor |
| Cat tracker | `cat-tracker.md` | Written | Tractive integration (`device_tracker.CAT_TRACKER`, `sensor.CAT_BATTERY`: placeholders until the real ids are known); helper `input_datetime.cat_curfew`; automations "Jarvis - Cat returns home", "Jarvis - Cat curfew", "Jarvis - Cat tracker battery low"; script `script.where_is_the_cat` (exposed) |
| Long-term memory, simple | `memory-setup.md` | Written, alternative | Memory integration (jayzuccarelli), `/config/memory`, `sensor.memory_index` |
| Long-term memory, semantic | `ai-memory-setup.md` | Written, alternative (the later plan) | Ollama container on the QNAP (port 11434, LAN only, model all-minilm); AI Memory integration (Riscue), `/config/ai_memory.db`, `sensor.ai_memory`; "Memory Management" tool on the agent; fallback engine tfidf |
| Weather forecast | `weather-and-search.md` A | Written | Met.no `weather.forecast_home` (exposed); script `script.jarvis_weather_forecast` (exposed) |
| Web search and news rundowns | `weather-and-search.md` B, B2 | Written | Anthropic agent: web search on (max 3), home location on, code execution on; news instructions appended to the prompt |

- **Half finished:** only one of the two memory guides should be applied (memory saved under one engine does not
  search well under another). Ideas named but not started: Google Calendar, Gmail reading, Gmail replies with
  approval, a morning briefing using memory + calendar + mail.
