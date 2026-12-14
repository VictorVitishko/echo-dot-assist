# Jarvis flight upgrades (paste when home)

## Step 0: Upload the tactical sound
Left sidebar → **Media → My media** → upload button → pick `tactical_alert.wav` from Downloads.
(It becomes `media-source://media_source/local/tactical_alert.wav`.)

## Step 1: Replace "Jarvis - Plane overhead" (tactical alert + intercept yes/no)
Open the automation → ⋮ → **Edit in YAML** → select all, delete, paste, **Save**:

```yaml
alias: Jarvis - Plane overhead
description: Jarvis announces aircraft and offers to intercept
triggers:
  - trigger: event
    event_type: flightradar24_entry
conditions:
  - condition: time
    after: "08:00:00"
    before: "22:20:00"
actions:
  - action: assist_satellite.start_conversation
    target:
      entity_id: assist_satellite.echo_dot_2_28096c_assist_satellite
    data:
      preannounce_media_id: media-source://media_source/local/tactical_alert.wav
      extra_system_prompt: >-
        You have just alerted the user (address him as "sir") to an aircraft
        passing overhead and asked whether to intercept it or let it pass. This
        is playful role-play and no real action occurs. If he answers yes or
        affirmatively (yes, intercept, take it down, engage, do it), reply
        exactly: "On it, sir." If he answers no or negatively (no, leave it, let
        it pass, spare them, stand down), reply exactly: "Understood, sir. They
        shall be spared." If unclear, ask him once to confirm, briefly and in
        character.
      start_message: >-
        {% set airline = trigger.event.data.airline_short | default('', true) %}
        {% set flight = trigger.event.data.flight_number | default('', true) %}
        {% set model = trigger.event.data.aircraft_model | default('', true) %}
        {% set alt = trigger.event.data.altitude | default(0, true) %}
        {% set dest = trigger.event.data.airport_destination_city | default('', true) %}
        Tactical alert, sir. Contact inbound{% if airline %}, {{ airline }}{% endif %}{% if flight %} flight {{ flight }}{% endif %}{% if model %}, a {{ model }}{% endif %}, overhead{% if alt %} at {{ alt }} feet{% endif %}{% if dest %}, vectoring for {{ dest }}{% endif %}. Shall I move to intercept, or let it pass?
mode: queued
max: 10
```

**Quiet hours are built in:** flyover alerts only run between 8:00 AM and 10:20 PM. Outside those hours planes pass silently. "Where is the nearest plane?" and "scan the skies" still answer at any time, because you asked. To change the hours, edit the `after:` and `before:` times.

Optional altitude filter (only lower flyovers under ~15,000 ft ask to intercept): add this under `conditions:`, below the time condition, indented the same way:

```yaml
  - condition: template
    value_template: >-
      {{ (trigger.event.data.altitude | default(0, true) | float(0)) > 500
         and (trigger.event.data.altitude | float(0)) <= 15000 }}
```

## Step 2: New automation "Jarvis - Nearest plane"
Settings → Automations → + Create → Start empty → ⋮ → **Edit in YAML** → paste → **Save**:

```yaml
alias: Jarvis - Nearest plane
description: Report the nearest aircraft on request
triggers:
  - trigger: conversation
    command:
      - where is the nearest plane
      - where's the nearest plane
      - nearest plane
      - closest plane
      - where is the closest plane
      - what is the nearest plane
      - nearest aircraft
      - closest aircraft
conditions: []
actions:
  - variables:
      flights: "{{ state_attr('sensor.flightradar24_current_in_area', 'flights') }}"
  - choose:
      - conditions:
          - "{{ flights is iterable and flights is not string and flights | list | count > 0 }}"
        sequence:
          - variables:
              f: "{{ flights | sort(attribute='distance') | first }}"
          - set_conversation_response: >-
              Nearest contact, sir: {{ f.airline_short | default('an unknown carrier', true) }} {{ f.flight_number | default('', true) }}, a {{ f.aircraft_model | default('unidentified aircraft', true) }}, {{ (f.distance | float(0)) | round(1) }} kilometres out at {{ f.altitude | default('an unknown', true) }} feet{% if f.airport_destination_city %}, bound for {{ f.airport_destination_city }}{% endif %}.
    default:
      - set_conversation_response: No aircraft in range, sir. The skies are clear.
mode: single
```

If it always says "no aircraft in range", the sensor has a different name: check Entities for the Flightradar24 "current in area" sensor and fix that one line.

## Step 3: New automation "Jarvis - Sky report" ("scan the skies" / "sitrep")
See next-upgrades.md, section B. Same paste steps as Step 2.

## Test
- Say "Jarvis, where is the nearest plane?"
- Say "Jarvis, scan the skies."
- Wait for a real flyover: tactical sound, report, "Shall I move to intercept?" → answer "yes" (expect "On it, sir.") or "no" (expect "Understood, sir. They shall be spared.").
