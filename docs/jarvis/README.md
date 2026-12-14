# Jarvis setup notes

The owner's step-by-step guides for "Jarvis", the Home Assistant voice assistant on an Echo Dot 2 running hassmic.
Copied from the project's notes on 2026-12-14. What is actually live is tracked in [STATE.md](../../STATE.md); the
rules for agents in [AGENTS.md](../../AGENTS.md).

| File | What it sets up |
| --- | --- |
| [jarvis.json](jarvis.json) | The "Jarvis" microWakeWord model's manifest (the `.tflite` is not in git) |
| [claude-migration.md](claude-migration.md) | Switching the conversation agent from Gemini to Claude; the JARVIS personality prompt |
| [flight-upgrades.md](flight-upgrades.md) | Plane overhead alert with tactical sound and intercept question; "nearest plane" |
| [next-upgrades.md](next-upgrades.md) | Altitude filter; "scan the skies" sky report |
| [cat-tracker.md](cat-tracker.md) | Tractive cat tracker: return home, curfew, "where's the cat", battery |
| [memory-setup.md](memory-setup.md) | Long-term memory with the simple Memory integration |
| [ai-memory-setup.md](ai-memory-setup.md) | Long-term memory with AI Memory and Ollama on the NAS (semantic search) |
| [weather-and-search.md](weather-and-search.md) | Weather forecast script, web search, news rundowns |

When an agent changes something in Home Assistant, the YAML goes here (in the guide it belongs to, or a new file) and
an entry goes into `STATE.md`. No tokens or passwords in these files.
