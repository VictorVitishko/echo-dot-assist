# Jarvis — prepped upgrades (paste when back)

## A) Altitude filter for "Plane overhead"
Add this `conditions:` block to the "Jarvis - Plane overhead" automation so only
lower, interesting flyovers trigger the intercept prompt (skips 30,000ft cruisers).
Replace the line `conditions: []` with:

conditions:
  - condition: template
    value_template: >-
      {{ (trigger.event.data.altitude | default(0, true) | float(0)) > 500
         and (trigger.event.data.altitude | float(0)) <= 15000 }}

(Tune 15000 down for only very low passes, or up to hear more.)

## B) New command: "Scan the skies" / "sitrep"
New automation → Edit in YAML:

alias: Jarvis - Sky report
description: Count contacts and report the nearest
triggers:
  - trigger: conversation
    command:
      - scan the skies
      - sitrep
      - sky report
      - how many planes are overhead
      - how many aircraft are nearby
      - what is in the sky
conditions: []
actions:
  - variables:
      flights: "{{ state_attr('sensor.flightradar24_current_in_area','flights') }}"
      n: "{{ (flights | list | count) if (flights is iterable and flights is not string) else 0 }}"
  - choose:
      - conditions:
          - "{{ n | int > 0 }}"
        sequence:
          - variables:
              f: "{{ flights | sort(attribute='distance') | first }}"
          - set_conversation_response: >-
              {{ n }} contact{{ 's' if n | int != 1 else '' }} in range, sir.
              Nearest is {{ f.airline_short | default('an unknown carrier', true) }}
              {{ f.flight_number | default('', true) }},
              {{ (f.distance | float(0)) | round(1) }} kilometres out at
              {{ f.altitude | default('an unknown', true) }} feet.
    default:
      - set_conversation_response: "Skies are clear, sir. No contacts."
mode: single
