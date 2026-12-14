# AGENTS.md

Guidance for coding agents other than Claude Code (OpenAI Codex CLI and the like) working in this repository.
Claude Code reads `CLAUDE.md`; this file is the same contract for everyone else, plus the rules that keep two
agents taking turns on one project from losing track of each other.

## Read first, every session

1. `STATE.md`: what is set up today, what was last changed and by whom, and what is half finished. Read the newest
   entries before you touch anything.
2. `CLAUDE.md`: the full architecture of hassmic (the C daemon in `src/hassmic/`), build and test commands, device
   workflow and conventions. It applies to you too. Everything it says about building, testing, the firewall
   invariant, licences and what must stay out of git holds here.
3. `docs/jarvis/`: the owner's own setup notes for "Jarvis" (below).

## What this repository is

A fork of `Gamer92000/echo-dot-assist` (upstream, "hassmic"): it turns Amazon Echos into Home Assistant voice
satellites. Amazon's audio front end and wake word engine stay on the Echo; the Alexa client is replaced by `hassmic`,
which speaks the ESPHome native API to Home Assistant.

The owner uses it for **Jarvis**, a personal voice assistant in the style of Iron Man's JARVIS:

- **Satellite:** an Echo Dot 2 running hassmic, in Home Assistant as
  `assist_satellite.echo_dot_2_28096c_assist_satellite` (the entity every Jarvis announcement targets).
- **Wake word:** "Jarvis", a microWakeWord model (`docs/jarvis/jarvis.json`: cutoff 0.97, window 5; the
  `jarvis.tflite` itself is not in git).
- **Home Assistant:** runs as a VM on a QNAP TS-453A NAS. Voice pipeline "Home Assistant": local speech to text,
  Piper text to speech with the `en_GB-jarvis-medium` voice, "Prefer handling commands locally" on.
- **Brain:** the Anthropic (Claude) conversation agent, which replaced Google AI Conversation (Gemini). The JARVIS
  personality prompt is in `docs/jarvis/claude-migration.md`. Gemini stays installed as the rollback.
- **Features built as Home Assistant automations and scripts**, each written up in `docs/jarvis/`: flight alerts
  (Flightradar24), the cat's tracker (Tractive), long-term memory, weather forecast and web search / news.
  `STATE.md` says which of them are actually live.

Most Jarvis work happens in Home Assistant (YAML automations, scripts, helpers, integration settings), not in the C
code. Changes to hassmic itself follow `CLAUDE.md` and upstream's conventions (`CHANGELOG.md`, `PLAN.md`,
`docs/wiki/`).

## Rules

### Secrets

- **Never commit secrets**: no API keys, Home Assistant tokens, passwords, Wi-Fi keys, `secrets/`, `.env` files, or
  anything copied out of `secrets.yaml`. Check `git diff --cached` before every commit.
- **Home Assistant's URL and token come from environment variables only**: `HA_URL` (for example
  `http://homeassistant.local:8123`) and `HA_TOKEN` (a long-lived access token). Read them from the environment in
  any script or command; never write their values into a file, a commit, a log line or a PR. If they are not set, say
  so and stop rather than asking for the token to be pasted somewhere.
- Example of reading state: `curl -s -H "Authorization: Bearer $HA_TOKEN" "$HA_URL/api/states/sensor.ai_memory"`.

### Working style

- **Test silently.** Run tests, checks and Home Assistant service calls without announcing them through the Echo or
  sending notifications. Do not trigger `assist_satellite.announce`, `start_conversation`, TTS or any automation that
  speaks, unless the owner asked for that test. Prefer a script's trace, `Developer tools`, or the API.
- **Do not change Sentry rules without asking.** Alert rules, filters, sampling and notification settings in Sentry
  are the owner's call: propose the change and wait for a yes.
- Respect Jarvis's quiet hours: announcements only between 08:00 and 22:20. Keep new announcing automations inside
  that window unless told otherwise.
- Ask before anything that cannot be undone (deleting entities or memories, wiping `/config/ai_memory.db`, changing
  billing or spend limits, flashing or rooting an Echo).

### Recording what you changed (required)

The owner switches between Claude and Codex as usage allows. The next agent only knows what you did if you write it
down.

1. **Append a dated entry to `STATE.md` for every feature or change**, newest at the top, in the format given there.
   Each entry says: the date, which agent (`Codex` or `Claude`), what changed and why, **every Home Assistant entity,
   automation, script, helper or integration setting touched** (by entity id or alias), and **anything half
   finished**: what is left, what is broken, what you were about to try.
2. **Home Assistant-only changes must reach the repository.** A change made only in Home Assistant's UI or API is
   invisible to the next agent otherwise. Export the YAML (automations, scripts, helpers' settings, prompt text) into
   `docs/jarvis/` (a new file, or the guide it belongs to), or at the very least describe it in the `STATE.md` entry.
   Strip tokens and personal data first.
3. **Changes go in as commits or pull requests with clear messages**: one subject line saying what changed, a body
   saying why and what was tested. Do not push to `main` directly; use a branch and a PR unless the owner says
   otherwise. Never rewrite history someone else pushed.
4. If you stop mid-task (usage ran out, an error you could not fix), still write the `STATE.md` entry and commit it,
   marked **Half finished**.
