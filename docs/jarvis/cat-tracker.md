# Jarvis tracks the cat (Tractive)

About 25 minutes. No hacking needed: Home Assistant has an **official Tractive integration** that gets location updates pushed from Tractive in near real time.

**What you get**
- "Sir, [cat] has returned to base." when the cat comes home.
- A curfew alert if the cat is still out at a time you choose, and "finally returned, 47 minutes past curfew" when it gets back.
- "Jarvis, where's the cat?" → "Target is 240 metres north-east of base, sir. Tracker at 63 percent, last fix 2 minutes ago."
- A warning when the tracker battery runs low.

**Requirements (from Home Assistant's Tractive page)**
- A **Tractive Premium** subscription.
- A Tractive account that signs in with **email and password**. Google- or Apple-only sign-in won't work; if that's how you log in, set a password in the Tractive app first.
- Trackers shared with you from someone else's Tractive account don't show up; only the account that owns the tracker can add it.

Announcements respect your quiet hours (no announcements between 10:20 PM and 8 AM), the same as the flight alerts.

---

## Step 1: Add the Tractive integration

**Settings → Devices & services → + Add Integration → Tractive**, sign in with your Tractive email and password (you type these yourself, straight into Home Assistant).

Then open the new Tractive device and **write down the exact entity IDs** for:
- the **tracker** (starts with `device_tracker.`)
- the **battery** (starts with `sensor.`)

In every block below, replace:
- `device_tracker.CAT_TRACKER` with the tracker's entity ID
- `sensor.CAT_BATTERY` with the battery's entity ID
- `CATNAME` with your cat's name

## Step 2: Check the home zone size

**Settings → Areas, labels & zones → Zones → Home**. The radius decides when the cat counts as "home". Cat GPS can drift a bit, so **50 to 100 metres** works well. Too small and Jarvis may announce the cat coming and going while it naps by the fence.

## Step 3: Create the curfew time

**Settings → Devices & services → Helpers → + Create helper → Date and/or time** → name it **Cat curfew**, choose **Time**, **Create**. Then set it to the time you want (e.g. 9:00 PM). You can change it any time without touching the automations.

## Step 4: Automation "Jarvis - Cat returns home"

Settings → Automations → + Create → Start empty → ⋮ → **Edit in YAML** → paste → **Save**:

```yaml
alias: Jarvis - Cat returns home
description: Announce when the cat comes home
triggers:
  - trigger: state
    entity_id: device_tracker.CAT_TRACKER
    to: home
    not_from:
      - unavailable
      - unknown
    for: "00:01:00"
conditions:
  - condition: time
    after: "08:00:00"
    before: "22:20:00"
actions:
  - variables:
      curfew: "{{ today_at(states('input_datetime.cat_curfew')) }}"
  - variables:
      late_min: "{{ ((now() - curfew).total_seconds() / 60) | round(0) | int }}"
  - action: assist_satellite.announce
    target:
      entity_id: assist_satellite.echo_dot_2_28096c_assist_satellite
    data:
      message: >-
        {% if late_min > 0 %}Sir, CATNAME has finally returned to base, {{ late_min }} minutes past curfew.{% else %}Sir, CATNAME has returned to base.{% endif %}
  - delay: "00:15:00"
mode: single
```

The 15-minute delay at the end stops repeat announcements if the cat hovers at the edge of the zone.

## Step 5: Automation "Jarvis - Cat curfew"

Same steps, paste → **Save**:

```yaml
alias: Jarvis - Cat curfew
description: Warn if the cat is still out at curfew
triggers:
  - trigger: time
    at: input_datetime.cat_curfew
conditions:
  - condition: not
    conditions:
      - condition: state
        entity_id: device_tracker.CAT_TRACKER
        state: home
actions:
  - variables:
      km: "{{ distance('device_tracker.CAT_TRACKER') | float(0) }}"
  - action: assist_satellite.announce
    target:
      entity_id: assist_satellite.echo_dot_2_28096c_assist_satellite
    data:
      message: >-
        Sir, it's curfew and CATNAME is still out,
        {% if km < 1 %}{{ (km * 1000) | round(-1) | int }} metres{% else %}{{ km | round(1) }} kilometres{% endif %} from base.
mode: single
```

If you set the curfew after 10:20 PM, this one still announces (it's the point of a curfew). Keep it before bedtime.

## Step 6: Script "Where is the cat" (for "Jarvis, where's the cat?")

**Settings → Automations & scenes → Scripts → + Add script → Create new script → ⋮ → Edit in YAML** → paste → **Save**:

```yaml
alias: Where is the cat
description: >-
  Find sir's cat CATNAME right now: whether it is home, its distance and compass
  direction from home, the tracker battery and how many minutes ago the location
  was updated. Use it whenever sir asks where the cat is. Report it like a brief
  tactical tracking update.
mode: single
sequence:
  - variables:
      t: device_tracker.CAT_TRACKER
      hlat: "{{ state_attr('zone.home', 'latitude') | float(0) }}"
      hlon: "{{ state_attr('zone.home', 'longitude') | float(0) }}"
      clat: "{{ state_attr('device_tracker.CAT_TRACKER', 'latitude') | float(0) }}"
      clon: "{{ state_attr('device_tracker.CAT_TRACKER', 'longitude') | float(0) }}"
  - variables:
      bearing: >-
        {% set p = pi / 180 %}
        {% set dlon = (clon - hlon) * p %}
        {% set y = sin(dlon) * cos(clat * p) %}
        {% set x = cos(hlat * p) * sin(clat * p) - sin(hlat * p) * cos(clat * p) * cos(dlon) %}
        {{ ((atan2(y, x) * 180 / pi) + 360) % 360 }}
  - variables:
      result:
        status: "{{ states(t) }}"
        distance_metres: "{{ ((distance(t) | float(0)) * 1000) | round(0) | int }}"
        direction: >-
          {{ ['north', 'north-east', 'east', 'south-east', 'south', 'south-west', 'west', 'north-west'][((bearing | float(0) + 22.5) // 45) | int % 8] }}
        gps_accuracy_metres: "{{ state_attr(t, 'gps_accuracy') }}"
        battery_percent: "{{ states('sensor.CAT_BATTERY') }}"
        minutes_since_update: "{{ ((now() - states[t].last_updated).total_seconds() / 60) | round(0) | int }}"
  - stop: Cat location retrieved
    response_variable: result
```

Then **Settings → Voice assistants → Expose** → **+ Expose entities** → tick **script.where_is_the_cat** → **Expose**.

Optional extras to expose the same way: the tracker's **Buzzer** switch ("Jarvis, ring the cat's tracker", handy when she's hiding nearby) and **Live tracking** switch ("Jarvis, turn on live tracking for the cat").

## Step 7: Automation "Jarvis - Cat tracker battery low"

```yaml
alias: Jarvis - Cat tracker battery low
description: Warn when the cat's tracker battery is low
triggers:
  - trigger: numeric_state
    entity_id: sensor.CAT_BATTERY
    below: 20
conditions:
  - condition: time
    after: "08:00:00"
    before: "22:20:00"
actions:
  - action: assist_satellite.announce
    target:
      entity_id: assist_satellite.echo_dot_2_28096c_assist_satellite
    data:
      message: Sir, CATNAME's tracker is down to {{ states('sensor.CAT_BATTERY') }} percent. I'd recommend a recharge.
mode: single
```

## Test

1. Run **"Where is the cat"** from the Scripts page first: the trace shows the result, so you can see the numbers are sensible.
2. "Jarvis, where's the cat?"
3. Set **Cat curfew** to two minutes from now while the cat is out; Jarvis should announce. Then set it back.
4. Wait for the cat to come home (or check the automation's trace afterwards).

## If something goes wrong

- **Nothing happens at all:** the entity IDs weren't replaced in one of the blocks. Search each block for `CAT_`.
- **Cat "comes home" repeatedly:** make the home zone radius bigger (Step 2).
- **Where-is-the-cat gives odd directions while the cat is home:** that's GPS drift within the yard; Jarvis should just say she's home.
- **Tractive integration won't log in:** you probably use Google or Apple sign-in. Set a password in the Tractive app, then try again.
